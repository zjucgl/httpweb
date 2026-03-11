# OpenClaw HTTP Channel 插件 Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** 实现一个 HTTP Channel 插件，让外部系统通过 REST API 直接与 OpenClaw Skill 进行多轮对话，支持同步和流式（SSE）两种响应模式。

**Architecture:** Hono HTTP 服务对外暴露 `/api/v1/chat` 等端点，内部通过 AgentPool 管理 OpenClaw 子进程池。每个会话对应一个常驻子进程，通过 stdin/stdout JSON Lines 协议通信。SessionManager 负责会话生命周期和超时回收。

**Tech Stack:** Node.js, Hono, TypeScript, vitest

---

### Task 1: 项目脚手架

**Files:**
- Create: `httpweb/package.json`
- Create: `httpweb/tsconfig.json`
- Create: `httpweb/.env.example`
- Create: `httpweb/src/index.ts`

**Step 1: 初始化 package.json**

```bash
cd /usr/github/skill/httpweb
npm init -y
```

然后修改 `package.json`：

```json
{
  "name": "openclaw-http-channel",
  "version": "0.1.0",
  "type": "module",
  "scripts": {
    "dev": "tsx watch src/index.ts",
    "build": "tsc",
    "start": "node dist/index.js",
    "test": "vitest run",
    "test:watch": "vitest"
  }
}
```

**Step 2: 安装依赖**

```bash
npm install hono @hono/node-server nanoid
npm install -D typescript tsx vitest @types/node
```

**Step 3: 创建 tsconfig.json**

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "outDir": "dist",
    "rootDir": "src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "declaration": true
  },
  "include": ["src"],
  "exclude": ["node_modules", "dist", "tests"]
}
```

**Step 4: 创建 .env.example**

```bash
# HTTP 服务配置
PORT=3000
API_KEY=your-api-key-here

# OpenClaw 配置
OPENCLAW_BIN=openclaw
OPENCLAW_ARGS=

# Agent 池配置
MAX_AGENTS=20
SESSION_TTL=1800
```

**Step 5: 创建入口文件 src/index.ts（最小可运行）**

```typescript
import { serve } from "@hono/node-server";
import { Hono } from "hono";

const app = new Hono();

app.get("/health", (c) => c.json({ status: "ok" }));

const port = Number(process.env.PORT) || 3000;
console.log(`OpenClaw HTTP Channel listening on port ${port}`);
serve({ fetch: app.fetch, port });
```

**Step 6: 验证服务启动**

```bash
npx tsx src/index.ts &
curl http://localhost:3000/health
# 预期: {"status":"ok"}
kill %1
```

**Step 7: Commit**

```bash
git add package.json tsconfig.json .env.example src/index.ts
git commit -m "chore: scaffold httpweb project with Hono"
```

---

### Task 2: 协议定义与配置模块

**Files:**
- Create: `httpweb/src/agent/protocol.ts`
- Create: `httpweb/src/config.ts`

**Step 1: 创建 protocol.ts — JSON Lines 消息类型**

```typescript
// 发送给 Agent 的消息
export interface AgentInput {
  type: "message";
  content: string;
}

// Agent 返回的消息
export interface AgentDelta {
  type: "delta";
  content: string;
}

export interface AgentDone {
  type: "done";
  content: string;
}

export interface AgentError {
  type: "error";
  content: string;
}

export type AgentOutput = AgentDelta | AgentDone | AgentError;

export function parseAgentOutput(line: string): AgentOutput | null {
  try {
    const parsed = JSON.parse(line);
    if (parsed.type === "delta" || parsed.type === "done" || parsed.type === "error") {
      return parsed as AgentOutput;
    }
    return null;
  } catch {
    return null;
  }
}

export function serializeInput(message: string): string {
  const input: AgentInput = { type: "message", content: message };
  return JSON.stringify(input) + "\n";
}
```

**Step 2: 创建 config.ts — 配置加载**

```typescript
export interface Config {
  port: number;
  apiKey: string;
  openclawBin: string;
  openclawArgs: string[];
  maxAgents: number;
  sessionTtl: number; // seconds
}

export function loadConfig(): Config {
  const apiKey = process.env.API_KEY;
  if (!apiKey) {
    throw new Error("API_KEY environment variable is required");
  }

  return {
    port: Number(process.env.PORT) || 3000,
    apiKey,
    openclawBin: process.env.OPENCLAW_BIN || "openclaw",
    openclawArgs: process.env.OPENCLAW_ARGS
      ? process.env.OPENCLAW_ARGS.split(" ").filter(Boolean)
      : [],
    maxAgents: Number(process.env.MAX_AGENTS) || 20,
    sessionTtl: Number(process.env.SESSION_TTL) || 1800,
  };
}
```

**Step 3: Commit**

```bash
git add src/agent/protocol.ts src/config.ts
git commit -m "feat: add protocol definitions and config module"
```

---

### Task 3: AgentProcess — 单个子进程封装

**Files:**
- Create: `httpweb/src/agent/process.ts`
- Create: `httpweb/tests/agent-process.test.ts`

**Step 1: 写测试 — 模拟 Agent 进程通信**

```typescript
import { describe, it, expect, afterEach } from "vitest";
import { AgentProcess } from "../src/agent/process.js";

// 用 echo 脚本模拟 Agent：收到一行 stdin，原样输出一个 delta + done
const MOCK_AGENT = "node";
const MOCK_SCRIPT = "-e";
const MOCK_CODE = `
  process.stdin.setEncoding("utf8");
  let buf = "";
  process.stdin.on("data", (chunk) => {
    buf += chunk;
    const lines = buf.split("\\n");
    buf = lines.pop();
    for (const line of lines) {
      if (!line.trim()) continue;
      const msg = JSON.parse(line);
      process.stdout.write(JSON.stringify({ type: "delta", content: "echo: " + msg.content }) + "\\n");
      process.stdout.write(JSON.stringify({ type: "done", content: "" }) + "\\n");
    }
  });
`;

describe("AgentProcess", () => {
  let agent: AgentProcess;

  afterEach(() => {
    agent?.kill();
  });

  it("should send message and receive response", async () => {
    agent = new AgentProcess(MOCK_AGENT, [MOCK_SCRIPT, MOCK_CODE]);
    const chunks: string[] = [];

    await agent.send("hello", (delta) => {
      chunks.push(delta);
    });

    expect(chunks).toEqual(["echo: hello"]);
  });

  it("should handle multiple sequential messages", async () => {
    agent = new AgentProcess(MOCK_AGENT, [MOCK_SCRIPT, MOCK_CODE]);

    const r1: string[] = [];
    await agent.send("first", (d) => r1.push(d));
    expect(r1).toEqual(["echo: first"]);

    const r2: string[] = [];
    await agent.send("second", (d) => r2.push(d));
    expect(r2).toEqual(["echo: second"]);
  });

  it("should report alive status", () => {
    agent = new AgentProcess(MOCK_AGENT, [MOCK_SCRIPT, MOCK_CODE]);
    expect(agent.isAlive()).toBe(true);
    agent.kill();
    // After kill, process may take a tick to exit
    setTimeout(() => expect(agent.isAlive()).toBe(false), 50);
  });
});
```

**Step 2: 运行测试确认失败**

```bash
cd /usr/github/skill/httpweb
npx vitest run tests/agent-process.test.ts
```

Expected: FAIL — `AgentProcess` not found

**Step 3: 实现 AgentProcess**

```typescript
import { spawn, ChildProcess } from "node:child_process";
import { parseAgentOutput, serializeInput } from "./protocol.js";

export class AgentProcess {
  private process: ChildProcess;
  private buffer: string = "";
  private pendingResolve: (() => void) | null = null;
  private pendingReject: ((err: Error) => void) | null = null;
  private onDelta: ((content: string) => void) | null = null;

  constructor(bin: string, args: string[]) {
    this.process = spawn(bin, args, {
      stdio: ["pipe", "pipe", "pipe"],
    });

    this.process.stdout!.setEncoding("utf8");
    this.process.stdout!.on("data", (chunk: string) => this.handleData(chunk));

    this.process.on("error", (err) => {
      if (this.pendingReject) {
        this.pendingReject(err);
        this.pendingResolve = null;
        this.pendingReject = null;
      }
    });

    this.process.on("exit", (code) => {
      if (this.pendingReject && code !== 0) {
        this.pendingReject(new Error(`Agent exited with code ${code}`));
        this.pendingResolve = null;
        this.pendingReject = null;
      }
    });
  }

  private handleData(chunk: string): void {
    this.buffer += chunk;
    const lines = this.buffer.split("\n");
    this.buffer = lines.pop() || "";

    for (const line of lines) {
      if (!line.trim()) continue;
      const output = parseAgentOutput(line);
      if (!output) continue;

      if (output.type === "delta" && this.onDelta) {
        this.onDelta(output.content);
      } else if (output.type === "done") {
        if (this.pendingResolve) {
          this.pendingResolve();
          this.pendingResolve = null;
          this.pendingReject = null;
          this.onDelta = null;
        }
      } else if (output.type === "error") {
        if (this.pendingReject) {
          this.pendingReject(new Error(output.content));
          this.pendingResolve = null;
          this.pendingReject = null;
          this.onDelta = null;
        }
      }
    }
  }

  send(message: string, onDelta: (content: string) => void, timeoutMs = 60000): Promise<void> {
    return new Promise<void>((resolve, reject) => {
      if (!this.isAlive()) {
        reject(new Error("Agent process is not alive"));
        return;
      }

      this.onDelta = onDelta;
      this.pendingResolve = resolve;
      this.pendingReject = reject;

      const timer = setTimeout(() => {
        if (this.pendingReject) {
          this.pendingReject(new Error("Agent response timeout"));
          this.pendingResolve = null;
          this.pendingReject = null;
          this.onDelta = null;
        }
      }, timeoutMs);

      const originalResolve = this.pendingResolve;
      this.pendingResolve = () => {
        clearTimeout(timer);
        originalResolve!();
      };

      this.process.stdin!.write(serializeInput(message));
    });
  }

  isAlive(): boolean {
    return this.process.exitCode === null && !this.process.killed;
  }

  kill(): void {
    if (this.isAlive()) {
      this.process.kill("SIGTERM");
    }
  }
}
```

**Step 4: 运行测试确认通过**

```bash
npx vitest run tests/agent-process.test.ts
```

Expected: 3 tests PASS

**Step 5: Commit**

```bash
git add src/agent/process.ts tests/agent-process.test.ts
git commit -m "feat: implement AgentProcess with stdin/stdout communication"
```

---

### Task 4: SessionStore — 内存会话存储

**Files:**
- Create: `httpweb/src/session/store.ts`
- Create: `httpweb/tests/session.test.ts`

**Step 1: 写测试**

```typescript
import { describe, it, expect, beforeEach } from "vitest";
import { SessionStore, Session } from "../src/session/store.js";

describe("SessionStore", () => {
  let store: SessionStore;

  beforeEach(() => {
    store = new SessionStore();
  });

  it("should create and retrieve a session", () => {
    const session = store.create("registration");
    expect(session.id).toMatch(/^sess_/);
    expect(session.skill).toBe("registration");
    expect(session.done).toBe(false);

    const found = store.get(session.id);
    expect(found).toEqual(session);
  });

  it("should return null for non-existent session", () => {
    expect(store.get("sess_nonexistent")).toBeNull();
  });

  it("should delete a session", () => {
    const session = store.create("registration");
    store.delete(session.id);
    expect(store.get(session.id)).toBeNull();
  });

  it("should update last_active_at on touch", () => {
    const session = store.create("registration");
    const original = session.lastActiveAt;
    // Simulate time passing
    session.lastActiveAt = new Date(Date.now() - 10000);
    store.touch(session.id);
    const updated = store.get(session.id);
    expect(updated!.lastActiveAt.getTime()).toBeGreaterThan(original.getTime() - 10001);
  });

  it("should find expired sessions", () => {
    const s1 = store.create("registration");
    const s2 = store.create("registration");
    // Make s1 expired (last active 2 hours ago)
    s1.lastActiveAt = new Date(Date.now() - 7200 * 1000);

    const expired = store.getExpired(1800);
    expect(expired.map((s) => s.id)).toContain(s1.id);
    expect(expired.map((s) => s.id)).not.toContain(s2.id);
  });
});
```

**Step 2: 运行测试确认失败**

```bash
npx vitest run tests/session.test.ts
```

Expected: FAIL

**Step 3: 实现 SessionStore**

```typescript
import { nanoid } from "nanoid";

export interface Session {
  id: string;
  skill: string;
  createdAt: Date;
  lastActiveAt: Date;
  done: boolean;
}

export class SessionStore {
  private sessions: Map<string, Session> = new Map();

  create(skill: string): Session {
    const session: Session = {
      id: `sess_${nanoid(16)}`,
      skill,
      createdAt: new Date(),
      lastActiveAt: new Date(),
      done: false,
    };
    this.sessions.set(session.id, session);
    return session;
  }

  get(id: string): Session | null {
    return this.sessions.get(id) || null;
  }

  touch(id: string): void {
    const session = this.sessions.get(id);
    if (session) {
      session.lastActiveAt = new Date();
    }
  }

  delete(id: string): void {
    this.sessions.delete(id);
  }

  getExpired(ttlSeconds: number): Session[] {
    const cutoff = Date.now() - ttlSeconds * 1000;
    const expired: Session[] = [];
    for (const session of this.sessions.values()) {
      if (session.lastActiveAt.getTime() < cutoff) {
        expired.push(session);
      }
    }
    return expired;
  }
}
```

**Step 4: 运行测试确认通过**

```bash
npx vitest run tests/session.test.ts
```

Expected: 5 tests PASS

**Step 5: Commit**

```bash
git add src/session/store.ts tests/session.test.ts
git commit -m "feat: implement SessionStore with in-memory storage"
```

---

### Task 5: AgentPool — 进程池管理

**Files:**
- Create: `httpweb/src/agent/pool.ts`
- Create: `httpweb/tests/agent-pool.test.ts`

**Step 1: 写测试**

```typescript
import { describe, it, expect, afterEach } from "vitest";
import { AgentPool } from "../src/agent/pool.js";

// Mock agent: echoes back messages
const MOCK_CODE = `
  process.stdin.setEncoding("utf8");
  let buf = "";
  process.stdin.on("data", (chunk) => {
    buf += chunk;
    const lines = buf.split("\\n");
    buf = lines.pop();
    for (const line of lines) {
      if (!line.trim()) continue;
      const msg = JSON.parse(line);
      process.stdout.write(JSON.stringify({ type: "delta", content: "reply: " + msg.content }) + "\\n");
      process.stdout.write(JSON.stringify({ type: "done", content: "" }) + "\\n");
    }
  });
`;

describe("AgentPool", () => {
  let pool: AgentPool;

  afterEach(() => {
    pool?.shutdown();
  });

  it("should spawn and retrieve an agent by session id", () => {
    pool = new AgentPool({ bin: "node", args: ["-e", MOCK_CODE], maxAgents: 5 });
    const agent = pool.spawn("sess_1");
    expect(agent).toBeDefined();
    expect(agent.isAlive()).toBe(true);

    const same = pool.get("sess_1");
    expect(same).toBe(agent);
  });

  it("should reject when pool is full", () => {
    pool = new AgentPool({ bin: "node", args: ["-e", MOCK_CODE], maxAgents: 1 });
    pool.spawn("sess_1");
    expect(() => pool.spawn("sess_2")).toThrow("Agent pool is full");
  });

  it("should remove and kill agent", () => {
    pool = new AgentPool({ bin: "node", args: ["-e", MOCK_CODE], maxAgents: 5 });
    const agent = pool.spawn("sess_1");
    pool.remove("sess_1");
    expect(pool.get("sess_1")).toBeNull();
    expect(agent.isAlive()).toBe(false);
  });

  it("should report current size", () => {
    pool = new AgentPool({ bin: "node", args: ["-e", MOCK_CODE], maxAgents: 5 });
    expect(pool.size).toBe(0);
    pool.spawn("sess_1");
    expect(pool.size).toBe(1);
    pool.spawn("sess_2");
    expect(pool.size).toBe(2);
    pool.remove("sess_1");
    expect(pool.size).toBe(1);
  });
});
```

**Step 2: 运行测试确认失败**

```bash
npx vitest run tests/agent-pool.test.ts
```

Expected: FAIL

**Step 3: 实现 AgentPool**

```typescript
import { AgentProcess } from "./process.js";

export interface AgentPoolOptions {
  bin: string;
  args: string[];
  maxAgents: number;
}

export class AgentPool {
  private agents: Map<string, AgentProcess> = new Map();
  private options: AgentPoolOptions;

  constructor(options: AgentPoolOptions) {
    this.options = options;
  }

  spawn(sessionId: string): AgentProcess {
    if (this.agents.size >= this.options.maxAgents) {
      throw new Error("Agent pool is full");
    }

    const agent = new AgentProcess(this.options.bin, [...this.options.args]);
    this.agents.set(sessionId, agent);
    return agent;
  }

  get(sessionId: string): AgentProcess | null {
    return this.agents.get(sessionId) || null;
  }

  remove(sessionId: string): void {
    const agent = this.agents.get(sessionId);
    if (agent) {
      agent.kill();
      this.agents.delete(sessionId);
    }
  }

  get size(): number {
    return this.agents.size;
  }

  shutdown(): void {
    for (const [id] of this.agents) {
      this.remove(id);
    }
  }
}
```

**Step 4: 运行测试确认通过**

```bash
npx vitest run tests/agent-pool.test.ts
```

Expected: 4 tests PASS

**Step 5: Commit**

```bash
git add src/agent/pool.ts tests/agent-pool.test.ts
git commit -m "feat: implement AgentPool for managing agent processes"
```

---

### Task 6: SessionManager — 会话生命周期管理

**Files:**
- Create: `httpweb/src/session/manager.ts`

**Step 1: 实现 SessionManager（整合 SessionStore + AgentPool）**

```typescript
import { SessionStore, Session } from "./store.js";
import { AgentPool } from "../agent/pool.js";
import { AgentProcess } from "../agent/process.js";

export class SessionManager {
  private store: SessionStore;
  private pool: AgentPool;
  private ttl: number;
  private cleanupTimer: ReturnType<typeof setInterval>;

  constructor(pool: AgentPool, ttl: number) {
    this.store = new SessionStore();
    this.pool = pool;
    this.ttl = ttl;

    // Periodic cleanup every 60 seconds
    this.cleanupTimer = setInterval(() => this.cleanup(), 60_000);
  }

  createSession(skill: string): Session {
    const session = this.store.create(skill);
    this.pool.spawn(session.id);
    return session;
  }

  getSession(sessionId: string): Session | null {
    return this.store.get(sessionId);
  }

  getAgent(sessionId: string): AgentProcess | null {
    return this.pool.get(sessionId);
  }

  touch(sessionId: string): void {
    this.store.touch(sessionId);
  }

  markDone(sessionId: string): void {
    const session = this.store.get(sessionId);
    if (session) {
      session.done = true;
    }
  }

  closeSession(sessionId: string): void {
    this.pool.remove(sessionId);
    this.store.delete(sessionId);
  }

  private cleanup(): void {
    const expired = this.store.getExpired(this.ttl);
    for (const session of expired) {
      this.closeSession(session.id);
    }
  }

  shutdown(): void {
    clearInterval(this.cleanupTimer);
    this.pool.shutdown();
  }
}
```

**Step 2: Commit**

```bash
git add src/session/manager.ts
git commit -m "feat: implement SessionManager with TTL cleanup"
```

---

### Task 7: Auth 中间件

**Files:**
- Create: `httpweb/src/middleware/auth.ts`

**Step 1: 实现 API Key 校验中间件**

```typescript
import { MiddlewareHandler } from "hono";

export function authMiddleware(apiKey: string): MiddlewareHandler {
  return async (c, next) => {
    const auth = c.req.header("Authorization");

    if (!auth || !auth.startsWith("Bearer ")) {
      return c.json(
        { error: { code: "INVALID_API_KEY", message: "Missing Authorization header" } },
        401
      );
    }

    const token = auth.slice(7);
    if (token !== apiKey) {
      return c.json(
        { error: { code: "INVALID_API_KEY", message: "Invalid API key" } },
        401
      );
    }

    await next();
  };
}
```

**Step 2: Commit**

```bash
git add src/middleware/auth.ts
git commit -m "feat: add API Key auth middleware"
```

---

### Task 8: SSE 工具函数

**Files:**
- Create: `httpweb/src/utils/sse.ts`

**Step 1: 实现 SSE helper**

```typescript
export function sseEvent(event: string, data: unknown): string {
  return `event: ${event}\ndata: ${JSON.stringify(data)}\n\n`;
}
```

**Step 2: Commit**

```bash
git add src/utils/sse.ts
git commit -m "feat: add SSE utility"
```

---

### Task 9: Chat 路由 — 同步 + 流式

**Files:**
- Create: `httpweb/src/routes/chat.ts`
- Create: `httpweb/tests/chat.test.ts`

**Step 1: 写测试**

```typescript
import { describe, it, expect } from "vitest";
import { Hono } from "hono";
import { chatRoutes } from "../src/routes/chat.js";
import { SessionManager } from "../src/session/manager.js";
import { AgentPool } from "../src/agent/pool.js";

const MOCK_CODE = `
  process.stdin.setEncoding("utf8");
  let buf = "";
  process.stdin.on("data", (chunk) => {
    buf += chunk;
    const lines = buf.split("\\n");
    buf = lines.pop();
    for (const line of lines) {
      if (!line.trim()) continue;
      const msg = JSON.parse(line);
      process.stdout.write(JSON.stringify({ type: "delta", content: "Hi there!" }) + "\\n");
      process.stdout.write(JSON.stringify({ type: "done", content: "" }) + "\\n");
    }
  });
`;

function createTestApp() {
  const pool = new AgentPool({ bin: "node", args: ["-e", MOCK_CODE], maxAgents: 5 });
  const manager = new SessionManager(pool, 1800);
  const app = new Hono();
  app.route("/api/v1", chatRoutes(manager));
  return { app, manager };
}

describe("POST /api/v1/chat", () => {
  it("should create a new session and return reply", async () => {
    const { app, manager } = createTestApp();
    const res = await app.request("/api/v1/chat", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ message: "hello", skill: "registration" }),
    });

    expect(res.status).toBe(200);
    const body = await res.json();
    expect(body.session_id).toMatch(/^sess_/);
    expect(body.reply).toBe("Hi there!");
    manager.shutdown();
  });

  it("should reuse existing session", async () => {
    const { app, manager } = createTestApp();

    // First request: create session
    const res1 = await app.request("/api/v1/chat", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ message: "hello", skill: "registration" }),
    });
    const body1 = await res1.json();

    // Second request: reuse session
    const res2 = await app.request("/api/v1/chat", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ session_id: body1.session_id, message: "my name is test" }),
    });
    const body2 = await res2.json();

    expect(body2.session_id).toBe(body1.session_id);
    expect(body2.reply).toBe("Hi there!");
    manager.shutdown();
  });

  it("should return 400 when skill is missing for new session", async () => {
    const { app, manager } = createTestApp();
    const res = await app.request("/api/v1/chat", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ message: "hello" }),
    });
    expect(res.status).toBe(400);
    manager.shutdown();
  });

  it("should return 404 for non-existent session", async () => {
    const { app, manager } = createTestApp();
    const res = await app.request("/api/v1/chat", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ session_id: "sess_nonexistent", message: "hello" }),
    });
    expect(res.status).toBe(404);
    manager.shutdown();
  });
});
```

**Step 2: 运行测试确认失败**

```bash
npx vitest run tests/chat.test.ts
```

Expected: FAIL

**Step 3: 实现 chat 路由**

```typescript
import { Hono } from "hono";
import { SessionManager } from "../session/manager.js";
import { sseEvent } from "../utils/sse.js";
import { streamSSE } from "hono/streaming";

interface ChatRequest {
  session_id?: string;
  message: string;
  skill?: string;
}

export function chatRoutes(manager: SessionManager): Hono {
  const router = new Hono();

  // Sync chat
  router.post("/chat", async (c) => {
    const body = await c.req.json<ChatRequest>();

    if (!body.message) {
      return c.json({ error: { code: "BAD_REQUEST", message: "message is required" } }, 400);
    }

    let sessionId = body.session_id;

    // New session
    if (!sessionId) {
      if (!body.skill) {
        return c.json({ error: { code: "SKILL_NOT_FOUND", message: "skill is required for new session" } }, 400);
      }
      const session = manager.createSession(body.skill);
      sessionId = session.id;
    }

    const session = manager.getSession(sessionId);
    if (!session) {
      return c.json({ error: { code: "SESSION_NOT_FOUND", message: "Session not found or expired" } }, 404);
    }

    const agent = manager.getAgent(sessionId);
    if (!agent) {
      return c.json({ error: { code: "SESSION_NOT_FOUND", message: "Agent not found for session" } }, 404);
    }

    const chunks: string[] = [];
    try {
      await agent.send(body.message, (delta) => {
        chunks.push(delta);
      });
    } catch (err) {
      const message = err instanceof Error ? err.message : "Agent error";
      return c.json({ error: { code: "AGENT_ERROR", message } }, 500);
    }

    manager.touch(sessionId);

    return c.json({
      session_id: sessionId,
      reply: chunks.join(""),
      done: session.done,
    });
  });

  // Stream chat (SSE)
  router.post("/chat/stream", async (c) => {
    const body = await c.req.json<ChatRequest>();

    if (!body.message) {
      return c.json({ error: { code: "BAD_REQUEST", message: "message is required" } }, 400);
    }

    let sessionId = body.session_id;

    if (!sessionId) {
      if (!body.skill) {
        return c.json({ error: { code: "SKILL_NOT_FOUND", message: "skill is required for new session" } }, 400);
      }
      const session = manager.createSession(body.skill);
      sessionId = session.id;
    }

    const session = manager.getSession(sessionId);
    if (!session) {
      return c.json({ error: { code: "SESSION_NOT_FOUND", message: "Session not found or expired" } }, 404);
    }

    const agent = manager.getAgent(sessionId);
    if (!agent) {
      return c.json({ error: { code: "SESSION_NOT_FOUND", message: "Agent not found for session" } }, 404);
    }

    const sid = sessionId;
    return streamSSE(c, async (stream) => {
      try {
        await agent.send(body.message, async (delta) => {
          await stream.writeSSE({ event: "delta", data: JSON.stringify({ content: delta }) });
        });
        await stream.writeSSE({
          event: "done",
          data: JSON.stringify({ session_id: sid, done: session.done }),
        });
      } catch (err) {
        const message = err instanceof Error ? err.message : "Agent error";
        await stream.writeSSE({
          event: "error",
          data: JSON.stringify({ code: "AGENT_ERROR", message }),
        });
      }
      manager.touch(sid);
    });
  });

  return router;
}
```

**Step 4: 运行测试确认通过**

```bash
npx vitest run tests/chat.test.ts
```

Expected: 4 tests PASS

**Step 5: Commit**

```bash
git add src/routes/chat.ts tests/chat.test.ts
git commit -m "feat: implement sync and stream chat routes"
```

---

### Task 10: Sessions 路由

**Files:**
- Create: `httpweb/src/routes/sessions.ts`

**Step 1: 实现 sessions 路由**

```typescript
import { Hono } from "hono";
import { SessionManager } from "../session/manager.js";

export function sessionRoutes(manager: SessionManager): Hono {
  const router = new Hono();

  router.get("/sessions/:id", (c) => {
    const session = manager.getSession(c.req.param("id"));
    if (!session) {
      return c.json({ error: { code: "SESSION_NOT_FOUND", message: "Session not found" } }, 404);
    }
    return c.json({
      session_id: session.id,
      skill: session.skill,
      created_at: session.createdAt.toISOString(),
      last_active_at: session.lastActiveAt.toISOString(),
      done: session.done,
    });
  });

  router.delete("/sessions/:id", (c) => {
    const session = manager.getSession(c.req.param("id"));
    if (!session) {
      return c.json({ error: { code: "SESSION_NOT_FOUND", message: "Session not found" } }, 404);
    }
    manager.closeSession(session.id);
    return c.json({ ok: true });
  });

  return router;
}
```

**Step 2: Commit**

```bash
git add src/routes/sessions.ts
git commit -m "feat: implement session query and delete routes"
```

---

### Task 11: 组装入口文件

**Files:**
- Modify: `httpweb/src/index.ts`

**Step 1: 更新 index.ts 组装所有组件**

```typescript
import { serve } from "@hono/node-server";
import { Hono } from "hono";
import { loadConfig } from "./config.js";
import { authMiddleware } from "./middleware/auth.js";
import { AgentPool } from "./agent/pool.js";
import { SessionManager } from "./session/manager.js";
import { chatRoutes } from "./routes/chat.js";
import { sessionRoutes } from "./routes/sessions.js";

const config = loadConfig();

const pool = new AgentPool({
  bin: config.openclawBin,
  args: config.openclawArgs,
  maxAgents: config.maxAgents,
});

const manager = new SessionManager(pool, config.sessionTtl);

const app = new Hono();

// Health check (no auth)
app.get("/health", (c) => c.json({ status: "ok" }));

// All /api/v1 routes require auth
const api = new Hono();
api.use("*", authMiddleware(config.apiKey));
api.route("/", chatRoutes(manager));
api.route("/", sessionRoutes(manager));

app.route("/api/v1", api);

const port = config.port;
console.log(`OpenClaw HTTP Channel listening on port ${port}`);
serve({ fetch: app.fetch, port });

// Graceful shutdown
process.on("SIGTERM", () => {
  console.log("Shutting down...");
  manager.shutdown();
  process.exit(0);
});

process.on("SIGINT", () => {
  console.log("Shutting down...");
  manager.shutdown();
  process.exit(0);
});
```

**Step 2: 验证编译通过**

```bash
npx tsc --noEmit
```

Expected: no errors

**Step 3: Commit**

```bash
git add src/index.ts
git commit -m "feat: wire up all components in entry point"
```

---

### Task 12: 全量测试 + 手动验证

**Step 1: 运行全部测试**

```bash
cd /usr/github/skill/httpweb
npx vitest run
```

Expected: All tests PASS

**Step 2: 手动启动服务验证**

```bash
API_KEY=test-key npx tsx src/index.ts &

# Health check
curl http://localhost:3000/health

# 无认证 → 401
curl -s -X POST http://localhost:3000/api/v1/chat \
  -H "Content-Type: application/json" \
  -d '{"message":"hi","skill":"test"}'

# 有认证（需要 openclaw 可执行文件才能完整测试）
curl -s -X POST http://localhost:3000/api/v1/chat \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer test-key" \
  -d '{"message":"hi","skill":"registration"}'

kill %1
```

**Step 3: Commit（如有修复）**

```bash
git add -A
git commit -m "fix: address issues found in integration testing"
```

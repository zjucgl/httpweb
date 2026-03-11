# OpenClaw HTTP Channel 插件设计

> 为 OpenClaw 设计一个 HTTP Channel 插件，让外部应用系统通过标准 HTTP API 直接与 OpenClaw Skill 交互，无需经过飞书/钉钉等 IM 中转。

## 决策记录

| 决策项 | 选择 | 理由 |
|--------|------|------|
| 调用方式 | 后端 API | 供外部系统集成 |
| 会话管理 | 插件端管理 | 调用方只需携带 session_id |
| 响应方式 | 同步 + 流式（SSE） | 由调用方通过不同端点选择 |
| 认证方式 | API Key | 简单可靠，适合当前阶段 |
| 技术栈 | Node.js + Hono + TypeScript | 与现有项目一致，Hono 轻量且原生支持 SSE |
| 与 OpenClaw 对接 | 常驻子进程 + stdin/stdout | 复用 OpenClaw 全部能力，性能好 |

---

## 整体架构

```
外部应用系统                        HTTP Channel 插件                    OpenClaw Runtime
┌──────────┐    HTTP Request    ┌─────────────────────┐              ┌──────────────┐
│          │ ──────────────────▶│  Hono HTTP Server   │   stdin/out  │              │
│  调用方   │                    │  ├─ Auth (API Key)  │◀────────────▶│  Agent 进程   │
│          │◀──────────────────│  ├─ Session Manager  │              │  (Skill.md)  │
└──────────┘   JSON / SSE       │  ├─ SSE Adapter     │              │              │
                                │  └─ Agent Pool      │              └──────────────┘
                                └─────────────────────┘
                                         │
                                         ▼
                                ┌─────────────────────┐
                                │   Session Store      │
                                │   (内存 / Redis)      │
                                └─────────────────────┘
```

### 核心组件

| 组件 | 职责 |
|------|------|
| **Hono HTTP Server** | 对外暴露 RESTful API，处理路由和中间件 |
| **Auth 中间件** | 校验 API Key，拒绝未授权请求 |
| **Session Manager** | 管理会话生命周期，维护 session_id 到 Agent 进程的映射 |
| **Agent Pool** | 管理 OpenClaw Agent 子进程池，复用/回收进程 |
| **SSE Adapter** | 将 Agent 的流式输出转为 SSE 事件推送给调用方 |
| **Session Store** | 存储会话状态，默认内存存储，可扩展为 Redis |

---

## API 接口设计

### 基础约定

- Base URL: `/api/v1`
- 认证: `Authorization: Bearer <API_KEY>`
- Content-Type: `application/json`

### 1. 发送消息（同步）

```
POST /api/v1/chat
```

**Request:**
```json
{
  "session_id": "optional-existing-session-id",
  "message": "你好",
  "skill": "registration"
}
```

**Response:**
```json
{
  "session_id": "sess_abc123",
  "reply": "嘿！欢迎来到宁波首场 OpenClaw 虾友会 🦞 ...",
  "done": false
}
```

- `session_id` 不传则自动创建新会话
- `skill` 仅首次创建会话时需要，后续可省略
- `done` 标识对话是否已完结（如报名完成）

### 2. 发送消息（流式 SSE）

```
POST /api/v1/chat/stream
```

**Request:** 同上

**Response:** SSE 流
```
event: delta
data: {"content": "嘿！"}

event: delta
data: {"content": "欢迎来到"}

event: done
data: {"session_id": "sess_abc123", "done": false}
```

### 3. 查询会话状态

```
GET /api/v1/sessions/:session_id
```

**Response:**
```json
{
  "session_id": "sess_abc123",
  "skill": "registration",
  "created_at": "2026-03-11T10:00:00Z",
  "last_active_at": "2026-03-11T10:05:00Z",
  "done": false
}
```

### 4. 关闭会话

```
DELETE /api/v1/sessions/:session_id
```

### 错误格式

```json
{
  "error": {
    "code": "INVALID_API_KEY",
    "message": "Invalid or missing API key"
  }
}
```

| code | HTTP 状态码 | 说明 |
|------|------------|------|
| `INVALID_API_KEY` | 401 | API Key 无效 |
| `SESSION_NOT_FOUND` | 404 | 会话不存在或已过期 |
| `SKILL_NOT_FOUND` | 400 | 指定的 Skill 不存在 |
| `AGENT_BUSY` | 503 | Agent 池已满，稍后重试 |

---

## Agent 进程管理

### Agent Pool

```
AgentPool
├── 进程创建：收到新会话请求时，spawn OpenClaw 子进程并加载指定 Skill
├── 进程复用：同一 session_id 的后续消息路由到同一进程
├── 进程回收：会话关闭或超时（默认 30 分钟无活动）自动 kill 进程
└── 并发上限：可配置最大进程数（默认 20），超出返回 AGENT_BUSY
```

### 与 OpenClaw 进程的通信协议

通过 stdin/stdout 以 JSON Lines（每行一个 JSON）方式通信：

**发送消息给 Agent（写入 stdin）：**
```json
{"type": "message", "content": "你好"}
```

**接收 Agent 回复（读取 stdout）：**
```json
{"type": "delta", "content": "嘿！"}
{"type": "delta", "content": "欢迎来到"}
{"type": "done", "content": ""}
```

- 同步模式：等所有 `delta` 收完 + `done`，拼接后一次性返回
- 流式模式：每收到一个 `delta` 立即通过 SSE 推送

### 进程生命周期

```
创建会话 ──▶ spawn 子进程 ──▶ 消息交互 ──▶ 超时/手动关闭 ──▶ kill 进程
                │                 │
                │                 ▼
                │          30 分钟无活动
                │                 │
                ▼                 ▼
          加入 Pool 映射     从 Pool 移除
```

### 关键配置项

| 配置 | 默认值 | 说明 |
|------|--------|------|
| `MAX_AGENTS` | 20 | 最大并发 Agent 进程数 |
| `SESSION_TTL` | 1800s | 会话空闲超时时间 |
| `OPENCLAW_BIN` | `openclaw` | OpenClaw CLI 可执行文件路径 |
| `OPENCLAW_ARGS` | `[]` | 启动 Agent 时的额外参数 |

---

## 数据流走查（报名助手示例）

```
1. 调用方首次发消息
   POST /api/v1/chat  { "message": "你好", "skill": "registration" }
        │
        ▼
2. Auth 中间件校验 API Key ✓
        │
        ▼
3. SessionManager 发现无 session_id，创建新会话 sess_abc123
        │
        ▼
4. AgentPool.spawn("registration")
   → 子进程: openclaw --skill registration
        │
        ▼
5. 写入 stdin: {"type":"message","content":"你好"}
        │
        ▼
6. OpenClaw Agent 执行 SKILL.md，生成欢迎语
        │
        ▼
7. 读取 stdout: {"type":"delta","content":"嘿！欢迎..."} ... {"type":"done"}
        │
        ▼
8. 返回: { "session_id":"sess_abc123", "reply":"嘿！欢迎...", "done":false }

---

9. 调用方第二次发消息
   POST /api/v1/chat  { "session_id":"sess_abc123", "message":"我叫张三" }
        │
        ▼
10. SessionManager 查找 sess_abc123 → 已有 Agent 进程
        │
        ▼
11. 写入 stdin: {"type":"message","content":"我叫张三"}
        │
        ▼
12. Agent 回复询问职业
        │
        ▼
13. 返回: { "session_id":"sess_abc123", "reply":"张三你好！...职业？", "done":false }

... 继续对话直到报名完成 ...

14. Agent 调用飞书多维表格写入，返回确认
        │
        ▼
15. 返回: { "session_id":"sess_abc123", "reply":"✅ 报名成功！...", "done":true }
```

### 异常处理

| 场景 | 处理方式 |
|------|---------|
| Agent 进程崩溃 | 返回 500，SessionManager 清理该会话，调用方可重新创建 |
| Agent 响应超时（60s） | 返回 504，进程保留，调用方可重试 |
| 会话过期后再请求 | 返回 404 SESSION_NOT_FOUND，调用方需新建会话 |
| 并发请求同一会话 | 排队处理，同一会话同一时刻只处理一条消息 |

---

## 项目结构

```
httpweb/
├── package.json
├── tsconfig.json
├── .env.example
├── src/
│   ├── index.ts              # 入口，启动 Hono 服务
│   ├── config.ts             # 配置加载
│   ├── routes/
│   │   ├── chat.ts           # POST /chat 和 /chat/stream
│   │   └── sessions.ts       # GET/DELETE /sessions/:id
│   ├── middleware/
│   │   └── auth.ts           # API Key 校验中间件
│   ├── agent/
│   │   ├── pool.ts           # AgentPool：进程池管理
│   │   ├── process.ts        # AgentProcess：单个子进程封装
│   │   └── protocol.ts       # JSON Lines 协议定义
│   ├── session/
│   │   ├── manager.ts        # SessionManager：会话生命周期管理
│   │   └── store.ts          # SessionStore：内存存储
│   └── utils/
│       └── sse.ts            # SSE 响应工具函数
└── tests/
    ├── chat.test.ts
    ├── session.test.ts
    └── agent-pool.test.ts
```

### 依赖

| 包 | 用途 |
|---|------|
| `hono` | HTTP 框架 |
| `@hono/node-server` | Node.js 适配器 |
| `nanoid` | 生成 session_id |
| `vitest` | 测试框架 |
| `typescript` | 类型支持 |

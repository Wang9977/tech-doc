# OpenClaw 技术架构与实现原理

> 固定提交：[`c166565954237439d4dce60de7e899e8a58e51ca`](https://github.com/openclaw/openclaw/tree/c166565954237439d4dce60de7e899e8a58e51ca)
>
> 源码包版本：`2026.12.4`；分析日期：2026-12-08。
>
> 方法：核心源码调用链跟踪、代表性扩展与客户端实现分析、协议和数据库结构核对、相关测试断言阅读。本次不包含模型联调、渠道联调、端到端运行、构建或性能测试。

## 1. 架构结论

**OpenClaw 是以 Gateway 为控制平面，以 Session 为执行与状态边界，以可替换 Agent harness 驱动任务，并通过插件扩展渠道、模型和工具的自部署助手系统。**

不能仅用“聊天机器人 + 一个 LLM API”概括它，也不能反向将其描述为所有组件都独立部署的微服务集群。更准确的说法是：

- **代码组织**：多包 monorepo，TypeScript 核心、共享协议与执行包、插件、Web UI、原生应用和部分 Rust 组件共同组成。
- **核心运行形态**：长生命周期 Gateway，管理连接、身份、会话、插件、调度和执行生命周期。
- **执行形态**：内建执行与原生 harness 路径并存；另有节点、执行 worker 和 placement 机制，是否使用取决于配置和目标环境。
- **数据形态**：默认 SQLite；指定的数据族可使用 PostgreSQL，同时仍有本地状态/anchor 等角色，不能假设切换后所有文件都消失。
- **扩展方式**：能力由稳定契约和注册表接入，不是每增加一个功能都修改主入口。
- **信任形态**：一个 Gateway 是共享信任域；应用权限与操作系统隔离是不同层次。

## 2. 版本事实与技术栈

| 项目 | 固定快照中的事实 | 依据 |
| --- | --- | --- |
| 核心语言与运行时 | TypeScript、ESM、Node；`engines.node` 为 `>=24.16.0 <25 || >=26.1.0` | [根 package.json](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/package.json) |
| 包管理 | `pnpm@12.15.0`，工作区多包组织 | [根清单](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/package.json)、[工作区配置](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/pnpm-workspace.yaml) |
| CLI | `openclaw` bin 指向 launcher，后续进入 CLI 分发与命令运行时 | [launcher](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/openclaw.mjs)、[entry](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/entry.ts) |
| Gateway 通信 | HTTP + WebSocket，`ws` 依赖；默认端口 `18789` | [启动入口](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/gateway/server.ts)、[WS 适配](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/gateway/server/ws-connection.ts) |
| 协议 | TypeBox 定义 schema，导出静态类型与运行时校验契约 | [frames.ts](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/packages/gateway-protocol/src/schema/frames.ts) |
| Agent 核心 | 仓库内的 `@openclaw/agent-core`；依赖工作区 AI 与 LLM 契约包 | [agent-core 清单](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/packages/agent-core/package.json)、[loop 实现](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/packages/agent-core/src/agent-loop.ts) |
| 模型适配 | `@openclaw/ai` 提供 provider adapters 和 streaming runtime | [AI 包声明](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/packages/ai/package.json) |
| Web UI | SolidJS 与 Vite，依赖共享 gateway-client / gateway-protocol | [UI 清单](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/ui/package.json) |
| 数据库 | SQLite 默认；支持指定数据族的 PostgreSQL 适配 | [引擎契约](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/infra/database-engine/contract.ts)、[适配器](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/infra/database-engine/adapters.ts) |
| 移动客户端 | Android Kotlin、iOS Swift，节点命令受平台能力和权限约束 | [Android 分发](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/apps/android/app/src/main/java/ai/openclaw/app/node/InvokeDispatcher.kt)、[iOS 分发](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/apps/ios/Sources/Model/NodeAppModel.swift) |
| Rust 组件 | 仓库存在 gateway-client、node-host、iroh 等 crate；不表示 Gateway 核心用 Rust 重写 | [Cargo 工作区](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/crates/Cargo.toml) |

**版本敏感提醒**：本版不能写成“Web UI 用 React”“主链路仍全部依赖外部 Pi 包”“所有会话只写 JSONL”“默认主并发固定为 4”。这些都不能从当前实现得出。

## 3. 整体架构

```mermaid
flowchart TB
    U[Users]
    UI[Control UI / CLI / TUI / Native Apps]
    CH[Channel Plugins]
    DEV[Paired Device Nodes]

    subgraph GW[Gateway Control Plane]
        NET[HTTP / WebSocket Transport]
        AUTH[Authentication / Pairing / Operator Admission]
        ROUTE[Routing / Session Resolution]
        CTRL[Session Controller / Queues / Run Lifecycle]
        REG[Plugin Registry / Scheduler / Events]
        PLACE[Execution Placement]
    end

    subgraph EX[Execution Layer]
        HARNESS[Agent Harness Selection]
        BUILTIN[OpenClaw Agent Loop]
        NATIVE[Native Harness Plugins]
        TOOLS[Admitted Tools / MCP / Browser]
        WORKER[Optional Worker Execution]
    end

    DB[(State / Agent Databases)]
    WS[(Workspace / Memory / Artifacts)]
    MODEL[Configured Model Providers]
    OUT[Outbound Delivery / Recovery]

    U --> UI
    U --> CH
    UI <--> NET
    CH --> ROUTE
    NET --> AUTH
    AUTH --> ROUTE
    ROUTE --> CTRL
    REG --> CTRL
    CTRL --> PLACE
    PLACE --> HARNESS
    PLACE -. configured destination .-> WORKER
    HARNESS --> BUILTIN
    HARNESS --> NATIVE
    BUILTIN <--> MODEL
    NATIVE <--> MODEL
    BUILTIN <--> TOOLS
    NATIVE <--> TOOLS
    WORKER --> BUILTIN
    TOOLS <--> DEV
    CTRL <--> DB
    BUILTIN <--> DB
    TOOLS <--> WS
    BUILTIN --> OUT
    NATIVE --> OUT
    OUT --> CH
    CTRL --> NET
```

图中是职责和数据流，不表示每个框都是独立进程，也不表示每个工具在每个 harness 下都可用。外部渠道通过自己的适配器执行准入，不是把所有渠道消息伪装成一次未经验证的 WebSocket 请求。

### 3.1 五类边界

| 边界 | 所有者/关键对象 | 主要职责 |
| --- | --- | --- |
| 连接边界 | Gateway transport / connection | 握手、身份、连接生命周期、协议帧、背压与关闭 |
| 请求权限边界 | Operator admission / TurnGrant | 把来源、角色和策略归并为本次执行的权限 |
| 会话边界 | Session Controller / SessionManager | 输入序列化、停止、分支、生命周期、历史与写入一致性 |
| 执行边界 | Harness / placement / tool runtime | 选择引擎与执行位置，驱动推理和工具，处理取消与终态 |
| 持久化与交付边界 | 数据库 owner / outbound owner | 原子状态提交、派生投影、对外发送、回执与恢复 |

## 4. 源码地图与模块职责

| 目录 | 职责 | 阅读重点 |
| --- | --- | --- |
| [src/cli/](https://github.com/openclaw/openclaw/tree/c166565954237439d4dce60de7e899e8a58e51ca/src/cli) | 命令注册、启动参数、profile 与运行入口 | launcher 与重型命令逻辑分离 |
| [src/gateway/](https://github.com/openclaw/openclaw/tree/c166565954237439d4dce60de7e899e8a58e51ca/src/gateway) | kernel、协议接入、方法路由、身份、设备、共享、placement | 控制面中心，不只是一个 WS server |
| [src/auto-reply/](https://github.com/openclaw/openclaw/tree/c166565954237439d4dce60de7e899e8a58e51ca/src/auto-reply) | 渠道入站到回复的编排 | 去重、上下文、队列、执行、回送与审计 |
| [src/routing/](https://github.com/openclaw/openclaw/tree/c166565954237439d4dce60de7e899e8a58e51ca/src/routing) | Agent 绑定与会话键解析 | 确定性路由，而非 LLM 路由 |
| [src/sessions/](https://github.com/openclaw/openclaw/tree/c166565954237439d4dce60de7e899e8a58e51ca/src/sessions) | 会话控制器、mailbox、停止、输入生命周期 | 同一物理会话的执行所有权 |
| [src/agents/](https://github.com/openclaw/openclaw/tree/c166565954237439d4dce60de7e899e8a58e51ca/src/agents) | 执行准备、harness、模型回退、工具、prompt、子任务 | 区分逻辑 turn、模型 attempt 和工具调用 |
| [packages/agent-core/](https://github.com/openclaw/openclaw/tree/c166565954237439d4dce60de7e899e8a58e51ca/packages/agent-core) | 内建 Agent 状态机和通用消息/工具契约 | 模型—工具循环的实际实现 |
| [packages/ai/](https://github.com/openclaw/openclaw/tree/c166565954237439d4dce60de7e899e8a58e51ca/packages/ai) | Provider 适配与流处理 | 跨模型 API 的协议差异 |
| [packages/gateway-protocol/](https://github.com/openclaw/openclaw/tree/c166565954237439d4dce60de7e899e8a58e51ca/packages/gateway-protocol) | 对外协议 schema 与类型 | 请求、响应、事件及能力声明 |
| [src/context-engine/](https://github.com/openclaw/openclaw/tree/c166565954237439d4dce60de7e899e8a58e51ca/src/context-engine) | 上下文引擎契约、选择与生命周期 | assemble、compact、afterTurn 等 |
| [src/state/](https://github.com/openclaw/openclaw/tree/c166565954237439d4dce60de7e899e8a58e51ca/src/state) / [src/config/sessions/](https://github.com/openclaw/openclaw/tree/c166565954237439d4dce60de7e899e8a58e51ca/src/config/sessions) | 状态、会话数据库与事务操作 | 数据主权、writer claim、schema、投影 |
| [src/infra/database-engine/](https://github.com/openclaw/openclaw/tree/c166565954237439d4dce60de7e899e8a58e51ca/src/infra/database-engine) | SQLite / PostgreSQL 抽象 | admission、事务、搜索能力与迁移 |
| [src/plugins/](https://github.com/openclaw/openclaw/tree/c166565954237439d4dce60de7e899e8a58e51ca/src/plugins) / [packages/plugin-sdk/](https://github.com/openclaw/openclaw/tree/c166565954237439d4dce60de7e899e8a58e51ca/packages/plugin-sdk) | 插件发现、加载、注册与契约 | 安装、发现、启用、激活是不同状态 |
| [src/skills/](https://github.com/openclaw/openclaw/tree/c166565954237439d4dce60de7e899e8a58e51ca/src/skills) | 技能来源、目录、快照和运行时刷新 | 按上下文和权限筛选，按需读取 |
| [src/cron/](https://github.com/openclaw/openclaw/tree/c166565954237439d4dce60de7e899e8a58e51ca/src/cron) / [src/infra/outbound/](https://github.com/openclaw/openclaw/tree/c166565954237439d4dce60de7e899e8a58e51ca/src/infra/outbound) | 自动化和对外投递 | 执行成功不等于消息已送达 |
| [src/worker/](https://github.com/openclaw/openclaw/tree/c166565954237439d4dce60de7e899e8a58e51ca/src/worker) / [src/node-host/](https://github.com/openclaw/openclaw/tree/c166565954237439d4dce60de7e899e8a58e51ca/src/node-host) | 执行进程、节点与相关传输 | 进程生命周期、能力和执行放置 |
| [extensions/](https://github.com/openclaw/openclaw/tree/c166565954237439d4dce60de7e899e8a58e51ca/extensions) | 渠道、browser、memory 等能力插件 | 核心越来越多地提供契约而不是硬编码能力 |
| [ui/](https://github.com/openclaw/openclaw/tree/c166565954237439d4dce60de7e899e8a58e51ca/ui) / [apps/](https://github.com/openclaw/openclaw/tree/c166565954237439d4dce60de7e899e8a58e51ca/apps) | Web 和原生客户端 | 共用 Gateway 契约，平台实现并不等价 |

## 5. 启动原理：从 CLI 到可服务的 Gateway

关键入口：S01–S03。

### 5.1 Launcher 与 CLI 启动

[openclaw.mjs](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/openclaw.mjs) 是包声明中的 CLI 入口，[src/entry.ts](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/entry.ts) 处理运行时检查、profile、平台 argv、启动跟踪、更新/launcher 转交和后续 CLI 分发。该提交还保留兼容入口；不能把某个历史入口文件等同于全部启动逻辑。

这种分层把快速命令路径和完整 Gateway 依赖图分开，避免 `--version` 等轻量命令无条件加载渠道、数据库和 Agent。

### 5.2 Gateway 的三个主要层次

1. **`startGatewayServer`**：安装数据库进程角色与引擎选择，初始化 SQLite runtime，取得 Gateway 状态所有权/锁，将失败与关闭纳入清理流程。
2. **`createGatewayKernel`**：创建统一 `GatewayScheduler`，准备配置、插件 metadata/registry、核心状态和请求运行时；此层不直接负责创建 HTTP listener。
3. **`startGatewayServerCore`**：组合 kernel 与 HTTP transport，附着传输，完成启动，将部分 sidecar/后台工作延迟到 ready 后释放，并返回关闭句柄。

重要区别：

- “端口已监听”不等于全部请求运行时和 sidecar 已准备完成，源码区分 readiness 与 `startupSettled`。
- 关闭不仅是 `server.close()`；需要停止新工作准入、处理在途执行、释放插件和数据库资源、收敛子进程，再释放所有权。
- 一个状态目录受其 owner/锁约束；同机可使用独立 profile、状态和端口运行不同实例，不应粗略写成“一台机器绝不能有多个 Gateway”。
- 失败清理未完成时，不应把仍被占用的状态宣布为已完全释放。

## 6. Gateway 协议与连接管理

关键证据：S04–S06。

### 6.1 通信模型

主控制协议使用 WebSocket JSON 文本帧。它不是标准 JSON-RPC 2.0，而是自有的请求、响应与事件封套。

```json
{"type":"req","id":"r1","method":"health","params":{}}
```

```json
{"type":"res","id":"r1","ok":true,"payload":{}}
```

```json
{"type":"event","event":"presence","payload":{},"seq":1}
```

以上只展示封套形状；`payload` 的实际内容由对应方法/事件 schema 决定。

### 6.2 握手过程

1. 建立物理连接后，Gateway 发出 `connect.challenge`，包含 nonce。
2. 客户端首个请求必须完成 `connect`，携带协议版本范围、客户端信息及需要的认证/设备数据。
3. 根据接入模式处理 token、password、device token、可信代理或其他被支持的身份来源；并非所有部署同时启用所有模式。
4. 设备配对、签名和权限准入通过后，返回 `hello-ok`，包含协议版本、server 信息、功能发现、状态快照、认证结果和策略。
5. 随后才进入已认证请求分发，方法注册表和权限层仍决定每次请求是否可执行。

`ConnectParamsSchema` 中可见 `role`、`scopes`、`caps`、`commands`、`device` 与 `auth`。**客户端声明某项 capability 或 scope，不等于服务端无条件授予权限。**

### 6.3 为什么请求和事件分开

- 请求/响应提供可关联的调用结果。
- 事件用于流式输出、presence、状态和任务变化。
- 长任务可以先返回 accepted/runId，再异步产生输出与终态；不能把 accepted 当作执行成功。
- 官方架构契约指出事件流不作为可无限重放的日志，客户端遇到缺口应重新读取状态。持久化历史、运行结果和传输事件是不同层次。

### 6.4 协议契约的价值

TypeBox schema 同时约束数据形状并导出 TypeScript 类型；共享 protocol/client 包让 Web、CLI 与原生客户端围绕同一契约工作。类型只覆盖结构，不替代身份认证、会话访问控制、外部副作用和业务状态机。

## 7. 主链路：一条消息怎样变成回复

### 7.1 两类入口，不能混为一条函数链

**渠道消息入口**：

```text
渠道 SDK/事件
  -> 渠道插件进行来源、配对、群组/线程及去重等处理
  -> 规范化消息与目标会话
  -> 宿主 reply dispatcher
  -> dispatchReplyFromConfig
  -> 执行准备、队列/会话控制、Agent 运行
  -> 渠道格式化与出站投递
```

Telegram 的 [bot-message-dispatch-reply.ts](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/extensions/telegram/src/bot-message-dispatch-reply.ts) 直接引用宿主 `dispatchReplyWithBufferedBlockDispatcher`，而宿主 [dispatch-from-config.ts](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/auto-reply/reply/dispatch-from-config.ts) 将流程拆为 gather、delivery/context、operation、route、execution 和 finalize/audit。

**Gateway `agent` RPC 入口**：

```text
已认证 Gateway 请求
  -> agentRunHandler：schema、附件与请求前置检查
  -> createAgentTurnService().startTurn
  -> 去重、路由、会话存储、内容与准入准备
  -> startAgentRunExecution
  -> dispatchAgentRunFromGateway
  -> agentCommandFromGatewayIngress / agentCommand 路径
  -> runEmbeddedAgentAttempt
  -> runEmbeddedAgentEntry
```

这些是关键链路节点，中间存在媒体、身份和生命周期适配层，并非列表中相邻节点都互相直接调用。WebChat 另有 `chat.*` 入口，不能把整个 Web UI 的所有发送实现都直接称为 `agent` RPC。

依据：S07–S12，以及 [chat 方法入口](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/gateway/server-methods/chat.ts)。

### 7.2 内建 OpenClaw 执行路径

```mermaid
sequenceDiagram
    participant C as Caller / Channel
    participant G as Gateway / Reply Orchestrator
    participant S as Session Controller
    participant H as Harness / Model Preparation
    participant L as OpenClaw Agent Loop
    participant M as Model Provider
    participant T as Admitted Tools
    participant D as Persistent Store / Delivery

    C->>G: input + source identity
    G->>G: validate / dedupe / route / admit
    G-->>C: accepted or queued status where applicable
    G->>S: reserve ordered session input
    S->>H: admit turn / acquire global capacity
    H->>D: claim writer / read transcript
    H->>H: context + skills + tools + model/auth
    H->>L: run built-in harness
    loop until terminal outcome
        L->>M: assembled request
        M-->>L: text deltas / tool calls
        L-->>G: progress and lifecycle events
        opt tool calls admitted
            L->>T: validate and execute
            T-->>L: tool result
            L->>D: append results under writer ownership
        end
    end
    L-->>G: terminal result + usage / error
    G->>D: persist outcome / deliver final reply
    D-->>C: reply through selected surface
    G->>S: settle input / release ownership
```

图描述内建路径，不能推断所有原生 harness 都使用同一个模型流解析器或同一套工具实现。

### 7.3 运行身份必须分清

| 标识/对象 | 含义 | 为什么不能混用 |
| --- | --- | --- |
| `agentId` | 配置/运行中的助手身份 | 不代表一次对话或一次模型请求 |
| `sessionKey` | 路由与逻辑会话寻址 | 同一个键可能经历 reset、分支或物理身份变化 |
| `sessionId` | 具体会话实例/历史窗口身份 | 用于防止旧请求写入新实例 |
| `runId` | 一次运行的跟踪身份 | 用于进度、等待、取消与结果观察 |
| `idempotencyKey` | 客户端重试和去重的语义输入 | 不能代替所有下游 API 的事务幂等 |
| writer claim / lifecycle revision | 当前写入者与生命周期约束 | 防止已失效执行在 reset、重试或交接后污染状态 |

## 8. 路由原理：决定哪个 Agent 处理、落入哪个会话

关键实现：`resolveAgentRoute`，S13。

### 8.1 匹配规则是确定性的

当前代码依次尝试以下层级：

1. 精确 peer；
2. parent peer，例如线程父级；
3. peer kind 通配；
4. guild + roles；
5. guild；
6. team；
7. account；
8. channel；
9. 解析配置中的默认 Agent 或兼容路径。

同一层内候选保留源码配置顺序，并检查复合 scope 约束；并非“任意一个字段匹配就命中”。代码为 channel/account/peer 等建立索引，避免每条消息都无差别扫描全部绑定。

默认解析可能因配置缺失或歧义要求明确选择 Agent，不能承诺任何无绑定消息都静默进入一个隐式 `main`。

### 8.2 Agent 路由与 Session 范围是两步

选中 Agent 后，`buildAgentSessionKey` 再结合 channel、account、peer、`dmScope`、`groupScope`、identity links 等构造会话。

当前路由函数在未显式传入时使用：

- `dmScope`：配置值，否则 `"main"`；
- `groupScope`：配置值，否则 `"per-group"`。

这里是该解析函数的默认，不代表所有 onboarding 或渠道适配都不可能传入更具体的策略。团队部署尤其应显式设计私聊是否共享上下文，不能假设“每个发送者天然独占整个 Agent”。

### 8.3 设计意义

路由解决“请求归谁处理”，会话范围解决“和谁共享历史”。二者共同支持个人/工作分离、多账号和多 Agent，但本身不构成 OS 权限隔离。

## 9. 并发原理：会话串行，全局受限并行

关键实现：S14–S16。

### 9.1 为什么不能只靠一个全局队列

- 所有请求完全串行，会让无关会话互相阻塞。
- 同一会话完全并行，会使历史、工具结果、模型运行和 reset 发生冲突。

OpenClaw 先以物理会话身份进入 **Session Controller mailbox**，取得本轮执行权，再进入全局 lane/容量控制。CLI、内建 runtime 和原生 runtime 共享该会话控制语义，避免切换执行引擎后绕过会话串行。

`createEmbeddedRunLaneController` 中可以看到 `enqueueSession`、`enqueueGlobal`、writer claim、placement、取消与 watchdog 的组合；这不是简单的一次 `Promise.all()`。

### 9.2 三类并发预算

| 层次 | 当前含义 |
| --- | --- |
| 会话 turn | 同一物理会话由控制器串行取得执行权 |
| 顶层运行 | `agents.defaults.maxConcurrent`；未设置时为 `max(8, availableParallelism() * 4)` |
| 普通子 Agent | 按直接发起/控制会话的预算计算，`subagents.maxConcurrent` 默认 8 |

默认还定义了子 Agent 深度、活跃子任务等其他限制。不能把“主并发 8 起步”和“一个任务能无限派生子 Agent”混为一谈，也不能从并发上限推导吞吐量。

### 9.3 新消息遇到正在运行的任务

官方队列契约包含：

| 模式 | 语义 |
| --- | --- |
| `steer` | 尝试在兼容运行时的边界注入指导；不能接收时等待当前任务结束 |
| `followup` | 当前任务结束后，每条输入作为后续 turn 执行 |
| `collect` | 在身份、路由、授权与设置兼容时合并后续输入 |
| `interrupt` | 中止当前任务，再执行最新输入，不是回滚已发生的外部副作用 |

当前官方说明的普通入站默认通常为 `steer`，Slack DM 特例为 `followup`；Discord 等还有协作和 durable ingress 的额外规则。某些独占生命周期的 durable 输入不能被任意 collect。详细使用契约见 [队列说明](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/docs/concepts/queue.md)。

### 9.4 不同层次的“队列”不能混为一谈

- mailbox：决定哪个输入占有会话；
- global lane：控制运行容量；
- 数据库 writer queue：顺序提交状态；
- outbound queue：控制对外投递与恢复。

看到 `queueDepth = 0` 不代表没有等待：请求可能正等待全局容量、writer 或 placement。

## 10. Agent 原理：harness、上下文与模型—工具循环

### 10.1 先区分三层选择

| 层次 | 决定什么 | 代表实现 |
| --- | --- | --- |
| Model / provider | 调用哪个模型服务、路由和认证 | [模型候选与回退](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/agents/model-fallback-runner.ts) |
| Agent harness | 谁负责驱动本次 Agent 执行 | [harness 选择](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/agents/embedded-agent-runner/run/model-harness.ts)、[harness 契约](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/agents/harness/types.ts) |
| Execution placement | 本轮实际在哪个环境运行 | [placement 准入](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/agents/session-placement-admission.ts)、[Gateway placement 组合](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/gateway/server-worker-placement-startup.ts) |

所以“同一模型名称”不一定意味着“同一认证来源、同一引擎、同一执行主机”。

### 10.2 逻辑 turn 与模型 attempt

`runEmbeddedAgentEntry` 处理一个逻辑 turn 的候选模型、运行时、上下文引擎 turn 生命周期和最终结果，只让被接受的最终结果推进对应状态。`runWithModelFallback` 管理候选链和失败分类。

`runEmbeddedAgent` 则是内建 embedded 路径的编排入口：准备会话、控制 lane、绑定运行时快照、执行 prepared loop、收敛使用量和终态。不能将这几个函数视为同名包装，或认为模型回退就是从头无条件重放用户任务。

### 10.3 当前请求如何被准备

本轮请求不只是“历史消息 + 用户问题”：

1. 解析 Agent、工作区、实际 session identity 和持久化目标；
2. 取得会话 turn、容量和当前 writer claim；
3. 解析模型路由、认证来源、harness 兼容性和本轮限制；
4. 读取允许的历史，交由 Context Engine 装配；
5. 生成系统 prompt，包括运行上下文、工作区指导、技能、记忆指导、工具清单等；
6. 筛选实际可见/可调用工具，绑定本轮执行上下文；
7. 启动模型流与事件订阅。

### 10.4 内建 Agent loop 的实际状态机

核心代码在 S20，`packages/agent-core/src/agent-loop.ts`：

```text
runAgentLoop
  -> 提交输入，发出 agent_start / turn_start
  -> runLoop
       -> 处理取消、pending input、steering 与 continuation
       -> streamAgentResponse
       -> 识别尚未执行的 toolCall
       -> executeToolCalls / tool groups
       -> 收集 tool result，更新上下文和消息序列
       -> 判断是否仍需模型 continuation
       -> 最终产生 turn/agent 终态
```

关键机制：

- 模型选择工具，宿主工具实现执行；模型本身不会直接读取磁盘或执行 shell。
- 工具结果进入上下文，驱动后续模型决策。
- 允许流式处理和工具批次，不应简化为“先收完整段文本，再每次只执行一个工具”。
- 工具重复保护、取消、执行失败、异步工具和 steering 都影响下一状态。
- “一次 response 完成”不必然表示整个 Agent turn 完成。源码对 `endTurn === false` 和 continuation 有显式处理。
- 出现 error/aborted 时，不能继续分发该响应中未启动的普通工具调用。

这是一种工程化的模型—行动—观察闭环，不需要把它等同于某个固定的自然语言推理提示模板。

### 10.5 原生 harness 不是无条件替代

harness 契约会表达模型归属、认证归属、route support、endpoint/transport overrides 和 host capabilities 等条件。原生运行时若不能保真表达准备好的路由或认证，应通过兼容性契约拒绝或采用允许的回退，不能假装所有引擎都等价。

具体原生引擎的完整内部循环不属于本次逐项深入范围；本文只确认宿主选择、契约与内建路径，并不声称验证了所有第三方引擎。

## 11. 上下文与记忆原理

关键证据：S21–S24、S35–S38。

### 11.1 Prompt 装配

`buildAgentSystemPrompt` 将工具、运行环境、消息渠道、bootstrap/workspace 内容、Skills 与记忆指导等 section 组合起来。实现包含稳定前缀缓存和 section 边界，体现对重复上下文与 prompt cache 稳定性的考虑。

这不意味着所有信息都存在 prompt 中：

- 工具策略的真正执行位于代码；
- 密钥由认证与 secrets 所有者提供；
- 部分工具通过搜索/延迟发现再显露；
- 会话历史由上下文引擎另行选择。

### 11.2 Context Engine

契约包含 `assemble`、`compact`、`ingest`、`afterTurn` 等能力；注册表负责引擎选择、生命周期、兼容性与隔离失效实现。`AssembleResult` 返回实际给模型的消息、token 估计，以及可选 system prompt addition / projection 信息。

必须区分：

```text
持久化历史全集
    != 当前活动分支
    != 本轮装配出的模型消息
    != 模型服务最终计费或报告的 token
```

对于自管 compaction 的引擎，宿主仍保留请求预算准入检查；“插件自己处理上下文”不等于允许发送超过模型窗口的请求。压缩也不是简单删除数据库中的旧聊天记录。

### 11.3 Skills 的按需加载

技能加载器处理来源、优先级、权限/可用性筛选和快照缓存。`buildSkillsSection` 根据 `skills_read`、`skills_search`、可见工具和 prompt surface 决定如何展示目录：

- 有 search 时可以只保留名称或按需搜索；
- 有 read 时可按精确名称读取；
- 没有相应能力时，不应生成虚构的可调用技能。

Skill 是指导与资源，Tool 是执行接口，Plugin 是注册代码，Context Engine 是上下文管理契约；四者不能混用。

### 11.4 长期记忆与派生索引

memory-core 的 `MemoryIndexManager` 按 Agent、工作区、配置和 provider identity 建立/复用索引管理；当前 `src/memory/` 并不是记忆系统全部实现，主要能力在扩展中。

数据流可概括为：

```text
允许的工作区记忆 / 会话来源
  -> 内容读取、分块与来源元数据
  -> 文本索引 + 可配置 embedding / 向量索引
  -> query 的关键词与向量候选
  -> 融合、过滤与重排
  -> 受可见性限制的检索片段
  -> 当前上下文或显式记忆工具结果
```

`mergeHybridResults` 先按 ID 合并 vector/keyword 候选并保留分项分数。其基础融合包含向量与文本的加权项，但文本分数会结合最强向量分数缩放，非文本媒体可能不使用文本信号，还可结合 exact-path、时间衰减、项目和多样性等重排。**不能把完整算法概括成单一 cosine top-k。**

语义分支需要可用 embedding provider 与相应索引能力。显式 keyword-only 路径和完整语义/混合检索不是同一保障；缺少 provider 不应被写成“仍然完整支持向量检索”。

### 11.5 记忆写入与整理

扩展还存在 short-term recall、promotion 和 dreaming/consolidation 的代码。对应流程可将被选内容提升到工作区长期记忆；其专门的 `MEMORY.md` 写入实现包含路径、普通文件、冲突与原子发布约束。

这是**该整理写入路径的约束**，不能推广成“所有工具只能写 `MEMORY.md`”。普通文件工具、其他插件的可写范围由各自契约和权限决定。

历史、recall、长期记忆文件、embedding cache 和派生索引有不同生命周期。备份、遗忘、删除与权限变更也不能只处理其中一个层次。

## 12. 状态持久化与一致性

关键证据：S25–S29。

### 12.1 当前主要存储角色

以下是默认 SQLite 布局中的主要角色，不是穷尽所有文件：

| 角色 | 默认路径/结构 | 内容及注意点 |
| --- | --- | --- |
| 共享状态 | `<state-root>/state/openclaw.sqlite` | 配对、审计、配置状态、ingress、部分投递/运行协调等 |
| Agent 数据 | `<state-root>/agents/<agentId>/agent/openclaw-agent.sqlite` | 会话、transcript、参与者、记忆索引等 Agent 数据 |
| 工作区 | Agent/项目配置的 workspace | 实际文件、指导与长期记忆等 |
| 平台/插件状态 | 各 owner 定义 | 凭据、浏览器资料、媒体、专用 store 等并非都在同一数据库 |
| daemon 运行 pin | 本地 `control/services.sqlite`，按官方引擎说明 | 即使选择 PostgreSQL 也仍有本地控制状态 |

`state-root` 可配置，不能在所有部署中写死为同一个家目录。

### 12.2 Transcript 不再只是 JSONL

`SessionManager` 明确以数据库 transcript identity 为持久化基础。当前 Agent schema 包含：

- `session_nodes`、`session_windows`；
- `session_participants`、`session_members`；
- `transcript_events`；
- transcript archive/cold archive 与派生结构；
- 记忆与其他运行/界面相关结构。

`transcript_events` 以 `(session_id, seq)` 为主键，存在 `event_json`、`event_zstd`、导航投影等字段和一致性约束。说明当前实现管理的是有分支/窗口与派生视图的事件序列，而不是仅仅向文本文件末尾追加消息。

仓库仍有 JSONL 解析、兼容、导入导出或某些引擎相关路径；**存在 JSONL helper 不足以证明它是当前唯一权威历史源**。

### 12.3 为什么同时需要 mailbox、writer claim 和事务

1. mailbox 保证当前进程内，同一物理会话按规则取得执行权。
2. writer claim 标识当前运行是否仍拥有写入权。
3. lifecycle/session identity 防止 reset 或分支后旧运行写错对象。
4. 数据库事务把“检查当前身份/claim”和“真正提交”放在原子边界中。
5. Gateway owner/锁防止不相容的进程同时拥有同一状态根。

`assertLockedTranscriptWriteAllowed` 会在写入边界检查当前 scope，包括 `expectedLifecycleRevision`、`expectedWriterRunId` 和 owner 等，并在失效时产生明确错误。只在发起请求时检查一次 sessionKey，不能替代提交时的数据一致性约束。

此处的数据/生命周期检查，与“是否重新决定已准入 turn 的角色权限”是两类不同问题。

### 12.4 SQLite / PostgreSQL 抽象

`DatabaseEngineAdapter` 提供连接、事务、schema、错误分类和搜索能力契约。当前可配置 PostgreSQL 的主要数据族为：

```text
state
agent
workboard
logbook
team-reports
```

源码还定义其他内部 family，但不能据此推导它们全部支持 PostgreSQL。

PostgreSQL store admission 需要连接、storeId 与 namespace 等事实，适配器不会仅凭一个字符串连接就跳过 schema/身份约束。官方使用说明还要求注意：

- 切换引擎需要按操作流程迁移并重启，不能只改配置就假设既有数据已搬迁。
- 本地 anchor 仍有用途，备份时应匹配对应服务端存储与本地身份。
- 全文和向量能力由引擎能力及扩展 admission 决定；不应宣称 PostgreSQL 驱动会自动安装所有搜索扩展。
- 数据库引擎支持不等于 Gateway 已具备任意多实例 active-active 或自动跨区容灾。

操作契约见 [数据库引擎说明](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/docs/reference/database-engines.md)；实际适配见 S28–S29。

## 13. 工具、插件、MCP 与浏览器

### 13.1 工具装配与授权

`createOpenClawToolsAsync` 在 preparation scope 中装配工具，组合宿主工具、媒体/设备/会话/调度工具和插件工具，再按配置与执行上下文处理可用性。

`tool-policy.ts` 实现工具名归一化、工具组、allow/deny 和权限集合的组合辅助逻辑。实际可调用性还取决于本轮身份、环境、审批与相应工具 owner；不能把“出现在清单中”当成“随时能执行”。

工具调用至少涉及：

```text
schema / 参数契约
  + 本轮授权与策略
  + 目标数据或环境范围
  + 生命周期与取消
  + 实际工具实现
  + 返回结果与持久化
```

提示词可以指导模型，但不能成为唯一权限控制。

### 13.2 插件加载

当前 loader 明确分离：

1. discovery 与 manifest registry；
2. 配置归一化、默认启用和当前激活状态；
3. 候选筛选、模块加载、准备和注册；
4. capability/contribution 投影；
5. registry 激活、实例保留/替换与关闭。

模块加载是按需要进行的，禁用插件或只读发现路径不应无条件启动全部宿主服务。由此可见：

- 安装目录存在，不等于已启用；
- manifest 可见，不等于运行时代码已执行；
- 插件加载成功，不等于某个外部账号凭据健康；
- 同仓库插件，不等于核心 npm 包一定包含其全部运行时依赖。

第三方插件是执行代码，必须按其真实宿主权限评估，而不是把它当作一段安全的 Markdown。

### 13.3 MCP 在架构中的位置

工具装配、harness 和 bundle 代码中有 MCP tool catalog 与对应适配。MCP 是外部能力连接路径之一，不是 Gateway WebSocket 协议的同义词，也不是所有核心工具都必须经过 MCP。

原生 harness 对工具暴露方式和认证归属存在差异；本次不声称分析了所有外部 MCP server 的隔离实现与行为。

### 13.4 浏览器是插件化执行能力

当前源码在 [extensions/browser/](https://github.com/openclaw/openclaw/tree/c166565954237439d4dce60de7e899e8a58e51ca/extensions/browser) 注册 Browser tool，而不是在核心目录里硬编码全部浏览器实现。

需要区分：

- 专用 managed browser/profile；
- 显式附着已存在的浏览器；
- Chrome extension/native host 等接入路径；
- 桌面应用自身嵌入的浏览标签。

`createAttachedBrowserToolRuntime` 的 attach-only 路径校验 loopback CDP URL，构造 `attachOnly: true` profile，并隔离其他 profiles 和 relay token。它不会因为附着失败就隐式借用其他 host 浏览器运行时。这是一个具体实现边界，不代表所有浏览器路径都只能连接 loopback。

浏览器共享登录态会扩大实际操作权限；SSO、2FA、验证码和关键提交仍可能需要人工介入。

## 14. 节点与 Worker：两种不同的远端能力

### 14.1 Device node

node 通过能力声明与命令接收机制暴露设备操作，例如相机、位置和屏幕。Gateway 根据节点注册、权限和当前连接调用能力。

Android `InvokeDispatcher` 以命令表分发，并有 capability 广告与 gate；iOS `NodeAppModel.handleInvoke` 对后台命令、相机开关和服务调用进行前置限制。**节点在线不等于所有命令当前可用。**

### 14.2 Execution worker / placement

worker 用于把 Agent 或相关执行放到选定环境中，关注的不只是“执行一条 node 命令”，还包括：

- 会话放置记录与执行 identity；
- workspace 准备、转移和恢复；
- 运行时与模型准备；
- 工具与 transcript/event 回传；
- 停止、回收、重连和在途工作清理。

Gateway 的 placement runtime 组合这些 owner；worker-only 入口有自己的 supervisor/IPC 生命周期，supervisor 结束后要收敛其执行，而不是简单放任一个脱离管理的进程继续运行。

`cloudWorkers.requiredProfile` 还有强制目标策略：限制执行覆盖、禁止不符合要求的本地路径或无会话 helper。说明 placement 是准入策略的一部分，而不只是优化开关。

### 14.3 不应做的推断

- 不应因为存在 worker 就宣称默认部署是分布式集群。
- 不应因为存在 node 就宣称该设备已运行完整 Gateway。
- 不应把 worker 进程隔离、容器沙箱、应用角色和不可信租户隔离当成同一保障。

依据：S30–S33、S39–S40。

## 15. 自动化与主动执行

关键证据：S17–S18。

### 15.1 调度器与任务服务分工

- `GatewayScheduler` 是 Gateway 级 wakeup 所有者，管理注册任务、下一次唤醒、取消、scope 与关闭 join。
- `CronService` 是有状态任务服务门面，委托加锁的 lifecycle/read/mutation/run 操作。
- 持久化 store 保存任务事实和 deadline，启动时由任务 owner 重建调度；不能把内存 timer 当作可靠任务存储。

调度器处理墙钟与单调时间、休眠后的 late wake 和周期任务不重入等问题。官方架构契约说明会合并错过的 tick，而不是将每个错过周期都无条件追跑。

### 15.2 执行目标与投递分离

Cron 类型定义包括 main、isolated、current 或指定 session 的执行目标，以及 none、announce、webhook 等投递模式。

类型中明确分离：

- 运行状态；
- completion status；
- delivery status；
- failure notification 与 delivery trace。

因此“Agent 汇总完成但通知失败”是应被表达和观测的真实状态，而不是统一标为任务成功。

### 15.3 自动化不是无限自主授权

任务继承创建与执行语义中的身份/权限条件，按契约进入运行。高权限自动化仍需配置、资源、审批和正确外部凭据。实际创建者政策与恢复规则应查具体 owner，不应仅凭一段 cron prompt 就推断有永久管理员权限。

## 16. 可靠性：回退、幂等、投递与恢复

### 16.1 模型回退

`runWithModelFallback` 解析候选链，过滤操作者可用模型，处理认证 profile、限流、cooldown、上下文适配、失败分类和终止条件。候选失败记录与最终结果是显式对象。

它不是“所有异常都自动再换一家”：

- 用户取消、明确终止和已确认的终态不能随意继续；
- 工具副作用与历史连续性影响是否可重试；
- 不同 harness 是否能继续同一 transcript 必须被确认；
- 所有候选失败要以可观测失败结束，而不是用空字符串伪装成功。

### 16.2 输入幂等与会话写入一致性不同

`createAgentTurnService` 在实际执行前处理 cached replay、in-flight source 与 reservation；既避免同一次客户端重试重复创建运行，也保留终态结果的回放语义。

writer fence 解决的是“旧运行能否写入当前会话”，不是“支付 API 会不会扣两次款”。即使 Gateway 输入去重正确，外部副作用仍需要自己的幂等键或业务确认。

### 16.3 出站投递不是简单 `send()` 一次

outbound recovery 代码管理：

- 排队消息与媒体暂存；
- producer/平台发送 attempt 的所有权；
- 重试与 backoff；
- 确认未发送、结果未知和已发送等状态；
- adapter reconciliation；
- 最终失败、结果持久化与清理。

最能说明取舍的代码是 `canReplayAmbiguousFinalText`：对满足条件的普通 Agent 最终文本，在发送结果模糊且无法核实时，允许受限重发，接受低概率重复以减少丢失回复。

**由此可明确得出：系统没有向任意外部渠道提供普遍的严格 exactly-once 发送保证。** 对外部写操作要按平台能力与业务风险设计幂等，而不是依赖模型“记住已经发过”。

### 16.4 停止和重启不等于回滚

停止可终止模型、排队与受管理的工具/worker 生命周期，但无法自动撤销已经发出的邮件、写入的外部记录或执行完成的命令。重启恢复依赖持久化输入、运行和投递事实；显式 Stop/interrupt 的终态不应被当作普通中断继续执行。

重启具体语义见 [官方恢复契约](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/docs/gateway/restart-recovery.md)。本次未进行进程崩溃注入或渠道发送故障实测。

## 17. 权限与信任模型

本节是架构边界说明，**不是漏洞扫描或安全审计结论**。

### 17.1 分层权限

| 层次 | 约束的问题 |
| --- | --- |
| 网络暴露与来源 | 谁可以建立连接、哪些代理和 origin 被信任 |
| 身份与配对 | 连接、渠道发送者和设备被识别成谁 |
| 方法权限 | 能否调用某个 Gateway 方法 |
| 会话可见性/成员 | 能看、参与或修改哪段会话 |
| Turn admission | 本轮执行被授予什么权限和模型范围 |
| 工具/数据/执行环境 | 具体操作、目标文件、节点和环境是否被允许 |
| OS/容器/主机边界 | 进程最终能接触哪些系统资源 |

### 17.2 当前 TurnGrant 的意义

`decideOperatorAdmission` 汇总来源和角色等事实，生成 admitted run authority；`decideTurnGrant` 将 scopes 映射为冻结的 turn 权限，例如 owner、automations、skill authoring、commands。

这体现“在准入边界决定本轮权限，再在执行期间使用被准入的 authority”的设计。不要把它误写成每个工具都独立猜测当前操作者是谁。

已经准入的工作仍然要遵守 abort、会话生命周期、数据写入 fence 和专门的失去访问权处理；新 turn、手交接、恢复和新权限请求也有各自准入边界。因此“冻结 turn grant”不是“永久保留权限”，更不是允许失效数据任意提交。

### 17.3 共享 Gateway 的信任边界

官方多人说明明确：角色和会话权限是协作护栏，不是对抗性租户隔离。共享工具、插件 JavaScript、MCP、桌面或渠道凭据可能触达同一 agent-owned/shared 资源。

部署建议：

- 个人/可信团队：先以最少工具和明确的会话策略启用；
- 不可信租户：独立 Gateway，并隔离 OS user、主机或虚拟化环境；
- 远端接入：使用受支持的认证、来源策略和安全通道，不直接暴露无认证控制面；
- 高风险工具：在真实 OS 权限边界上限制访问，不能只依赖 prompt。

### 17.4 数据外发

自部署控制数据位置，但不自动使推理、消息渠道、搜索、插件、MCP 或更新检查离线。官方 README 说明默认更新检查和相关遥测；应按实际配置审视外发，而不是以“开源/本地”推导“零外发”。

## 18. 部署形态与运维关注点

### 18.1 部署组合

| 形态 | 组成 | 主要关注点 |
| --- | --- | --- |
| 个人本机 | Gateway + 本地状态 + Web/原生客户端 | 主机权限、休眠、备份、个人浏览器登录态 |
| 常驻服务器 | Gateway + 数据库 + 远程客户端/渠道 | 认证、TLS/VPN、守护、凭据与网络来源 |
| 可信团队共享 | 单一信任域 Gateway + 角色/共享会话 | 会话范围、邀请策略、审计与共享资源 |
| 节点扩展 | Gateway + 已配对设备 | capability、在线状态、系统权限、前后台限制 |
| worker 执行 | Gateway + 配置的执行目标与 workspace | placement、工作区转移、取消、产物与回收 |
| PostgreSQL 数据族 | Gateway + 服务端数据库 + 本地 anchor/控制状态 | 引擎迁移、配套备份、连接模式与 schema |

### 18.2 最小部署检查顺序

1. 核对运行时、包版本和实际源码/发布来源。
2. 先验证本地 Control UI 的只读对话。
3. 确认模型路由和凭据，不将密钥写入文档、日志或共享仓库。
4. 连接一个渠道，验证配对、拒绝、路由和正确线程回送。
5. 在专用测试工作区启用工具，验证允许与拒绝路径。
6. 再引入记忆、browser、节点、worker 和自动化。
7. 测试备份恢复、升级、执行失败与投递失败，而不只测试正常对话。

### 18.3 应关注的诊断维度

- Gateway readiness、连接和认证失败；
- session mailbox 与全局 lane 的不同等待时间；
- 模型 provider、认证、限流与 fallback；
- prompt/context 预算、压缩与 token usage；
- 工具调用结果、审批、取消和重复调用；
- 数据库锁、schema、writer claim 与投影；
- cron 执行状态和 delivery status；
- worker/node 在线、命令拒绝与资源回收；
- 外部平台发送结果未知、重试与最终失败。

以上是从实现推导的观测清单，不代表所有部署默认已有一套完整指标平台。

## 19. 架构取舍与二次开发原则

| 设计 | 收益 | 代价/约束 |
| --- | --- | --- |
| 集中 Gateway 控制面 | 多入口共享身份、会话与生命周期 | 控制面复杂，需要清晰 owner、升级与故障治理 |
| 会话串行 + 全局并行 | 避免同历史写冲突，同时利用模型 I/O 并发 | 单会话长任务仍可能形成等待 |
| 可替换 harness | 复用不同 Agent 引擎 | 认证、路由、工具和 continuation 兼容性复杂 |
| 插件化边缘能力 | 缩小核心职责，独立扩展依赖 | 安装、激活、生命周期和供应链增加成本 |
| 数据库 transcript + 派生投影 | 提供事务、查询、分支和一致性能力 | schema、迁移、索引和恢复更复杂 |
| 长期记忆 + 当前上下文分离 | 避免每次输入全部历史 | 检索遗漏、索引过时和压缩损失需被管理 |
| 受限重试与不确定发送状态 | 更务实地应对网络失败 | 不提供任意外部副作用的严格 exactly-once |
| 一个 Gateway 一个信任域 | 适合个人和可信协作 | 不适合只靠配置实现恶意多租户硬隔离 |

建议扩展时先判断功能属于哪一层：

- 新聊天平台：优先 channel plugin，不复制整套 Agent loop。
- 新模型 API：优先 provider/路由与认证适配。
- 新 Agent 执行引擎：实现 harness 契约，而不是把模型名称当作引擎切换。
- 新业务操作：工具/插件；可复用流程知识则放 Skill。
- 新上下文压缩/选择算法：Context Engine 契约。
- 新执行设备或环境：node capability 或 placement/worker 契约。

应复用既有 owner 的操作和生命周期，不要在插件里创建第二套会话真源、权限判断或投递恢复状态。

## 20. 验证结果与分析边界

### 20.1 本次已完成

- 下载官方仓库并记录完整 commit、包版本、提交时间和许可证。
- 静态追踪 Gateway、渠道回复与 `agent` RPC、会话/队列、内建 Agent loop、harness、上下文与持久化关键路径。
- 核对代表性 Telegram、Slack、browser、memory-core、Android/iOS 与 Web UI 实现。
- 阅读协议 schema、当前数据库 schema 和相关测试断言。
- 校验交付文档的本地链接、固定源码链接、源码行号边界、关键符号和分析基线，并确认上游工作树无本次修改。

### 20.2 本次没有做

- 没有执行 OpenClaw 构建、单元测试或端到端测试。
- 没有启动 Gateway、onboarding、浏览器控制或节点服务。
- 没有调用真实模型、聊天账号、付费 API 或设备。
- 没有对插件市场包、全部 provider 和所有原生 harness 逐项联调。
- 没有测量吞吐、延迟、资源占用、成本或 SLA。
- 没有对全仓库进行逐文件审计或给出安全审计通过结论。

当前环境 Node 为 `v24.14.0`，低于源码要求；为了完成源码与文档任务，没有擅自升级共享环境或安装依赖。文档可追溯性校验不依赖启动 OpenClaw。

### 20.3 已阅读/可继续运行的代表性测试

以下列举测试契约与回归入口，**不表示本次执行通过**：

| 测试 | 关注点 |
| --- | --- |
| [session-controller.admission.test.ts](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/sessions/session-controller.admission.test.ts) | turn 准入、借用与取消、输入所有权 |
| [agent-loop.responses-continuation.test.ts](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/packages/agent-core/src/agent-loop.responses-continuation.test.ts) | provider 流、提示准备与连续响应 |
| [model-fallback.terminal-boundary.test.ts](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/agents/model-fallback.terminal-boundary.test.ts) | 取消、明确终态、失败分类与回退边界 |
| [Telegram bot 测试](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/extensions/telegram/src/bot.create-telegram-bot.test.ts) | 入站、授权、路由、消息顺序和取消等 |
| [Slack messages 测试](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/extensions/slack/src/monitor/events/messages.test.ts) | workspace 范围、消息事件和过滤 |
| [browser 注册测试](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/extensions/browser/index.test.ts) | 实际工具注册契约 |
| [memory session visibility 测试](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/extensions/memory-core/src/session-search-visibility.test.ts) | 会话记忆检索的可见性与缺少 requester 情况 |
| [memory hybrid 测试](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/extensions/memory-core/src/memory/hybrid.test.ts) | 检索候选融合与排序 |

后续若要给出“可运行”“接入成功”或“满足 SLA”的结论，应在符合要求的隔离环境中运行相应测试，再补充真实渠道、设备与故障注入结果。

## 21. 关键源码证据索引

下面的固定链接全部绑定本次 commit。行号用于定位定义或关键实现起点，不代表只有该一行构成全部证据。产品与平台限制有时来自官方使用契约，已在正文单独标明。

| 编号 | 源码文件 | 关键对象 / 阅读起点 | 固定行号链接 |
| --- | --- | --- | --- |
| S01 | [Gateway 公共入口](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/gateway/server.ts) | `startGatewayServer`，L73 | [永久链接](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/gateway/server.ts#L73) |
| S02 | [Gateway 启动组合](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/gateway/server-start.ts) | `startGatewayServerCore`，L21 | [永久链接](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/gateway/server-start.ts#L21) |
| S03 | [Gateway kernel](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/gateway/server-kernel.ts) | `createGatewayKernel`，L114 | [永久链接](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/gateway/server-kernel.ts#L114) |
| S04 | [协议帧](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/packages/gateway-protocol/src/schema/frames.ts) | `ConnectParamsSchema`、`RequestFrameSchema` 等 | [永久链接](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/packages/gateway-protocol/src/schema/frames.ts#L33) |
| S05 | [连接 owner](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/gateway/server/connection.ts) | `attachGatewayConnection`；challenge 发出位置 L331 | [永久链接](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/gateway/server/connection.ts#L331) |
| S06 | [方法注册与分发](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/gateway/server-methods.ts) | `createRequestGatewayMethodRegistry`、请求 envelope | [永久链接](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/gateway/server-methods.ts#L85) |
| S07 | [agent RPC 入口](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/gateway/server-methods/agent-run-handler.ts) | `agentRunHandler` | [永久链接](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/gateway/server-methods/agent-run-handler.ts#L14) |
| S08 | [逻辑 turn 服务](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/gateway/agent-turn/agent-turn-service.ts) | `createAgentTurnService`，L48 | [永久链接](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/gateway/agent-turn/agent-turn-service.ts#L48) |
| S09 | [Gateway 到 Agent 命令](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/gateway/agent-turn/agent-run-dispatch.ts) | `dispatchAgentRunFromGateway`，L73；命令调用 L323 | [永久链接](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/gateway/agent-turn/agent-run-dispatch.ts#L323) |
| S10 | [Agent attempt 编排](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/agents/command/run-embedded-attempt.ts) | `runEmbeddedAgentAttempt`，L81 | [永久链接](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/agents/command/run-embedded-attempt.ts#L81) |
| S11 | [逻辑执行入口](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/agents/embedded-agent-runner/run-entry.ts) | `runEmbeddedAgentEntry`，L79 | [永久链接](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/agents/embedded-agent-runner/run-entry.ts#L79) |
| S12 | [渠道回复编排](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/auto-reply/reply/dispatch-from-config.ts) | `dispatchReplyFromConfig`，L42 | [永久链接](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/auto-reply/reply/dispatch-from-config.ts#L42) |
| S13 | [路由解析](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/routing/resolve-route.ts) | `resolveAgentRoute`，L474；匹配顺序 L578 起 | [永久链接](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/routing/resolve-route.ts#L474) |
| S14 | [运行 lane 控制](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/agents/embedded-agent-runner/run/lane-controller.ts) | `createEmbeddedRunLaneController`，L82 | [永久链接](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/agents/embedded-agent-runner/run/lane-controller.ts#L82) |
| S15 | [Session turn 准入](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/sessions/session-controller.admission.ts) | `withSessionTurn` | [永久链接](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/sessions/session-controller.admission.ts) |
| S16 | [默认并发](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/config/agent-limits.ts) | `resolveAgentMaxConcurrent`，L33；默认与子任务常量 | [永久链接](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/config/agent-limits.ts#L5) |
| S17 | [Gateway 调度器](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/infra/gateway-scheduler.ts) | `GatewayScheduler`，L88 | [永久链接](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/infra/gateway-scheduler.ts#L88) |
| S18 | [Cron 服务](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/cron/service.ts) | `CronService`，L33；配合 cron/types 的执行/投递区分 | [永久链接](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/cron/service.ts#L33) |
| S19 | [内建执行编排](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/agents/embedded-agent-runner/run-orchestrator.ts) | `runEmbeddedAgent`，L104 | [永久链接](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/agents/embedded-agent-runner/run-orchestrator.ts#L104) |
| S20 | [内建 Agent loop](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/packages/agent-core/src/agent-loop.ts) | `runAgentLoop`，L86；推理与工具循环 L206 起 | [永久链接](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/packages/agent-core/src/agent-loop.ts#L206) |
| S21 | [系统 prompt](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/agents/system-prompt.ts) | `buildAgentSystemPrompt`，L732 | [永久链接](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/agents/system-prompt.ts#L732) |
| S22 | [技能 prompt](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/agents/system-prompt-skills.ts) | `buildSkillsSection`，L32 | [永久链接](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/agents/system-prompt-skills.ts#L32) |
| S23 | [上下文引擎契约](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/context-engine/types.ts) | `AssembleResult`、预算、projection、compaction | [永久链接](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/context-engine/types.ts#L5) |
| S24 | [技能加载](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/skills/loading/workspace-skill-loader.ts) | 来源、优先级、配置 fingerprint 与快照缓存 | [永久链接](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/skills/loading/workspace-skill-loader.ts#L82) |
| S25 | [会话树管理](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/agents/sessions/session-manager.ts) | `SessionManager` 与数据库 transcript / branch / persistence | [永久链接](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/agents/sessions/session-manager.ts#L1) |
| S26 | [Agent schema](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/state/openclaw-agent-schema.sql) | `transcript_events`，L456 | [永久链接](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/state/openclaw-agent-schema.sql#L456) |
| S27 | [写入 fence](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/config/sessions/session-accessor.sqlite-transcript-write-guard.ts) | `assertLockedTranscriptWriteAllowed`，L54 | [永久链接](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/config/sessions/session-accessor.sqlite-transcript-write-guard.ts#L54) |
| S28 | [数据库适配契约](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/infra/database-engine/contract.ts) | `DatabaseEngineAdapter`、搜索和 schema 契约 | [永久链接](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/infra/database-engine/contract.ts) |
| S29 | [数据库适配器](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/infra/database-engine/adapters.ts) | `databaseEngineAdapters`，SQLite / PostgreSQL admission 与迁移 | [永久链接](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/infra/database-engine/adapters.ts#L25) |
| S30 | [placement 准入](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/agents/session-placement-admission.ts) | `withRequiredSessionPlacement`、turn 准入与结算 | [永久链接](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/agents/session-placement-admission.ts#L143) |
| S31 | [Gateway placement runtime](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/gateway/server-worker-placement-startup.ts) | `createGatewayWorkerPlacementRuntime` | [永久链接](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/gateway/server-worker-placement-startup.ts) |
| S32 | [worker 入口](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/worker/worker-process.ts) | `runWorkerProcess`、IPC/supervisor lifetime | [永久链接](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/worker/worker-process.ts#L61) |
| S33 | [强制 worker 策略](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/config/required-worker-profile.ts) | `assertRequiredWorkerSelection` 与本地执行限制 | [永久链接](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/config/required-worker-profile.ts#L8) |
| S34 | [插件加载核心](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/plugins/loader-runtime-core.ts) | `loadOpenClawPluginsCore`，L180；discover/manifest/candidate | [永久链接](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/plugins/loader-runtime-core.ts#L180) |
| S35 | [记忆索引管理](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/extensions/memory-core/src/memory/manager.ts) | `MemoryIndexManager` / `get` 与配置/provider 解析 | [永久链接](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/extensions/memory-core/src/memory/manager.ts#L88) |
| S36 | [混合检索](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/extensions/memory-core/src/memory/hybrid.ts) | `mergeHybridResults`，候选融合与分数/重排 | [永久链接](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/extensions/memory-core/src/memory/hybrid.ts#L68) |
| S37 | [embedding 策略](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/extensions/memory-core/src/memory/manager-embedding-policy.ts) | `embedMemoryQuery` / provider embedding | [永久链接](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/extensions/memory-core/src/memory/manager-embedding-policy.ts#L30) |
| S38 | [长期记忆写入](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/extensions/memory-core/src/short-term-promotion-memory-write.ts) | `resolveMemoryWritePath`、冲突与原子发布 | [永久链接](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/extensions/memory-core/src/short-term-promotion-memory-write.ts#L25) |
| S39 | [Android node dispatcher](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/apps/android/app/src/main/java/ai/openclaw/app/node/InvokeDispatcher.kt) | `handleInvoke`、命令绑定与 capability gate | [永久链接](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/apps/android/app/src/main/java/ai/openclaw/app/node/InvokeDispatcher.kt#L110) |
| S40 | [iOS node handler](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/apps/ios/Sources/Model/NodeAppModel.swift) | `handleInvoke` 与后台/相机检查 | [永久链接](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/apps/ios/Sources/Model/NodeAppModel.swift#L2467) |
| S41 | [工具装配](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/agents/openclaw-tools.ts) | `createOpenClawToolsAsync`，L114 | [永久链接](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/agents/openclaw-tools.ts#L114) |
| S42 | [模型回退](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/agents/model-fallback-runner.ts) | `runWithModelFallback`，L109 | [永久链接](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/agents/model-fallback-runner.ts#L109) |
| S43 | [模糊发送结果策略](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/infra/outbound/delivery-queue-recovery-policy.ts) | `canReplayAmbiguousFinalText`，L44 | [永久链接](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/infra/outbound/delivery-queue-recovery-policy.ts#L44) |
| S44 | [操作者准入](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/gateway/operator-admission.ts) | `decideOperatorAdmission`，L418；`decideTurnGrant`，L290 | [永久链接](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/gateway/operator-admission.ts#L418) |
| S45 | [browser 工具注册](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/extensions/browser/plugin-registration.ts) | `api.registerTool`，L450 | [永久链接](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/extensions/browser/plugin-registration.ts#L450) |
| S46 | [附着浏览器运行时](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/extensions/browser/src/attached-browser-tool-runtime.ts) | `createAttachedBrowserToolRuntime` | [永久链接](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/extensions/browser/src/attached-browser-tool-runtime.ts#L45) |

## 22. 总结

OpenClaw 的技术核心是把不确定的模型执行，放进一套可识别来源、可限制并发、可管理状态、可观察终态、可处理投递失败的系统中。

理解它最重要的不是背目录，而是分清以下概念：

1. Gateway 是控制面，不是模型；
2. Agent、session、turn、attempt、tool call 不是同一生命周期；
3. 会话串行、全局容量和数据库事务解决不同问题；
4. 持久化历史、模型上下文和长期记忆不是同一个数据集合；
5. 安装插件、启用插件、工具可见和允许执行是不同状态；
6. 生成成功、状态提交成功和外部投递成功是不同结果；
7. 应用层协作权限不等于强租户或 OS 隔离。

配合 [产品文档](openclaw-product.md) 阅读，可将这些机制映射回用户价值、使用前提和业务边界。

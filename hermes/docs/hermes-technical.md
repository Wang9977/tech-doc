# Hermes Agent 技术架构与实现原理

> 源码基线：[`84447581ed38b4d56e388ec1ce6783aac09ab88c`](https://github.com/NousResearch/hermes-agent/tree/84447581ed38b4d56e388ec1ce6783aac09ab88c)，下载及分析日期：2026-12-09。
>
> 方法：核心源码调用链跟踪、存储 schema 核对、接口契约与代表性测试断言阅读。
>
> 未安装或运行 Hermes，未执行上游测试、构建、性能测试及真实服务联调。以下是实现分析，不是运行测评或完整安全审计。

## 1. 架构结论

**Hermes 是以统一 Gateway 管理规范会话，以 AIAgent 驱动模型与工具循环，以 profile 组织配置和持久化状态，通过插件与技能扩展能力，并以外部记忆和流程沉淀形成学习闭环的个人 Agent 系统。**

几个影响整体理解的事实：

1. **Gateway 不只是聊天平台转发器。** 当前规范会话具有统一准入、FIFO、所有权、事件和恢复机制，本地 CLI/TUI/桌面等也可以是它的客户端。[T02][T03]
2. **AIAgent 不等于一个巨大入口文件里的所有逻辑。** `run_agent.py` 主要是门面和组合，实际循环在 `agent/conversation_loop.py`，阶段操作拆在 `agent/turn_*.py`。[T04][T06]
3. **工具不是把名字映射到 Python 函数就结束。** 装配、渐进暴露、会话授权、参数处理、中间件、执行调度和结果持久化共同决定实际行为。[T09][T10][T11]
4. **“学习”是外部状态更新。** 记忆、用户档案、可检索历史和技能承担不同职责；没有在正常对话主链路中在线训练基础模型权重。[T17][T18][T19][T20]
5. **规范会话有单一写入所有者，不表示全系统没有子进程或其他数据库。** 托管 worker 经 owner RPC 写回，cron 投递等状态还存在独立存储。[T24][T29]
6. **不是默认安全的多租户微服务平台。** profile、工具策略和会话租约解决应用层状态与并发问题，不替代操作系统隔离。[T30]

### 1.1 版本事实与容易过时的说法

| 维度 | 本次快照的事实 | 不应沿用的简化说法 |
| --- | --- | --- |
| 后端 | Python 为主，AIAgent、Gateway、工具与存储分层 | “只是一个 Python 聊天脚本” |
| 工具链 | `.python-version` 为 `3.14`；`.nvmrc` 为 `26`，根 Node 清单要求 `>=26` | “只要 Python 3.11 就能完整运行所有功能” |
| Python 元数据 | `requires-python = ">=3.11,<3.15"` 保留旧安装升级通道；依赖大量以 `python_version >= '3.14'` 为条件 | “元数据可安装区间就是当前完整运行支持区间” |
| 前端 | 包含 Electron 桌面及 React 相关依赖，还有 Web/TUI 等工作区 | “只有 prompt_toolkit 终端界面” |
| 版本标识 | Python 包和桌面清单有 `0.0.0` 占位；CLI 使用安装戳 | “把根 npm 的版本当作 Agent 发布版本” |
| 工具代码位置 | `tools/schemas.py` 与 `tools/calls.py` 承担装配和分发；`model_tools.py` 是兼容层 | “新工具必须写进 model_tools.py 的分支” |
| 浏览器入口 | `tools/browser_use_cli.py::browser_exec` 驱动 browser-harness；旧 `browser_tool.py` 是升级兼容 stub | “看到 browser_tool.py 就找到了当前浏览器实现” |
| 存储 | `persistence/` 契约 + SQLite 实现；`hermes_state.py` 已是兼容门面 | “全部会话状态仍直接由一个文件实现” |

依据：[T01][T05][T08][T14][T15][T43]。架构文档里的工具数量、后端数量等概览可能滞后；本文不把这些数量当作未经核对的架构常量。

## 2. 总体分层与部署边界

```mermaid
flowchart TB
    USER[用户]
    CLIENT[CLI / TUI / Desktop / Web / ACP]
    MSG[消息平台插件]
    AUTO[Cron / API / 其他输入生产者]

    subgraph GW[Gateway Runtime Owner]
        AUTH[身份与 Profile 路由]
        ADMIT[SessionAuthority / Durable Admissions]
        FIFO[会话 FIFO / 控制 / 执行代际]
        RUN[TurnRunner / Agent 缓存]
        EVENT[事件流 / 审批 / 回复投递]
    end

    subgraph CORE[Agent 执行核心]
        CTX[上下文 / Prompt / Memory]
        LOOP[AIAgent / Turn Loop]
        ROUTE[Provider 与 Transport]
        TOOLS[工具装配 / 分发 / 调度]
        REVIEW[后台复盘 / 子 Agent]
    end

    DB[(Profile state.db)]
    FILES[(记忆 / Skills / 配置 / 产物)]
    BACKEND[本地 / Docker / SSH / 云端执行环境]
    EXT[模型 / Web / 浏览器 / MCP / 外部服务]
    WORKER[可选 Managed Worker]

    USER --> CLIENT
    USER --> MSG
    CLIENT <--> AUTH
    MSG --> AUTH
    AUTO --> ADMIT
    AUTH --> ADMIT
    ADMIT --> FIFO
    FIFO --> RUN
    RUN --> CTX
    CTX --> LOOP
    LOOP <--> ROUTE
    ROUTE <--> EXT
    LOOP <--> TOOLS
    TOOLS <--> BACKEND
    TOOLS <--> EXT
    LOOP --> REVIEW
    CTX <--> FILES
    REVIEW --> FILES
    RUN <--> DB
    RUN <--> WORKER
    WORKER -->|写回 RPC| ADMIT
    LOOP --> EVENT
    EVENT --> CLIENT
    EVENT --> MSG
```

### 2.1 如何读这张图

- 这是**逻辑分层**，不是每个框都必须部署为一个服务。常见形态是一个长生命周期 Gateway，配合客户端、工具子进程和可选远程服务。
- “统一 Gateway”针对规范会话的产品运行路径。Python 库、批处理和研究用入口也可直接构造 AIAgent，不能反推所有使用方式都必须经过同一个网络协议。
- 一个 Gateway 进程可以服务多个 profile。每个 profile 的状态、配置和插件作用域必须保持绑定，不是给所有请求共享一个全局可变 `HERMES_HOME`。[T16][T21]
- 图中 DB 为主会话状态；它不是系统所有文件和全部数据库的集合。[T14][T29]

## 3. 从客户端到规范会话：准入而非直接执行

### 3.1 入口与客户端职责

Python 包将 `hermes` 命令映射到 `hermes_cli.main:main`。主命令负责子命令分发、profile 选择和启动环境，而不是在每个界面重新实现 Agent。[T01]

Gateway 本地会话契约提供：

| 操作 | 含义 | 重要边界 |
| --- | --- | --- |
| `session.create` | 创建规范会话，可携带稳定 `request_id` | 创建与 receipt 原子落地；客户端需保留 ID 才有丢 ACK 后的重试识别能力 |
| `session.resume` | 附着或恢复已有会话 | 是否允许由服务端身份与能力判定，不靠客户端自报名称 |
| `prompt.submit` | 提交一个输入 | 返回接收 receipt 不等于推理完成 |
| `approval.respond` | 回答一次执行中的审批 | 需要对应会话、执行代际和审批 ID |

本地会话协议契约见 [T42]。CLI 的 API-only 文本、单次模型覆盖等 turn 输入会以 `cli_turn_v1` 随准入记录保存，避免排队或重试时被后续配置错误替换。[T03][T25]

### 3.2 SessionAuthority 与 FIFO

`gateway/session_authority.py` 的 `LiveSession` 保存订阅者、事件流、控制状态、执行 task 和相关锁。`SessionAuthority` 负责持久化准入与调度，而不是由某个前端连接直接拥有推理执行。[T02]

关键状态定义可从 schema 直接核对：

```text
session_admissions:
    queued -> started -> terminal
                  \-> unknown
```

这只是主要状态投影；取消、拒绝及恢复还需看 outcome 和 owner/代际，不能把图当作全部合法转换。

`session_admissions` 包含：

- `admission_id`、`request_id`、`principal_id`、目标会话。
- payload、摘要、intent，以及 FIFO 的递增序号。
- `owner_epoch` 与 `generation`，区分哪个运行所有者、哪代执行可以推进状态。
- `(principal_id, target_session_id, request_id)` 唯一约束。[T15]

因此：

1. **重复发送相同内容不等于重复请求。** 请求身份依赖 ID 与其绑定内容，不靠字符串相同判断。
2. **同一会话顺序控制不等于全系统串行。** 其他会话、工具批次和子 Agent 可并发运行。
3. **崩溃后不盲目重放已开始的未知工作。** 否则外部写入可能发生两次。
4. **断开客户端不自动撤销已准入任务。** 客户端连接生命周期与会话执行生命周期分离。[T02][T03][T32]

### 3.3 两层执行互斥解决不同问题

- Gateway 的 FIFO、claim gate 和执行代际解决规范输入的准入与调度。
- `TurnFacadeMixin.run_conversation()` 还在 Agent 执行周围取得 durable turn lease，绑定作用域和运行计量，并在退出时释放。[T07]

二者不应被简化成一个 `asyncio.Lock`。前者协调生产者、客户端与调度，后者保护实际 turn 执行及其跨进程持久化边界。

## 4. 从一条输入到一份回复：Agent 主链路

```mermaid
sequenceDiagram
    participant C as 客户端/平台
    participant G as Gateway Authority
    participant D as 持久化接口
    participant A as AIAgent
    participant M as 模型
    participant T as 工具

    C->>G: 创建/恢复会话，提交输入
    G->>D: 持久化准入及请求身份
    G-->>C: 接收 receipt
    G->>G: FIFO claim，绑定 owner 与 generation
    G->>A: 准备/复用 Agent，run_conversation
    A->>D: 保存输入及上下文状态
    loop 模型与工具回合
        A->>M: 系统上下文、历史、工具 schema
        M-->>A: 文本或 tool_calls
        alt 有工具调用
            A->>D: 先持久化 assistant 工具调用块
            A->>T: 校验、审批、调度并执行
            T-->>A: 结果或显式错误
            A->>D: 增量保存工具结果
        else 文本完成或停止条件
            A->>A: 结束本轮循环
        end
    end
    A-->>G: 结果、状态、消息边界和用量
    G->>D: 结算准入/执行状态
    G-->>C: 事件和最终交付
    opt 满足条件且启用
        A->>A: 后台记忆/技能复盘
    end
```

### 4.1 真实函数链，而不是仅凭概念推测

主链路可以按以下顺序定位：

```text
hermes_cli.main.main / 渠道输入
    -> SessionAuthority 准入与 drain
    -> GatewaySessionAgentMixin._resolve_turn_agent
    -> AIAgent.run_conversation (TurnFacadeMixin)
    -> conversation_loop.run_conversation
    -> _run_conversation_turn
        -> build_turn_context
        -> begin_iteration / prepare_iteration
        -> assemble_api_request / run_preflight_gate
        -> _run_api_retry_loop
        -> normalize_model_response
        -> run_tool_round 或 finish_text_response
        -> finalize_turn
```

依据：[T02][T06][T07][T12][T26]。

### 4.2 循环原理

它可理解为带工程化控制的“决策—行动—观察”循环：

1. 构造本轮上下文和系统提示词，恢复必要历史。
2. 检查迭代预算、运行时间、中断以及上下文压力。
3. 选择协议和模型路由，发送当前消息与工具描述。
4. 将不同提供者返回格式规范为文本、推理、工具调用等结构。
5. 有工具调用时执行工具并追加结果，再回到第 2 步。
6. 没有工具调用时进入文本完成处理；截断、空结果和错误等还可能触发恢复，而不是一律成功退出。
7. 通过最终化逻辑处理持久化、统计、插件钩子及后处理。[T06]

这不是“固定规划完所有步骤再执行”的工作流引擎。执行路径会被模型输出、工具结果、用户中断和运行策略共同影响。

### 4.3 先持久化工具意图，再执行副作用

`run_tool_round()` 明确要求：**执行工具之前，先将 assistant 的工具调用块持久化**。如果 canonical append 失败，本轮结束，不允许仅凭进程内状态继续执行工具。[T12]

其目的在于：若工具重启 Hermes 或产生外部写入，恢复时至少能找到该执行意图。它不等于数据库与远程工具之间有分布式事务，也不保证外部操作 exactly-once。

### 4.4 结果不是一个无状态字符串

`conversation_loop.run_conversation()` 对各出口统一补充当前 turn 边界，处理失败收尾、持有的最终输出和工具统计。结果可能含错误、部分结果、中断或压缩相关状态，调用方必须读取状态，不应只拿 `final_response` 当作成功标志。[T06]

## 5. 模型路由与上下文装配

### 5.1 模型路由是一个整体

共享 resolver 位于 `hermes_cli/runtime_provider.py`。实际路由包含 provider、model、endpoint、凭据、API mode 和请求覆盖配置；不能只保存一个 model 字符串。[T13]

源码包含 OpenAI 风格 Chat Completions、Responses、Anthropic Messages 及 Bedrock Converse 等适配，另有提供者/transport 扩展和外部进程运行路径。**兼容 HTTP API 不代表不同路由拥有相同的工具、视觉、推理和缓存语义**，也不能用文档中的早期“三种模式”穷尽所有当前路径。[T13][T45]

失败恢复要区分：

- 同一提供者的凭据刷新或凭据池轮换。
- 显式配置的跨模型/跨提供者 fallback。
- 用户明确 pin 的路由，不应被任意全局备用路由悄悄替换。
- 网络重试、格式错误修复和上下文超限恢复。

这些策略并不意味着任何失败都自动切到另一个模型；例如 cron 的固定路由会限制继承全局 fallback。[T13][T27]

### 5.2 上下文的不同来源

| 来源 | 主要作用 | 生命周期 |
| --- | --- | --- |
| 系统指令、人格和环境信息 | 确定角色、行为与工具使用方式 | 通常保持会话前缀稳定 |
| 工作区上下文 | 提供项目或目录范围规则 | 依入口、目录和策略装配 |
| 长期记忆快照 | 提供稳定背景与偏好 | 加载时快照，不随每次磁盘写入重建 |
| 技能目录摘要 | 让模型知道有哪些流程可用 | 尽量维持提示词稳定，全文按需读取 |
| 会话历史 | 任务进展与过去工具观察 | 追加、恢复或经受控压缩替换 |
| 当轮临时信息 | 当前渠道、单次覆盖等 | 随 turn 绑定，不污染其他 turn |

装配逻辑应从 `build_turn_context()`、prompt builder 以及 `_restore_or_build_system_prompt()` 交叉阅读，而不是只查一个全局字符串。[T06][T22][T26]

### 5.3 为什么强调提示词缓存稳定

提示词前缀变化会降低缓存复用。当前实现通过以下措施控制变化：

- 复用合适的 session Agent 与已构造的工具 schema。[T26]
- 记忆使用冻结的 system prompt snapshot，磁盘更新与当前会话前缀分离。[T17]
- 技能先进入目录摘要，全文作为工具读取结果进入后续消息。[T18]
- 后台复盘 fork 尽量保持父会话的 prompt/tool 表面一致，再在执行侧收窄可用工具。[T20][T34]

这不是“任何配置永不生效”；显式刷新、模型切换和上下文压缩等会按各自语义重建或打破缓存。**缓存只是费用与延迟优化，不是正确性保证。**

## 6. 工具运行时：装配、发现与分发

### 6.1 装配层

`ToolEntry` 保存工具名称、toolset、schema、handler、可用性检查、是否异步、结果大小及 deadline 等信息。[T09]

`tools/schemas.py::get_tool_definitions()` 大致完成：

```text
内置/插件注册
    -> enabled / disabled toolsets 选择
    -> 可用性与会话条件过滤
    -> 动态描述、schema 清理
    -> Tool Search 渐进暴露
    -> 提供给模型的 tools[]
```

缓存键考虑注册表代际、profile、配置和选择等因素，并不是全局工具数组任意复用。[T10]

### 6.2 Tool Search 的原理

外部 MCP/插件等工具可能很多，全部描述塞进每次模型请求会占用上下文。`tools/deferral.py` 将可延迟工具放到目录，通过三个 bridge 暴露：

- `tool_search`：检索相关工具。
- `tool_describe`：读取详细 schema。
- `tool_call`：校验参数并调用真正工具。

目录检索采用 BM25 等机制；bridge 最终重新进入真实工具分发，检查与钩子看到真实工具名称。**延迟暴露减少模型可见描述，不是删除工具实现，更不是权限提升通道。**[T11]

### 6.3 分发层与 Agent 专属工具

`tools/calls.py::handle_function_call()` 负责参数归一化、别名、bridge 解包、作用域检查、request middleware、pre-tool 检查、实际执行和结果变换/观测。[T08]

这里有两个重要细节：

1. `memory`、`session_search`、`todo_list`、`delegate_task` 等需要 Agent 状态的工具由 loop/Agent 侧处理；通用 dispatcher 不代替它们的上下文管理。
2. 插件 observer 或部分 middleware 的异常可能记录后继续，并非每个插件钩子都是 fail-closed 的安全边界；审批与拒绝语义要看具体检查路径，不能统称“所有调用均被插件强制拦截”。[T08][T30]

### 6.4 同一批工具如何并发

`AIAgent._execute_tool_calls()` 调用 segment planner，把调用拆为：

```text
可并行安全的一组 -> 顺序屏障 -> 下一组可并行调用
```

判断涉及只读调用、文件目标是否重叠以及 MCP 是否显式适合并行等。不应描述成“模型一次返回多个工具，系统就全部并行”。输出顺序、写入依赖和副作用决定调度。[T04]

### 6.5 后端是执行地点，不是业务能力本身

`terminal_backends/backends.py` 的 builder 表含 local、docker、ssh、modal、daytona、vercel_sandbox；另有面向用户设备的 `device` 绑定路径及插件后端。[T23]

应区分：

- Agent/Gateway 运行在哪台机器。
- 终端和相关文件操作发往哪个环境。
- 浏览器、MCP 和媒体工具分别调用哪个服务。
- 整个 Agent 进程树是否被 OS/容器策略约束。

不能因为选了 Docker terminal backend，就断言所有 Python 插件、MCP 子进程和网络访问都自动进入同一个隔离容器。[T30]

### 6.6 网页提取与真实浏览器是两条执行路径

- `web_search` / `web_extract` 由 `tools/web_tools.py` 选择提供者，负责检索或提取内容，不意味着启动真实浏览器。
- `browser_exec` 由 `tools/browser_use_cli.py` 调用 browser-harness，通过 CDP 操作实际浏览器。浏览器可以来自显式 CDP 端点、连接覆盖、云端会话或本地启动器。
- `session` 名称、浏览器进程和标签页不是同一层身份。源码对共享浏览器上的命名会话安排独立标签页，降低不同会话相互覆盖的风险，但这不是恶意租户隔离。
- 旧 `tools/browser_tool.py` 的存在只为升级兼容保留，不能据此把旧 `browser_*` 工具列为当前主实现。[T43]

浏览器后端和终端后端可以不同；排查“文件在哪里”“页面在哪里打开”时应分别追踪两者。

## 7. 状态与持久化

### 7.1 一个正式的存储边界

应用通过 `persistence_assembly.open_persistence(scope)` 获取 profile 绑定 handle，按具名 repository 访问能力。`persistence/` 声明协议、错误类型、身份和域记录；`persistence/sqlite/` 承担物理实现。[T14]

本快照 `_KNOWN_PROVIDERS` 只有 `sqlite`。**抽象可扩展不等于已经实现 PostgreSQL 或分布式数据库后端。**

handle 延迟绑定共享 store，引用释放由 `close()` 管理；只读打开入口不承担创建、迁移或修复写入。`hermes_state.py` 是兼容面，不是推荐直接跨越的新接口。[T14]

### 7.2 主存储结构

| 数据 | 角色 | 不能误解为 |
| --- | --- | --- |
| `sessions` | 会话配置、来源、模型、目录、用量、压缩与运行版本信息 | 只存一个标题 |
| `messages` | 消息、tool_calls、结果、推理/显示 sidecar、active/compacted 标志 | 只存用户与助手纯文本 |
| `session_model_usage` | 按 session、模型、provider、task 等维度归集用量 | 所有辅助模型成本都自动等同于主模型一项 |
| `session_admissions` | 请求身份、FIFO、准入和执行状态 | 等价于已完成任务表 |
| `runtime_epoch` | 当前 owner 代际 | 客户端连接 ID |
| `worker_executions` / `worker_receipts` | 计算 worker 的执行和写回收据 | worker 可以绕过 owner 自由写规范历史 |
| FTS5 / trigram 索引 | 会话搜索、工具内容及 CJK/子串等检索路径 | 默认向量数据库 |

依据：DDL [T15] 和搜索实现 [T19]。主数据库通常为 `$HERMES_HOME/state.db`，使用 SQLite/WAL 及相应锁与恢复处理；不能把 WAL 支持解读为无限并发写能力。[T16]

### 7.3 文件和数据库共同组成状态

```text
<profile home>/
|-- config.yaml
|-- .env
|-- state.db
|-- memories/
|   |-- MEMORY.md
|   `-- USER.md
|-- skills/
|-- logs/
`-- cron/
    |-- jobs.json
    |-- deliveries.db
    `-- admissions/           # 调度请求的恢复日志
```

这是与本分析相关的代表性状态，不是穷尽目录。路径应由 resolver 得到：macOS/Linux 默认 `~/.hermes`，Windows 默认 `%LOCALAPPDATA%/hermes`，命名 profile 位于默认根的 `profiles/<name>/`。[T16][T17][T28][T29]

### 7.4 Profile 与跨线程作用域

profile 不只是 UI 中的一个下拉值。配置、秘密、插件、存储和子任务都应保持同一归属。`MemoryProvider` 契约明确要求每个 profile 使用独立 provider 实例，不在全局变量上反复 rebind；跨线程辅助方法传播 contextvars。[T21]

这类约束防止普通实现中的串写与串配置，但同一个 OS 账号或信任进程仍可能访问多个 profile 的文件。**profile 分离不等于对恶意租户的硬隔离**；会话搜索甚至有显式跨 profile 只读路径。[T19][T30]

### 7.5 规范会话的计算与写入所有权

`RuntimeSessionStore` 是 worker 侧 facade，明确不打开规范 SQLite 写入。worker 将操作交给 owner，后者检查 execution、generation、sequence 等信息，使用 receipt 处理重复写回。[T24]

`gateway/session_worker.py` 校验 profile、执行身份、活进程等，再路由 register/adopt/persist。该协议解决的是**计算和规范状态写入的分工**，不是不可信进程的 OS 沙箱。[T24]

## 8. 记忆、技能与“学习闭环”

### 8.1 四类状态不能混为一个“记忆库”

| 类型 | 载体 | 访问方式 | 目的 |
| --- | --- | --- | --- |
| 当前工作记忆 | 当前上下文与工具结果 | 每轮模型请求 | 完成正在进行的任务 |
| 长期事实/用户档案 | `MEMORY.md` / `USER.md` | 精简提示词快照 + memory 工具 | 保存稳定背景 |
| 情节性历史 | SQLite 消息与索引 | `session_search` 等读取 | 回溯曾经发生的任务与决策 |
| 流程性知识 | `SKILL.md` 及配套资源 | 技能目录、`skill_view`、技能管理 | 复用“如何做” |

依据：[T17][T18][T19]。外部 MemoryProvider 可增强召回或用户建模，但不是默认必须启用某个外部服务。[T21]

### 8.2 长期记忆的实现

`MemoryStore` 维护 live entries 与 `_system_prompt_snapshot` 两种视图：

- live entries 对应最新的文件状态，支持增删改和受控批处理。
- snapshot 在加载时冻结，供稳定系统提示词使用。
- 内置默认容量为 memory 2200 字符、user 1375 字符；这些是**字符容量，不是 token 硬上限**，可配置。
- 写入包含文件锁、原子替换及冲突/容量处理，超限不代表偷偷截掉用户所有旧记忆。[T17][T31]

这个设计在“及时持久化新知识”与“避免当前会话前缀反复失效”之间做了取舍。磁盘保存成功不保证当前已缓存前缀立刻包含新内容。

### 8.3 技能的渐进披露与更新

技能目录通常由 YAML frontmatter 和正文组成，可以带 references、scripts、templates、assets：

1. 索引/系统提示词中暴露技能名称和简述。
2. 任务匹配时调用 `skill_view` 加载完整内容。
3. 必要时按引用读取配套资料或运行脚本。
4. `skill_manager_tool.py` 执行创建、修改等操作，并维护结构、路径、读前写等约束。[T18][T44]

技能本质是**可维护的工作程序和上下文资产**，不是每次都塞进 system prompt 的完整知识，也不是参数微调。

### 8.4 后台复盘的关键机制

```text
前台 turn 的可观察结果
    -> 满足启用和运行条件
    -> fork 父 Agent 的上下文快照
    -> 保持缓存表面，执行期限制工具
    -> 评估是否保存事实、偏好或技能
    -> 写入独立持久化载体
    -> 主会话继续，后续按加载/检索规则使用
```

实现中几个值得注意的取舍：

- fork 不把复盘对话写进主会话，避免污染用户可见历史。
- 提示词和 schema 尽量与父会话一致以复用缓存，真正可执行面通过线程/dispatch 白名单限制。
- 默认启用设置不代表每条输入都完成一次写入；有限一次性 turn、安全 worker、配置和触发条件会影响是否运行。
- 新前台 turn 会优先取消/协调旧复盘，避免后台操作无限争抢。
- 配置读取失败时该模块记录警告并保留启用语义，不是静默关掉复盘；部署者应理解潜在费用。[T20][T34]

**它改善的是后续输入和流程，不提供“经验天然正确”的证明。** 生产使用应治理技能版本、记忆纠错、敏感信息和外部服务数据流。

### 8.5 历史检索不是默认向量 RAG

`session_search` 支持按查询发现会话、读取特定会话、在某条消息附近展开、按时间/角色筛选等。底层有 FTS5、trigram 与 LIKE 降级路径；可按场景进行摘要或完整读取。[T19]

因此不能把“可搜索自己的历史”直接写成“默认构建全部文件的 embedding 向量知识库”。二者的数据范围、索引和权限要求完全不同。

## 9. 上下文压缩与缓存的协同

### 9.1 内置引擎的职责

`ContextEngine` 是可替换契约，内置 `ContextCompressor` 通过工具输出裁剪、保留头尾和摘要等手段降低当前请求体。插件可实现其他策略；抽象存在不等于默认采用无损压缩。[T35]

压缩应区别三个层面：

- 当前模型看到的有效上下文。
- 数据库中的 active 消息和历史 archive。
- 长期记忆/技能这类跨会话资产。

压缩旧上下文不等于全部原始记录被永久删除，也不等于原文细节仍无损地保留在当前模型窗口。

### 9.2 不能简单写成“使用一半上下文就压缩”

配置默认 `compression.threshold = 0.50`，但源码会进一步计算：

1. 读取模型/provider 的阈值覆盖。
2. 对小于 512K 的窗口应用至少 75% 的 raise-only 比例下限。
3. 扣除配置的输出预留，结合最小上下文门槛计算触发 token。
4. 最小门槛绑定小窗口时还有相应 85% 保护。
5. 按绝对 `threshold_tokens` 及其他已确认上限继续约束。[T31][T35]

因此技术说明应把 **0.50 当作原始默认配置值，而不是所有模型的实际触发比例**。

此外 Gateway hygiene 有默认 0.85 的前置安全网和硬消息数量保护，与 Agent 内的正常压缩不是同一层。[T36]

### 9.3 压力测量与安全提交

- 尽可能使用 provider 返回的真实 usage 锚点，再估算后续追加消息的增量。
- 无真实 usage 时，不同入口和恢复路径具有不同的估算、等待或回退规则，不能说“从不估算”。
- 压缩涉及锁、版本及取消 fence：超时 worker 晚到的摘要不能任意覆盖较新的会话。
- 保留近期消息与必要工具调用/结果的配对关系，避免压缩破坏协议结构。
- 失败重试和无进展保护有边界；压缩失败要作为状态处理，不是无限压缩直到成功。[T35][T36]

这些策略解释了为什么“压缩”本身也是系统的一次状态变更，而不只是调用一次总结模型。

## 10. 子 Agent 与程序化工具调用

### 10.1 子 Agent：并行推理工作流

`delegate_task` 的 schema 和说明在工具模块，实际运行由 `agent/subagents/spawn.py` 及 sibling 模块完成。[T37]

主要机制：

- 每个 child 拥有独立会话、任务上下文和工具环境，不自动继承父会话的全部谈话。
- 路由可以继承父模型，也可按配置 pin；工具及交互能力受到限制。
- 支持同步 join 或后台 dispatch。能消费后续完成事件的会话可在子任务结束后重新进入父会话；一次性/cron 等通常在调用内 join。
- 并发、深度、一次性总 child 数、超时/预算和结果大小分别限制，不是一个统一的“最大 3 个 Agent”常量。
- 默认 `max_concurrent_children = 10`、`max_spawn_depth = 1`、`oneshot_max_children = 2`，但可以配置；默认一层不表示实现永远禁止递归。
- 子任务的结果是自述，父任务仍需验证外部操作和最终产物。[T31][T37]

会话和终端分离不是自动文件系统隔离：共享目录仍可能冲突，必要时使用 worktree 或独立路径，并检查实际配置。

### 10.2 程序化工具调用：减少机械模型往返

`execute_code` 让模型写 Python 脚本，通过生成的工具 stub 和 RPC 调用允许的 Hermes 工具，循环、条件和数据整理留在程序中，主要将 stdout 返回给模型。[T38]

本快照包括：

- 本地按会话复用的 kernel，Unix socket 或 Windows loopback TCP 通信。
- 远端 session kernel，以及按次发送脚本/请求文件轮询的后备路径。
- 允许工具集合与当前会话权限取交集，以及超时、工具调用次数、输出大小约束。

这和子 Agent 不同：脚本适合确定性机械处理；子 Agent 适合需要独立推理的子问题。**减少上下文往返不等于零 token、零费用，也不代表 Python 进程具有强安全沙箱。**

## 11. Cron：定义、执行和投递是三个阶段

### 11.1 任务定义与触发

模型侧通过 `cronjob_manage` 管理任务；定义保存在 profile 下 `cron/jobs.json`，采用锁和原子读写。调度支持相对延迟、固定间隔、cron 表达式和绝对时间，并可指定时区、技能、路由和投递目标。[T27][T28]

Gateway 集成 tick，源码说明默认约每 60 秒检查一次。这是调度检查节奏，不是精确到秒的执行时延 SLA。

### 11.2 Agent 任务重新进入规范 Gateway

`run_canonical_job()` 先保存调度请求日志，再向 Gateway 提交或恢复该 execution 的 receipt。遇到未知准入不能简单记失败后重新触发，否则可能重复执行。[T27]

需要注意：

- 普通 Agent job 的实际执行仍在 Gateway；外部调度观察 worker 存活，不代表 Gateway 重启后 Agent fire 也自动继续。
- `no_agent=True` 的脚本任务是另一执行分支。
- headless `cron tick` 在 Gateway 不可用/未 ready 时会保留到期 Agent job，记录跳过原因，而不是每分钟偷偷启动一个新 daemon。[T27][T39]

### 11.3 “跑完”不等于“送达”

执行与投递分开记录。可能出现：

| 状态 | 应如何理解 |
| --- | --- |
| `error` | Agent 运行失败 |
| `delivery_queued` | 产物已生成，等待投递终结 |
| `delivery_failed` | Agent 可已成功，但结果没有确认送达 |
| `ok` | 按该任务的交付契约完成，不能仅靠它推断业务内容正确 |
| `blocked_config` | 前置配置拒绝了实际执行 |

具体状态口径见固定快照的 cron 使用契约 [T28]。有 execution ID 的队列路径用 `cron/deliveries.db` 交给活跃 Gateway adapter 发送。[T29]

### 11.4 普通回复和 cron 队列的恢复策略不同

| 路径 | 崩溃导致发送结果不确定时 | 设计取舍 |
| --- | --- | --- |
| Gateway 普通最终回复 obligation ledger | 允许受限补投；可能重复时附明确 recovered 标记 | 优先避免悄悄丢回复，向用户披露重复可能 |
| cron durable delivery queue | 被 claim 后发送者死亡等情况进入 `unknown`，不自动重发 | 宁可显式失败/未知，也不重复可能已发生的发送 |

依据：两份实现的模块契约与状态处理 [T29][T40]，以及 cron 测试断言 [T33]。

结论：**不能把 Hermes 所有投递统一宣称为 exactly-once、at-least-once 或无限重试。** 尤其普通回复 ledger 自身为 best-effort，存在次数/保留期限及存储失败边界，不能变成绝对送达保证。

## 12. 扩展机制与信任边界

### 12.1 Plugin、Skill、MCP 的职责不同

| 机制 | 主要扩展内容 | 对开发者的含义 |
| --- | --- | --- |
| Skill | 指令、流程、脚本与参考资料 | 优先用于领域工作方法，不改核心 turn loop |
| Python 插件 | 工具、钩子、中间件、平台和提供者等 | manifest + `register(ctx)`，遵循作用域和权限契约 |
| MCP | 外部工具服务 | 关注服务连接、鉴权、schema、输出及进程/网络边界 |
| 提供者接口 | 模型、上下文、记忆或执行环境等 | 按对应 ABC/registry 接入，不代表所有类型都用一个接口 |

`PluginManager` 支持内置、用户、显式允许的项目级及 entry-point 发现；后加载和同名覆盖有策略，项目目录并非无条件加载代码。[T41]

扩展前先选择最小合适层次：一个领域流程通常先做技能；外部工具优先考虑现有 CLI/工具或 MCP；确有核心通用需求才修改执行循环。

### 12.2 安全分析的正确口径

官方 `SECURITY.md` 将 Hermes 定位为单租户个人 Agent，强调针对对抗性 LLM 的有效隔离依赖 OS，而不是进程内字符串扫描、工具白名单或审批 UI。[T30]

架构上的直接含义：

1. 工具可见性和调用允许是必要的应用控制，但不是对恶意代码的硬围栏。
2. 本地 terminal 具有运行账号的实际权限，应限制挂载、账号与网络。
3. 终端后端隔离不自动涵盖插件、MCP、Python 子进程等全部路径；需要强隔离时约束整个进程树。
4. 插件、技能脚本、外部模型和工具返回都需要信任与数据流治理。
5. 多 profile 与多客户端共享运营者访问都不意味着已实现公共 SaaS 租户隔离。

这里是部署边界说明，不是漏洞发现报告，也没有验证全部攻击路径。

## 13. 工程取舍与二次开发建议

| 设计 | 收益 | 代价 / 改动时需关注 |
| --- | --- | --- |
| Gateway 统一规范会话所有权 | 前端恢复、消息输入、任务状态有一致归属 | Owner 故障影响多入口；必须理解 receipt、代际与未知状态 |
| 追加历史与稳定 prompt 前缀 | 提高缓存复用，降低重复输入成本 | 更新记忆/工具不一定即时改变旧会话 |
| 工具注册与渐进暴露 | 扩展多工具而不线性膨胀初始 schema | 需要解决检索、schema 一致性和真实调用授权 |
| 持久化先于工具副作用 | 恢复能看到执行意图 | 不能替代外部幂等和事务；磁盘问题会阻止执行 |
| 轻量记忆 + 历史检索 + 技能 | 不同经验各用合适载体 | 需要纠错、版本治理和隐私管理 |
| 后台复盘 | 减少用户主动整理经验 | 增加推理费用及后台并发，不能保证经验质量 |
| SQLite 与本地状态 | 个人部署简单，可离线查看 | 单写入协调、磁盘健康和备份是长期运维重点 |
| 未知结果保守处理 | 避免重复副作用 | 用户或运维需要处理 paused/unknown，不能只展示“成功/失败” |

建议修改路径：

- 增加业务能力：先检查技能与插件先例，不直接堆进 system prompt。
- 增加工具：研究 `ToolEntry`、schema、dispatcher、toolset 与审批/输出契约，而不是只写 handler。
- 增加客户端：遵循 Gateway 会话协议，不自建另一份规范历史写入者。
- 调整存储：通过 persistence repository 和明确域操作，不在 UI 或插件中直接写 SQL。
- 调整并发/恢复：同时检查 owner epoch、execution generation、receipt 与外部副作用。
- 修改记忆/复盘：同时验证缓存稳定、profile 归属、写入限制和辅助模型用量。

## 14. 源码证据、测试意图与验证边界

### 14.1 代表性测试告诉我们什么

以下测试在本次只阅读了源码断言，**未执行**：

| 测试 | 读取到的验证意图 |
| --- | --- |
| `tests/gateway/test_session_authority.py` [T32] | 消息入口与认证 WebSocket 使用同一 warm Agent；owner 崩溃后不重放未知执行 |
| `tests/cron/test_delivery_queue.py` [T33] | 已 claim 且发送未知的任务不重试；未 claim 的队列仍可等待后续 Gateway |
| `tests/agent/test_background_review_toolset_restriction.py` [T34] | 复盘保留父 toolset 配置以维持缓存表面，同时设置执行期白名单 |

测试名字或断言存在不是当前环境通过测试的证据；真实模型质量、网络断连组合、UI 行为、全部渠道兼容和性能仍需运行验证。

### 14.2 本次交付核验

- 源码以浅子模块固定到完整 SHA，保留许可证与上游目录结构。
- 文档源码链接固定到同一 SHA，核对目标路径、行号边界及关键符号。
- 校验文档内部相对文件链接、引用定义与 Markdown 代码围栏。
- 确认未修改上游源码，未启动服务、下载模型或安装运行依赖。

### 14.3 以后更新基线时优先复查

1. Gateway 是否仍是规范会话的 owner，各客户端是否改走新协议。
2. 持久化 provider、schema 和 worker 写回规则是否变化。
3. 工具实现与兼容门面的位置，Tool Search 和审批链是否变化。
4. 压缩实际阈值计算，而非只替换默认值。
5. 后台复盘工具白名单、路由、缓存策略和费用配置。
6. 子 Agent 的 join/后台语义及并发、深度和一次性限制。
7. cron 准入和投递未知结果的恢复策略。
8. 外部插件实现是否仍在同一仓库与同一固定版本。

## 15. 固定提交源码索引

`Txx` 链接均指向本次固定提交。可在本地 `../source/` 下按相同路径离线阅读；索引的符号比当前文件名更重要，兼容门面不是实际实现的全部。

| 编号 | 入口 / 关键符号 | 主要问题 |
| --- | --- | --- |
| [T01] | `pyproject.toml`；`hermes_cli/main.py::main` | CLI 入口与运行要求 |
| [T02] | `gateway/session_authority.py`；`LiveSession` / `SessionAuthority` | 规范会话与持久化 FIFO |
| [T03] | `gateway/session_ingress.py::admit_message` | 消息准入和 receipt 等待 |
| [T04] | `run_agent.py::AIAgent._execute_tool_calls` | 门面与工具分段并发 |
| [T05] | `hermes_cli/__init__.py` | 安装戳版本口径 |
| [T06] | `agent/conversation_loop.py::_run_conversation_turn` | 模型—工具主循环 |
| [T07] | `agent/turn_facade.py::TurnFacadeMixin.run_conversation` | Turn lease 和执行作用域 |
| [T08] | `tools/calls.py::handle_function_call` | 通用分发与 hook/middleware |
| [T09] | `tools/registry.py::ToolEntry` | 工具元数据与注册 |
| [T10] | `tools/schemas.py::get_tool_definitions` | schema 选择与缓存 |
| [T11] | `tools/deferral.py` | Tool Search bridge |
| [T12] | `agent/turn_tool_round.py::run_tool_round` | 持久化先于工具执行 |
| [T13] | `hermes_cli/runtime_provider.py` | Provider/endpoint/凭据解析 |
| [T14] | `persistence_assembly.py` | 应用到存储的单一装配入口 |
| [T15] | `persistence/sqlite/_schema_ddl.py` | 会话、消息、准入和执行 schema |
| [T16] | `apps/docs/content/en/developer-guide/session-storage.md` | Profile、WAL 和规范写入使用契约 |
| [T17] | `tools/memory_tool_store.py::MemoryStore` | 精简记忆与冻结快照 |
| [T18] | `tools/skills_tool.py`；`tools/skill_manager_tool.py` | 技能渐进加载与维护 |
| [T19] | `tools/session_search_tool.py::_dispatch` | 历史检索；底层见 `persistence/sqlite/conversation/_store/search.py` |
| [T20] | `agent/background_review.py` | 后台学习 fork 与条件 |
| [T21] | `agent/memory_provider.py::MemoryProvider` | 记忆提供者生命周期与 profile 绑定 |
| [T22] | `agent/prompt_builder.py` | 记忆指导、技能摘要及目录上下文 |
| [T23] | `terminal_backends/backends.py::_ENV_BUILDERS` | 执行后端选择 |
| [T24] | `agent/runtime_session_store.py`；`gateway/session_worker.py` | 计算 worker 与 owner 写回 |
| [T25] | `gateway/session_cli_turn.py::admit_cli_turn` | 随准入持久化的单次 CLI 输入 |
| [T26] | `gateway/session_execution.py::_resolve_turn_agent` | Agent 复用与构造 |
| [T27] | `cron/scheduler_authority.py::run_canonical_job` | 定时任务进入统一 Gateway |
| [T28] | `apps/docs/content/en/developer-guide/cron-internals.md` | 调度文件、时间及状态使用契约 |
| [T29] | `cron/delivery_queue.py` | 定时结果持久化投递队列 |
| [T30] | `SECURITY.md` | 单租户和 OS 级信任边界 |
| [T31] | `hermes_cli/config_defaults.py` | 压缩、复盘、记忆和子 Agent 默认值 |
| [T32] | `tests/gateway/test_session_authority.py` | 会话共享与未知执行恢复断言 |
| [T33] | `tests/cron/test_delivery_queue.py` | claim、未知与不重投断言 |
| [T34] | `tests/agent/test_background_review_toolset_restriction.py` | 缓存表面与运行白名单断言 |
| [T35] | `agent/context_compressor.py` | 实际压缩阈值与压缩实现 |
| [T36] | `gateway/run_turn_hygiene.py` | Gateway 前置上下文压力控制 |
| [T37] | `agent/subagents/spawn.py::delegate_task` | 子任务路由、深度与执行 |
| [T38] | `tools/code_execution_tool.py` | PTC、kernel 与 RPC |
| [T39] | `cron/scheduler_gateway_gate.py` | headless tick 的 Gateway 可用性门槛 |
| [T40] | `gateway/delivery_ledger.py` | 普通回复 obligation 与恢复投递 |
| [T41] | `hermes_cli/plugins.py::PluginManager` | 插件来源与加载 |
| [T42] | `apps/docs/content/en/developer-guide/gateway-local-sessions.md` | create/resume/submit/approval 协议契约 |
| [T43] | `tools/browser_use_cli.py::browser_exec` | 真实浏览器、CDP 与会话选择 |
| [T44] | `tools/skill_manager_tool.py` | 技能创建、修改和约束 |
| [T45] | `agent/transports/bedrock.py::BedrockTransport` | 独立的 Bedrock Converse 适配证据 |

[T01]: https://github.com/NousResearch/hermes-agent/blob/84447581ed38b4d56e388ec1ce6783aac09ab88c/pyproject.toml#L609
[T02]: https://github.com/NousResearch/hermes-agent/blob/84447581ed38b4d56e388ec1ce6783aac09ab88c/gateway/session_authority.py
[T03]: https://github.com/NousResearch/hermes-agent/blob/84447581ed38b4d56e388ec1ce6783aac09ab88c/gateway/session_ingress.py#L45
[T04]: https://github.com/NousResearch/hermes-agent/blob/84447581ed38b4d56e388ec1ce6783aac09ab88c/run_agent.py#L1365
[T05]: https://github.com/NousResearch/hermes-agent/blob/84447581ed38b4d56e388ec1ce6783aac09ab88c/hermes_cli/__init__.py
[T06]: https://github.com/NousResearch/hermes-agent/blob/84447581ed38b4d56e388ec1ce6783aac09ab88c/agent/conversation_loop.py#L1660
[T07]: https://github.com/NousResearch/hermes-agent/blob/84447581ed38b4d56e388ec1ce6783aac09ab88c/agent/turn_facade.py#L43
[T08]: https://github.com/NousResearch/hermes-agent/blob/84447581ed38b4d56e388ec1ce6783aac09ab88c/tools/calls.py
[T09]: https://github.com/NousResearch/hermes-agent/blob/84447581ed38b4d56e388ec1ce6783aac09ab88c/tools/registry.py#L152
[T10]: https://github.com/NousResearch/hermes-agent/blob/84447581ed38b4d56e388ec1ce6783aac09ab88c/tools/schemas.py#L104
[T11]: https://github.com/NousResearch/hermes-agent/blob/84447581ed38b4d56e388ec1ce6783aac09ab88c/tools/deferral.py
[T12]: https://github.com/NousResearch/hermes-agent/blob/84447581ed38b4d56e388ec1ce6783aac09ab88c/agent/turn_tool_round.py#L50
[T13]: https://github.com/NousResearch/hermes-agent/blob/84447581ed38b4d56e388ec1ce6783aac09ab88c/hermes_cli/runtime_provider.py
[T14]: https://github.com/NousResearch/hermes-agent/blob/84447581ed38b4d56e388ec1ce6783aac09ab88c/persistence_assembly.py
[T15]: https://github.com/NousResearch/hermes-agent/blob/84447581ed38b4d56e388ec1ce6783aac09ab88c/persistence/sqlite/_schema_ddl.py#L189
[T16]: https://github.com/NousResearch/hermes-agent/blob/84447581ed38b4d56e388ec1ce6783aac09ab88c/apps/docs/content/en/developer-guide/session-storage.md
[T17]: https://github.com/NousResearch/hermes-agent/blob/84447581ed38b4d56e388ec1ce6783aac09ab88c/tools/memory_tool_store.py#L176
[T18]: https://github.com/NousResearch/hermes-agent/blob/84447581ed38b4d56e388ec1ce6783aac09ab88c/tools/skills_tool.py
[T19]: https://github.com/NousResearch/hermes-agent/blob/84447581ed38b4d56e388ec1ce6783aac09ab88c/tools/session_search_tool.py#L967
[T20]: https://github.com/NousResearch/hermes-agent/blob/84447581ed38b4d56e388ec1ce6783aac09ab88c/agent/background_review.py
[T21]: https://github.com/NousResearch/hermes-agent/blob/84447581ed38b4d56e388ec1ce6783aac09ab88c/agent/memory_provider.py#L93
[T22]: https://github.com/NousResearch/hermes-agent/blob/84447581ed38b4d56e388ec1ce6783aac09ab88c/agent/prompt_builder.py
[T23]: https://github.com/NousResearch/hermes-agent/blob/84447581ed38b4d56e388ec1ce6783aac09ab88c/terminal_backends/backends.py#L285
[T24]: https://github.com/NousResearch/hermes-agent/blob/84447581ed38b4d56e388ec1ce6783aac09ab88c/agent/runtime_session_store.py
[T25]: https://github.com/NousResearch/hermes-agent/blob/84447581ed38b4d56e388ec1ce6783aac09ab88c/gateway/session_cli_turn.py#L25
[T26]: https://github.com/NousResearch/hermes-agent/blob/84447581ed38b4d56e388ec1ce6783aac09ab88c/gateway/session_execution.py#L204
[T27]: https://github.com/NousResearch/hermes-agent/blob/84447581ed38b4d56e388ec1ce6783aac09ab88c/cron/scheduler_authority.py#L81
[T28]: https://github.com/NousResearch/hermes-agent/blob/84447581ed38b4d56e388ec1ce6783aac09ab88c/apps/docs/content/en/developer-guide/cron-internals.md
[T29]: https://github.com/NousResearch/hermes-agent/blob/84447581ed38b4d56e388ec1ce6783aac09ab88c/cron/delivery_queue.py
[T30]: https://github.com/NousResearch/hermes-agent/blob/84447581ed38b4d56e388ec1ce6783aac09ab88c/SECURITY.md#L34
[T31]: https://github.com/NousResearch/hermes-agent/blob/84447581ed38b4d56e388ec1ce6783aac09ab88c/hermes_cli/config_defaults.py#L564
[T32]: https://github.com/NousResearch/hermes-agent/blob/84447581ed38b4d56e388ec1ce6783aac09ab88c/tests/gateway/test_session_authority.py
[T33]: https://github.com/NousResearch/hermes-agent/blob/84447581ed38b4d56e388ec1ce6783aac09ab88c/tests/cron/test_delivery_queue.py#L130
[T34]: https://github.com/NousResearch/hermes-agent/blob/84447581ed38b4d56e388ec1ce6783aac09ab88c/tests/agent/test_background_review_toolset_restriction.py#L57
[T35]: https://github.com/NousResearch/hermes-agent/blob/84447581ed38b4d56e388ec1ce6783aac09ab88c/agent/context_compressor.py#L2637
[T36]: https://github.com/NousResearch/hermes-agent/blob/84447581ed38b4d56e388ec1ce6783aac09ab88c/gateway/run_turn_hygiene.py#L94
[T37]: https://github.com/NousResearch/hermes-agent/blob/84447581ed38b4d56e388ec1ce6783aac09ab88c/agent/subagents/spawn.py#L609
[T38]: https://github.com/NousResearch/hermes-agent/blob/84447581ed38b4d56e388ec1ce6783aac09ab88c/tools/code_execution_tool.py
[T39]: https://github.com/NousResearch/hermes-agent/blob/84447581ed38b4d56e388ec1ce6783aac09ab88c/cron/scheduler_gateway_gate.py
[T40]: https://github.com/NousResearch/hermes-agent/blob/84447581ed38b4d56e388ec1ce6783aac09ab88c/gateway/delivery_ledger.py
[T41]: https://github.com/NousResearch/hermes-agent/blob/84447581ed38b4d56e388ec1ce6783aac09ab88c/hermes_cli/plugins.py#L278
[T42]: https://github.com/NousResearch/hermes-agent/blob/84447581ed38b4d56e388ec1ce6783aac09ab88c/apps/docs/content/en/developer-guide/gateway-local-sessions.md
[T43]: https://github.com/NousResearch/hermes-agent/blob/84447581ed38b4d56e388ec1ce6783aac09ab88c/tools/browser_use_cli.py#L800
[T44]: https://github.com/NousResearch/hermes-agent/blob/84447581ed38b4d56e388ec1ce6783aac09ab88c/tools/skill_manager_tool.py
[T45]: https://github.com/NousResearch/hermes-agent/blob/84447581ed38b4d56e388ec1ce6783aac09ab88c/agent/transports/bedrock.py#L13

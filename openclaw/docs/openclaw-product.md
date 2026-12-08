# OpenClaw 产品文档

> 分析日期：2026-12-08。源码包版本：`2026.12.4`。固定提交：[`c16656595423`](https://github.com/openclaw/openclaw/tree/c166565954237439d4dce60de7e899e8a58e51ca)。本文中的“支持”表示在该快照中找到实现或明确的官方使用契约，不表示本次已完成真实服务联调。

## 1. 产品定义

**OpenClaw 是一个可自行部署、通过日常聊天入口使用、能够调用工具完成实际任务的 AI 助手系统。**

它不是一个新的基础大模型，而是把模型、上下文、工具、消息渠道和设备连接起来的执行与管理平台。用户可以从 Web、CLI、桌面或聊天软件发出请求，系统负责识别目标 Agent 和会话，准备上下文，调用模型与工具，再将结果返回。

一个简化的产品心智模型：

```text
用户已有的聊天入口
        |
        v
统一 Gateway：身份、会话、路由、权限、事件与运行管理
        |
        v
Agent：上下文 + 模型/运行时 + 允许使用的工具
        |
        v
文件、网页、终端、外部系统、设备与其他 Agent
```

### 1.1 产品定位的几个关键点

| 维度 | 定位 | 不应误解为 |
| --- | --- | --- |
| 交互 | 在现有聊天和多端客户端中使用助手 | 又一个必须迁移全部沟通习惯的聊天平台 |
| 执行 | 不止生成文本，也可调用工具执行任务 | 每次请求都能无需审核、百分之百完成 |
| 数据 | 状态和凭据可由部署者掌控 | 选择云模型后，提示词和附件仍绝不离开本机 |
| 扩展 | 渠道、模型、harness、工具和记忆等可扩展 | 所有插件默认安装、启用且可信 |
| 部署 | 个人使用或配置为共享的多人 claw | 自带对抗性多租户隔离的 SaaS 平台 |

依据：[官方定位](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/README.md)、[Gateway 架构](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/docs/concepts/architecture.md)、[Agent loop 实现](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/packages/agent-core/src/agent-loop.ts)、[工具装配](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/agents/openclaw-tools.ts)。

### 1.2 当前版本与早期印象的差别

本次源码已经包含多人会话与角色、可替换 Agent harness、独立插件化的能力，以及 SQLite/PostgreSQL 数据库适配。不能把它简化成“一个 Telegram Bot 调用大模型”，也不宜继续用“所有历史只存 JSONL”“所有渠道都打包在核心中”等早期描述代表当前版本。

依据：[harness 契约](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/agents/harness/types.ts)、[数据库引擎契约](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/infra/database-engine/contract.ts)、[会话数据结构](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/state/openclaw-agent-schema.sql)、[渠道分发分类说明](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/docs/channels/index.md)。

## 2. 面向谁，解决什么问题

| 目标用户 | 原有问题 | OpenClaw 的解决方式 | 仍需用户承担的部分 |
| --- | --- | --- | --- |
| 个人高频 AI 用户 | 多个聊天和工具入口割裂，重复提供背景 | 通过统一 Gateway 管理渠道、Agent 和会话，按需检索记忆 | 配置身份与会话隔离，管理模型和工具权限 |
| 开发者、研究者 | AI 能解释步骤，但操作还得自己逐项完成 | 允许 Agent 使用文件、终端、网页等工具形成执行闭环 | 代码审阅、环境依赖、执行审批与结果核验 |
| 小团队 | 多人重复向 AI 解释同一任务，看不到工作进度 | 共享会话、成员参与、角色策略及运行状态 | 确定信任边界，避免共享不该共享的凭据 |
| 运维和自动化使用者 | 周期性检查、汇总和通知需要维护零散脚本 | 调度任务与事件触发，执行后发送渠道消息或 webhook | 监控任务失败、外部 API 变化与费用 |
| 集成开发者 | 每接一个渠道或模型都要重做整体应用 | 插件与 SDK 契约提供能力接入点 | 插件维护、兼容性与供应链审查 |
| 多设备用户 | 助手不了解设备上下文，无法完成设备侧操作 | 通过配对节点暴露相机、位置、屏幕等受控能力 | 系统授权、设备在线与平台限制 |

**核心价值不是“接入了多少模型”，而是把“提问—理解—执行—观察—交付”接成可持续运行的工作链路。**

## 3. 产品能力全景

### 3.1 能力矩阵

“核心/内置”指该能力在产品中有对应入口；不表示无配置可直接使用。“可选”指需要额外插件、设备、运行环境或模型能力。

| 能力 | 用户能做什么 | 关键前提与边界 | 实现依据 |
| --- | --- | --- | --- |
| 多入口对话 | 从 Web、CLI、桌面、聊天服务与助手交互 | 各客户端的交互与设备能力不完全相同 | [Gateway 协议](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/packages/gateway-protocol/src/schema/frames.ts)、[Web UI 依赖](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/ui/package.json) |
| 跨渠道接入 | 接入 Telegram、Slack、WhatsApp 等 | 渠道有不同安装方式、API 权限与历史可见性，不是无差别互通 | [Telegram 入口](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/extensions/telegram/index.ts)、[Slack 包声明](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/extensions/slack/package.json)、[渠道目录](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/docs/channels/index.md) |
| 实际任务执行 | 操作文件、执行命令、获取网页、发送消息等 | 取决于工具清单、部署环境、授权和审批；高权限操作可能影响真实系统 | [工具装配](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/agents/openclaw-tools.ts)、[工具策略](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/agents/tool-policy.ts) |
| 多 Agent 与路由 | 按渠道、账号、群组、联系人等分配助手 | 路由规则是配置匹配，不是模型自动理解用户所属业务部门 | [路由实现](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/routing/resolve-route.ts) |
| 连续会话 | 保留历史、继续任务、处理排队输入 | 不等于永久把所有历史完整放入每次模型请求 | [会话管理](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/agents/sessions/session-manager.ts)、[上下文契约](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/context-engine/types.ts) |
| 长期记忆与搜索 | 找回工作区知识、历史相关内容与偏好 | 需要启用和配置记忆能力；语义检索还需要 embedding 等条件 | [记忆管理](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/extensions/memory-core/src/memory/manager.ts)、[混合检索](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/extensions/memory-core/src/memory/hybrid.ts) |
| 模型与运行时选择 | 按需求选择模型、认证来源和 Agent harness | “换模型”和“换 Agent 执行引擎”不是同一件事，兼容性受契约约束 | [harness 选择](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/agents/embedded-agent-runner/run/model-harness.ts)、[模型回退](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/agents/model-fallback-runner.ts) |
| Skills 与插件 | 安装专业流程指导，接入新工具和渠道 | Skill 不会凭空产生系统权限；插件代码需要被信任 | [技能加载](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/skills/loading/workspace-skill-loader.ts)、[技能提示词](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/agents/system-prompt-skills.ts)、[插件加载](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/plugins/loader-runtime-core.ts) |
| 浏览器自动化 | 读取网页、点击、输入、截图及配合人工完成登录 | 需要 browser 插件及浏览器环境；个人登录态需显式接入 | [浏览器工具注册](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/extensions/browser/plugin-registration.ts)、[附着浏览器运行时](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/extensions/browser/src/attached-browser-tool-runtime.ts) |
| 自动化与主动任务 | 定时、事件触发、在指定会话中执行并通知 | Gateway 或对应运行环境须可用；执行成功和消息送达分别记录 | [Cron 服务](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/cron/service.ts)、[任务与投递契约](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/cron/types.ts) |
| 多模态 | 处理图片、音频等输入，使用生成或语音类工具 | 渠道媒体能力、模型与 provider 配置共同决定结果 | [媒体工具装配入口](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/agents/openclaw-tools.ts)、[Telegram 媒体说明](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/docs/channels/telegram/media.md) |
| 设备节点 | 调用相机、位置、屏幕与其他设备侧能力 | 配对、capability 广告、系统权限和前后台限制共同约束 | [Android 命令分发](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/apps/android/app/src/main/java/ai/openclaw/app/node/InvokeDispatcher.kt)、[iOS 命令处理](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/apps/ios/Sources/Model/NodeAppModel.swift) |
| 多人协作 | 多人进入共享会话，限制可见性和参与权限 | 共享 Gateway 是共享信任域，不是强租户隔离 | [操作者准入](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/gateway/operator-admission.ts)、[会话访问与共享](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/gateway/session-sharing-policy.ts)、[多人使用说明](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/docs/start/multiplayer.md) |
| 子任务委派 | 通过子 Agent 分解任务并汇总 | 受并发、深度和工具权限等限制，不保证越多越快 | [子 Agent 工具入口](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/agents/openclaw-tools.ts)、[并发与深度限制](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/config/agent-limits.ts) |
| 运行管理 | 查看连接、会话、状态、审批和任务结果 | 可观测性用于定位问题，不等于已有业务 SLA | [Gateway 方法注册](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/gateway/server-methods.ts)、[状态和审计结构](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/state/openclaw-state-schema.sql) |

### 3.2 渠道：统一管理，不等于统一能力

#### Telegram

- 仓库中存在 bundled channel 插件入口。
- 官方使用契约提供私聊、群聊/话题、默认长轮询及可选 webhook，首次使用需要 Bot token。
- 入站回复适配调用宿主的 reply dispatcher，出站适配处理消息和媒体发送。
- 配对和群组授权影响哪些人能让助手工作；Bot API 不能读取加入群组以前的任意历史。

实现证据：[插件清单及依赖](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/extensions/telegram/package.json)、[宿主回复适配](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/extensions/telegram/src/bot-message-dispatch-reply.ts)、[使用条件](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/docs/channels/telegram.md)。

#### Slack

- 存在独立的 `@openclaw/slack` 包和 Slack SDK 依赖，官方渠道目录把它归为 official plugin。
- 支持的入口包括 Socket Mode 与 HTTP 等路径；需要创建 Slack App 并设置相应 token、事件与权限。
- 线程、文件、消息展示能力由 Slack 插件与 API 决定。
- **普通 Slack Bot 接入不等于能参加 huddle 或读取会议音频**；后者是另一条需要额外组件和用户登录态的能力路径。

依据：[包与插件声明](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/extensions/slack/package.json)、[插件入口](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/extensions/slack/index.ts)、[Slack 条件与限制](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/docs/channels/slack.md)。

#### WhatsApp

官方说明将 WhatsApp 列为可选官方插件，使用 WhatsApp Web/Baileys 路径和 linked session，需要插件安装及二维码配对。**不能因为同一项目支持它，就写成核心包安装后所有环境都已具备 WhatsApp 运行时。**

此处的安装与实现归属结论来自 [官方 WhatsApp 使用契约](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/docs/channels/whatsapp.md)，本次未对外部发布包进行独立下载和运行验证。

#### 跨渠道的产品含义

统一的是配置、路由、会话执行与投递管理，不是自动合并所有人的身份和历史。哪些入口共享一段上下文，由 Agent 绑定、会话范围和身份配置决定。接入两个渠道，也不会自动获得两边的全部历史记录。

### 3.3 Skills、Tools、Plugins 分别是什么

| 概念 | 产品层含义 | 例子 | 不能替代什么 |
| --- | --- | --- | --- |
| Tool | 可实际调用的操作能力 | 文件读取、终端执行、消息发送 | 不能仅靠名字或提示词获得系统权限 |
| Skill | 指导助手怎样完成一类任务的知识、流程和附属资源 | 团队约定的发布检查或资料整理流程 | 不等于新模型、执行引擎或安全沙箱 |
| Plugin | 向系统注册功能的代码扩展 | 渠道、浏览器、模型 provider、记忆或其他能力 | 不等于无风险的纯文本资料 |
| ClawHub | 技能/扩展等内容的发现与分发入口之一 | 查找、选择并按安装流程引入内容 | 不意味着内容默认安装、自动启用或天然可信 |
| Agent harness | 驱动模型与工具交互的执行引擎 | 内建 OpenClaw runtime 或兼容的原生运行时插件 | 不只是一个模型名称 |

当前技能提示词实现会根据 `skills_read`、`skills_search` 等可用工具压缩或按需检索目录，**并非所有技能全文在每次对话中无条件展开**。技能编写工具本身也可能受环境限制，例如 skill-workshop 的工具工厂在 sandboxed run 中不提供该宿主写入能力。

依据：[技能提示词实现](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/agents/system-prompt-skills.ts)、[插件加载](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/plugins/loader-runtime-core.ts)、[技能工作坊工具](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/extensions/skill-workshop/src/tool-factory.ts)。

### 3.4 记忆：减少重复说明，不是“永远不会忘”

应把三个层次分开：

1. **会话历史**：系统保存过什么消息和执行结果。
2. **当前模型上下文**：本轮实际选择了哪些历史和指导内容，受 token 预算与压缩影响。
3. **长期记忆和检索索引**：工作区知识、被整理的记忆及其可搜索表示。

memory-core 有索引管理、关键词与向量候选融合、recall 记录及可配置的 consolidation/promotion 流程。向量分支需要 embedding provider；长期记忆文件与派生索引也不是同一个东西。

因此，“保留了历史”不等于模型每次都看到了完整历史，“搜索到了相似片段”也不等于业务事实已经正确。用户仍应核验重要信息、纠正过时记忆，并控制共享会话的可见范围。

依据：[SessionManager](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/agents/sessions/session-manager.ts)、[上下文装配契约](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/src/context-engine/types.ts)、[记忆搜索](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/extensions/memory-core/src/memory-search-operation.ts)、[混合检索](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/extensions/memory-core/src/memory/hybrid.ts)、[长期记忆写入](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/extensions/memory-core/src/short-term-promotion-memory-write.ts)。

### 3.5 客户端与设备能力

| 平台/入口 | 主要作用 | 明确边界 |
| --- | --- | --- |
| Web Control UI | 通过 Gateway 使用聊天与管理功能 | 浏览器页面不是独立 Gateway，也不会自动获得宿主桌面控制权 |
| CLI / TUI | 命令操作、运维和终端交互 | 同样受配置、身份和执行环境约束 |
| macOS | 原生交互、本地/远程 Gateway 与节点能力 | Keychain、屏幕、麦克风等受系统权限控制；profile 不等于 OS 沙箱 |
| Linux / Windows 桌面 | companion、Gateway 连接及桌面管理入口 | 采用相应桌面实现，不应假设与 macOS 所有能力相同 |
| Android | 聊天、语音、审批和设备命令节点 | 部分能力受构建类型、设备硬件、系统权限与后台策略限制 |
| iOS / iPadOS | 聊天、语音、审批及设备节点 | 相机、屏幕、Talk 等命令有前台/后台与权限限制 |

实现依据：[UI 工程](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/ui/package.json)、[Android InvokeDispatcher](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/apps/android/app/src/main/java/ai/openclaw/app/node/InvokeDispatcher.kt)、[iOS NodeAppModel](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/apps/ios/Sources/Model/NodeAppModel.swift)。平台使用契约：[macOS](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/apps/macos/README.md)、[Linux 桌面](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/apps/linux/README.md)、[Android](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/apps/android/README.md)、[iOS](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/apps/ios/README.md)。

## 4. 典型使用场景

以下是**基于已有能力的场景组合**，不是声称项目已为每个行业提供开箱即用的业务模板。

### 4.1 个人信息与研究助手

- **问题**：资料散落在网页、文件和多个对话中，重复检索、整理耗时。
- **使用过程**：从聊天入口发起研究任务，助手检索网页与允许读取的文件，汇总结果，再按需保存知识。
- **组合能力**：聊天渠道 + 文件/网页工具 + 会话历史 + 可选记忆。
- **输出**：带来源的摘要、待办清单、整理后的文件。
- **前提**：网页和文件可访问，必要的搜索 provider 已配置。
- **边界**：付费墙、登录、动态站点和错误来源都可能影响结果；重要结论仍需人审。

### 4.2 开发辅助与运维排查

- **问题**：从“分析日志”到“修改文件、运行检查、反馈结果”之间需要人工搬运。
- **使用过程**：将任务分配到受控工作区，助手读取项目、执行允许的命令、反馈诊断或变更结果。
- **组合能力**：Agent harness + 终端/文件工具 + Skills + 可选子 Agent。
- **输出**：诊断结论、补丁、检查日志或发布前清单。
- **前提**：正确工作区、工具链、模型权限和执行审批策略。
- **边界**：终端执行可能修改真实系统；不应直接以高权限连接生产环境并取消所有审核。

### 4.3 周期性汇总与提醒

- **问题**：每天重复做同样的信息收集、检查和通知。
- **使用过程**：配置定时或事件任务，执行汇总后发到指定渠道或 webhook。
- **组合能力**：Cron/调度 + 数据获取工具 + Agent + 投递管理。
- **输出**：每日摘要、异常清单、提醒消息。
- **前提**：Gateway、数据源与消息通道在任务执行时可用。
- **边界**：模型完成任务和通知送达是不同结果；休眠、重启、限流、鉴权失效都需要运行监控。

### 4.4 团队共享助手

- **问题**：每个人独立与 AI 沟通，团队上下文、任务过程与结论无法衔接。
- **使用过程**：团队使用共享 Gateway 和会话，按角色与成员权限查看、参与和审批工作。
- **组合能力**：多人会话 + 渠道路由 + 角色策略 + 状态展示。
- **输出**：共享任务过程、可继续的会话和统一结果。
- **前提**：参与者属于可共同信任的部署域，角色与共享规则已配置。
- **边界**：角色和成员规则不等于隔离所有插件、操作系统资源和共享凭据；不可信租户应拆分 Gateway 和运行环境。

### 4.5 浏览器流程协助

- **问题**：业务操作只提供网页，没有易用 API，手工点击和复制较多。
- **使用过程**：助手在专用浏览器环境中读取页面、填写表单和收集结果；登录或关键步骤交由用户接管。
- **组合能力**：browser 插件 + 浏览器配置/节点 + 模型 + 必要的人工审批。
- **输出**：整理结果、下载材料、准备好的表单。
- **前提**：合法访问权限、可用浏览器、明确的登录态接入。
- **边界**：不承诺绕过验证码、双因素认证和站点反自动化；付款、发信、提交订单等外部写操作应额外确认。

### 4.6 多设备、多模态助手

- **问题**：纯文本 AI 无法直接利用现场图片、语音或设备上下文。
- **使用过程**：从移动端发送图片/语音，或在明确授权后调用节点获取相关设备信息。
- **组合能力**：配对节点 + 平台权限 + 视觉/STT/TTS 等模型或 provider。
- **输出**：图片解释、语音回复、设备信息摘要。
- **边界**：设备不在线、权限被拒绝或 iOS 进入后台时，部分命令不可用；不同渠道的媒体支持也不同。

## 5. 用户旅程与最小试用闭环

### 5.1 首次使用

1. 选择部署位置：个人电脑、独立主机或受控服务器。
2. 准备符合版本要求的运行环境，选择模型与认证方式。
3. 运行 onboarding，建立工作区并设置 Gateway。
4. 先使用 Control UI 发起简单请求，确认基础链路。
5. 再接入一个渠道，完成 token/配对/允许名单设置。
6. 最后逐步增加文件、终端、浏览器、节点与自动化等权限。

官方快速开始提供的常用入口包括：

```bash
openclaw onboard --install-daemon
openclaw gateway status
openclaw dashboard
```

这些是部署后的使用命令，**本次分析没有在当前环境执行 onboarding 或创建真实账号配置**。具体安装方式以固定快照的 [README](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/README.md) 为准。

### 5.2 建议的验收任务

| 阶段 | 验收内容 | 判断成功的证据 |
| --- | --- | --- |
| 基础对话 | 在 Control UI 发出简单请求 | 能看到运行结束状态和回复，不只看到“accepted” |
| 渠道接入 | 在已授权聊天中发出请求 | 消息进入预期 Agent/会话，最终回复到正确账号与线程 |
| 工具执行 | 在专用测试工作区完成一次只读文件任务 | 工具结果与实际文件内容相符 |
| 写操作 | 在测试目录完成可回滚变更 | 审批策略生效，变更与预期一致 |
| 自动化 | 创建低风险的短周期测试任务 | 分别确认执行结果和投递结果 |
| 多人/设备 | 验证允许与拒绝两条路径 | 被允许的人/设备可使用，被拒绝路径有明确反馈 |

这是建议验收方案，不是本次已经执行的测试记录。

## 6. 数据、权限与信任边界

### 6.1 自部署不等于完全离线

- 状态数据库、工作区、凭据和浏览器资料可位于部署者控制的环境。
- 使用云模型时，相关提示词、上下文或媒体仍会发送到选定 provider。
- 使用外部聊天渠道、搜索、插件、MCP 或 webhook 时，也可能经过对应外部服务。
- 本地模型可以减少模型侧外发，但不自动消除其他组件的网络行为。
- 官方 README 明确说明默认更新检查及相关更新遥测；匿名功能统计是另一项 opt-in。不能笼统宣传“完全零网络遥测”。关闭方式及具体发送字段应查阅 [官方遥测说明](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/docs/gateway/telemetry.md)。

### 6.2 三种权限需要分别考虑

1. **谁可以接入**：账号、设备、配对、token 与允许名单。
2. **谁可以看到和参与哪段工作**：会话可见性、成员、角色和请求准入。
3. **一次执行能做什么**：工具策略、模型策略、审批、文件与执行环境限制。

这三层有关联，但不能互相替代。一个已配对设备不意味着拥有所有工具，一个可查看会话的成员也不一定有权修改系统设置。

### 6.3 多人模式的明确边界

OpenClaw 的共享 Gateway 面向同一信任域中的协作。具备工具能力的 Agent 可能使用共享工作区、插件和凭据。**不能把角色、会话成员和普通 profile 分隔当作抵御恶意租户的硬隔离。**

对于互不信任的组织或用户，应使用独立 Gateway，并进一步隔离操作系统用户、主机或虚拟化环境。依据：[多人信任模型](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/docs/start/multiplayer.md)。

## 7. 成本与运营责任

源码使用 MIT 许可证，不代表运行没有成本。

| 成本项 | 主要影响因素 |
| --- | --- |
| 模型推理 | 请求量、上下文长度、工具迭代次数、选用模型 |
| embedding / 多模态 | 记忆索引规模、重建频率、音视频长度及生成任务 |
| 计算与存储 | Gateway、浏览器、执行 worker、数据库、媒体与历史 |
| 外部服务 | 搜索、消息平台、第三方业务系统与云执行环境 |
| 运维与治理 | 凭据轮换、备份、升级、插件审查、失败排查和结果审阅 |

上游源码具备模型回退、队列、持久化和投递恢复机制，但这不等于已经测得特定 SLA、吞吐量或节省比例。本次没有性能或成本实测。

## 8. 不适用或需谨慎的场景

- 把它直接当作对公众开放、互不信任租户共用的企业 SaaS 后端。
- 要求模型输出完全确定、无人工复核的财务、法律或其他高风险决策。
- 需要外部操作严格 exactly-once，而外部平台没有提供对应事务和幂等保证。
- 没有运维能力，却给助手授予全部主机、浏览器和生产凭据。
- 要求各平台、各聊天渠道、各模型拥有完全相同的功能。
- 把第三方 Skill、插件或 MCP 服务当作无害数据直接引入高权限环境。
- 把“支持本地模型”理解成所有插件、渠道、更新与遥测都自动离线。

## 9. 优点与缺点

以下评价基于本次固定提交的能力与架构，面向产品选型，不代表与其他产品进行过性能、成本或成功率实测。优点通常有配置和使用条件；缺点既包括产品边界，也包括采用这种架构需要承担的代价。

### 9.1 主要优点

| 优点 | 对用户的实际价值 | 成立条件与注意事项 |
| --- | --- | --- |
| 自部署，数据和运行环境可控 | 可以自行决定状态、工作区和凭据放在哪里，也能按自身需要管理备份、升级和访问范围 | 可控不等于完全离线；云模型、渠道、搜索和插件仍可能向外部服务发送数据 |
| 多渠道和多端接入 | 可以在已有聊天工具和客户端中使用同一套助手系统，减少单独建设多个机器人后端的集成工作 | 不同渠道需要分别配置账号、插件与权限，也不会自动共享全部历史或具备相同能力 |
| 不止聊天，能够形成执行闭环 | 在授权范围内读取资料、操作文件、调用工具、执行任务并回送结果，适合需要实际产物的工作 | 任务必须有可用工具和环境；模型判断和执行结果仍需核验，高风险操作应保留审批 |
| 会话、记忆与自动化可组合 | 持续任务可以利用已有上下文，重复工作可以通过检索、Skills 和定时/事件任务组织起来 | 历史保存、当前上下文和长期记忆不是一回事；检索与自动化也需要正确配置和维护 |
| 扩展性强，模型和执行引擎可选择 | 可通过插件接入能力，并按需求选择模型 provider 与兼容的 Agent harness，减少围绕单一组合重新搭建整套系统的需要 | 可替换不等于无缝等价；认证、工具、路由和上下文连续性仍受兼容性契约约束 |
| 覆盖个人到可信团队的协作形态 | 可从个人助手逐步扩展到共享会话、角色协作和设备节点，复用同一套控制与运行管理方式 | 多人使用应处于同一信任域；相互不信任的租户需要独立 Gateway 和更强的环境隔离 |

这些优势来自前文的渠道、会话、工具、插件、记忆和协作实现，主要体现为**能力整合与部署控制权**，而不是已经证明“更便宜”“更快”或“比所有同类产品都更准确”。

### 9.2 主要缺点与使用代价

| 缺点或代价 | 可能带来的影响 | 采用时的建议 |
| --- | --- | --- |
| 配置和运维门槛较高 | 运行时、模型认证、渠道账号、数据库、浏览器和设备权限等环节都可能成为故障点；自部署后需要自己负责升级、备份和排障 | 先跑通单模型、单入口的最小闭环，再逐项增加能力；明确维护责任人 |
| 能力越多，兼容性管理越复杂 | 核心、插件、harness、外部 API 和操作系统之间存在版本及行为差异；换模型或升级插件后，原任务未必保持相同表现 | 固定经过验证的版本和配置，保留回滚方案，并针对关键任务做回归验证 |
| 工具权限和插件信任需要持续治理 | 文件、终端、浏览器登录态和共享凭据会扩大助手实际能影响的范围；接入来源不明的插件会引入额外信任成本 | 使用最小权限、独立测试工作区和必要的审批，对第三方插件及 MCP 服务进行审查 |
| 任务结果仍有模型不确定性 | 可能出现理解偏差、遗漏上下文、错误工具选择或不完整结果；记忆和模型回退不能保证任务一定正确完成 | 优先选择可验证、可回滚的任务，对重要结论和外部写操作保留人工确认 |
| 开源不等于低成本或轻量运行 | 推理、长上下文、embedding、多模态、浏览器和 worker 都可能增加费用或资源需求，不能仅按安装包是否免费判断总成本 | 先用代表性任务测量 token、外部服务和主机资源消耗，再决定部署规模 |
| 平台与渠道体验不完全一致 | 某个入口可用的媒体、历史、线程或设备操作，在另一个入口可能不可用；移动设备还受前后台和系统权限限制 | 按具体渠道和平台制定验收清单，不用“支持该平台”代替逐项能力确认 |
| 不适合直接承担强多租户和任意外部操作的严格一次性保证 | 共享 Gateway 的角色策略不能替代硬隔离；外部发送结果不确定时，恢复策略可能需要在重复与丢失之间取舍 | 不可信租户拆分部署；重要外部写操作使用业务幂等键、回执核对和人工处置流程 |
| 连续服务依赖 Gateway 与相关运行环境可用 | 本机休眠、进程重启、设备离线或外部 provider 故障可能中断任务和通知；存在恢复机制不等于业务可用性已有保证 | 对需要持续执行的任务使用受监控的常驻环境，分别观察任务执行和消息送达状态 |

其中，模型结果不确定和外部 API 限制也会出现在其他 Agent 产品中；它们不一定是 OpenClaw 独有的问题，但在赋予助手真实执行权限后，会成为不能忽略的产品使用成本。

实现与边界依据见 [技术文档](openclaw-technical.md) 中的权限模型、模型回退、投递恢复、部署形态和架构取舍；多人信任与费用条件也分别见本产品文档第 6、7 节。

### 9.3 选型建议

- **值得优先考虑**：需要连接现有聊天入口、让 AI 操作实际工具，且愿意维护部署与权限的个人或可信团队。
- **建议先做小范围试点**：期望用于定时任务、团队共享或复杂业务操作的场景；先验证结果正确性、失败恢复、审批与实际费用。
- **不宜直接采用为默认方案**：只需要简单问答且不想运维，或要求不可信租户硬隔离、零人工复核和严格业务事务保证的场景。

## 10. 产品结论

OpenClaw 最适合的定位是：**可控环境中的个人或可信团队 AI 执行助手底座**。

它用统一 Gateway 连接聊天入口、会话、模型、工具和设备，降低从“AI 给建议”到“AI 参与执行”的集成成本。能否真正产生业务价值，主要取决于具体工具和系统接入、权限设计、模型适配、任务可验证程度，以及持续运维，而不只是安装了多少插件。

进一步阅读：[技术架构与实现原理](openclaw-technical.md)。

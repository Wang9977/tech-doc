# Hermes Agent 源码分析与文档

基于 Nous Research 官方 Hermes Agent 仓库的固定提交，整理产品能力、技术架构与实现原理。两份文档均为中文独立分析，不是上游 README 的翻译。

## 交付内容

| 内容 | 入口 | 回答的问题 |
| --- | --- | --- |
| 产品文档 | [Hermes Agent 产品文档](docs/hermes-product.md) | 有什么功能、用于哪些场景、解决什么问题、与 OpenClaw 如何理解和选型 |
| 技术文档 | [Hermes Agent 技术架构与实现原理](docs/hermes-technical.md) | 系统如何分层、任务如何执行、状态如何持久化、“学习”如何发生 |
| 官方源码 | [固定提交源码快照](https://github.com/NousResearch/hermes-agent/tree/84447581ed38b4d56e388ec1ce6783aac09ab88c) | 对照本地 `source/` 子模块继续研究 |

需求中提到的 “claw”，本文按 OpenClaw 类个人 AI 助手的功能语境处理：分析对象是 **Hermes Agent**，产品文档单独说明 OpenClaw 的关系与迁移边界。不将 Hermes 误写成 OpenClaw 的一个版本，也不将其他同名 Hermes 项目混入分析。

## 源码基线

| 项目 | 本次基线 |
| --- | --- |
| 官方仓库 | <https://github.com/NousResearch/hermes-agent> |
| 下载及分析日期 | 2026-12-09，UTC+08:00 |
| 下载时分支 | `main` |
| 完整提交 | `84447581ed38b4d56e388ec1ce6783aac09ab88c` |
| 提交时间 | 2026-12-09 03:48:51 UTC，即北京时间 11:48:51 |
| 获取方式 | Git 浅子模块，位于 `hermes/source/`，下载了可浏览的源码工作树，未安装应用运行依赖 |
| 版本口径 | 以提交 SHA 为准；[pyproject.toml](https://github.com/NousResearch/hermes-agent/blob/84447581ed38b4d56e388ec1ce6783aac09ab88c/pyproject.toml) 为 `0.0.0` 占位值，[CLI 版本逻辑](https://github.com/NousResearch/hermes-agent/blob/84447581ed38b4d56e388ec1ce6783aac09ab88c/hermes_cli/__init__.py) 从安装戳读取版本，不据此虚构发布版本 |
| 许可证 | [MIT，Copyright (c) 2025 Nous Research](https://github.com/NousResearch/hermes-agent/blob/84447581ed38b4d56e388ec1ce6783aac09ab88c/LICENSE)；同文件另有第三方 OAuth 客户端凭据的再分发说明 |
| 源码改动 | 未修改上游实现；文档仓库保存分析文档与固定源码提交引用 |

## 目录结构

以下路径相对于文档仓库根目录：

```text
hermes/
|-- README.md
|-- docs/
|   |-- hermes-product.md
|   `-- hermes-technical.md
`-- source/                    # 官方源码的固定提交浅子模块
```

## 获取源码与复现基线

只阅读文档无需安装 Hermes。已经克隆文档仓库后，在仓库根目录执行：

```bash
git submodule update --init --depth 1 -- hermes/source
git -C hermes/source rev-parse HEAD
```

第二条命令应输出：

```text
84447581ed38b4d56e388ec1ce6783aac09ab88c
```

首次连同所有项目源码获取文档仓库，也可使用：

```bash
git clone --recurse-submodules --shallow-submodules https://github.com/Wang9977/tech-doc.git
```

不要用 `git submodule update --remote` 代替固定版本获取，否则源码可能与分析不一致。浅克隆不包含完整历史；研究历史演进时需另行获取历史，不能把本快照的结构当作全部历史版本的结构。

## 分析与验证口径

- **主要证据是源码**：跟踪 AIAgent 门面与实际 turn loop、工具装配与分发、Gateway 会话准入与执行、SQLite 存储契约、记忆与技能、后台复盘、子 Agent、cron 及回复投递。
- **区分证据层级**：技术文档给出关键符号和固定提交源码索引；官方说明用于解释使用契约；外部插件目录中的声明不等于已分析外部仓库实现。
- **不是逐文件审计**：核心链路深入跟踪，渠道、前端、模型传输及执行后端按契约和代表性实现核对，未穷尽全部插件、平台或异常组合。
- **静态分析不等于运行验证**：未安装 Hermes 依赖、未执行上游单元测试或构建，未使用真实模型凭据、聊天账号、浏览器登录态或云沙箱。文档中的“支持”不是本次联调成功的声明。
- **不启动不必要服务**：本次只下载源码并写文档，未运行安装脚本、Gateway、定时任务或 Agent，不改变共享机器的 Python/Node 环境。
- **交付校验**：检查文档相对链接、源码固定提交链接及行号、关键符号、Markdown 围栏、子模块引用和源码工作树状态。这些检查证明交付可追溯，不替代产品运行或性能测试。

## 阅读建议

1. 产品文档：先读定位、能力矩阵、场景和边界。
2. 技术文档：先读架构图和单次任务链路，再读持久化、学习机制及调度恢复。
3. 通过源码索引进入实现，不仅依赖文件名推断职责。
4. 部署试用前，阅读固定快照的 [README](https://github.com/NousResearch/hermes-agent/blob/84447581ed38b4d56e388ec1ce6783aac09ab88c/README.md) 与[官方安装说明](https://github.com/NousResearch/hermes-agent/blob/84447581ed38b4d56e388ec1ce6783aac09ab88c/apps/docs/content/en/getting-started/installation.md)，单独准备隔离环境和凭据。

> 该快照的运行工具链为 Python 3.14、Node 26。Python 包元数据中的 `>=3.11,<3.15` 同时承载旧安装的升级兼容，不应解读为完整运行支持 Python 3.11 至 3.14。具体依据见技术文档。

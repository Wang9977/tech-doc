# OpenClaw 源码分析与文档

基于官方仓库的固定提交，整理 OpenClaw 的产品能力与技术实现。本文档集为中文独立分析，不是官方文档的翻译，也不是基于早期版本的架构推测。

## 交付内容

| 内容 | 入口 | 适合读者 |
| --- | --- | --- |
| 产品文档 | [OpenClaw 产品文档](docs/openclaw-product.md) | 产品经理、业务负责人、方案与选型人员 |
| 技术文档 | [OpenClaw 技术架构与实现原理](docs/openclaw-technical.md) | 架构师、研发、运维与二次开发人员 |
| 官方源码（本地 `source/` 子模块） | [固定提交源码快照](https://github.com/openclaw/openclaw/tree/c166565954237439d4dce60de7e899e8a58e51ca) | 需要对照实现继续研究的人员 |

产品文档回答“有什么功能、适合什么场景、解决什么问题”；技术文档回答“由哪些组件组成、请求如何执行、状态如何保存、为什么这样设计”。

## 源码基线

| 项目 | 本次基线 |
| --- | --- |
| 官方仓库 | <https://github.com/openclaw/openclaw> |
| 下载日期 | 2026-12-08，UTC+08:00 |
| 源码获取方式 | Git 浅子模块，位于仓库根目录下的 `openclaw/source/`；按下文命令获取固定提交 |
| 下载时分支 | `main` |
| 完整提交 | `c166565954237439d4dce60de7e899e8a58e51ca` |
| 提交时间 | 2026-12-08 05:33:08 UTC |
| 源码包版本 | `2026.12.4`，来自 [package.json](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/package.json)；不等同于本次验证了同名发布包或发布标签 |
| 许可证 | [MIT，OpenClaw Foundation](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/LICENSE)；第三方组件另见 [THIRD_PARTY_NOTICES.md](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/THIRD_PARTY_NOTICES.md) |
| 下载形态 | 可浏览的完整工作树及单层 Git 历史；不是完整历史克隆，未安装运行依赖 |
| 固定在线源码 | [该提交的仓库快照](https://github.com/openclaw/openclaw/tree/c166565954237439d4dce60de7e899e8a58e51ca) |

本项目的说明、文档和源码统一位于仓库根目录下的 `openclaw/` 中，只提交分析文档与固定版本的 OpenClaw 子模块引用，不重复上传上游源码。文档位于本目录的 [docs/](docs/)，没有修改上游业务实现。源码引用统一指向固定提交的 GitHub 地址，确保本地阅读和 GitHub 浏览都能跳转；需要离线对照时获取 `openclaw/source/` 子模块。

## 目录结构

以下路径相对于仓库根目录：

```text
openclaw/
|-- README.md
|-- docs/
|   |-- openclaw-product.md
|   `-- openclaw-technical.md
`-- source/                    # 固定提交的官方源码子模块
```

## 获取文档与源码

只阅读文档时，直接浏览本仓库即可，无需下载 OpenClaw。

需要同时获取分析基线的源码：

```bash
git clone --recurse-submodules --shallow-submodules https://github.com/Wang9977/tech-doc.git
cd tech-doc
git submodule status -- openclaw/source
```

如果已经克隆了文档仓库但没有获取子模块，在仓库根目录执行：

```bash
git submodule update --init --depth 1 -- openclaw/source
```

子模块固定在上表中的完整提交。不要使用 `git submodule update --remote` 代替上述命令，否则可能转向与文档不一致的版本。

## 分析与验证口径

- **主要证据是源码**：阅读了 Gateway 启动与协议、渠道分发、路由、Session Controller、Agent loop、harness、工具与插件、状态数据库、记忆、调度、投递恢复，以及代表性客户端实现。
- **官方文档是补充证据**：用于核对安装条件、平台限制、信任边界与使用方式；源码与使用说明分别标注，不把 README 中的能力清单当作完整实现证明。
- **不是逐文件审计**：核心链路深入跟踪，渠道和设备采用代表性实现抽样，不声称穷尽全部插件、平台或异常组合。
- **测试存在不代表本次通过**：技术文档列出的上游测试用于说明验证意图；本次未安装依赖、未执行 OpenClaw 单元测试或构建，未使用真实模型、渠道账号或设备。
- **本地运行条件**：当前 Node 为 `v24.14.0`，低于该提交要求的 `>=24.16.0 <25 || >=26.1.0`。本次交付是源码下载与文档分析，没有为此更改共享环境的 Node 或安装全局软件。
- **交付校验**：检查文档相对链接、固定提交源码链接及行号边界、关键符号、Markdown 代码围栏、分析基线与源码工作树状态。该校验验证文档可追溯性，不替代产品运行测试。

## 建议阅读顺序

1. 产品文档：先读定位、能力矩阵、场景和边界。
2. 技术文档：先读整体架构图，再跟踪“消息到回复”主链路。
3. 按技术文档的源码索引定位函数、协议与数据库结构。
4. 需要试用时，参照该快照的 [官方快速开始](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/README.md) 和 [架构说明](https://github.com/openclaw/openclaw/blob/c166565954237439d4dce60de7e899e8a58e51ca/docs/concepts/architecture.md)，在满足运行要求、准备好凭据后另行部署。

> 文档结论仅对应上述提交。以后更新源码时，应重新检查渠道打包方式、Agent harness、数据库结构、默认并发与平台支持，不能仅替换版本号。

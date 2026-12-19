---
tags:
  - github-trending
  - daily
date: 2026-12-19
created: 2026-12-19T01:55:42.687Z
---

# 2026-12-19 GitHub Trending Top 10

## 1. [mattpocock/skills](https://github.com/mattpocock/skills)
- **语言**: Shell
- **Stars**: 352,088
- **简介**: Skills for Real Engineers. Straight from my .agents directory.

### AI 总结
**简介**: Matt Pocock 分享的日常工程用 AI Agent 技能集合，强调小型、可组合、可自由改造，而非"氛围编程"。

**核心功能**:
- 提供 `/grill-me`、`/grill-with-docs` 等技能，通过"拷问式"提问让 Agent 在动手前充分澄清需求，解决开发者与 AI 之间的沟通偏差
- 通过 `/setup-matt-pocock-skills` 一次性配置 issue tracker、triage 标签和文档保存位置
- 支持 `/triage` 等工程与效率类技能，覆盖真实开发流程中的常见场景

**技术亮点**: 以 Shell 脚本实现，兼容 Claude Code、Codex、GitHub Copilot、Gemini CLI 及任意 Agent（通过 `npx skills` 安装）；插件可自动更新，也支持按 commit SHA 精确锁定版本，并可用 `skills-lock.json` 记录来源；设计上刻意保持小而可组合，不接管流程控制权，便于用户自行修改。

---
## 2. [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)
- **语言**: TypeScript
- **Stars**: 4,079
- **简介**: Cinematic launch films and motion design from code, directed by your coding agent.

### AI 总结
**简介**: Cinetic 是一个面向编码代理（coding agent）的动态设计技能，让代理根据简介自动完成脚本撰写、画面动画、配乐剪辑与导出检查，交付成片及可修改的源代码。

**核心功能**:
- 为代理提供“电影级”启动影片、功能演示、产品更新和科普短片的制作能力，输出成片与可编辑源码
- Cinetic Studio 技能包：撰写脚本、动画化画面、按音乐剪辑、校验导出结果
- 提供 Codex CLI 与 Claude Code 插件，安装后即可调用（`$cinetic-studio`）
- 附带示例项目（Jump、Launch、Loop）与剪辑地图，便于学习镜头衔接与节奏
- 本地渲染工具链，支持自定义渲染器

**技术亮点**: 基于 TypeScript 与 Remotion 生态构建；本地工具依赖 Python 3.10+（numpy、scipy、skia-python、uharfbuzz、opencv）与 FFmpeg（libx264/ffprobe）；默认输出 1920×1080 @60fps，支持本地文件参考对比时序与运动，并提供字体排版、遮罩、合成特效等方向指南。

---
## 3. [openai/plugins](https://github.com/openai/plugins)
- **语言**: JavaScript
- **Stars**: 12,020
- **简介**: OpenAI Plugins

### AI 总结
**简介**: OpenAI 官方维护的 Codex 插件示例集合仓库，提供多种可复用的插件模板与完整示例。

**核心功能**:
- 每个插件位于 `plugins/<name>/` 目录下，包含必需的 `.codex-plugin/plugin.json` 清单文件
- 支持可选扩展组件：`skills/`、`.app.json`、`.mcp.json`、插件级 `agents/`、`commands/`、`hooks.json`、`assets/` 等
- 提供默认市场配置（`.agents/plugins/marketplace.json`）及 API Key 登录用户专用市场配置
- 涵盖多个领域示例插件：Figma（设计系统集成）、Notion（知识管理）、iOS/macOS/Web 应用构建、Expo/React Native、Netlify、Remotion、Google Slides 等

**技术亮点**: 基于 JavaScript 生态，采用插件清单驱动的模块化架构，支持 Skills 与 MCP（Model Context Protocol）双模式扩展，覆盖设计工具、知识库、移动端/桌面端/Web 开发及部署工作流等多种场景。

---
## 4. [php/php-src](https://github.com/php/php-src)
- **语言**: C
- **Stars**: 41,990
- **简介**: The PHP Interpreter

### AI 总结
**简介**: PHP 官方解释器源码仓库，一个广泛应用于 Web 开发的通用脚本语言实现。

**核心功能**:
- 提供 PHP 语言的完整解释器实现（C 语言编写）
- 支持从源码构建、测试（`make test`）与安装（`make install`）
- 内置大量核心扩展，并可通过 PIE/PECL 安装第三方扩展
- 提供预编译二进制包（Windows 等平台）

**技术亮点**: C 语言实现；使用 autoconf/bison/re2c 构建工具链；内置并行测试套件；采用 Modified BSD（BSD-3-Clause）许可证；通过 RFC 流程管理新特性，GitHub PR 协作开发。

---
## 5. [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills)
- **语言**: Python
- **Stars**: 6,598
- **简介**: Skills for the Gemini API, SDK and model/agent interactions

### AI 总结
**简介**: 面向 Gemini API、SDK 及模型/智能体交互的技能库，为 AI 编程助手补充最新的 Gemini API 开发上下文。

**核心功能**:
- `gemini-api-dev`：覆盖 Gemini 交互 API 与决策 API 的文本生成、多轮对话、流式输出、函数调用、结构化输出、图像/音乐/语音生成与编辑、Deep Research 等，支持 Python 与 TypeScript SDK
- `gemini-api-cli`：通过 `gemini-api` 命令行调用 Gemini API，支持文本与媒体生成、文件/YouTube 分析、转录、`--jq`/`--body` 脚本化
- `gemini-embeddings-rag`：基于 Gemini 嵌入与 File Search 构建 RAG，含检索设计、向量存储、元数据过滤与引用
- `gemini-live-api-dev`：实时双向音视频流应用（Live Interactions API、WebRTC/WebSocket、临时鉴权令牌、语音活动检测、重连、实时翻译/转录）
- `gemini-omni-flash-api`：专注 Gemini Omni 1.2 Flash 的视频生成与编辑、首尾帧过渡、视频延长
- `genie-4-live-world`：基于 Genie 4 的实时交互式 3D/视频世界生成与模拟

**技术亮点**: 采用轻量级“技能（Skills）”机制为智能体注入时效性知识，弥补模型训练截止后的知识缺口；官方评测显示接入后生成正确 API 代码的比例提升至 87%（Gemini 3 Flash）与 96%（Gemini 3.1 Pro）；支持通过 Vercel skills CLI、Context7、Antigravity 及 Claude Code 等多种方式安装。

---
## 6. [commaai/openpilot](https://github.com/commaai/openpilot)
- **语言**: Python
- **Stars**: 65,851
- **简介**: openpilot is an operating system for robotics. Currently, it upgrades the driver assistance system on 300+ supported cars.

### AI 总结
**简介**: openpilot 是 comma.ai 开发的机器人操作系统，目前可为 325+ 款车型升级驾驶辅助系统。

**核心功能**:
- 为支持的车辆提供升级版驾驶辅助（ADAS）能力
- 支持在 comma four、comma 3X、chestnut 等硬件上运行
- 提供 release、staging、nightly 等多条预构建分支，便于选择稳定性与新鲜度
- 通过 car harness 连接设备与车辆，安装流程较为标准化

**技术亮点**: 主要使用 Python 开发，采用 MIT 许可证；支持通过 URL 安装自定义软件，并可在非官方硬件上运行（非即插即用）；拥有完善的文档、路线图、社区 Discord 与贡献指南，测试通过 GitHub Actions 持续集成。

---
## 7. [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice)
- **语言**: HTML
- **Stars**: 73,615
- **简介**: from vibe coding to agentic engineering - practice makes claude perfect

### AI 总结
**简介**: 一份关于 Claude Code 最佳实践的开源指南，帮助开发者从“氛围编程”进阶到“智能体工程”。

**核心功能**:
- 系统梳理 Claude Code 的核心概念：Subagents、Commands、Skills、Workflows、Hooks、MCP Servers、Plugins、Settings 等
- 为每个概念提供“最佳实践”文档与“已实现”示例代码，便于对照学习
- 提供编排工作流（Orchestration Workflow）示例，展示多智能体协作方式
- 汇总 Boris Cherny（Claude Code 作者）及社区的技巧与经验

**技术亮点**: 以 HTML 构建的文档型仓库，采用标签徽章（Agents/Commands/Skills）分类导航；内容与 Claude Code 官方文档深度联动，并包含 Skills 在大型 monorepo 中的实践报告。

---
## 8. [obra/superpowers](https://github.com/obra/superpowers)
- **语言**: Shell
- **Stars**: 340,468
- **简介**: An agentic skills framework & software development methodology that works.

### AI 总结
**简介**: Superpowers 是一个面向编码智能体的完整软件开发方法论框架，基于一组可组合的 skills 和初始指令构建，让 AI 编码智能体自动遵循规范化的开发流程。

**核心功能**:
- **需求澄清与规格设计**：智能体启动后不会直接写代码，而是先通过对话挖掘真实需求，并将规格分块展示以便阅读和确认
- **实现计划生成**：设计确认后生成详细的实现计划，强调真正的红/绿 TDD、YAGNI 和 DRY 原则
- **子智能体驱动开发**：用户确认后启动 subagent-driven-development 流程，由多个智能体逐项完成工程任务并相互审查，可自主连续工作数小时不偏离计划
- **多平台安装支持**：提供 Claude Code、Codex、Cursor、Gemini CLI、Devin CLI、GitHub Copilot CLI、OpenCode 等十余种编码智能体平台的安装方式
- **技能自动触发**：skills 会自动触发，无需用户额外操作

**技术亮点**: 采用可组合的 skills 架构，以 Shell 为主要实现语言；核心设计理念是将软件工程方法论（TDD、YAGNI、DRY）编码为智能体可自动执行的技能体系，并支持跨多种 AI 编码平台的插件/扩展分发机制。

---
## 9. [unitycatalog/unitycatalog](https://github.com/unitycatalog/unitycatalog)
- **语言**: Java
- **Stars**: 4,037
- **简介**: Open, Multi-modal Catalog for Data & AI

### AI 总结
**简介**: Unity Catalog 是一个面向数据与 AI 的开源多模态统一目录与治理平台，提供统一的元数据管理、审计与安全控制能力。

**核心功能**:
- **统一目录**：通过单一接口治理、审计和保护表格数据、非结构化资产、AI 模型、Agent 及 MCP 等各类数据与 AI 资产
- **Unity Ontology（原型，1.0 版本推出）**：面向 AI Agent 的开放治理上下文层，支持业务定义（Pages）、外部知识同步（Snippets）、领域管理、RDF/OWL 互操作及内置 MCP 端点
- **开放 API 与实现**：提供 OpenAPI 规范与 Apache 2.0 开源实现，兼容 Apache Hive Metastore API 和 Apache Iceberg REST Catalog API
- **多格式支持**：可扩展支持 Delta Lake、Apache Iceberg、Apache Hudi（通过 UniForm）、Parquet、JSON、CSV 等多种格式
- **多引擎支持**：通过开放 API，被目录管理的数据可被多种主流计算引擎读取
- **多模态资产**：支持表格、文件、函数、AI 模型等各类数据与 AI 资产

**技术亮点**: 基于 Java 开发；采用 OpenAPI 规范驱动；兼容 Hive Metastore 与 Iceberg REST Catalog 生态；内置 Streamable HTTP MCP 端点供 AI Agent 调用；由 LF AI & Data Foundation（Linux 基金会旗下）托管，属于沙盒项目；拥有 AWS、Google Cloud、Microsoft Azure、NVIDIA、Databricks 生态伙伴等广泛社区支持。

---
## 10. [fastrepl/anarlog](https://github.com/fastrepl/anarlog)
- **语言**: Rust
- **Stars**: 10,588
- **简介**: Open-source, local-first AI notepad for private meetings. Bot-free, local SQLite, BYOK & native Rust/GPUI alternative to Granola.

### AI 总结
**简介**: anarlog 是一款开源、本地优先的 AI 会议记事本，作为 Granola 的替代方案，无需机器人入会即可记录会议内容。

**核心功能**:
- 无机器人参会：直接采集设备音频，不会出现在会议参与者列表中
- 本地转录与笔记：内置 Whisper 等模型支持设备端转录，笔记和转录文本存储在本地 SQLite 数据库中
- 可选的本地 AI 推理：支持 Ollama、LM Studio 等本地模型服务进行摘要与对话
- 数据可读可导出：录音为本地文件，支持 Markdown 导出

**技术亮点**: 使用 Rust 与 GPUI 构建原生桌面应用；本地优先架构（SQLite + 本地文件）；支持 BYOK（自带 API Key）；提供 macOS、Linux（APT/AppImage/Arch）、Windows 多平台构建。

---

---
tags:
  - github-trending
  - daily
date: 2026-12-17
created: 2026-12-17T01:55:43.294Z
---

# 2026-12-17 GitHub Trending Top 10

## 1. [openai/plugins](https://github.com/openai/plugins)
- **语言**: JavaScript
- **Stars**: 10,151
- **简介**: OpenAI Plugins

### AI 总结
**简介**: OpenAI Codex 插件示例集合仓库，提供多种可直接参考的插件实现。

**核心功能**:
- 每个插件位于 `plugins/<name>/` 目录，包含必需的 `.codex-plugin/plugin.json` 清单及可选的 `skills/`、`.app.json`、`.mcp.json`、`agents/`、`commands/`、`hooks.json`、`assets/` 等配套文件
- 默认插件市场配置位于 `.agents/plugins/marketplace.json`，API key 登录用户使用独立的 `.agents/plugins/api_marketplace.json`
- 提供多个完整示例插件：Figma（Code to Canvas、Code Connect、设计系统规则）、Notion（规划/研究/会议/知识管理）、iOS/macOS/Web 应用构建、Expo/React Native、Netlify、Remotion、Google Slides 等

**技术亮点**: 基于 JavaScript 生态，采用插件化架构，支持 skills 与 MCP（Model Context Protocol）后端插件包，覆盖设计工具集成、移动端/桌面端/Web 开发工作流及部署支付等场景。

---
## 2. [danieldaeschle/rusty-teams](https://github.com/danieldaeschle/rusty-teams)
- **语言**: Rust
- **Stars**: 2,634
- **简介**: A fast, native Microsoft Teams chat client.

### AI 总结
**简介**: Rusty Teams 是一个用 Rust 编写的原生 Microsoft Teams 聊天客户端，支持 Windows、Linux 和 macOS，登录即可使用。

**核心功能**:
- 聊天与频道：置顶顺序、聊天文件夹、隐藏团队、频道帖子、已读回执、输入指示、在线状态、活动流、离线全文搜索及 `Ctrl+K` 快速切换
- 消息与编辑器：发送/编辑/删除/表情回应/引用回复/转发/固定/@提及，支持图片、文件、链接预览、GIF、贴纸、Adaptive Cards、Markdown 快捷输入、定时发送与草稿持久化
- 通话与会议（尚不稳定）：1:1 与群组通话、来电提示、会议大厅与参会者列表、视频、屏幕共享、背景模糊、实时字幕、主持人控制、迷你窗口
- 日历：Outlook 日历，可选合并 Google Calendar 账户
- Agents（MCP）：本地 MCP 服务器（默认关闭），允许代理读取指定聊天并提议回复，由用户确认发送；支持 Claude Code、Codex CLI、Copilot CLI、VS Code、Cursor 一键配置
- 应用特性：Windows 自动更新、Linux 可选更新、访客组织切换、单实例、托盘图标

**技术亮点**: 使用 Rust 2024 与 GPUI 构建原生 UI；复用 Teams Web 应用相同的 Web API 与实时 socket 同步；从本地缓存启动；密码不经过客户端，Microsoft 会话保留在登录浏览器配置中，Google Calendar 刷新令牌存入系统密钥环；提供本地 MCP 服务器以支持代理集成。

---
## 3. [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)
- **语言**: TypeScript
- **Stars**: 108,650
- **简介**: Open-source AI video editor: edit your own footage, or create and remake any video with Claude Code, Codex or the free Studio app. Write HTML, render MP4. By HeyGen.

### AI 总结
**简介**: HyperFrames 是 HeyGen 开源的 AI 视频编辑器，通过编写 HTML/CSS/JS 并渲染为确定性 MP4 视频，面向人类用户与 AI Agent 双场景。

**核心功能**:
- 支持描述生成视频、导入自有素材或复刻已有视频，产出可逐帧编辑的真实项目
- 提供浏览器版 Studio（无需安装）、CLI 本地运行，以及 Claude Code / Codex / Cursor 等 AI 编码 Agent 的 skills 集成
- 渲染核心可作为托管式创作工作流的底层引擎

**技术亮点**: TypeScript 实现，Apache 2.0 协议；将 HTML、CSS、JavaScript、媒体与可定位动画（seekable animations）转换为确定性 MP4；无需 React；要求 Node.js >= 22.19，已发布 npm 包 `hyperframes`。

---
## 4. [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice)
- **语言**: HTML
- **Stars**: 71,364
- **简介**: from vibe coding to agentic engineering - practice makes claude perfect

### AI 总结
**简介**: 一个关于 Claude Code 最佳实践的开源知识库，涵盖从“氛围编程”到“智能体工程”的实践指南。

**核心功能**:
- 汇总 Claude Code 各类概念的最佳实践与实现示例，包括 Subagents、Commands、Skills、Hooks、MCP Servers、Plugins、Settings 等
- 提供编排工作流（Orchestration Workflow）示例，如天气编排器命令
- 收录官方文档链接、社区资源及 Boris Cherny（Claude Code 作者）的推文技巧

**技术亮点**: 以 HTML 为主要语言构建文档站点，采用 `.claude/` 目录结构组织 Agents、Commands、Skills 等配置文件，并通过徽章标签体系区分“最佳实践”与“已实现”内容，便于快速检索与对照学习。

---
## 5. [mattpocock/skills](https://github.com/mattpocock/skills)
- **语言**: Shell
- **Stars**: 349,671
- **简介**: Skills for Real Engineers. Straight from my .agents directory.

### AI 总结
**简介**: Matt Pocock 分享的个人 AI Agent 技能集合，面向真实工程开发而非“氛围编程”，强调小而可组合、可自由改造。

**核心功能**:
- 提供 `/grill-me` 与 `/grill-with-docs` 等技能，通过“拷问式”提问对齐需求，解决开发者与 Agent 之间的沟通偏差
- 支持 `/triage` 等工程流程技能，配合 Issue 追踪器与标签体系进行任务分诊
- 通过 `/setup-matt-pocock-skills` 一次性配置 Issue 追踪器、标签与文档保存位置
- 兼容 Claude Code、Codex、GitHub Copilot、Gemini CLI 及 Cursor、Windsurf、Amp 等任意 Agent

**技术亮点**: 以 Shell 脚本与插件市场机制分发，支持插件自动更新或 `npx skills` 手动安装；可按 commit SHA 精确锁定技能版本，并用 `skills-lock.json` 记录来源；技能设计轻量、可组合、模型无关，便于用户自行修改与扩展。

---
## 6. [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)
- **语言**: Python
- **Stars**: 18,015
- **简介**: Autonomous Hacking Agent for Red Team

### AI 总结
**简介**: Decepticon 是一个面向红队测试的自主 AI 黑客代理（Autonomous Hacking Agent），使用 Python 开发。

**核心功能**:
- 自主执行红队渗透测试任务
- 提供多语言文档支持（英语、韩语）
- 配备 Discord 社区、官网与在线文档

**技术亮点**:
- 基于 Python 构建，采用 AI 代理架构实现自动化攻击流程
- 项目正在进行 Rust 重写，并计划推出 Windows/Linux/macOS 桌面应用
- 采用 Apache 2.0 开源许可证

---
## 7. [Zaneris/passenger](https://github.com/Zaneris/passenger)
- **语言**: C#
- **Stars**: 1,911
- **简介**: An open-source IDE for C# and .NET, built with Avalonia, for Windows, macOS and Linux: a Roslyn-powered editor, its own debugger with Hot Reload, a CPU and memory profiler, XAML tooling for Avalonia and WPF, and an MCP server for coding agents.

### AI 总结
**简介**: Passenger 是一个基于 Avalonia 构建的免费开源 C#/.NET 跨平台 IDE，内置 Roslyn 驱动的编辑器、调试器、性能分析器和 XAML 工具，并支持 AI 编码代理通过 MCP 驱动。

**核心功能**:
- **回溯调试与热重载**：记录程序运行过程，支持从任意断点（含未处理异常）回溯调用栈与变量值；支持热重载、Smart Step Into、快照点及多程序同时调试
- **CPU 与内存分析**：提供调用树、火焰图及堆快照对比
- **DB Deck 数据库工具**：支持 SQLite、PostgreSQL、SQL Server、MySQL、MongoDB、Redis、DynamoDB 及 Azure/AWS 数据库的浏览、查询与事务编辑
- **设计器与实时视图**：Windows Forms 设计器、Avalonia/WPF/.NET MAUI 的 XAML 实时预览、Live Visual Tree 及 XAML 热重载
- **测试与覆盖率**：行/分支覆盖率标注、保存即重跑受影响测试，支持 xUnit、NUnit、MSTest、TUnit 及 Godot 测试框架，失败测试附带窗口截图
- **AI 代理集成**：Claude Code、Codex、GitHub Copilot、Antigravity 等 MCP 代理可通过 Passenger 构建、测试、调试和分析应用
- **容器与 Aspire 调试**：支持 compose 文件、Dockerfile、AppHost 中所有 .NET 服务的调试、重载与分析
- **Blazor WebAssembly 浏览器内调试**：与服务端代码并列调试，热重载保持页面运行
- **Godot 4 游戏开发**：支持 C# 与 GDScript 的运行、调试、分析与热重载
- **本地历史与三方合并**：记录文件历史版本，合并 Git 冲突

**技术亮点**:
- 基于 .NET 11 构建并内置运行时，支持 C# 15 语法（如 union 类型），项目可面向 .NET 8 及以上
- 使用 Avalonia 实现 Windows/macOS/Linux 跨平台原生运行（含 Apple Silicon 与 Intel Mac）
- 编辑器由 Roslyn 驱动，支持反编译库调试
- 采用

---
## 8. [horizon-rust/horizon](https://github.com/horizon-rust/horizon)
- **语言**: Rust
- **Stars**: 14,846
- **简介**: Minecraft 26.3 rewritten in Rust.

### AI 总结
**简介**: Horizon 是用 Rust 从零重写的 Minecraft 26.3 客户端与服务器，兼容原版存档与服务器，主打更高性能与原生 Mod 支持。

**核心功能**:
- 原版体验：支持生存、创造、硬核模式及全部维度，地形、生物、村民、红石与原版一致，可直接打开现有存档
- 多人游戏：可连接原版与 Horizon 服务器、局域网联机，支持邀请码分享世界，也可自建服务器
- Mod 与光影：内置 Mod 系统（如缩放、小地图）并支持光影包，提供 Mod 目录与开发文档
- 超越原版：视距可达 1,024 区块、HDR、手柄支持、画质预设与动态光源
- 专用服务器：高性能、低内存占用、近乎即时启动

**技术亮点**: 完全使用 Rust 重写；官方基准测试显示启动速度比加载 Mod 的 Java 版快约 3.5 倍，在 Sodium 等优化 Mod 基础上 FPS 提升约 38%（Ryzen 7 9800X3D + RTX 5080 环境）；自带 Rust 服务端并运行官方 SMP 服务器。需用户自备 Minecraft: Java Edition 26.3 正版，支持 Windows（x64/ARM64）、macOS 12+ 与 Linux x86-64。

---
## 9. [jamwithai/production-agentic-rag-course](https://github.com/jamwithai/production-agentic-rag-course)
- **语言**: Python
- **Stars**: 10,924
- **简介**: 

### AI 总结
**简介**: 一个面向学习者的生产级 RAG（检索增强生成）系统实战课程项目，通过构建 arXiv 论文策展助手，分 7 周循序渐进掌握 AI 工程核心技能。

**核心功能**:
- 自动抓取并解析 arXiv 学术论文，构建自动化数据管道
- 实现 BM25 关键词检索、混合检索（关键词 + 语义向量）与智能分块
- 完整的 RAG 流水线：本地 LLM、流式响应、Gradio 交互界面
- 生产级监控（Langfuse 追踪）与 Redis 缓存优化
- 基于 LangGraph 的 Agentic RAG：智能决策、文档评分、查询重写、幻觉防护
- Telegram Bot 移动端对话接入

**技术亮点**: 采用 Python 3.12+、FastAPI、OpenSearch、PostgreSQL、Docker Compose、Airflow、Redis、Langfuse、LangGraph 等技术栈；遵循"先夯实搜索基础、再叠加 AI 语义增强"的行业最佳实践路径，而非直接跳到向量检索。

---
## 10. [vllm-project/vllm-ascend](https://github.com/vllm-project/vllm-ascend)
- **语言**: Python
- **Stars**: 3,373
- **简介**: Community maintained hardware plugin for vLLM on Huawei Ascend

### AI 总结
**简介**: vllm-ascend 是 vLLM 在华为昇腾（Ascend）NPU 上的社区维护硬件插件，用于在昇腾硬件上运行 vLLM 推理引擎。

**核心功能**:
- 为 vLLM 提供昇腾 NPU 硬件适配与后端支持
- 支持大模型推理部署，包括大规模专家并行（Expert Parallelism, EP）
- 提供版本化的官方文档与支持矩阵（Support Matrix），方便按版本选型

**技术亮点**: 基于 Python 实现，作为 vLLM 的硬件插件（plugin）架构接入，与 vLLM 主项目解耦；配套完善的文档站、社区论坛（Slack #SIG-Ascend、Discussions）与每周例会机制，并持续发布官方版本（如 v0.13.0 ~ v0.30.0 系列）。

---

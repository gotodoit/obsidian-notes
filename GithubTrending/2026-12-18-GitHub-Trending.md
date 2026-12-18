---
tags:
  - github-trending
  - daily
date: 2026-12-18
created: 2026-12-18T01:55:43.052Z
---

# 2026-12-18 GitHub Trending Top 10

## 1. [openai/plugins](https://github.com/openai/plugins)
- **语言**: JavaScript
- **Stars**: 11,294
- **简介**: OpenAI Plugins

### AI 总结
**简介**: OpenAI 官方维护的 Codex 插件示例集合仓库，展示插件目录结构与多种功能插件实现。

**核心功能**:
- 提供插件标准目录规范：每个插件位于 `plugins/<name>/`，需包含 `.codex-plugin/plugin.json` 清单，可选 `skills/`、`.app.json`、`.mcp.json`、`agents/`、`commands/`、`hooks.json`、`assets/` 等配套文件
- 通过 `.agents/plugins/marketplace.json` 定义默认插件市场，并为 API key 登录用户提供独立的 `.agents/plugins/api_marketplace.json`
- 收录多个领域插件示例：Figma（Code to Canvas、Code Connect、设计系统规则）、Notion（规划/研究/会议/知识管理）、iOS/macOS SwiftUI 应用开发、Web 应用（部署/UI/支付/数据库）、Expo/React Native（SDK 升级、EAS 工作流）、Netlify、Remotion、Google Slides 等

**技术亮点**: 基于 JavaScript 生态，采用清单驱动的插件架构，支持技能（skills）、MCP 服务、自定义命令与钩子等多层扩展机制，并区分默认市场与 API key 用户市场两套分发路径。

---
## 2. [mattpocock/skills](https://github.com/mattpocock/skills)
- **语言**: Shell
- **Stars**: 350,904
- **简介**: Skills for Real Engineers. Straight from my .agents directory.

### AI 总结
**简介**: Matt Pocock 分享的日常工程实践 Agent Skills 集合，强调小而可组合、可自由改造，而非“氛围编程”。

**核心功能**:
- 提供 `/grill-me` 与 `/grill-with-docs` 等技能，通过“拷问式”提问帮 Agent 明确需求，解决沟通偏差
- 通过 `/setup-matt-pocock-skills` 一次性配置 issue tracker、triage 标签和文档保存位置
- 支持 `/triage` 等工程与效率类技能，按标签处理工单

**技术亮点**:
- 技能设计小巧、易改写、可组合，兼容任意模型
- 支持 Claude Code、Codex、GitHub Copilot、Gemini CLI 等多种 Agent 的插件/手动安装方式
- 可通过 `npx skills` 安装并锁定 commit（`skills-lock.json`），便于版本复现

---
## 3. [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice)
- **语言**: HTML
- **Stars**: 72,567
- **简介**: from vibe coding to agentic engineering - practice makes claude perfect

### AI 总结
**简介**: 一个面向 Claude Code 的实践指南仓库，涵盖从 "vibe coding" 到 "agentic engineering" 的最佳实践与实现示例。

**核心功能**:
- 汇总 Claude Code 各核心概念的最佳实践与实现：Subagents、Commands、Skills、Hooks、MCP Servers、Plugins、Settings
- 提供编排工作流（Orchestration Workflow）示例，如 `.claude/commands/weather-orchestrator.md`
- 收录官方 Skills、面向大型 monorepo 的 Skills 报告，以及 Boris Cherny 等社区技巧与资源链接

**技术亮点**: 以 `.claude/` 目录结构组织 agents、commands、skills、hooks 与 settings 配置文件；采用 HTML 徽章与 SVG 标签系统区分 "最佳实践" 与 "已实现" 内容，便于快速检索对应文档与源码。

---
## 4. [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills)
- **语言**: Python
- **Stars**: 5,999
- **简介**: Skills for the Gemini API, SDK and model/agent interactions

### AI 总结
**简介**: 谷歌官方推出的 Gemini API 技能库，为 AI 编程助手补充 Gemini API、SDK 及模型交互的最新知识，弥补大模型训练数据滞后的知识缺口。

**核心功能**:
- `gemini-api-dev`：Gemini API 应用开发技能，覆盖文本生成、多轮对话、流式输出、函数调用、结构化输出、图像/音乐/语音生成、Deep Research 等，支持 Python 与 TypeScript SDK
- `gemini-api-cli`：通过命令行调用 Gemini API，支持文本与媒体生成、文件与 YouTube 分析、转录、Deep Research 等
- `gemini-embeddings-rag`：基于 Gemini Embeddings 与 File Search 构建 RAG 应用
- `gemini-live-api-dev`：实时双向音视频流应用开发，支持 WebRTC/WebSocket、语音活动检测、实时翻译与转录
- `gemini-omni-flash-api`：面向 Gemini Omni 1.2 Flash 的视频生成与编辑技能
- `genie-4-live-world`：基于 Genie 4 的实时交互式 3D/视频世界生成与模拟

**技术亮点**: 以轻量级 "Skills" 方式为 Agent 注入最新 API 上下文；官方评测显示，启用技能后 Agent 生成符合最佳实践的 API 代码正确率在 Gemini 3 Flash 上达 87%、Gemini 3.1 Pro 上达 96%；支持通过 Vercel skills CLI、Context7 CLI、Antigravity、Claude Code 等多种工具链安装。

---
## 5. [danieldaeschle/rusty-teams](https://github.com/danieldaeschle/rusty-teams)
- **语言**: Rust
- **Stars**: 3,075
- **简介**: A fast, native Microsoft Teams chat client.

### AI 总结
**简介**: Rusty Teams 是一个用 Rust 编写的原生 Microsoft Teams 客户端，支持 Windows、Linux 和 macOS，主打轻量快速与直接登录使用。

**核心功能**:
- 聊天与频道：支持置顶排序、聊天文件夹、频道帖子与回复、已读回执、输入状态、在线状态、活动流、离线全文搜索及 `Ctrl+K` 快速切换
- 消息与编辑器：发送/编辑/删除/表情回应/引用回复/转发/保存/置顶/@提及，支持图片、文件、链接预览、GIF、贴纸、Adaptive Cards，Markdown 快捷输入、表情选择、定时发送与草稿持久化
- 通话与会议（尚不稳定）：1:1 与群组通话、来电提示、会议大厅、视频、屏幕共享、背景模糊、实时字幕、主持人控制（准入、静音、置顶、聚焦、移除）及迷你窗口
- 日历：支持 Outlook 日历，可选合并 Google Calendar 账户
- Agents（MCP）：内置本地 MCP 服务器（默认关闭），允许代理读取授权聊天并提出回复或表情建议，由用户确认发送；支持 Claude Code、Codex CLI、Copilot CLI、VS Code、Cursor 一键配置
- 应用体验：Windows 自动更新、Linux 可选更新、访客组织切换与未读计数、单实例运行、托盘图标

**技术亮点**: 使用 Rust 2024 与 GPUI 构建原生 UI；复用 Teams Web 应用的 Web API；登录方式因平台而异（Windows 使用内嵌 WebView2，Linux/macOS 借助系统浏览器无头登录）；跨平台打包覆盖 `.exe`、AppImage、deb、rpm、Arch、Flatpak 及 macOS `.app`；采用 MIT 许可证。

---
## 6. [gofiber/fiber](https://github.com/gofiber/fiber)
- **语言**: Go
- **Stars**: 40,986
- **简介**: ⚡️ Express inspired web framework written in Go

### AI 总结
**简介**: Fiber 是一个受 Express 启发的 Go 语言 Web 框架，构建在 Go 最快的 HTTP 引擎 Fasthttp 之上。

**核心功能**:
- 提供类似 Express 的路由与中间件开发体验
- 支持零内存分配的高性能请求处理
- 提供完善的文档、基准测试与社区支持（Discord、Godoc）

**技术亮点**: 基于 Fasthttp 引擎实现极致性能，以零内存分配为设计目标，Go Report Card 评级 A+，具备高测试覆盖率（Codecov）与持续集成测试保障。

---
## 7. [commaai/openpilot](https://github.com/commaai/openpilot)
- **语言**: Python
- **Stars**: 65,356
- **简介**: openpilot is an operating system for robotics. Currently, it upgrades the driver assistance system on 300+ supported cars.

### AI 总结
**简介**: openpilot 是 comma.ai 开发的机器人操作系统，目前可为 325+ 款车型升级驾驶辅助系统。

**核心功能**:
- 为 325+ 款受支持车型提供驾驶辅助系统升级
- 支持在 comma four 设备上安装和运行，提供 release、staging、nightly 等多个预构建分支
- 提供完整的开发工具链和社区协作支持（Discord、贡献文档、路线图）

**技术亮点**: 使用 Python 开发，采用 MIT 许可证；支持通过自定义 URL 安装软件，也可在非官方硬件上运行；具备完善的 CI 测试流程（GitHub Actions）和分层的分支发布策略（release / staging / nightly / nightly-dev）。

---
## 8. [aquasecurity/trivy](https://github.com/aquasecurity/trivy)
- **语言**: Go
- **Stars**: 40,823
- **简介**: Find vulnerabilities, misconfigurations, secrets, SBOM in containers, Kubernetes, code repositories, clouds and more

### AI 总结
**简介**: Trivy 是一款由 Aqua Security 开发的开源综合安全扫描工具，用于检测容器、Kubernetes、代码仓库及云环境中的漏洞、配置错误和敏感信息。

**核心功能**:
- 扫描目标覆盖容器镜像、文件系统、远程 Git 仓库、虚拟机镜像和 Kubernetes 集群
- 检测操作系统包与软件依赖（SBOM）、已知漏洞（CVE）、IaC 配置错误、敏感信息与密钥、软件许可证
- 支持主流编程语言、操作系统和平台

**技术亮点**: 使用 Go 语言开发，提供 CLI 工具（`trivy <target> [--scanners ...] <subject>`），支持多种安装方式（Homebrew、Docker、二进制下载），并与 GitHub Actions、Kubernetes Operator、VS Code 插件等生态深度集成，采用 Apache-2.0 许可证。

---
## 9. [Zaneris/passenger](https://github.com/Zaneris/passenger)
- **语言**: C#
- **Stars**: 2,164
- **简介**: A free, open-source IDE for C# and .NET on Windows, macOS and Linux: step back debugging, Hot Reload, a CPU and memory profiler, database tools, live XAML previews, Godot games, Aspire and containers, and tools your AI coding agent can use.

### AI 总结
**简介**: Passenger 是一款免费开源的跨平台 C#/.NET IDE，内置回退调试、热重载、性能分析和数据库工具，并支持 AI 编码代理直接驱动。

**核心功能**:
- **回退调试（Step Back Debugging）**：调试时自动记录执行过程，可从任意断点（含未处理异常）回退查看调用链与变量值
- **热重载调试器**：运行中修改代码即时生效，支持 Smart Step Into、快照点、反编译库调试及多程序同时调试
- **CPU 与内存分析**：调用树、火焰图、堆快照对比
- **DB Deck 数据库工具**：支持 SQLite、PostgreSQL、SQL Server、MySQL、MongoDB、Redis、DynamoDB 等多种数据库的浏览、查询与事务编辑
- **设计器与实时树**：Windows Forms 设计器、Avalonia/WPF/.NET MAUI 的 XAML 实时预览、Live Visual Tree 及 XAML 热重载
- **覆盖率与持续测试**：测试覆盖行/分支标记，保存即重跑受影响测试；失败测试附带窗口截图
- **AI 代理集成**：Claude Code、Codex、GitHub Copilot 等 MCP 代理可通过 Passenger 构建、测试、调试和分析
- **容器与 Aspire 调试**：调试 compose/Dockerfile/AppHost 中的 .NET 服务，Aspire 指标图表化
- **Blazor WebAssembly 浏览器内调试**、**Godot 4 游戏（C#/GDScript）调试与热重载**
- **本地历史与三方合并**：文件版本记录与 Git 冲突合并

**技术亮点**: 基于 .NET 11 构建并内置运行时（项目可面向 .NET 8+），支持 C# 15 语法解析与运行时异步调试；采用 MIT 开源协议，无账号、无许可证密钥、无遥测；支持 Windows/macOS/Linux（含 Apple Silicon 原生），兼容 Visual Studio、VS Code、IntelliJ IDEA、Rider 键位映射，提供 11 种语言界面。

---
## 10. [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)
- **语言**: Python
- **Stars**: 19,223
- **简介**: Autonomous Hacking Agent for Red Team

### AI 总结
**简介**: Decepticon 是一个面向红队场景的自主黑客代理（Autonomous Hacking Agent），以 Python 为主要语言实现。

**核心功能**:
- 提供终端 CLI 工具及配套的 Docker Compose 运行栈
- 面向红队（Red Team）的自主化攻击/测试代理能力
- 提供可选启用的 Rust 运行时源码预览

**技术亮点**:
- 技术栈：Python 为主，辅以 Rust 运行时（opt-in 源码预览）
- 部署方式：通过 Docker Compose 栈快速搭建
- 采用 Apache 2.0 开源许可，提供多语言文档（英文/韩文）与官网、文档站及 Discord 社区支持
- 注意：原生桌面应用与自托管 Web 工作区尚未包含在当前 OSS 安装包中

---

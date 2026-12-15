---
tags:
  - github-trending
  - daily
date: 2026-12-15
created: 2026-12-15T01:55:43.845Z
---

# 2026-12-15 GitHub Trending Top 10

## 1. [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)
- **语言**: TypeScript
- **Stars**: 104,376
- **简介**: Open-source AI video editor: edit your own footage, or create and remake any video with Claude Code, Codex or the free Studio app. Write HTML, render MP4. By HeyGen.

### AI 总结
**简介**: HyperFrames 是 HeyGen 开源的 AI 视频编辑器，通过编写 HTML/CSS/JS 并渲染为确定性 MP4 视频，面向人类用户与 AI 智能体。

**核心功能**:
- 描述需求即可生成视频项目，支持导入自有素材或复刻任意视频，并可逐帧精细修改（如调整标题大小、剪辑节奏、字幕等）
- 提供四种使用方式：浏览器版 HyperFrames Studio（零代码）、CLI 本地运行、AI 编码智能体（Claude Code、Codex、Cursor）通过 skills 调用，以及作为托管创作流程的渲染核心
- 内置 HyperFrames 智能体，支持局部修改——选中某个词或元素后仅改动该部分

**技术亮点**: 基于 TypeScript 构建，采用 Apache 2.0 开源协议；将 HTML、CSS、JavaScript、媒体资源与可定位动画转换为确定性 MP4 输出，无需 React；要求 Node.js ≥ 22.19；提供 npm 包与完整文档、示例库（Catalog）及社区支持（Discord、YouTube 等）。

---
## 2. [mksglu/context-mode](https://github.com/mksglu/context-mode)
- **语言**: JavaScript
- **Stars**: 40,362
- **简介**: Free, local plugin that keeps tool output out of your coding agent's context window. Sandbox and SQLite FTS5 search, 99% fewer bytes in context. Works with Claude Code, Codex, Pi, OMP, OpenCode, Gemini CLI, Copilot CLI and 4 more agents. Zero telemetry.

### AI 总结
**简介**: Context Mode 是一个免费、本地运行的插件，可将工具输出从编码代理的上下文窗口中剥离，通过沙箱和 SQLite FTS5 搜索大幅压缩上下文占用（最高减少 99% 字节），支持 Claude Code、Codex、Gemini CLI、Copilot CLI 等 11 种代理，零遥测。

**核心功能**:
- 在本地沙箱中执行代理的文件读取、命令运行和网页抓取，完整输出存入本机 SQLite 索引，仅向代理返回其请求的部分
- 支持 SQLite FTS5 全文搜索，代理可按需检索历史输出而非全部载入上下文
- Code Mode：代理编写短脚本处理数据，仅脚本打印结果进入上下文
- 所有索引存储于 `~/.context-mode`（每项目一个 `context.db`），安装后可离线使用，零遥测

**技术亮点**: 基于本地进程（hooks + 沙箱 + 搜索）与 SQLite FTS5 构建；基准测试显示 36 条 10KB+ 原始输出的中位回复字节数减少 99.4%，完整调试会话从 281KB 压缩至约 3.3KB（约 70K→817 tokens）；采用 ELv2 源码可用许可证；另有独立托管服务 Context Mode Gateway 提供跨会话记忆与召回。

---
## 3. [abhinavxd/libredesk](https://github.com/abhinavxd/libredesk)
- **语言**: Go
- **Stars**: 4,990
- **简介**: Open-source, self-hosted customer support desk in a single binary. A lightweight alternative to Intercom, Zendesk, Chatwoot.

### AI 总结
**简介**: LibreDesk 是一款开源、自托管的客户支持工单系统，以单个二进制文件分发，是 Intercom、Zendesk、Chatwoot 的轻量级替代方案。

**核心功能**:
- **统一收件箱**：集中处理邮件、在线聊天和 WhatsApp 会话，支持团队、标签、自定义状态/属性、稍后处理和搜索
- **在线聊天与 WhatsApp**：为网站提供实时聊天组件，通过 Meta Cloud API 接入 WhatsApp 号码
- **帮助中心与 AI**：发布可搜索的多语言知识库；AI 助手基于知识库回答聊天问题并在需要时转接人工；Agent Copilot 可起草回复、总结会话、查找答案
- **自动化与工作流**：基于自定义规则自动打标签、分配和路由会话；支持宏（快捷回复+批量操作）、按坐席负载自动分配、SLA 管理与超时提醒
- **CSAT 与分析**：收集客户评分，跟踪响应时间、解决率和坐席活动
- **管理与集成**：细粒度角色权限、Google/Microsoft/OIDC 单点登录、操作审计日志、API 与 Webhooks

**技术亮点**: 后端使用 Go 编写，前端为 Vue.js 3 + Shadcn UI；以单个二进制文件分发，依赖 PostgreSQL 和 Redis；提供 Railway 一键部署、Docker Compose 及二进制三种安装方式。

---
## 4. [horizon-rust/horizon](https://github.com/horizon-rust/horizon)
- **语言**: Rust
- **Stars**: 12,958
- **简介**: Minecraft 26.3 rewritten in Rust.

### AI 总结
**简介**: Horizon 是用 Rust 从零重写的 Minecraft 26.3 客户端/服务端，兼容原版存档与服务器。

**核心功能**:
- **原版玩法**：完整支持生存、创造、硬核模式及各维度地形、生物、村民与红石，可直接打开原版存档
- **多人联机**：支持原版及 Horizon 服务器、局域网联机，可通过邀请码分享世界，也可自行托管服务器
- **Mod 系统**：内置 Mod 系统（如缩放、小地图）与光影包，提供 Mod 目录与开发文档
- **超越原版**：地形渲染距离达 1024 区块、HDR、手柄支持、图形预设与动态光源
- **专用服务器**：高性能、低内存占用、近乎瞬时启动的服务端软件

**技术亮点**: 使用 Rust 重写；据官方基准测试，启动速度比加载了优化 Mod 的 Java 版快 3.5 倍，FPS 比使用 Sodium 的 Java 版高 38%；提供 Mod API 以支持将 Mod 移植到 Rust。需自备 Minecraft: Java Edition 正版，支持 Windows（x64/ARM64）、macOS 12+ 与 Linux x86-64。

---
## 5. [openai/skills](https://github.com/openai/skills)
- **语言**: Python
- **Stars**: 29,887
- **简介**: Skills Catalog for Codex

### AI 总结
**简介**: OpenAI Codex 的 Agent Skills 目录仓库，用于收录和分发可复用的 AI 技能包（文件夹形式的指令、脚本与资源），但该仓库已标记为废弃。

**核心功能**:
- 收录 `.system`（自动安装）、`.curated`（精选）和 `.experimental`（实验性）三类技能
- 通过 Codex 内置的 `$skill-installer` 按名称、文件夹或 GitHub 目录 URL 安装技能
- 安装后重启 Codex 即可加载新技能

**技术亮点**: 基于 Agent Skills 开放标准（agentskills.io），以“写一次、处处可用”的文件夹结构打包能力；单个技能的许可证位于其目录内的 `LICENSE.txt`。

> **注意**: 仓库已废弃，官方建议改用 [OpenAI Plugins 仓库](https://github.com/openai/plugins) 及 [Build plugins](https://developers.openai.com/codex/plugins/build) 指南创建技能。

---
## 6. [Alishahryar1/free-claude-code](https://github.com/Alishahryar1/free-claude-code)
- **语言**: Python
- **Stars**: 80,047
- **简介**: Use Claude Code, Codex, Antigravity, VSCode, Pi, and OpenCode (and 6 other harnesses) for free (1.3B+ free tokens) from your terminal, app, IDE, or phone, and now from the browser with native browser sessions (multi-harness + multi-model) like OpenClaw (voice supported + ToS friendly)

### AI 总结
**简介**: Free Claude Code (FCC) 是一个开源工具，可将 Claude Code、Codex、Aider 等 12 种 AI 编程工具接入 61 家模型提供商，每月提供 13 亿+ 免费 token，支持终端、IDE、手机和浏览器多端使用。

**核心功能**:
- 支持 12 种 harness（Claude Code、Codex、Pi、OpenCode、Cline、Aider、VS Code Chat 等），并保留原生流式输出、工具调用和交错思考能力
- 支持 61 家模型提供商（免费、付费、订阅、本地），并兼容 Anthropic Messages、OpenAI Chat Completions、OpenAI Responses、Gemini 四种 API 格式
- 可通过终端、桌面应用（Claude Desktop、Codex App）、IDE 扩展（VS Code、JetBrains）、手机（Discord、Telegram，支持语音）以及浏览器原生的 Code 会话使用
- 提供可靠性机制：自动重试、可配置的速率限制与并发控制、模型与提供商自动回退、多 API Key 自动回退
- 借助 RTK 与 Headroom，最多可降低 90% 的 token 消耗

**技术亮点**: 基于 Python 3.14 开发，使用 uv 管理依赖，采用 Pytest 测试、Pyrefly 类型检查、Ruff 格式化和 Loguru 日志；语音功能集成本地 Whisper 或 NVIDIA NIM；遵循各提供商 TOS，当某集成不再被允许时会将其移除。

---
## 7. [twobirdsfly/Hentai-Park](https://github.com/twobirdsfly/Hentai-Park)
- **语言**: TypeScript
- **Stars**: 15,108
- **简介**: 跨平台成人内容聚合客户端：图集、视频、音声、小说与游戏资源，支持聚合搜索、排行榜、阅读播放、订阅追更、离线下载与隐私保护 | Cross-platform adult content client for images, videos, asmr, novels and game resources; unified search, rankings, reading, playback, subscriptions, offline downloads and privacy controls

### AI 总结
**简介**: HentaiPark 是一款跨平台成人内容聚合客户端，汇聚本子、里番、JAV、写真、视频、小说与游戏等第三方站点资源，提供统一检索、阅读播放、收藏追更与离线下载，仅限 18+ 用户在合法范围内使用。

**核心功能**:
- 跨站检索：按二次元/三次元与媒体类型多站搜索，支持粘贴链接或番号直达作品
- 阅读与观看：漫画滚动/翻页/双页、视频选集与倍速续播、小说书签标注朗读、图文与视频浏览
- 收藏与追更：分组收藏、保留进度、查看新章节，订阅作者、频道与关键词
- 离线与导出：下载漫画/视频/音声/小说/游戏资源，导入导出 CBZ、导出 PDF
- 榜单与反搜：本子、里番、JAV 榜单浏览，图片查找作品线索
- 翻译与过滤：翻译标题、简介、标签、评论、字幕与弹幕，按标签屏蔽内容
- 隐私与备份：应用锁、无痕浏览、封面模糊、防截屏，备份收藏/进度/订阅/设置（.parkbak 加密）
- 在线游戏：免安装游玩网页游戏，支持全屏与虚拟按键

**技术亮点**: TypeScript 实现；多端覆盖 Android（7.0+，当前唯一推荐日常使用的手机版）、iOS/iPadOS、Windows、Linux 与可自部署的 Web 端；支持第三方插件扩展站点；采用 AGPL-3.0 开源许可；内容不托管、仅聚合第三方站点，登录与代理可配置，无痕模式会暂停自动检查更新。

---
## 8. [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit)
- **语言**: Rust
- **Stars**: 40,780
- **简介**: Hundreds of models & providers. One command to find what runs on your hardware.

### AI 总结
**简介**: llmfit 是一款用 Rust 编写的命令行工具，可检测本机 CPU、内存、GPU 与显存等硬件配置，从数百个开源大模型和推理服务商中推荐能够在当前硬件上舒适运行的模型。

**核心功能**:
- **硬件自动检测**：识别 CPU 核心数、系统内存、独立/集成 GPU、显存及统一内存架构（支持 NVIDIA CUDA、Apple Silicon、AMD ROCm、Intel OneAPI）。
- **模型兼容性评估**：基于参数量、上下文长度与量化格式（GGUF、AWQ、GPTQ、EXL2）估算内存占用和 tokens/s 性能，并按质量、速度、适配度、上下文等维度打分。
- **交互式 TUI 与 Web 仪表盘**：默认提供零依赖终端界面，也可选用功能更丰富的 Web 面板。
- **集群规划模式（Cluster Mode）**：对接 Kubernetes 集群、Ray dashboard 或 `cluster.toml`，将模型家族的各变体与当前空闲 GPU 匹配，支持副本部署与多模型共享节点，并估算并发会话数。
- **基准测试与结果共享**：本地实测 tok/s 后可直接从 TUI 提交 PR 回馈项目，让相同硬件的用户直接获得实测数据。
- **REST API**：提供 `/api/v1/system`、`/api/v1/models` 等 HTTP JSON 接口，便于集成到编排器与自动化部署流水线。
- **多平台与多运行时支持**：覆盖 macOS（Apple Silicon/Intel）、Linux（x86_64/ARM64）、Windows（x86_64），支持多 GPU、MoE 架构、动态量化选择，并兼容 Ollama、llama.cpp、MLX、Docker Model Runner、LM Studio 等本地运行时。

**技术亮点**: 使用 Rust 实现，具备跨平台单二进制分发能力；通过 crates.io 发布并经 SignPath 签名；采用 TUI + Web 双前端架构，同时暴露 REST API 供外部系统集成；集群模式可对 GPU 资源进行建模与调度规划。

---
## 9. [KeygraphHQ/shannon](https://github.com/KeygraphHQ/shannon)
- **语言**: TypeScript
- **Stars**: 54,099
- **简介**: Shannon is an AI pentester for web applications and APIs. It analyzes your source code, identifies attack vectors, and executes real exploits to prove vulnerabilities before they reach production.

### AI 总结
**简介**: Shannon 是 Keygraph 开发的开源自主 AI 渗透测试工具，面向 Web 应用与 API，通过源码分析结合真实漏洞利用来验证安全风险。

**核心功能**:
- 源码分析：自动分析 Web 应用源代码，识别潜在攻击向量与攻击路径
- 真实漏洞利用：借助浏览器自动化和命令行工具对运行中的应用及 API 执行真实利用，仅输出有可复现 PoC 的漏洞报告（“No exploit, no report”）
- 本地命令行运行：通过 `npx @keygraph/shannon@latest` 交互式启动，引导完成配置与首次渗透测试
- CI/CD 集成：支持 GitHub Actions 等流水线集成
- 灵活配置：支持直接扫描 Git worktree、针对慢速模型端点调整扫描参数、扫描前检查 OpenAI 访问权限

**技术亮点**: 基于 TypeScript 实现；采用“源码分析 + 实况利用”的混合架构，结合浏览器自动化与 CLI 工具链；提供 AI 友好的 `llms.txt` / `llms-full.txt` 文档映射；支持自托管、BYOK 及多种 AI 提供商（含本地/自托管模型）。

---
## 10. [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)
- **语言**: Python
- **Stars**: 272,328
- **简介**: The agent that grows with you

### AI 总结
**简介**: Hermes Agent 是 Nous Research 打造的自改进 AI Agent，内置学习闭环，能从经验中创造并优化技能，跨会话构建用户模型，可运行在任意基础设施上。

**核心功能**:
- **自学习闭环**：从复杂任务中自主创建技能并在使用中自我改进，通过 FTS5 会话搜索与 LLM 摘要实现跨会话回忆，结合 Honcho 辩证式用户建模
- **多平台接入**：通过单一网关进程同时支持 Telegram、Discord、Slack、WhatsApp、Signal 与 CLI，支持语音备忘录转录与跨平台对话连续性
- **完整终端界面**：TUI 支持多行编辑、斜杠命令自动补全、对话历史、中断重定向与流式工具输出
- **定时自动化**：内置 cron 调度器，可用自然语言配置日报、夜间备份、每周审计等无人值守任务
- **子代理委派与并行**：可派生隔离子代理并行处理工作流，支持通过 RPC 调用工具的 Python 脚本
- **多后端运行环境**：内置 local、Docker、SSH、Modal、Daytona、Vercel Sandbox 六种终端后端，支持无服务器持久化（空闲休眠、按需唤醒）
- **模型自由切换**：支持 Nous Portal、OpenRouter、OpenAI 及自定义端点，通过 `hermes model` 切换，无锁定
- **面向研究**：支持批量轨迹生成与轨迹压缩，用于训练下一代工具调用模型

**技术亮点**: Python 实现，MIT 协议；兼容 agentskills.io 开放标准；提供 Linux/macOS/WSL2 一键安装脚本与原生 Windows PowerShell 安装；可部署于 $5 VPS、GPU 集群或无服务器环境。

---

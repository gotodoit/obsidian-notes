---
tags:
  - github-trending
  - daily
date: 2026-12-16
created: 2026-12-16T01:55:43.117Z
---

# 2026-12-16 GitHub Trending Top 10

## 1. [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)
- **语言**: Python
- **Stars**: 16,171
- **简介**: Autonomous Hacking Agent for Red Team

### AI 总结
**简介**: Decepticon 是一个面向红队场景的自主黑客智能体（Autonomous Hacking Agent），以 Python 开发，提供开箱即用的开源 CLI 与自托管工作区。

**核心功能**:
- 自主执行红队任务，通过终端 CLI 交互式驱动智能体完成攻击链操作
- 自托管 Web 工作区（Docker 镜像），将终端、浏览器、Ghidra、BloodHound 集成于同一界面，可实时观看智能体操作
- 按需启动专项工作负载（BloodHound CE、Sliver C2、REA/Ghidra），默认仅拉起核心服务栈
- 交互式 CLI 支持命令浏览、Tab 补全与别名，提供 `/model`、`/status` 等会话管理命令

**技术亮点**:
- 基于 Docker Compose 一键部署，核心栈包含 LiteLLM、PostgreSQL、Neo4j、Skillogy、LangGraph 与沙箱环境
- 跨平台支持：macOS（Apple Silicon / Intel）、Linux（amd64 / arm64）、Windows（PowerShell 原生或 WSL2）
- 项目正在向 Rust 迁移，并计划推出 Windows / Linux / macOS 桌面应用
- 采用 Apache 2.0 开源协议，提供官网与完整文档站点

---
## 2. [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)
- **语言**: TypeScript
- **Stars**: 106,836
- **简介**: Open-source AI video editor: edit your own footage, or create and remake any video with Claude Code, Codex or the free Studio app. Write HTML, render MP4. By HeyGen.

### AI 总结
**简介**: HyperFrames 是 HeyGen 开源的一款 AI 视频编辑器，通过编写 HTML/CSS/JS 并渲染为确定性 MP4 视频，支持人类与 AI Agent 共同创作、编辑和重制视频。

**核心功能**:
- 描述视频需求或导入自有素材，即可生成可逐帧编辑的视频项目
- 支持对局部内容精准修改（如放大标题、加快剪辑、更换字幕）
- 提供四种使用方式：浏览器版 Studio（免安装）、桌面应用、CLI 本地运行、AI 编码 Agent（Claude Code、Codex、Cursor）集成
- 内置 HyperFrames Agent，支持“一句话生成视频”并返回可编辑工程

**技术亮点**:
- 基于 TypeScript 开发，Apache 2.0 开源协议
- 将 HTML、CSS、JavaScript、媒体资源与可寻址动画转换为确定性 MP4 输出
- 无需 React，要求 Node.js ≥ 22.19
- 可作为托管创作工作流的渲染核心，同时面向开发者与普通用户

---
## 3. [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)
- **语言**: Python
- **Stars**: 273,056
- **简介**: The agent that grows with you

### AI 总结
**简介**: Hermes Agent 是 Nous Research 打造的自改进 AI 智能体，具备内置学习循环，能从经验中创建并优化技能，跨会话构建用户模型。

**核心功能**:
- **自我进化学习循环**：从复杂任务中自主创建技能、在使用中自我改进、通过 FTS5 会话搜索与 LLM 摘要实现跨会话记忆召回，并借助 Honcho 进行用户建模
- **多平台接入**：通过单一网关进程支持 Telegram、Discord、Slack、WhatsApp、Signal 和 CLI，支持语音转写与跨平台对话连续性
- **完整终端界面**：全功能 TUI，支持多行编辑、斜杠命令自动补全、对话历史、中断重定向和流式工具输出
- **定时自动化**：内置 cron 调度器，可用自然语言配置日报、备份、审计等无人值守任务
- **子智能体委派与并行**：可派生隔离的子智能体并行处理任务，支持通过 RPC 调用工具的 Python 脚本
- **多后端运行环境**：内置本地、Docker、SSH、Modal、Daytona、Vercel Sandbox 六种终端后端，支持无服务器持久化，可在 5 美元 VPS 或 GPU 集群上运行
- **模型自由切换**：通过 `hermes model` 命令在 Nous Portal、OpenRouter、OpenAI 及自定义端点间切换，无锁定
- **研究支持**：批量轨迹生成与轨迹压缩，用于训练下一代工具调用模型

**技术亮点**: Python 实现，MIT 协议开源；采用单一网关进程架构统一多平台消息；支持 agentskills.io 开放标准；提供 Linux/macOS/WSL2 一键安装脚本及 Windows 原生 PowerShell 安装方式；兼容插件化后端扩展（如 Singularity/Apptainer）。

---
## 4. [horizon-rust/horizon](https://github.com/horizon-rust/horizon)
- **语言**: Rust
- **Stars**: 14,042
- **简介**: Minecraft 26.3 rewritten in Rust.

### AI 总结
**简介**: Horizon 是用 Rust 从零重写的 Minecraft 26.3 客户端与服务器实现，可兼容现有存档和服务器。

**核心功能**:
- **原版体验**：支持生存、创造、硬核模式及各维度，地形、生物、村民与红石机制与原版一致，可直接打开现有存档
- **多人游戏**：支持连接原版及 Horizon 服务器、局域网联机，并可通过邀请码分享世界，也支持自建服务器
- **模组系统**：内置 Horizon 模组系统（如缩放、小地图）与光影包支持，提供模组目录及开发文档
- **超越原版**：视野距离最远达 1024 区块、HDR、手柄支持、画质预设与动态光源
- **专用服务器**：高性能、低内存占用、近乎即时启动的服务端软件

**技术亮点**:
- 使用 Rust 从零重写，官方基准测试显示启动速度比带模组的 Java 版快 3.5 倍，帧率比使用 Sodium 的 Java 版高 38%
- 需用户自备 Minecraft: Java Edition 正版（不附带游戏文件），支持 Windows（x64/ARM64）、macOS 12+ 与 Linux x86-64

---
## 5. [twobirdsfly/Hentai-Park](https://github.com/twobirdsfly/Hentai-Park)
- **语言**: TypeScript
- **Stars**: 17,390
- **简介**: 跨平台成人内容聚合客户端：图集、视频、音声、小说与游戏资源，支持聚合搜索、排行榜、阅读播放、订阅追更、离线下载与隐私保护 | Cross-platform adult content client for images, videos, asmr, novels and game resources; unified search, rankings, reading, playback, subscriptions, offline downloads and privacy controls

### AI 总结
**简介**: HentaiPark 是一个跨平台成人内容聚合客户端，汇集图集、视频、音声、小说与游戏资源，提供一站式发现、阅读、观看与收藏体验。

**核心功能**:
- 跨站检索：按二次元/三次元及媒体类型筛选，多站聚合搜索，支持粘贴链接或番号直达作品
- 阅读与观看：漫画滚动/翻页/双页阅读，视频选集倍速续播，小说书签标注朗读
- 收藏与追更：分组整理收藏、保留阅读进度、查看新章节，订阅作者/频道/关键词
- 离线下载与导出：下载各类资源，导入导出 CBZ，图集章节导出 PDF
- 榜单与图片反搜：浏览本子/里番/JAV 榜单，用图片查找作品线索
- 翻译与过滤：翻译标题、简介、标签、评论、字幕与弹幕，按标签屏蔽内容
- 隐私保护：应用锁、无痕浏览、封面模糊、防截屏，备份收藏与进度
- 在线游戏：免安装游玩网页游戏，支持全屏与虚拟按键

**技术亮点**: 使用 TypeScript 开发；支持 Android（7.0+）、iOS/iPadOS、Windows、Linux、Web 多端部署；支持第三方插件扩展与多语言界面（含中/日/韩/英/西/俄/阿等）；提供加密备份机制（.parkbak）与站点登录状态复用。

---
## 6. [obra/superpowers](https://github.com/obra/superpowers)
- **语言**: Shell
- **Stars**: 338,557
- **简介**: An agentic skills framework & software development methodology that works.

### AI 总结
**简介**: Superpowers 是一套面向编码 Agent 的完整软件开发方法论，由一组可组合的 skills 和初始指令构成，让 Agent 自动遵循规范化的开发流程。

**核心功能**:
- 需求澄清：Agent 不会直接写代码，而是先与用户对话，梳理出真正的需求并形成规格说明
- 分块审阅：将设计规格拆分成易于阅读和消化的片段展示给用户确认
- 实施计划：生成足够清晰的实现计划，强调真正的红/绿 TDD、YAGNI 和 DRY 原则
- 子 Agent 驱动开发：用户确认后启动 subagent-driven-development 流程，由多个 Agent 逐个完成任务并互相审查，可自主连续工作数小时
- 自动触发：skills 自动生效，无需额外操作，Agent 天然具备 Superpowers 能力

**技术亮点**: 基于 Shell 实现；采用可组合 skills 架构；支持 Claude Code、Cursor、Gemini CLI、Codex、GitHub Copilot CLI、Qwen Code 等多种编码 Agent 平台，各平台独立安装；内置子 Agent 编排与代码审查机制，确保开发过程不偏离既定计划。

---
## 7. [mksglu/context-mode](https://github.com/mksglu/context-mode)
- **语言**: JavaScript
- **Stars**: 41,220
- **简介**: Free, local plugin that keeps tool output out of your coding agent's context window. Sandbox and SQLite FTS5 search, 99% fewer bytes in context. Works with Claude Code, Codex, Pi, OMP, OpenCode, Gemini CLI, Copilot CLI and 4 more agents. Zero telemetry.

### AI 总结
**简介**: Context Mode 是一个免费、本地运行的插件，可将工具输出从编码 agent 的上下文窗口中移出，通过沙箱和 SQLite FTS5 搜索实现上下文体积减少约 99%，支持 11 种编码 agent 且零遥测。

**核心功能**:
- 在本地沙箱中执行文件读取、命令运行和网页抓取，完整输出存入本地 SQLite 索引，仅向 agent 返回其请求的部分
- 提供 9 个 MCP 工具，支持 Claude Code、Codex、Pi、OMP、OpenCode、Gemini CLI、Copilot CLI 等 11 种编码 agent
- Code Mode：agent 编写短脚本处理数据，仅脚本打印结果进入上下文
- 所有索引存储于 `~/.context-mode`（每项目一个 `context.db`），数据完全留在本机，零遥测，安装后可离线使用

**技术亮点**:
- 基于本地 SQLite FTS5 全文搜索与沙箱执行架构，hooks、沙箱和搜索均作为本地进程运行
- 基准测试显示：36 条原始输出 ≥10KB 的记录中，回复字节数中位数减少 99.4%；完整调试会话从 281,261 B 压缩至 3,266 B（约 70K → 817 tokens）
- 采用 source-available 的 ELv2 许可证，另有独立的托管服务 Context Mode Gateway（含 Recall 与 Memory 功能）

---
## 8. [shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos)
- **语言**: Python
- **Stars**: 49,466
- **简介**: Kronos: A Foundation Model for the Language of Financial Markets

### AI 总结
**简介**: Kronos 是首个面向金融市场 K 线（蜡烛图）序列的开源基础模型，基于全球 45+ 交易所数据预训练，已被 AAAI 2026 接收。

**核心功能**:
- 提供 Kronos-mini / small / base 等多个规模的预训练模型，支持不同算力与场景需求（Hugging Face 可直接获取）
- 通过 `KronosPredictor` 类实现端到端的 K 线预测，内置数据预处理与归一化流程
- 提供在线 Demo，可视化 BTC/USDT 未来 24 小时走势预测
- 已开源微调脚本，支持适配自定义量化任务

**技术亮点**:
- 采用两阶段架构：专用 Tokenizer 将多维连续 K 线数据（OHLCV）量化为分层离散 token，再由自回归 Transformer 进行预训练
- 针对金融数据高噪声特性专门设计，区别于通用时间序列基础模型
- Decoder-only 架构，统一支撑多种量化任务；最大模型 Kronos-large 参数量达 499.2M（未开源）

---
## 9. [mattpocock/skills](https://github.com/mattpocock/skills)
- **语言**: Shell
- **Stars**: 348,369
- **简介**: Skills for Real Engineers. Straight from my .agents directory.

### AI 总结
**简介**: Matt Pocock 日常使用的 AI 编码代理技能集合，强调小巧、易改、可组合，面向真实工程开发而非"氛围编程"。

**核心功能**:
- 提供 `/grill-me`、`/grill-with-docs` 等技能，通过让代理反问细节来消除需求沟通偏差
- 提供 `/triage` 等基于标签的工单分诊技能，以及 `setup-matt-pocock-skills` 初始化引导（配置 issue tracker、标签、文档保存位置）
- 支持 Claude Code、Codex、GitHub Copilot、Gemini CLI 及其他代理（cursor、opencode、devin、windsurf、amp、pi）安装，可自动更新或手动更新

**技术亮点**: 以 Shell 编写，技能以可编辑文件形式分发（通过 skills.sh 或 npx 安装）；支持按 commit SHA 锁定版本并用 `skills-lock.json` 记录来源；技能与模型无关，可自由改造组合，避免像 GSD、BMAD、Spec-Kit 那样接管整个流程而剥夺控制权。

---
## 10. [danieldaeschle/rusty-teams](https://github.com/danieldaeschle/rusty-teams)
- **语言**: Rust
- **Stars**: 1,908
- **简介**: A fast, native Microsoft Teams chat client.

### AI 总结
**简介**: Rusty Teams 是一个用 Rust 编写的原生 Microsoft Teams 聊天客户端，支持 Windows、Linux 和 macOS，可直接使用工作账号登录。

**核心功能**:
- 聊天与频道：置顶排序、聊天文件夹、隐藏团队、频道帖子卡片、线程回复、已读回执、输入状态、在线状态、活动流、离线全文搜索与 `Ctrl+K` 快速切换
- 消息与编辑器：发送/编辑/删除/表情回应/引用回复/转发/收藏/置顶/@提及，支持图片、文件、链接预览、GIF、贴纸、Adaptive Cards、Markdown 快捷输入、定时发送与草稿持久化
- 通话与会议：一对一及群组通话、来电提示、未接来电记录、加入会议（等候室、成员列表、发言指示）、视频、屏幕共享、背景模糊、实时字幕、主持人控制、迷你窗口
- 日历：Outlook 日历，可选合并 Google Calendar 账号
- Agents (MCP)：本地 MCP 服务器（默认关闭），允许代理读取指定聊天并提议回复或表情，由用户确认发送；支持 Claude Code、Codex CLI、Copilot CLI、VS Code、Cursor 一键配置
- 应用体验：自动更新、访客组织切换与未读计数、单实例、托盘图标、通话报告（可关闭）

**技术亮点**: 基于 Rust 2024 与 GPUI 构建原生 UI；使用与 Teams Web 应用相同的 Web API，登录会话保留在浏览器配置中，Google Calendar 刷新令牌存入系统密钥环；本地缓存启动后通过 Teams 实时 socket 同步；Linux/macOS 采用无头浏览器完成登录，Windows 使用内嵌 WebView2。

---

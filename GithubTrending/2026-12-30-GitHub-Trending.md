---
tags:
  - github-trending
  - daily
date: 2026-12-30
created: 2026-12-30T01:55:42.160Z
---

# 2026-12-30 GitHub Trending Top 10

## 1. [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge)
- **语言**: Python
- **Stars**: 13,140
- **简介**: Agent skills that turn a request into 2D game art: characters, moves, maps, and now whole games you can play in the browser.

### AI 总结
**简介**: Agent Sprite Forge 是一套面向 AI 编程助手的 Agent 技能集，可将自然语言请求转化为 2D 游戏美术资源（角色、动作、地图），甚至生成可直接在浏览器中游玩的完整游戏。

**核心功能**:
- 将请求转化为 2D 游戏美术：角色、动作帧、地图场景
- 生成可在浏览器中运行的完整可玩游戏
- 支持多图层场景拆解与重组（背景、地面、角色、特效等 11 层）
- 角色动画系统（呼吸、待机动作、多套服装与武器组合）
- 兼容 Claude Code、Codex、Grok、Antigravity 等多种 AI 订阅，无需 API Key

**技术亮点**: 基于 Python 实现；采用 Agent Skills 架构，由不同 AI 分工协作（如 Claude 导演、Codex 绘制、Grok 生成动作片段）；支持平面绘画到带真实光照的深度场景转换（绘画→深度→浮雕→光照）。

---
## 2. [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)
- **语言**: Python
- **Stars**: 30,483
- **简介**: Autonomous Hacking Agent for Red Team

### AI 总结
**简介**: Decepticon 是一个面向红队场景的自主黑客智能体（Autonomous Hacking Agent），以 Python 实现，旨在自动化执行渗透测试与攻击模拟任务。

**核心功能**:
- 自主执行红队攻击流程，承担渗透测试中的侦察与利用任务
- 提供终端 CLI 工具及配套的 Docker Compose 部署栈
- 支持通过 LangGraph 进行智能体工作流编排（发布版本使用 `decepticon-langgraph` 与 `langgraph dev`）
- 多语言文档支持（英语、韩语、土耳其语及多种自动翻译版本）

**技术亮点**: 基于 Python 构建，采用 LangGraph 智能体框架；通过 Docker Compose 实现一键部署；源码版集成 `decepticon-quantum-agent` / `decepticon-quantum-server` 架构。桌面端应用（macOS/Windows/Linux）处于早期访问预告阶段，尚未包含在当前开源安装包中。

---
## 3. [Thysrael/Horizon](https://github.com/Thysrael/Horizon)
- **语言**: Python
- **Stars**: 23,851
- **简介**: 📡 Your personal AI news radar. Less noise, more signal. | 用 AI 构建你专属的新闻雷达

### AI 总结
**简介**: Horizon 是一个基于 Python 的个人 AI 新闻雷达，用 AI 过滤噪声、提炼高价值信息，让你专注阅读新闻本身。

**核心功能**:
- AI 驱动的新闻聚合与筛选，减少信息噪声、提升信号密度
- 支持多模型（Claude、GPT 等）生成个性化新闻摘要
- 提供每日自动化更新与网站/文档发布（GitHub Actions 每日构建）
- 开放数据源接入，欢迎社区贡献 RSS 等来源

**技术亮点**: 使用 Python 开发，采用 `uv` 作为包管理工具，借助 GitHub Actions 实现每日自动部署与文档生成，MIT 协议开源，具备多 LLM 后端适配能力。

---
## 4. [thisnick/agent-wechat](https://github.com/thisnick/agent-wechat)
- **语言**: Rust
- **Stars**: 5,189
- **简介**: Open source WeChat client alternative for desktop, CLI, API & AI agents (OpenClaw) · 开源微信客户端

### AI 总结
**简介**: Agent WeChat 是一个用 Rust 编写的开源微信客户端替代方案，无需运行官方微信即可通过桌面端、CLI、HTTP API 和 AI 智能体使用微信。

**核心功能**:
- 完整覆盖私聊、群聊、图片/视频、语音消息、视频号、表情、语音视频通话、朋友圈、收藏、转账等日常微信功能
- 提供桌面应用、`wx` CLI、HTTP/WebSocket API 及 OpenClaw AI 插件，共享同一后端
- 支持 JSON CLI、事件流、作用域 API 令牌、无头媒体调用、离线资料读取等自动化能力
- 兼容官方 Linux 版微信配置文件，可在官方客户端关闭时原地读写，也可独立运行
- OpenClaw 插件提供 21 个结构化工具（历史记录、搜索、媒体、转发、联系人、通话等），支持多模态消息与 DM/群组白名单控制

**技术亮点**: 纯 Rust 直接与微信协议通信，不依赖 GUI 点击、无障碍抓取、VNC 容器或 Windows DLL/内存 Hook；核心 `wechat-protocol` crate 兼容 `wasm32`，可嵌入 Rust、WebAssembly 和 Node.js 应用；桌面端、CLI、API 与 AI 插件统一架构，安装包内置 FFmpeg。

---
## 5. [shinyobjectz/raea](https://github.com/shinyobjectz/raea)
- **语言**: TypeScript
- **Stars**: 7,888
- **简介**: Render Anything Engine: tell your AI what to make. Videos, motion graphics, 3D and games as React and TypeScript, rendered on your own GPU. Rust + Bevy, macOS, Linux and Windows.

### AI 总结
**简介**: raea（Render Anything Engine）是一个让 AI 用 React 和 TypeScript 编写视频、动态图形、3D 和游戏，并在本地 GPU 上渲染的引擎与应用。

**核心功能**:
- 通过聊天驱动 AI（Claude、ChatGPT、Kimi 或本地模型）编写 raea 代码并实时渲染，结果进入项目 feed，可预览、拖动时间轴和批注反馈
- 内置手动时间轴编辑：裁剪、分割、移动片段、速度曲线、定格帧与关键帧（类似 CapCut）
- 支持 3D 场景漫游：agent 生成场景后可自由走动、钉注释、手动移动部件，改动写回场景代码
- Index 功能：在 Mac 上按内容搜索文件夹、磁盘和 Apple Photos（M5 Pro 上 1 万张图片不到一分钟可检索）
- Review 标签页汇总所有评论并送达 agent，导出集中在一个窗口，并优化了内存与空闲 CPU 占用
- 提供 `/goal` 让 agent 持续执行直到满足指定条件

**技术亮点**:
- 渲染引擎基于 Rust + Bevy，应用层使用 TypeScript，组合（Composition）以 React 组件形式定义每一帧
- 完全在用户自己的 GPU 上本地渲染，支持 macOS（Apple Silicon）、Linux x86_64、Windows x86_64（需 DirectX 12 或 Vulkan 驱动）
- 安装脚本自动将 raea 的 agent skills 写入 `~/.claude/skills`，使 AI agent 掌握编写、渲染与校验 raea 作品的能力
- 应用与引擎免费，采用 FSL-1.1-ALv2 许可；Pro 与 Team 提供云存储、跨设备搜索与发布等付费能力

---
## 6. [infiniflow/ragflow](https://github.com/infiniflow/ragflow)
- **语言**: Go
- **Stars**: 96,703
- **简介**: RAGFlow is an agent-native database: a Retrieval-Augmented Generation (RAG) engine that grew into context infrastructure.

### AI 总结
**简介**: RAGFlow 是一个开源的检索增强生成（RAG）引擎，融合 Agent 能力，为 LLM 构建上下文基础设施。

**核心功能**:
- 提供端到端的 RAG 工作流，支持企业级规模部署
- 内置 Agent 模板与上下文引擎，将复杂数据转化为高保真 AI 系统
- 支持云端服务（cloud.ragflow.io）与本地 Docker 部署

**技术亮点**: 采用 Go 语言开发，Apache-2.0 协议；融合 RAG 与 Agent 的上下文引擎架构；提供多语言文档与活跃社区支持。

---
## 7. [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach)
- **语言**: Python
- **Stars**: 130,340
- **简介**: Give your AI agent eyes to see the entire internet. Read & search Twitter, Reddit, YouTube, GitHub, Bilibili, XiaoHongShu — one CLI, zero API fees.

### AI 总结
**简介**: Agent Reach 是一个免费开源的 Python CLI 工具，为 AI Agent 装上"眼睛"，使其能够读取和搜索 Twitter、Reddit、YouTube、GitHub、B站、小红书等平台的内容，零 API 费用。

**核心功能**:
- 一键安装到 Claude Code、Codex、Cursor、OpenClaw 等常用 Agent，用自然语言即可调用各平台搜索与内容读取
- 支持抓取需登录才能看全的内容（小红书笔记与评论、社交平台动态等）
- 提取 B站/YouTube 字幕，支持 YouTube 视频与小宇宙播客的语音转文字
- 覆盖中文社区与垂直站点（小红书、B站、V2EX、雪球等），返回干净的结构化信息（如雪球行情、V2EX 完整回复、GitHub Issue 讨论）
- 提供官方云端版（Agent Reach Cloud），免安装，支持抖音、TikTok、微信公众号等 60+ 数据源

**技术亮点**: 基于 Python 3.10+，MIT 协议开源；本地版登录态仅保留在本机、只读不发帖，注重隐私；通过统一 CLI 聚合 14 个渠道的数据源，无需自行申请各平台 API。

---
## 8. [mattpocock/skills](https://github.com/mattpocock/skills)
- **语言**: Shell
- **Stars**: 360,887
- **简介**: Skills for Real Engineers. Straight from my .agents directory.

### AI 总结
**简介**: Matt Pocock 分享的日常工程用 AI Agent 技能集合，强调小而可组合、可自行修改，而非“氛围编程”。

**核心功能**:
- 提供 `/grill-me`、`/grill-with-docs` 等“拷问式”技能，让 Agent 在动手前详细追问需求，解决人机沟通错位问题
- 通过 `/setup-matt-pocock-skills` 一次性配置 issue tracker、triage 标签和文档保存位置
- 覆盖工程与生产力两类技能，支持 Claude Code、Codex、GitHub Copilot、Gemini CLI 及其他 Agent

**技术亮点**: 以 Shell 为主的可编辑技能文件；支持插件自动更新或 `skills.sh` 手动复制；可按 commit SHA 精确固定版本，并用 `skills-lock.json` 记录来源；设计上可组合、不绑定特定模型。

---
## 9. [pbakaus/impeccable](https://github.com/pbakaus/impeccable)
- **语言**: Rust
- **Stars**: 133,067
- **简介**: The design vocabulary for your coding agent. Steer with polish and bolder, review with critique and audit, catch AI slop before it ships.

### AI 总结
**简介**: Impeccable 是一套面向 AI 编码代理的设计词汇与技能工具包，帮助代理去除“AI 味”的模板化设计、改进现有界面并审查交付质量。

**核心功能**:
- **24 个设计命令**：涵盖引导（`bolder`/`quieter`/`distill`/`colorize`/`typeset`/`layout`/`animate`/`delight`/`overdrive`）、审查（`critique` 评分式 UX 评审、`audit` 技术质量报告）、收尾（`polish`/`harden`/`clarify`/`adapt`/`optimize`/`onboard`）、实时迭代（`live`/`generate`）与规划配置（`shape`/`init`/`document`/`extract`）。
- **AI slop 检测器**：63 条确定性规则识别紫蓝渐变、卡片嵌套、灰色文字配彩色背景等典型模板化设计问题，无需 LLM 或 API key。
- **上下文文件**：`init` 生成 `PRODUCT.md` 记录产品目标与约束，`document` 生成 `DESIGN.md` 固化现有视觉系统，后续命令自动读取以保持一致性。
- **广泛兼容**：支持 Claude Code、Codex CLI、GitHub Copilot、Gemini CLI、Devin、Replit Agent 等二十余种编码工具，安装无需账号。

**技术亮点**: 使用 Rust 实现；采用确定性规则检测而非 LLM 判断，保证结果可复现且零 API 成本；通过 `npx impeccable install` 一键安装技能，并以“命令 + 目标元素”的窄范围交互方式提升迭代效果。

---
## 10. [HeyPuter/everything](https://github.com/HeyPuter/everything)
- **语言**: JavaScript
- **Stars**: 17,601
- **简介**: We're rebuilding and open-sourcing the world’s software from scratch.

### AI 总结
**简介**: HeyPuter/everything 是一个单体仓库项目，旨在从零开始重建并开源全球各类专有软件的自由开源替代品，涵盖办公、协作、创意工具、工程、生产力、金融、商业、开发者工具和游戏等多个领域。

**核心功能**:
- 提供 Microsoft Office、Google Workspace 等办公套件的开源替代应用，包括 Spreadsheet、Documents、Presentation、Whiteboard、PDF、Notes、Records 等
- 每个应用均提供在线试用链接与源码目录，覆盖协作、创意工具、工程、生产力、金融、商业、开发者工具及游戏等分类
- 统一在单一仓库中管理所有应用与工具的开发

**技术亮点**: 基于 JavaScript 技术栈，要求 Node.js 22.12 及以上版本；采用单体仓库（mono-repository）架构，各应用位于 `src/[app-name]` 目录下，通过 `npm install` 与 `npm run dev` 即可本地启动开发。

---

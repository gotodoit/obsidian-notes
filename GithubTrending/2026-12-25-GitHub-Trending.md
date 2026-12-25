---
tags:
  - github-trending
  - daily
date: 2026-12-25
created: 2026-12-25T01:55:42.608Z
---

# 2026-12-25 GitHub Trending Top 10

## 1. [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)
- **语言**: Python
- **Stars**: 170,132
- **简介**: An AI skill that provides design intelligence for building professional UI/UX across multiple platforms.

### AI 总结
**简介**: 一个为多平台 UI/UX 开发提供设计智能的 AI 技能工具，帮助构建专业级界面。

**核心功能**:
- 内置 194 条推理规则，辅助 UI/UX 设计决策
- 提供 80 种可搜索的 UI 风格，覆盖多种平台与框架
- 支持多语言文档（含简体中文、繁体中文等十余种语言）
- 提供 npm CLI 工具（ui-ux-pro-max-cli）便于集成使用

**技术亮点**: 基于 Python 3.x 构建，配套 npm CLI 包分发，具备结构化设计知识库（推理规则 + 风格库），跨平台跨框架适用。

---
## 2. [google-gemini/demolab](https://github.com/google-gemini/demolab)
- **语言**: JavaScript
- **Stars**: 9,437
- **简介**: Skills, prompts, and scripts used to build and reproduce Gemini model demos

### AI 总结
**简介**: Gemini 团队开源的技能库，提供可复用的提示词、工作流与脚本，用于构建和复现 Gemini 模型演示应用。

**核心功能**:
- `deep-research`：并行启动多个子代理，独立检索、验证一手来源并合成带引用的研究报告
- `gemini-frontend-design`：为 Gemini 模型优化前端设计，覆盖首屏布局、配色、字体、图像、文案与动效
- `nano-banana-parallax`：基于 Gemini Nano Banana 3 构建滚动驱动的 4K 多平面 2.5D 视差叙事网站
- `research-visuals`：将验证过的证据转化为 HTML/SVG 图表、示意图、剖面图与地图等视觉内容
- 支持通过 Vercel skills CLI、Context7、Antigravity、Claude Code、Cursor、OpenAI Codex 等多种方式安装

**技术亮点**: 基于轻量级开放的 Agent Skills 技术；采用多代理并行编排与 Playwright 像素对比自动化 QA；结合 Node.js + sharp 的 RGBA 处理管线与 Gemini Nano Banana 3 原生透明通道；盲测评估中 `deep-research` 输出被偏好率超 90%，`research-visuals` 配对方案胜率达 97.5%。

---
## 3. [google/skills](https://github.com/google/skills)
- **语言**: Python
- **Stars**: 27,468
- **简介**: Agent Skills for Google products and technologies

### AI 总结
**简介**: 该仓库提供面向 Google 产品与技术的 Agent Skills 集合，主要覆盖 Google Cloud 相关场景。

**核心功能**:
- 通过 `npx skills add google/skills` 安装技能，可按需选择具体技能、目标 Agent 及安装范围（项目级或全局）
- 通过 `npx skills update` 更新已安装技能，并可选清理过时技能
- 提供 Google Cloud 入门技能，包括 IAM 认证授权、基础架构搭建与上云入门
- 提供多产品解决方案技能，涵盖解决方案架构、多 Agent 安全、无边界数据湖仓、AI Agent 构建部署、AlloyDB 混合搜索、Pub/Sub 事件驱动解耦、GKE 推理迁移、企业搜索 RAG、无服务器 Web 应用等
- 提供 AI/ML 技能，覆盖 Agent Platform 的端点管理、模型调优、提示管理、RAG 引擎、故障排查、评估飞轮、模型注册表，以及 BigQuery AI/ML、Gemini API 等

**技术亮点**:
- 基于 Agent Skills 规范构建，面向多种 Agent 工具配置
- 以 Python 为主要实现语言
- 通过 `skills.sh` 与 `npx` 提供便捷的安装和更新流程
- 技能按 Google Cloud 入门、多产品解决方案、AI/ML 等类别组织，便于按场景查找和复用

---
## 4. [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA)
- **语言**: Python
- **Stars**: 12,354
- **简介**: NVIDIA Open Computer Agent (NOCA): a computer-use agent and CLI for desktop, browser, and terminal workflows on isolated target machines.

### AI 总结
**简介**: NVIDIA NOCA 是一个面向研究者的实验性计算机使用代理（Computer-Use Agent）工具包，用于在隔离的目标机器上跨桌面应用、浏览器和终端执行并评估 AI 代理任务。

**核心功能**:
- **任务执行与实验管理**: 通过 CLI 创建和管理虚拟机与代理沙箱，在隔离目标机器上运行任务，并支持从单一终端并行调度多台桌面/沙箱/任务。
- **模型配置对比**: 可灵活更换用于规划（planning）、执行（execution）和评估（assessment）的模型，便于横向比较不同模型配置的效果。
- **行为可观测与审计**: 记录并检查工具审批、动作序列、中间状态与最终结果，用于分析代理行为与失败案例。
- **安全控制研究**: 研究沙箱策略、凭据隔离和工具审批如何约束代理的访问权限与操作范围。
- **可复现示例与基准**: 提供可重复运行的示例任务，并附带 OSWorld、WebArena-Verified、MyPCBench、WeaveBench 等基准测试结果。

**技术亮点**:
- 采用 **CLI（Go）+ Agent（Python）** 的双组件架构：CLI 负责 VM 与沙箱生命周期管理、模型请求路由及任务监控；Agent 负责规划、工具调用与结果评估。
- 基于 **NVIDIA OpenShell** 提供沙箱运行时，具备文件系统与网络访问的运行时控制能力；目标机器与代理沙箱相互隔离，控制器通过目标用户会话操作。
- 目标机上以 HTTPS 服务形式提供屏幕、浏览器与终端控制能力，以 GitHub Release 归档形式发布并由 CLI 安装。
- 文档站点基于 Fern 构建，配套 arXiv 论文与安全博客，采用 Apache 2.0 许可证。

---
## 5. [earendil-works/pi](https://github.com/earendil-works/pi)
- **语言**: TypeScript
- **Stars**: 129,417
- **简介**: AI agent toolkit: unified LLM API, agent loop, TUI, coding agent CLI

### AI 总结
**简介**: Pi 是一个极简、可扩展的 AI Agent 工具包，提供统一的 LLM API、Agent 循环、终端 UI 以及交互式编码 Agent CLI。

**核心功能**:
- 统一的 LLM API，支持 OpenAI、Anthropic、Google 等多个模型提供商
- 交互式编码 Agent CLI，支持交互模式、打印/JSON 模式、RPC 控制及 TypeScript SDK
- 通过扩展、技能、提示模板和主题进行深度定制，可打包为 Pi packages 并通过 npm 或 git 分享
- 内置 Agent 运行时（工具调用与状态管理）、持久化对话/任务运行时及终端 UI 库（差分渲染）

**技术亮点**: TypeScript 单体仓库架构，模块化拆分为多个独立包（pi-ai、pi-agent-core、pi-coding-agent、pi-tui、chord、pi-durable、pi-telemetry 等）；支持 curl/Homebrew/npm/Nix 多种安装方式，要求 Node.js 22.19+；不内置权限隔离系统，建议通过容器化或沙箱实现更强边界控制。

---
## 6. [stablyai/orca](https://github.com/stablyai/orca)
- **语言**: TypeScript
- **Stars**: 210,965
- **简介**: Orca lets you run a fleet of bots with your own subscription (e.g. Claude Code, Grok, Agy, Codex). Available on desktop, mobile and remote runtime.

### AI 总结
**简介**: Orca 是一个开源的多平台 AI Agent 编排工具，让你用自己的订阅（如 Claude Code、Codex 等）运行一队机器人，支持桌面端、移动端和远程运行时。

**核心功能**:
- **Orca Bots**: 在 Slack、Linear 或 GitHub 中向机器人提问，自动修复 bug 并产出经过测试的 PR，运行在你自己的 Claude Code 或 Codex 上
- **Chat / Terminal 双模式**: 任意 Agent 可在 Chat UI 或原生 CLI 中运行，两者之间可无缝切换且不丢失上下文
- **Agent 编排**: 将大任务交给协调 Agent，自动拆分工作、启动独立工作区的 worker Agent 并汇总结果
- **随处运行**: 支持配对 Remote Orca Server、SSH 主机或为 worktree 分配独立云 VM，笔记本休眠时 Agent 仍持续运行
- **移动端 App**: 通过 iOS/Android 应用接收 Agent 通知、在聊天中回复，随时随地推进工作

**技术亮点**: 基于 TypeScript 开发；支持 macOS / Windows / Linux 桌面端；采用 MIT 开源协议；架构上支持本地、SSH 远程及云端 VM 多种运行方式，实现跨设备协同与 Agent 分布式编排。

---
## 7. [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer)
- **语言**: Python
- **Stars**: 10,082
- **简介**: Reverse engineer any website into a typed API client. Works with Claude Code, Codex, Cursor and OpenCode.

### AI 总结
**简介**: 将任意网站逆向为类型化 API 客户端的 Python 工具，支持在 Claude Code、Codex、Cursor、OpenCode 等编码代理中驱动使用。

**核心功能**:
- 输入网站与目标（如“抓取所有 Apple 职位”），浏览器访问并捕获网络流量为 HAR 文件
- 由配置的模型读取流量并生成可用的 API 客户端，支持 Python、JavaScript、TypeScript、Go、Java、C#、PHP、Ruby、C、PowerShell
- 三种模式：manual（手动浏览，AI 生成客户端）、agent（AI 代理自主捕获）、engineer（基于历史捕获重新生成）
- 通过 `npx skills add kalil0321/reverse-api-engineer` 安装技能，让编码代理直接驱动 CLI

**技术亮点**: 基于 Node.js 浏览器工具（Playwright / Chrome DevTools MCP、Vercel agent-browser CLI）进行流量捕获，无需额外 Python 依赖；提供 `rae` 独立 Chrome 配置文件以保持登录状态，或附加到用户自有 Chrome 窗口；要求 Python 3.11+，MIT 许可。

---
## 8. [f/prompts.chat](https://github.com/f/prompts.chat)
- **语言**: MDX
- **Stars**: 181,149
- **简介**: f.k.a. Awesome ChatGPT Prompts. Share, discover, and collect prompts from the community. Free and open source — self-host for your organization with complete privacy.

### AI 总结
**简介**: prompts.chat 是全球最大的开源 AI 提示词库，前身为 Awesome ChatGPT Prompts，支持 ChatGPT、Claude、Gemini、Llama、Mistral 等多种模型，可免费自托管并保障组织数据隐私。

**核心功能**:
- 社区驱动的提示词分享、发现与收藏，支持网页浏览、CSV 下载及 Hugging Face 数据集获取
- 托管常驻 AI 智能体（Bots）及 Bot Teams，支持按平台安装说明、配对推荐、投票评论与团队协作图谱
- 提供免费交互式提示工程学习指南（31+ 章节）
- 支持组织自托管部署，实现完全隐私保护

**技术亮点**: 项目以 MDX 为主要语言，提供 JSON API（如 `/api/teams` 支持排序与分页），并与 Hugging Face 数据集、GitHub 自动同步集成；获 143k+ GitHub Stars、GitHub Staff Pick，被 Forbes、Harvard、Columbia 等引用，拥有 40+ 学术引用。

---
## 9. [hacksider/Deep-Live-Cam](https://github.com/hacksider/Deep-Live-Cam)
- **语言**: Python
- **Stars**: 101,954
- **简介**: real time face swap and one-click video deepfake with only a single image

### AI 总结
**简介**: Deep-Live-Cam 是一款基于 Python 的实时换脸与视频深度伪造工具，仅需单张图片即可实现一键式换脸。

**核心功能**:
- 实时换脸：支持摄像头实时直播换脸，三步完成（选脸→选摄像头→启动）
- 视频深度伪造：一键生成视频换脸内容
- 额头调整：可调节面部遮罩范围，保留目标发际线与额头
- 嘴部遮罩：保留原始嘴部动作以实现更精准的口型同步
- 面部映射：支持对多个对象同时应用不同人脸
- 实时观影换脸：可在观看电影时实时替换人脸
- 直播表演：适用于直播秀和表演场景

**技术亮点**:
- 仅需单张源图片即可驱动换脸，无需大量训练数据
- 内置内容审查机制，自动拦截不适宜媒体（裸露、暴力、敏感素材等）
- 提供预构建版本（Ultimate），针对 Windows / Mac Silicon / CPU / NVIDIA / AMD 等硬件优化，零手动安装
- 项目采用 Python 开发，附带伦理使用声明与法律合规要求

---
## 10. [alibaba/open-code-review](https://github.com/alibaba/open-code-review)
- **语言**: Go
- **Stars**: 60,868
- **简介**: Secure, fast, efficient, battle-tested at Alibaba's scale. Hybrid architecture code review tool: deterministic pipelines + LLM Agent, precise line-level comments, built-in multi-language ruleset (NPE, thread-safety, XSS, SQL injection), OpenAI & Anthropic compatible.

### AI 总结
**简介**: Open Code Review 是阿里巴巴开源的 AI 代码审查 CLI 工具，基于“确定性流水线 + LLM Agent”混合架构，可对 Git diff 或整个文件生成精确到行级的审查意见。

**核心功能**:
- 读取 Git diff，通过具备工具调用能力的 Agent 将变更文件发送给可配置的 LLM，生成结构化的行级审查评论
- Agent 可读取完整文件内容、搜索代码库、查看其他变更文件以获取上下文，实现深度审查而非浅层 diff 反馈
- 内置多语言规则集，覆盖 NPE、线程安全、XSS、SQL 注入等常见缺陷
- 支持 `ocr scan` 对无有效 diff 的整个文件或目录进行审计式审查
- 兼容 OpenAI 与 Anthropic 模型接口，配置模型端点即可使用
- 支持 Windows、macOS、Linux 平台，并可集成 Claude Code、Codex、Cursor、Kimi Code 等 Agent

**技术亮点**: 采用 Go 语言开发，混合架构将确定性流水线与 LLM Agent 结合；在阿里巴巴内部经过两年、数万名开发者、数百万代码缺陷的大规模验证后开源；通过 AACR-Bench 基准持续优化审查质量、Token 消耗与审查时长的平衡；通过 OpenSSF Best Practices 金级认证。

---

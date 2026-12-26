---
tags:
  - github-trending
  - daily
date: 2026-12-26
created: 2026-12-26T01:55:41.667Z
---

# 2026-12-26 GitHub Trending Top 10

## 1. [Thysrael/Horizon](https://github.com/Thysrael/Horizon)
- **语言**: Python
- **Stars**: 18,141
- **简介**: 📡 Your own AI-powered news radar. Generates daily briefings in English & Chinese. | 用 AI 构建你专属的新闻雷达

### AI 总结
**简介**: Horizon 是一个基于 AI 的个性化新闻雷达工具，可自动生成中英文每日新闻简报。

**核心功能**:
- 聚合多源新闻并生成每日简报
- 支持英文和中文双语输出
- 支持多种 AI 模型（Claude、GPT、Gemini、DeepSeek、豆包、MiniMax 等）

**技术亮点**: 使用 Python 开发，采用 uv 作为包管理工具，支持 RSS 等多种新闻源接入，提供自动化每日部署工作流。

---
## 2. [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go)
- **语言**: Dart
- **Stars**: 77,751
- **简介**: dsh-go — DeepSeek Harness Claude Code Codex Antigravity等Agent装进口袋：手机本机运行，也能遥控你的电脑。

### AI 总结
**简介**: DSH Go 是一个基于 Dart 开发的跨平台社区客户端，让 DeepSeek Harness 及多种编程 Agent 可以在手机本机运行，也能远程控制电脑。

**核心功能**:
- 在 Android、iOS、HarmonyOS、Windows、macOS、Linux 上统一使用 DSH 及其他编程 Agent（Claude Code、Codex、Antigravity、Gemini CLI、OpenCode、Qwen Code、Goose、Pi 及自定义 ACP Agent）
- 在「模型通道」中一次配置 API Key，即可在兼容的 Agent 间共享；支持 SSH 连接未安装 DSH 的远程机器
- Agent Hive：将手机、PC、Mac、Linux 服务器上的 Agent 汇总到一张蜂窝状拓扑图，支持协作房间、任务板拆分工作、独立思考模式、按席位权限和统一审批队列
- 提供各平台安装包（APK、IPA、HAP、Windows 安装包、macOS dmg、Linux AppImage/tar.gz），Android 支持应用内更新

**技术亮点**: 使用 Dart 作为主要开发语言，覆盖六大平台；采用统一界面承载多种 Agent 协议（含 ACP）；通过 SSH 远程连接实现跨设备编排与集中审批。

---
## 3. [google-gemini/demolab](https://github.com/google-gemini/demolab)
- **语言**: JavaScript
- **Stars**: 10,225
- **简介**: Skills, prompts, and scripts used to build and reproduce Gemini model demos

### AI 总结
**简介**: Gemini 团队开源的 Agent 技能库，提供可复用的提示词、工作流与脚本，用于设计、构建和复现 Gemini 模型演示应用。

**核心功能**:
- **deep-research**：通过并行子代理进行多智能体深度研究，独立检索、验证一手来源并合成带引用的报告
- **gemini-frontend-design**：面向 Gemini 模型优化的前端设计技能，覆盖首屏布局、色彩、排版、图像、文案与动效
- **nano-banana-parallax**：基于滚动驱动的 4K 多平面 2.5D 视差叙事网站构建方案
- **research-visuals**：将研究证据转化为图表、示意图、剖面图与地图等可视化内容（HTML/SVG + Gemini Nano Banana 3）
- 支持通过 Vercel skills CLI、Context7、Antigravity、Claude Code、Cursor、OpenAI Codex 等多种工具安装

**技术亮点**:
- 采用轻量级开放式「Skills」机制，按需注入工艺与设计指导，避免提示词膨胀
- 基于 Node.js + sharp 的 RGBA 图像处理管线，配合 Playwright 像素对比自动化 QA
- 利用 Gemini Nano Banana 3 原生图像透明能力实现 2.5D 视差与透明抠图
- 评测数据：deep-research 在盲测中胜率超 90%；gemini-frontend-design 对比无技能方案偏好度 67%、对比第三方技能 75%；research-visuals 在 40 主题多模态评测中 97.5% 胜率

---
## 4. [alibaba/open-code-review](https://github.com/alibaba/open-code-review)
- **语言**: Go
- **Stars**: 61,287
- **简介**: Secure, fast, efficient, battle-tested at Alibaba's scale. Hybrid architecture code review tool: deterministic pipelines + LLM Agent, precise line-level comments, built-in multi-language ruleset (NPE, thread-safety, XSS, SQL injection), OpenAI & Anthropic compatible.

### AI 总结
**简介**: Open Code Review 是阿里巴巴开源的一款 AI 驱动代码审查 CLI 工具，起源于阿里内部服务数万名开发者、发现数百万代码缺陷的 AI 代码审查助手。

**核心功能**:
- 读取 Git diff，通过具备工具调用能力的 LLM Agent 生成精确到行级的结构化审查评论
- Agent 可读取完整文件内容、搜索代码库、查看其他变更文件以获取上下文，实现深度审查
- `ocr scan` 命令支持对完整文件进行审查，适用于审计陌生代码库或无有效 diff 的目录
- 内置多语言规则集，覆盖 NPE、线程安全、XSS、SQL 注入等常见缺陷

**技术亮点**:
- 混合架构：确定性流水线 + LLM Agent 结合
- 兼容 OpenAI 与 Anthropic 模型接口，配置模型端点即可使用
- 使用 Go 语言开发，支持 Windows、macOS、Linux 多平台
- 支持 Claude Code、Codex、Cursor、Kimi Code 等多种 Agent 生态
- 通过 AACR-Bench 基准持续优化审查质量、token 消耗与审查时间的平衡
- 已获 OpenSSF Best Practices 金牌认证

---
## 5. [mlflow/mlflow](https://github.com/mlflow/mlflow)
- **语言**: Python
- **Stars**: 30,324
- **简介**: The open source AI engineering platform for agents, LLMs, and ML models. MLflow enables teams of all sizes to debug, evaluate, monitor, and optimize production-quality AI applications while controlling costs and managing access to models and data.

### AI 总结
**简介**: MLflow 是一个面向 Agent、LLM 和机器学习模型的开源 AI 工程平台，帮助团队对生产级 AI 应用进行调试、评估、监控和优化，同时控制成本并管理模型与数据访问。

**核心功能**:
- **可观测性（Tracing）**：捕获 LLM 应用与 Agent 的完整调用链路，深入分析行为，并监控生产质量、成本与安全性
- **评估（Evaluation）**：对 LLM 应用和 Agent 进行系统化评估与质量监控
- **Prompt 管理与优化**：提供 Prompt Registry 管理提示词，并支持提示词优化
- **AI Gateway**：统一管理模型访问与成本控制
- **自托管**：支持通过 Docker、Kubernetes 或任意云平台完整自托管（含 tracing、评估、Prompt 管理、AI Gateway）

**技术亮点**:
- 采用 Python 编写，支持 Python、TypeScript/JavaScript、Java 等多种编程语言
- 原生集成 OpenTelemetry 与 MCP
- 支持任意 LLM 提供商和 Agent 框架
- 月下载量超 6000 万，被数千家组织在生产环境中使用

---
## 6. [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)
- **语言**: Python
- **Stars**: 171,824
- **简介**: An AI skill that provides design intelligence for building professional UI/UX across multiple platforms.

### AI 总结
**简介**: 一个为 AI 编程助手提供 UI/UX 设计智能的技能包，帮助开发者在多平台、多框架下构建专业级界面。

**核心功能**:
- 内置 194 条推理规则，为 AI 提供系统化的 UI/UX 设计决策依据
- 收录 80 种可搜索的 UI 风格，覆盖多种设计范式与平台场景
- 支持多平台、多框架的界面构建指导
- 提供 npm CLI 工具（`ui-ux-pro-max-cli`）便于集成使用
- 多语言文档支持（含简体中文、繁体中文、日语、韩语等十余种语言）

**技术亮点**: 基于 Python 3.x 实现；以“AI Skill”形式嵌入 AI 编程工作流，将设计知识结构化（推理规则 + 风格库）供模型检索调用；同时提供 npm CLI 分发渠道，兼顾 Python 与前端生态。

---
## 7. [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer)
- **语言**: Python
- **Stars**: 11,598
- **简介**: Reverse engineer any website into a typed API client. Works with Claude Code, Codex, Cursor and OpenCode.

### AI 总结
**简介**: Reverse API Engineer 是一款将任意网站逆向为类型化 API 客户端的工具，通过浏览器抓包与 AI 代码生成，自动产出可运行的客户端代码。

**核心功能**:
- 输入网站与目标（如“抓取所有 Apple 职位”），自动捕获网络流量为 HAR 文件
- 支持手动模式（用户驱动浏览器）与 Agent 模式（AI 自主浏览抓包）
- 由配置的模型读取流量并生成 Python、JavaScript、TypeScript、Go、Java、C#、PHP、Ruby、C 或 PowerShell 客户端
- 通过 `npx skills add` 集成到 Claude Code、Codex、Cursor、OpenCode 等编码代理中使用
- 提供 `engineer` 模式，可基于历史抓包重新生成客户端

**技术亮点**:
- 基于 Python 3.11+，支持 `uv`/`pip` 安装，MIT 协议
- Agent 模式通过 Node.js 浏览器工具（Playwright/Chrome DevTools MCP 或 Vercel `agent-browser` CLI）抓包，无需额外 Python 依赖
- 手动模式复用本机 Chrome 并持久化登录状态，支持多标签页与弹窗录制
- 附带 RAE Desktop 桌面端，可录制操作并直接运行生成的客户端

---
## 8. [Gamer92000/echo-dot-assist](https://github.com/Gamer92000/echo-dot-assist)
- **语言**: C
- **Stars**: 3,783
- **简介**: Turn Amazon Echos (Echo Dot 3, Echo Dot 2, Echo 2) into local Home Assistant voice satellites. Keeps Amazon's mic processing and wake word engine, replaces Alexa with a small C daemon speaking ESPHome or Wyoming. Multiroom music via Music Assistant, Bluetooth speaker and proxy, no cloud.

### AI 总结
**简介**: 将 Amazon Echo 系列智能音箱改造为本地 Home Assistant 语音卫星设备，保留亚马逊麦克风处理与唤醒词引擎，用轻量 C 守护进程 `hassmic` 替代 Alexa 客户端，全程无需云端。

**核心功能**:
- 保留 Echo 原生的麦克风阵列处理与唤醒词引擎，仅替换 Alexa 客户端为 `hassmic` 守护进程
- 通过 ESPHome 或 Wyoming 协议与 Home Assistant 集成，无需 YAML 配置或插件
- 支持 Music Assistant 多房间音乐播放、蓝牙音箱及蓝牙代理
- 防火墙阻断亚马逊云连接，实现完全本地化运行

**技术亮点**:
- 使用 C 语言编写轻量级守护进程 `hassmic`，以 ESPHome 设备身份被 Home Assistant 自动发现
- 依赖 R0rt1z2 的 MediaTek 芯片漏洞利用工具链（amonet、kamakiri、kaeru）解锁 bootloader 并 root 设备
- 覆盖多款 Echo 型号（Dot 2/3、Echo 2、Echo Show 5/8、Echo Input 等），部分型号支持免焊接 micro-USB 安装
- 项目为 AI 辅助编写、未经审计，安装过程存在变砖风险，需自行承担

---
## 9. [ccch1mneyyy/dsh-TUI](https://github.com/ccch1mneyyy/dsh-TUI)
- **语言**: TypeScript
- **Stars**: 9,681
- **简介**: DSH's officially top-recommended TUI plugin — high performance, low overhead, cute pixel whale, smooth mouse interaction. One-command install via npm. / DSH 官方首推的 TUI 插件，高性能低占用，可爱像素鲸鱼，流畅鼠标交互，npm 一键安装

### AI 总结
**简介**: dsh-TUI 是 DeepSeek Harness 官方首推的终端 UI 插件，基于 TypeScript 开发，主打高性能、低资源占用，并带有像素鲸鱼吉祥物与流畅的鼠标交互。

**核心功能**:
- 通过 npm 一键安装（`npm install -g @deepseek-ai/dsh @deepseek-harness-tui/dsh-tui`），Windows 还提供离线一键安装包
- 分屏工作区、并排 diff 卡片、流式思考展示、可调整大小的 `Ctrl+B` 侧边面板（内置 9 个面板）、可点击的时间轴、分段上下文条与实时 TPS 仪表
- 通过 `/kernel` 在 DSH、Claude、Codex 等多个编码内核间切换，支持 ACP 代理（agy、opencode、gemini、qwen、pi）
- 双主题家族（Mist Blue 与 Sakura Pink），每个家族含亮色、暗色与 16 色 ANSI 主题，并支持自定义 JSON 主题
- 支持 `/auth`、`/provider` 登录，并可通过 `dsh-tui migrate` 只读导入已有历史

**技术亮点**: 使用 TypeScript 编写、原生终端渲染；支持多后端架构（DSH/Claude/Codex/ACP）；提供 Windows 安装器（内置 Node 与 DSH，可离线使用）；采用 MIT 许可，并配有 CI 流程。

---
## 10. [pydantic/monty](https://github.com/pydantic/monty)
- **语言**: Rust
- **Stars**: 10,238
- **简介**: A secure Python sandbox, written in Rust, for code written by AI.

### AI 总结
**简介**: Monty 是一个用 Rust 编写的安全 Python 沙箱，专为运行 AI 生成的代码而设计，避免传统容器沙箱的延迟、复杂性和成本。

**核心功能**:
- 提供 Python 3.15 沙箱环境，支持 Python、JavaScript/TypeScript 和 Rust 三种语言接入
- 沙箱内不存在文件系统、环境变量和网络，仅通过宿主传入的函数和挂载点与外部交互
- 支持资源限制、快照和外部函数查找（external lookup）等能力

**技术亮点**:
- 基于 Rust 实现，从运行池中启动沙箱耗时不到 1ms（对比容器沙箱服务约 1500ms）
- 通过 PyPI、npm 和 crates.io 分发，支持多语言生态
- 在 Pydantic AI 中驱动 Code Mode，并提供托管版 Agent Sandboxes（约 20ms 网络开销）

---

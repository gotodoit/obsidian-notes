---
tags:
  - github-trending
  - daily
date: 2026-12-29
created: 2026-12-29T01:55:41.779Z
---

# 2026-12-29 GitHub Trending Top 10

## 1. [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge)
- **语言**: Python
- **Stars**: 10,897
- **简介**: Agent skills that turn a request into 2D game art: characters, moves, maps, and now whole games you can play in the browser.

### AI 总结
**简介**: Agent Sprite Forge 是一套面向 AI 编码代理的技能集，可将自然语言需求转化为 2D 游戏美术素材，包括角色、动作、地图，乃至可直接在浏览器中游玩的完整游戏。

**核心功能**:
- 根据一句话描述生成 2D 像素风角色精灵图及其动作动画，如站立、奔跑、攻击等
- 生成地图、场景与完整可玩的浏览器游戏
- 兼容 Claude Code、Codex、Grok、Antigravity 等多种 AI 代理，无需额外 API Key，仅靠一份 AI 订阅即可使用
- 提供提示词指南与示例，支持通过 AI 组合分工完成从动作参考到逐帧绘制的流程

**技术亮点**: 基于 Python 实现；采用“AI 代理技能”架构，由不同 AI 分工协作：Claude 负责编排与检查，Codex 负责绘制，Grok 提供动作视频参考。项目附带多语言文档与可玩 Demo 展示。

---
## 2. [Thysrael/Horizon](https://github.com/Thysrael/Horizon)
- **语言**: Python
- **Stars**: 22,721
- **简介**: 📡 Your personal AI news radar. Less noise, more signal. | 用 AI 构建你专属的新闻雷达

### AI 总结
**简介**: Horizon 是一个用 AI 构建的个人新闻雷达，帮助用户过滤噪音、聚焦高价值信息。

**核心功能**:
- 聚合多源新闻（支持 RSS 等来源）并生成个性化新闻摘要
- 利用 AI 对新闻进行筛选与降噪，突出高信号内容
- 支持每日定时更新与自动部署（GitHub Actions 工作流）

**技术亮点**: 基于 Python 开发，使用 uv 管理依赖；集成 Claude、GPT 等多种大模型；提供独立网站与文档站点，支持 PR 与新闻源贡献。

---
## 3. [thisnick/agent-wechat](https://github.com/thisnick/agent-wechat)
- **语言**: Rust
- **Stars**: 3,675
- **简介**: Open source WeChat client alternative for desktop, CLI, API & AI agents (OpenClaw) · 开源微信客户端

### AI 总结
**简介**: Agent WeChat 是一个用 Rust 编写的开源微信客户端替代品，支持桌面端、CLI、HTTP API 和 AI 智能体接入，无需运行官方微信即可使用微信。

**核心功能**:
- 完整覆盖日常微信功能：私聊、群聊、原图/视频、语音消息、视频号、表情、语音/视频通话、朋友圈、收藏、转账、联系人隐私等
- 多形态接入：桌面应用、`wx` CLI、HTTP/WebSocket API、OpenClaw AI 插件共享同一后端
- 兼容官方 Linux 版微信配置文件，可原地读写或独立运行
- 提供 21 个结构化 AI 工具（历史记录、搜索、媒体、转发、联系人、通话等），支持多模态消息与 @提及门控

**技术亮点**: 纯 Rust 直接与微信协议通信，不依赖 GUI 点击、RPA、无障碍抓取或 DLL/内存 Hook；核心 `wechat-protocol` crate 支持 WebAssembly（wasm32）与 Node.js 嵌入；支持 JSON CLI、事件流、作用域 API Token、无头媒体调用和离线配置读取。

---
## 4. [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)
- **语言**: Python
- **Stars**: 28,350
- **简介**: Autonomous Hacking Agent for Red Team

### AI 总结
**简介**: Decepticon 是一个面向红队场景的自主黑客智能体（Autonomous Hacking Agent），以 Python 编写。

**核心功能**:
- 提供终端 CLI 及其 Docker Compose 部署栈（最新 OSS 版本）
- 支持多种语言文档（英、韩、土、德、西、法、日、葡、俄、简体中文等，部分为自动翻译）
- 桌面端应用处于早期访问预告阶段（macOS / Windows / Linux），暂未发布；无移动端应用

**技术亮点**: 基于 LangGraph 架构（`decepticon-langgraph`、`langgraph dev`），源码版 Compose 启动 `decepticon-quantum-agent` 并执行 `decepticon-quantum-server`，通过 Docker Compose 实现容器化部署。

---
## 5. [NVIDIA/warp](https://github.com/NVIDIA/warp)
- **语言**: Python
- **Stars**: 8,724
- **简介**: A Python framework for GPU-accelerated simulation, robotics, and machine learning.

### AI 总结
**简介**: NVIDIA Warp 是一个面向 GPU 加速的 Python 框架，用于物理仿真、机器人学和机器学习。

**核心功能**:
- 将普通 Python 函数 JIT 编译为可在 CPU 或 GPU 上运行的高效内核代码
- 提供丰富的物理仿真、机器人学和几何处理原语
- 支持可微内核，可无缝集成 PyTorch、JAX、Paddle 等机器学习框架
- 附带教程 Notebook（引力粒子模拟、Ising 模型、Navier-Stokes 求解器等）

**技术亮点**:
- 基于 JIT 编译的 Python-to-kernel 架构，兼顾易用性与高性能
- 跨平台支持：Windows（x86-64 / 实验性 Arm64）、Linux（x86-64 / AArch64）、macOS（Apple Silicon）
- CUDA 加速（Turing sm_75 及以上 GPU，CUDA 13.4 / 兼容 CUDA 12 wheel）
- 支持百万级粒子仿真等大规模并行计算场景，代码简洁（约 20 行实现）

---
## 6. [lusor-ai/lusor](https://github.com/lusor-ai/lusor)
- **语言**: TypeScript
- **Stars**: 2,643
- **简介**: Bring agents to mobile. Deploy real iPhones and Android devices in the cloud at scale.

### AI 总结
**简介**: Lusor 是一个开源项目，让 AI 智能体（Agent）直接操控真实 iPhone 和 Android 设备，在云端大规模部署真实移动设备，弥补模拟器无法覆盖真实应用场景的不足。

**核心功能**:
- 通过 Claude、ChatGPT、Cursor、Codex、Grok 等 AI 智能体或 `@lusor/sdk`、`npx lusor-ai` 驱动真实 iOS/Android 应用
- 本地 CLI 支持 Android（Wi-Fi/USB/模拟器）和 iPhone（需 Mac + Xcode），无需 Lusor 账号
- 提供 Lusor Cloud Phones 云端真机服务（Android $40/月/台）
- 支持确定性的 `phone.*` 脚本流程，屏幕变化时可回退到 AI 智能体
- 可将 Playwright 通过 CDP 连接到 Android 上的 Chrome
- 支持可选的本地录制（`--record` 生成 `recording.mp4` 与 `steps.json`）
- 远程 MCP 服务：`https://mcp.lusor.ai/mcp`

**技术亮点**:
- 基于 TypeScript 开发，运行在 Pi 编码智能体运行时（`@earendil-works/pi-coding-agent`）之上
- 共享的 `InteractEngine` 中间层统一连接编码智能体、SDK 与 CLI 到真实设备驱动
- 采用代际化的 `{ ref, seq }` 快照引用机制
- 在 AndroidWorld 基准测试中取得 116/116（Mobilerun 评分器）和 114/116（Google 原始评分器），中位任务耗时 48.2 秒，总模型成本 $2.95（注：该成绩来自生产版本，开源 CLI 与本地运行器尚未基准测试）
- MIT 许可证

---
## 7. [google/or-tools](https://github.com/google/or-tools)
- **语言**: C++
- **Stars**: 16,571
- **简介**: Google's Operations Research tools:

### AI 总结
**简介**: OR-Tools 是 Google 开源的组合优化工具套件，用于高效求解各类组合优化问题。

**核心功能**:
- 提供 CP* 与 CP-SAT 两种约束规划求解器
- 提供 Glop（单纯形法）与 PDLP（一阶方法）两种线性规划求解器
- 封装商业及开源混合整数求解器（MPSolver、MathOpt）
- 支持装箱、集合覆盖、背包等算法
- 提供旅行商问题（TSP）与车辆路径问题（VRP）算法
- 提供图算法（最短路、最小费用流、最大流、线性求和分配）

**技术亮点**: 核心以 C++ 实现，同时提供 Python、C#、Java 封装；支持 Bazel 与 CMake 构建（旧版 Make 构建已弃用）；跨平台支持 Ubuntu、macOS 与 Windows。

---
## 8. [yushui2022/Moltskin-Browser](https://github.com/yushui2022/Moltskin-Browser)
- **语言**: Python
- **Stars**: 1,726
- **简介**: Open-source anti-detect fingerprint browser built on patched Chromium — isolated profiles, proxies & local runtime for AI agents (Claude, GPT/Codex, Antigravity & MCP).

### AI 总结
**简介**: Moltskin 是一款基于定制 Chromium 的开源反检测指纹浏览器，通过隔离配置文件、代理和本地运行时，为多账号运营与 AI Agent 提供独立的浏览器环境。

**核心功能**:
- **指纹隔离**：每个窗口使用独立配置文件，具备一致的硬件/OS 指纹、Cookie 与代理，支持 Canvas、WebAudio、WebRTC 防泄漏等指纹伪装
- **代理池管理**：支持 SOCKS5/HTTP(S) 链接、Clash/Mihomo 配置、端口范围导入，提供前置代理链、动态 IP 轮换、出口 IP 重复告警及自动时区/语言对齐
- **原生翻译**：内置地址栏与右键整页翻译（替换/双语模式），走各窗口绑定代理，不改变 `navigator.language`
- **批量操作与迁移**：批量代理/标签/启动/缓存工具、扩展自动挂载、加密凭据库（含 2FA TOTP 自动填充）、多窗口同步器，兼容 Excel/CSV/AdsPower/BitBrowser 导入及本地 API 桥接
- **AI 控制集成**：多提供商 API 切换、带人工审批的 Side Agent，提供 `moltskin-browser` CLI、`moltskin-mcp` 及 Playwright/browser-use/Stagehand 的 CDP 集成
- **本地优先**：FastAPI 本地守护进程（23 个模块化 APIRouter）+ SQLite WAL + 系统钥匙串/DPAPI 加密，无云端账号、无遥测、永久免费

**技术亮点**: 基于 Chromium 159.0.8154.113 应用 10 个正交 C++ 补丁实现内核级指纹隔离（41/41 原生能力探针通过）；无替换随机硬件采样；支持 macOS arm64 / Windows x64 / Linux x86_64；MIT 开源协议。

---
## 9. [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach)
- **语言**: Python
- **Stars**: 128,714
- **简介**: Give your AI agent eyes to see the entire internet. Read & search Twitter, Reddit, YouTube, GitHub, Bilibili, XiaoHongShu — one CLI, zero API fees.

### AI 总结
**简介**: Agent Reach 是一个免费开源的 Python CLI 工具，为 AI Agent 提供读取和搜索 Twitter、Reddit、YouTube、GitHub、B站、小红书等互联网平台内容的能力，零 API 费用。

**核心功能**:
- 通过单一 CLI 接入 Claude Code、Codex、Cursor、OpenClaw 等常用 Agent，用自然语言即可搜索和读取多平台内容
- 支持抓取需登录才能看全的内容（小红书笔记与评论、社交动态、招聘 JD 等）
- 提取 B站/YouTube 字幕、YouTube 视频及小宇宙播客的语音转文字
- 获取中文社区与垂直站点的结构化信息（V2EX 帖子与回复、雪球行情、GitHub 仓库与 Issue 讨论）
- 提供官方云端版（Agent Reach Cloud），免安装，覆盖 60+ 数据源（含抖音、TikTok、微信公众号等）

**技术亮点**: 基于 Python 3.10+，MIT 协议开源；登录态仅保留在本机、只读不发帖，不上传也不读取密码库；本地版覆盖 14 个渠道，云端版由官方团队托管运行。

---
## 10. [opendatalab/MinerU](https://github.com/opendatalab/MinerU)
- **语言**: Python
- **Stars**: 88,390
- **简介**: Transforms complex documents like PDFs and Office docs into LLM-ready markdown/JSON for your Agentic workflows.

### AI 总结
**简介**: MinerU 是一个 Python 工具，用于将 PDF、Office 文档等复杂文档转换为适合 LLM 使用的 Markdown 或结构化 JSON，服务于 Agentic 工作流。

**核心功能**:
- 解析 PDF 和 Office 文件，并支持对扫描件和文档图像执行 OCR
- 将文档转换为 Markdown 或结构化 JSON
- 提取文本、表格、公式和图片
- 支持分段读取长文档，并可引用原始页面或内容块

**技术亮点**: 基于 Python 实现，提供 PyPI 包、Web 应用（mineru.net）及 HuggingFace Demo，面向 LLM/Agent 场景设计输出格式。

---

---
tags:
  - github-trending
  - daily
date: 2027-01-01
created: 2027-01-01T01:55:41.673Z
---

# 2027-01-01 GitHub Trending Top 10

## 1. [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge)
- **语言**: Python
- **Stars**: 15,981
- **简介**: Agent skills that turn a request into 2D game art: characters, moves, maps, and now whole games you can play in the browser.

### AI 总结
**简介**: Agent Sprite Forge 是一套面向 AI 编程助手的 Agent Skills，可将自然语言请求转化为 2D 游戏美术素材——角色、动作、地图，乃至可直接在浏览器中游玩的完整游戏。

**核心功能**:
- 根据文字描述或参考图片生成 2D 游戏角色、动作帧、地图与特效
- 支持 8 种美术风格（8-bit、16-bit、可爱掌机风、hi-bit、HD-2D、移动端 RPG、黑白、水墨），同一角色与场景可按风格切换
- 可生成完整可玩的浏览器游戏，包含 Boss、装备与战斗特效
- 提供多语言文档（简中、繁中、英、日、韩、法、越、土）

**技术亮点**:
- 基于 Python 实现，以 Agent Skills 形式接入 Claude Code、Codex、Grok、Antigravity 等 AI 编程工具
- 无需额外 API Key，仅依赖已有的 AI 订阅即可运行
- 不依赖视频生成模型，由 AI 直接指挥与逐像素绘制完成美术生成

---
## 2. [mattpocock/skills](https://github.com/mattpocock/skills)
- **语言**: Shell
- **Stars**: 363,632
- **简介**: Skills for Real Engineers. Straight from my .agents directory.

### AI 总结
**简介**: Matt Pocock 分享的一套面向真实工程开发的 AI Agent 技能集合，强调小而可组合、可自由改造，而非“氛围编程”。

**核心功能**:
- 提供 `/grill-me` 与 `/grill-with-docs` 等技能，通过“拷问式”提问让 Agent 澄清需求，解决开发者与 Agent 之间的沟通偏差
- 支持 `/triage` 等基于标签的工单分诊流程，并可配置 issue tracker（GitHub、GitLab、本地文件等）
- 通过 `/setup-matt-pocock-skills` 一次性完成仓库级配置（工单系统、标签、文档保存位置）
- 覆盖工程（engineering）与效率（productivity）两类技能，可单独安装或固定到指定 commit

**技术亮点**:
- 以 Shell 为主，技能文件为可读可编辑的 Markdown，便于二次修改
- 兼容多种 Agent：Claude Code、Codex、GitHub Copilot（CLI/VS Code）、Gemini CLI，以及通过 `npx skills` 支持 Cursor、OpenCode、Windsurf 等
- 采用插件市场 / `skills-lock.json` 锁定版本，支持自动更新或手动更新
- 设计理念为可组合、模型无关，反对 GSD/BMAD/Spec-Kit 式“接管流程”的重型方案

---
## 3. [KeygraphHQ/shannon](https://github.com/KeygraphHQ/shannon)
- **语言**: TypeScript
- **Stars**: 56,018
- **简介**: Shannon is an AI pentester for web applications and APIs. It analyzes your source code, identifies attack vectors, and executes real exploits to prove vulnerabilities before they reach production.

### AI 总结
**简介**: Shannon 是 Keygraph 开源的自主 AI 渗透测试工具，针对 Web 应用及 API，通过源码分析结合真实漏洞利用来验证安全问题。

**核心功能**:
- 分析源代码识别攻击路径与潜在漏洞
- 利用浏览器自动化和命令行工具对运行中的应用执行真实 exploit
- 仅输出带有可用 PoC 的漏洞报告（“No exploit, no report”）
- 支持通过 `npx @keygraph/shannon@latest` 交互式启动器快速上手
- 提供 GitHub Actions 等 CI/CD 集成能力

**技术亮点**: 基于 TypeScript 开发；结合源码静态分析与动态实时利用；支持 Git worktree 直接扫描、慢速模型端点调优、OpenAI 访问预检查；支持 BYOK 及多种 AI 提供商；提供 `llms.txt` 便于 AI agent 快速理解仓库结构。

---
## 4. [opendatalab/MinerU](https://github.com/opendatalab/MinerU)
- **语言**: Python
- **Stars**: 90,612
- **简介**: Transforms complex documents like PDFs and Office docs into LLM-ready markdown/JSON for your Agentic workflows.

### AI 总结
**简介**: MinerU 是一个 Python 工具，用于将 PDF、Office 文档等复杂文件转换为适合 LLM 和 Agentic 工作流的 Markdown/JSON 格式。

**核心功能**:
- 支持 PDF、OFD、Microsoft Office、WPS Office、OpenDocument、Apple iWork、LaTeX、EPUB 及网页文档的解析
- 对扫描件和文档图片执行 OCR，并转换为 Markdown 或结构化 JSON
- 提取文本、表格、公式和图片，支持长文档分段读取，并可引用原始页面或内容块

**技术亮点**: 基于 Python 实现，提供 PyPI 包和在线 Web App/Demo，面向 Agentic 工作流设计，输出可直接供 LLM 使用。

---
## 5. [soxoj/maigret](https://github.com/soxoj/maigret)
- **语言**: Python
- **Stars**: 42,975
- **简介**: 🕵️‍♂️ Collect a dossier on a person by username from 30K websites

### AI 总结
**简介**: Maigret 是一个 Python 编写的 OSINT（开源情报）工具，仅凭用户名即可在 3 万个网站上搜索并收集目标人物的账号信息与公开资料。

**核心功能**:
- 仅通过用户名在大量网站中检测是否存在对应账号
- 自动抓取并汇总目标网页上的可用信息，生成人物档案
- 无需任何 API 密钥即可运行
- 支持 AI 画像分析（演示功能）

**技术亮点**: 基于 Python（要求 3.10+），提供完整的 Read the Docs 文档，支持多语言（含简体中文），并可通过代理服务增强跨区域搜索能力。

---
## 6. [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)
- **语言**: TypeScript
- **Stars**: 227,400
- **简介**: Firecrawl is the knowledge infrastructure to make your agents smarter. It connects your agents to the web, and to Alexandria, our library of everything else.

### AI 总结
**简介**: Firecrawl 是面向 AI Agent 的知识基础设施，将 Agent 连接到整个 Web 以及 Alexandria 数据源库，提供网页抓取、搜索与结构化数据提取能力。

**核心功能**:
- **Scrape 抓取**：将任意网页转换为干净的 Markdown、结构化 JSON、截图等内容，支持 JavaScript 重度页面和动态应用
- **Search 搜索**：搜索 Web 并返回结果的完整内容，可直接供 Agent 使用
- **Alexandria 数据源**：通过统一接口调用公司文件、法院记录、研究论文等数据提供商，直接从源头获取答案
- **三种部署形态**：Firecrawl Local（本地单二进制 + MCP 服务器 + 本地 API）、Firecrawl Cloud（全托管、规模化、含搜索与 Alexandria）、Self-hosting（基于 `apps/api` 自建完整服务端）
- **多语言 SDK 与 CLI**：提供 Python、Node.js SDK、cURL 接口及 `firecrawl-cli` 命令行工具，并支持 MCP 协议接入现有 Agent 工具链
- **Keyless 模式**：无需 API Key 或注册即可通过 MCP、CLI 和 API 使用（按 IP 限流），免费账户每月 1000 credits

**技术亮点**: 基于 TypeScript 构建；统一 API 覆盖抓取、搜索、交互与 Agent 能力；原生支持 MCP 服务器，可无缝集成到 Agent 生态；输出面向 LLM 优化（干净 Markdown / 结构化数据），显著降低 token 消耗；支持本地、云端与自托管三种架构，兼顾隐私与扩展性。

---
## 7. [shinyobjectz/raea](https://github.com/shinyobjectz/raea)
- **语言**: TypeScript
- **Stars**: 9,611
- **简介**: Render Anything Engine: tell your AI what to make. Videos, motion graphics, 3D and games in TypeScript, with Solid and Three.js, rendered on your own GPU. macOS, Linux and Windows.

### AI 总结
**简介**: Render Anything（`raea`）是一款在本地 GPU 上渲染视频、动态图形、3D 和游戏的 TypeScript 引擎，用户只需用自然语言告诉 AI 要做什么，由 AI 智能体完成编辑。

**核心功能**:
- 由 AI 智能体驱动编辑：Claude Code、Codex 等可执行命令的智能体通过内置 skill 自动学会使用，用户只需描述需求即可生成视频、广告、动态图形和游戏
- 按台词剪辑与多版本管理：`raea serve` 在浏览器中打开作品，支持按语音内容选句剪辑、字幕自动跟随，一次剪辑即可生成多种开场、时长和尺寸版本
- 画面批注与数据洞察：可暂停画面并批注，智能体反馈修改前后对比；还能分析领域内优质帖子的共性并用于下一次创作
- 代码即影片：用 Solid + Three.js 以 TSX 编写场景，混合文本、素材、声音和 3D；`raea page` 实时预览，`raea play` 运行游戏，`raea render` 导出视频
- 显著提速：对重复素材只渲染一次并复用于所有广告，基准测试中 12 条广告总耗时 36.5 秒（对比 Remotion 约 12 分钟）

**技术亮点**: 基于 TypeScript、Solid 和 Three.js 构建；视频导出直接在本地 GPU 上完成、无需浏览器（Mac 与 Linux Intel 显卡可实现全程 GPU 管线，其余系统回退到 FFmpeg）；支持 macOS（Apple Silicon）、Linux 和 Windows，免费且无需账号。

---
## 8. [hatchet-dev/hatchet](https://github.com/hatchet-dev/hatchet)
- **语言**: Go
- **Stars**: 8,781
- **简介**: 🪓 An orchestration engine for background tasks, AI agents, and durable workflows

### AI 总结
**简介**: Hatchet 是一个用于大规模编排后台任务、AI 代理和持久化工作流的开源平台，支持 Python、TypeScript、Go 和 Ruby 应用。

**核心功能**:
- 后台任务：支持一次性任务、重试策略（含指数退避）、Cron 定时任务、任务路由（基于 worker 标签或亲和性）
- 事件驱动：支持事件触发、持久化事件等待和 Webhook 触发
- 工作流编排：支持持久化任务（容错、可恢复）和 DAG（有向无环图）数据管道
- 全平台能力：排队、自动重试、持久化、实时监控、告警和日志

**技术亮点**: 使用 Postgres 作为任务运行时和可观测性系统的持久化层，易于自托管；提供 Hatchet Cloud 云服务或自托管部署；配套 CLI 工具可快速本地启动（依赖 Docker）。

---
## 9. [bytedance/deer-flow](https://github.com/bytedance/deer-flow)
- **语言**: Python
- **Stars**: 88,307
- **简介**: An open-source long-horizon SuperAgent harness that researches, codes, and creates. With the help of sandboxes, memories, tools, skill, subagents and message gateway, it handles different levels of tasks that could take minutes to hours.

### AI 总结
**简介**: DeerFlow 是字节跳动开源的超级智能体（SuperAgent）框架，通过编排子智能体、记忆与沙箱，支持从分钟级到小时级的复杂长程任务（研究、编码与创作）。

**核心功能**:
- 子智能体编排：协调多个 sub-agents 完成分层任务
- 记忆与沙箱：内置记忆机制和隔离沙箱环境，支撑长程任务执行
- 可扩展技能（extensible skills）：通过技能扩展智能体能力
- 消息网关：处理不同层级任务的输入与调度
- 集成 InfoQuest 智能搜索与爬取工具集，以及 BytePlus Agent Plan（LLM、图像/幻灯片、视频生成）

**技术亮点**:
- 2.0 版本为完全重写，与 v1 无共享代码（v1 保留在 `main-1.x` 分支）
- 技术栈：Python 3.12+、Node.js 22+、pnpm、uv、nginx，支持 Docker 部署
- 提供 `make setup` 交互式配置向导与 `make doctor` 配置检查
- 支持通过 Claude Code、Cursor 等编码智能体一句话完成本地引导安装
- MIT 许可，2026 年 2 月 28 日登顶 GitHub Trending 榜首

---
## 10. [physicsdolphin/nv-uefi-unlocker](https://github.com/physicsdolphin/nv-uefi-unlocker)
- **语言**: Rust
- **Stars**: 7,835
- **简介**: UEFI pre-driver NVIDIA GPU unlocker ( SS+rebar+GPC/TPC etc.) for Windows Linux Hackintosh and all EFI-bootable system (Rust): SEC2 scrubber -> FWSEC/WPR2 -> signed Booter -> general-purpose arbitrary-PLM-attack falcgen-payload. Verified on most RTX 20 30 40 & GTX 16 Series.

### AI 总结
**简介**: 一款基于 Rust 的 UEFI 预驱动 NVIDIA GPU 解锁工具，可在驱动加载前解除 GTX 16 / RTX 20 / 30 / 40 系列显卡的 Tensor 算力、SM/TPC/GPC 及 ReBAR 限制，无需刷写 VBIOS，断电即恢复原状。

**核心功能**:
- **算力速率解锁**：清除易失 fuse-shadow 中的 `OPT_SM_SPEED_SELECT_*` / FEAT `SS0/SS1`，解除 FP16/BF16/TF32/FP8 张量半速限制（最高约 2×）
- **开核（SM/TPC/GPC 回收）**：通过 `tpc_unlock`、`gpc_unlock` 复活健康但被屏蔽的 TPC/GPC（如 GTX 1650 TU106 版 14→36 SM，CUDA 核心 +157%）
- **ReBAR / 大 BAR1 支持**：loader XVE pair 方式扩展 BAR1 窗口（最高 64 GiB）
- **Quadro 硬件图形路径**：默认开启，部分卡 OpenGL 路径提升 26–36×
- **跨平台引导**：从 U 盘启动，解锁后自动进入 Windows / Linux / Hackintosh 等任意 EFI 可引导系统

**技术亮点**: 采用 Rust 编写，执行链为 SEC2 scrubber → FWSEC/WPR2 → signed Booter → 通用 falcgen-payload（任意 PLM 攻击）；纯 UEFI 预驱动阶段操作，不修改 VBIOS、断电复原；已在 RTX 20/30/40 与 GTX 16 系列大量实机验证，并提供可交互的开核能力表与理论算力上限天梯图。

---

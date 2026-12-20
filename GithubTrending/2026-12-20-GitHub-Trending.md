---
tags:
  - github-trending
  - daily
date: 2026-12-20
created: 2026-12-20T01:55:41.620Z
---

# 2026-12-20 GitHub Trending Top 10

## 1. [google/GNM](https://github.com/google/GNM)
- **语言**: Python
- **Stars**: 2,993
- **简介**: An open ecosystem of parametric human models and perception stacks, starting with GNM Head.

### AI 总结
**简介**: Google 开源的 GNM（Generative aNthropometric Model）生态系统，致力于构建最精确、最完整的三维参数化人体模型，目前包含高保真头部统计模型 GNM Head 与单目推理拟合套件 GNM Prediction。

**核心功能**:
- **GNM Head**：参数化 3D 统计人头与面部几何模型，支持对身份、表情和头部姿态进行细粒度、解耦控制，包含眼球、牙齿、舌头等可控内部解剖结构，并提供语义参数采样。
- **GNM Prediction**：推理与优化套件，可将无约束 RGB 图像和单目视频转换为富有表现力的 3D GNM Head 网格。

**技术亮点**:
- 多框架后端支持：NumPy、JAX、PyTorch、TensorFlow。
- 基于 Apache 2.0 许可证，同时适用于非商业与商业用途。
- 要求 Python 3.12+，运行依赖 LLVM 与 ffmpeg。
- 配套发布 GNM Head 技术报告（arXiv:2607.23687）及项目官网文档。

---
## 2. [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)
- **语言**: TypeScript
- **Stars**: 5,374
- **简介**: Cinematic launch films and motion design from code, directed by your coding agent.

### AI 总结
**简介**: Cinetic 是一个面向编程智能体的动态设计技能，让 Agent 根据简报自动生成电影级发布影片和动效设计，并交付可编辑的源代码。

**核心功能**:
- 由 Agent 根据简报自动完成脚本撰写、画面动画、音乐剪辑与导出检查
- 提供 Cinetic Studio 技能，可通过 `npx skills add` 或插件方式（Codex CLI / Claude Code）安装
- 支持 Codex 与 Claude Code 插件，内置 Cinetic 2 Remotion 套件
- 附带示例项目（Jump、Launch、Loop）供学习剪辑与动效实现
- 输出影片的同时提供可修改的代码，默认 1920×1080 @ 60fps，可自定义尺寸与时长

**技术亮点**: 基于 TypeScript 开发；本地渲染工具依赖 Python 3.10+ 与 FFmpeg（libx264/ffprobe），可选安装 numpy、scipy、skia-python、uharfbuzz、opencv-python-headless 等库；支持接入自定义渲染器。

---
## 3. [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)
- **语言**: Python
- **Stars**: 52,181
- **简介**: 3,823+ reusable AI agent skills for Claude Code, Codex, Cursor and Gemini CLI. AAS Core adds local catalog discovery, agent-owned selection and plan preview. CLI, MCP and plugins.

### AI 总结
**简介**: 一个包含 3,873+ 可复用 AI 智能体技能的开源库，面向 Claude Code、Codex、Cursor 和 Gemini CLI 等编码智能体工具。

**核心功能**:
- 提供大量可安装的 `SKILL.md` 技能，覆盖代码审查、数据库迁移规划等重复性任务
- 支持通过 GitHub CLI 单独安装技能，并可固定到特定发布版本
- AAS Core 提供本地目录发现、智能体自主选择和计划预览能力
- 支持 CLI、MCP 和插件三种集成方式，兼容 Codex、Claude Code、Cursor 等工具

**技术亮点**: 基于 Python 开发，采用 MIT 协议；通过 `SKILL.md` 标准化技能描述，配合 AAS Core 实现本地技能目录检索与智能体驱动的工作流选择。

---
## 4. [HiveForensics-AI/knolo-core](https://github.com/HiveForensics-AI/knolo-core)
- **语言**: JavaScript
- **Stars**: 473
- **简介**: The open framework AI agents use to share knowledge with one another. Pack knowledge into a portable, verifiable Knowledge Image, pin it by digest, mount it locally over MCP, and prove what was used. Local-first, deterministic, no vector DB required.

### AI 总结
**简介**: Knolo 是一个开放框架，让 AI 代理之间以可移植、可验证的方式共享知识——将知识打包为 Knowledge Image，通过摘要固定、本地挂载，并可证明使用了哪些内容。

**核心功能**:
- 知识打包与共享：一个代理将知识打包成文件（Knowledge Image），另一个代理在本机挂载该文件，通过 digest 校验完整性
- 本地 MCP 挂载：支持通过 MCP 协议在本地挂载知识镜像，无需向量数据库
- 可验证检索（KAR）：从 V5 Knowledge Image 和 Committed Evidence Graph 中确定性检索最小证据集，返回 receipt id 和 state root
- 可验证组合与 Cortex：支持可验证的组合（composition）以及带可验证 trace 的有界证据检索（Cortex）
- CLI 工具链：提供 `knolo persona`、`knolo ask`、`knolo compose`、`knolo receipt export/verify/cite` 等命令
- 多语言/多平台支持：提供 Rust、Python、ICP canister 等实现（部分功能子集）

**技术亮点**:
- Local-first、确定性（deterministic）、可验证（verifiable），不依赖向量数据库
- 基于内容寻址（digest pin）的完整性校验机制，查询返回 receipt 用于证明所用证据
- 明确的语义边界：验证通过不代表结论为真，仅表示声明的证据要求被满足
- 多包生态：`@knolo/core`、`@knolo/mcp`、`@knolo/langchain`、`@knolo/llamaindex`、`@knolo/ai-sdk` 等
- 版本兼容策略清晰（V6/V5/V4 兼容），JavaScript/TypeScript 为主实现

---
## 5. [mattpocock/skills](https://github.com/mattpocock/skills)
- **语言**: Shell
- **Stars**: 353,090
- **简介**: Skills for Real Engineers. Straight from my .agents directory.

### AI 总结
**简介**: Matt Pocock 分享的编码 Agent 技能集合，面向真实工程开发而非“氛围编程”，强调小而可组合、可自由改造。

**核心功能**:
- 提供 `/grill-me`、`/grill-with-docs` 等“拷问式”技能，通过让 Agent 反问细节来消除需求沟通偏差
- 通过 `/triage` 等技能配合工单标签进行问题分流
- `/setup-matt-pocock-skills` 一次性配置工单系统（GitHub/GitLab/本地文件等）、标签规则与文档保存位置
- 支持 Claude Code、Codex、GitHub Copilot、Gemini CLI 及其他 Agent 的插件化安装与自动更新

**技术亮点**: 以 Shell 编写，技能设计遵循可组合、易适配原则，兼容任意模型；通过 skills.sh / 插件市场分发，并支持按 commit SHA 锁定版本（`skills-lock.json` 记录来源）。

---
## 6. [commaai/openpilot](https://github.com/commaai/openpilot)
- **语言**: Python
- **Stars**: 66,212
- **简介**: openpilot is an operating system for robotics. Currently, it upgrades the driver assistance system on 300+ supported cars.

### AI 总结
**简介**: openpilot 是一个面向机器人的操作系统，目前可为 325+ 款车型升级驾驶辅助系统。

**核心功能**:
- 为支持的车型提供升级版驾驶辅助功能
- 提供 release、staging、nightly 等多条预构建分支，便于选择稳定版或开发版
- 支持在 comma four、comma 3X、chestnut 等设备上安装运行
- 提供完整的开发工具链与贡献文档，支持社区参与开发

**技术亮点**: 主要使用 Python 开发，采用分支化发布管理（release/staging/nightly/nightly-dev），支持通过 URL 一键安装（`bash <(curl -fsSL openpilot.comma.ai)`），采用 MIT 许可证，具备 CI 测试流程与活跃的 Discord 社区。

---
## 7. [fastrepl/anarlog](https://github.com/fastrepl/anarlog)
- **语言**: Rust
- **Stars**: 11,116
- **简介**: Open-source, local-first AI notepad for private meetings. Bot-free, local SQLite, BYOK & native Rust/GPUI alternative to Granola.

### AI 总结
**简介**: anarlog 是一款开源、本地优先的 AI 会议记事本，无需机器人加入通话，可作为 Granola 的替代方案。

**核心功能**:
- 无机器人参会：直接捕获设备音频，不会出现在参与者列表中
- 本地转录：内置模型支持设备端转录（Apple Silicon 上可实时转录，其他平台通过 Whisper 批量处理）
- 本地数据存储：笔记和转录内容保存在本地 SQLite 数据库，录音为本地文件，支持导出 Markdown
- 自带 AI 密钥（BYOK）：可使用自己的 API 密钥，也可搭配 Ollama、LM Studio 等本地模型服务运行摘要和对话
- 多平台支持：macOS 15+、Linux（Debian/Ubuntu/AppImage/Arch）、Windows x64（Beta）

**技术亮点**: 使用 Rust 语言和原生 GPUI 框架构建，采用本地优先架构，数据以 SQLite 和本地文件形式存储，支持设备端 AI 推理。

---
## 8. [NVIDIA/physicsnemo](https://github.com/NVIDIA/physicsnemo)
- **语言**: Python
- **Stars**: 4,141
- **简介**: PhysicsNeMo is an open-source framework for researching, implementing, training, and deploying state-of-the-art Physics-AI models

### AI 总结
**简介**: NVIDIA PhysicsNeMo 是一个基于 PyTorch 的开源框架，用于研究、实现、训练和部署面向物理机器学习（Physics ML）、科学机器学习（SciML）及科学工程 AI 的先进模型。

**核心功能**:
- 提供可复用的库组件与端到端训练配方，支持物理 AI 模型的构建、训练与规模化部署
- 覆盖空气动力学、天气预报（如 StormCast 区域天气生成预测）、半导体封装（底部填充点胶）、结构力学（整车碰撞仿真）等多领域示例
- 支持通过 `pip install "nvidia-physicsnemo[cu13]"` 快速安装，兼容 CUDA 12 及可选功能配置

**技术亮点**: 基于 PyTorch 生态，集成 GeoTransolver 等模型架构；提供统一的外部空气动力学训练与对比方案；配套完善的文档、示例库、模型 API 与社区讨论渠道。

---
## 9. [antirez/ds4](https://github.com/antirez/ds4)
- **语言**: C
- **Stars**: 24,871
- **简介**: DeepSeek 4 Flash and PRO local inference engine for Metal, CUDA and ROCm

### AI 总结
**简介**: DwarfStar（ds4）是一个用 C 语言编写的本地大语言模型推理引擎，专为消费级硬件上的 DeepSeek V4 Flash/PRO、GLM 5.x、Mistral 5 等模型优化，支持 Metal、CUDA 和 ROCm 后端。

**核心功能**:
- 在 Mac（Metal）、NVIDIA CUDA（含多卡、DGX Spark）和 ROCm（Strix Halo）上本地运行大型模型
- 支持 SSD 流式加载，内存不足时也能以可接受速度运行超大模型
- 支持多卡 CUDA 作为多用户 LLM 服务器，以及通过 RDMA 实现张量并行、流水线并行拼接多机内存
- 内置 HTTP 服务器、工具调用、KV 状态管理、提示渲染和编码代理，并附带 GGUF、imatrix、质量与速度测试工具
- 支持文本与视觉推理（如 Mistral 5、Qwen4-35B-A3B）

**技术亮点**:
- 自包含的精简原生推理引擎（`ds4.c`），不链接 GGML，但借鉴了 llama.cpp/GGML 的量化格式、内核与 GGUF 生态
- 针对特定模型深度优化，采用路由专家激进量化与压缩 KV 缓存，使长上下文在本地可行
- 集成式测试：模型加载、提示渲染、工具调用、KV 状态、HTTP 服务与编码代理一起构建和验证
- 项目由 AI 编码代理强力辅助开发（作者已公开说明），当前处于 beta 阶段，变化较快

---
## 10. [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai)
- **语言**: Python
- **Stars**: 15,772
- **简介**: HexStrike AI MCP Agents is an advanced MCP server that lets AI agents (Claude, GPT, Copilot, etc.) autonomously run 150+ cybersecurity tools for automated pentesting, vulnerability discovery, bug bounty automation, and security research. Seamlessly bridge LLMs with real-world offensive security capabilities.

### AI 总结
**简介**: HexStrike AI MCP Agents 是一个基于 MCP 协议的高级安全自动化服务器，让 Claude、GPT、Copilot 等 AI Agent 自主调用 150+ 网络安全工具，实现自动化渗透测试、漏洞发现与漏洞赏金流程。

**核心功能**:
- 通过 MCP 协议桥接 LLM 与真实攻防能力，支持 Claude/GPT/Copilot 等客户端接入
- 集成 150+ 安全工具，覆盖网络（25+）、Web 应用（40+）、云（20+）、二进制（25+）、CTF（20+）、OSINT（20+）等类别
- 内置 12+ 自主 AI Agent，包括 BugBounty、CTF Solver、CVE Intelligence、Exploit Generator 等
- 智能决策引擎：自动进行工具选择、参数优化与攻击链发现
- 实时可视化仪表盘、进度可视化与漏洞卡片式报告
- 高级进程管理：智能缓存、资源优化与错误恢复

**技术亮点**: 采用多 Agent 架构与 FastMCP 协议；Python 3.8+ 实现，MIT 许可；v6.0 版本引入现代视觉引擎与自适应执行机制，可根据测试结果动态调整策略。

---

---
tags:
  - github-trending
  - daily
date: 2026-12-21
created: 2026-12-21T01:55:43.147Z
---

# 2026-12-21 GitHub Trending Top 10

## 1. [google/GNM](https://github.com/google/GNM)
- **语言**: Python
- **Stars**: 4,344
- **简介**: An open ecosystem of parametric human models and perception stacks, starting with GNM Head.

### AI 总结
**简介**: Google 开源的 GNM 生态系统，旨在构建最精确、最完整的 3D 参数化人体模型，当前包含 GNM Head 和 GNM Prediction 两个核心包。

**核心功能**:
- **GNM Head**: 高保真 3D 统计人头与面部几何模型，支持对身份、表情和头部姿态的细粒度解耦控制，包含眼球、牙齿、舌头等可控内部解剖结构
- **GNM Prediction**: 单目推理与拟合套件，可将无约束 RGB 图像和单目视频转换为富有表现力的 3D GNM Head 网格

**技术亮点**:
- 多框架后端支持：NumPy、JAX、PyTorch、TensorFlow
- 支持语义参数采样
- 基于 Apache 2.0 许可证，适用于非商业和商业应用
- 要求 Python 3.12+，运行时依赖 LLVM 和 ffmpeg

---
## 2. [HiveForensics-AI/knolo-core](https://github.com/HiveForensics-AI/knolo-core)
- **语言**: JavaScript
- **Stars**: 851
- **简介**: The open framework AI agents use to share knowledge with one another. Pack knowledge into a portable, verifiable Knowledge Image, pin it by digest, mount it locally over MCP, and prove what was used. Local-first, deterministic, no vector DB required.

### AI 总结
**简介**: Knolo 是一个开放框架，让 AI Agent 之间以可移植、可验证的 Knowledge Image 形式共享知识，本地优先、确定性、无需向量数据库。

**核心功能**:
- 将知识打包为可移植的 Knowledge Image，通过摘要（digest）固定版本，并可在本地挂载
- 支持 Agent 间共享知识：一个 Agent 打包，另一个 Agent 挂载并校验
- 查询返回 receipt id 与状态根，receipt 文件保留在查询机器上用于完整性校验
- 通过 MCP 在本地挂载 Knowledge Image
- V6 新增 KAR（确定性检索最小证据集）与 Knolo Cortex（带可验证追踪的有界证据检索）
- 提供 CLI 工具（persona、ask、compose、receipt export/verify/cite 等）及 LangChain、LlamaIndex、AI SDK 等集成

**技术亮点**: 本地优先、确定性、可验证架构；基于摘要固定与状态根校验；无需向量数据库，采用词法检索；支持 V4/V5 兼容；提供 JavaScript/TypeScript、Python、Rust 及 ICP canister 多语言实现；明确区分"完整性校验"与"结论为真"，不调用模型、不运行 Agent。

---
## 3. [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)
- **语言**: TypeScript
- **Stars**: 6,973
- **简介**: Cinematic launch films and motion design from code, directed by your coding agent.

### AI 总结
**简介**: Cinetic 是一个面向编程智能体的动态设计技能，让 AI 代理根据简报自动编写脚本、制作动画、配乐并导出可编辑源码的发布影片与功能演示视频。

**核心功能**:
- 根据简报生成影片：支持发布片、功能演示、产品更新和讲解视频，自动完成脚本撰写、画面动画、音乐剪辑与导出检查
- 交付影片与可修改的代码：产出成品视频的同时提供完整源码，可随时调整（如修改配色变量后重新渲染单帧验证）
- Cinetic Studio 技能：可通过 `npx skills add` 安装，或作为 Codex CLI / Claude Code 插件使用
- 本地渲染工具链：内置 Python 工具集与 FFmpeg 渲染流程，默认输出 1920×1080 / 60fps 横屏格式
- 丰富的参考与示例：提供 launch、jump、loop 等示例项目及剪辑地图，便于学习运镜、转场与节奏设计

**技术亮点**: 基于 TypeScript 开发，配合 Remotion 套件（Cinetic 2 Remotion kit）进行代码化视频制作；渲染依赖 Python 3.10+（numpy、scipy、skia-python、uharfbuzz、opencv）与 FFmpeg（libx264、ffprobe）；支持自定义渲染器，智能体可通过本地文件对比时序与运动来创作原创画面。

---
## 4. [ag-ui-protocol/ag-ui](https://github.com/ag-ui-protocol/ag-ui)
- **语言**: TypeScript
- **Stars**: 23,371
- **简介**: AG-UI: the Agent-User Interaction Protocol. Bring Agents into Frontend Applications.

### AI 总结
**简介**: AG-UI 是一个开放、轻量、基于事件的协议，用于标准化 AI Agent 与前端应用之间的连接方式。

**核心功能**:
- 通过双向事件流连接任意 Agent 与任意客户端（Web、移动端、终端、Slack 等）
- 支持流式对话、生成式 UI、共享状态、人工介入（human-in-the-loop）、前端工具调用和子 Agent
- 提供 CLI 脚手架工具（`create-ag-ui-app`），可快速生成接入 CopilotKit 或终端客户端的前端应用
- 兼容 LangChain、CrewAI、Mastra、Google ADK、Microsoft Agent Framework、Pydantic AI 等多种 Agent 框架

**技术亮点**:
- 1.0 版本提供稳定的规范（附带 JSON Schema），TypeScript、Python、.NET SDK 均由该规范自动生成，且 0.x 与 1.0 双向向后兼容
- 与 MCP（工具）和 A2A（Agent）协同工作，形成完整的 Agent 生态
- 采用 TypeScript 实现，MIT 许可

---
## 5. [1jehuang/jcode](https://github.com/1jehuang/jcode)
- **语言**: Rust
- **Stars**: 23,089
- **简介**: High performance coding agent harness written in Rust, built for heavy multi-agent dev workflows

### AI 总结
**简介**: jcode 是一款用 Rust 编写的高性能编码 Agent 运行框架，专为大规模多 Agent 并行开发流程设计。

**核心功能**:
- 多个编码 Agent 并行运行，共享同一个后台常驻进程
- 跨平台一键安装（macOS/Linux 用 curl 脚本，Windows 用 PowerShell 脚本），自动识别 x64/ARM64
- 支持更新通道：稳定版与预发布版，可在会话内热更新
- 支持视频输入：可将视频片段拖入终端，或通过命令行传入，由模型请求抽帧与音频进行分析

**技术亮点**:
- 采用 Rust 实现，并用共享守护进程架构显著降低并行会话的内存开销：无头模式下，每增加一个会话仅增加约 0.67 MiB（PSS）
- 提供可复现的基准测试方法与原始测量数据，便于验证性能表现

---
## 6. [antirez/ds4](https://github.com/antirez/ds4)
- **语言**: C
- **Stars**: 25,065
- **简介**: DeepSeek 4 Flash and PRO local inference engine for Metal, CUDA and ROCm

### AI 总结
**简介**: DwarfStar（ds4）是一个面向消费级硬件的原生大语言模型推理引擎，针对 DeepSeek V4 Flash/PRO 等少数优秀开源模型进行专门优化。

**核心功能**:
- 在消费级硬件（MacBook、DGX Spark、Strix Halo 等）上本地运行 DeepSeek V4 Flash/PRO、GLM 5.x、Mistral 5、Qwen 等大模型
- 支持 Metal、NVIDIA CUDA、ROCm 三大后端；显存不足时可通过 SSD 流式加载运行超大模型
- 支持多卡 CUDA 作为多用户 LLM 服务器（如 8 张 L40S 跑 Flash，16 会话约 126 t/s 聚合生成）
- 支持多机张量并行（如两台 128GB Mac 通过 RDMA 互联）与流水线并行扩展内存
- 内置 HTTP 服务器、工具调用、KV 状态管理、编码 Agent，以及 GGUF/imatrix/质量/速度测试工具

**技术亮点**:
- 纯 C 编写、自包含的精简推理引擎，非通用 GGUF 运行器，仅支持项目自产的 GGUF 文件
- 针对路由专家模型做激进量化，配合压缩 KV 缓存与高速 SSD 实现长上下文
- 模型支持采取机会主义策略，聚焦 128GB 笔记本与 256/512GB 工作站等实际可拥有的硬件
- 借鉴并部分复用 llama.cpp/GGML 的量化格式与内核（MIT 许可），但独立实现推理路径
- 项目明确声明在 AI 编码代理强辅助下开发，目前处于 beta 阶段、迭代迅速

---
## 7. [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)
- **语言**: Python
- **Stars**: 52,818
- **简介**: 3,823+ reusable AI agent skills for Claude Code, Codex, Cursor and Gemini CLI. AAS Core adds local catalog discovery, agent-owned selection and plan preview. CLI, MCP and plugins.

### AI 总结
**简介**: 一个面向 Claude Code、Codex、Cursor 和 Gemini CLI 等 AI 编程代理的可复用技能库，收录 3,800+ 个 `SKILL.md` 技能，并通过 AAS Core 提供本地目录发现、代理自主选择与计划预览能力。

**核心功能**:
- 提供 3,882+ 可安装技能，覆盖 PR 审查、数据库迁移规划等重复性任务，每个技能以 `SKILL.md` 形式定义可复用的操作流程
- AAS Core 支持本地目录发现、由代理自主挑选技能以及执行计划预览
- 提供 CLI、MCP 与插件三种接入方式，并支持通过 GitHub CLI 直接安装选定技能
- 可在 ChatGPT/Codex 插件中直接检索与对比技能，无需离开对话界面

**技术亮点**: 基于 Python 实现；采用技能清单（`SKILL.md`）统一格式与注册表同步机制（version=22.9.0）；同时提供 MCP 协议支持与多代理平台（Claude Code、Codex、Cursor、Gemini CLI）兼容；MIT 许可，社区贡献者 690+。

---
## 8. [google-research/harness2](https://github.com/google-research/harness2)
- **语言**: Python
- **Stars**: 30,976
- **简介**: 

### AI 总结
**简介**: Harness² 是 Google Research 推出的即插即用框架，用于在开放世界中对智能体进行递归式"套具"（harness）优化，在模型权重固定的前提下自动改进智能体的提示、工具、记忆等系统组件。

**核心功能**:
- **任务级递归**：通过对比式的 Propose–Probe–Compose 流程，针对当前任务提出 harness 修改、探测其效果，并基于执行间的行为对比组合出优化后的 harness，无需真实标签反馈
- **套具级递归**：将每个任务中采纳的 harness 及经验教训沉淀到持久的"改进 harness"中，指导后续任务的持续优化
- **八大可编辑组件**：系统提示、护栏、记忆、工具指引、子代理、技能、脚本和插件，覆盖上下文构建、工具接口、任务委派与中间件控制
- **多基准与执行器支持**：支持 JobBench、LAB、WorkBuddy-Bench 三个基准，以及 OpenCode 和 Codex 执行器，提供并行与串行递归模式

**技术亮点**: 双层递归架构（任务级 + 套具级）在固定模型权重下实现智能体系统自优化；在 GLM-5 和 Gemini 3.5 Flash 上单步优化即可带来最高 11.5 分（WorkBuddy-Bench）、4.5 分（JobBench）和 11.8 个百分点（LAB 部分通过率）的提升；使用 Python 3.12 + uv 环境，配套本地无凭证演示与完整基准运行指南。

---
## 9. [SnailSploit/Claude-Red](https://github.com/SnailSploit/Claude-Red)
- **语言**: Python
- **Stars**: 12,999
- **简介**: claude-red is a curated library of offensive security skills designed for the Claude skills system. Each skill is a structured SKILL.md file that primes Claude with expert-level methodology for a specific attack surface — from SQLi to shellcode, EDR evasion to exploit development.

### AI 总结
**简介**: Claude-Red 是一个面向 Claude Skills 系统的进攻性安全技能库，通过结构化的 `SKILL.md` 文件让 Claude 在特定攻击面上具备专家级红队方法论。

**核心功能**:
- 提供 78 个技能、覆盖 23 个类别的 `SKILL.md` 技能文件，涵盖 Web 应用、无线、云、移动、IoT、基础设施与红队、漏洞利用开发、模糊测试、侦察、API 安全、容器与 Kubernetes、CI/CD、密码学、权限提升、后渗透、取证与 C2、供应链、社会工程等攻击面
- 按对话触发条件按需加载技能（如提及 SQL 注入即加载 `offensive-sqli`），避免未使用技能占用上下文
- 支持多种安装方式：Claude Skills 系统自动加载、git sparse-checkout 按类别安装、Claude Code 通过 `--system-file` 注入、Claude.ai 手动粘贴，以及交互式 `install.sh` 脚本

**技术亮点**: 采用模块化 `SKILL.md` 技能架构，每个技能封装对应攻击面的技术、工具、边界情况与提权路径；支持稀疏检出按需获取类别；主要面向授权红队演练、漏洞赏金分诊、安全研究、CTF 准备与操作员培训等场景。

---
## 10. [fastrepl/anarlog](https://github.com/fastrepl/anarlog)
- **语言**: Rust
- **Stars**: 11,829
- **简介**: Open-source, local-first AI notepad for private meetings. Bot-free, local SQLite, BYOK & native Rust/GPUI alternative to Granola.

### AI 总结
**简介**: anarlog 是一款开源、本地优先的 AI 会议记事本，无需机器人加入通话，作为 Granola 的替代方案，以 Rust/GPUI 原生实现。

**核心功能**:
- 无机器人入会：直接捕获设备音频，不会出现在参会者列表中
- 本地优先：内置转录模型可在设备端运行（Apple Silicon 支持实时转录，Whisper 支持批量转录），配合 Ollama/LM Studio 等本地模型服务可本地完成总结与对话
- 数据自主可控：笔记与转录存于本地 SQLite，录音为本地文件，支持导出 Markdown
- 自带 AI（BYOK）：可使用自己的 API Key 接入支持的 AI 服务
- 跨平台：macOS 15+（正式）、Linux 与 Windows（Beta）

**技术亮点**: 使用 Rust 语言与原生 GPUI 框架构建；本地 SQLite 存储；支持 Apple Speech、Soniqo 实时转录及 Whisper 本地模型；MIT 开源许可。

---

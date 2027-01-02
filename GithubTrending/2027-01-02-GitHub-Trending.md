---
tags:
  - github-trending
  - daily
date: 2027-01-02
created: 2027-01-02T01:55:41.447Z
---

# 2027-01-02 GitHub Trending Top 10

## 1. [physicsdolphin/nv-uefi-unlocker](https://github.com/physicsdolphin/nv-uefi-unlocker)
- **语言**: Rust
- **Stars**: 9,669
- **简介**: UEFI pre-driver NVIDIA GPU unlocker ( SS+rebar+GPC/TPC etc.) for Windows Linux Hackintosh and all EFI-bootable system (Rust): SEC2 scrubber -> FWSEC/WPR2 -> signed Booter -> general-purpose arbitrary-PLM-attack falcgen-payload. Verified on most RTX 20 30 40 & GTX 16 Series.

### AI 总结
**简介**: 一款基于 Rust 开发的 UEFI 预驱动 NVIDIA GPU 解锁工具，可在驱动加载前解除 GeForce 显卡的 Tensor 计算性能限制与核心单元屏蔽，支持 GTX 16 / RTX 20 / 30 / 40 系列，无需刷写 VBIOS，断电即复原。

**核心功能**:
- **算力速率解锁**：清除 `OPT_SM_SPEED_SELECT_*` 等易失 fuse-shadow，解除 FP16/BF16/TF32/FP8 张量半速限制（最高约 2×）
- **开核（SM/TPC/GPC 回收）**：通过 `tpc_unlock` / `gpc_unlock` 回收被屏蔽的健康 TPC/GPC（如 GTX 1650 14→36 SM、RTX 2060 30→44 SM）
- **Quadro 硬件图形开启**：默认开启专业卡图形能力（RTX 2070 OpenGL 路径 26–36×）
- **ReBAR / 大 BAR1 支持**：loader XVE pair 实现 Turing ReBAR，BAR1 可扩至 64 GiB
- **跨平台通用**：从 U 盘启动，解锁后自动进入 Windows / Linux / Hackintosh 及任意 EFI 可启动系统

**技术亮点**: 采用 SEC2 scrubber → FWSEC/WPR2 → 签名 Booter → 通用 arbitrary-PLM-attack falcgen-payload 的链式引导架构；纯 Rust 实现；以 UEFI 预驱动方式工作，不修改 VBIOS，断电自动恢复原状，兼顾安全性与可逆性。

---
## 2. [mattpocock/skills](https://github.com/mattpocock/skills)
- **语言**: Shell
- **Stars**: 364,903
- **简介**: Skills for Real Engineers. Straight from my .agents directory.

### AI 总结
**简介**: Matt Pocock 开源的 AI 编程 Agent 技能集合，面向真实工程开发场景，强调小型、可组合、可自行修改。

**核心功能**:
- 提供 `/grill-me` 与 `/grill-with-docs` 等技能，通过与 Agent 反复问答澄清需求，减少开发偏差
- 支持 `/triage` 等日常工作流技能，可对接 GitHub、GitLab 或本地文件等 issue 跟踪器
- 通过 `/setup-matt-pocock-skills` 一次性配置 issue 跟踪器、标签规则和文档保存位置
- 支持 Claude Code、Codex、GitHub Copilot、Gemini CLI 及 Cursor、Windsurf、Amp 等多种 Agent 安装
- 可通过 `npx skills` 按 commit SHA 固定版本安装，并用 `skills-lock.json` 记录来源

**技术亮点**: 以 Shell 脚本和 Markdown 技能文件为主，插件式安装并支持自动更新；设计上保持技能小而可组合，不接管开发流程，兼容任意模型，便于二次定制。

---
## 3. [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)
- **语言**: TypeScript
- **Stars**: 228,395
- **简介**: Firecrawl is the knowledge infrastructure to make your agents smarter. It connects your agents to the web, and to Alexandria, our library of everything else.

### AI 总结
**简介**: Firecrawl 是面向 AI Agent 的知识基础设施，将 Agent 连接到整个 Web 以及 Alexandria 数据源库，让 Agent 能够搜索、读取网页并基于内容执行操作。

**核心功能**:
- **网页抓取（Scrape）**: 将任意页面转换为干净的 Markdown、结构化 JSON、截图等内容，减少 Token 消耗
- **网页搜索（Search）**: 搜索 Web 并直接返回结果的完整内容
- **Alexandria 数据源**: 通过统一接口调用公司文件、法院记录、研究论文等数据提供商，从源头获取答案
- **三种使用方式**: Firecrawl Local（本地单二进制 + MCP 服务器）、Firecrawl Cloud（云端规模化，含 Search/Alexandria/Interact/Agent）、自托管（基于 `apps/api` 部署完整服务端）
- **Keyless 模式**: 无需注册或 API Key 即可通过 MCP、CLI 和 API 使用（按 IP 限流）

**技术亮点**: 基于 TypeScript 实现；提供 Python / Node.js SDK、cURL 与 CLI 多端接入；可处理 JavaScript 重页面与动态应用；内置 MCP 服务器便于 Agent 集成；单 API 统一覆盖本地、云端与自托管三种部署形态。

---
## 4. [t8y2/motty](https://github.com/t8y2/motty)
- **语言**: Go
- **Stars**: 6,945
- **简介**: SSH, SFTP, port forwarding, VNC/RDP, AI assistant and MCP in one native window — Go desktop app on Viva, no webview. Also runs in a browser via Docker.

### AI 总结
**简介**: Motty 是一款用 Go 编写的原生桌面 SSH 客户端，将终端、SFTP、端口转发、远程桌面和 AI 助手整合在同一个窗口中，并可通过 Docker 在浏览器中运行。

**核心功能**:
- SSH 终端与 SFTP 文件面板同窗协作，支持标签页、分屏与资源监控
- 端口转发规则管理，以及 VNC/RDP 远程桌面访问
- 内置 AI 助手，可读取当前终端会话内容并调用 MCP
- 文件传输中心（上传/下载队列与历史记录）和多主机监控仪表盘
- 主机分组、标签、配色管理及终端配色方案设置

**技术亮点**: 基于 Viva 构建的原生 Go 桌面应用，不使用 WebView；同时提供 Docker 镜像（t8y2/motty-web），可在 NAS、无头服务器等场景下以浏览器方式使用；支持多语言文档（英/中/日/俄）。

---
## 5. [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit)
- **语言**: Rust
- **Stars**: 42,497
- **简介**: Hundreds of models & providers. One command to find what runs on your hardware.

### AI 总结
**简介**: llmfit 是一款用 Rust 编写的命令行工具，可自动检测本机 CPU、内存和 GPU 硬件配置，并推荐能够流畅运行的开源大语言模型。

**核心功能**:
- **硬件自动检测**：识别 CPU 核心数、系统内存、独立/集成 GPU、显存及统一内存架构（支持 NVIDIA CUDA、Apple Silicon、AMD ROCm、Intel OneAPI）。
- **模型兼容性评估**：根据模型参数量、上下文长度和量化格式（GGUF、AWQ、GPTQ、EXL2）估算显存占用与 tokens/s 性能，并按质量、速度、适配度、上下文等维度打分。
- **交互式 TUI 与 Web 仪表盘**：默认提供零依赖终端界面，也可选用功能丰富的 Web 面板。
- **集群模式**：可对接 Kubernetes、Ray 或 `cluster.toml`，规划 GPU 集群上 vLLM 模型的部署、副本排布与多模型共享。
- **基准测试与结果共享**：在本机实测 tok/s 并可直接从 TUI 提交 PR 回馈项目，让相同硬件的用户获得实测数据。
- **REST API**：提供 `/api/v1/system`、`/api/v1/models` 等标准 JSON 接口，便于集成到编排器和自动化流水线。
- **多平台与多运行时**：支持 macOS、Linux、Windows，兼容 Ollama、llama.cpp、MLX、Docker Model Runner、LM Studio 等本地运行时。

**技术亮点**: 使用 Rust 实现；支持多 GPU、MoE 架构与动态量化选择；提供 TUI 与 CLI 双模式；具备集群规划能力与社区实测数据回流机制；采用 MIT 许可证并通过 SignPath 签名。

---
## 6. [OpenBMB/MiniCPM-o](https://github.com/OpenBMB/MiniCPM-o)
- **语言**: Python
- **Stars**: 28,391
- **简介**: See, listen, and speak while thinking and acting.

### AI 总结
**简介**: MiniCPM-o 5.5 是全球首个原生全双工全模态智能体模型，基于 35B-A3B MoE 架构，能够在思考与行动的同时持续观看、聆听和说话。

**核心功能**:
- 原生全双工全模态工具调用：通过 OmniAgent-Flow 与时分复用（TDM）在单一时间线上交错处理实时视频、音频、语音、推理与工具调用，工具执行期间仍可持续观察和对话，并即时响应用户打断或意图变化
- 可定制的全双工交互：原生支持 DuFlex，通过轻量级 harness 调整即可自定义多模态上下文、提示词与工具，灵活控制监控内容、发言/静默时机以及输出语音或结构化 UI
- 前后台并行执行：作为实时全双工前端，将计算机使用（CUA）与长程任务委派给后台模型和智能体，通过 CPM-o Desktop 与 AgentBus 在共享内存上协调 Codex、Claude Code 等外部智能体，支持实时对话中派发、更新或取消任务
- 端侧低延迟推理：借助 Lookahead Expert Scheduling 2.0（LES 2.0）在预填充与解码阶段加速，可在 M4 iPad 上本地实时运行

**技术亮点**: 采用 35B-A3B MoE 架构；OmniAgent-Flow 时分复用调度；DuFlex 交互定制框架；AgentBus 共享内存多智能体协调；LES 2.0 专家调度加速。在 Omni-StreamingEval（76.6）、FDB v1.5（86.4）、FDB v3（60.0）等基准上达到百亿参数以下全模态模型 SOTA，超越 Doubao-Seed-Realtime-1.0、GPT-Live-1 与 Gemini 4 Live。

---
## 7. [KeygraphHQ/shannon](https://github.com/KeygraphHQ/shannon)
- **语言**: TypeScript
- **Stars**: 56,493
- **简介**: Shannon is an AI pentester for web applications and APIs. It analyzes your source code, identifies attack vectors, and executes real exploits to prove vulnerabilities before they reach production.

### AI 总结
**简介**: Shannon 是 Keygraph 开发的开源自主 AI 渗透测试工具，面向 Web 应用及其 API，通过源码分析结合真实漏洞利用来验证安全风险。

**核心功能**:
- 分析应用源码，识别潜在攻击向量与攻击路径
- 通过浏览器自动化和命令行工具对运行中的应用执行真实漏洞利用
- 仅将具备可用 PoC 的漏洞纳入最终报告（"No exploit, no report"）
- 支持通过 `npx @keygraph/shannon@latest` 交互式启动器快速运行首次渗透测试
- 提供 GitHub Actions 等 CI/CD 集成，支持扫描 Git worktree 与调整慢速模型端点扫描参数

**技术亮点**: 基于 TypeScript 实现；采用源码分析与动态利用相结合的架构；支持自带密钥（BYOK）及多种 AI 提供商，可本地或自托管模型运行；输出支持 SARIF；附带 `llms.txt` 便于 AI agent 快速理解仓库结构。

---
## 8. [soxoj/maigret](https://github.com/soxoj/maigret)
- **语言**: Python
- **Stars**: 43,805
- **简介**: 🕵️‍♂️ Collect a dossier on a person by username from 30K websites

### AI 总结
**简介**: Maigret 是一个开源 OSINT 工具，仅凭用户名即可在 3 万个网站上搜集目标人物的账号与公开信息，无需 API 密钥。

**核心功能**:
- 按用户名在大量网站批量检测账号是否存在
- 抓取并汇总各站点网页上的可用个人信息，形成人物档案
- 无需任何 API 密钥即可运行
- 提供 AI 画像分析（演示功能）

**技术亮点**: 使用 Python 开发（要求 Python 3.10+），提供完整文档（Read the Docs）与多语言 README，支持代理配置以应对反爬与跨区域检索。

---
## 9. [google/osv-scanner](https://github.com/google/osv-scanner)
- **语言**: Go
- **Stars**: 12,660
- **简介**: Vulnerability scanner written in Go which uses the data provided by https://osv.dev

### AI 总结
**简介**: OSV-Scanner 是一个用 Go 编写的开源漏洞扫描工具，基于 [OSV.dev](https://osv.dev) 数据库，用于检测项目依赖中已知的安全漏洞。

**核心功能**:
- **多语言与包管理器支持**：覆盖 C/C++、Dart、Elixir、Go、Java、JavaScript、PHP、Python、R、Ruby、Rust 等语言，以及 npm、pip、yarn、maven、go modules、cargo、gem、composer、nuget 等包管理器。
- **源码目录扫描**：递归扫描指定目录中的 `package.json`、`go.mod`、`pom.xml` 等受支持的依赖文件，并输出发现的漏洞。
- **操作系统与容器扫描**：检测 Linux 系统包漏洞，并扫描容器镜像的基础镜像及所含软件包。
- **引导式修复建议**：根据依赖深度、最低严重级别、修复策略和投资回报等标准，给出包版本升级建议。
- **调用分析**：可选启用调用分析，判断漏洞函数是否实际被项目使用，以减少误报。

**技术亮点**:
- 底层使用可扩展的 [OSV-Scalibr](https://github.com/google/osv-scalibr) 库。
- 作为 OSV.dev 数据库的官方前端，数据来源开放权威（如 GitHub Security Advisories、RustSec、Ubuntu 安全公告等）。
- 采用机器可读的 OSV 格式精确映射受影响版本，提供准确且可操作的漏洞通知。
- 支持 11+ 语言生态和 19+ 锁文件类型，并支持 vendored C/C++ 代码检测。
- 当前为 V2 beta 版本，支持通过预编译二进制或 `go install` 安装（禁用 cgo）。

---
## 10. [LadybirdBrowser/ladybird](https://github.com/LadybirdBrowser/ladybird)
- **语言**: Rust
- **Stars**: 73,640
- **简介**: Truly independent web browser

### AI 总结
**简介**: Ladybird 是一个真正独立的 Web 浏览器，基于 Web 标准从零构建全新引擎，目前处于 alpha 阶段。

**核心功能**:
- 采用多进程架构：主 UI 进程、WebContent 渲染进程，以及网络、图像解码、合成、媒体等辅助进程
- 不同站点的文档在各自独立的沙箱渲染进程中运行，提升安全性
- 图像解码与网络连接按站点隔离在进程外执行，抵御恶意内容
- 支持 Linux、macOS、Windows 及其他 \*Nix 系统
- 内置损坏站点报告与崩溃报告机制

**技术亮点**: 引擎组件继承自 SerenityOS，包括 LibWeb（渲染引擎）、LibJS（JavaScript 引擎）、LibWasm（WebAssembly）、LibCrypto/LibTLS（加密与 TLS）、LibHTTP（HTTP/1.1 客户端）、LibGfx（2D 图形与图像解码）、LibUnicode、LibMedia、LibCore、LibIPC 等；采用 2-clause BSD 许可证。

---

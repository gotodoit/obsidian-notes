---
tags:
  - github-trending
  - daily
date: 2026-12-10
created: 2026-12-10T01:55:42.217Z
---

# 2026-12-10 GitHub Trending Top 10

## 1. [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude)
- **语言**: Rust
- **Stars**: 14,900
- **简介**: Open source inference engine that spreads models across your GPU, RAM, and SSD so they run on everyday Macs and PCs. Works on Apple Silicon, NVIDIA, AMD, Intel, or just a CPU.

### AI 总结
**简介**: Magnitude 是一个用 Rust 编写的开源推理引擎，可将模型分散到 GPU、内存和 SSD 上，让普通 Mac 和 PC 也能运行强大的开放模型。

**核心功能**:
- 跨 GPU、RAM、SSD 分层加载模型，突破本地显存限制
- 针对具体芯片自动编译优化内核，开箱即用无需手动调参
- 一键连接 Pi、OpenCode、Hermes、Codex 等现有 Agent 工具
- 面向并发 Agent 设计，支持弹性 KV 内存与共享前缀缓存
- 免费、私有、开源（Apache 2.0），数据不离开本机

**技术亮点**: 针对超稀疏 MoE 模型，将共享层与高频专家放入 GPU 显存、次高频专家放入系统内存、其余放入 NVMe SSD，并在每个 token 生成时预测并预取所需专家；兼容 Apple Silicon、NVIDIA、AMD、Intel 及纯 CPU；提供 macOS/Windows/Linux 安装包及 CLI、Docker 部署方式。

---
## 2. [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)
- **语言**: Python
- **Stars**: 9,995
- **简介**: Autonomous Hacking Agent for Red Team

### AI 总结
**简介**: Decepticon 是一个面向红队场景的开源自主黑客智能体（Autonomous Hacking Agent），以 Python 编写，通过命令行交互驱动多种安全工具完成攻击任务。

**核心功能**:
- 自主执行红队任务，由智能体在终端 CLI 中规划并调用工具
- 集成终端、浏览器、Ghidra（逆向工程）、BloodHound（域渗透分析）等工具于统一工作区
- 提供自托管 Web 工作区（Docker 镜像），可在浏览器中实时观察智能体操作
- 按需启动专项工作负载（如 BloodHound CE、Sliver C2、REA/Ghidra）
- 交互式 CLI 支持命令补全、模型切换与会话状态查看

**技术亮点**:
- 基于 Docker Compose 一键部署，核心栈包含 LiteLLM、PostgreSQL、Neo4j、Skillogy、LangGraph 及沙箱环境
- 跨平台支持 macOS（Apple Silicon/Intel）、Linux（amd64/arm64）、Windows（PowerShell 原生或 WSL2）
- 项目正在向 Rust 迁移，并计划推出 Windows/Linux/macOS 桌面应用
- 采用 Apache 2.0 许可证

---
## 3. [unslothai/unsloth](https://github.com/unslothai/unsloth)
- **语言**: Python
- **Stars**: 82,893
- **简介**: Local UI to run and train LLMs and diffusion models. Supports GGUF, MLX, Qwen4, DeepSeek-V4.1, MiniMax-H3, Gemma 4, FLUX and more.

### AI 总结
**简介**: Unsloth 是一款桌面应用，让用户在本地运行和训练大语言模型及扩散模型，支持 Windows、macOS 和 Linux。

**核心功能**:
- 本地运行与训练多种模型，包括 GGUF、MLX、Qwen4、DeepSeek-V4、Gemma 4、FLUX、MiniMax-H3 等
- 支持 Agent 与工具调用（Claude Code、Codex、MCP），具备浏览器/计算机操作、文件编辑、表单填写、PDF 读取能力
- 提供沙箱隔离、私有联网搜索、深度研究、自动上下文压缩（rolling context）与 RAG
- 支持图像与视频扩散模型及多模态模型的运行与训练
- 可通过局域网或 Cloudflare 安全远程访问本地模型，并提供 OpenAI 兼容 API
- 提供微调与部署能力

**技术亮点**:
- 跨平台桌面原生应用，支持多 GPU、NVIDIA/AMD/Intel GPU、CPU 及 Vulkan 后端
- 支持 NVFP4、FP8 等量化格式
- 多种安装方式：安装脚本（macOS/Linux/WSL/Windows）、Docker、Homebrew、Winget

---
## 4. [hindsightai/hindsight](https://github.com/hindsightai/hindsight)
- **语言**: Python
- **Stars**: 68,406
- **简介**: Hindsight: Agent Memory That Learns

### AI 总结
**简介**: Hindsight 是一个让 AI Agent 能够随时间学习、而非仅仅回忆对话历史的智能体记忆系统，基于 Python 开发，采用 MIT 许可证。

**核心功能**:
- **记忆类型与三大操作**：支持多种记忆类型，提供 retain（保留）、recall（召回）、reflect（反思）三项核心操作
- **观察与心智模型**：通过 observations（观察）、mental models & pages（心智模型与页面）、decision models（决策模型）构建结构化记忆
- **记忆库（Banks）**：以记忆库为单位组织和管理 Agent 的长期记忆
- **多种接入方式**：提供 LLM Wrapper（两行代码接入）、各类集成、编码 Agent 支持以及 MCP Server
- **灵活部署**：支持 Docker 服务端部署、多平台客户端以及无需服务端的 Python 嵌入式模式

**技术亮点**:
- 在 LongMemEval 长期记忆基准测试上达到 state-of-the-art 性能，结果由弗吉尼亚理工 Sanghani 人工智能与数据分析中心及《华盛顿邮报》独立复现
- 声称克服了 RAG 和知识图谱等替代方案的不足
- 已在财富 500 强企业和多家 AI 初创公司中投入生产使用
- 提供持续更新的在线基准测试（含准确率、延迟与成本）及配套论文（arXiv）

---
## 5. [ruvnet/ruflo](https://github.com/ruvnet/ruflo)
- **语言**: TypeScript
- **Stars**: 83,822
- **简介**: 🌊 The original agent harness. Deploy intelligent multi-player swarms, coordinate autonomous workflows, and build conversational AI systems. Features adaptive memory, self-learning intelligence, federation, vector RAG integration, and native Claude Code / Codex / Hermes and many more Integrated

### AI 总结
**简介**: Ruflo 是一个面向 Claude Code 和 Codex 的智能体元框架（agent meta-harness），用于部署多智能体集群、协调自主工作流并构建对话式 AI 系统。

**核心功能**:
- 多玩家智能体集群（multi-player swarms）部署与自主工作流协调
- 自适应记忆与自学习智能能力
- 联邦机制（federation）与向量 RAG 集成
- 原生集成 Claude Code、Codex、Hermes 等多种 MCP 客户端
- 一条命令 `npx ruflo@latest init` 即可为项目注入智能体、钩子、记忆和 MCP 服务器

**技术亮点**: 基于 TypeScript 开发；以 MCP 协议作为集成核心，可对接 Claude、ChatGPT 等客户端；配套 ruOS 桌面环境与 ruPro 工作区（含项目智能体、多提供方终端、证据审查与业务仪表盘）；通过 npm 分发，遵循 MIT 许可证。

---
## 6. [mksglu/context-mode](https://github.com/mksglu/context-mode)
- **语言**: JavaScript
- **Stars**: 35,418
- **简介**: Free, local plugin that keeps tool output out of your coding agent's context window. Sandbox and SQLite FTS5 search, 99% fewer bytes in context. Works with Claude Code, Codex, Pi, OMP, OpenCode, Gemini CLI, Copilot CLI and 4 more agents. Zero telemetry.

### AI 总结
**简介**: Context Mode 是一个免费、本地运行的插件，通过沙箱和 SQLite FTS5 索引将工具输出移出编码代理的上下文窗口，可减少约 99% 的上下文字节占用。

**核心功能**:
- 将文件读取、命令执行、网页抓取等工具输出保存在本地 SQLite 索引中，仅向代理返回其所需的部分内容
- 支持 Code Mode：代理编写短脚本处理数据，只有脚本输出进入上下文窗口
- 适配 Claude Code、Codex、Pi、OMP、OpenCode、Gemini CLI、Copilot CLI 等 11 种编码代理，提供 9 个 MCP 工具

**技术亮点**: 基于 JavaScript 实现；使用本地沙箱执行任务，并通过 SQLite FTS5 全文搜索检索输出；数据全部存储于 `~/.context-mode`（每个项目一个 `context.db`），零遥测、安装后可离线使用；基准测试显示，在 36 条原始输出 ≥10 KB 的样本中，中位回复体积缩减 99.4%。源码开放（ELv2 许可），另有独立的托管服务 Context Mode Gateway（含 Recall 与 Memory 功能）。

---
## 7. [PurpleDoubleD/locally-uncensored](https://github.com/PurpleDoubleD/locally-uncensored)
- **语言**: TypeScript
- **Stars**: 6,388
- **简介**: The all-in-one local AI studio for your desktop: chat, image and video generation and a coding agent in one free, open source app. Windows and Linux. No Docker, no terminal, no cloud required.

### AI 总结
**简介**: Locally Uncensored 是一款面向桌面的本地 AI 一体化工作室，将聊天、图像/视频生成与编程智能体整合进一个免费开源应用，无需 Docker、终端或云端即可使用。

**核心功能**:
- **本地聊天**：在用户自己的机器上运行对话模型，大多数 8GB 内存的 PC 即可使用。
- **图像与视频生成**：同一窗口内完成图像和视频创作，图像生成建议 6–8GB 显存，较大视频模型需 12GB 以上。
- **编程智能体**：先展示 diff 再应用改动，支持 Agent 模式自动完成多步任务。
- **多平台分发**：提供 Windows 10/11、Linux（AppImage/deb/rpm）、macOS（Apple Silicon 测试版）及 Android 安装包。
- **可选云端扩展**：GPU 不足时可通过 LU Cloud 在托管 GPU 上运行大模型，本地模式始终免费。

**技术亮点**: 基于 TypeScript 开发，采用桌面应用架构（提供 NSIS/MSI/AppImage/deb/rpm/dmg/apk 等多格式安装包），开源协议为 AGPL-3.0；集成 CodeQL 与 OpenSSF Scorecard 等安全质量保障。

---
## 8. [langbot-app/LangBot](https://github.com/langbot-app/LangBot)
- **语言**: Python
- **Stars**: 20,664
- **简介**: Production-grade platform for building agentic IM bots - 生产级多平台智能机器人开发平台/ Agent、知识库编排、插件系统 / Bots for Discord / Slack / LINE / Telegram / WeChat(企业微信, 企微智能机器人, 公众号) / 飞书 / 钉钉 / QQ / Matrix e.g. Integrated with ChatGPT(GPT), DeepSeek, Dify, n8n, Langflow, Coze, Claude, Gemini, GLM, Ollama, SiliconFlow, Kimi, openclaw / hermes agent, deerflow

### AI 总结
**简介**: LangBot 是一个开源的生产级多平台智能 IM 机器人开发平台，用于快速构建、调试并将 AI 机器人部署到各类即时通讯平台。

**核心功能**:
- **AI 对话与 Agent**：支持多轮对话、工具调用、多模态、流式输出，内置 RAG 知识库，深度集成 Dify、Coze、n8n、Langflow、Deerflow 等。
- **可视化工作流（Beta）**：在画布上编排固定步骤，支持消息、命令、定时、平台事件、Webhook 触发，可调用模型、Agent 或 API，并支持一句话生成工作流。
- **全平台 IM 支持**：一套代码覆盖 Discord、Telegram、Slack、LINE、QQ、微信、企业微信、飞书、钉钉、KOOK、Matrix。
- **生产级能力**：访问控制、限流、敏感词过滤、全面监控与异常处理。
- **插件生态**：数百个插件、事件驱动架构、组件扩展，支持 MCP 协议。
- **Web 管理面板**：浏览器内完成配置、管理与监控，无需编辑 YAML。
- **多流水线架构**：针对不同场景配置不同机器人，并配套监控与异常处理。

**技术亮点**: 基于 Python（3.11~3.14）开发，采用事件驱动与多流水线架构，集成 MCP 协议；提供 LangBot Cloud 零部署方案与一行命令自托管安装，配套插件市场、云服务及完整文档与 API。

---
## 9. [ethanplusai/sellbird](https://github.com/ethanplusai/sellbird)
- **语言**: Python
- **Stars**: 9,839
- **简介**: Sellbird (formerly Harvey): the open-source outreach platform that runs on your Claude or ChatGPT plan. Finds companies and decision makers, verifies emails, writes personal cold email, sends it and handles the replies.

### AI 总结
**简介**: Sellbird（原 Harvey）是一个运行在用户自有 Claude 或 ChatGPT 订阅计划上的开源外呼（outreach）平台，用 Python 编写，覆盖从寻找客户到处理回复的完整冷邮件流程。

**核心功能**:
- 自动寻找需要你所售产品的公司及其决策人
- 验证目标联系人的邮箱地址
- 为每位联系人撰写个性化冷邮件并发送
- 自动处理邮件回复
- 默认在用户批准前不发送任何内容，保障可控性
- 可接入 Claude Code、Claude 桌面端和 Codex，通过对话查询"有什么需要我处理"及活动进展

**技术亮点**:
- 采用 Python 3.11+，遵循 AGPL-3.0 开源协议
- 本地运行，数据与流程由用户掌控
- 智能体使用独立受限密钥，不暴露主面板 token，并记录每次调用
- 提供 Today、Outbound、Inbound、People、Calendar、Numbers 等模块化界面，适配手机与智能体侧边栏

---
## 10. [rancher/rancher](https://github.com/rancher/rancher)
- **语言**: Go
- **Stars**: 26,383
- **简介**: Complete container management platform

### AI 总结
**简介**: Rancher 是一个面向生产环境容器部署的开源容器管理平台，由 SUSE 维护，使用 Go 语言开发。

**核心功能**:
- 统一管理 Kubernetes 集群，支持在任何环境中运行 K8s
- 满足企业 IT 运维要求，赋能 DevOps 团队协作
- 提供快速部署方式（单条 Docker 命令即可启动，暴露 80/443 端口）
- 支持安装、升级与多版本维护（当前稳定版 v2.16.0）
- 提供论坛、Slack、Issue 跟踪及安全漏洞上报渠道

**技术亮点**:
- 基于 Go 语言构建，采用 meta-repo 形式打包并集成多个 Rancher 子项目（依赖见 go.mod）
- 以特权容器方式运行，内置 Web 管理界面（默认 https://localhost）
- 采用 Apache License 2.0 开源协议
- 提供 AWS Marketplace 集成（SUSE Rancher for EKS）

---

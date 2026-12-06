---
tags:
  - github-trending
  - daily
date: 2026-12-06
created: 2026-12-06T01:55:41.860Z
---

# 2026-12-06 GitHub Trending Top 10

## 1. [Infisical/infisical](https://github.com/Infisical/infisical)
- **语言**: TypeScript
- **Stars**: 31,991
- **简介**: Infisical is the open-source platform for securing secrets, certificates, access, and AI Agents.

### AI 总结
**简介**: Infisical 是一个开源安全基础设施平台，用于统一管理密钥、证书、特权访问和 AI Agent 访问，基于 TypeScript 构建，采用 MIT 许可证。

**核心功能**:
- **密钥管理**：通过仪表盘跨项目和环境集中管理应用密钥与配置，支持版本控制、时间点恢复和防泄漏。
- **密钥同步**：将密钥同步至 GitHub、Vercel、AWS Secrets Manager 等平台，并集成 Terraform、Ansible 等工具。
- **密钥轮换与动态密钥**：支持 PostgreSQL、MySQL、AWS IAM 等服务的定期轮换，并按需生成临时动态密钥。
- **密钥分享**：通过可设置过期时间或查看次数的链接安全分享密钥。
- **Kubernetes 集成**：通过 Infisical Kubernetes Operator 向工作负载下发密钥并自动重载部署。
- **无代码注入**：借助 Infisical Agent 在不修改代码逻辑的情况下向应用注入密钥。
- **Honey Tokens**：在真实密钥旁放置诱饵凭证，一旦被使用即触发告警。
- **密钥扫描**：发现代码中已提交的密钥，并阻止新增密钥的提交。

**技术亮点**: 基于 TypeScript 开发；提供云托管（Infisical Cloud）与自托管两种部署方式；采用 MIT 开源许可，拥有活跃的社区论坛与文档体系。

---
## 2. [jundot/omlx](https://github.com/jundot/omlx)
- **语言**: Python
- **Stars**: 24,497
- **简介**: LLM inference server with continuous batching & SSD caching for Apple Silicon — managed from the macOS menu bar

### AI 总结
**简介**: oMLX 是一款专为 Apple Silicon 优化的 LLM 推理服务器，支持连续批处理与分层 KV 缓存，并可通过 macOS 菜单栏直接管理。

**核心功能**:
- 连续批处理（Continuous Batching）与分层 KV 缓存：热内存层 + 冷 SSD 层持久化缓存，对话上下文变更时历史缓存仍可复用
- macOS 菜单栏管理与图形化仪表盘，提供欢迎向导（模型目录、启动服务、下载首个模型）
- 多种安装方式：官方 DMG 应用（含自动更新）、Homebrew、源码编译
- 内置轻量 CLI shim（`~/.omlx/bin/omlx`），支持终端命令与 Apple Shortcuts 控制
- 可选 MCP（Model Context Protocol）支持
- 支持 OpenClaw、OpenCode、Codex、Copilot 等多种工具集成

**技术亮点**:
- 平台限定 Apple Silicon（M1–M5），要求 macOS 15.0+，Python 3.11–3.13
- 原生自定义 Metal 内核：GLM-5.2、MiniMax M3、Qwen3.5 等模型依赖内核加速，GLM-5.2 融合 DSA prefill 在 M3 Ultra 上实测约 30 倍提速（845 vs ~29 tok/s），缺失内核时会回退到较慢且更耗内存的通用路径
- 构建内核需完整 Xcode 与 Metal 工具链，官方 DMG 已预编译内核
- 采用 Apache 2.0 许可证

---
## 3. [unslothai/unsloth](https://github.com/unslothai/unsloth)
- **语言**: Python
- **Stars**: 81,240
- **简介**: Local UI to run and train LLMs and diffusion models. Supports GGUF, MLX, Qwen4, DeepSeek-V4.1, MiniMax-H3, Gemma 4, FLUX and more.

### AI 总结
**简介**: Unsloth 是一款可在本地运行和训练大语言模型与扩散模型的桌面应用，支持 Windows、macOS 和 Linux。

**核心功能**:
- 本地运行与训练 LLM、MLX、GGUF、扩散、嵌入、音频等模型，覆盖 Qwen4、DeepSeek-V4、Gemma 4、FLUX、MiniMax-H3 等
- Agent 与工具集成：支持 Claude Code、Codex、MCP，具备工具调用与代码执行能力
- 浏览器与计算机操作：本地模型可编辑桌面、修改文件与网页、填写表单、读取 PDF
- 搜索与 RAG：提供隐私保护的无限网络搜索、深度研究、滚动上下文窗口与 RAG
- 图像与视频：运行和训练图像、视频扩散及多模态模型
- 远程与局域网访问：支持局域网访问及基于 Cloudflare HTTPS 的安全远程访问
- 提供 OpenAI 兼容 API，可对接 ChatGPT/Codex、Claude 及云服务商
- 支持微调与部署

**技术亮点**: 支持多 GPU、NVIDIA/AMD/Intel GPU、CPU 及 Vulkan 后端；提供 Windows、macOS、Linux（deb/AppImage）原生安装包，并支持 Docker、Homebrew、Winget 及脚本安装；具备沙箱机制以限制模型命令的文件访问权限。

---
## 4. [mattpocock/skills](https://github.com/mattpocock/skills)
- **语言**: Shell
- **Stars**: 340,531
- **简介**: Skills for Real Engineers. Straight from my .agents directory.

### AI 总结
**简介**: mattpocock/skills 是开发者 Matt Pocock 从自己日常使用的 `.agents` 目录中提炼出的一套面向真实工程实践的 AI Agent 技能集合，强调小巧、可组合、可自由改造，而非"氛围编程"。

**核心功能**:
- **对齐与需求澄清**：提供 `/grill-me` 和 `/grill-with-docs` 等最受欢迎的技能，通过让 Agent 主动向开发者提出详细问题，弥合人与 Agent 之间的沟通鸿沟，在动手前达成一致
- **多 Agent 一键安装**：支持 Claude Code、Codex、GitHub Copilot（CLI 与 VS Code）、Gemini CLI 以及其他任意 Agent（cursor、opencode、devin、windsurf、amp、pi 等），30 秒即可完成配置
- **仓库级初始化**：通过 `/setup-matt-pocock-skills` 为每个仓库配置 issue 跟踪器（GitHub、GitLab、本地文件等）、triage 标签以及文档存放位置
- **技能分类管理**：技能按 `engineering`（工程）与 `productivity`（效率）等目录组织，便于按需安装与更新

**技术亮点**: 项目以 Shell 为主，采用插件化与 marketplace 机制（如 `claude plugin`、`codex plugin`、`copilot plugin`），部分 Agent 支持自动更新，其余可通过 `npx skills@latest` 手动更新；设计理念上刻意保持技能轻量、易适配、可组合，兼容任意模型，避免像 GSD、BMAD、Spec-Kit 那样接管整个流程而剥夺开发者的控制权。

---
## 5. [bitcoin/bitcoin](https://github.com/bitcoin/bitcoin)
- **语言**: C++
- **Stars**: 91,323
- **简介**: Bitcoin Core integration/staging tree

### AI 总结
**简介**: Bitcoin Core 是比特币网络的官方核心客户端，负责连接 P2P 网络、下载并完整验证区块与交易，同时提供可选的钱包和图形界面。

**核心功能**:
- 连接比特币点对点网络，下载并完整验证区块和交易
- 内置钱包功能（可选构建）
- 提供图形用户界面（可选构建）
- 支持自动化测试（单元测试 + Python 编写的回归/集成测试）
- 通过 Transifex 管理多语言翻译

**技术亮点**:
- 使用 C++ 开发，采用 MIT 许可证
- `master` 分支持续构建和测试，但稳定性不作保证；官方稳定版本通过 release 分支打标签发布
- CI 系统确保每个 PR 在 Windows、Linux、macOS 上均通过测试
- GUI 开发独立在 bitcoin-core/gui 仓库进行（monotree 结构）
- 强调代码审查与测试为开发瓶颈，属于安全关键型项目，鼓励社区参与测试他人 PR

---
## 6. [Niko1221/Strata](https://github.com/Niko1221/Strata)
- **语言**: C++
- **Stars**: 52,050
- **简介**: Big AI models on any consumer hardware: one-click install for Windows / Linux / Mac. Strata inference engine supports all Intel, AMD, Nvidia and Apple hardware.

### AI 总结
**简介**: Strata 是一个开源 C++ 推理引擎，让用户能在 Windows / Linux / Mac 的普通消费级硬件上本地运行大型 AI 模型，支持聊天、编程和图像处理。

**核心功能**:
- 一键安装在 Windows / Linux / Mac 上，无需账号即可使用
- 兼容 Intel、AMD、Nvidia 及 Apple 全系硬件
- 提供多种量化模型包（如 Qwen4-35B-A3B、Qwen3.8-Flash-Next、腾讯 Hy4-Flash、Inkling 2 Mini 等），按显存/内存分级适配（如 12/24/32 GiB 显卡、6 GiB 显卡起步）
- 可与桌面端或常用编程工具集成，支持本地化隐私工作流

**技术亮点**:
- 自研 Strata 推理引擎，C++ 实现
- 与 ISTA-DASLab、Unsloth、Gyro 等量化方案合作，提供 GGUF 量化包（Q4_K_XL、IQ3_XXS、SQ 系列等）
- 采用分级打包策略，同一模型按硬件配置提供 Compact / Balanced / Ultra 等多种规格，兼顾低显存启动与高内存加速
- MIT 开源许可，模型资源托管于 Hugging Face

---
## 7. [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp)
- **语言**: C++
- **Stars**: 137,654
- **简介**: LLM inference in C/C++

### AI 总结
**简介**: llama.cpp 是一个用 C/C++ 实现的 LLM（及多模态模型）推理框架，基于 ggml 库构建，旨在以极简配置在多种硬件上实现高性能推理。

**核心功能**:
- 支持本地与云端多硬件环境下的 LLM/MLLM 推理
- 提供 `llama cli` 命令行工具，可直接从 Hugging Face 下载并运行模型
- 提供 `llama serve`，启动 OpenAI 兼容的 API 服务，并内置 Llama Chat 聊天应用
- 支持多模态（VLM）、文本转语音（TTS）模型及 GBNF 语法约束
- 提供多种安装方式：一键脚本（curl/PowerShell）、Docker、预编译二进制、源码构建

**技术亮点**:
- 基于 ggml 张量库，纯 C/C++ 实现，追求最小依赖与高性能
- 支持多 GPU 部署、Android 构建及性能调优
- 采用 MIT 开源协议，拥有活跃的维护者社区与持续发布（含 nightly 版本）

---
## 8. [cursor/plugins](https://github.com/cursor/plugins)
- **语言**: TypeScript
- **Stars**: 21,907
- **简介**: Cursor plugin specification and official plugins

### AI 总结
**简介**: Cursor 官方插件仓库，收录面向主流开发工具、框架和 SaaS 产品的插件，每个插件以独立目录形式存在并配有 `.cursor-plugin/plugin.json` 清单文件。

**核心功能**:
- **开发工具类插件**: 覆盖教学辅助（Teaching）、持续学习记忆更新（Continual Learning）、团队协作流程（Cursor Team Kit）、深度安全与代码质量审查（Thermos）、插件脚手架（Create Plugin）、迭代式 AI 循环（Ralph Loop）、仓库兼容性扫描（Agent Compatibility）、CLI 设计规范（CLI for Agents）、PR 差异画布（PR Review Canvas）、文档画布（Docs Canvas）、TypeScript SDK（Cursor SDK）、Origin API 技能（Origin Apps）、并行云代理任务编排（Orchestrate）、严格代理工作流（pstack / dyl-stack）、强模型决策咨询（Advisor）以及 Grok 语音集成（Grok Voice）等
- **生产力类插件**: 集成 Gmail、Google Drive、Google Calendar、Google Docs、Google Sheets、Google Slides，支持邮件、文件、日程和文档的搜索与编辑
- **集成类插件**: 对接 Google Ads、Google Analytics、Google Search Console、Gong、Salesforce 等第三方服务，支持数据查询与配置管理

**技术亮点**: 采用 TypeScript 开发；插件以独立目录 + 统一 manifest 清单的模块化架构组织，便于单独维护与分发；涵盖多代理编排、并行子代理、结构化交接等先进代理工作流模式。

---
## 9. [thesysdev/openui](https://github.com/thesysdev/openui)
- **语言**: TypeScript
- **Stars**: 18,256
- **简介**: The Open Standard for Generative UI

### AI 总结
**简介**: OpenUI 是一个全栈、框架无关的生成式 UI（Generative UI）框架，围绕紧凑的流式语言 OpenUI Lang 构建，让模型输出直接渲染为结构化界面。

**核心功能**:
- **OpenUI Lang**：专为流式输出设计的紧凑语言，用于模型生成结构化 UI，比 JSON 节省最多 67% 的 token。
- **内置组件库**：提供图表、表单、表格、布局等现成组件，可直接使用或扩展。
- **提示词生成**：根据允许使用的组件库自动生成模型指令（System Prompt）。
- **流式渲染器**：在 React、Vue、Svelte、Angular 中随 token 到达逐步解析并渲染 UI。
- **聊天与应用界面**：同一套基础可支撑助手、Copilot 及更广泛的交互式产品流程。
- **快速脚手架**：通过 `npx @openuidev/cli@latest create` 一键生成端到端示例应用。

**技术亮点**:
- 采用框架无关的核心（`@openuidev/lang-core`），负责解析、提示词生成与运行时求值，不依赖任何前端框架。
- 为 React、Vue、Svelte、Angular 提供一方运行时，React 额外内置组件库与开箱即用的聊天界面。
- 以 TypeScript 编写，遵循 MIT 协议，工作流为「组件库 → 系统提示词 → LLM → OpenUI Lang 流 → 渲染器 → 实时 UI」。

---
## 10. [Alishahryar1/free-claude-code](https://github.com/Alishahryar1/free-claude-code)
- **语言**: Python
- **Stars**: 77,320
- **简介**: Use Claude Code, Codex, Antigravity, VSCode, Pi, and OpenCode (and 6 other harnesses) for free (1.3B+ free tokens) from your terminal, app, IDE, or phone, and now from the browser with native browser sessions (multi-harness + multi-model) like OpenClaw (voice supported + ToS friendly)

### AI 总结
**简介**: 一个独立的开源工具，将 Claude Code、Codex 等 12 种 AI 编程客户端统一路由到 61 家模型提供商，让用户通过终端、IDE、手机或浏览器免费使用（每月 130 亿+ 免费 token）。

**核心功能**:
- **多客户端支持**：兼容 Claude Code、Codex、Pi、OpenCode、Cline、Aider、VS Code Chat 等 12 种 harness，并保留原生流式输出、工具调用和交错思考能力
- **多提供商路由**：支持 61 家提供商（免费、付费、订阅及本地模型），可自由组合 harness 与模型，Claude Code 的 Fable/Opus/Sonnet/Haiku 均可映射到其他模型
- **四种 API 协议**：对外提供 Anthropic Messages、OpenAI Chat Completions、OpenAI Responses、Gemini generateContent 接口
- **全平台接入**：支持终端、桌面应用（Codex App、Claude Desktop、DeepSeek Desktop）、VS Code/JetBrains 插件、手机（Discord、Telegram，支持本地 Whisper 语音转写）及浏览器原生会话
- **成本优化**：借助 RTK 与 Headroom 可降低最多 90% 的 token 消耗
- **高可靠性**：自动重试、可配置限流与并发控制、模型/提供商自动降级、多 API Key 自动切换

**技术亮点**: 基于 Python 3.14 开发，使用 uv 管理依赖，Pytest 做测试，Pyrefly 做类型检查，Ruff 做格式化，Loguru 记录日志；采用 AGPL v3 开源协议，并声明遵循各提供商服务条款、一旦某集成不再被允许即会移除。

---

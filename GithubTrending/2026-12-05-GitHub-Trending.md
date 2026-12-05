---
tags:
  - github-trending
  - daily
date: 2026-12-05
created: 2026-12-05T01:55:42.054Z
---

# 2026-12-05 GitHub Trending Top 10

## 1. [mattpocock/skills](https://github.com/mattpocock/skills)
- **语言**: Shell
- **Stars**: 339,576
- **简介**: Skills for Real Engineers. Straight from my .agents directory.

### AI 总结
**简介**: mattpocock/skills 是开发者 Matt Pocock 从自己 `.agents` 目录中整理出的一套面向真实工程实践的 AI Agent 技能集合，强调小巧、可组合、可自由改造，而非"氛围编程"。

**核心功能**:
- **对齐类技能**：`/grill-me` 与 `/grill-with-docs` 通过"拷问式"提问，让 Agent 在动手前充分理解需求，解决人机沟通错位问题
- **工程与效率技能**：分为 `skills/engineering` 与 `skills/productivity` 两组，覆盖日常开发与工作流场景
- **初始化配置**：`/setup-matt-pocock-skills` 按仓库运行一次，配置 issue 跟踪器（GitHub、GitLab、本地文件等）、triage 标签及文档保存位置
- **多 Agent 安装支持**：提供 Claude Code、Codex、GitHub Copilot（CLI 与 VS Code）、Gemini CLI 及其他 Agent 的安装方式，多数支持自动更新

**技术亮点**: 以 Shell 为主实现；技能设计遵循"小而可组合"的理念，可与任意模型配合使用，不绑定特定流程框架（对比 GSD、BMAD、Spec-Kit 等"接管流程"的方案），避免因框架自身缺陷导致问题难以排查；通过 skills.sh 插件市场分发，支持插件自动更新或手动维护可编辑文件两种模式。

---
## 2. [bitcoin/bitcoin](https://github.com/bitcoin/bitcoin)
- **语言**: C++
- **Stars**: 91,041
- **简介**: Bitcoin Core integration/staging tree

### AI 总结
**简介**: Bitcoin Core 是比特币网络的官方核心客户端，用 C++ 编写，负责连接点对点网络并完整验证区块与交易，同时可选构建钱包和图形界面。

**核心功能**:
- 连接比特币 P2P 网络，下载并完整验证区块和交易
- 内置钱包功能（可选构建）
- 提供图形用户界面（GUI 独立仓库开发，可选构建）
- 支持单元测试、回归/集成测试及多平台 CI 验证

**技术亮点**: 使用 C++ 开发，采用 MIT 许可证；`master` 分支持续构建测试但不保证完全稳定，通过 release 分支打 Tag 发布官方稳定版本；测试体系包含 C++ 单元测试（`ctest`）与 Python 编写的功能测试；GUI 开发独立于 `bitcoin-core/gui` 仓库；翻译通过 Transifex 管理，不接受 GitHub PR 直接修改翻译。

---
## 3. [thesysdev/openui](https://github.com/thesysdev/openui)
- **语言**: TypeScript
- **Stars**: 17,231
- **简介**: The Open Standard for Generative UI

### AI 总结
**简介**: OpenUI 是一个全栈、框架无关的生成式 UI（Generative UI）框架，围绕紧凑的流式优先语言 OpenUI Lang 构建，让模型输出直接渲染为结构化界面。

**核心功能**:
- **OpenUI Lang**：专为流式输出设计的紧凑结构化 UI 生成语言，比 JSON 节省最多 67% 的 token
- **内置组件库**：提供图表、表单、表格、布局等开箱即用的组件，也可自行扩展
- **提示词自动生成**：根据允许使用的组件库自动生成模型指令
- **流式渲染器**：在 React、Vue、Svelte、Angular 中随 token 到达逐步解析并渲染 UI
- **聊天与应用界面**：同一套基础可用于助手、Copilot 及更广泛的交互式产品流程
- **快速脚手架**：通过 `npx @openuidev/cli@latest create` 一键生成端到端示例应用

**技术亮点**: 采用框架无关的核心（`@openuidev/lang-core`）驱动 React、Vue、Svelte、Angular 的第一方运行时；React 额外内置组件库与即用型聊天界面；整体架构为「组件库 → 系统提示词 → LLM → OpenUI Lang 流 → 渲染器 → 实时 UI」的流式管线；使用 TypeScript 编写，MIT 许可。

---
## 4. [andrewyng/openworker](https://github.com/andrewyng/openworker)
- **语言**: Python
- **Stars**: 20,429
- **简介**: 

### AI 总结
**简介**: OpenWorker 是 Andrew Ng 团队推出的 AI 桌面工作助手，同时提供 Harness SDK，让开发者构建自己的智能体桌面与 Web 应用。

**核心功能**:
- **桌面 AI 助手**：支持研究、写作、代码审查与跨工具任务执行，可连接 GitHub、Slack、邮件、日历等应用，并通过 MCP 扩展工具。
- **模型与权限可控**：支持云端模型或本地 Ollama 模型，用户可设置智能体权限并审批敏感操作。
- **Slack 任务委派**：在 Slack 中 @OpenWorker 即可让任务在本地桌面执行，结果回传至线程。
- **自动化重复工作**：支持定时生成晨间简报、周报等任务，并提供执行记录。
- **Harness SDK**：提供 TypeScript SDK（npm 包 `@openworkerai/harness-sdk`）与可嵌入的 Rust 引擎，封装智能体循环、工具调用、审批、流式输出与会话持久化。

**技术亮点**: 采用 Python 为主语言，SDK 层提供 TypeScript 与 Rust 双方案；支持 NVIDIA OpenShell 沙箱隔离命令执行；本地优先运行，模型密钥由用户自带；桌面端支持 macOS 与 Windows 自动更新。

---
## 5. [Universidade-Livre/ciencia-da-computacao](https://github.com/Universidade-Livre/ciencia-da-computacao)
- **语言**: Unknown
- **Stars**: 21,318
- **简介**: 🎓 Um caminho para a educação autodidata em Ciência da Computação!

### AI 总结
**简介**: 巴西自由大学（Universidade Brasileira Livre）推出的计算机科学自学路线图，基于在线开放课程为葡萄牙语学习者提供完整、高质量的计算机科学教育。

**核心功能**:
- 提供结构化的计算机科学课程体系，内容对标正规本科课程，涵盖计算机科学核心概念
- 课程主要选自巴西各大学和教育机构的开放内容，要求免费或可公开观看、具备教学方法、有社区质量认可
- 包含学习技巧、组织与学习方法指导，以及社区支持（Twitter、LinkedIn、Twitch 等渠道）
- 课程体系参考 SBC 2017 计算机本科培养参考标准和 UFRGS 课程指南，并借鉴巴西其他高校课程表
- 每门学科配有推荐阅读清单，强调自主学习与社区互助

**技术亮点**: 项目本身为课程资源索引类仓库，无特定技术栈；遵循 MIT 开源许可证，并采用 Awesome 列表与 OSSU（Open Source Society University）计算机科学体系作为参考标准。

---
## 6. [ravindu644/Droidspaces-OSS](https://github.com/ravindu644/Droidspaces-OSS)
- **语言**: Kotlin
- **Stars**: 3,090
- **简介**: A lightweight, LXC-like container runtime for Android and Linux. Run full Linux distributions natively with zero performance penalty

### AI 总结
**简介**: Droidspaces 是一个面向 Android 和 Linux 的轻量级类 LXC 容器运行时，可在设备原生内核上直接运行完整 Linux 发行版，无模拟、无虚拟机，性能零损耗。

**核心功能**:
- 在已 Root 的 Android 手机或 Linux PC 上以容器方式运行 Ubuntu、Debian、Fedora、Arch、Alpine、NixOS、OpenWrt 等完整发行版，各容器拥有独立 init 系统（systemd、OpenRC 等）作为 PID 1
- 开箱即用的网络方案：NAT 模式自动分配独立 IP 与联网、Gateway 模式通过 OpenWrt 等路由容器转发、macvlan 模式直接接入局域网
- 手机桌面体验：支持 Anland / Termux:X11 显示、VirGL / 高通 Turnip GPU 加速、PulseAudio 音频，随容器自动启动
- 支持容器嵌套（Docker、Podman），并可开启沙箱模式运行 rootless Docker/Podman、Flatpak、bwrap
- 可选硬件直通（GPU、USB、块设备），Android 端支持开机自启且在应用关闭或卸载后持续运行

**技术亮点**: 采用单个约 450 KB 的静态二进制完成全部核心功能，Android 应用（Kotlin 编写）驱动该二进制，无需终端即可上手；跨平台支持 Linux x86_64、aarch64、armhf、x86、riscv64；要求内核 3.10+ 并需特定内核配置，推荐 KernelSU 环境；采用 GPLv3 开源协议。

---
## 7. [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)
- **语言**: Python
- **Stars**: 7,209
- **简介**: Autonomous Hacking Agent for Red Team

### AI 总结
**简介**: Decepticon 是一个面向红队场景的自主黑客智能体（Autonomous Red Team Agent），基于 Python 开发，提供开源 CLI 与云端托管两种使用方式。

**核心功能**:
- 自主执行红队渗透任务，通过编排器按需启动专项工作负载（如 BloodHound CE、Sliver C2、REA/Ghidra 等）
- 交互式终端 CLI，支持 `/help`、`/model`、`/status`、`/plan`、`/mode red|blue` 等命令，可切换红队/蓝队模式
- 交互式安装向导（`decepticon onboard`），引导配置模型提供商、API Key 与模型档案
- 支持自托管（Docker）与云端浏览器直接使用（Decepticon Cloud）

**技术亮点**: 采用 Docker Compose 部署，核心管理平面集成 LiteLLM、PostgreSQL、Neo4j、Skillogy、LangGraph 及沙箱环境；支持 macOS（Apple Silicon/Intel）、Linux（amd64/arm64）、Windows（amd64/arm64，原生 PowerShell 或 WSL2）；开源协议为 Apache 2.0。

---
## 8. [Infisical/infisical](https://github.com/Infisical/infisical)
- **语言**: TypeScript
- **Stars**: 31,386
- **简介**: Infisical is the open-source platform for securing secrets, certificates, access, and AI Agents.

### AI 总结
**简介**: Infisical 是一个开源安全基础设施平台，用于统一管理密钥、证书、特权访问和 AI Agent 访问。

**核心功能**:
- **密钥管理**：跨项目和环境集中管理应用密钥与配置，支持版本控制、轮换和防泄漏。
- **密钥同步**：将密钥同步到 GitHub、Vercel、AWS Secrets Manager 等平台，并集成 Terraform、Ansible 等工具。
- **密钥版本与时间点恢复**：追踪每次密钥和项目状态变更，支持按需回滚。
- **密钥轮换**：为 PostgreSQL、MySQL、AWS IAM 等服务定期自动轮换密钥。
- **动态密钥**：按需为 PostgreSQL、MySQL、RabbitMQ 等服务生成临时密钥。
- **密钥分享**：通过限时或限次查看的链接安全分享密钥。
- **Kubernetes Operator**：向 Kubernetes 工作负载下发密钥并自动重载部署。
- **Infisical Agent**：无需修改代码逻辑即可向应用注入密钥。
- **Honey Tokens**：在真实密钥旁放置诱饵凭证，一旦被使用立即告警。
- **密钥扫描**：发现代码中已提交的密钥，并阻止新增密钥的提交。

**技术亮点**: 基于 TypeScript 开发，采用 MIT 许可证，支持自托管部署，提供社区论坛与云服务版本。

---
## 9. [cursor/plugins](https://github.com/cursor/plugins)
- **语言**: TypeScript
- **Stars**: 21,662
- **简介**: Cursor plugin specification and official plugins

### AI 总结
**简介**: Cursor 官方插件仓库，汇集面向主流开发工具、框架和 SaaS 产品的插件，每个插件均为根目录下的独立目录，并带有自己的 `.cursor-plugin/plugin.json` 清单。

**核心功能**:
- **开发工具类插件**: 覆盖教学辅助（Teaching）、持续学习记忆更新（Continual Learning）、团队协作工作流（Cursor Team Kit）、深度安全与代码质量审查（Thermos）、插件脚手架（Create Plugin）、迭代式 AI 循环（Ralph Loop）、仓库兼容性扫描（Agent Compatibility）、面向 Agent 的 CLI 设计（CLI for Agents）、PR 差异画布（PR Review Canvas）、文档画布（Docs Canvas）、TypeScript SDK（Cursor SDK）、Origin API 开发（Origin Apps）、并行云 Agent 编排（Orchestrate）、高质量编码工作流（pstack、dyl-stack）、决策咨询（Advisor）以及语音交互（Grok Voice）等。
- **生产力类插件**: 集成 Gmail、Google Drive、Google Calendar、Google Docs、Google Sheets、Google Slides，支持邮件管理、文件读写与共享、日程安排、文档编辑和演示文稿渲染。
- **集成类插件**: 包括 Google Ads、Google Analytics、Google Search Console、Gong、Salesforce 等，用于广告投放分析、GA4 报表、搜索表现查询、销售洞察和 CRM 数据接入。

**技术亮点**: 基于 TypeScript 开发；采用标准化插件清单机制（`.cursor-plugin/plugin.json`），每个插件独立成目录，便于分发与维护；插件生态覆盖 Agent 工作流、云并行编排、SDK 自动化及第三方 SaaS 集成。

---
## 10. [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp)
- **语言**: TypeScript
- **Stars**: 60,617
- **简介**: Chrome DevTools for coding agents

### AI 总结
**简介**: `chrome-devtools-mcp` 是一个基于 TypeScript 的 MCP 服务器与 CLI 工具，让 AI 编码助手能够控制并检查运行中的 Chrome 浏览器，实现自动化、调试与性能分析。

**核心功能**:
- 性能洞察：借助 Chrome DevTools 录制性能追踪（trace），提取可执行的性能优化建议
- 高级浏览器调试：分析网络请求、截图、查看控制台消息（含 source map 堆栈）
- 可靠自动化：基于 Puppeteer 执行浏览器操作并自动等待结果
- 双形态使用：既可作为 MCP 服务器接入 Antigravity、Claude、Cursor、Copilot 等客户端，也可通过 `chrome-devtools` CLI 在终端直接控制浏览器

**技术亮点**: 基于 MCP（Model-Context-Protocol）协议与 Puppeteer 构建；通过 npm 分发（`npx chrome-devtools-mcp@latest`）便于快速接入；可选集成 Google CrUX API 获取真实用户体验数据（可用 `--no-performance-crux` 关闭）；默认收集使用统计，支持通过 `--no-usage-statistics` 或环境变量退出；仅官方支持 Google Chrome 与 Chrome for Testing。

---

---
tags:
  - github-trending
  - daily
date: 2026-12-14
created: 2026-12-14T01:55:41.897Z
---

# 2026-12-14 GitHub Trending Top 10

## 1. [mksglu/context-mode](https://github.com/mksglu/context-mode)
- **语言**: JavaScript
- **Stars**: 39,142
- **简介**: Free, local plugin that keeps tool output out of your coding agent's context window. Sandbox and SQLite FTS5 search, 99% fewer bytes in context. Works with Claude Code, Codex, Pi, OMP, OpenCode, Gemini CLI, Copilot CLI and 4 more agents. Zero telemetry.

### AI 总结
**简介**: Context Mode 是一款免费、本地运行的编码代理插件，可将工具输出移出代理的上下文窗口，通过沙箱执行与 SQLite FTS5 全文检索，大幅压缩上下文占用，支持 11 种主流编码代理且零遥测。

**核心功能**:
- **上下文瘦身**：在本地沙箱中执行文件读取、命令运行、网页抓取等操作，完整输出保存在本地 SQLite 索引中，仅向代理返回其所需片段，基准测试中位数减少 99.4% 的输出字节
- **Code Mode**：代理编写简短脚本处理数据，只有脚本打印结果进入上下文，避免原始数据灌入
- **本地数据存储**：所有索引保存在 `~/.context-mode`，每个项目一个 `context.db`，安装后可离线使用
- **多代理兼容**：支持 Claude Code、Codex、Pi、OMP、OpenCode、Gemini CLI、Copilot CLI 等 11 种编码代理，提供 9 个 MCP 工具
- **零遥测**：所有使用数据保留在本机，无任何使用数据上报

**技术亮点**:
- 基于 JavaScript 实现，依赖本地 SQLite 与 SQLite FTS5 全文搜索
- 采用沙箱执行 + 本地索引 + 按需检索的架构，钩子、沙箱与搜索均作为本地进程运行
- 附带 Context Mode Gateway 托管服务（独立订阅），将思路从工具输出扩展到整个会话，提供 Gateway Recall（长会话可检索）与 Gateway Memory（跨会话、跨工具共享代理知识）
- 采用 ELv2 源码可用许可证，项目已获约 38K GitHub Stars、110 万 npm 下载

---
## 2. [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail)
- **语言**: JavaScript
- **Stars**: 212,059
- **简介**: Makes your AI agent think like the laziest senior dev in the room. The best code is the code you never wrote.

### AI 总结
**简介**: Ponytail 是一个基于 JavaScript 的 AI 编程助手技能，能让 AI Agent 像“最懒的资深开发者”一样思考——用最少的代码解决问题，因为最好的代码就是你从未写过的代码。

**核心功能**:
- 引导 AI Agent 以极简方式编写代码，减少冗余，追求“一行搞定”
- 兼容 20 种 AI Agent（如 Claude Code），可作为技能插件接入
- 在减少代码量的同时提升代码质量，确保高风险逻辑附带测试

**技术亮点**: 基于 JavaScript 实现，通过 npm 包 `@dietrichgebert/ponytail` 分发；官方基准测试（Claude Code、39 个任务、含真实 FastAPI + React 仓库）显示：代码量减少 53%、耗时减少 41%、成本降低 26%、Token 消耗减少 45%，同时 98% 的高风险逻辑附带测试（无 Ponytail 时为 68%）。采用 MIT 许可证。

---
## 3. [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)
- **语言**: JavaScript
- **Stars**: 87,073
- **简介**: A coding-agent skill for multi-phase security audits with independently verified, machine-readable findings

### AI 总结
**简介**: Cloudflare 开源的编码代理技能，将 AI 编码代理转化为安全审计员，对整个代码库执行多阶段安全审计并产出可机器读取、经独立复核的漏洞发现。

**核心功能**:
- 全代码库安全审计：识别安全缺陷，并给出攻击路径、影响、修复建议及第二个独立代理的复核结论
- CI 变更审查：针对每次变更，对照审计结果进行安全评审
- 威胁模型生成：为仓库起草 `THREAT-MODEL.md` 威胁模型文件
- 六阶段深度工作流：由隔离代理在沙箱中复现漏洞发现，可进一步深入
- 人工确认机制：启动代理前、向漏洞库发送包名或拉取依赖源码前均需用户确认；代码仅发送至所用模型提供方

**技术亮点**: 基于 JavaScript 实现，依赖 Node.js 18+ 与 git，无其他依赖；支持 OpenCode、Claude Code、Codex、Pi 等多种 harness 的子代理架构；在 `medium` 强度下，中型仓库完整审计约需 1–2.5 小时、成本 $17–51；官方建议重要代码运行两次以合并不同发现，该技能亦是 Cloudflare 漏洞发现平台（vulnerability harness）的雏形。

---
## 4. [twobirdsfly/Hentai-Park](https://github.com/twobirdsfly/Hentai-Park)
- **语言**: TypeScript
- **Stars**: 11,859
- **简介**: 跨平台成人内容聚合客户端：图集、视频、音声、小说与游戏资源，支持聚合搜索、排行榜、阅读播放、订阅追更、离线下载与隐私保护 | Cross-platform adult content client for images, videos, asmr, novels and game resources; unified search, rankings, reading, playback, subscriptions, offline downloads and privacy controls

### AI 总结
**简介**: HentaiPark 是一款基于 TypeScript 开发的跨平台成人内容聚合客户端，汇聚图集、视频、音声、小说与游戏资源，提供搜索、阅读播放、订阅追更、离线下载与隐私保护等一站式体验。

**核心功能**:
- **跨站检索**：按二次元/三次元与媒体类型筛选多站搜索，支持粘贴链接或番号直达作品
- **阅读与观看**：漫画滚动/翻页/双页阅读、视频选集倍速续播、小说书签标注与朗读
- **收藏与追更**：分组管理收藏、保留阅读进度、查看新章节，订阅作者、频道与关键词
- **离线与导出**：下载漫画、视频、音声、小说及游戏资源，支持 CBZ 导入导出与图集导出 PDF
- **榜单与反搜**：浏览本子、里番、JAV 榜单，支持图片反搜作品线索
- **翻译与过滤**：翻译标题、简介、标签、评论、字幕与弹幕，支持按标签屏蔽内容
- **隐私与备份**：应用锁、无痕浏览、封面模糊、防截屏，以及收藏/进度/订阅/设置的加密备份（.parkbak）
- **在线游戏**：免安装游玩网页游戏，支持全屏与虚拟按键

**技术亮点**: 采用 TypeScript 开发，覆盖 Android（7.0+）、iOS/iPadOS（15+）、Windows、Linux、Web 多端；支持第三方插件扩展与多语言国际化（含简繁中文、日、韩、英、西、俄、阿语）；备份支持密码加密与本机密钥加密，遵循 AGPL-3.0 开源许可。

---
## 5. [koala73/worldmonitor](https://github.com/koala73/worldmonitor)
- **语言**: TypeScript
- **Stars**: 94,215
- **简介**: Open-source real-time global intelligence dashboard, REST API, and MCP server — live geopolitics, conflicts, shipping chokepoints, markets, and country risk.

### AI 总结
**简介**: World Monitor 是一个开源的实时全球情报仪表盘，通过 AI 驱动的新闻聚合、地缘政治监控与基础设施追踪，提供统一的态势感知界面。

**核心功能**:
- 实时全球情报仪表盘：聚合地缘政治、冲突、航运咽喉要道、市场与国家风险等实时信息
- 多领域专题视图：提供科技、金融、大宗商品、能源及"Happy"等多个主题变体站点
- 多形态访问方式：Web 应用、REST API、MCP 服务器、终端仪表盘（`npx worldmonitor`）及桌面客户端（Windows/macOS/Linux）
- 多语言 SDK：提供 npm、PyPI、RubyGems、Go 等包管理器的 SDK 支持

**技术亮点**: 基于 TypeScript 开发，采用 AGPL v3 开源协议；提供 REST API 与 MCP 服务器接口，支持跨语言 SDK 集成，并覆盖多平台桌面分发（.exe、.AppImage、macOS 双架构）。

---
## 6. [KeygraphHQ/shannon](https://github.com/KeygraphHQ/shannon)
- **语言**: TypeScript
- **Stars**: 53,449
- **简介**: Shannon is an AI pentester for web applications and APIs. It analyzes your source code, identifies attack vectors, and executes real exploits to prove vulnerabilities before they reach production.

### AI 总结
**简介**: Shannon 是 Keygraph 开发的开源自主 AI 渗透测试工具，通过分析源代码定位攻击路径，并对 Web 应用和 API 执行真实漏洞利用以验证风险。

**核心功能**:
- 结合源代码分析与实时漏洞利用，仅报告具备可用 PoC 的漏洞（“No exploit, no report”）
- 通过浏览器自动化和命令行工具对运行中的应用及 API 发起真实攻击测试
- 提供交互式启动器（`npx @keygraph/shannon@latest`），引导完成配置与首次渗透测试
- 支持 GitHub Actions 等 CI/CD 集成，可在生产发布前拦截漏洞
- 支持扫描 Git worktree、调节慢速模型端点的扫描参数，并在扫描前检查 OpenAI 访问权限

**技术亮点**: 基于 TypeScript 开发，可在本地命令行运行；支持自带密钥（BYOK）及多种 AI 提供商，兼容本地/自托管模型；提供 `llms.txt` 便于 AI 代理快速理解仓库结构；采用开源 Agent + 商业版（Pro/Enterprise）的分层模式。

---
## 7. [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit)
- **语言**: Rust
- **Stars**: 40,226
- **简介**: Hundreds of models & providers. One command to find what runs on your hardware.

### AI 总结
**简介**: llmfit 是一款用 Rust 编写的命令行工具，可自动检测本机 CPU、内存与 GPU 配置，并推荐能在该硬件上流畅运行的开源大语言模型。

**核心功能**:
- **硬件自动检测**：识别 CPU 核心数、系统内存、独立/集成 GPU、VRAM 及统一内存架构（支持 NVIDIA CUDA、Apple Silicon、AMD ROCm、Intel OneAPI）。
- **模型兼容性评估**：根据模型参数量、上下文长度和量化格式（GGUF、AWQ、GPTQ、EXL2）估算内存占用与每秒 token 数，并从质量、速度、适配度、上下文等维度打分。
- **集群模式**：对接 Kubernetes 集群、Ray 面板或手写 `cluster.toml`，按当前空闲 GPU 对模型家族做 vLLM 可服务变体排序，展示张量/流水线并行布局占用的 GPU，并估算并发会话数。
- **基准测试与结果共享**：下载并部署模型后实测真实 tok/s，结果先本地保存并替换估算值，也可直接从 TUI 以 PR 形式回传项目，同硬件用户可直接获得实测数据。
- **多种使用界面**：提供交互式 TUI（默认）、传统 CLI、Web 仪表盘，以及 REST API（`/api/v1/system`、`/api/v1/models`）便于集成到编排与自动化流水线。
- **本地运行时集成**：支持 Ollama、llama.cpp、MLX、Docker Model Runner、LM Studio 等提供方，兼容多 GPU 与 MoE 架构。

**技术亮点**: 基于 Rust 实现，跨平台支持 macOS（Apple Silicon/Intel）、Linux（x86_64/ARM64）与 Windows（x86_64）；TUI 零依赖轻量，另有 Web 仪表盘与 REST API；采用 MIT 协议，构建产物经 SignPath 签名。

---
## 8. [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)
- **语言**: Python
- **Stars**: 271,691
- **简介**: The agent that grows with you

### AI 总结
**简介**: Hermes Agent 是 Nous Research 打造的自改进 AI 智能体，内置学习闭环，能从经验中创建并优化技能、跨会话记忆用户，可部署在 VPS、GPU 集群或无服务器环境。

**核心功能**:
- **自学习闭环**：自主创建技能并在使用中自我改进，通过 FTS5 会话搜索 + LLM 摘要实现跨会话回忆，并借助 Honcho 构建用户模型
- **多平台接入**：单网关进程统一接入 Telegram、Discord、Slack、WhatsApp、Signal 和 CLI，支持语音转写与跨平台对话连续性
- **完整终端界面**：TUI 支持多行编辑、斜杠命令补全、对话历史、中断重定向和流式工具输出
- **定时自动化**：内置 cron 调度器，可用自然语言配置日报、备份、审计等无人值守任务
- **子代理委派与并行**：可派生隔离子代理并行处理任务，并支持通过 RPC 用 Python 脚本调用工具
- **随处运行**：内置 local、Docker、SSH、Modal、Daytona、Vercel Sandbox 六种终端后端，支持无服务器休眠与按需唤醒
- **模型自由切换**：支持 Nous Portal、OpenRouter、OpenAI 及自定义端点，通过 `hermes model` 切换，无锁定
- **面向研究**：支持批量轨迹生成与压缩，用于训练下一代工具调用模型

**技术亮点**: 基于 Python 开发，采用 MIT 协议；跨平台安装（Linux/macOS/WSL2 一键脚本、Windows 原生 PowerShell 安装）；兼容 agentskills.io 开放标准；支持插件式后端扩展（如 Singularity/Apptainer），架构上兼顾本地与云端弹性部署。

---
## 9. [shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos)
- **语言**: Python
- **Stars**: 49,092
- **简介**: Kronos: A Foundation Model for the Language of Financial Markets

### AI 总结
**简介**: Kronos 是首个面向金融市场 K 线（蜡烛图）的开源基础模型，基于全球 45+ 交易所数据训练，已被 AAAI 2026 接收。

**核心功能**:
- 金融 K 线序列预测：通过 `KronosPredictor` 类对 OHLCV 数据进行预处理、归一化并生成预测，支持 BTC/USDT 等交易对的未来走势预测
- 模型微调：提供微调脚本，可将预训练模型适配到自定义量化任务
- 多规格模型库：提供 mini（4.1M）、small（24.7M）、base（102.3M）三个开源版本及未开源的 large（499.2M），均托管于 Hugging Face

**技术亮点**:
- 采用两阶段框架：专用 Tokenizer 先将连续多维 K 线数据量化为分层离散 token，再由自回归 Transformer 在这些 token 上预训练
- 基于 decoder-only 架构，专门针对金融数据高噪声特性设计，区别于通用时间序列基础模型
- 支持 512/2048 上下文长度，提供在线 Demo 可视化预测结果

---
## 10. [MervinPraison/PraisonAI](https://github.com/MervinPraison/PraisonAI)
- **语言**: Python
- **Stars**: 10,308
- **简介**: Private AI agents for highly regulated teams, and for anyone who wants AI on their own computer. Open-source Python agent framework that runs fully offline.

### AI 总结
**简介**: PraisonAI 是一个可完全离线运行的开源 Python AI Agent 框架，面向高监管团队及希望在本机自托管 AI 的用户。

**核心功能**:
- **Agents**：Python Agent 框架，支持多 Agent 团队、工作流、记忆与工具调用（`praisonaiagents`）
- **Bot**：将 Agent 部署到 Telegram、Discord、Slack、WhatsApp，实现 7×24 小时在线
- **Code**：终端内编码 Agent，可读取并修改代码
- **MCP**：将 Agent 与工具接入 Cursor、Claude Desktop 等 MCP 客户端
- **Train**：在自有 GPU 上微调开源模型，并基于历史运行训练 Agent
- **Private AI（早期访问）**：面向银行、保险、医院的任务级信任移交机制，支持 Watch / Test / Hand over / Roll back / Record 全流程留痕

**技术亮点**:
- 支持 Ollama 本地模型完全离线运行，无需 API Key，数据不出本机
- 模块化架构：Agents 核心 + Bot / Code / MCP / Train 组件，可按需安装
- 兼容云端模型与本地模型，统一 API 调用方式
- MIT 协议，下载量超 200 万，GitHub 9.3K stars，80+ 贡献者

---

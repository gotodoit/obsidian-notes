---
tags:
  - github-trending
  - daily
date: 2026-12-12
created: 2026-12-12T01:55:42.423Z
---

# 2026-12-12 GitHub Trending Top 10

## 1. [mksglu/context-mode](https://github.com/mksglu/context-mode)
- **语言**: JavaScript
- **Stars**: 36,882
- **简介**: Free, local plugin that keeps tool output out of your coding agent's context window. Sandbox and SQLite FTS5 search, 99% fewer bytes in context. Works with Claude Code, Codex, Pi, OMP, OpenCode, Gemini CLI, Copilot CLI and 4 more agents. Zero telemetry.

### AI 总结
**简介**: Context Mode 是一个免费、本地运行的插件，可将工具输出隔离在编码代理的上下文窗口之外，通过本地沙箱和 SQLite FTS5 搜索按需返回结果，兼容 11 种编码代理。

**核心功能**:
- 在本地沙箱中执行文件读取、命令运行和网页抓取，完整输出存入本机 SQLite 索引，仅将代理所需部分返回上下文
- 基于 SQLite FTS5 的全文搜索，支持离线使用，安装后无需网络
- Code Mode：代理编写简短脚本处理数据，仅脚本打印结果进入上下文
- 零遥测，所有索引与使用数据保存在本机 `~/.context-mode`（每个项目一个 `context.db`）
- 支持 Claude Code、Codex、Pi、OMP、OpenCode、Gemini CLI、Copilot CLI 等 11 种代理，提供 9 个 MCP 工具

**技术亮点**: 采用 JavaScript 实现，基于本地 SQLite 索引与 FTS5 全文检索；在 36 条原始输出 ≥10KB 的基准测试中，回复体积中位数减少 99.4%（如完整调试会话从 281,261 B 降至 3,266 B）；采用 ELv2 源码可见许可证，另有独立的托管服务 Context Mode Gateway（跨会话召回与记忆共享）。

---
## 2. [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)
- **语言**: JavaScript
- **Stars**: 85,286
- **简介**: A coding-agent skill for multi-phase security audits with independently verified, machine-readable findings

### AI 总结
**简介**: Cloudflare 开源的编码智能体安全审计技能，可对整个代码库进行多阶段安全审计，并产出经过独立复核、机器可读的漏洞发现。

**核心功能**:
- 全代码库审计：智能体读取仓库，输出包含攻击路径、影响、修复建议及二次独立复核结论的安全缺陷报告
- CI 变更审查：将每个分支改动与此前审计结果对比，识别新引入的安全问题
- 六阶段深度工作流：多个隔离智能体协作，在沙箱中复现发现的问题
- 威胁模型生成：为指定仓库起草 `THREAT-MODEL.md`
- 执行前确认：在启动智能体、查询公共包公告库、拉取依赖源码前均先征求用户同意

**技术亮点**: 基于 JavaScript/Node.js 18+ 实现，无额外依赖；兼容 OpenCode、Claude Code、Codex、Pi/oh-my-pi 等支持子智能体的编码智能体框架；代码仅发送至用户所用智能体框架的模型提供商；该技能是 Cloudflare 漏洞挖掘系统（vulnerability harness）的单仓库起点。

---
## 3. [langbot-app/LangBot](https://github.com/langbot-app/LangBot)
- **语言**: Python
- **Stars**: 23,085
- **简介**: AI agents that work in your chats - 让 AI 在对话里干活 / Workflow、Agent、知识库编排、插件系统 / Bots for Discord / Slack / LINE / Telegram / WeChat(企业微信, 企微智能机器人, 公众号) / 飞书 / 钉钉 / QQ / Matrix e.g. Integrated with ChatGPT(GPT), DeepSeek, Dify, n8n, Langflow, Coze, Claude, Gemini, GLM, Ollama, SiliconFlow, Kimi, openclaw / hermes agent, Multica

### AI 总结
**简介**: LangBot 是一个面向大模型时代的开源多平台聊天机器人平台，将 AI Agent 带入各类即时通讯应用，自动处理社区答疑、团队协作与客户服务工作。

**核心功能**:
- **多平台接入**：支持 Discord、Slack、LINE、Telegram、微信（企业微信、企微智能机器人、公众号）、飞书、钉钉、QQ、Matrix 等主流聊天平台
- **社区与团队助手**：在群聊中答疑、参与讨论、基于社区文档引导新成员；在 Slack、飞书、钉钉、企微中检索内部文档、总结讨论、处理日常请求
- **工作流自动化**：支持定时提醒、活动报名、告警转发等由时间或平台事件触发的工作流，提供可视化画布编排，可对接 n8n 流程
- **知识库问答**：将产品指南、FAQ、价格信息等构建为知识库，用于企微客服或公众号自动应答
- **插件与扩展生态**：内置插件系统与扩展市场，支持功能按需扩展
- **多模型集成**：兼容 ChatGPT(GPT)、DeepSeek、Claude、Gemini、GLM、Kimi、Ollama、SiliconFlow 等模型，并可对接 Dify、n8n、Langflow、Coze 等平台

**技术亮点**: 基于 Python 开发；提供 LangBot Cloud 在线托管（免费额度含内置模型，QQ 可扫码接入）与自托管两种模式；自托管支持一键脚本（lbctl CLI，自动配置 Python 环境）、Docker Compose、Zeabur、Railway、Kubernetes 等多种部署方式；配备 Web 管理面板，集成工作流编辑器、实时调试对话、监控与模型设置。

---
## 4. [koala73/worldmonitor](https://github.com/koala73/worldmonitor)
- **语言**: TypeScript
- **Stars**: 92,963
- **简介**: Open-source real-time global intelligence dashboard, REST API, and MCP server — live geopolitics, conflicts, shipping chokepoints, markets, and country risk.

### AI 总结
**简介**: World Monitor 是一个开源的实时全球情报仪表盘，集 AI 新闻聚合、地缘政治监控与基础设施追踪于统一态势感知界面，并提供 REST API 与 MCP 服务器。

**核心功能**:
- 实时全球情报仪表盘：聚合地缘政治、冲突、航运咽喉要道、市场与国别风险等动态信息
- AI 驱动的新闻聚合与态势感知界面
- 提供 REST API 与 MCP 服务器，便于程序化接入
- 多主题变体站点：科技、金融、大宗商品、能源、Happy 等垂直版本
- 多端支持：Web 应用、终端仪表盘（`npx worldmonitor`）、桌面客户端（Windows/macOS/Linux）
- 多语言 SDK：npm、PyPI（Python）、RubyGems、Go

**技术亮点**: 基于 TypeScript 开发；采用 AGPL v3 开源许可；提供跨语言 SDK 与多平台分发（Web、CLI、桌面端），架构上支持仪表盘、API 与 MCP 服务器一体化。

---
## 5. [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills)
- **语言**: Python
- **Stars**: 23,472
- **简介**: 数字生命卡兹克开源的 AI Skills 合集 | agent-cast（多模型协作）、leader、storage-analyzer、aihot、neat-freak、hv-analysis、khazix-writer — Claude Code, Codex & 40+ agents

### AI 总结
**简介**: 数字生命卡兹克开源的一套实用 AI Skills 合集，包含 7 个遵循 Agent Skills 开放标准的技能，可在 Claude Code、Codex 等 40+ 支持该标准的 Agent 上直接加载使用。

**核心功能**:
- **agent-cast（多模型协作）**: 让当前 AI 助手调用本机安装的其他 AI 工具协作出方案、审查代码或分担任务，主助手保留最终决定权
- **leader（领导）**: 将模糊想法转化为清晰的目标任务书，让 AI 独立长时间运行直至完成
- **storage-analyzer（清理垃圾）**: 一句话扫描全平台磁盘，按三色分级给出清理决策，支持网页一键移入废纸篓
- **aihot（AI 资讯查询）**: 无需 API Key 即可让 Agent 获取 aihot.news 的每日 AI 日报与动态
- **neat-freak（洁癖）**: 任务完成后自动对齐项目文档、CLAUDE.md 与 Agent 记忆，并审计规则执行情况
- **hv-analysis（横纵分析法）**: 输入产品/公司/概念，输出万字 PDF 研究报告
- **khazix-writer（卡兹克写作）**: 以作者本人语气和节奏撰写公众号长文

**技术亮点**: 基于 Python 开发，遵循 Agent Skills 开放标准，兼容 40+ Agent 工具；支持通过插件市场一键安装或手动放入 skills 目录；agent-cast 零外部依赖（仅需 Python 3.9+），内置 15 个 AI 工具的自动识别，支持 ACP 协议接入，跨 macOS/Linux/Windows 三端适配。

---
## 6. [hindsightai/hindsight](https://github.com/hindsightai/hindsight)
- **语言**: Python
- **Stars**: 70,846
- **简介**: Hindsight: Agent Memory That Learns

### AI 总结
**简介**: Hindsight 是一个面向 AI Agent 的长期记忆系统，目标是让 Agent 不仅能“记住”对话历史，还能随着时间推移真正“学习”。

**核心功能**:
- 提供 retain / recall / reflect 三类记忆操作，支持多种记忆类型（memory types）
- 支持 observations、mental models & pages、decision models 以及记忆库（banks）等概念
- 提供 LLM Wrapper（约两行代码接入）、多种 integrations、编码 Agent 支持及 MCP Server
- 支持 Docker 部署服务器、多平台客户端，以及无需服务器的 Python 嵌入式模式
- 附带文档、Cookbook、基准测试站点与论文资源

**技术亮点**:
- 基于 Python 实现，通过 PyPI（hindsight-api / hindsight-client）和 NPM 包分发
- 宣称在 LongMemEval 长期记忆基准上达到 SOTA，并称其性能由弗吉尼亚理工 Sanghani 中心与《华盛顿邮报》独立复现
- 定位为对 RAG 和知识图谱等方案的改进替代，采用 MIT 许可证，已在财富 500 企业生产环境使用

---
## 7. [forcedotcom/sf-skills](https://github.com/forcedotcom/sf-skills)
- **语言**: Python
- **Stars**: 1,520
- **简介**: Salesforce's curated collection of agent skills for building applications. Optimized for Agentforce Vibes, compatible with all AI tools.

### AI 总结
**简介**: Salesforce 官方维护的 Agent 技能与插件库，为 AI 工具提供构建 Salesforce 应用所需的技能、插件和示例应用，专为 Agentforce Vibes 优化，兼容各类 AI 工具。

**核心功能**:
- 提供覆盖 Agentforce Agent、Lightning 应用、Flow、Apex、SOQL、LWC、UI Bundle、对象与字段、权限集等领域的开发技能
- builder 插件将技能与 Agent、hooks、命令、MCP 服务器等能力打包，按插件清单加载对应组件
- 支持从自然语言请求到应用部署的完整开发工作流，并提供多款 AI 工具的演示视频
- 提供多种接入方式：Agentforce Vibes 自动安装、Claude Code/Codex 插件安装、以及通过 `npx skills add forcedotcom/sf-skills` 使用独立技能

**技术亮点**: 以 Python 为主要语言；采用目录式可执行工作流（skills/）与插件化架构（plugins/builder/），通过 marketplace.json 组织插件市场；支持 Model Context Protocol（MCP）服务器集成，适配 Claude Code、Codex、OpenCode、Cursor 等多种 AI 编码客户端。需注意项目仍在快速演进，技能与插件可能随时重命名或重构，不遵循 GA API 的稳定性保证。

---
## 8. [MiniMax-AI/minimax-code](https://github.com/MiniMax-AI/minimax-code)
- **语言**: TypeScript
- **Stars**: 3,342
- **简介**: MiniMax Code: Delivering Intelligence Under Cost and Attention Constraints

### AI 总结
**简介**: MiniMax Code（`mcode`，v0.8.5）是一个开源智能体编码工具与本地运行时，提供终端 TUI、无头 CLI、TypeScript/Python SDK、ACP 服务器以及 Bunny 多工作线协调器，主打在成本与注意力约束下交付智能。

**核心功能**:
- **Bunny 协调器（预览）**：由 SQLite 工作状态账本支撑的长时"AI 主管"主对话，支持分段压缩、并行 Spaces（`/space`）、委派 Assignments 与交付物浏览器（`/library`）。
- **PTC 与上下文工程**：默认开启 QuickJS WebAssembly 工具编排（`run_code`）、会话 `store`/`load`、可复用脚本，以及保留有效命令与死路的缓存友好自动压缩。
- **多界面运行时**：交互式终端 TUI（`mcode`）、无头 CI 运行器（`mcode exec` 与 `exec review`）、官方 TypeScript/Python SDK 及 ACP 编辑器服务器。
- **开放模型、MCP 与沙箱**：支持 MiniMax Token Plan 或四协议 BYOK（OpenAI、Anthropic、Gemini），多模态媒体预算、远程 MCP OAuth + `tool_search`、Plugin V1 + Hooks、无头 Chrome `run_script` 及操作系统沙箱。

**技术亮点**: 基于 TypeScript 构建；采用 QuickJS WebAssembly 实现工具编排；通过三层效率设计（Token 效率、注意力效率、杠杆效率）在 230 个任务上以少 57% 的 token 达到前沿质量，处于帕累托前沿；兼容 Node.js 22.19+、24.2+、25 和 26，以 MIT 协议开源。

---
## 9. [MervinPraison/PraisonAI](https://github.com/MervinPraison/PraisonAI)
- **语言**: Python
- **Stars**: 10,050
- **简介**: Private AI agents for highly regulated teams, and for anyone who wants AI on their own computer. Open-source Python agent framework that runs fully offline.

### AI 总结
**简介**: PraisonAI 是一个可完全离线运行的开源 Python AI Agent 框架，面向高合规行业团队及希望在本机运行 AI 的用户，支持私有化部署。

**核心功能**:
- **Agents**：Python Agent 框架，支持团队协作、工作流、记忆与工具调用（`pip install praisonaiagents`）
- **Bot**：将 Agent 部署到 Telegram、Discord、Slack、WhatsApp，实现 7×24 小时在线
- **Code**：终端内的编码 Agent，可读取和修改代码
- **MCP**：将 Agent 与工具接入 Cursor、Claude Desktop 等 MCP 客户端
- **Train**：在自有 GPU 上微调开源模型，并基于历史运行训练 Agent
- **Private AI（早期访问）**：面向银行、保险、医院等受监管行业，任务通过测试后才移交自有 AI，质量下降自动回滚，全程留痕以供审计

**技术亮点**:
- 完全离线运行，支持 Ollama 本地模型（如 Llama 3.2），无需 API Key，数据不出本机
- 模块化架构：Agents 核心 + Bot / Code / MCP / Train 组件，可按需安装
- 兼容多种云模型提供商，也可切换至本地模型
- MIT 开源协议，下载量超 200 万，GitHub 9.3K stars，80+ 贡献者

---
## 10. [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail)
- **语言**: JavaScript
- **Stars**: 209,451
- **简介**: Makes your AI agent think like the laziest senior dev in the room. The best code is the code you never wrote.

### AI 总结
**简介**: Ponytail 是一个 JavaScript 工具，为 AI 编程代理注入“最懒资深开发者”的思维模式，用最少的代码解决问题——最好的代码就是你没写的代码。

**核心功能**:
- 让 AI 代理以极简方式编写代码，减少冗余，追求“一行能跑就不写五十行”
- 兼容 20 种 AI 代理，可作为技能（skill）集成到现有工作流中
- 在减少代码量的同时提升测试覆盖率，98% 的高风险逻辑附带测试（无 Ponytail 时为 68%）

**技术亮点**: 基于 Claude Code 基准测试（39 个任务、含真实 FastAPI + React 仓库、每个任务 5 次运行），Ponytail 5 相较基线实现 -53% 代码量、-41% 耗时、-26% 成本、-45% token 消耗；以 npm 包 `@dietrichgebert/ponytail` 分发，采用 MIT 协议。

---

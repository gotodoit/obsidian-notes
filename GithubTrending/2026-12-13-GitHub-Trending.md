---
tags:
  - github-trending
  - daily
date: 2026-12-13
created: 2026-12-13T01:55:41.955Z
---

# 2026-12-13 GitHub Trending Top 10

## 1. [mksglu/context-mode](https://github.com/mksglu/context-mode)
- **语言**: JavaScript
- **Stars**: 37,942
- **简介**: Free, local plugin that keeps tool output out of your coding agent's context window. Sandbox and SQLite FTS5 search, 99% fewer bytes in context. Works with Claude Code, Codex, Pi, OMP, OpenCode, Gemini CLI, Copilot CLI and 4 more agents. Zero telemetry.

### AI 总结
**简介**: Context Mode 是一款免费、本地运行的编码助手插件，可将工具输出挡在 AI 编码代理的上下文窗口之外，通过本地沙箱与 SQLite 索引按需返回结果，支持 11 种编码代理且零遥测。

**核心功能**:
- 在本地沙箱中执行文件读取、命令运行、网页抓取等工具调用，完整输出存入 SQLite 索引，仅向代理返回其所需部分
- 基于 SQLite FTS5 的全文检索，配合 Code Mode（代理写脚本查询，仅脚本输出进入上下文），显著压缩上下文体积
- 数据全部保存在本机 `~/.context-mode`（每个项目一个 `context.db`），零遥测，安装后可离线使用
- 兼容 Claude Code、Codex、Pi、OMP、OpenCode、Gemini CLI、Copilot CLI 等 11 种编码代理，提供 9 个 MCP 工具
- 附带可选的托管服务 Context Mode Gateway（独立订阅），提供跨会话的 Recall 检索与 Memory 记忆共享

**技术亮点**: 采用 JavaScript 实现，本地进程式 hooks + 沙箱 + SQLite FTS5 索引架构；基准测试显示，在 36 条原始输出 ≥10KB 的样本上，回复体积中位数缩减 99.4%（如完整调试会话从 281,261 B 降至 3,266 B）；源码可见但采用 ELv2 许可，项目已有约 37K GitHub stars、1.1M npm 下载量。

---
## 2. [zed-industries/gpui](https://github.com/zed-industries/gpui)
- **语言**: Rust
- **Stars**: 6,028
- **简介**: A GPU-accelerated, open-source UI framework for Rust that combines immediate and retained modes. 🚀

### AI 总结
**简介**: GPUI 是 Zed 团队开源的 Rust GPU 加速 UI 框架，融合即时模式与保留模式，已在 Zed 和 Delta 中生产验证。

**核心功能**:
- 跨平台原生渲染：支持 macOS、Windows、Linux，并可通过 WebAssembly 运行于浏览器（iOS 支持为实验性）
- 类 React 的声明式视图：从状态构建元素树，无虚拟 DOM、无 hooks，更新普通 Rust 结构体并调用 `cx.notify()` 即可触发下一帧绘制
- 熟悉的布局与样式：Flexbox 布局，间距、颜色、边框、悬停状态以 Rust 方法调用表达，风格类似 Tailwind
- 提供入门指南、文档、docs.rs API 参考及可运行官方示例（布局、文本输入、虚拟列表、自定义着色器等）

**技术亮点**: 直接调用各平台图形 API（Metal、DirectX 11、wgpu、WebAssembly）实现 120fps 渲染；采用 Apache-2.0 开源协议；项目处于 pre-1.0 阶段，API 可能随 Zed/Delta 迭代出现破坏性变更，且不承诺 MSRV，跟随最新稳定版 Rust；部分传递依赖存在需用户手动在根 `Cargo.toml` 添加 `[patch.crates-io]` 的已知修复。

---
## 3. [langbot-app/LangBot](https://github.com/langbot-app/LangBot)
- **语言**: Python
- **Stars**: 23,941
- **简介**: AI agents that work in your chats - 让 AI 在对话里干活 / Workflow、Agent、知识库编排、插件系统 / Bots for Discord / Slack / LINE / Telegram / WeChat(企业微信, 企微智能机器人, 公众号) / 飞书 / 钉钉 / QQ / WhatsApp / Matrix e.g. Integrated with ChatGPT(GPT), DeepSeek, Dify, n8n, Langflow, Coze, Claude, Gemini, GLM, Ollama, SiliconFlow, Kimi, openclaw / hermes agent, Multica

### AI 总结
**简介**: LangBot 是一个基于 Python 的开源多平台 AI 聊天机器人框架，可将 AI 助手接入各类聊天应用，用于社区管理、团队协作和客户服务。

**核心功能**:
- 多平台接入：支持 Discord、Slack、Telegram、微信（企业微信/公众号）、QQ、飞书、钉钉、LINE、WhatsApp、Matrix 等
- AI 模型集成：对接 ChatGPT(GPT)、DeepSeek、Claude、Gemini、GLM、Kimi、Ollama、SiliconFlow 等，并支持 Dify、n8n、Langflow、Coze 等 Agent 平台
- 工作流与 Agent 编排：提供可视化画布，支持定时任务、事件触发、告警转发等自动化流程
- 知识库问答：可导入产品文档、FAQ、价格等信息，用于客服场景自动应答
- 插件系统与扩展市场：通过 Extension Marketplace 扩展能力

**技术亮点**: 采用 Python 开发；提供 lbctl CLI 一键安装（自动配置 Python 或使用 Docker），支持 Docker Compose、Kubernetes、Zeabur、Railway、宝塔面板等多种部署方式；同时提供 LangBot Cloud 在线托管服务，无需自备 API Key 即可使用。

---
## 4. [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX)
- **语言**: Go
- **Stars**: 39,287
- **简介**: ARTEX: AI autonomous penetration testing system. Self-hosted, model-agnostic, evidence-backed findings. Community continuation of Autumn-27/ARTEX, AGPL-3.0.

### AI 总结
**简介**: ARTEX 是一个自托管、LLM 驱动的自主渗透测试平台，通过多智能体协作执行真实安全工具，并为每项发现保留可验证的流量证据。

**核心功能**:
- **自主探索而非聊天**：规划器将目标拆解为意图，工作智能体调用真实工具执行，结果写回系统形成闭环，持续推进直至目标被验证。
- **双图联动审计**：共享资产图记录“存在什么”，任务探索图记录“尝试了什么、产生了什么、为什么”，二者通过锚点关联。
- **证据绑定发现**：内置录制型 MITM 代理与浏览器扩展捕获真实请求/响应，漏洞发现、证据引用和复测均绑定到具体流量。
- **可控的自主性**：支持人工审批、argv 前缀规则、范围/拒绝门控、Token 与轮次预算、目标噪声调节器，以及对工具输出的提示注入防护。
- **多模型与自托管**：单一 Go 二进制内嵌 Next.js UI，支持 PostgreSQL，可接入 Anthropic/OpenAI 兼容端点或本地 Ollama。

**技术亮点**: 采用 Go 语言开发，单二进制内嵌前端；基于 Docker Compose 部署，包含 PostgreSQL、面板、runner、worker 与出口代理等组件；支持多架构镜像（linux/amd64、linux/arm64）发布至 GHCR；架构上以“规划器—工作智能体—双图写回”的闭环为核心，并通过 Docker 实现智能体隔离与出网代理管控。

---
## 5. [PathOfBuildingCommunity/PathOfBuilding-PoE2](https://github.com/PathOfBuildingCommunity/PathOfBuilding-PoE2)
- **语言**: Lua
- **Stars**: 2,199
- **简介**: 

### AI 总结
**简介**: Path of Building 2 Community 是一款面向《流放之路 2》(Path of Exile 2) 的离线 Build 规划工具，使用 Lua 开发。

**核心功能**:
- 全面的攻防计算：计算技能 DPS、持续伤害、生命/魔力/能量护盾总量、光环/增益/诅咒/怪物抗性等，并展示详细计算过程
- 天赋树规划器：支持珠宝（含半径/转换及永恒珠宝）、路径追踪批量分配、导入官方及 PoEPlanner 天赋链接
- 技能规划器：添加主动与辅助技能，可开关光环/诅咒/增益，自动应用装备提供的宝石词缀
- 物品规划器：粘贴游戏内物品导入、自动上品质、搜索交易站、内置传奇物品数据库、物品制作系统及稀有物品模板
- 其他功能：导入现有角色数据、生成分享码共享 Build、自动更新

**技术亮点**: 采用 Lua 编写，为纯离线桌面应用，内置可搜索的物品数据库与计算引擎，并支持通过分享码进行 Build 交流。

---
## 6. [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)
- **语言**: JavaScript
- **Stars**: 86,321
- **简介**: A coding-agent skill for multi-phase security audits with independently verified, machine-readable findings

### AI 总结
**简介**: Cloudflare 开源的一款编码智能体技能，可将 AI 编码助手转变为安全审计员，对代码库进行多阶段安全审计并输出机器可读、经独立复核的发现。

**核心功能**:
- **全库审计与变更审查**：审计整个代码库，并在 CI 中针对审计结果逐次审查每个变更。
- **六阶段隔离工作流**：通过多个相互隔离的智能体分工协作，在沙箱中复现漏洞发现，深入挖掘问题。
- **多种工作模式**：根据请求自动选择引导模式（针对性安全问答）、威胁模型生成（输出 `THREAT-MODEL.md`）或完整审计工作流。
- **独立二次验证**：每项发现都附带攻击路径、影响、修复建议，以及第二个独立检查的结论。
- **成本与范围透明**：启动前告知计划、智能体数量、耗时与费用，并在发送包名、拉取依赖源码前征求确认。

**技术亮点**:
- 基于 JavaScript 实现，依赖 Node.js 18+ 与 git，无其他依赖。
- 适配 OpenCode、Claude Code、Codex、Pi / oh-my-pi 等多种编码智能体框架，通过复制技能目录到各框架的 skills 目录即可安装。
- 采用“只读审计”设计，默认不执行代码，发现为强线索而非确证；建议重要代码运行两次并合并报告以提升覆盖率。
- 源自 Cloudflare 漏洞发现 harness 的雏形，是其多阶段、全舰队系统的单仓库起点。

---
## 7. [koala73/worldmonitor](https://github.com/koala73/worldmonitor)
- **语言**: TypeScript
- **Stars**: 93,552
- **简介**: Open-source real-time global intelligence dashboard, REST API, and MCP server — live geopolitics, conflicts, shipping chokepoints, markets, and country risk.

### AI 总结
**简介**: World Monitor 是一个开源的实时全球情报仪表盘，集 AI 新闻聚合、地缘政治监控与基础设施追踪于统一态势感知界面，并提供 REST API 与 MCP 服务器。

**核心功能**:
- 实时全球情报仪表盘：聚合地缘政治、冲突、航运咽喉要道、市场与国家风险等动态信息
- 多主题变体站点：提供科技、金融、大宗商品、能源、生活（Happy）等垂直领域视图
- 多端接入：支持 Web 应用、终端仪表盘（`npx worldmonitor`）、桌面客户端（Windows/macOS/Linux）及 REST API / MCP 服务器
- 多语言 SDK：提供 npm、PyPI、RubyGems、Go 等包管理器的 SDK

**技术亮点**: 基于 TypeScript 开发，采用 AGPL v3 开源协议；以仪表盘 + API + MCP 服务器的架构对外提供服务，支持多语言 SDK 与跨平台桌面分发。

---
## 8. [CopilotKit/OpenBot](https://github.com/CopilotKit/OpenBot)
- **语言**: TypeScript
- **Stars**: 15,541
- **简介**: The open, self-hostable alternative to closed AI bots. Production-ready, fully customizable, and plugs into every stack: any agent, any model, any tool.

### AI 总结
**简介**: OpenBot 是 CopilotKit 推出的开源、可自托管 AI 机器人工作空间，定位为闭源 AI 机器人（如 Grok Bot）的替代方案，支持企业级 AI 协作。

**核心功能**:
- 模块化 AI 同事工作空间，可自由选择模型、接入自有 Agent、掌控基础设施
- 桌面端开箱即用：提供 Mac（Apple Silicon / Intel）和 Windows 签名安装包，以及 iPhone / Android 移动端应用
- Agent 可调用浏览器和工具、返回交互式结果，并在发送前等待人工审批，支持人工接管
- 面向团队的企业版：公司统一登录、工具权限、审批与审计，可部署在自有基础设施上
- 支持 Kubernetes 部署和从源码运行

**技术亮点**: 基于 TypeScript 开发；前端与 Docker 后端一体化打包为桌面应用；由 AG-UI 协议团队 CopilotKit 打造，强调开放、自托管与全栈兼容（任意 Agent、任意模型、任意工具）。

---
## 9. [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)
- **语言**: Python
- **Stars**: 271,148
- **简介**: The agent that grows with you

### AI 总结
**简介**: Hermes Agent 是 Nous Research 打造的自改进 AI 智能体，具备内置学习闭环，能从经验中创建并持续优化技能，跨会话积累对用户的认知。

**核心功能**:
- **闭环学习系统**：从复杂任务中自主创建技能、在使用中自我改进，配合 FTS5 会话检索与 LLM 摘要实现跨会话记忆召回，并通过 Honcho 构建用户模型
- **多平台接入**：单一网关进程同时支持 Telegram、Discord、Slack、WhatsApp、Signal 和 CLI，支持语音转写与跨平台对话连续性
- **完整终端界面**：TUI 支持多行编辑、斜杠命令自动补全、对话历史、中断重定向和流式工具输出
- **定时自动化**：内置 cron 调度器，可用自然语言配置日报、备份、审计等无人值守任务并推送到任意平台
- **子代理与并行**：可派生隔离子代理并行处理任务，支持通过 RPC 调用工具的 Python 脚本，将多步流程压缩为零上下文开销的单轮执行
- **多环境部署**：内置 local、Docker、SSH、Modal、Daytona、Vercel Sandbox 六种终端后端，支持无服务器持久化，闲置时休眠几乎零成本

**技术亮点**: Python 实现（安装依赖 Python 3.14），采用网关 + 多后端的架构设计；模型无关，可通过 `hermes model` 在 Nous Portal、OpenRouter、OpenAI 及自定义端点间切换；兼容 agentskills.io 开放标准；提供批量轨迹生成与压缩能力，面向工具调用模型的训练研究；采用 MIT 协议开源。

---
## 10. [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail)
- **语言**: JavaScript
- **Stars**: 210,664
- **简介**: Makes your AI agent think like the laziest senior dev in the room. The best code is the code you never wrote.

### AI 总结
**简介**: Ponytail 是一个让 AI 编程代理模仿“最懒的资深开发者”思维的技能包——通过少写代码、写更简洁的代码来提升开发效率与代码质量。

**核心功能**:
- 将“懒资深开发者”人格注入 AI 代理，倾向于用最少的代码解决问题
- 兼容 20 种 AI 代理，可作为技能接入现有工作流
- 显著减少代码量、耗时、成本与 token 消耗，同时提高风险逻辑的测试覆盖率

**技术亮点**: 基于 JavaScript 实现，提供 npm 包（@dietrichgebert/ponytail），采用 MIT 许可证；官方基准测试显示相较无技能基线可减少约 53% 代码、41% 时间、26% 成本和 45% token，且 98% 的风险逻辑附带测试（无技能时为 68%）。

---

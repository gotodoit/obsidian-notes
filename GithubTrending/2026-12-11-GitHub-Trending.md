---
tags:
  - github-trending
  - daily
date: 2026-12-11
created: 2026-12-11T01:55:42.478Z
---

# 2026-12-11 GitHub Trending Top 10

## 1. [langbot-app/LangBot](https://github.com/langbot-app/LangBot)
- **语言**: Python
- **Stars**: 21,859
- **简介**: AI agents that work in your chats - 让 AI 在对话里干活 / Workflow、Agent、知识库编排、插件系统 / Bots for Discord / Slack / LINE / Telegram / WeChat(企业微信, 企微智能机器人, 公众号) / 飞书 / 钉钉 / QQ / Matrix e.g. Integrated with ChatGPT(GPT), DeepSeek, Dify, n8n, Langflow, Coze, Claude, Gemini, GLM, Ollama, SiliconFlow, Kimi, openclaw / hermes agent, Multica

### AI 总结
**简介**: LangBot 是一个开源的、面向 LLM 时代的即时通讯（IM）机器人平台，可将 AI 助手接入各类聊天应用，用于社群运营、团队协作与客户服务。

**核心功能**:
- **多平台接入**: 支持 Discord、Slack、LINE、Telegram、微信（企业微信、企微智能机器人、公众号）、飞书、钉钉、QQ、Matrix 等主流聊天平台
- **社群与团队助手**: 在群聊中答疑、参与讨论、维护秩序；在 Slack/飞书/钉钉/企微中检索内部文档、总结讨论、处理日常请求
- **任务自动化**: 通过可视化画布编排工作流，支持定时提醒、活动报名、告警转发等，并可对接已有 n8n 流程
- **知识库问答**: 将产品手册、FAQ、定价等资料构建为知识库，用于客服场景自动应答
- **Agent 与插件生态**: 集成 ChatGPT(GPT)、DeepSeek、Dify、n8n、Langflow、Coze、Claude、Gemini、GLM、Ollama、SiliconFlow、Kimi 等模型与平台，并提供插件系统与扩展市场

**技术亮点**:
- 基于 Python 开发，提供 Web 管理面板，含工作流编辑器、实时调试对话、监控与模型设置
- 支持一键自托管（`lbctl` CLI 脚本自动配置 Python 环境或使用 Docker）、Docker Compose、Zeabur、Railway、Kubernetes 等多种部署方式
- 同时提供云端托管服务（LangBot Cloud），免费额度内置 LangBot Models，无需自备 API Key

---
## 2. [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude)
- **语言**: Rust
- **Stars**: 16,547
- **简介**: Open source inference engine that spreads models across your GPU, RAM, and SSD so they run on everyday Macs and PCs. Works on Apple Silicon, NVIDIA, AMD, Intel, or just a CPU.

### AI 总结
**简介**: Magnitude 是一款开源推理引擎，可将模型分布到 GPU、内存和 SSD 上，让普通 Mac 和 PC 也能运行大型开源模型。

**核心功能**:
- 跨硬件运行：支持 Apple Silicon、NVIDIA、AMD、Intel 及纯 CPU
- 分层加载模型：将模型按使用频率分配到 GPU 显存、系统内存和 NVMe SSD，并预测、预取即将用到的专家
- 按芯片自动调优：针对具体硬件编译并优化内核，开箱即用，无需手动配置参数
- 面向并发智能体设计：支持动态 KV 内存与共享前缀缓存
- 一键接入已有智能体：可与 Pi、OpenCode、Hermes、Codex 等工具连接
- 提供各平台安装包（macOS、Windows、Linux）及纯 CLI、Docker 安装方式

**技术亮点**: 基于 Rust 开发；针对超稀疏 MoE 模型设计分层专家调度与预取机制，使模型规模可超出显存容量；免费、隐私、开源（Apache 2.0），无 token 费用，数据不出本机。

---
## 3. [mksglu/context-mode](https://github.com/mksglu/context-mode)
- **语言**: JavaScript
- **Stars**: 35,880
- **简介**: Free, local plugin that keeps tool output out of your coding agent's context window. Sandbox and SQLite FTS5 search, 99% fewer bytes in context. Works with Claude Code, Codex, Pi, OMP, OpenCode, Gemini CLI, Copilot CLI and 4 more agents. Zero telemetry.

### AI 总结
**简介**: Context Mode 是一个免费、本地运行的插件，可将工具输出移出编码代理的上下文窗口，通过沙箱和 SQLite FTS5 搜索将上下文字节数减少约 99%，支持 11 种编码代理，零遥测。

**核心功能**:
- 本地沙箱执行工具调用（读文件、运行命令、抓取网页），完整输出存入本机 SQLite 索引，仅将代理所需部分返回上下文
- 基于 SQLite FTS5 的全文检索，支持按需查询历史输出
- Code Mode：代理编写简短脚本处理数据，仅脚本打印结果进入上下文
- 数据全部保存在 `~/.context-mode`（每个项目一个 `context.db`），安装后可离线使用，零遥测
- 兼容 Claude Code、Codex、Pi、OMP、OpenCode、Gemini CLI、Copilot CLI 等 11 种代理，提供 9 个 MCP 工具

**技术亮点**: 采用 JavaScript 实现；本地沙箱 + SQLite FTS5 索引架构；基准测试显示 36 条 10KB 以上输出行的中位回复体积缩小 99.4%（如完整调试会话从 281,261 B 降至 3,266 B，约 70K token 降至 817 token）；插件本体免费开源（ELv2 许可），另有独立托管的 Context Mode Gateway 服务提供跨会话记忆与长会话检索。

---
## 4. [forcedotcom/sf-skills](https://github.com/forcedotcom/sf-skills)
- **语言**: Python
- **Stars**: 1,359
- **简介**: Salesforce's curated collection of agent skills for building applications. Optimized for Agentforce Vibes, compatible with all AI tools.

### AI 总结
**简介**: Salesforce 官方维护的 AI Agent 技能与插件库，用于辅助构建 Salesforce 平台应用，针对 Agentforce Vibes 优化，并兼容各类 AI 工具。

**核心功能**:
- 提供覆盖 Agentforce Agent、Lightning 应用、Flow、Apex、SOQL、LWC、UI Bundle、对象与字段、权限集等领域的技能（skills）
- 通过 builder 插件将技能与 Agent、Hooks、Commands、MCP 服务器等能力打包
- 提供从自然语言请求到应用部署的完整开发工作流演示（Claude Code、Codex CLI、React 应用等）
- 支持通过 `npx skills add forcedotcom/sf-skills` 快速安装独立技能

**技术亮点**:
- 以目录为单位的可执行工作流（skills/）组织方式，便于 AI 工具按需加载
- 采用插件清单（manifest）机制，不同客户端仅加载其支持的组件
- 集成 Model Context Protocol (MCP) 服务器，支持工具调用扩展
- 项目处于快速演进阶段，不保证与 GA API 同等的稳定性

---
## 5. [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)
- **语言**: Python
- **Stars**: 270,267
- **简介**: The agent that grows with you

### AI 总结
**简介**: Hermes Agent 是 Nous Research 打造的自改进 AI 智能体，内置学习闭环，能从经验中创建技能、跨会话积累用户模型，并部署在任意云基础设施上。

**核心功能**:
- **闭环学习系统**：从复杂任务中自主创建技能并在使用中持续优化，配合 FTS5 会话搜索与 LLM 摘要实现跨会话记忆召回，并基于 Honcho 进行用户建模
- **多平台接入**：通过单一网关进程同时服务 Telegram、Discord、Slack、WhatsApp、Signal 和 CLI，支持语音转写与跨平台对话连续性
- **完整终端界面（TUI）**：多行编辑、斜杠命令自动补全、对话历史、中断重定向和流式工具输出
- **定时自动化**：内置 cron 调度器，可用自然语言设定日报、备份、审计等无人值守任务并推送到任意平台
- **子智能体委派与并行**：可派生隔离子智能体并行处理工作流，并支持通过 RPC 用 Python 脚本调用工具，将多步流水线压缩为零上下文成本
- **模型自由切换**：支持 Nous Portal、OpenRouter、OpenAI 及自定义端点，通过 `hermes model` 一键切换，无锁定
- **多后端运行**：内置 local、Docker、SSH、Modal、Daytona、Vercel Sandbox 六种终端后端，另支持 Singularity/Apptainer 插件；无服务器后端可空闲休眠、按需唤醒
- **面向研究**：支持批量轨迹生成与轨迹压缩，用于训练下一代工具调用模型

**技术亮点**: Python 实现（安装器依赖 Python 3.14），MIT 协议开源；采用网关 + 多终端后端的架构，支持无服务器持久化（Modal/Daytona）以极低成本空闲运行；兼容 agentskills.io 开放技能标准；提供 Linux/macOS/WSL2 一键脚本与原生 Windows PowerShell 安装方式。

---
## 6. [hindsightai/hindsight](https://github.com/hindsightai/hindsight)
- **语言**: Python
- **Stars**: 69,704
- **简介**: Hindsight: Agent Memory That Learns

### AI 总结
**简介**: Hindsight 是一个面向 AI Agent 的长期记忆系统，目标是让 Agent 不仅能回忆对话历史，还能随时间推移持续学习。

**核心功能**:
- 提供三种核心操作：retain（记忆存储）、recall（记忆召回）、reflect（反思），支撑长期记忆任务。
- 支持多种记忆类型与记忆库（banks），并引入 observations、mental models & pages、decision models 等概念，用于组织与提炼记忆。
- 提供 LLM Wrapper（约两行代码即可接入）、多种集成、编码 Agent 支持以及 MCP Server，便于快速嵌入现有 Agent。

**技术亮点**:
- 采用 Python 实现，提供 Docker 一键部署服务端，同时支持 Python 内嵌模式（无需单独启动服务端）。
- 官方称其在 LongMemEval 长期记忆基准上达到 state-of-the-art，并声称规避了 RAG 与知识图谱方案的不足；基准结果由弗吉尼亚理工 Sanghani 中心与《华盛顿邮报》独立复现。
- 项目以 MIT 协议开源，已发布 PyPI 与 NPM 客户端包，并已在财富 500 企业及多家 AI 初创公司中投入生产使用。

---
## 7. [XiaomingX/ai-money-maker-handbook](https://github.com/XiaomingX/ai-money-maker-handbook)
- **语言**: CSS
- **Stars**: 11,054
- **简介**: ai副业赚钱大集合，教你如何利用ai做一些副业项目，赚取更多额外收益。The Ultimate Guide to Making Money with AI Side Hustles: Learn how to leverage AI for some cool side gigs and rake in some extra cash. Check out the English version for more insights.

### AI 总结
**简介**: 一个汇集 AI 副业赚钱方法与案例的开源手册，涵盖技术变现、自媒体运营、内容创作等多种利用 AI 获取额外收入的路径。

**核心功能**:
- **副业方法合集**：整理套壳站、API 聚合、发卡站、垂直 SaaS、模型训练等已验证的技术赚钱方案，以及 AI 视频、图片、文案等自媒体变现思路。
- **副业原则指导**：提供"做内容搞流量、卖铲子而非挖金子、花时间试错、做资产而非卖时间"等实操建议与策略。
- **资源与文章索引**：汇总跨境出海技术栈、独立开发者项目、提示语大全等外部资源，并收录初创公司合伙人、程序员副业等系列文章链接。
- **社区共建**：支持通过提交 Issue 投稿，鼓励贡献 AI 赚钱案例、文章与工具。

**技术亮点**: 项目本身以 CSS 为主，内容侧重方法论与案例整理，非工程实现；配套资源涉及 Agent 自动化工作流、低代码/电商平台插件开发、AI 生产力 SaaS 工具等方向。

---
## 8. [zed-industries/gpui](https://github.com/zed-industries/gpui)
- **语言**: Rust
- **Stars**: 4,588
- **简介**: A GPU-accelerated, open-source UI framework for Rust that combines immediate and retained modes. 🚀

### AI 总结
**简介**: GPUI 是 Zed Industries（Zed 与 Delta 的创造者）推出的 GPU 加速 Rust UI 框架，融合即时模式与保留模式，开源且免费（Apache-2.0）。

**核心功能**:
- 原生支持 macOS、Windows、Linux，并通过 WebAssembly 在浏览器中运行（iOS 支持处于实验阶段）
- 直接调用各平台图形 API（Metal、DirectX 11、wgpu、WebAssembly）进行渲染，可达 120fps
- 提供类似 Tailwind 的 Rust 方法调用式布局与样式（Flexbox、间距、颜色、边框、悬停状态）
- 声明式视图与显式状态管理：更新普通 Rust 结构体后调用 `cx.notify()` 即可触发下一帧绘制，无需虚拟 DOM 或 hooks
- 已在 Zed 和 Delta 的生产环境中验证，覆盖桌面端与 Web

**技术亮点**: 基于 Rust 实现；采用 GPU 加速渲染；组合即时模式与保留模式两种 UI 范式；无虚拟 DOM 的声明式视图架构；跟踪最新稳定版 Rust，不承诺 MSRV；项目处于 pre-1.0 阶段，API 可能随 Zed/Delta 演进出现破坏性变更。

---
## 9. [koala73/worldmonitor](https://github.com/koala73/worldmonitor)
- **语言**: TypeScript
- **Stars**: 92,316
- **简介**: Open-source real-time global intelligence dashboard, REST API, and MCP server — live geopolitics, conflicts, shipping chokepoints, markets, and country risk.

### AI 总结
**简介**: World Monitor 是一个开源的实时全球情报仪表盘，集 AI 新闻聚合、地缘政治监控与基础设施追踪于一体，提供 REST API 和 MCP 服务器。

**核心功能**:
- 实时展示地缘政治、冲突、航运咽喉要道、市场行情与国家风险等全球动态
- AI 驱动的新闻聚合与统一态势感知界面
- 提供 REST API 与 MCP 服务器，便于集成和二次开发
- 多场景变体站点：科技、金融、大宗商品、能源及“Happy”主题
- 多端接入：Web 应用、终端仪表盘（`npx worldmonitor`）、桌面客户端（Windows/macOS/Linux）

**技术亮点**: 使用 TypeScript 开发；提供多语言 SDK（npm、PyPI、RubyGems、Go）；采用 AGPL v3 开源协议。

---
## 10. [MiniMax-AI/minimax-code](https://github.com/MiniMax-AI/minimax-code)
- **语言**: TypeScript
- **Stars**: 3,018
- **简介**: MiniMax Code: Delivering Intelligence Under Cost and Attention Constraints

### AI 总结
**简介**: MiniMax Code（`mcode`）是一个开源智能编码代理工具与本地运行时，在成本与注意力约束下提供高效智能，支持终端 TUI、无头 CLI、TypeScript/Python SDK 及 ACP 编辑器服务。

**核心功能**:
- **Bunny 协调器（预览）**：基于 SQLite 工作状态账本的长期“AI 主管”主对话，支持分段压缩、并行 Spaces（`/space`）、委派 Assignments 及交付物浏览器（`/library`）
- **PTC 与上下文工程**：默认开启 QuickJS WebAssembly 工具编排（`run_code`）、会话 `store`/`load`、可复用脚本，以及保留有效命令与死路的缓存友好自动压缩
- **多界面运行时**：交互式终端 TUI（`mcode`）、无头 CI 运行器（`mcode exec` 与 `exec review`）、官方 TypeScript/Python SDK 及 ACP 编辑器服务器
- **开放模型、MCP 与沙箱**：支持 MiniMax Token Plan 或四协议 BYOK（OpenAI、Anthropic、Gemini）、多模态媒体预算、远程 MCP OAuth + `tool_search`、Plugin V1 + Hooks、无头 Chrome `run_script` 及操作系统沙箱

**技术亮点**: 基于 TypeScript 实现，要求 Node.js 22.19+ 等版本；提出“全系统效率”框架（Token 效率、注意力效率、杠杆效率），在 230 项任务上以比 Claude Code 少 57% 的 token 达到同等前沿质量，处于帕累托前沿；采用 MIT 开源许可，技术报告发布于 arXiv:2612.13801。

---

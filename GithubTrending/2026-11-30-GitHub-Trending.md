---
tags:
  - github-trending
  - daily
date: 2026-11-30
created: 2026-11-30T01:55:43.343Z
---

# 2026-11-30 GitHub Trending Top 10

## 1. [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)
- **语言**: Python
- **Stars**: 28,667
- **简介**: A Claude Code skill bundle for bug hunting and external red-team work - 85 skills, 16 slash commands, 681 disclosed-report patterns curated across 24 core vulnerability classes, plus enterprise identity + infrastructure attack matrices.

### AI 总结
**简介**: Claude-BugHunter 是一个面向漏洞挖掘与外部红队工作的 Claude Code 技能包，内置 85 个技能、16 个斜杠命令及 681 条已披露报告模式，覆盖 24 类核心漏洞。

**核心功能**:
- **方法论与红队思维**：`bb-methodology` + `redteam-mindset` 提供五阶段非线性工作流、批判性思维框架与红队操作纪律。
- **Web 应用漏洞挖掘**：58 个 `hunt-*` 技能源自 681 份 HackerOne 披露报告，包含检测模式、Payload、绕过表和攻击链模板。
- **企业边界突破**：覆盖 M365/Entra、Okta、vCenter、SSL-VPN、SharePoint、云 IAM 等平台的 2024–2026 CVE 链及凭据后提权。
- **验证与交付**：`triage-validation`、报告生成与 `evidence-hygiene`，含 7-Question Gate、VRT 严重性评级、OOS 反驳、PII 脱敏及红队交付物。
- **自动触发**：用自然语言描述测试目标，相关技能自动加载，无需按名称调用。

**技术亮点**: 基于 Claude Code 技能系统，支持插件市场安装或脚本复制安装；集成 Burp MCP 与 HackerOne MCP；提供终端原生 `cbh` CLI（可经 pipx 独立安装）和 `hunt` 项目脚手架；技能按主题自动匹配，并已在授权红队、漏洞挖掘及 DVWA、OWASP Juice Shop、Hacker101 等公开训练平台验证。

---
## 2. [obra/superpowers](https://github.com/obra/superpowers)
- **语言**: Shell
- **Stars**: 329,927
- **简介**: An agentic skills framework & software development methodology that works.

### AI 总结
**简介**: Superpowers 是一套面向编码智能体的完整软件开发方法论，基于可组合的技能（skills）和初始指令构建，让智能体自动遵循规范化的开发流程。

**核心功能**:
- **需求澄清**：智能体不会直接写代码，而是先退一步询问用户的真实目标，通过对话提炼出规格说明，并分块展示以便阅读消化。
- **实施计划生成**：设计确认后，生成足够清晰、可供初级工程师执行的实施计划，强调红/绿 TDD、YAGNI 和 DRY 原则。
- **子智能体驱动开发**：用户确认后启动 subagent 驱动流程，各智能体逐项完成工程任务、检查并评审工作成果，可持续自主工作数小时而不偏离计划。
- **自动触发技能**：技能自动生效，无需额外操作，编码智能体即具备 Superpowers 能力。
- **多平台安装支持**：适配 Claude Code、Antigravity、Codex App/CLI、Cursor、Devin CLI、Factory Droid、Gemini CLI、GitHub Copilot CLI、OpenCode、Qwen Code 等多种智能体运行环境。

**技术亮点**: 以 Shell 为主要语言实现；采用可组合的技能（composable skills）架构，通过自动触发的技能机制将方法论注入各类编码智能体；提供官方与自建插件市场两种分发方式，并支持企业级商业服务。

---
## 3. [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything)
- **语言**: Python
- **Stars**: 68,218
- **简介**: "CLI-Anything: Making ALL Software Agent-Native" -- CLI-Hub: https://clianything.cc/

### AI 总结
**简介**: HKUDS 推出的 CLI-Anything 项目旨在让所有软件都能被 AI Agent 直接调用，通过生成命令行接口（CLI）架起 AI Agent 与各类软件之间的桥梁。

**核心功能**:
- **一键生成 CLI**：只需一条命令，即可为任意软件生成可供 Pi、OpenClaw、nanobot、Cursor、Claude Code 等 AI Agent 使用的命令行接口
- **CLI-Hub 社区中心**：提供 `cli-anything-hub` 包，支持浏览、安装和管理社区构建的 CLI（`pip install cli-anything-hub` 后通过 `cli-hub install <name>` 安装）
- **实时预览与轨迹循环**：AI Agent 可使用生成的 CLI 配合预览、实时预览和轨迹循环，产出 CAD 构建、3D 场景、图表、游戏画面、字幕等真实产物
- **社区共建**：支持贡献者提交新的 CLI harness，也支持用户提交软件/服务的愿望清单请求

**技术亮点**: 基于 Python（≥3.10）开发，使用 Click（≥8.0）构建命令行界面，pytest 测试全部通过（共 2,461 项测试），支持 JSON 与人类可读两种输出格式，采用 Apache 2.0 开源协议，并配有 arXiv 技术报告。

---
## 4. [jingyaogong/minimind](https://github.com/jingyaogong/minimind)
- **语言**: Python
- **Stars**: 73,018
- **简介**: 🧠 两小时从 0 训出你的 64M 大模型。Train your own 64M LLM from scratch in 2 hours.

### AI 总结
**简介**: MiniMind 是一个从零开始训练 64M 超小语言模型的开源项目，仅需约 3 元成本和 2 小时即可完成训练，同时提供完整的 LLM 全流程教学与实践代码。

**核心功能**:
- 提供完整的 MiniMind-LLM 结构代码（Dense + MoE），主线结构对齐 Qwen3 / Qwen3-MoE 生态
- 覆盖 Pretrain、SFT、LoRA、RLHF-DPO、RLAIF（PPO / GRPO / CISPO）、Tool Use、Agentic RL、自适应思考与模型蒸馏等完整训练链路
- 提供 Tokenizer 训练代码，支持 `<tool_call>`、`<tool_response>`、`<think>` 等模板标记
- 开源全阶段高质量数据集，涵盖收集、蒸馏、清洗与去重流程
- 提供兼容 OpenAI API 协议的极简服务端，支持 `reasoning_content`、`tool_calls`、`open_thinking`
- 提供基于 Streamlit 的极简聊天 WebUI，支持思考展示、工具选择与多轮 Tool Call
- 支持 C-Eval、C-MMLU、OpenBookQA 等第三方测评集评测，及 YaRN RoPE 长文本外推

**技术亮点**:
- 所有核心算法与模块均使用 PyTorch 原生从零实现，不依赖第三方高层抽象接口
- 兼容 `transformers`、`trl`、`peft` 等主流框架，以及 `llama.cpp`、`vllm`、`ollama` 等推理引擎和 `Llama-Factory` 训练框架
- 支持单机单卡与单机多卡（DDP、DeepSpeed）训练，支持 wandb / swanlab 可视化与动态启停训练
- 主线最小版本体积约为 GPT-3 的 1/2700，普通个人 GPU 即可完成训练与复现
- 拓展了视觉模型 MiniMind-V、多模态 Omni 模型 MiniMind-O、扩散语言模型 MiniMind-dLM 与线性模型 MiniMind-Linear
- 采用 Apache 2.0 协议完全开源免费

---
## 5. [cursor/plugins](https://github.com/cursor/plugins)
- **语言**: TypeScript
- **Stars**: 20,395
- **简介**: Cursor plugin specification and official plugins

### AI 总结
**简介**: Cursor 官方插件仓库，提供面向主流开发工具、框架和 SaaS 产品的插件规范与官方插件集合，每个插件均为独立目录并带有 `.cursor-plugin/plugin.json` 清单。

**核心功能**:
- **开发工具类插件**: 涵盖代码审查（Thermos、PR Review Canvas）、任务编排（Orchestrate）、插件脚手架（Create Plugin）、CLI 设计规范（CLI for Agents）、Cursor SDK 应用开发等
- **学习与工作流插件**: Teaching（技能映射与学习复盘）、Continual Learning（AGENTS.md 增量记忆更新）、Cursor Team Kit（CI、代码审查、发布等团队内部工作流）
- **第三方集成插件**: 提供 Gmail、Google Drive/Calendar/Docs/Sheets/Slides、Google Ads/Analytics/Search Console、Gong、Salesforce 等生产力与营销集成
- **文档与兼容性工具**: Docs Canvas（文档画布渲染）、Agent Compatibility（仓库兼容性扫描与审计）

**技术亮点**: 采用 TypeScript 开发；插件以独立目录 + 标准化 manifest 的模块化架构组织，便于单独发布与校验；支持并行子代理编排、技能（Skill）机制及 Cursor Origin API 等扩展能力。

---
## 6. [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)
- **语言**: TypeScript
- **Stars**: 213,003
- **简介**: Knowledge infrastructure to make your agents smarter. Search, scrape and access 550+ data providers through one API.

### AI 总结
**简介**: Firecrawl 是一个面向 AI Agent 的知识基础设施，通过统一 API 实现网页搜索、抓取与数据访问，支持本地运行、云端托管和自托管三种方式。

**核心功能**:
- **网页抓取与转换**：将网站内容转换为干净的 Markdown，支持 JavaScript 渲染页面、PDF 及 Office 文档的本地解析
- **站点爬取与地图**：支持整站爬取（每页保存为独立 Markdown 文件）和列出站点全部 URL
- **MCP 服务器集成**：通过 `init` 命令自动检测并接入 Claude Code、Cursor、Windsurf、Gemini CLI、Codex 等 AI 工具
- **本地 API 服务**：`serve` 命令在 localhost:3002 提供 Firecrawl v2 API，兼容现有 SDK，本地路由无需 API Key
- **云端扩展能力**：Firecrawl Cloud 提供搜索功能及 Alexandria 中 550+ 数据提供商的接入，支持结构化 JSON、Interact 和 Agent 等高级能力

**技术亮点**: 基于 TypeScript 开发；提供 Rust 编写的单二进制本地版本（`cargo install firecrawl-local`），无需数据库、队列或容器即可运行；MCP 服务器需 Node.js 22+；支持 Docker 部署；自托管版本包含独立的队列、Worker 和数据库架构。

---
## 7. [nginx/nginx](https://github.com/nginx/nginx)
- **语言**: C
- **Stars**: 33,878
- **简介**: The official NGINX Open Source repository.

### AI 总结
**简介**: NGINX 官方开源仓库，用 C 语言编写，是全球最流行的 Web 服务器、高性能负载均衡器、反向代理、API 网关和内容缓存软件。

**核心功能**:
- Web 服务器：提供静态内容服务与 HTTP 处理能力
- 负载均衡与反向代理：支持高性能的流量分发与后端代理
- API 网关与内容缓存：可用于 API 管理与响应内容缓存加速
- 模块化扩展：通过静态或动态模块按需扩展功能，可用 `nginx -V` 查看已编译的静态模块
- 多平台支持：为主流操作系统和 Linux 发行版提供二进制安装包，也支持从源码编译安装

**技术亮点**: 采用 C 语言开发，基于模块化架构（静态/动态模块）；以简化版 2-clause BSD 类许可证开源；由 F5, Inc 提供企业版发行、商业支持与培训；项目处于活跃维护状态，遵循 Contributor Covenant 2.1 行为准则。

---
## 8. [openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino)
- **语言**: C++
- **Stars**: 13,170
- **简介**: OpenVINO™ is an open source toolkit for optimizing and deploying AI inference

### AI 总结
**简介**: OpenVINO™ 是 Intel 推出的开源工具包，用于优化和部署深度学习模型推理，支持从边缘到云的多种硬件平台。

**核心功能**:
- **推理优化**：提升计算机视觉、语音识别、生成式 AI、自然语言处理（大小语言模型）等任务的深度学习性能
- **灵活的模型支持**：兼容 PyTorch、TensorFlow、ONNX、Keras、PaddlePaddle、JAX/Flax 训练的模型，并可通过 Optimum Intel 直接集成 Hugging Face Hub 上的 transformers 和 diffusers 模型，无需原始框架即可转换部署
- **广泛的平台兼容性**：支持 CPU（x86、ARM）、GPU（Intel 集成与独立显卡）和 AI 加速器（Intel NPU），降低资源需求
- **完善的社区与生态**：提供文档、教程、Notebooks 示例、C++/Python 示例代码及多语言包分发（PyPI、NPM、Anaconda、Homebrew）

**技术亮点**: 项目以 C++ 实现，提供 Python 等多语言绑定；支持生成式 AI（配套 openvino.genai 项目），覆盖 LLM 聊天机器人、YOLOv11 优化、文生图、LLaVa 多模态助手、Whisper 语音识别等典型场景，安装便捷（`pip install -U openvino`）。

---
## 9. [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)
- **语言**: HTML
- **Stars**: 75,526
- **简介**: Editorial diagram design for Claude Code, Codex, GitHub Copilot, Cursor, Factory Droid, Qoder, and Pi. 52 diagram types. Self-contained HTML + SVG. No shadows. No Mermaid slop.

### AI 总结
**简介**: 这是一个面向 AI 编程代理的图表设计技能，能生成符合品牌风格的独立 HTML + SVG 图表文件。

**核心功能**:
- 支持 52 种图表类型，覆盖架构图、象限图、时序图等常见场景
- 用自然语言描述需求，代理自动选型并输出单个可双击打开的 `.html` 文件
- 品牌定制：可从指定网站抓取配色与字体，让后续图表保持一致风格
- 支持从 draw.io、Mermaid、Excalidraw、PlantUML 导入，并可导出 PNG/SVG
- 兼容 Claude Code、Codex、GitHub Copilot、Cursor、Gemini CLI、Cline、Windsurf 等多种代理宿主

**技术亮点**: 输出为自包含的 HTML + SVG，无阴影、不依赖 Mermaid；通过 `npx skills add` 一键安装，Claude Code 支持插件市场与自动更新；采用 MIT 许可证。

---
## 10. [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)
- **语言**: Python
- **Stars**: 77,518
- **简介**: AI agent skill that researches any topic across Reddit, X, YouTube, HN, Polymarket, and the web - then synthesizes a grounded summary

### AI 总结
**简介**: 一个 AI agent 技能，可并行检索 Reddit、X、YouTube、HN、Polymarket 及网页等平台近 30 天的信息，并按真实用户互动数据打分后合成一份有据可依的摘要。

**核心功能**:
- 跨平台并行搜索：同时覆盖 Reddit、X/Twitter、YouTube、TikTok、Hacker News、Polymarket、GitHub、arXiv、Techmeme、专利与招聘页面等分散来源
- 互动数据排序：以 Reddit 点赞、X 喜欢、TikTok 互动、Polymarket 真实资金赔率等真实参与度作为评分依据，而非编辑推荐
- AI agent 综合判断：由 agent 作为裁判，将多源结果合成为一份简洁摘要
- 零配置开箱即用：Reddit、HN、Polymarket、GitHub 无需配置即可使用，首次运行后向导可在约 30 秒内解锁 X、YouTube、TikTok、arXiv 等来源
- 多宿主安装：支持 Claude Code 插件市场安装，也支持 Codex、Cursor、Copilot、Gemini CLI 等 50+ Agent Skills 宿主（`npx skills add`）

**技术亮点**: 基于 Python 实现；采用"自带密钥与浏览器会话"的方式打通各平台封闭 API 与鉴权，使单个 agent 能同时检索多个互不相通的平台并交叉评分；提供 SKILL.md 作为运行时技能规范，并配有 CI 校验流程。

---

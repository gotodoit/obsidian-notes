---
tags:
  - github-trending
  - daily
date: 2026-11-29
created: 2026-11-29T01:55:42.573Z
---

# 2026-11-29 GitHub Trending Top 10

## 1. [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)
- **语言**: Python
- **Stars**: 27,381
- **简介**: A Claude Code skill bundle for bug hunting and external red-team work - 85 skills, 16 slash commands, 681 disclosed-report patterns curated across 24 core vulnerability classes, plus enterprise identity + infrastructure attack matrices.

### AI 总结
**简介**: Claude-BugHunter 是一个面向漏洞挖掘与外部红队工作的 Claude Code 技能包，内置 85 个技能、16 个斜杠命令，并基于 681 条已披露报告模式覆盖 24 类核心漏洞。

**核心功能**:
- **方法论与思维框架**：`bb-methodology` 与 `redteam-mindset` 提供五阶段非线性工作流、批判性思维框架和红队操作纪律。
- **Web 应用漏洞挖掘**：58 个 `hunt-*` 技能源自 681 份 HackerOne 披露报告，包含各类漏洞的检测模式、Payload、绕过表和漏洞链模板。
- **企业边界攻击链**：覆盖 M365/Entra、Okta、vCenter、SSL-VPN 设备、SharePoint、云 IAM 等平台，包含 2024–2026 年 CVE 链及获取凭证后的提权路径。
- **分诊验证与报告输出**：`triage-validation`、报告模板与 `evidence-hygiene` 提供 7-Question Gate、VRT 感知的严重性评级、OOS 反驳、PII 脱敏和红队交付物。
- **自动技能加载**：用自然语言描述测试目标即可自动匹配并加载相关技能，无需按名称调用。
- **两种安装方式**：插件市场安装（推荐，命名空间隔离、随版本更新）或脚本复制安装（支持 `cbh` CLI 与 `hunt` 项目脚手架）。

**技术亮点**: 基于 Claude Code 技能系统构建，采用“思考—Web 挖掘—边界突破—交付”四层架构；集成 Burp MCP 与 HackerOne MCP（可选 API 凭证，公开工具无需鉴权）；提供 `pipx` 独立安装的 `cbh` 终端运行器；已在授权红队、漏洞挖掘项目及 DVWA、OWASP Juice Shop、Hacker101 等公开训练平台验证。

---
## 2. [obra/superpowers](https://github.com/obra/superpowers)
- **语言**: Shell
- **Stars**: 329,182
- **简介**: An agentic skills framework & software development methodology that works.

### AI 总结
**简介**: Superpowers 是一套面向编码智能体的完整软件开发方法论，由可组合的技能和引导指令构成，让智能体自动遵循规范化开发流程。

**核心功能**:
- **需求澄清与规格设计**：智能体不会直接写代码，而是先与用户确认真实目标，逐步梳理出规格并以易读的分块形式呈现。
- **可执行的实现计划**：设计确认后生成详细计划，强调红/绿 TDD、YAGNI 和 DRY 原则，确保计划足够清晰可落地。
- **子智能体驱动开发**：用户确认后启动子智能体流程，各智能体分头完成工程任务并相互检查审查，可长时间自主推进而不偏离计划。
- **技能自动触发**：技能在对话中自动激活，无需额外操作，智能体即具备 Superpowers 能力。
- **多平台安装支持**：覆盖 Claude Code、Codex、Cursor、Gemini CLI、GitHub Copilot CLI、Qwen Code 等十余种智能体工具。

**技术亮点**: 基于 Shell 实现；采用可组合技能（composable skills）架构，通过初始指令确保智能体加载并遵循技能；支持插件市场与命令行两种安装方式，并针对不同 harness 提供独立安装流程。

---
## 3. [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything)
- **语言**: Python
- **Stars**: 67,584
- **简介**: "CLI-Anything: Making ALL Software Agent-Native" -- CLI-Hub: https://clianything.cc/

### AI 总结
**简介**: CLI-Anything 是香港大学数据科学实验室（HKUDS）推出的开源项目，旨在为任意软件生成 CLI 封装，让 AI Agent 能够直接调用和操作各类软件，实现"让所有软件 Agent 原生可用"。

**核心功能**:
- **一键生成 CLI**：通过一条命令行即可将任意软件转化为 Agent 可调用的 CLI 工具，兼容 Pi、OpenClaw、nanobot、Cursor、Claude Code 等主流 Agent 框架
- **CLI-Hub 社区中心**：提供 `pip install cli-anything-hub` 安装方式，支持浏览、安装和管理社区构建的 CLI 集合，并接受 PR 贡献
- **真实场景演示**：展示 AI Agent 借助生成的 CLI 配合预览与轨迹循环，产出 CAD 建模、3D 场景、图表、游戏玩法、字幕等真实成果
- **社区共建机制**：支持贡献者注册构建新 CLI 封装，也支持用户提交希望支持的软件愿望清单

**技术亮点**: 基于 Python（≥3.10）开发，使用 Click 构建命令行界面；测试体系完善，2,461 项测试全部通过，覆盖单元测试与端到端测试；输出同时支持 JSON 与人类可读格式；采用 Apache 2.0 开源协议，并有配套 arXiv 技术报告。

---
## 4. [jingyaogong/minimind](https://github.com/jingyaogong/minimind)
- **语言**: Python
- **Stars**: 72,590
- **简介**: 🧠 两小时从 0 训出你的 64M 大模型。Train your own 64M LLM from scratch in 2 hours.

### AI 总结
**简介**: MiniMind 是一个从零开始训练 64M 超小语言模型的开源项目，最低仅需约 3 元 GPU 成本和 2 小时训练时间，即可在普通个人 GPU 上完成复现。

**核心功能**:
- 提供完整的 MiniMind-LLM 结构代码（Dense + MoE），主线结构对齐 Qwen3 / Qwen3-MoE 生态
- 覆盖 Pretrain、SFT、LoRA、RLHF-DPO、RLAIF（PPO / GRPO / CISPO）、Tool Use、Agentic RL、自适应思考与模型蒸馏等全流程训练代码
- 提供 Tokenizer 训练代码及全阶段高质量开源数据集（收集、蒸馏、清洗、去重）
- 提供兼容 OpenAI API 协议的极简服务端与基于 Streamlit 的聊天 WebUI，支持思考展示与多轮 Tool Call
- 支持在 C-Eval、C-MMLU、OpenBookQA 等第三方测评集上评测，并支持 YaRN 长文本外推
- 拓展了视觉模型 MiniMind-V、多模态 Omni 模型 MiniMind-O、扩散语言模型与线性模型等衍生项目

**技术亮点**: 核心算法与模块均使用 PyTorch 原生从零实现，不依赖第三方高层抽象；兼容 transformers / trl / peft 及 llama.cpp、vllm、ollama 等推理引擎；支持单机单卡与多卡（DDP、DeepSpeed）训练，并集成 wandb / swanlab 可视化与动态启停训练。

---
## 5. [cursor/plugins](https://github.com/cursor/plugins)
- **语言**: TypeScript
- **Stars**: 20,207
- **简介**: Cursor plugin specification and official plugins

### AI 总结
**简介**: Cursor 官方插件仓库，为开发者工具、框架和 SaaS 产品提供标准化插件规范与官方插件集合。

**核心功能**:
- 插件规范与脚手架：每个插件为独立目录，包含 `.cursor-plugin/plugin.json` 清单，并提供 `create-plugin` 工具用于生成和校验新插件
- 开发工具类插件：涵盖代码审查（Thermos、PR Review Canvas）、并行任务编排（Orchestrate）、模型咨询（Advisor）、CLI 设计（CLI for Agents）、SDK 构建（Cursor SDK）等
- 生产力与集成插件：支持 Gmail、Google Drive/Calendar/Docs/Sheets/Slides 等办公工具，以及 Google Ads、Analytics、Search Console、Gong、Salesforce 等业务集成
- 学习与团队协作：Teaching、Continual Learning、Cursor Team Kit 等插件支持技能映射、记忆更新和内部团队工作流

**技术亮点**: 基于 TypeScript 实现，采用插件化目录架构，每个插件独立维护清单与文档，便于扩展和分发；部分插件引入多代理并行编排、可视化画布渲染等设计模式。

---
## 6. [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)
- **语言**: TypeScript
- **Stars**: 212,350
- **简介**: Knowledge infrastructure to make your agents smarter. Search, scrape and access 550+ data providers through one API.

### AI 总结
**简介**: Firecrawl 是一套面向 AI Agent 的知识基础设施，通过统一 API 完成网页搜索、抓取与数据接入，让 Agent 获得更丰富的知识来源。

**核心功能**:
- **网页抓取与转换**：将网页转为干净的 Markdown，并支持 PDF 与 Office 文档的本地解析
- **站点爬取与映射（Crawl / Map）**：按页批量爬取站点内容，或列出站点全部 URL
- **MCP Server 集成**：通过 `init` 自动识别 Claude Code、Cursor、Windsurf、Gemini CLI、Codex 等工具并注册为 MCP 服务器
- **本地 API 服务**：`serve` 在 localhost:3002 提供 Firecrawl v2 API，兼容现有 SDK，本地路由无需 API Key
- **云端扩展能力**：Firecrawl Cloud 提供搜索、结构化 JSON、Interact、Agent，以及 Alexandria 中 550+ 数据提供方接入

**技术亮点**: 主仓库使用 TypeScript，Firecrawl Local 以 Rust 编写并可从 crates.io 安装，支持单二进制运行、无需数据库/队列/容器；利用本机已有的 Chrome/Chromium 渲染 JS 页面；提供三种部署形态（本地、云端、自托管 `apps/api`，含队列、Worker 与数据库），并配套多语言 SDK。

---
## 7. [nginx/nginx](https://github.com/nginx/nginx)
- **语言**: C
- **Stars**: 33,771
- **简介**: The official NGINX Open Source repository.

### AI 总结
**简介**: NGINX 官方开源仓库，是用 C 语言编写的高性能 Web 服务器、负载均衡器、反向代理、API 网关和内容缓存软件。

**核心功能**:
- Web 服务器：处理 HTTP/HTTPS 请求，提供静态内容服务
- 负载均衡与反向代理：将流量分发到后端服务器
- API 网关：统一管理和路由 API 请求
- 内容缓存：加速内容分发、降低后端压力
- 模块化架构：通过静态或动态模块扩展功能，支持 SSL/TLS 加密、限流等

**技术亮点**: 采用 C 语言开发，基于模块化设计（静态/动态模块可按需编译加载），支持主流操作系统与 Linux 发行版的二进制包，采用简化的 2-clause BSD 类开源许可证，项目处于活跃维护状态。

---
## 8. [openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino)
- **语言**: C++
- **Stars**: 13,044
- **简介**: OpenVINO™ is an open source toolkit for optimizing and deploying AI inference

### AI 总结
**简介**: OpenVINO™ 是 Intel 开源的一款用于优化和部署深度学习模型推理的 C++ 工具包，支持从边缘到云端的跨平台 AI 推理部署。

**核心功能**:
- **推理优化**：提升计算机视觉、语音识别、生成式 AI、自然语言处理（大/小语言模型）等任务的深度学习性能
- **灵活模型支持**：兼容 PyTorch、TensorFlow、ONNX、Keras、PaddlePaddle、JAX/Flax 等框架训练的模型，并可通过 Optimum Intel 直接集成 Hugging Face Hub 上的 transformers 和 diffusers 模型，无需原始框架即可转换部署
- **广泛平台兼容**：支持在 CPU（x86、ARM）、GPU（Intel 集成与独立显卡）及 AI 加速器（Intel NPU）上高效推理，降低资源需求
- **活跃社区生态**：拥有活跃社区，持续推动各领域深度学习性能提升

**技术亮点**:
- 以 C++ 为核心实现，提供 Python、Node.js 等多语言发行版（PyPI、NPM、Anaconda、Homebrew）
- 支持通过 `pip install -U openvino` 快速安装部署
- 配套丰富的 Notebooks 教程（LLM 聊天机器人、YOLOv11 优化、文生图、LLaVa 多模态、Whisper 语音识别等）及 Python/C++ 示例

---
## 9. [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)
- **语言**: HTML
- **Stars**: 74,958
- **简介**: Editorial diagram design for Claude Code, Codex, GitHub Copilot, Cursor, Factory Droid, Qoder, and Pi. 52 diagram types. Self-contained HTML + SVG. No shadows. No Mermaid slop.

### AI 总结
**简介**: 一个面向 AI 编码代理的图表生成技能，可将自然语言需求转换为自包含的 HTML + SVG 编辑级图表文件。

**核心功能**:
- 支持 52 种图表类型（架构图、象限图、时序图等），由代理自动选择类型并输出单个可双击打开的 `.html` 文件
- 品牌适配：可抓取指定网站的配色与字体，使生成的图表与品牌风格一致
- 支持从 draw.io、Mermaid、Excalidraw、PlantUML 导入，并可导出为 PNG / SVG
- 提供多种安装方式：`npx skills add` 通用安装，以及 Claude Code 插件市场安装（支持自动更新）

**技术亮点**: 输出为自包含 HTML + SVG，无需外部依赖；强调无阴影、非 Mermaid 风格的编辑级设计；兼容 Claude Code、Cursor、Codex、GitHub Copilot 等多种 Agent Skills 宿主；项目基于 MIT 协议开源。

---
## 10. [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)
- **语言**: Python
- **Stars**: 76,886
- **简介**: AI agent skill that researches any topic across Reddit, X, YouTube, HN, Polymarket, and the web - then synthesizes a grounded summary

### AI 总结
**简介**: 一个由 AI Agent 驱动的搜索技能，能并行检索 Reddit、X、YouTube、HN、Polymarket 等多个平台，并按真实用户互动数据打分后合成一份有据可依的摘要。

**核心功能**:
- 并行搜索 Reddit、X/Twitter、YouTube、Hacker News、Polymarket、TikTok、arXiv、Techmeme、GitHub 及网页等多个来源，围绕任意主题或人物收集近 30 天的信息。
- 以 Reddit 点赞、X 喜欢、YouTube 转录、TikTok 互动、Polymarket 真金白银的赔率等真实参与度信号对内容打分排序，再由 AI Agent 裁判综合成一份简报。
- 零配置即可使用 Reddit、HN、Polymarket、GitHub（以及公司主题下的专利与招聘页面），运行一次后向导可在 30 秒内解锁 X、YouTube、TikTok、arXiv 等更多来源。
- 支持作为 Claude Code 插件（经 marketplace 自动更新）或通过 `npx skills add` 安装到 Codex、Cursor、Copilot、Gemini CLI 等 50+ Agent Skills 宿主。

**技术亮点**: 基于 Python 实现；采用多平台并行检索 + 互动数据加权评分 + AI Agent 综合的流水线架构（当前为 v4 pipeline）；通过用户自带 API 密钥和浏览器会话打通各平台的封闭生态，使单一 Agent 能跨平台搜索与横向比较。

---

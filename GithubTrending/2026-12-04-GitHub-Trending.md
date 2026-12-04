---
tags:
  - github-trending
  - daily
date: 2026-12-04
created: 2026-12-04T01:55:41.537Z
---

# 2026-12-04 GitHub Trending Top 10

## 1. [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)
- **语言**: Python
- **Stars**: 34,510
- **简介**: A Claude Code skill bundle for bug hunting and external red-team work - 85 skills, 16 slash commands, 681 disclosed-report patterns curated across 24 core vulnerability classes, plus enterprise identity + infrastructure attack matrices.

### AI 总结
**简介**: Claude-BugHunter 是一个面向漏洞挖掘与外部红队工作的 Claude Code 技能包，内置 85 个技能、16 个斜杠命令和 681 条已披露报告模式，覆盖 24 类核心漏洞。

**核心功能**:
- **方法论与红队思维**：提供五阶段非线性工作流、批判性思维框架和红队操作纪律。
- **Web 应用漏洞挖掘**：58 个 `hunt-*` 技能，基于 681 份 HackerOne 披露报告，包含检测模式、Payload、绕过表和攻击链模板。
- **企业边界攻击**：覆盖 M365/Entra、Okta、vCenter、SSL-VPN、SharePoint、云 IAM 等平台的 2024–2026 CVE 攻击链及凭据后提权。
- **交付与卫生**：提供 `triage-validation`、7-Question Gate、VRT 感知严重性评级、OOS 反驳、PII 脱敏和红队交付物模板。
- **自动触发**：用自然语言描述测试目标，相关技能自动加载，无需按名称调用。

**技术亮点**: 基于 Claude Code 技能系统构建，支持插件市场安装（命名空间 `claude-bughunter:`）或脚本复制安装（macOS/Linux/Windows）；集成 Burp MCP 与 HackerOne MCP；提供独立的 `cbh` CLI（可通过 pipx 安装）和 `hunt` 项目脚手架工具；主要使用 Python 开发。

---
## 2. [obra/superpowers](https://github.com/obra/superpowers)
- **语言**: Shell
- **Stars**: 332,286
- **简介**: An agentic skills framework & software development methodology that works.

### AI 总结
**简介**: Superpowers 是一套面向编码智能体的完整软件开发方法论，基于可组合的技能（skills）和初始指令构建，让智能体自动遵循规范化的开发流程。

**核心功能**:
- 需求澄清：智能体在动手写代码前先退一步，通过对话挖掘用户真正想做的事情，并整理出规格说明
- 分段审阅：将规格以短小易读的片段呈现给用户，便于逐段消化和确认
- 实现计划：设计确认后生成清晰的实现计划，强调真正的红/绿 TDD、YAGNI 和 DRY 原则
- 子智能体驱动开发：用户确认后启动子智能体流程，逐个完成工程任务并检查、审查其产出，可自主连续工作数小时而不偏离计划
- 自动触发：技能自动生效，无需额外操作，智能体即具备 Superpowers 能力
- 多平台安装支持：覆盖 Claude Code、Antigravity、Codex App/CLI、Cursor、Devin CLI、Factory Droid、Gemini CLI、GitHub Copilot CLI、Grok Build CLI、Kimi Code、OpenCode、Pi、Qwen Code、Hermes Agent、Muse 等众多编码智能体环境

**技术亮点**: 采用可组合技能（composable skills）架构，技能随对话自动触发；以 Shell 为主要实现语言；提供官方插件市场与自建市场两种分发方式，并支持企业级商业服务与托管支出。

---
## 3. [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything)
- **语言**: Python
- **Stars**: 70,574
- **简介**: "CLI-Anything: Making ALL Software Agent-Native" -- CLI-Hub: https://clianything.cc/

### AI 总结
**简介**: CLI-Anything 是香港大学数据科学实验室（HKUDS）推出的开源项目，旨在通过自动生成命令行接口（CLI），让所有软件都能被 AI Agent 直接调用，弥合 AI 智能体与现实软件世界之间的鸿沟。

**核心功能**:
- **一键生成 CLI Harness**：为任意软件生成可供 AI Agent（如 Cursor、Claude Code、OpenClaw 等）调用的命令行封装，让软件"Agent-Native"化
- **CLI-Hub 社区中心**：提供 `pip install cli-anything-hub` 安装后通过 `cli-hub install <name>` 浏览、安装和管理社区构建的 CLI，支持 PR 即时上线
- **预览与轨迹循环**：支持 preview、实时预览和 trajectory loops，使 Agent 能产出真实工件，如 CAD 构建、3D 场景、图表、游戏玩法、字幕等
- **社区共建机制**：支持贡献者注册新 CLI harness，并提供 CLI 需求愿望清单提交入口

**技术亮点**: 基于 Python（≥3.10）开发，使用 Click（≥8.0）构建命令行界面，采用 pytest 进行单元与端到端测试（2461 项测试通过），输出同时支持 JSON 与人类可读格式；配套 arXiv 技术报告，采用 Apache 2.0 许可，并提供中、日、德多语言文档。

---
## 4. [jingyaogong/minimind](https://github.com/jingyaogong/minimind)
- **语言**: Python
- **Stars**: 75,309
- **简介**: 🧠 两小时从 0 训出你的 64M 大模型。Train your own 64M LLM from scratch in 2 hours.

### AI 总结
**简介**: MiniMind 是一个从零开始训练超小语言模型（约 64M 参数）的开源项目，主打低成本（约 3 元 GPU 租用费）、短耗时（约 2 小时）即可完成训练与复现。

**核心功能**:
- 提供完整的 MiniMind-LLM 结构代码（Dense + MoE），主线结构对齐 Qwen3 / Qwen3-MoE 生态
- 覆盖 Tokenizer 训练及 Pretrain、SFT、LoRA、RLHF-DPO、RLAIF（PPO / GRPO / CISPO）、Tool Use、Agentic RL、自适应思考、模型蒸馏等全流程训练代码
- 提供全阶段开源数据（收集、蒸馏、清洗、去重后的高质量数据集）
- 提供兼容 OpenAI API 协议的极简服务端与基于 Streamlit 的聊天 WebUI，支持思考展示与多轮 Tool Call
- 支持第三方测评集评测（C-Eval、C-MMLU、OpenBookQA 等）及 YaRN RoPE 长文本外推
- 拓展视觉模型 MiniMind-V、多模态 Omni 模型 MiniMind-O、扩散语言模型 MiniMind-dLM、线性模型 MiniMind-Linear

**技术亮点**:
- 核心算法与关键模块均使用 PyTorch 原生从零实现，不依赖第三方高层抽象接口
- 兼容 `transformers`、`trl`、`peft` 等主流框架，以及 `llama.cpp`、`vllm`、`ollama` 等推理引擎和 `Llama-Factory` 训练框架
- 支持单机单卡与单机多卡（DDP、DeepSpeed）训练，支持 wandb / swanlab 可视化与动态启停训练
- 体积极小，主线最小版本约为 GPT-3 的 1/2700，普通个人 GPU 即可完成训练与复现
- 采用 Apache 2.0 协议完全开源免费，定位为可复现、可理解、可扩展的 LLM 入门实践教程

---
## 5. [cursor/plugins](https://github.com/cursor/plugins)
- **语言**: TypeScript
- **Stars**: 21,385
- **简介**: Cursor plugin specification and official plugins

### AI 总结
**简介**: Cursor 官方插件仓库，汇集面向主流开发者工具、框架和 SaaS 产品的插件，每个插件以独立目录形式存在并配有 `.cursor-plugin/plugin.json` 清单文件。

**核心功能**:
- **开发工具类插件**：提供教学技能映射（Teaching）、增量记忆更新（Continual Learning）、团队 CI/代码审查工作流（Cursor Team Kit）、深度安全与正确性审计（Thermos）、插件脚手架生成（Create Plugin）、迭代式 AI 循环（Ralph Loop）、仓库兼容性扫描（Agent Compatibility）、CLI 设计模式（CLI for Agents）、PR 差异可视化审查（PR Review Canvas）、文档画布（Docs Canvas）、TypeScript SDK 应用构建（Cursor SDK）、Origin API 技能（Origin Apps）、并行云代理任务分发（Orchestrate）、高质量代码工作流（pstack / dyl-stack）、强模型决策咨询（Advisor）以及 Grok 实时语音集成（Grok Voice）
- **生产力类插件**：集成 Gmail、Google Drive、Google Calendar、Google Docs、Google Sheets、Google Slides，支持邮件管理、文件搜索与共享、日程安排及文档表格演示文稿的读写编辑
- **集成类插件**：覆盖 Google Ads、Google Analytics、Google Search Console、Gong、Salesforce 等，支持广告投放报告、GA4 数据分析、搜索表现查询、销售洞察与 CRM 数据拉取

**技术亮点**: 采用 TypeScript 开发；插件采用标准化清单结构（`plugin.json`），每个插件独立成目录，便于单独维护与市场分发；部分插件引入并行子代理编排、结构化交接等代理协作模式。

---
## 6. [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)
- **语言**: TypeScript
- **Stars**: 216,287
- **简介**: Firecrawl is the knowledge infrastructure to make your agents smarter. It connects your agents to the web, and to Alexandria, our library of everything else.

### AI 总结
**简介**: Firecrawl 是为 AI Agent 提供知识基础设施的工具，将 Agent 连接到 Web 以及 Alexandria 数据源库，使其能够搜索、读取网页并基于内容执行操作。

**核心功能**:
- **Scrape**：将任意网页转换为干净的 Markdown、结构化 JSON、截图等内容，适合 AI Agent 低 token 消耗地使用
- **Search**：搜索网络并获取搜索结果的完整内容
- **Alexandria**：接入公司文件、法院记录、研究论文等数据提供商，直接从源头获取答案
- **三种使用方式**：Firecrawl Local（本地单二进制，含 MCP Server 与本地 API）、Firecrawl Cloud（云端规模化服务）、Self-hosting（基于 `apps/api` 自行部署完整服务）
- **多语言 SDK**：提供 Python、Node.js 等 SDK，同时支持 cURL 与 CLI 调用

**技术亮点**: 使用 TypeScript 开发；可处理 JavaScript 重度渲染页面与动态应用，面向实时 AI Agent 构建；提供 MCP Server 便于 Agent 集成；支持 Keyless 模式（每月 1000 免费额度，无需 API Key 或注册），可通过 `npx firecrawl-cli` 快速试用。

---
## 7. [nginx/nginx](https://github.com/nginx/nginx)
- **语言**: C
- **Stars**: 34,362
- **简介**: The official NGINX Open Source repository.

### AI 总结
**简介**: NGINX 官方开源仓库，是全球最流行的 Web 服务器、高性能负载均衡器、反向代理、API 网关和内容缓存软件，采用 C 语言编写，基于简化的 2-clause BSD 类许可证分发。

**核心功能**:
- Web 服务器：提供高性能的静态内容服务
- 负载均衡与反向代理：支持高并发流量分发
- API 网关：统一管理与路由 API 请求
- 内容缓存：加速内容响应、降低后端压力
- 模块化架构：通过静态或动态模块扩展功能（可用 `nginx -V` 查看已编译的静态模块）
- 支持 TLS 加密、限流（Rate limiting）等能力

**技术亮点**: 采用模块化设计（静态/动态模块分离），支持源码编译与各主流操作系统（Linux、FreeBSD、Windows 等）的二进制安装；项目状态为 Active（稳定且持续开发），由 F5, Inc 提供企业版发行、商业支持与培训。

---
## 8. [openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino)
- **语言**: C++
- **Stars**: 13,751
- **简介**: OpenVINO™ is an open source toolkit for optimizing and deploying AI inference

### AI 总结
**简介**: OpenVINO™ 是 Intel 开源的一款用于优化和部署深度学习模型推理的工具包，主要使用 C++ 编写。

**核心功能**:
- **推理优化**：提升计算机视觉、语音识别、生成式 AI、自然语言处理（含大小语言模型）等任务的深度学习性能
- **灵活模型支持**：支持 PyTorch、TensorFlow、ONNX、Keras、PaddlePaddle、JAX/Flax 训练的模型，可通过 Optimum Intel 直接集成 Hugging Face Hub 上的 transformers 和 diffusers 模型，无需原始框架即可转换部署
- **广泛平台兼容**：支持 CPU（x86、ARM）、GPU（Intel 集成与独立显卡）及 AI 加速器（Intel NPU），覆盖从边缘到云的部署场景
- **社区与生态**：活跃社区持续推动各领域深度学习性能提升

**技术亮点**: 采用 C++ 实现，提供 Python、Node.js、Anaconda、Homebrew 等多渠道分发（如 `pip install openvino`）；配套丰富的 Notebooks 教程，涵盖 LLM 聊天机器人、YOLOv11 优化、文生图、LLaVa 多模态助手、Whisper 语音识别等典型场景。

---
## 9. [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)
- **语言**: HTML
- **Stars**: 78,611
- **简介**: Editorial diagram design for Claude Code, Codex, GitHub Copilot, Cursor, Factory Droid, Qoder, and Pi. 54 diagram types. Self-contained HTML + SVG. No shadows. No Mermaid slop.

### AI 总结
**简介**: 一个面向 AI 编程代理（Claude Code、Cursor、Copilot 等）的图表绘制技能，用自然语言指令生成品牌化的自包含 HTML + SVG 图表文件。

**核心功能**:
- 支持 54 种图表类型，涵盖架构图、象限图、时序图等，由代理自动选择类型并说明方案
- 输出单个自包含 `.html` 文件，双击即可打开，无需外部依赖
- 支持品牌适配：可导入目标网站（如 `https://yoursite.com`）的配色与字体，使图表风格与站点一致
- 支持从 draw.io、Mermaid、Excalidraw、PlantUML 导入，并可导出为 PNG / SVG
- 通过 `npx skills add` 一行命令安装，兼容 Claude Code、Cursor、Codex、GitHub Copilot、Gemini CLI、Cline、Windsurf 等多种代理宿主

**技术亮点**: 纯 HTML + SVG 渲染，无阴影、拒绝 Mermaid 风格的低质输出；以 Agent Skill 形式分发，支持 Claude Code 插件市场安装与自动更新；MIT 开源许可。

---
## 10. [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)
- **语言**: Python
- **Stars**: 80,261
- **简介**: The #1 agentic social search engine. AI agent skill that researches any topic across Reddit, X, YouTube, TikTok, HN, Polymarket & 15+ sources.

### AI 总结
**简介**: 一个基于 AI Agent 的社交搜索引擎技能，可跨 Reddit、X、YouTube、TikTok、HN、Polymarket 等 15+ 平台并行检索任意话题，并按真实用户互动数据评分后由 AI 综合成一份简报。

**核心功能**:
- 多平台并行搜索：同时检索 Reddit、X、YouTube、TikTok、Hacker News、Polymarket、GitHub、arXiv、Techmeme、专利与招聘页面等信息源
- 真实互动评分：依据 Reddit 点赞、X 喜欢、YouTube 转录、TikTok 互动、Polymarket 真金白银赔率等信号排序，而非编辑推荐
- AI Agent 综合简报：由 AI 裁判将多源结果合成为一份结构化摘要
- 零配置开箱即用：Reddit、HN、Polymarket、GitHub 无需配置即可使用，设置向导可在 30 秒内解锁 X、YouTube、TikTok、arXiv 等来源
- 多宿主安装：支持 Claude Code 插件市场一键安装，也支持 Codex、Cursor、Copilot、Gemini CLI 等 50+ Agent Skills 宿主（通过 `npx skills add`）

**技术亮点**: 采用 Python 实现；基于 Agent Skills 规范分发；通过用户自带的 API Key 与浏览器会话桥接各平台封闭生态，使单个 Agent 能跨平台统一检索与打分；运行时规范以 `skills/last30days/SKILL.md` 为唯一事实来源，并配有 GitHub Actions 校验流程。

---

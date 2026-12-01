---
tags:
  - github-trending
  - daily
date: 2026-12-01
created: 2026-12-01T01:55:43.791Z
---

# 2026-12-01 GitHub Trending Top 10

## 1. [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)
- **语言**: Python
- **Stars**: 30,260
- **简介**: A Claude Code skill bundle for bug hunting and external red-team work - 85 skills, 16 slash commands, 681 disclosed-report patterns curated across 24 core vulnerability classes, plus enterprise identity + infrastructure attack matrices.

### AI 总结
**简介**: Claude-BugHunter 是一个面向漏洞赏金与外部红队工作的 Claude Code 技能包，内置 85 个技能、16 个斜杠命令，以及覆盖 24 类核心漏洞的 681 条公开披露报告模式。

**核心功能**:
- **思维框架层**：`bb-methodology` 与 `redteam-mindset` 提供五阶段非线性工作流、批判性思维框架和红队操作纪律
- **Web 应用狩猎层**：58 个 `hunt-*` 技能，源自 681 份 HackerOne 披露报告，包含各类漏洞的检测模式、Payload、绕过表和攻击链模板
- **企业边界攻击层**：覆盖 M365/Entra、Okta、vCenter、SSL-VPN 设备、SharePoint、云 IAM 等平台的 2024–2026 年 CVE 链与凭据后提权
- **交付与合规层**：`triage-validation`、报告生成与 `evidence-hygiene`，含 7 问门禁、VRT 感知严重性评级、OOS 反驳、PII 脱敏和红队交付物
- **自动触发**：用自然语言描述测试目标即可自动加载对应技能，无需按名称调用
- **辅助工具**：`hunt` 项目目录脚手架、Burp MCP 集成、`cbh` 命令行运行器

**技术亮点**: 以 Python 实现；提供插件市场安装（命名空间隔离、随版本更新）与脚本复制安装两种方式；集成 HackerOne MCP（可选 API 凭据，公开工具无需认证即可使用）；已在授权红队项目及 DVWA、OWASP Juice Shop、Hacker101 等公开训练平台验证。

---
## 2. [obra/superpowers](https://github.com/obra/superpowers)
- **语言**: Shell
- **Stars**: 330,867
- **简介**: An agentic skills framework & software development methodology that works.

### AI 总结
**简介**: Superpowers 是一套面向编码智能体的完整软件开发方法论，基于可组合的技能（skills）与初始指令构建，让智能体自动按规范流程开发。

**核心功能**:
- 启动时先引导智能体澄清真实需求，而非直接写代码，并将规格分块呈现以便阅读确认
- 设计确认后生成清晰的实现计划，强调红/绿 TDD、YAGNI 与 DRY 原则
- 通过“子智能体驱动开发”流程逐个执行工程任务，自动检查与审查，可长时间自主推进
- 技能自动触发，无需额外操作，智能体即具备 Superpowers 能力
- 支持多种编码工具安装接入（Claude Code、Codex、Cursor、Gemini CLI、GitHub Copilot CLI、Qwen Code 等十余种）

**技术亮点**: 以 Shell 实现；采用可组合技能架构与自动触发机制；提供多平台插件/扩展安装方式（如 Claude 插件市场、Gemini extensions、Droid marketplace 等）；支持企业级商业服务与遥测（Visual companion telemetry）。

---
## 3. [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything)
- **语言**: Python
- **Stars**: 68,861
- **简介**: "CLI-Anything: Making ALL Software Agent-Native" -- CLI-Hub: https://clianything.cc/

### AI 总结
**简介**: CLI-Anything 是香港大学数据科学实验室（HKUDS）开源的项目，旨在通过自动生成命令行接口（CLI），让所有软件都能被 AI Agent 原生调用，弥合 AI 智能体与现有软件生态之间的鸿沟。

**核心功能**:
- **一键生成 CLI**：为任意软件生成 agent-ready 的命令行接口，可对接 Pi、OpenClaw、nanobot、Cursor、Claude Code 等 AI Agent 工具。
- **CLI-Hub 社区中心**：通过 `pip install cli-anything-hub` 后执行 `cli-hub install <name>`，即可浏览、安装和管理社区构建的各类 CLI，并支持通过 PR 贡献自己的 CLI。
- **多模态产物生成**：演示中 AI Agent 借助生成的 CLI 配合预览、实时预览与轨迹循环，可产出 CAD 构建、3D 场景、图表、游戏玩法、字幕等真实成果。

**技术亮点**: 基于 Python（≥3.10）开发，采用 Click（≥8.0）构建命令行界面，使用 pytest 进行单元与端到端测试（2,461 项测试通过、覆盖率 100%），输出同时支持 JSON 与人类可读格式；采用 Apache 2.0 许可，并配有 arXiv 技术报告。

---
## 4. [jingyaogong/minimind](https://github.com/jingyaogong/minimind)
- **语言**: Python
- **Stars**: 73,722
- **简介**: 🧠 两小时从 0 训出你的 64M 大模型。Train your own 64M LLM from scratch in 2 hours.

### AI 总结
**简介**: MiniMind 是一个从零开始、仅需约 3 元成本和 2 小时训练即可复现 64M 超小语言模型的开源项目，同时是一套面向 LLM 入门与实践的完整教程。

**核心功能**:
- 提供完整的 MiniMind-LLM 结构代码（Dense + MoE），主线结构对齐 Qwen3 / Qwen3-MoE 生态
- 覆盖 Pretrain、SFT、LoRA、RLHF-DPO、RLAIF（PPO / GRPO / CISPO）、Tool Use、Agentic RL、自适应思考与模型蒸馏等全流程训练代码
- 提供 Tokenizer 与分词器训练代码，支持 `<tool_call>`、`<tool_response>`、`<think>` 等模板标记
- 开源全阶段高质量数据集（收集、蒸馏、清洗、去重）
- 提供兼容 OpenAI API 协议的极简服务端与基于 Streamlit 的聊天 WebUI
- 支持在 C-Eval、C-MMLU、OpenBookQA 等第三方测评集上评测，并支持 YaRN 长文本外推

**技术亮点**:
- 所有核心算法与模块均使用 PyTorch 原生从 0 实现，不依赖第三方高层抽象接口
- 兼容 `transformers`、`trl`、`peft` 等主流框架，以及 `llama.cpp`、`vllm`、`ollama` 等推理引擎和 `Llama-Factory` 训练框架
- 支持单机单卡与单机多卡（DDP、DeepSpeed）训练，支持 wandb / swanlab 可视化与动态启停
- 模型极其轻量，最小版本体积约为 GPT-3 的 1/2700，普通个人 GPU 即可完成训练与复现
- 衍生拓展视觉模型 MiniMind-V、多模态 Omni 模型 MiniMind-O、扩散语言模型与线性模型等方向

---
## 5. [cursor/plugins](https://github.com/cursor/plugins)
- **语言**: TypeScript
- **Stars**: 20,640
- **简介**: Cursor plugin specification and official plugins

### AI 总结
**简介**: Cursor 官方插件仓库，为开发者工具、框架和 SaaS 产品提供标准化插件，每个插件以独立目录形式存在，并包含自己的 `.cursor-plugin/plugin.json` 清单。

**核心功能**:
- **开发工具类插件**：覆盖分支审查（Thermos）、并行任务编排（Orchestrate）、PR 差异画布（PR Review Canvas）、文档画布（Docs Canvas）、Agent 兼容性扫描（Agent Compatibility）、CLI 设计规范（CLI for Agents）等。
- **插件开发与学习**：提供插件脚手架与校验（Create Plugin）、迭代式 AI 循环（Ralph Loop）、教学技能映射（Teaching）、持续学习记忆更新（Continual Learning）。
- **第三方 SaaS 集成**：集成 Gmail、Google Drive/Calendar/Docs/Sheets/Slides、Google Ads/Analytics/Search Console、Gong、Salesforce 等生产力与营销工具。
- **SDK 与平台能力**：提供 TypeScript SDK（Cursor SDK）及基于 Cursor Origin API 的应用构建技能（Origin Apps）。

**技术亮点**: 采用 TypeScript 开发；插件以独立目录 + 标准化 manifest 的模块化架构组织，便于单独发布与维护；涵盖多 Agent 并行编排、子代理协作与结构化交接等 Agent 工程实践。

---
## 6. [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)
- **语言**: TypeScript
- **Stars**: 213,807
- **简介**: Firecrawl is the knowledge infrastructure to make your agents smarter. It connects your agents to the web, and to Alexandria, our library of everything else.

### AI 总结
**简介**: Firecrawl 是面向 AI Agent 的知识基础设施，将 Agent 连接到 Web 和 Alexandria 数据源库，帮助 Agent 更智能地获取和利用信息。

**核心功能**:
- **Scrape**：将任意网页转换为干净的 Markdown、结构化 JSON、截图等内容，支持 JavaScript 渲染的动态页面
- **Search**：搜索 Web 并直接返回结果页面的完整内容
- **Alexandria 数据源**：调用公司文件、法院记录、研究论文等数据提供方，从源头获取答案
- **三种使用方式**：Firecrawl Local（本地单二进制运行，含 MCP Server 和本地 API）、Firecrawl Cloud（规模化托管，无需自建）、Self-hosting（基于 `apps/api` 自部署完整服务）
- **Keyless 免费额度**：无需注册或 API Key，每月 1,000 免费额度，支持 MCP、CLI 和 API

**技术亮点**: 使用 TypeScript 开发；提供 Python、Node.js、cURL、CLI 多语言 SDK 与调用方式；内置 MCP Server 便于 Agent 集成；针对实时 AI Agent 场景优化速度与 token 消耗。

---
## 7. [nginx/nginx](https://github.com/nginx/nginx)
- **语言**: C
- **Stars**: 34,024
- **简介**: The official NGINX Open Source repository.

### AI 总结
**简介**: NGINX 官方开源仓库，全球最流行的 Web 服务器、高性能负载均衡器、反向代理、API 网关和内容缓存软件，采用 C 语言编写并以简化 BSD 许可证发布。

**核心功能**:
- Web 服务器：提供静态内容服务与 HTTP 请求处理
- 负载均衡与反向代理：支持高性能流量分发与后端代理
- API 网关：统一管理 API 流量入口
- 内容缓存：加速内容响应、降低后端压力
- 模块化架构：通过静态或动态模块按需扩展功能
- TLS 加密、限流等常用能力开箱即用

**技术亮点**: 基于 C 语言实现的高性能事件驱动架构；模块化设计，支持静态模块（编译期集成）与动态模块（运行时加载）；提供跨平台二进制包（Linux、FreeBSD、Windows 等）；官方建议通过官方软件包或源码安装以确保获得最新特性与安全补丁。

---
## 8. [openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino)
- **语言**: C++
- **Stars**: 13,318
- **简介**: OpenVINO™ is an open source toolkit for optimizing and deploying AI inference

### AI 总结
**简介**: OpenVINO™ 是 Intel 开源的一款用于优化和部署深度学习模型推理的 C++ 工具包，支持从边缘到云端的多种硬件平台。

**核心功能**:
- **推理优化**：提升计算机视觉、语音识别、生成式 AI、自然语言处理（含大/小语言模型）等任务的深度学习性能
- **灵活模型支持**：兼容 PyTorch、TensorFlow、ONNX、Keras、PaddlePaddle、JAX/Flax 等主流框架训练的模型，并可通过 Optimum Intel 直接集成 Hugging Face Hub 上的 transformers 与 diffusers 模型
- **广泛平台兼容**：支持在 CPU（x86、ARM）、GPU（Intel 集成与独立显卡）及 AI 加速器（Intel NPU）上高效推理
- **多语言分发**：提供 PyPI（Python）、NPM（Node.js）、Anaconda、Homebrew 等安装渠道

**技术亮点**:
- 核心以 C++ 实现，提供 Python / C++ 示例与 Notebook 教程
- 支持无需原始框架即可转换和部署模型
- 配套 OpenVINO Notebooks 提供 LLM 聊天机器人、YOLOv11 优化、文生图、LLaVa 多模态、Whisper 语音识别等实战案例

---
## 9. [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)
- **语言**: HTML
- **Stars**: 76,252
- **简介**: Editorial diagram design for Claude Code, Codex, GitHub Copilot, Cursor, Factory Droid, Qoder, and Pi. 52 diagram types. Self-contained HTML + SVG. No shadows. No Mermaid slop.

### AI 总结
**简介**: 一个面向 AI 编程代理的图表设计技能，用自然语言描述即可生成单文件 HTML + SVG 的编辑级图表，支持 52 种图表类型，覆盖 Claude Code、Codex、GitHub Copilot、Cursor 等主流 Agent 工具。

**核心功能**:
- 用自然语言提示生成图表（如架构图、四象限图、时序图），Agent 自动选择图表类型、说明方案并输出可双击打开的 `.html` 文件
- 提供 52 种图表类型，采用编辑级设计风格（无阴影、拒绝 Mermaid 式粗糙输出）
- 品牌定制：可让技能抓取指定网站的配色与字体，使后续图表与品牌一致
- 支持从 draw.io、Mermaid、Excalidraw、PlantUML 导入，并导出 PNG / SVG
- 通过 `npx skills add` 一行安装，兼容 Cursor、Claude Code、Codex、Gemini CLI、Cline、Windsurf、Amp 等宿主

**技术亮点**: 输出为自包含的单文件 HTML + SVG，无外部依赖；以 Agent Skill 形式分发，提供 Claude Code 插件市场安装与自动更新机制；针对 Claude Desktop 200 文件上传限制提供打包脚本；官方构建仅来自本仓库，并附隐私说明。

---
## 10. [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)
- **语言**: Python
- **Stars**: 78,255
- **简介**: AI agent skill that researches any topic across Reddit, X, YouTube, HN, Polymarket, and the web - then synthesizes a grounded summary

### AI 总结
**简介**: 一个由 AI agent 驱动的搜索技能，能跨 Reddit、X、YouTube、HN、Polymarket 等平台并行检索任意话题，并按真实用户互动数据评分后合成一份有据可依的摘要。

**核心功能**:
- 多平台并行搜索：覆盖 Reddit、X/Twitter、YouTube、Hacker News、Polymarket、GitHub、arXiv、TikTok、Techmeme 等，以及公司相关的专利与招聘页面
- 以真实互动评分：用 Reddit 点赞、X 喜欢、YouTube 转录、TikTok 互动、Polymarket 真金白银赔率等信号排序，而非编辑推荐
- AI agent 综合判断：由 agent 作为评委，将多源信息整合成一份"最近 30 天"的简报
- 零配置开箱即用：Reddit、HN、Polymarket、GitHub 无需配置即可使用，一次性设置向导可在 30 秒内解锁其余平台
- 多宿主安装：支持 Claude Code（插件市场自动更新）、Codex、Cursor、Copilot、Gemini CLI 等 50+ Agent Skills 宿主

**技术亮点**: 基于 Python 实现；采用"自带密钥/浏览器会话"方式打通各平台封闭 API，由 agent 桥接十余个互不相通的平台并交叉评分；运行时技能规范以 `skills/last30days/SKILL.md` 为唯一事实来源，配合 GitHub Actions 进行校验。

---

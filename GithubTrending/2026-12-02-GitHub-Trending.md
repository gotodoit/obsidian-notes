---
tags:
  - github-trending
  - daily
date: 2026-12-02
created: 2026-12-02T01:55:44.007Z
---

# 2026-12-02 GitHub Trending Top 10

## 1. [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)
- **语言**: Python
- **Stars**: 31,814
- **简介**: A Claude Code skill bundle for bug hunting and external red-team work - 85 skills, 16 slash commands, 681 disclosed-report patterns curated across 24 core vulnerability classes, plus enterprise identity + infrastructure attack matrices.

### AI 总结
**简介**: Claude-BugHunter 是一个面向漏洞挖掘和外部红队工作的 Claude Code 技能包，将 Claude 从聊天机器人转变为具备资深漏洞研究员思维的实战助手。

**核心功能**:
- **思维框架**：通过 `bb-methodology` 和 `redteam-mindset` 提供五阶段非线性工作流、批判性思维框架和红队操作纪律
- **Web 应用狩猎**：58 个 `hunt-*` 技能，基于 681 份公开 HackerOne 报告整理，包含各类漏洞的检测模式、Payload、绕过表和攻击链模板
- **边界突破**：覆盖企业平台攻击链（M365/Entra、Okta、vCenter、SSL-VPN、SharePoint、云 IAM），含 2024–2026 年 CVE 链及凭据后提权
- **交付与合规**：提供 `triage-validation`、报告撰写和 `evidence-hygiene`，包含 7 问门禁、VRT 感知严重性评级、OOS 反驳、PII 脱敏和红队交付物

**技术亮点**: 基于 Claude Code 技能系统，支持插件市场一键安装或脚本复制安装；内置 85 个技能、16 个斜杠命令，按主题自动触发无需手动调用；集成 Burp MCP 与 HackerOne MCP（可选 API 凭据）；附带 `cbh` CLI 终端运行器和 `hunt` 项目脚手架；已在授权红队、漏洞赏金及 DVWA、OWASP Juice Shop、Hacker101 等公开训练平台验证。

---
## 2. [obra/superpowers](https://github.com/obra/superpowers)
- **语言**: Shell
- **Stars**: 330,617
- **简介**: An agentic skills framework & software development methodology that works.

### AI 总结
**简介**: Superpowers 是一套面向编码智能体的完整软件开发方法论，基于可组合的“技能”构建，让 AI 智能体自动遵循规范化的开发流程。

**核心功能**:
- **需求澄清与规格梳理**：智能体不会直接写代码，而是先引导用户明确真实目标，并将规格分块展示以便阅读确认。
- **实现计划生成**：产出足够清晰的实现计划，强调真正的红/绿 TDD、YAGNI 与 DRY 原则。
- **子智能体驱动开发**：用户确认后启动子智能体逐项完成工程任务，自动检查与评审，可长时间自主推进而不偏离计划。
- **自动触发**：技能会自动生效，无需额外操作即可为编码智能体赋予该能力。
- **多平台安装支持**：覆盖 Claude Code、Codex、Cursor、Gemini CLI、GitHub Copilot CLI、Qwen Code 等多种编码工具。

**技术亮点**: 以 Shell 为主要语言；采用可组合技能（composable skills）架构，配合初始指令确保智能体主动调用；按不同 harness 分别安装；提供官方与自建插件市场两种分发方式，并支持商业支持服务。

---
## 3. [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything)
- **语言**: Python
- **Stars**: 69,456
- **简介**: "CLI-Anything: Making ALL Software Agent-Native" -- CLI-Hub: https://clianything.cc/

### AI 总结
**简介**: CLI-Anything 是香港大学数据智能实验室（HKUDS）开源的项目，旨在通过自动生成命令行接口（CLI），让所有软件都能被 AI Agent 原生调用，弥合 AI Agent 与现有软件生态之间的鸿沟。

**核心功能**:
- **软件 Agent 化**：为任意软件生成可供 AI Agent 使用的 CLI 封装，使 Pi、OpenClaw、nanobot、Cursor、Claude Code 等 Agent 能够直接操作各类软件。
- **CLI-Hub 社区仓库**：提供统一的 CLI 分发中心，通过 `pip install cli-anything-hub` 安装后可用 `cli-hub install <name>` 浏览、安装和管理社区构建的 CLI，并支持通过 PR 贡献自己的 CLI。
- **多场景实际产出**：演示中 AI Agent 借助生成的 CLI 配合预览、实时预览与轨迹循环，完成 CAD 建模、3D 场景、图表、游戏玩法、字幕等真实产物。
- **社区共建机制**：支持贡献者注册、CLI 需求愿望单提交，以及 Hermes 编排技能、ArcGIS Pro 等新 CLI 的持续提案与接入。

**技术亮点**: 基于 Python（≥3.10）开发，使用 Click 构建命令行界面，pytest 测试全部通过并覆盖单元与端到端测试，输出同时支持 JSON 与人类可读格式；项目提供 arXiv 技术报告，采用 Apache 2.0 许可，并配有中、日、德多语言文档。

---
## 4. [jingyaogong/minimind](https://github.com/jingyaogong/minimind)
- **语言**: Python
- **Stars**: 74,318
- **简介**: 🧠 两小时从 0 训出你的 64M 大模型。Train your own 64M LLM from scratch in 2 hours.

### AI 总结
**简介**: MiniMind 是一个从零训练超小语言模型（约 64M 参数）的开源项目，主打低成本（约 3 元 GPU 租用成本）、短耗时（约 2 小时 SFT），并提供完整的 LLM 训练链路与教程。

**核心功能**:
- 提供完整的 MiniMind-LLM 结构代码（Dense + MoE），主线结构对齐 Qwen3 / Qwen3-MoE 生态
- 覆盖 Pretrain、SFT、LoRA、RLHF-DPO、RLAIF（PPO / GRPO / CISPO）、Tool Use、Agentic RL、自适应思考与模型蒸馏等全流程训练
- 提供 Tokenizer 训练代码，支持 `<tool_call>`、`<tool_response>`、`<think>` 等模板标记
- 开源全阶段高质量数据集（收集、蒸馏、清洗、去重）
- 提供兼容 OpenAI API 协议的极简服务端与 Streamlit 聊天 WebUI，支持思考展示与多轮 Tool Call
- 支持第三方测评集评测（C-Eval、C-MMLU、OpenBookQA 等）及 YaRN 长文本外推

**技术亮点**:
- 核心算法与模块均使用 PyTorch 原生从零实现，不依赖第三方高层抽象接口
- 兼容 `transformers`、`trl`、`peft` 等主流框架，以及 `llama.cpp`、`vllm`、`ollama`、`Llama-Factory` 等推理/训练工具
- 支持单机单卡与多卡训练（DDP、DeepSpeed），集成 wandb / swanlab 可视化与动态启停训练
- 体积约为 GPT-3 的 1/2700，普通个人 GPU 即可完成训练与复现
- 已拓展视觉模型 MiniMind-V、多模态 Omni 模型 MiniMind-O、扩散语言模型与线性模型等衍生方向

---
## 5. [cursor/plugins](https://github.com/cursor/plugins)
- **语言**: TypeScript
- **Stars**: 20,864
- **简介**: Cursor plugin specification and official plugins

### AI 总结
**简介**: Cursor 官方插件仓库，收录面向主流开发工具、框架和 SaaS 产品的插件，每个插件均为独立目录，并通过 `.cursor-plugin/plugin.json` 清单进行声明。

**核心功能**:
- 提供开发工具类插件，如 Thermos（深度安全与正确性审计）、Orchestrate（并行云 Agent 任务编排）、Advisor（重大决策前咨询更强模型）、PR Review Canvas（按重要性分组的 PR 差异评审）等
- 提供第三方集成插件，覆盖 Gmail、Google Drive/Calendar/Docs/Sheets/Slides、Google Ads/Analytics/Search Console、Gong、Salesforce 等
- 提供插件开发支持：`create-plugin` 用于脚手架生成与校验新 Agent 插件，`cursor-sdk` 支持用 TypeScript SDK 构建应用与自动化
- 提供工作流与学习类插件，如 Cursor Team Kit（CI、代码评审、发布等团队流程）、Continual Learning（基于对话记录增量更新 AGENTS.md 记忆）、Teaching（技能映射与学习复盘）

**技术亮点**: 采用 TypeScript 开发；插件以仓库根目录下的独立目录组织，配合统一 manifest 规范，便于发现、分发与市场展示；涵盖多 Agent 并行编排、CLI 兼容性扫描、语音交互（Grok Voice）等前沿 Agent 工程模式。

---
## 6. [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)
- **语言**: TypeScript
- **Stars**: 214,584
- **简介**: Firecrawl is the knowledge infrastructure to make your agents smarter. It connects your agents to the web, and to Alexandria, our library of everything else.

### AI 总结
**简介**: Firecrawl 是一个为 AI Agent 提供知识基础设施的开源项目，帮助 Agent 连接 Web 及 Alexandria 数据源，以获取更智能的信息。

**核心功能**:
- **Firecrawl Local**：提供单机二进制版本，可在本地生成干净的 Markdown、为 Agent 提供 MCP 服务器，并在 localhost 上提供 Firecrawl API。
- **Firecrawl Cloud**：在云端按需扩展 Local 的全部能力，无需自行维护浏览器或机器，并额外提供搜索、Alexandria、Interact 和 Agent 功能。
- **自托管**：支持从 `apps/api` 部署完整的 Firecrawl 服务器到自有基础设施。
- **Search**：搜索 Web 并直接获取结果的完整内容。
- **Scrape**：从任意页面提取干净的 Markdown、结构化 JSON、截图等内容。
- **SDK 支持**：提供 Python、Node.js、cURL、CLI 等多种调用方式。

**技术亮点**: 基于 TypeScript 开发；可处理 JavaScript 重度页面和动态应用；为实时 AI Agent 设计，注重速度；通过 Alexandria 直接调用数据提供商获取公司文件、法院记录、研究论文等源数据；输出干净 Markdown 或结构化数据，减少 token 消耗。

---
## 7. [nginx/nginx](https://github.com/nginx/nginx)
- **语言**: C
- **Stars**: 34,155
- **简介**: The official NGINX Open Source repository.

### AI 总结
**简介**: NGINX 官方开源仓库，全球最流行的 Web 服务器、高性能负载均衡器、反向代理、API 网关和内容缓存软件。

**核心功能**:
- Web 服务器：提供高性能的静态内容服务
- 负载均衡：支持多种策略分发流量至后端服务
- 反向代理与 API 网关：转发请求、统一入口管理
- 内容缓存：加速内容分发、降低后端压力
- TLS/SSL 加密：支持安装证书并启用加密传输
- 限流（Rate Limiting）：控制请求速率以保护服务
- 模块化扩展：支持静态模块与动态模块按需构建

**技术亮点**: 使用 C 语言开发，采用模块化架构（静态/动态模块可配置编译）；以事件驱动、异步非阻塞模型实现高并发性能；采用简化的 2-clause BSD 类许可证开源，企业版与商业支持由 F5 提供。

---
## 8. [openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino)
- **语言**: C++
- **Stars**: 13,478
- **简介**: OpenVINO™ is an open source toolkit for optimizing and deploying AI inference

### AI 总结
**简介**: OpenVINO™ 是 Intel 开源的一款用于优化和部署深度学习模型推理的 C++ 工具包。

**核心功能**:
- **推理优化**：提升计算机视觉、语音识别、生成式 AI、自然语言处理（大/小语言模型）等任务的深度学习性能。
- **灵活的模型支持**：兼容 PyTorch、TensorFlow、ONNX、Keras、PaddlePaddle、JAX/Flax 等框架训练的模型，并可通过 Optimum Intel 直接集成 Hugging Face Hub 上的 transformers 和 diffusers 模型，无需原始框架即可转换部署。
- **广泛的平台兼容性**：支持从边缘到云端的部署，可在 CPU（x86、ARM）、GPU（Intel 集成与独立显卡）及 AI 加速器（Intel NPU）上推理。
- **活跃的社区生态**：提供丰富的教程、Notebook 示例（LLM 聊天机器人、YOLOv11、文生图、LLaVa 多模态、Whisper 语音识别等）及 Python/C++ 示例。

**技术亮点**: 以 C++ 实现，提供 Python、Node.js（NPM）、Anaconda、Homebrew 等多渠道分发（如 `pip install openvino`）；支持跨框架模型转换与部署，并针对 Intel 硬件（CPU/GPU/NPU）进行推理加速。

---
## 9. [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)
- **语言**: HTML
- **Stars**: 77,191
- **简介**: Editorial diagram design for Claude Code, Codex, GitHub Copilot, Cursor, Factory Droid, Qoder, and Pi. 54 diagram types. Self-contained HTML + SVG. No shadows. No Mermaid slop.

### AI 总结
**简介**: 一个面向 AI 编程代理的图表绘制技能，用纯 HTML + SVG 生成自包含的编辑级图表文件，支持 54 种图表类型。

**核心功能**:
- 支持 54 种图表类型，代理可根据自然语言需求自动选择图表类型并说明方案
- 输出单个自包含 `.html` 文件，双击即可打开，无需外部依赖
- 可通过站点 URL 导入品牌配色与字体，使图表风格与品牌一致
- 支持从 draw.io、Mermaid、Excalidraw、PlantUML 导入，并可导出 PNG / SVG
- 兼容 Cursor、Claude Code、Codex、GitHub Copilot、Qoder 等多种代理宿主

**技术亮点**: 基于 Agent Skills 规范分发（`npx skills add` 一键安装），纯 HTML + SVG 渲染，无阴影、拒绝 Mermaid 式粗糙风格；提供 Claude Code 插件市场安装与自动更新，MIT 开源。

---
## 10. [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)
- **语言**: Python
- **Stars**: 78,973
- **简介**: AI agent skill that researches any topic across Reddit, X, YouTube, HN, Polymarket, and the web - then synthesizes a grounded summary

### AI 总结
**简介**: 一个由 AI Agent 驱动的搜索技能，能并行检索 Reddit、X、YouTube、Hacker News、Polymarket 和网页等多个平台，按真实用户的互动数据排序并合成一份有据可依的摘要。

**核心功能**:
- 跨平台并行搜索：覆盖 Reddit、X、YouTube、TikTok、Hacker News、Polymarket、GitHub、arXiv、Techmeme 等十余个来源，突破单一 AI 平台的访问限制
- 按真实互动排序：以 Reddit 点赞、X 喜欢、YouTube 字幕、TikTok 互动、Polymarket 真金白银赔率等作为评分依据，而非编辑推荐
- AI Agent 综合研判：由 AI 裁判将多平台结果合成为一份聚焦近 30 天的结构化简报
- 零配置即用：Reddit、HN、Polymarket、GitHub 及专利/招聘页面开箱即用，配置向导可在 30 秒内解锁 X、YouTube、TikTok、arXiv 等更多来源
- 多宿主安装：支持 Claude Code 插件市场、`npx skills add` 全局安装，兼容 Codex、Cursor、Copilot、Gemini CLI 等 50+ Agent Skills 宿主

**技术亮点**: 采用“自带密钥/浏览器会话”的桥接架构，将各自独立、拥有不同 API 与鉴权的封闭平台统一接入同一 Agent 并行检索；以 Python 实现，v4 流水线规范以 `skills/last30days/SKILL.md` 为唯一事实来源，并配套 GitHub Actions 验证工作流。

---

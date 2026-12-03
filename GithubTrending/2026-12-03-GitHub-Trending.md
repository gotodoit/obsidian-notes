---
tags:
  - github-trending
  - daily
date: 2026-12-03
created: 2026-12-03T01:55:44.850Z
---

# 2026-12-03 GitHub Trending Top 10

## 1. [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)
- **语言**: Python
- **Stars**: 33,228
- **简介**: A Claude Code skill bundle for bug hunting and external red-team work - 85 skills, 16 slash commands, 681 disclosed-report patterns curated across 24 core vulnerability classes, plus enterprise identity + infrastructure attack matrices.

### AI 总结
**简介**: Claude-BugHunter 是一个面向漏洞挖掘与外部红队工作的 Claude Code 技能包，内置 85 个技能、16 个斜杠命令，以及覆盖 24 类核心漏洞的 681 条公开报告模式。

**核心功能**:
- **方法论与红队思维**：`bb-methodology` 和 `redteam-mindset` 提供五阶段非线性工作流、批判性思维框架与红队操作纪律。
- **Web 应用漏洞挖掘**：58 个 `hunt-*` 技能，基于 681 份已披露 HackerOne 报告整理，包含各类漏洞的检测模式、Payload、绕过表和利用链模板。
- **企业边界攻击**：覆盖 M365/Entra、Okta、vCenter、SSL-VPN 设备、SharePoint、云 IAM 等平台的 2024–2026 CVE 利用链及凭据后提权。
- **成果交付**：`triage-validation`、报告生成与 `evidence-hygiene`，包含 7-Question Gate、VRT 感知的严重性评级、OOS 反驳、PII 脱敏和红队交付物。
- **自动化触发**：用自然语言描述测试目标即可自动加载对应技能，无需按名称调用。

**技术亮点**: 基于 Claude Code 技能系统，支持插件市场安装（命名空间隔离）或脚本复制安装；集成 Burp MCP 与 HackerOne MCP（可选 API 凭据）；提供终端原生 `cbh` CLI（可通过 pipx 独立安装）和 `hunt` 项目脚手架；已在授权红队、漏洞挖掘及 DVWA、OWASP Juice Shop 等公开训练平台上验证。

---
## 2. [obra/superpowers](https://github.com/obra/superpowers)
- **语言**: Shell
- **Stars**: 331,481
- **简介**: An agentic skills framework & software development methodology that works.

### AI 总结
**简介**: Superpowers 是一套面向编码智能体的完整软件开发方法论，基于可组合的技能（skills）和初始指令构建，让 AI 编码代理自动遵循规范化的开发流程。

**核心功能**:
- **需求澄清与规格设计**：智能体不会直接写代码，而是先退一步询问用户真实目标，逐步梳理出规格说明，并以易于阅读的片段形式呈现给用户确认。
- **实现计划生成**：设计确认后，生成清晰到“初级工程师也能照着做”的实施计划，强调 TDD（红/绿）、YAGNI 和 DRY 原则。
- **子代理驱动的开发流程**：用户说“开始”后，启动 subagent-driven-development 流程，由多个代理逐项完成工程任务、检查评审并持续推进，可自主工作数小时而不偏离计划。
- **多平台开箱即用**：技能自动触发，无需额外操作；支持 Claude Code、Codex、Cursor、Gemini CLI、GitHub Copilot CLI、Devin、Factory Droid、Qwen Code 等十余种编码代理工具。

**技术亮点**: 采用可组合技能架构（composable skills），技能可自动触发；以 Shell 为主要实现语言；提供官方插件市场安装方式（如 Claude 官方插件市场、Codex 插件市场），并为不同 harness 提供独立安装命令；支持企业级商业服务与遥测。

---
## 3. [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything)
- **语言**: Python
- **Stars**: 70,006
- **简介**: "CLI-Anything: Making ALL Software Agent-Native" -- CLI-Hub: https://clianything.cc/

### AI 总结
**简介**: CLI-Anything 是香港大学数据科学实验室（HKUDS）开源的项目，旨在将各类软件封装为命令行接口（CLI），让 AI Agent 能够直接调用和操作这些软件，实现“让所有软件成为 Agent 原生”。

**核心功能**:
- 一键将任意软件转化为 Agent 可调用的 CLI，适配 Pi、OpenClaw、nanobot、Cursor、Claude Code 等主流 Agent 框架
- 提供 CLI-Hub 社区中心，可通过 `pip install cli-anything-hub` 安装，并用 `cli-hub install <name>` 浏览、安装和管理社区构建的 CLI
- 支持 AI Agent 通过生成的 CLI 完成实际任务，如 CAD 建模、3D 场景、图表、游戏画面、字幕等真实产物生成
- 提供预览、实时预览和轨迹循环（trajectory loops）等机制辅助 Agent 工作
- 开放社区贡献：可提交 PR 添加新 CLI，也可通过 wishlist 请求支持特定软件

**技术亮点**: 基于 Python（≥3.10）开发，使用 Click 构建命令行界面，Pytest 测试覆盖率 100%（2461 项测试通过），支持 JSON 与人类可读双格式输出，并配套 arXiv 技术报告与 Apache 2.0 开源协议。

---
## 4. [jingyaogong/minimind](https://github.com/jingyaogong/minimind)
- **语言**: Python
- **Stars**: 74,849
- **简介**: 🧠 两小时从 0 训出你的 64M 大模型。Train your own 64M LLM from scratch in 2 hours.

### AI 总结
**简介**: MiniMind 是一个从零开始训练超小语言模型（约 64M 参数）的开源项目，最低仅需约 3 元 GPU 成本与 2 小时即可完成训练，同时提供大模型全阶段训练链路的极简复现代码与教程。

**核心功能**:
- 提供完整 MiniMind-LLM 结构代码（Dense + MoE），主线结构对齐 Qwen3 / Qwen3-MoE 生态
- 覆盖 Pretrain、SFT、LoRA、RLHF-DPO、RLAIF（PPO / GRPO / CISPO）、Tool Use、Agentic RL、自适应思考与模型蒸馏等全流程训练
- 提供 Tokenizer 训练代码及全阶段高质量开源数据集（收集、蒸馏、清洗、去重）
- 支持第三方测评集评测（C-Eval、C-MMLU、OpenBookQA 等）及 YaRN 长文本外推
- 提供兼容 OpenAI API 的极简服务端与基于 Streamlit 的聊天 WebUI，支持思考展示与多轮 Tool Call
- 拓展视觉模型 MiniMind-V、多模态 Omni 模型 MiniMind-O、扩散语言模型与线性模型

**技术亮点**:
- 核心算法与模块均使用 PyTorch 原生从零实现，不依赖第三方高层抽象接口
- 兼容 transformers / trl / peft 及 llama.cpp、vllm、ollama、Llama-Factory 等主流框架
- 支持单机单卡与多卡训练（DDP、DeepSpeed），集成 wandb / swanlab 可视化与动态启停训练
- 主线最小版本体积约为 GPT-3 的 1/2700，面向个人 GPU 快速训练与复现
- 采用 Apache 2.0 协议完全开源免费

---
## 5. [cursor/plugins](https://github.com/cursor/plugins)
- **语言**: TypeScript
- **Stars**: 21,115
- **简介**: Cursor plugin specification and official plugins

### AI 总结
**简介**: Cursor 官方插件仓库，汇集面向主流开发工具、框架与 SaaS 产品的插件，每个插件均为独立目录并自带 `.cursor-plugin/plugin.json` 清单。

**核心功能**:
- **开发流程增强**：提供 `cursor-team-kit`（CI、代码审查、发布自动化）、`thermos`（深度安全/正确性审计与代码质量评分）、`pr-review-canvas`（按重要性分组渲染 PR 差异）等插件。
- **Agent 与工作流编排**：包括 `orchestrate`（将大任务拆分至并行云 Agent）、`ralph-loop`（迭代式自引用 AI 循环）、`advisor`（重大决策前咨询更强模型）、`agent-compatibility`（仓库兼容性扫描）。
- **插件开发与 SDK**：`create-plugin` 用于脚手架生成与校验新插件，`cursor-sdk` 支持用 TypeScript SDK 构建应用与自动化脚本。
- **CLI 与集成设计**：`cli-for-agent` 提供编码 Agent 可靠运行 CLI 的设计模式，`origin-apps` 支持基于 Cursor Origin API 构建应用。
- **生产力与第三方集成**：涵盖 Gmail、Google Drive/Calendar/Docs/Sheets/Slides 等生产力插件，以及 Google Ads、Analytics、Search Console、Gong、Salesforce 等 SaaS 集成。

**技术亮点**: 项目以 TypeScript 为主要语言；采用根目录独立插件目录 + 统一清单文件的模块化结构，便于插件独立维护与市场分发；插件覆盖从本地开发自动化到云端并行 Agent 编排的完整链路。

---
## 6. [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)
- **语言**: TypeScript
- **Stars**: 215,478
- **简介**: Firecrawl is the knowledge infrastructure to make your agents smarter. It connects your agents to the web, and to Alexandria, our library of everything else.

### AI 总结
**简介**: Firecrawl 是为 AI Agent 构建的知识基础设施，将 Agent 连接到整个 Web 以及 Alexandria 数据资源库，让 Agent 能搜索、读取网页并基于数据采取行动。

**核心功能**:
- **网页抓取（Scrape）**：将任意网页（包括 JavaScript 重度渲染的动态页面）转换为干净的 Markdown、结构化 JSON 及截图等格式，减少 Agent 的 token 消耗
- **网页搜索（Search）**：搜索 Web 并直接返回结果页面的完整内容
- **Alexandria 数据接入**：调用数据提供商获取公司文件、法院记录、研究论文等，从源头获得答案
- **三种使用形态**：Firecrawl Local（本地单二进制，含 MCP Server 与 localhost API）、Firecrawl Cloud（云端规模化，额外提供 Search、Alexandria、Interact 和 Agent）、自托管部署（从 `apps/api` 部署完整服务）
- **多语言接入**：提供 Python、Node.js SDK，以及 cURL 和 CLI 调用方式；支持免注册、免 API Key 的 Keyless 模式（每月 1000 免费额度）

**技术亮点**:
- 使用 TypeScript 开发，仓库同时包含本地版与自托管服务端代码及配套 SDK
- 内置 MCP Server，可直接接入 Agent 现有工具链
- 针对实时 AI Agent 场景优化，强调速度与对真实 Web（动态应用）的适配能力

---
## 7. [nginx/nginx](https://github.com/nginx/nginx)
- **语言**: C
- **Stars**: 34,255
- **简介**: The official NGINX Open Source repository.

### AI 总结
**简介**: NGINX 官方开源仓库，全球最流行的 Web 服务器、高性能负载均衡器、反向代理、API 网关和内容缓存软件。

**核心功能**:
- Web 服务器：提供静态内容服务与请求处理
- 负载均衡：高性能流量分发
- 反向代理与 API 网关：统一入口转发与管理后端服务
- 内容缓存：加速响应并降低后端压力
- 模块化架构：静态/动态模块按需扩展功能

**技术亮点**: 使用 C 语言开发；采用模块化设计（静态模块编译期集成、动态模块运行时加载）；以简化版 2-clause BSD 类许可证开源；企业版发行、商业支持与培训由 F5, Inc 提供。

---
## 8. [openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino)
- **语言**: C++
- **Stars**: 13,618
- **简介**: OpenVINO™ is an open source toolkit for optimizing and deploying AI inference

### AI 总结
**简介**: OpenVINO™ 是 Intel 开源的深度学习推理优化与部署工具包，使用 C++ 编写，支持从边缘到云端的模型高效部署。

**核心功能**:
- **推理优化**：提升计算机视觉、语音识别、生成式 AI、自然语言处理（含大/小语言模型）等任务的深度学习性能
- **灵活模型支持**：兼容 PyTorch、TensorFlow、ONNX、Keras、PaddlePaddle、JAX/Flax 训练的模型，并可通过 Optimum Intel 直接集成 Hugging Face Hub 上的 transformers 与 diffusers 模型，支持脱离原始框架转换部署
- **广泛平台兼容**：支持 CPU（x86、ARM）、GPU（Intel 集成与独立显卡）及 AI 加速器（Intel NPU）推理，降低资源需求
- **丰富生态与教程**：提供 OpenVINO Notebooks、Python/C++ 示例、快速入门指南及活跃社区

**技术亮点**:
- 主要语言为 C++，同时提供 Python、Node.js（NPM）、Anaconda、Homebrew 等多渠道分发
- 支持通过 `pip install -U openvino` 快速安装
- 覆盖 LLM 聊天机器人、YOLOv11 优化、文生图、LLaVa 多模态助手、Whisper 语音识别等主流应用场景

---
## 9. [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)
- **语言**: HTML
- **Stars**: 77,927
- **简介**: Editorial diagram design for Claude Code, Codex, GitHub Copilot, Cursor, Factory Droid, Qoder, and Pi. 54 diagram types. Self-contained HTML + SVG. No shadows. No Mermaid slop.

### AI 总结
**简介**: 一个面向 AI 编码代理的图表生成技能，用自然语言描述需求即可产出单文件 HTML + SVG 的编辑级风格图表，支持 54 种图表类型。

**核心功能**:
- 支持 54 种图表类型，覆盖架构图、象限图、时序图等常见场景
- 用户用自然语言下指令，代理自动选择图表类型、说明方案并生成可直接双击打开的 `.html` 文件
- 可通过 onboarding 抓取用户网站的配色与字体，让生成的图表贴合品牌风格
- 支持从 draw.io、Mermaid、Excalidraw、PlantUML 导入，并可导出 PNG / SVG
- 兼容 Claude Code、Codex、GitHub Copilot、Cursor、Factory Droid、Qoder、Pi 等多种代理宿主，通过 `npx skills add` 一键安装

**技术亮点**: 输出为自包含的 HTML + SVG 单文件，无外部依赖；刻意摒弃阴影效果和 Mermaid 式的粗糙默认样式，追求设计感；采用 Agent Skills 规范分发，Claude Code 用户可经插件市场安装并开启自动更新。

---
## 10. [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)
- **语言**: Python
- **Stars**: 79,618
- **简介**: The #1 agentic social search engine. AI agent skill that researches any topic across Reddit, X, YouTube, TikTok, HN, Polymarket & 15+ sources.

### AI 总结
**简介**: 一个 AI Agent 技能，可并行搜索 Reddit、X、YouTube、TikTok、HN、Polymarket 等 15+ 社交与数据源，按真实用户互动（点赞、投票、浏览量、真金白银）排序并由 AI 综合成一份研究简报。

**核心功能**:
- 多源并行搜索：覆盖 Reddit、X、YouTube（含转录文本）、TikTok、Hacker News、Polymarket、GitHub、arXiv、Techmeme、专利与招聘页等 15+ 来源。
- 真实互动评分：以 upvote、like、view、预测市场赔率等"人投票"信号排序，而非编辑推荐。
- AI 综合简报：由 agent judge 将各平台结果交叉评分并汇总为单一简报。
- 零配置上手：Reddit、HN、Polymarket、GitHub 开箱即用，其余源通过 30 秒配置向导接入。
- 多宿主安装：支持 Claude Code 插件市场、`npx skills add`，兼容 Codex、Cursor、Copilot、Gemini CLI 等 50+ Agent Skills 宿主。

**技术亮点**: 基于 Python；采用"自带密钥/浏览器会话"方式打通各平台封闭 API，由 AI Agent 统一调度多源检索；运行时规范以 `skills/last30days/SKILL.md` 为准，并通过 GitHub Actions 做校验。

---

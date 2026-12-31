---
tags:
  - github-trending
  - daily
date: 2026-12-31
created: 2026-12-31T01:55:43.679Z
---

# 2026-12-31 GitHub Trending Top 10

## 1. [cursor/plugins](https://github.com/cursor/plugins)
- **语言**: TypeScript
- **Stars**: 32,771
- **简介**: Cursor plugin specification and official plugins

### AI 总结
**简介**: Cursor 官方插件仓库，提供面向主流开发工具、框架和 SaaS 产品的插件规范与官方插件集合。

**核心功能**:
- 提供插件规范与清单格式（每个插件为独立目录，含 `.cursor-plugin/plugin.json` manifest）
- 官方开发工具类插件：如 Teaching、Thermos（分支深度审查）、Orchestrate（并行云代理编排）、Cursor SDK、Create Plugin（插件脚手架）等
- 生产力类插件：Gmail、Google Drive、Google Calendar、Google Docs、Google Sheets、Google Slides
- 集成类插件：Google Ads、Google Analytics、Google Search Console、Gong、Salesforce 等
- 社区贡献插件：Continual Learning、Cursor Team Kit、pstack、dyl-stack、Grok Voice 等

**技术亮点**: 基于 TypeScript 实现；采用单仓库多插件架构，每个插件独立目录并自带 manifest 清单，便于市场分发与独立维护；涵盖并行子代理编排、CLI 兼容性审计、PR 审查画布等 Agent 工作流模式。

---
## 2. [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge)
- **语言**: Python
- **Stars**: 14,842
- **简介**: Agent skills that turn a request into 2D game art: characters, moves, maps, and now whole games you can play in the browser.

### AI 总结
**简介**: Agent Sprite Forge 是一套面向 AI 编程助手的 Agent 技能集，可将自然语言请求转化为 2D 游戏美术资源（角色、动作、地图），甚至生成可在浏览器中游玩的完整游戏。

**核心功能**:
- 根据文字描述生成 2D 角色、动作帧、地图与特效等游戏美术素材
- 支持生成可直接在浏览器中运行的完整小游戏
- 适配 Claude Code、Codex、Grok、Antigravity 等多种 AI 助手，无需额外 API Key，单一 AI 订阅即可使用
- 提供多语言文档（英、繁中、简中、日、韩、法、越）

**技术亮点**: 基于 Python 实现；采用 Agent Skills 架构，由多个 AI 分工协作（如 Claude 负责导演、Codex 负责绘制、Grok 提供动作参考）；支持将平面绘画转化为带景深与光照的分层场景，并实现角色呼吸等动态效果。

---
## 3. [mattpocock/skills](https://github.com/mattpocock/skills)
- **语言**: Shell
- **Stars**: 362,464
- **简介**: Skills for Real Engineers. Straight from my .agents directory.

### AI 总结
**简介**: Matt Pocock 开源的 AI 编码代理技能集合，面向真实工程开发而非"氛围编程"，强调小型、可组合、可自由改造。

**核心功能**:
- 提供 `/grill-me`、`/grill-with-docs` 等技能，通过"拷问式提问"弥合开发者与 AI 代理之间的需求沟通鸿沟
- 支持 `/triage` 等工程流程技能，配合 issue tracker 与标签体系工作
- 提供 `/setup-matt-pocock-skills` 一次性初始化命令，按仓库配置 issue tracker、标签和文档保存位置
- 兼容 Claude Code、Codex、GitHub Copilot、Gemini CLI 及 Cursor、Windsurf、Amp 等多种代理，支持插件自动更新或手动复制可编辑文件

**技术亮点**: 以 Shell 脚本为主，采用插件市场（plugin marketplace）与 `npx skills` 安装器双路径分发；支持按 commit SHA 锁定版本并通过 `skills-lock.json` 记录来源；技能设计为小粒度、模型无关、可组合，避免像 GSD/BMAD/Spec-Kit 那样接管整个流程而剥夺开发者控制权。

---
## 4. [OpenBMB/VoxCPM](https://github.com/OpenBMB/VoxCPM)
- **语言**: Python
- **Stars**: 46,753
- **简介**: VoxCPM2: Tokenizer-Free TTS for Multilingual Speech Generation, Creative Voice Design, and True-to-Life Cloning

### AI 总结
**简介**: VoxCPM2 是一个无需分词器（tokenizer-free）的多语言文本转语音系统，基于扩散自回归架构直接生成连续语音表示，支持语音设计、可控克隆与 48kHz 高保真音频输出。

**核心功能**:
- **30 种语言多语言合成**：支持 30 种语言及四川话、粤语、吴语等多种中文方言，无需语言标签
- **语音设计（Voice Design）**：仅凭自然语言描述（性别、年龄、音色、情感、语速等）即可创造全新音色，无需参考音频
- **可控语音克隆**：从短参考音频克隆任意音色，并可通过风格引导控制情感、语速与表达
- **极致克隆**：同时提供参考音频与转写文本，可无缝延续并忠实保留音色、节奏、情感与风格细节
- **48kHz 高品质音频**：接受 16kHz 参考音频，通过 AudioVAE V2 非对称编解码设计直接输出 48kHz 录音室级音频，内置超分辨率
- **上下文感知合成**：根据文本内容自动推断合适的韵律与表现力
- **实时流式合成**：在 NVIDIA RTX 4090 上 RTF 低至约 0.3，借助 Nano-vLLM 或 vLLM-Omni 可加速至约 0.13

**技术亮点**: 采用端到端扩散自回归架构，跳过离散分词直接生成连续语音表示；VoxCPM2 为 2B 参数模型，基于 MiniCPM-4 骨干网络，在超过 200 万小时多语言语音数据上训练；采用 AudioVAE V2 非对称 encode/decode 设计实现 16kHz 输入到 48kHz 输出；支持 vLLM-Omni 官方多模态服务（PagedAttention + OpenAI 兼容 API）；权重与代码以 Apache-2.0 协议开源，可免费商用。

---
## 5. [pbakaus/impeccable](https://github.com/pbakaus/impeccable)
- **语言**: Rust
- **Stars**: 134,053
- **简介**: The design vocabulary for your coding agent. Steer with polish and bolder, review with critique and audit, catch AI slop before it ships.

### AI 总结
**简介**: Impeccable 是为 AI 编码代理提供的一套“设计词汇表”，通过明确指令和审查工具，帮助代理去除 AI 生成界面的常见套路，提升设计质量。

**核心功能**:
- **设计指令（Steer）**：提供 `bolder`、`quieter`、`distill`、`colorize`、`typeset`、`layout`、`animate`、`delight`、`overdrive` 等命令，用精确词汇替代模糊需求。
- **审查工具（Review）**：`critique` 按可用性启发式对设计评分并排序修复优先级；`audit` 检查无障碍、性能、主题和响应式表现，按 P0–P3 分级。
- **AI 套路检测**：63 条确定性规则，用于识别紫色渐变、嵌套卡片、灰色文字配彩色背景等常见 AI 生成痕迹，无需 LLM 或 API Key。
- **收尾与加固（Finish）**：`polish`、`harden`、`clarify`、`adapt`、`optimize`、`onboard` 等命令，覆盖错误处理、国际化、溢出、边缘情况、文案和性能优化。
- **实时迭代**：`live` 允许在浏览器中选择元素并循环切换变体；`generate` 自动生成指定元素的变体。
- **规划与上下文**：`init` 生成 `PRODUCT.md`，`document` 生成 `DESIGN.md`，`shape` 在编码前规划 UX，`extract` 将重复模式抽入设计系统。

**技术亮点**:
- 使用 Rust 实现，通过 `npx impeccable install` 安装技能，无需账号。
- 兼容 Claude Code、Codex CLI、GitHub Copilot、Gemini CLI、OpenCode 等 20 余种编码工具。
- 包含 24 个命令，覆盖引导、审查、收尾、实时迭代和规划全流程。
- 确定性规则检测不依赖 LLM，可稳定复现；通过 `PRODUCT.md` 和 `DESIGN.md` 维持项目上下文与品牌一致性。

---
## 6. [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)
- **语言**: Python
- **Stars**: 32,175
- **简介**: Autonomous Hacking Agent for Red Team

### AI 总结
**简介**: Decepticon 是 BitterSecurity 推出的自主红队攻击代理，能在用户授权的范围内模拟真实攻击链。

**核心功能**:
- 自主执行贴近真实对手行为的攻击链，而非简单的扫描器式探测
- 在用户批准的范围（scope）内运行，强调可控授权
- 提供 CLI 演示与安装脚本，支持 macOS、Linux、WSL2 及 Windows PowerShell 一键安装

**技术亮点**:
- 基于 Python 开发，依赖 Docker 与 Compose v2 运行环境
- 内置 XBOW 验证基准测试（黑盒模式、按难度分级），并公开结果与追踪记录
- 提供与其他代理的对比文档及作战流程（engagement workflow）说明
- 支持多语言 README（韩语、土耳其语）及完整文档站点与 Discord 社区

---
## 7. [infiniflow/ragflow](https://github.com/infiniflow/ragflow)
- **语言**: Go
- **Stars**: 97,238
- **简介**: RAGFlow is an agent-native database: a Retrieval-Augmented Generation (RAG) engine that grew into context infrastructure.

### AI 总结
**简介**: RAGFlow 是一个开源检索增强生成（RAG）引擎，融合了 Agent 能力，为 LLM 构建上下文基础设施，支持企业级规模的 RAG 工作流。

**核心功能**:
- 提供端到端的 RAG 工作流，将复杂数据转化为高保真的生产级 AI 系统
- 内置 Agent 模板与融合式上下文引擎，支持 Agentic 工作流
- 支持文档分块（Chunking）等数据处理能力
- 提供云服务（cloud.ragflow.io）与本地 Docker 部署两种方式

**技术亮点**: 采用 Go 语言开发；Apache-2.0 开源协议；提供多语言文档支持；架构上以“上下文引擎 + 预置 Agent 模板”为核心，强调高精度与高效率的生产可用性。

---
## 8. [thisnick/agent-wechat](https://github.com/thisnick/agent-wechat)
- **语言**: HTML
- **Stars**: 5,781
- **简介**: Paused. Updates: thisnick.me/updates

### AI 总结
**简介**: Agent WeChat 是一个已暂停开发的微信相关项目，作者已移除发布版下载并暂停处理 Issue 和 PR。

**核心功能**:
- 项目已暂停，不再提供发布版下载
- Issue 和 Pull Request 已暂停处理
- 提醒仍在使用旧版本的用户注意账号限制风险（12 月 27 日有用户反馈）

**技术亮点**: 项目语言为 HTML；Readme 未提供具体技术栈或架构信息。

---
## 9. [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills)
- **语言**: JavaScript
- **Stars**: 69,968
- **简介**: Marketing skills for Claude Code and AI agents. CRO, copywriting, SEO, analytics, and growth engineering.

### AI 总结
**简介**: 面向 Claude Code 及各类 AI 编程代理的营销技能库，帮助技术型营销人员和创始人借助 AI 完成转化优化、文案撰写、SEO、数据分析与增长工程等任务。

**核心功能**:
- 提供覆盖 CRO（转化率优化）、文案写作、SEO、分析、增长工程等营销场景的 AI 代理技能集合
- 兼容 Claude Code、OpenAI Codex、Cursor、Windsurf 以及任何支持 Agent Skills 规范的代理
- 提供工具连接引导流程（受控凭证、只读首结果），让代理可读取营销账户数据
- 内置已验证合作伙伴生态（广告管理、转化追踪、SEO 数据、AI 搜索可见性、网络研讨会等）的集成指南

**技术亮点**: 基于 Agent Skills 规范的技能库架构，JavaScript 实现；采用 MIT 开源许可；通过 MCP/REST 与第三方营销工具集成，合作伙伴集成与核心技能推荐相互独立、不影响核心推荐内容。

---
## 10. [opendatalab/MinerU](https://github.com/opendatalab/MinerU)
- **语言**: Python
- **Stars**: 89,792
- **简介**: Transforms complex documents like PDFs and Office docs into LLM-ready markdown/JSON for your Agentic workflows.

### AI 总结
**简介**: MinerU 是一个开源文档解析工具，可将 PDF、Office 文档等复杂格式转换为适合 LLM 使用的 Markdown/JSON。

**核心功能**:
- 支持 PDF、OFD、Microsoft Office、WPS、OpenDocument、Apple iWork、LaTeX、EPUB 及网页文档的解析
- 对扫描件和文档图片执行 OCR，提取文本、表格、公式和图片
- 支持长文档分段读取，并保留原始页码或区块引用
- 输出 Markdown 或结构化 JSON，适配 Agentic 工作流

**技术亮点**: 基于 Python 实现，提供 PyPI 包（`mineru`），支持多种文档格式的统一解析管线，并可在线通过 Web App 和 HuggingFace Demo 体验。

---

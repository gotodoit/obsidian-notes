---
tags:
  - github-trending
  - daily
date: 2026-12-22
created: 2026-12-22T01:55:41.758Z
---

# 2026-12-22 GitHub Trending Top 10

## 1. [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)
- **语言**: Python
- **Stars**: 53,454
- **简介**: 3,899+ reusable AI agent skills for Claude Code, Codex, Cursor and Gemini CLI. AAS Core adds local catalog discovery, agent-owned selection and plan preview. CLI, MCP and plugins.

### AI 总结
**简介**: Agentic Awesome Skills 是一个包含 3,899+ 个可复用 AI Agent 技能的开源库，面向 Claude Code、Codex、Cursor 和 Gemini CLI 等编码 Agent，通过 `SKILL.md` 文件为 Agent 提供可重复执行的任务能力。

**核心功能**:
- 提供 3,899+ 个可安装技能，覆盖 PR 审查、数据库迁移规划等常见开发任务
- AAS Core 支持本地技能目录发现、Agent 自主选择与计划预览
- 支持通过 GitHub CLI 安装单个技能并固定到指定版本
- 提供 CLI、MCP 和插件等多种接入方式，并可在 ChatGPT/Codex 中直接检索和比较技能

**技术亮点**: 基于 Python 实现；采用 `SKILL.md` 作为技能标准化描述格式；配套技能目录浏览站点（aaskills.tech）与完整 GitHub 索引（CATALOG.md）；同时提供 CLI、MCP 协议与插件生态支持。

---
## 2. [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)
- **语言**: TypeScript
- **Stars**: 8,971
- **简介**: Cinematic launch films and motion design from code, directed by your coding agent.

### AI 总结
**简介**: Cinetic 是一个面向编程 Agent 的动态设计技能（skill），让 Agent 根据简短需求自动生成发布影片、功能演示和产品说明视频，并交付可编辑的源码。

**核心功能**:
- 根据 brief 自动编写脚本、制作动画、配合音乐剪辑并检查导出结果
- 提供 Cinetic Studio 技能及 Codex 和 Claude Code 插件，支持 `npx skills add` 一键安装
- 内置启动、功能演示、产品更新、解说等影片示例（如 jump、launch、loop），可参考或二次修改
- 支持本地渲染：使用 Python 3.10+ 及 FFmpeg（libx264、ffprobe），也可接入自定义渲染器
- 默认输出 1920×1080、60fps，可在需求中指定尺寸与时长

**技术亮点**: 基于 TypeScript 实现，配套 Python 渲染工具链（numpy、scipy、skia-python、uharfbuzz、opencv），并集成 Remotion 套件（Cinetic 2 Remotion kit）；强调“影片和代码一并交付”，便于逐帧调整与复用。

---
## 3. [google/GNM](https://github.com/google/GNM)
- **语言**: Python
- **Stars**: 6,767
- **简介**: An open ecosystem of parametric human models and perception stacks, starting with GNM Head.

### AI 总结
**简介**: Google 开源的 GNM（Generative aNthropometric Model）生态，旨在构建最精确、最完整的 3D 参数化人体模型及其感知分析工具链。

**核心功能**:
- **GNM Shape**：参数化 3D 统计人体形状模型，包含 GNM Head（高保真头部/面部模型，支持皮肤、眼球、牙齿、舌头及语义参数采样）和 GNM Body 预览版（统一全身、头部与手部几何，支持解耦骨骼与软组织身份、面部表情及关节姿态）。
- **GNM Head Prediction**：单目推理与拟合套件，可将无约束 RGB 图像和单目视频转换为富有表现力的 3D GNM Head 网格。

**技术亮点**:
- 多框架后端支持：NumPy、JAX、PyTorch、TensorFlow。
- 基于 Apache 2.0 许可，可用于非商业和商业场景。
- 提供跨平台 CI（Linux/macOS/Windows）及技术报告（arXiv）。

---
## 4. [openhackai/OpenHack](https://github.com/openhackai/OpenHack)
- **语言**: TypeScript
- **Stars**: 4,133
- **简介**: The #1 Open Source Pentest Harness

### AI 总结
**简介**: OpenHack 是一款本地运行的 AI 安全扫描工具，可对源代码进行审查，并在获得授权的前提下对运行中的 Web 应用执行渗透测试。

**核心功能**:
- **源码扫描**：梳理代码库结构，分配针对性的源码审查任务，对每个候选发现进行质疑与证据评估，确认的发现附带可自行运行的 PoC。
- **渗透测试**：在 Docker 沙箱中从外部测试运行中的 Web 应用，由独立 Agent 复现每个发现，并编写和执行 PoC。
- **本地工作区**：扫描历史、发现、笔记与配置均保存在本地，无需账号；支持在浏览器仪表盘或终端中查看结果。
- **多 AI 提供商接入**：支持 Codex/Claude Code 登录、API Key（OpenAI、Anthropic、Morph、OpenRouter、Together AI、Fireworks AI、Groq、DeepSeek、Mistral AI、xAI、Cerebras 等）以及自定义 OpenAI 兼容端点。

**技术亮点**:
- 使用 TypeScript 开发，独立可执行文件内置 Bun 运行时、仪表盘资源与渗透测试引擎，无需额外安装 Bun、Node.js 或 Python。
- 安装脚本自动检测操作系统与处理器架构，下载对应 GitHub Release 归档并校验 SHA-256，安装至 `~/.local/bin`，无需 sudo。
- 渗透测试依赖 Docker 沙箱隔离；macOS 构建经过 Developer ID 签名与 Apple 公证。
- 支持 macOS（Apple Silicon / Intel）与 Linux（ARM64 / x64，glibc），暂不支持 Windows 与 Alpine/musl。

---
## 5. [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio)
- **语言**: Python
- **Stars**: 133,226
- **简介**: VoiceStudio is the open-source, fully-local ElevenLabs alternative — voice cloning, voice design, video dubbing, dictation, transcription & audiobook creation in 646 languages.

### AI 总结
**简介**: VoiceStudio 是一个完全本地运行的开源 ElevenLabs 替代方案，支持 646 种语言的语音克隆、语音设计、视频配音、听写、转录和有声书制作。

**核心功能**:
- 语音克隆与语音设计
- 视频配音、听写与转录
- 有声书制作
- 支持 646 种语言
- 可运行于笔记本、台式机、服务器、手机、平板等多种设备

**技术亮点**:
- 全本地化运行，无需依赖云端服务
- 使用 Python 开发
- 采用 AGPL-3.0 开源协议
- 提供多语言 README 文档（含简体中文、繁體中文等 20 种语言）

---
## 6. [fastrepl/anarlog](https://github.com/fastrepl/anarlog)
- **语言**: Rust
- **Stars**: 12,589
- **简介**: Open-source, local-first AI notepad for private meetings. Bot-free, local SQLite, BYOK & native Rust/GPUI alternative to Granola.

### AI 总结
**简介**: anarlog 是一款开源、本地优先的会议 AI 记事本，无需机器人加入通话，基于 Rust/GPUI 构建，是 Granola 的替代方案。

**核心功能**:
- 直接捕获设备音频进行会议记录，不会出现在参会者列表中
- 支持本地转录（Apple Silicon 上可实时转录，Whisper 批量转录支持多平台）
- 笔记与转录内容存储在本地 SQLite，录音为本地文件，可随时导出 Markdown
- 支持自带 API Key（BYOK），可接入 Ollama、LM Studio 等本地模型服务
- 支持 macOS（15+）、Linux（Beta）、Windows（Beta）

**技术亮点**: 使用 Rust 语言与 GPUI 原生框架；本地优先架构，数据以 SQLite 和本地文件形式存储；支持端侧 AI 模型（Soniqo、Apple Speech、Whisper）实现隐私保护；采用 MIT 开源协议。

---
## 7. [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading)
- **语言**: Python
- **Stars**: 41,747
- **简介**: "Vibe-Trading: Your Personal Trading Agent"

### AI 总结
**简介**: Vibe-Trading 是香港大学数据科学实验室（HKUDS）推出的个人交易智能体项目，只需一条命令即可为 AI Agent 赋予完整的量化交易能力。

**核心功能**:
- 为 AI Agent 提供一站式交易能力，涵盖策略研究与回测
- 内置 Shadow Account（影子账户），支持模拟交易与账户管理
- 提供 API Server 与 MCP 接口，便于与外部系统集成
- 附带 Demo、示例与文档站点，降低上手门槛

**技术亮点**: 基于 Python 3.11+ 构建，后端采用 FastAPI，前端使用 React 19；MIT 许可开源；提供多语言文档（中/英/日/韩/阿/西/印尼语）及 arXiv 技术报告；在 GitHub 的 Backtesting、Algorithmic Trading、Quantitative Finance 等主题榜单中位居前列。

---
## 8. [NVIDIA/garak](https://github.com/NVIDIA/garak)
- **语言**: Python
- **Stars**: 11,928
- **简介**: the LLM vulnerability scanner

### AI 总结
**简介**: NVIDIA 开源的 LLM 漏洞扫描工具（Generative AI Red-teaming & Assessment Kit），用于检测基于大语言模型的应用是否存在安全与可靠性弱点。

**核心功能**:
- 内置 190+ 探针，覆盖幻觉、数据泄露、提示注入、虚假信息、毒性生成、越狱等风险
- 支持从裸模型到带护栏与工具的完整应用，结合静态、动态与自适应探针进行测试
- 采用插件化架构：generators（连接被测系统）、probes（发送诱导失败的提示）、detectors（检测响应）、buffs（编码/改写/翻译等提示变换）、harnesses 与 evaluators（执行与评分）
- 广泛兼容本地模型（Hugging Face、Ollama、llama.cpp/gguf）、主流模型 API（OpenAI、Anthropic、Azure、Bedrock、Cohere、Groq、Mistral、NVIDIA NIM 等）、框架（LiteLLM、LangChain、NeMo Guardrails、Rasa）以及 REST/WebSocket 端点与 Python 函数

**技术亮点**: 纯 Python 实现，命令行工具，跨平台（Linux/macOS/Windows）；架构类似 nmap / Metasploit 的模块化扫描框架；Apache 2.0 开源协议，配套完整文档与 arXiv 论文。

---
## 9. [scenario-labs/skills](https://github.com/scenario-labs/skills)
- **语言**: Python
- **Stars**: 5,717
- **简介**: Get production-ready images, video, audio, and 3D from any AI agent: skills that pick the right model, price before spending, and keep characters and brands consistent through the Scenario MCP, plus expert teams that drive Blender, Maya, ZBrush, Unreal, and Unity.

### AI 总结
**简介**: Scenario Labs 推出的 Agent Skills 集合，让 AI 编程代理（Claude Code、Cursor、Codex、Copilot 等 70+ 工具）通过 Scenario MCP 服务器生成生产级图像、视频、音频、3D 资产及定制模型，并提供驱动 Blender、Maya、ZBrush、Unreal、Unity 等 DCC 软件与游戏引擎的专家技能团队。

**核心功能**:
- **Scenario MCP 内容生成技能**：覆盖图像、视频、音频、纹理、天空盒、3D 资产、模型训练等全流程，支持角色与品牌一致性维护、生成前定价、模型选择与质量门控
- **DCC 与游戏引擎专家团队技能**：由专家教程、会议演讲与官方文档提炼而成，驱动本机安装的 ZBrush、Blender、Maya、3ds Max、Unreal Engine、Unity、Godot、Roblox Studio、After Effects 等软件
- **按角色/目标安装**：INSTALL.md 按岗位（2D 美术到制作人）和成果（游戏美术、ChatGPT 宠物等）分组，每条命令即可安装；专家工具按家族整套安装
- **遵循 Agent Skills 格式**：兼容 agentskills.io 规范，可通过 `npx skills add` 一键安装

**技术亮点**: 基于 Python 实现；采用 Agent Skills 开放格式；通过 Scenario MCP 服务器对接 Scenario 平台 API；技能家族化组织（专家技能导入主技能）；MIT 许可，具备 CI 与 OpenSSF Scorecard 安全评分。

---
## 10. [affaan-m/ECC](https://github.com/affaan-m/ECC)
- **语言**: JavaScript
- **Stars**: 326,344
- **简介**: The agent harness performance optimization system. Skills, instincts, memory, security, and research-first development for Claude Code, Codex, Opencode, Cursor and beyond.

### AI 总结
**简介**: ECC 是一个面向 AI 编码代理的 harness 性能优化系统，为 Claude Code、Codex、Opencode、Cursor 等工具提供技能、本能、记忆、安全与研究优先的开发能力。

**核心功能**:
- 提供 Skills（技能）、Instincts（本能）、Memory（记忆）等代理增强模块
- 内置安全机制（`ecc-agentshield`）与研究优先的开发流程
- 通过 `ecc@ecc` 插件、npm 包（`ecc-universal`、`ecc-agentshield`）及 GitHub App 等多渠道分发安装
- 支持 Claude Code 引导式安装与原生插件命令

**技术亮点**: 以 JavaScript 为主，配套 Shell、TypeScript、Python、Go、Java、Perl 等多语言生态；提供多语言文档（20+ 语言 README）；采用 MIT 开源协议，强调仅从官方渠道安装以防恶意镜像。

---

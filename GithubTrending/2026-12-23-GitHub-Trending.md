---
tags:
  - github-trending
  - daily
date: 2026-12-23
created: 2026-12-23T01:55:42.259Z
---

# 2026-12-23 GitHub Trending Top 10

## 1. [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA)
- **语言**: Python
- **Stars**: 8,908
- **简介**: NVIDIA Open Computer Agent (NOCA): a computer-use agent and CLI for desktop, browser, and terminal workflows on isolated target machines.

### AI 总结
**简介**: NVIDIA NOCA 是一个面向研究者的实验性计算机使用代理工具包，用于在隔离的目标机器上通过 CLI 运行和评估 AI 代理操作桌面、浏览器和终端的任务。

**核心功能**:
- **隔离实验运行**：通过 CLI 创建和管理虚拟机与 OpenShell 沙箱，在独立目标机器上执行任务，支持并行运行多个桌面环境。
- **多模型配置与对比**：可灵活切换用于规划、执行和评估的模型，便于比较不同模型的代理表现。
- **安全控制研究**：支持沙箱策略、凭证分离和工具审批机制，用于研究代理访问与操作的安全约束。
- **行为审计与任务分析**：记录代理操作、中间状态和最终结果，便于检查工具审批、失败案例和代理行为。
- **多场景工具支持**：覆盖图形桌面应用、浏览器和终端（shell）三类操作环境。

**技术亮点**:
- 采用 **CLI（Go）+ Agent（Python）** 的混合架构：CLI 负责 VM/沙箱生命周期与任务调度，Agent 运行在 OpenShell 沙箱内执行规划与工具调用。
- 目标机器与代理沙箱分离，控制器通过目标用户会话操作，目标机上的 VM 服务以 HTTPS 形式提供屏幕、浏览器和终端控制能力。
- 基于 **NVIDIA OpenShell** 提供文件系统与网络访问的运行时沙箱控制。
- 配套完整的文档站（Fern 构建）、可复现示例以及论文/博客支撑，并采用 Apache 2.0 许可。

---
## 2. [google/GNM](https://github.com/google/GNM)
- **语言**: Python
- **Stars**: 8,270
- **简介**: An open ecosystem of parametric human models and perception stacks, starting with GNM Head.

### AI 总结
**简介**: Google 开源的 GNM 生态系统，旨在构建最精确、最完整的 3D 参数化人体模型（涵盖头部与全身）及其感知分析工具链。

**核心功能**:
- **GNM Shape**：参数化 3D 统计人体形状模型，包含高保真头部模型 GNM Head（可控皮肤、眼球、牙齿、舌头及语义参数采样）和全身预览版 GNM Body（统一全身/头部/手部几何，解耦骨骼与软组织身份、表情与关节姿态）
- **GNM Head Prediction**：单目推理与拟合套件，可将无约束 RGB 图像和单目视频转换为富有表现力的 3D GNM 头部网格

**技术亮点**: 支持 NumPy、JAX、PyTorch、TensorFlow 多框架后端；采用 Apache 2.0 许可，兼容非商业与商业应用；提供跨平台 CI（Linux/macOS/Windows）保障。

---
## 3. [deepseek-ai/3FS](https://github.com/deepseek-ai/3FS)
- **语言**: C++
- **Stars**: 12,159
- **简介**: A high-performance distributed file system designed to address the challenges of AI training and inference workloads.

### AI 总结
**简介**: 3FS（Fire-Flyer File System）是 DeepSeek 开源的高性能分布式文件系统，基于 SSD 和 RDMA 网络，专为 AI 训练与推理工作负载设计。

**核心功能**:
- **数据准备**：将数据分析流水线输出组织为层次化目录结构，高效管理大量中间结果
- **Dataloader 加速**：支持跨计算节点随机访问训练样本，无需预取或打乱数据集
- **高性能 Checkpointing**：支持大规模训练的并行高吞吐检查点写入
- **推理 KVCache**：以高吞吐、大容量存储替代 DRAM 缓存，降低推理成本

**技术亮点**:
- **分离式架构**：聚合数千块 SSD 的吞吐与数百存储节点的网络带宽，应用可无视数据局部性访问存储
- **强一致性**：采用 CRAQ（Chain Replication with Apportioned Queries）实现强一致性，简化应用逻辑
- **无状态元数据服务**：基于事务型 KV 存储（如 FoundationDB），沿用标准文件接口，无需学习新 API
- **实测性能**：180 节点集群聚合读吞吐约 6.6 TiB/s；GraySort 基准排序 110.5 TiB 数据耗时约 30 分钟（平均 3.66 TiB/min）；KVCache 峰值读吞吐达 40 GiB/s
- **语言与许可**：C++ 实现，MIT 协议

---
## 4. [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer)
- **语言**: Python
- **Stars**: 7,928
- **简介**: Reverse engineer any website into a typed API client. Works with Claude Code, Codex, Cursor and OpenCode.

### AI 总结
**简介**: Reverse API Engineer 是一个将任意网站逆向为类型化 API 客户端的 Python 工具，支持 Claude Code、Codex、Cursor 和 OpenCode 等 AI 编码代理。

**核心功能**:
- 输入网站 URL 和目标（如“抓取所有 Apple 职位”），通过浏览器访问并捕获网络流量为 HAR 文件
- 由配置的模型分析流量，自动生成可用的 API 客户端代码，支持 Python、JavaScript、TypeScript、Go、Java、C#、PHP、Ruby、C、PowerShell
- 提供三种模式：`manual`（手动驱动浏览器）、`agent`（AI 代理自主捕获）、`engineer`（基于历史捕获重新生成）
- Agent 模式支持 chrome-mcp（驱动真实 Chrome 保留登录态）、Playwright MCP 和 Vercel agent-browser CLI
- 通过 `npx skills add` 安装技能，让 AI 编码代理直接驱动 CLI

**技术亮点**: 基于 Python 3.11+，使用 HAR 流量捕获 + LLM 代码生成架构；Agent 模式通过 Node.js 浏览器工具（Playwright/Chrome DevTools MCP）实现无额外 Python 依赖；支持 Shift+Tab 切换模式，生成目录包含 `api_client.py`、`README.md` 和 `example_usage.py`。

---
## 5. [google/skills](https://github.com/google/skills)
- **语言**: Python
- **Stars**: 26,758
- **简介**: Agent Skills for Google products and technologies

### AI 总结
**简介**: 该仓库提供 Google 产品与技术的 Agent Skills 集合，帮助 AI Agent 快速掌握 Google Cloud 等平台的使用能力。

**核心功能**:
- 通过 `npx skills add google/skills` 一键安装，可选择特定技能或全部技能，并配置目标 Agent 与安装范围（项目级/全局）
- 通过 `npx skills update` 更新已安装技能至最新版本，并可选清理过时技能
- 涵盖 Google Cloud 入门（IAM 认证授权、Onboarding、Foundation Builder）
- 提供多产品解决方案技能（解决方案架构、多 Agent 安全、RAG 企业搜索、GKE AI 迁移、事件驱动解耦等）
- 提供 AI/ML 技能（Agent Platform 的推理、调优、评估、Prompt 管理、RAG Engine、故障排查，以及 Gemini API、BigQuery AI/ML 等）

**技术亮点**: 基于 [Agent Skills](https://agentskills.io/home) 标准构建，以 Python 为主要语言；通过 `npx`/Node.js 生态分发与更新，支持面向多种 Agent 的灵活配置与作用域管理。

---
## 6. [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)
- **语言**: Python
- **Stars**: 54,225
- **简介**: 3,913+ reusable AI agent skills for Claude Code, Codex, Cursor and Gemini CLI. AAS Core adds local catalog discovery, agent-owned selection and plan preview. CLI, MCP and plugins.

### AI 总结
**简介**: 一个收录 3,913+ 可安装 AI Agent 技能的开源技能库，为 Claude Code、Codex、Cursor、Gemini CLI 等主流 AI 编程工具提供可复用的任务执行能力。

**核心功能**:
- 提供 3,913+ 个 `SKILL.md` 技能文件，覆盖代码审查、数据库迁移规划、无障碍审计等常见开发任务
- AAS Core 支持本地目录发现、Agent 自主选择技能及执行计划预览
- 通过 CLI、MCP 协议和插件三种方式接入，支持在 Codex/ChatGPT 中直接检索与比较技能
- 支持按话题浏览目录（aaskills.tech），并可通过 GitHub CLI 安装单个技能并锁定版本

**技术亮点**: 使用 Python 开发，采用 `SKILL.md` 标准化技能描述格式；提供 MCP（Model Context Protocol）服务端集成与插件生态，支持多 Agent 平台（Claude Code、Codex、Cursor、Gemini CLI）跨工具复用；MIT 协议开源，社区贡献者 720+，GitHub 星标 54,000+。

---
## 7. [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading)
- **语言**: Python
- **Stars**: 42,460
- **简介**: "Vibe-Trading: Your Personal Trading Agent"

### AI 总结
**简介**: Vibe-Trading 是 HKUDS 推出的个人交易智能体项目，通过一条命令为 AI Agent 赋予完整的交易能力。

**核心功能**:
- 一条命令即可为 Agent 启用全面的交易能力（回测、算法交易、量化金融等）
- 提供 Shadow Account（影子账户）功能，支持账户与交易管理
- 提供 API Server 与 MCP 接口，便于集成到外部系统
- 附带在线演示（Demo）与示例（Examples）

**技术亮点**: 采用 Python 3.11+ 开发，后端基于 FastAPI，前端基于 React 19，提供 PyPI 包 `vibe-trading-ai`，并附有 arXiv 技术报告；项目在 GitHub Backtesting 主题按星标排名第 1、Algorithmic Trading 第 3、Quantitative Finance 第 4，采用 MIT 许可证。

---
## 8. [NVIDIA/garak](https://github.com/NVIDIA/garak)
- **语言**: Python
- **Stars**: 12,547
- **简介**: the LLM vulnerability scanner

### AI 总结
**简介**: garak 是 NVIDIA 开源的 LLM 漏洞扫描器（生成式 AI 红队与评估工具包），用于检测 LLM 应用在对抗性提示下是否会出现非预期失败。

**核心功能**:
- 内置 190+ 探针（probes），覆盖幻觉、数据泄露、提示注入、虚假信息、毒性生成、越狱等弱点
- 支持从裸模型到带护栏与工具的完整应用，结合静态、动态与自适应探测
- 通过插件体系组织：generators（连接被测系统）、probes（发送对抗提示）、detectors（检测失败响应）、buffs（提示变换，如编码/改写/翻译）、harnesses 与 evaluators（运行与评分）
- 支持多种目标：本地模型（Hugging Face、Ollama、llama.cpp/gguf）、模型 API（OpenAI、Anthropic、Azure、Bedrock、Cohere、Groq、Mistral、NVIDIA NIM、watsonx、Replicate 等）、框架（LiteLLM、LangChain、NeMo Guardrails、Rasa）以及 REST/WebSocket 端点与 Python 函数

**技术亮点**: Python 实现，命令行工具，跨平台（Linux/macOS/Windows）；功能定位类似 nmap 或 Metasploit，但面向 LLM 安全评估；Apache 2.0 许可，提供完整文档（reference.garak.ai）与 arXiv 论文支持。

---
## 9. [google-research/harness2](https://github.com/google-research/harness2)
- **语言**: Python
- **Stars**: 32,484
- **简介**: 

### AI 总结
**简介**: Harness² 是 Google Research 开源的即插即用框架，用于开放世界中的递归式智能体 Harness 优化，在模型权重固定的前提下，通过两层递归自动改进智能体系统。

**核心功能**:
- **任务级递归**：通过对比式 Propose–Probe–Compose 流程，在无需真值反馈的情况下，为当前任务提出编辑、探测效果并组合出优化后的 Harness
- **Harness 级递归**：将每次任务中采纳的 Harness 与经验教训沉淀到持久的“改进 Harness”中，指导后续任务的优化
- 支持 **并行与串行递归**、**OpenCode 与 Codex 执行器**，以及 **JobBench、LAB、WorkBuddy-Bench** 三个专业基准
- 提供八个可编辑 Harness 组件：系统提示、护栏、记忆、工具指引、子智能体、技能、脚本、插件

**技术亮点**: 采用双层递归架构（任务级 + Harness 级）解耦执行优化与经验积累；在 GLM-5 与 Gemini 3.5 Flash 上，单步 Harness² 即可带来最高 11.5 分（WorkBuddy-Bench）、4.5 分（JobBench）和 11.8 个百分点（LAB 部分通过率）的提升，增加任务级递归预算可进一步提升效果；基于 Python 3.12 + uv 构建，Apache 2.0 许可。

---
## 10. [alibaba/open-code-review](https://github.com/alibaba/open-code-review)
- **语言**: Go
- **Stars**: 60,023
- **简介**: Secure, fast, efficient, battle-tested at Alibaba's scale. Hybrid architecture code review tool: deterministic pipelines + LLM Agent, precise line-level comments, built-in multi-language ruleset (NPE, thread-safety, XSS, SQL injection), OpenAI & Anthropic compatible.

### AI 总结
**简介**: Open Code Review 是阿里巴巴开源的 AI 代码审查 CLI 工具，源自其内部大规模验证的 AI 代码审查助手，通过配置模型端点即可使用。

**核心功能**:
- 读取 Git diff，借助具备工具调用能力的 LLM Agent 生成精确到行级的结构化审查评论
- Agent 可读取完整文件内容、搜索代码库、查看其他变更文件以获取上下文，实现深度审查
- `ocr scan` 命令支持对无有效 diff 的整个文件或目录进行审计式审查
- 内置多语言规则集，覆盖 NPE、线程安全、XSS、SQL 注入等常见缺陷

**技术亮点**:
- 混合架构：确定性流水线 + LLM Agent
- 兼容 OpenAI 与 Anthropic 模型接口
- 使用 Go 语言开发，支持 Windows/macOS/Linux，并可集成 Claude Code、Codex、Cursor、Kimi Code 等 Agent
- 经过阿里巴巴内部数万开发者、数百万代码缺陷的规模化验证，并通过 OpenSSF Gold 最佳实践认证

---

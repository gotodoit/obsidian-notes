---
tags:
  - github-trending
  - daily
date: 2026-12-27
created: 2026-12-27T01:55:41.691Z
---

# 2026-12-27 GitHub Trending Top 10

## 1. [Thysrael/Horizon](https://github.com/Thysrael/Horizon)
- **语言**: Python
- **Stars**: 19,665
- **简介**: 📡 Your own AI-powered news radar. Generates daily briefings in English & Chinese. | 用 AI 构建你专属的新闻雷达

### AI 总结
**简介**: Horizon 是一个基于 AI 的个人新闻雷达工具，可自动生成中英文双语每日新闻简报。

**核心功能**:
- 自动聚合新闻源并生成每日简报
- 支持英文与中文双语输出
- 支持多种 AI 模型（Claude、GPT、Gemini、DeepSeek、豆包、MiniMax 等）
- 可通过 GitHub Actions 每日自动部署更新

**技术亮点**: 使用 Python 开发，采用 uv 作为包管理工具，集成多家主流大语言模型提供商，支持 RSS 等新闻源扩展，具备自动化 CI/CD 日报发布流程。

---
## 2. [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge)
- **语言**: Python
- **Stars**: 8,071
- **简介**: Agent skills that turn a request into 2D game art: characters, moves, maps, and now whole games you can play in the browser.

### AI 总结
**简介**: Agent Sprite Forge 是一套面向 AI 编程代理（Claude Code、Codex、Grok、Antigravity）的技能集，可将一句需求转化为 2D 游戏美术资源，涵盖角色、动作、地图，以及可直接在浏览器中游玩的完整游戏。

**核心功能**:
- 从一张已确认的主视觉静帧出发，自动生成角色的全部动作（待机、行走、奔跑、攻击、跳跃、受击等），并完成抠像、对齐、循环、调时与导出
- 支持生成地图与场景，并可组装成浏览器可玩的游戏（HD-2D Boss 战、横版卷轴、可行走地图等）
- 提供像素风/真实像素转换能力（1x 像素精灵、Hibit 像素风格），支持参考图一致性
- 导出适配 Godot、Aseprite 或 Web 游戏引擎，附带建议提示词与多供应商路由配置

**技术亮点**: 采用“代理生成 + 确定性 Python 工具链”的混合架构：由代理调用图像/图生视频模型产出素材，再由 Python 工具完成门控筛选、抠像、配准、循环检测、重定时与打包；按“Master → Set → Finish → Export”流水线组织，保证输出可复现、可直接用于引擎。

---
## 3. [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)
- **语言**: Python
- **Stars**: 173,046
- **简介**: An AI skill that provides design intelligence for building professional UI/UX across multiple platforms.

### AI 总结
**简介**: 一个为多平台、多框架提供专业 UI/UX 设计智能的 AI Skill 工具，帮助开发者快速构建高质量界面。

**核心功能**:
- 内置 194 条推理规则，覆盖 UI/UX 设计决策场景
- 提供 80 种可搜索的 UI 风格，便于按需检索与选用
- 支持多平台与多框架的界面设计指导
- 提供 npm CLI 工具（`ui-ux-pro-max-cli`），便于命令行集成

**技术亮点**: 基于 Python 3.x 实现；配套 npm 包发布；README 支持 14 种语言本地化；拥有独立官网（uupm.cc）与版本发布体系。

---
## 4. [google/or-tools](https://github.com/google/or-tools)
- **语言**: C++
- **Stars**: 15,352
- **简介**: Google's Operations Research tools:

### AI 总结
**简介**: OR-Tools 是 Google 开源的高性能组合优化工具套件，用于求解约束规划、线性规划、路径规划等组合优化问题。

**核心功能**:
- 约束规划求解器：CP* 与 CP-SAT
- 线性规划求解器：Glop（单纯形法）与 PDLP（一阶方法）
- 混合整数规划封装：MPSolver 与 MathOpt，支持对接商业及开源求解器
- 装箱、集合覆盖、背包等经典组合优化算法
- 旅行商问题（TSP）与车辆路径问题（VRP）算法
- 图算法：最短路径、最小费用流、最大流、线性指派问题

**技术亮点**: 核心以 C++ 编写，提供 Python、C#、Java 多语言封装；支持 Bazel 与 CMake 构建；跨平台（Ubuntu、macOS、Windows）；源码结构清晰，按算法模块（graph、linear_solver、sat、constraint_solver 等）组织，并附带丰富的多语言示例与 Jupyter Notebook 教程。

---
## 5. [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer)
- **语言**: Python
- **Stars**: 12,972
- **简介**: Reverse engineer any website into a typed API client. Works with Claude Code, Codex, Cursor and OpenCode.

### AI 总结
**简介**: 一个将任意网站逆向为类型化 API 客户端的工具，通过捕获浏览器网络流量并交由 AI 生成可运行的 API 客户端代码。

**核心功能**:
- 输入网站和目标（如“抓取所有 Apple 职位”），浏览器访问站点并捕获网络流量为 HAR 文件
- 支持手动模式（用户自行操作浏览器）和 Agent 模式（AI 代理自主驱动浏览器完成捕获）
- 由配置的模型分析流量，生成 Python、JavaScript、TypeScript、Go、Java、C#、PHP、Ruby、C 或 PowerShell 的 API 客户端
- 支持 `engineer` 模式，基于已有捕获重新生成客户端
- 提供编码代理技能（Skill），可接入 Claude Code、Codex、Cursor、OpenCode 等代理工具

**技术亮点**:
- 基于 Python 3.11+，通过 `uv tool install` 或 `pip` 安装
- Agent 模式借助 Node.js 浏览器工具链（Playwright/Chrome DevTools MCP 或 Vercel agent-browser CLI），无需额外 Python 依赖
- 手动模式可选择独立 Chrome 配置（`rae`）或复用已登录的本地 Chrome 窗口（`mine`）
- MIT 开源许可，含桌面端应用（RAE Desktop）

---
## 6. [anthropics/claude-code-action](https://github.com/anthropics/claude-code-action)
- **语言**: TypeScript
- **Stars**: 11,034
- **简介**: 

### AI 总结
**简介**: 一个通用的 Claude Code GitHub Action，用于在 PR 和 Issue 中回答问题并实现代码修改，支持基于工作流上下文智能激活。

**核心功能**:
- 智能模式检测：根据工作流上下文（如 @claude 提及、Issue 分配、显式提示）自动选择执行模式，无需手动配置
- 交互式代码助手：回答代码、架构和编程相关问题
- 代码审查与实现：分析 PR 变更并建议改进，可执行简单修复、重构甚至新功能开发
- PR/Issue 集成：与 GitHub 评论和 PR 审查无缝协作
- 灵活工具访问：可访问 GitHub API 和文件操作，支持通过配置启用额外工具
- 进度跟踪与结构化输出：动态更新的可视化进度指示器，以及可自动转为 GitHub Action 输出的 JSON 结果

**技术亮点**:
- 基于 TypeScript 开发，运行在用户自己的 GitHub Runner 上
- 支持多种认证方式：Anthropic 直连 API（API Key 或工作负载身份联合）、Amazon Bedrock、Google Vertex AI、Microsoft Foundry
- 统一 `prompt` 和 `claude_args` 输入配置，与 Claude Code SDK 对齐
- 提供丰富的解决方案模板（自动 PR 审查、路径特定审查、Issue 分类、安全审查等）及完整文档体系

---
## 7. [thesysdev/openui](https://github.com/thesysdev/openui)
- **语言**: TypeScript
- **Stars**: 26,849
- **简介**: The Open Standard for Generative UI

### AI 总结
**简介**: OpenUI 是一个围绕紧凑、流式优先语言 OpenUI Lang 构建的全栈、框架无关的生成式 UI 框架，用于将模型输出渲染为结构化交互界面。

**核心功能**:
- **OpenUI Lang**：面向流式输出的紧凑型结构化 UI 生成语言，比 JSON 节省最多 67% 的 token
- **内置组件库**：提供图表、表单、表格、布局等组件，可直接使用或扩展
- **从组件库生成提示词**：根据允许的组件自动生成模型指令
- **流式渲染器**：在 React、Vue、Svelte、Angular、SwiftUI、Jetpack Compose 中随 token 到达逐步解析并渲染
- **聊天与应用界面**：同一套基础可用于助手、Copilot 及更广泛的交互式产品流程
- **聊天平台消息**：通过 `@openuidev/channels` 在 Slack、Microsoft Teams、Discord、Telegram、WhatsApp 中渲染原生交互卡片

**技术亮点**:
- 框架无关核心 + 多平台一方运行时（React/Vue/Svelte/Angular/SwiftUI/Jetpack Compose）
- 流式优先的解析与渐进式渲染架构
- 组件库驱动的 prompt 生成，形成“组件库 → 系统提示词 → LLM → OpenUI Lang 流 → 渲染器 → 实时 UI”的完整链路
- 提供 `npx @openuidev/cli` 一键脚手架快速启动
- TypeScript 实现，MIT 许可

---
## 8. [alibaba/open-code-review](https://github.com/alibaba/open-code-review)
- **语言**: Go
- **Stars**: 61,918
- **简介**: Secure, fast, efficient, battle-tested at Alibaba's scale. Hybrid architecture code review tool: deterministic pipelines + LLM Agent, precise line-level comments, built-in multi-language ruleset (NPE, thread-safety, XSS, SQL injection), OpenAI & Anthropic compatible.

### AI 总结
**简介**: Open Code Review 是阿里巴巴开源的一款 AI 驱动代码审查 CLI 工具，源自其内部大规模验证的代码审查助手。

**核心功能**:
- 读取 Git diff，通过具备工具调用能力的 LLM Agent 生成行级精度的结构化审查评论
- Agent 可读取完整文件内容、搜索代码库、检查其他变更文件以获取上下文，实现深度审查
- `ocr scan` 命令支持对无有效 diff 的整个文件/目录进行审查，适用于审计陌生代码库
- 内置多语言规则集（NPE、线程安全、XSS、SQL 注入等）
- 兼容 OpenAI 与 Anthropic 模型接口，支持 Claude Code、Codex、Cursor、Kimi Code 等 Agent

**技术亮点**: 采用混合架构——确定性流水线 + LLM Agent；使用 Go 语言开发；跨平台支持 Windows/macOS/Linux；已通过 OpenSSF Best Practices Gold 认证；经过阿里集团两年、数万名开发者、数百万缺陷识别的大规模实战验证。

---
## 9. [google-gemini/demolab](https://github.com/google-gemini/demolab)
- **语言**: JavaScript
- **Stars**: 10,804
- **简介**: Skills, prompts, and scripts used to build and reproduce Gemini model demos

### AI 总结
**简介**: Gemini 团队开源的 Agent 技能库，提供用于设计和构建出色应用、Web 界面及交互式演示的可复用技能、提示词与脚本。

**核心功能**:
- `deep-research`: 通过并行子代理进行多智能体深度研究，独立搜索、验证一手来源并生成带引用的报告
- `gemini-frontend-design`: 针对 Gemini 模型优化的前端设计技能，覆盖首屏布局、配色、排版、自定义图像、文案与动效
- `nano-banana-parallax`: 基于 Gemini Nano Banana 3 原生透明度的滚动驱动 4K 多平面 2.5D 视差叙事网站
- `research-visuals`: `deep-research` 的配套技能，将验证证据转化为图表、示意图、硬件剖面图、编辑/科学插画与地图（HTML/SVG + Nano Banana 3）

**技术亮点**: 基于 JavaScript；采用轻量级开放的 Agent Skills 技术；支持通过 Vercel skills CLI、Context7 CLI、Antigravity、Claude Code、Cursor、OpenAI Codex 等多种方式安装；内置 Playwright 像素对比 QA 与 WCAG 对比度测试；官方评测显示 `deep-research` 输出在盲测中被偏好超过 90%，`gemini-frontend-design` 相对无技能方案偏好率 67%，`research-visuals` 配对方案胜率达 97.5%。

---
## 10. [future-agi/future-agi](https://github.com/future-agi/future-agi)
- **语言**: Python
- **Stars**: 6,506
- **简介**: Open-source, end-to-end platform for evaluating, observing, and improving LLM and AI agent applications. Tracing · Evals · Simulations · Datasets · Gateway · Guardrails. Self-hostable. Apache 2.0.

### AI 总结
**简介**: Future AGI 是一个开源、可自托管的端到端平台，用于评估、观测和改进 LLM 与 AI Agent 应用，通过“追踪—评估—模拟—改进”的闭环让 Agent 持续自我进化。

**核心功能**:
- **Tracing（追踪）**: 记录生产环境中 Agent 的每一次真实运行，逐步还原执行过程
- **Evals（评估）**: 对每次运行打分，并给出通过或失败的具体原因
- **Simulations（模拟）**: 用模拟用户在测试环境中重放失败案例，验证修复方案
- **Datasets（数据集）**: 管理评估与模拟所需的数据集
- **Gateway（网关）**: 提供 LLM 调用网关能力
- **Guardrails（护栏）**: 为 Agent 应用提供安全防护
- **Improve / Epoch**: 将修复作为完整运行进行试验并保留优胜方案，若修复破坏了原本通过的用例则拒绝该修复

**技术亮点**:
- 开源（Apache 2.0）且支持自托管，同时提供云端免费起步方案
- 多语言 SDK 覆盖 Python、TypeScript/JavaScript、Java、Go、C#，另有平台 SDK 与 Gateway SDK
- 主项目基于 Python，提供 Docker 镜像（futureagi/standalone）便于部署
- 以“自改进循环”为核心架构，将真实流量、评估结果与模拟测试串联成自动化优化闭环

---

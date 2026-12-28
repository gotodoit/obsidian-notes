---
tags:
  - github-trending
  - daily
date: 2026-12-28
created: 2026-12-28T01:55:42.358Z
---

# 2026-12-28 GitHub Trending Top 10

## 1. [Thysrael/Horizon](https://github.com/Thysrael/Horizon)
- **语言**: Python
- **Stars**: 21,144
- **简介**: 📡 Your own AI-powered news radar. Generates daily briefings in English & Chinese. | 用 AI 构建你专属的新闻雷达

### AI 总结
**简介**: Horizon 是一个基于 AI 的个人新闻雷达工具，可自动生成中英文每日新闻简报。

**核心功能**:
- 自动聚合新闻源并生成每日简报
- 支持英文与中文双语输出
- 可通过 GitHub Actions 每日自动运行部署

**技术亮点**: 基于 Python 开发，使用 uv 管理依赖，集成 Claude、GPT、Gemini、DeepSeek、Doubao、MiniMax 等多种 AI 模型，采用 MIT 开源协议。

---
## 2. [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge)
- **语言**: Python
- **Stars**: 9,111
- **简介**: Agent skills that turn a request into 2D game art: characters, moves, maps, and now whole games you can play in the browser.

### AI 总结
**简介**: Agent Sprite Forge 是一套面向 AI 编程助手的技能集，可将自然语言请求转化为 2D 游戏美术资源，包括角色、动作、地图，乃至可直接在浏览器中游玩的完整游戏。

**核心功能**:
- 根据文字描述生成 2D 像素风角色与动作序列（如站立呼吸、挥砍、飞踢等）
- 生成地图场景与完整可玩的小游戏，支持在浏览器中直接运行
- 兼容 Claude Code、Codex、Grok、Antigravity 等多种 AI 工具，只需一个 AI 订阅、无需 API Key
- 支持多 AI 协作分工：由 Claude 负责导演与校验、Codex 负责绘制、Grok 视频模型负责动作参考

**技术亮点**: 以 Python 为主语言，采用“Agent skills”形式将美术生成流程封装为可复用技能；通过多模型协同（导演/绘制/动作生成分工）提升产出质量，并附带各 AI 组合的实测耗时与产出对比数据。

---
## 3. [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach)
- **语言**: Python
- **Stars**: 126,853
- **简介**: Give your AI agent eyes to see the entire internet. Read & search Twitter, Reddit, YouTube, GitHub, Bilibili, XiaoHongShu — one CLI, zero API fees.

### AI 总结
**简介**: Agent Reach 是一个开源 Python CLI 工具，为 AI Agent 提供读取和搜索 Twitter、Reddit、YouTube、GitHub、B站、小红书等平台的"眼睛"，零 API 费用。

**核心功能**:
- 统一 CLI 接口，让 AI Agent 直接读取和搜索多个社交/内容平台（Twitter、Reddit、YouTube、GitHub、Bilibili、小红书等 14 个渠道）
- 支持获取需登录才能看全的内容（小红书笔记与评论、社交动态等）
- 提取 B站/YouTube 字幕、视频与播客语音转文字
- 返回干净的结构化信息（雪球行情、V2EX 帖子与完整回复、GitHub 仓库与 Issue 讨论）
- 支持本地一键安装到 Claude Code、Codex、Cursor、OpenClaw、WorkBuddy 等常用 Agent，另有免安装云端版

**技术亮点**: Python 3.10+ 实现，MIT 开源；采用本地只读方式访问平台（登录态仅留本机、不上传、不读密码库），无需自建 API 或支付第三方接口费用；提供开源本地版与托管云端版双模式，云端版覆盖 60+ 数据源并按量计费。

---
## 4. [sergebulaev/linkedin-skills](https://github.com/sergebulaev/linkedin-skills)
- **语言**: Python
- **Stars**: 8,111
- **简介**: Claude skills for LinkedIn. 12 Claude Code and Codex skills that write human-sounding LinkedIn posts, craft comments that get noticed, analyze your feed, and build a publishing cadence, all from your terminal. Content engineering by Creative Content Crafts. MIT.

### AI 总结
**简介**: 面向 LinkedIn 的 Claude Code 和 Codex 技能集，提供 12 个技能，用于撰写拟人化的帖子、评论和回复，并支持内容审核后再发布。

**核心功能**:
- 撰写 LinkedIn 帖子、评论和回复，保持用户个人风格
- 去除 AI 生成痕迹，内容发布前需用户批准
- 分析信息流内容，建立发布节奏
- 支持通过终端完成全部内容工程流程，无需编码

**技术亮点**: 基于 Python 实现，兼容 Claude Code、Codex、claude.ai Web、Claude Desktop 和 OpenClaw 等多种运行环境；内置 URL 解析、Apify 客户端和 Publora 发布客户端等工具库；采用 MIT 开源协议，并附带 `.claude/skills/` 符号链接镜像以便自动发现技能。

---
## 5. [google/or-tools](https://github.com/google/or-tools)
- **语言**: C++
- **Stars**: 15,995
- **简介**: Google's Operations Research tools:

### AI 总结
**简介**: OR-Tools 是 Google 开源的组合优化软件套件，用于快速、可移植地求解组合优化问题。

**核心功能**:
- 提供两种约束规划求解器（CP* 和 CP-SAT）
- 提供两种线性规划求解器（Glop 和 PDLP）
- 封装商业及其他开源求解器（MPSolver 和 MathOpt），支持混合整数求解
- 内置装箱、集合覆盖、背包等算法
- 提供旅行商问题（TSP）和车辆路径问题（VRP）算法
- 提供图算法（最短路径、最小费用流、最大流、线性求和分配）

**技术亮点**: 核心以 C++ 编写，同时提供 Python、C#、Java 包装；支持 Bazel 和 CMake 构建；已在 Ubuntu、macOS、Windows 上测试通过。

---
## 6. [opendatalab/MinerU](https://github.com/opendatalab/MinerU)
- **语言**: Python
- **Stars**: 87,257
- **简介**: Transforms complex documents like PDFs and Office docs into LLM-ready markdown/JSON for your Agentic workflows.

### AI 总结
**简介**: MinerU 是一个 Python 工具，用于将 PDF、Office 文档等复杂文档转换为适合 LLM 使用的 Markdown 或结构化 JSON，支持 Agentic 工作流。

**核心功能**:
- 解析 PDF 和 Office 文件，转换为 Markdown 或结构化 JSON
- 对扫描件和文档图像执行 OCR
- 提取文本、表格、公式和图片
- 支持长文档分段读取，并可引用原始页面或内容块

**技术亮点**: 基于 Python 实现，提供 PyPI 包（mineru），并配有 Web App（mineru.net）和 HuggingFace Demo；输出面向 LLM/Agent 工作流设计，强调结构化与可溯源引用。

---
## 7. [google-gemini/demolab](https://github.com/google-gemini/demolab)
- **语言**: JavaScript
- **Stars**: 11,338
- **简介**: Skills, prompts, and scripts used to build and reproduce Gemini model demos

### AI 总结
**简介**: Gemini 团队开源的 Agent Skills 库，提供用于构建和复现 Gemini 模型演示的提示词、技能与脚本，帮助编码 Agent 在需要时获得可复用的设计方向与工作流指导。

**核心功能**:
- `deep-research`：调度并行子 Agent 对复杂主题进行深度研究，独立检索、验证一手来源并生成带引用的报告
- `gemini-frontend-design`：针对 Gemini 模型优化前端设计，覆盖首屏、布局、配色、排版、自定义图像、文案与动效
- `nano-banana-parallax`：基于 Gemini Nano Banana 3 原生透明通道构建滚动驱动的 4K 多平面 2.5D 视差叙事网站
- `research-visuals`：将已验证证据转化为 HTML/SVG 图表、示意图、硬件剖面图、编辑/科学插画与地图，表格保持原生
- 支持通过 Vercel skills CLI、Context7、Antigravity、Claude Code、Cursor、OpenAI Codex 等多种方式安装

**技术亮点**: 基于轻量级开放 Skills 机制（agentskills.io），不膨胀提示词；采用多 Agent 并行编排与 Playwright 像素对比 QA；结合 Node.js + sharp RGBA 图像管线与 Gemini Nano Banana 3 原生透明能力；官方评测显示 `deep-research` 在盲测中被评委偏好超 90%，`gemini-frontend-design` 相对无技能方案偏好率 67%、相对第三方技能 75%，`research-visuals` 在 80 组定向对比中胜率 97.5%。

---
## 8. [openai/whisper](https://github.com/openai/whisper)
- **语言**: Python
- **Stars**: 116,337
- **简介**: Robust Speech Recognition via Large-Scale Weak Supervision

### AI 总结
**简介**: Whisper 是 OpenAI 开发的通用语音识别模型，基于大规模弱监督训练，支持多语言语音识别、语音翻译和语言识别。

**核心功能**:
- 多语言语音识别（支持多种语言的转录）
- 语音翻译（将非英语语音翻译为英语文本）
- 口语语言识别（自动检测音频中的语言）
- 语音活动检测（VAD）

**技术亮点**:
- 采用 Transformer 序列到序列架构，将多种语音处理任务统一表示为 token 序列预测，用单一模型替代传统语音处理流水线的多个阶段
- 提供 6 种模型规模（tiny/base/small/medium/large/turbo），参数量从 39M 到 1550M，兼顾速度与精度
- 使用特殊 token 作为任务指示符或分类目标，实现多任务联合训练
- 依赖 PyTorch 和 OpenAI 的 tiktoken 快速分词器，需配合 ffmpeg 处理音频
- 提供仅英语（`.en`）和多语言两类模型版本，`turbo` 模型为 `large-v3` 的优化版，速度提升约 8 倍且精度损失极小

---
## 9. [yushui2022/Moltskin-Browser](https://github.com/yushui2022/Moltskin-Browser)
- **语言**: Python
- **Stars**: 1,201
- **简介**: Open-source anti-detect fingerprint browser built on patched Chromium — isolated profiles, proxies & local runtime for AI agents (Claude, GPT/Codex, Antigravity & MCP).

### AI 总结
**简介**: Moltskin 是一款基于定制 Chromium 的开源反检测指纹浏览器，为多账号运营和 AI Agent 提供隔离的浏览器环境。

**核心功能**:
- **指纹隔离**：每个窗口使用独立 Profile，拥有独立的硬件/OS 指纹、Cookie 和代理配置
- **代理管理**：支持 SOCKS5/HTTP(S)、Clash/Mihomo 配置导入、代理链、动态 IP 轮换与地理对齐
- **原生翻译**：内置零扩展 Chrome 翻译（替换/双语模式），严格走窗口绑定代理
- **批量操作与迁移**：批量代理/标签/缓存工具、加密凭证库（含 2FA 自动填充）、支持 AdsPower/BitBrowser 导入及 API 兼容桥接
- **AI Agent 控制**：提供 CLI、MCP 服务及 Playwright/browser-use/Stagehand CDP 集成，支持 Claude Code、Codex、Antigravity 等
- **本地优先**：FastAPI 本地守护进程 + SQLite WAL + 系统密钥链加密，无云端账户、无遥测、永久免费

**技术亮点**: 基于 Chromium 159 的 10 项 C++ 内核补丁实现 OS/GPU/屏幕/字体/Canvas/WebAudio 指纹隔离与 WebRTC 防泄漏；Python 技术栈，23 个模块化 API Router；支持 macOS arm64 / Windows x64 / Linux x86_64，MIT 协议开源。

---
## 10. [HeyPuter/everything](https://github.com/HeyPuter/everything)
- **语言**: JavaScript
- **Stars**: 14,636
- **简介**: We're rebuilding and open-sourcing the world’s software from scratch.

### AI 总结
**简介**: HeyPuter/everything 是一个从零重建并开源全球软件的单体仓库项目，旨在为各类专有软件提供免费的开源替代方案。

**核心功能**:
- 覆盖办公套件：电子表格（替代 Excel/Google Sheets）、文档（替代 Word/Google Docs）、演示文稿（替代 PowerPoint/Google Slides）、白板（替代 Miro/FigJam）、PDF（替代 Acrobat）、笔记（替代 OneNote/Evernote）、数据库（替代 Airtable/Access）等
- 按类别组织应用：办公、协作、创意工具、工程、生产力、金融、商业、开发者工具、游戏
- 每个应用均提供在线试用链接与源码目录，便于直接体验和二次开发

**技术亮点**: 基于 JavaScript/Node.js 生态，采用单体仓库（monorepo）架构统一管理所有应用；要求 Node.js 22.12+，各应用独立位于 `src/[app-name]` 下，可通过 `npm install && npm run dev` 快速本地启动。

---

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&duration=3000&pause=800&color=2F81F7&center=true&vCenter=true&width=620&lines=Idea+to+prototype+to+shipped+product;Single+Agent+%C2%B7+Traceable+RAG+%C2%B7+Vibe+Coding;A+PRD+that+ends+up+on+a+PCB" alt="Typing SVG" />

**Nanwumei · 雷曜先** · 用 AI 把真实问题做成能跑、能迭代的产品：单 Agent 架构、可溯源 RAG、Vibe Coding，偶尔焊一块板子。

</div>

## 🔭 Focus

- **单 Agent 架构**：先把 Agent Loop 跑通，再按「缺什么补什么」加组件——RAG、工具、权限、任务系统，不为架构而架构
- **可溯源 RAG**：扫描版 PDF 分块入库、本地向量检索，正文挂文件与页码锚点，每条结论都能回原文核对
- **产品到硬件的闭环**：PRD → 原型 → Agent → ESP32 板子，用 CLI 让 Agent 改板、改壳、出生产文件
- **Skill 化的工作流**：把做产品的方法沉淀成 Skill（PRD 冻结、架构推导、写作复盘），少一次从零开始

## 🧩 Featured Projects

| 项目 | 说明 | 技术 |
| --- | --- | --- |
| [fixture-manual-agent](https://github.com/NanWuMei/fixture-manual-agent) | 夹具说明书生成 Agent：一句话起稿、大纲人工确认、逐章挂溯源锚点、导出 Word，1.5 万字说明书从 5 天压到 2 天 | Next.js · FastAPI · Chroma · DeepSeek |
| [meal-planner](https://github.com/NanWuMei/meal-planner) | 一周菜谱决策 Agent 原型：记住偏好与历史，躲开忌口、过敏原和重复菜，聚合出一份能照着买的清单 | 单文件 HTML · Agent Loop 设计 · PRD |
| [agent-status-lamp](https://github.com/NanWuMei/agent-status-lamp) | ESP32-C3 三色状态灯：把 Hook 事件映射成红黄绿，砍掉屏幕与音频，焊装器件 78 → 33，元件成本 ￥48.9 → ￥19.3 | ESP32-C3 · 嘉立创 EDA · SolidWorks |
| [Kimi-Code-RGB-Hook-Engine](https://github.com/NanWuMei/Kimi-Code-RGB-Hook-Engine) | 零新增硬件：用 Kimi Code 的 Hook 驱动 OpenRGB，把雷蛇单色绿灯鼠标变成 Coding 状态灯 | Python · FastAPI · OpenRGB |
| [chat-practice-app](https://github.com/NanWuMei/chat-practice-app) | 「镜子」中文聊天训练工具：AI 角色陪练，结束后由苏格拉底式提问复盘，不评分、只帮你看见模式 | TypeScript · 角色蒸馏 · 复盘流程设计 |
| [wechat-writer-skill](https://github.com/NanWuMei/wechat-writer-skill) | AIPM 写作 Skill：沟通对齐 → 头脑风暴 → 大纲确认 → 复盘反哺，让 AI 写出有个人观点的长文 | Agent Skills · 提示词工程 |

## ✍️ Writing & Build Logs

- 公众号「南无玫」写产品拆解与实践记录：豆包输入法体验拆解、20 块钱租张 4090 微调 Qwen3-0.6B 再接进 Dify
- 主页与项目手记：[nanwumei.github.io](https://nanwumei.github.io/Nanwumei-s-Personal-Homepage/)
- 写代码之外的时间在拆产品：习惯先写 PRD 再动手，也习惯做完把过程写下来

## 🛠 Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,ts,react,nextjs,fastapi,docker,git,linux,arduino&perline=9" alt="Tech stack" />
</p>

**Agent**：Agent Loop · Tool Calling · RAG · Hook · Agent Skills　**AI Coding**：Claude Code · Codex · Cursor · Kimi Code
**硬件**：ESP32-C3 · 嘉立创 EDA · SolidWorks · 3D 打印

## 🐍 Contributions

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NanWuMei/NanWuMei/output/github-snake-dark.svg" />
  <img src="https://raw.githubusercontent.com/NanWuMei/NanWuMei/output/github-snake.svg" alt="Contribution snake" />
</picture>
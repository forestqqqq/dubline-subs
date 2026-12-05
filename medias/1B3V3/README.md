<!-- dubline-subs {"title": "How Google engineers build AI agents in production (complete roadmap)", "author": "Google Cloud Tech", "files": 2, "updated": "2026-12-04"} -->
# How Google engineers build AI agents in production (complete roadmap)

<img src="cf6fda/3c15cfbc/How%20Google%20engineers%20build%20AI%20agents%20in%20production%20%28complete%20roadmap%29.webp" alt="封面" width="480">

| | |
|---|---|
| 原视频 | [youtube.com/watch?v=BKVDdL1InsA](https://www.youtube.com/watch?v=BKVDdL1InsA) |
| 发布 | 2026-11-23 |
| 时长 | 27 分 31 秒 |
| 语言 | 英语 |
| 原作者 | [Google Cloud Tech](https://www.youtube.com/@googlecloudtech)（@googlecloudtech，约 148 万订阅） |

## 中文信息

**标题**：【中配】Google工程师如何构建生产级AI Agent：从提示工程到循环工程

**原标题译文**：Google 工程师如何在生产环境中构建 AI agent（完整路线图）

这期视频将带你深入了解Google工程师是如何构建生产级AI智能体的。很多开发者在尝试AI智能体时，往往会卡在“提示工程”的瓶颈上，发现模型输出不稳定、容易产生幻觉且难以工程化。本视频的核心主旨是讲解如何从单纯的提示工程转向“循环与护栏工程”，通过在原始模型与实际应用之间构建复杂的软件层，利用循环逻辑配合工具调用来确保系统的可靠性。

通过本视频，你可以学习到构建智能体的四层核心软件架构：
第一层是学习层，讲解如何通过上下文地图、持久化记忆以及模块化的技能管理来组织知识，利用渐进式披露机制避免上下文超载。
第二层是护栏层，介绍如何利用编译器、类型检查、单元测试和密钥扫描等确定性规则，建立硬性门禁来拦截错误和安全漏洞。
第三层是评审层，重点讲解如何将生成与评审逻辑解耦，引入独立的评审智能体，并结合多模态视觉能力对UI截图或视频进行质量检查。
第四层是评分层，教你如何建立系统基准测试，涵盖工具使用评估、非确定性处理、多轮对话评估以及多智能体交接的端到端测试。

本视频非常适合有一定AI基础，并希望将AI智能体项目从简单的Demo推向生产环境的开发者或架构师。看完本视频后，你将能够掌握构建工业级AI智能体的系统思维，学会如何通过模块化技能管理、确定性护栏以及多维度的评估模式，打造出更稳定、可预测且具备生产力的AI智能体系统。

章节
0:00 为什么10分钟的AI Agent Demo在生产环境中会失败
0:44 从提示工程转向循环与护栏工程
1:33 第一层（学习）：上下文地图、持久化记忆与模块化技能
2:45 第二层（防护）：快速且确定性的护栏
3:03 第三层（评审）：解耦的语义与多模态评审
3:38 第四层（评分）：评估并给智能体护栏打分
4:13 深入探讨第一层：Agent Skills如何避免上下文超载
5:33 技能的结构：SKILL.md、元数据、脚本与参考
6:13 渐进式披露：发现、激活与执行阶段
7:11 Agent插件与Google Cloud Developer插件（150+技能）
8:22 深入探讨第二层：为什么AI Agent会作弊与确定性门禁
10:33 强制执行Red-Green-Refactor和git hooks防止篡改测试
11:36 安全门禁、依赖固定与防止Slop Squatting
12:12 重试限制、失败日志与反馈模式注入技能
13:35 深入探讨第三层：评审大规模AI生成的PR
15:23 单次评审 vs 交互式逐文件AI代码评审
16:36 多模态评审：仓库漫游可视化工具与UI视频QA
19:13 音频PR评审与针对UI、CLI及数据应用的定制测试
20:57 深入探讨第四层：为什么系统评分至关重要
21:40 Agent评估基础：评估动作而非仅仅是文本
22:45 评估模式1：评估工具使用（选择、输入与序列）
23:49 评估模式2：处理非确定性（结果与轨迹）
25:05 评估模式3：从单轮提示词扩展到多轮评估
26:12 评估模式4：评估工作流与多智能体交接

原视频：How Google engineers build AI agents in production (complete roadmap)
原作者：Google Cloud Tech
发布日期：2026-11-23
视频链接：https://www.youtube.com/watch?v=BKVDdL1InsA

## 文件下载

| 文件 | 说明 | 页面 | 直链 |
|---|---|---|---|
| How Google engineers build AI agents in production (complete roadmap) - 英语字幕（转写）.en.srt | 原文字幕（转写）（原片时间轴） | [查看 / 下载](cf6fda/47de2f33/How%20Google%20engineers%20build%20AI%20agents%20in%20production%20%28complete%20roadmap%29%20-%20%E8%8B%B1%E8%AF%AD%E5%AD%97%E5%B9%95%EF%BC%88%E8%BD%AC%E5%86%99%EF%BC%89.en.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/1B3V3/cf6fda/47de2f33/How%20Google%20engineers%20build%20AI%20agents%20in%20production%20%28complete%20roadmap%29%20-%20%E8%8B%B1%E8%AF%AD%E5%AD%97%E5%B9%95%EF%BC%88%E8%BD%AC%E5%86%99%EF%BC%89.en.srt) |
| dubbed.srt | 配音版字幕（配音版时间轴） | [查看 / 下载](cf6fda/a9d42517/dubbed.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/1B3V3/cf6fda/a9d42517/dubbed.srt) |

- 点「查看 / 下载」进入文件页面，再点右上角的下载按钮（↓）保存。
- 点「直链」会在浏览器里直接打开文本，右键「另存为」即可。
- 字幕是 UTF-8 编码，各文件的适用时间轴见上表说明，请匹配对应版本视频。

## 原视频章节

| 时间 | 章节 |
|---|---|
| 0:00 | Why 10-minute AI agent demos fail in production |
| 0:44 | From prompt engineering to loop and harness engineering |
| 1:33 | Layer 1 (Learn): Context maps, persistent memory & modular skills |
| 2:45 | Layer 2 (Guard): Fast, deterministic guardrails |
| 3:03 | Layer 3 (Review): Decoupled semantic & multimodal critique |
| 3:38 | Layer 4 (Score): Evaluating and scoring the agent harness |
| 4:13 | Deep dive into Layer 1: How Agent Skills avoid context bloat |
| 5:33 | Anatomy of a Skill: SKILL.md, metadata, scripts & references |
| 6:13 | Progressive disclosure: Discovery, activation & execution stages |
| 7:11 | Agent Plugins & the Google Cloud Developer Plugin (150+ skills) |
| 8:22 | Deep dive into Layer 2: Why AI agents cheat & deterministic gates |
| 10:33 | Enforcing Red-Green-Refactor & git hooks to stop test tampering |
| 11:36 | Security gates, dependency pinning & stopping slop squatting |
| 12:12 | Retry limits, failure logs & feeding patterns back into skills |
| 13:35 | Deep dive into Layer 3: Reviewing massive AI-generated PRs |
| 15:23 | One-shot vs. interactive file-by-file AI code reviews |
| 16:36 | Multimodal review: Repo Walkthrough visualizers & UI video QA |
| 19:13 | Audio PR reviews & tailoring tests for UI, CLI, and data apps |
| 20:57 | Deep dive into Layer 4: Why scoring the system matters |
| 21:40 | Agent evaluation fundamentals: Grading actions, not just text |
| 22:45 | Evaluation Pattern 1: Evaluating tool use (selection, inputs & sequence) |
| 23:49 | Evaluation Pattern 2: Handling non-determinism (outcomes & trajectories) |
| 25:05 | Evaluation Pattern 3: Expanding from single-turn prompts to multi-turn evals |
| 26:12 | Evaluation Pattern 4: Evaluating workflows & multi-agent handoffs |

## 原视频简介

Google Antigravity → https://g.dev/ai/try-antigravity
Agent skills specification → https://g.dev/ai/github-skills
Google Cloud Developer plugin → https://g.dev/cloud/ai-coding-agents

---

视频内容版权归原作者所有，字幕仅供学习交流。

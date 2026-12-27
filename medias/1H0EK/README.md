<!-- dubline-subs {"title": "Agentic AI Full Course | Build Real World AI Agents with LangChain & LangGraph", "author": "TechSimPlus Learnings", "files": 3, "updated": "2026-12-27"} -->
# Agentic AI Full Course | Build Real World AI Agents with LangChain & LangGraph

<img src="19a221/51d4a383/Agentic%20AI%20Full%20Course%20Build%20Real%20World%20AI%20Agents%20with%20LangChain%20%26%20LangGraph.webp" alt="封面" width="480">

| | |
|---|---|
| 原视频 | [youtube.com/watch?v=zJ2QJ7YLqN0](https://www.youtube.com/watch?v=zJ2QJ7YLqN0) |
| 发布 | 2026-09-30 |
| 时长 | 6 小时 11 分 1 秒 |
| 语言 | hi |
| 原作者 | [TechSimPlus Learnings](https://www.youtube.com/@TechSimPlusLearnings)（@TechSimPlusLearnings，约 2 万订阅） |

## 中文信息

**标题**：【中配】6 小时 LangGraph 实战：从零手搓两个真实的 AI Agent 项目

**原标题译文**：Agentic AI 全课程 | 使用 LangChain 和 LangGraph 构建真实世界的 AI Agent

这期视频是一门完整的 LangGraph 实战课程，旨在带你从零开始构建复杂的 Agentic AI 系统。视频不仅涵盖了基础的架构概念，还深入讲解了从状态管理、路由逻辑到高级内存持久化、人类介入以及并行执行等核心技术。通过系统的理论讲解与两个真实的端到端项目实战，帮助你掌握如何将大语言模型与各种工具结合，构建出能够执行特定任务的智能体系统。

在观看过程中，你将学到以下具体知识点：
首先是基础的状态管理，包括如何利用 Pydantic 定义全局状态类，并掌握通过归约函数（Reducer）来精确控制状态更新逻辑，例如实现消息追加而非简单的覆盖。
其次是复杂的任务流转，视频将演示如何构建基于关键词和 LLM 分类的条件边（Conditional Edges），让 AI 根据当前分类动态决定下一步的跳转路径。
在持久化与工具调用方面，你将学习如何使用 InMemMemorySaver 或 SQLite 实现会话状态持久化（Checkpointers），并掌握如何使用装饰器将 Python 函数转化为工具，利用 ToolNode 和 tools_condition 实现自动化调度。
此外，课程还涵盖了高级进阶特性：包括如何通过 Interrupt 中断机制和 Command 对象实现在特定节点等待人类输入后再恢复的操作，以及如何利用 send 方法实现复杂的扇出（Fan-out）与扇入（Fan-in）并行处理逻辑。
最后，视频包含两个完整的实战项目：一个是具备草稿生成、人类审核及 Gmail 发送功能的智能邮件 Agent，另一个是基于 SQLAlchemy 和 SQLite 数据库构建的电影票预订 Agent，涵盖了电影列表查询、预订、取消及状态查询等完整业务逻辑。

本视频非常适合希望从基础到高级掌握 LangGraph 开发框架的开发者、AI 工程人员，以及希望构建复杂 AI 工作流的 Python 程序员。只要你具备基础的 Python 编程能力，了解 LLM 基本概念并熟悉基本的 API 调用逻辑，就可以跟随本教程深入学习。

看完这期视频后，你将能够独立使用 LangGraph 框架构建具备复杂逻辑的 AI 智能体。你不仅能掌握如何定义状态和处理复杂的条件分支，还能学会如何让 AI 与数据库、外部 API 等工具交互。通过实战演练，你将具备从零开始设计、开发并部署具备人类介入机制和并行处理能力的生产级 AI Agent 项目的能力，能够真正将 AI 模型转化为解决实际问题的自动化系统。

章节
00:00 介绍与我们将要构建的内容
16:45 项目准备：虚拟环境、依赖与 Groq API 密钥
28:35 构建你的第一个图
49:50 归约函数：add_messages 与自定义归约函数
01:08:50 路由与条件边（问题解析器）
01:37:30 内存与检查点（内存存储与 SQLite、thread_id）
01:58:12 智能体与工具（ToolNode、tools_condition）
02:22:19 人类介入（中断与 Command）
02:48:40 并行执行（扇出/扇入、Send、覆盖）
03:25:10 项目 1：智能邮件 Agent（结构化输出、反馈循环）
04:29:43 项目 2：电影票预订 Agent（设计与 SQLAlchemy 数据库设置）

原视频：Agentic AI Full Course | Build Real World AI Agents with LangChain & LangGraph
原作者：TechSimPlus Learnings
发布日期：2026-09-30
视频链接：https://www.youtube.com/watch?v=zJ2QJ7YLqN0

## 文件下载

| 文件 | 说明 | 页面 | 直链 |
|---|---|---|---|
| Agentic AI Full Course Build Real World AI Agents with LangChain & LangGraph - 简体中文+印地语双语字幕.srt | 双语字幕（原片时间轴） | [查看 / 下载](67b368/04c83a04/Agentic%20AI%20Full%20Course%20Build%20Real%20World%20AI%20Agents%20with%20LangChain%20%26%20LangGraph%20-%20%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%2B%E5%8D%B0%E5%9C%B0%E8%AF%AD%E5%8F%8C%E8%AF%AD%E5%AD%97%E5%B9%95.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/1H0EK/67b368/04c83a04/Agentic%20AI%20Full%20Course%20Build%20Real%20World%20AI%20Agents%20with%20LangChain%20%26%20LangGraph%20-%20%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%2B%E5%8D%B0%E5%9C%B0%E8%AF%AD%E5%8F%8C%E8%AF%AD%E5%AD%97%E5%B9%95.srt) |
| dubbed.srt | 配音版字幕（配音版时间轴） | [查看 / 下载](67b368/07b3c49b/dubbed.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/1H0EK/67b368/07b3c49b/dubbed.srt) |
| Agentic AI Full Course Build Real World AI Agents with LangChain & LangGraph - 印地语字幕（转写）.hi.srt | 原文字幕（转写）（原片时间轴） | [查看 / 下载](67b368/f850366e/Agentic%20AI%20Full%20Course%20Build%20Real%20World%20AI%20Agents%20with%20LangChain%20%26%20LangGraph%20-%20%E5%8D%B0%E5%9C%B0%E8%AF%AD%E5%AD%97%E5%B9%95%EF%BC%88%E8%BD%AC%E5%86%99%EF%BC%89.hi.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/1H0EK/67b368/f850366e/Agentic%20AI%20Full%20Course%20Build%20Real%20World%20AI%20Agents%20with%20LangChain%20%26%20LangGraph%20-%20%E5%8D%B0%E5%9C%B0%E8%AF%AD%E5%AD%97%E5%B9%95%EF%BC%88%E8%BD%AC%E5%86%99%EF%BC%89.hi.srt) |

- 点「查看 / 下载」进入文件页面，再点右上角的下载按钮（↓）保存。
- 点「直链」会在浏览器里直接打开文本，右键「另存为」即可。
- 字幕是 UTF-8 编码，各文件的适用时间轴见上表说明，请匹配对应版本视频。

## 原视频章节

| 时间 | 章节 |
|---|---|
| 00:00 | Intro and what we'll build |
| 16:45 | Project setup: virtual env, requirements, Groq API key |
| 28:35 | Building your first graph |
| 49:50 | Reducers: add_messages and custom reducers |
| 01:08:50 | Routing and conditional edges (Issue Resolver) |
| 01:37:30 | Memory and checkpointers (InMemory and SQLite, thread_id) |
| 01:58:12 | Agents and tools (ToolNode, tools_condition) |
| 02:22:19 | Human-in-the-Loop (interrupt and Command) |
| 02:48:40 | Parallel execution (fan-out / fan-in, Send, override) |
| 03:25:10 | Project 1: Smart Email Agent (structured output, feedback loop) |
| 04:29:43 | Project 2: Movie Booking Agent (design and DB setup with SQLAlchemy) |

## 原视频简介

In this complete LangGraph course, you'll learn how to build powerful agentic AI systems and complex AI workflows from scratch. We start with the basics and go all the way to advanced concepts like conditional routing, memory, tool calling, human-in-the-loop, and parallel execution.

---

视频内容版权归原作者所有，字幕仅供学习交流。

<!-- dubline-subs {"title": "How AI Agent Memory Works: MemGPT & Memory Types | Stanford CS329Z Lecture 7 with Michael Ryan", "author": "Stanford Online", "files": 3, "updated": "2026-12-17"} -->
# How AI Agent Memory Works: MemGPT & Memory Types | Stanford CS329Z Lecture 7 with Michael Ryan

<img src="16400a/0c4687ec/How%20AI%20Agent%20Memory%20Works%20MemGPT%20%26%20Memory%20Types%20Stanford%20CS329Z%20Lecture%207%20with%20Michael%20Ryan.webp" alt="封面" width="480">

| | |
|---|---|
| 原视频 | [youtube.com/watch?v=qh5tP6PBZ6U](https://www.youtube.com/watch?v=qh5tP6PBZ6U) |
| 发布 | 2026-11-15 |
| 时长 | 1 小时 18 分 54 秒 |
| 语言 | 英语 |
| 原作者 | [Stanford Online](https://www.youtube.com/@stanfordonline)（@stanfordonline，约 139 万订阅） |

## 中文信息

**标题**：【中配】1 小时深度拆解：如何给 AI Agent 装上像人类一样的记忆

**原标题译文**：AI Agent 记忆的工作原理：MemGPT 与记忆类型 | Stanford CS329Z 第 7 讲，Michael Ryan 授课

在当前的AI浪潮中，我们已经见证了大型语言模型在各种任务上的强大表现，但如果你深入去观察那些复杂的AI智能体（Agent）项目，就会发现一个核心的瓶颈：它们往往像患了短期记忆缺失症的患者，在长对话中容易丢失上下文，无法记住用户的个人偏好，更无法从过去的经验中不断进化。本期视频将带大家深入探索AI智能体如何获得像人类一样的记忆机制，通过一小时的深度拆解，我们将从基础理论到前沿架构，全方位剖析智能体记忆的构建逻辑。

本视频将带你系统性地掌握以下核心知识点：

首先，我们将重新定义智能体的记忆体系。视频将拆解四种核心记忆类型：工作记忆（对应当前的上下文窗口）、情景记忆（记录原始的操作轨迹）、语义记忆（存储事实性知识）以及程序记忆（包含技能和规则）。同时，我们将深入探讨记忆与长上下文的关系，解释为什么即便在拥有百万级上下文窗口的今天，我们依然需要高效的记忆管理系统来应对大海捞针式的检索难题。

其次，我们将对比多种主流的存储架构模式。除了基础的文件系统层级管理，我们将详细分析数据库在向量搜索、SQL查询以及BM25检索中的应用，并探讨知识图谱在实体关系检索中的独特优势。特别值得关注的是技能库模式，我们将以Voyager项目为例，讲解智能体如何通过尝试任务并成功后，将代码或描述存入技能库，并通过Embedding相似度检索来减少提示词的重复迭代。

核心内容部分，我们将深度解析MemGPT的分层记忆架构。这包括可读写的动态工作上下文、利用FIFO队列实现的短期召回存储，以及基于向量数据库的长期存档存储。此外，视频还将重点讲解反思性记忆巩固（Reflection）这一关键技术，揭示智能体如何在非交互的睡眠时间里，对过去的轨迹进行反思，从而推导出并整合出更高维度的语义记忆。

最后，我们将进入记忆的维护与评估实战。视频将介绍A-MEM如何建立记忆联系，以及Mem0如何通过实体提取和关系生成器来动态更新知识图谱。同时，我们将涵盖LocoMo、Persona Mem等评估标准，区分高召回率与高准确率，并讨论在实际应用中必须面对的隐私保护、记忆投毒、选择性遗忘以及避免过度个性化导致的回答偏差等核心挑战。

本视频非常适合AI研究人员、智能体开发者以及机器学习工程师观看。如果你已经熟悉大语言模型的基础原理，了解RAG（检索增强生成）的基本概念，并且具备基础的Python编程或数据库基础知识，那么这期视频将为你提供极具价值的工程实践参考。

看完本视频后，你将能够清晰地构建出一套完整的智能体记忆架构。你不仅能理解不同记忆类型的本质区别，还能掌握如何设计分层存储系统，学会利用反思机制让智能体具备自我进化能力。通过学习MemGPT、Voyager、A-MEM和Mem0等前沿项目的技术路径，你将具备从零开始构建具备持久记忆、能够学习用户偏好并不断优化自身技能的复杂AI智能体的能力。无论你是想优化现有的对话机器人，还是在研发复杂的自动化Agent，这期视频提供的深度技术拆解都将为你提供关键的思路支撑。

原视频：How AI Agent Memory Works: MemGPT & Memory Types | Stanford CS329Z Lecture 7 with Michael Ryan
原作者：Stanford Online
发布日期：2026-11-15
视频链接：https://www.youtube.com/watch?v=qh5tP6PBZ6U

## 文件下载

| 文件 | 说明 | 页面 | 直链 |
|---|---|---|---|
| dubbed.srt | 配音版字幕（配音版时间轴） | [查看 / 下载](2ae03b/628bea17/dubbed.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/X5TDQ/2ae03b/628bea17/dubbed.srt) |
| How AI Agent Memory Works MemGPT & Memory Types Stanford CS329Z Lecture 7 with Michael Ryan - 英语字幕（转写）.en.srt | 原文字幕（转写）（原片时间轴） | [查看 / 下载](2ae03b/e37bf201/How%20AI%20Agent%20Memory%20Works%20MemGPT%20%26%20Memory%20Types%20Stanford%20CS329Z%20Lecture%207%20with%20Michael%20Ryan%20-%20%E8%8B%B1%E8%AF%AD%E5%AD%97%E5%B9%95%EF%BC%88%E8%BD%AC%E5%86%99%EF%BC%89.en.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/X5TDQ/2ae03b/e37bf201/How%20AI%20Agent%20Memory%20Works%20MemGPT%20%26%20Memory%20Types%20Stanford%20CS329Z%20Lecture%207%20with%20Michael%20Ryan%20-%20%E8%8B%B1%E8%AF%AD%E5%AD%97%E5%B9%95%EF%BC%88%E8%BD%AC%E5%86%99%EF%BC%89.en.srt) |
| How AI Agent Memory Works MemGPT & Memory Types Stanford CS329Z Lecture 7 with Michael Ryan - 中英双语字幕.srt | 双语字幕（原片时间轴） | [查看 / 下载](2ae03b/f8889ec3/How%20AI%20Agent%20Memory%20Works%20MemGPT%20%26%20Memory%20Types%20Stanford%20CS329Z%20Lecture%207%20with%20Michael%20Ryan%20-%20%E4%B8%AD%E8%8B%B1%E5%8F%8C%E8%AF%AD%E5%AD%97%E5%B9%95.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/X5TDQ/2ae03b/f8889ec3/How%20AI%20Agent%20Memory%20Works%20MemGPT%20%26%20Memory%20Types%20Stanford%20CS329Z%20Lecture%207%20with%20Michael%20Ryan%20-%20%E4%B8%AD%E8%8B%B1%E5%8F%8C%E8%AF%AD%E5%AD%97%E5%B9%95.srt) |

- 点「查看 / 下载」进入文件页面，再点右上角的下载按钮（↓）保存。
- 点「直链」会在浏览器里直接打开文本，右键「另存为」即可。
- 字幕是 UTF-8 编码，各文件的适用时间轴见上表说明，请匹配对应版本视频。

## 原视频简介

Browse Stanford's online courses in Agentic AI: https://stanford.io/4AIRb2z

---

视频内容版权归原作者所有，字幕仅供学习交流。

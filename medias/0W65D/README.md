<!-- dubline-subs {"title": "AI Memory, RAG & Prompt Injection Explained | Stanford CS193T Lecture 3 with Cynthia Bailey", "author": "Stanford Online", "files": 3, "updated": "2026-12-15"} -->
# AI Memory, RAG & Prompt Injection Explained | Stanford CS193T Lecture 3 with Cynthia Bailey

<img src="ea0631/17290a39/AI%20Memory%2C%20RAG%20%26%20Prompt%20Injection%20Explained%20Stanford%20CS193T%20Lecture%203%20with%20Cynthia%20Bailey.webp" alt="封面" width="480">

| | |
|---|---|
| 原视频 | [youtube.com/watch?v=8Ok6ZYILp2Q](https://www.youtube.com/watch?v=8Ok6ZYILp2Q) |
| 发布 | 2026-11-11 |
| 时长 | 1 小时 3 分 19 秒 |
| 语言 | 英语 |
| 原作者 | [Stanford Online](https://www.youtube.com/@stanfordonline)（@stanfordonline，约 138 万订阅） |

## 中文信息

**标题**：【中配】斯坦福教授带你拆解AI上下文窗口与RAG原理

**原标题译文**：AI Memory, RAG 与 Prompt Injection 解析 | Stanford CS193T 第 3 讲 Cynthia Bailey 授课

这期视频带你深入探索人工智能模型的核心运作逻辑，由斯坦福大学教授带领大家拆解AI上下文窗口的构成、检索增强生成（RAG）的底层原理，以及模型在处理复杂任务时的记忆机制与安全风险。视频不仅停留在表层的对话技巧，而是从技术架构出发，剖析模型是如何接收、处理和生成信息的，旨在帮助你从底层逻辑上掌握如何更精准、安全地操控AI。

通过本视频的学习，你可以掌握以下核心知识点：
首先是关于上下文窗口的深度解析。你会了解到上下文窗口并非简单的对话记录，而是由系统提示词、用户提示词、模型生成的响应、上传的文档以及网络搜索结果等连续Token块共同构成的动态流。
其次是RAG（检索增强生成）的原理与失效模式。视频详细讲解了RAG如何通过动态检索相关内容放入上下文窗口，从而解决数据量过大无法全部放入窗口的难题。同时，视频还揭示了模型在处理RAG知识与自身训练数据冲突时的两种典型失败模式：一是过度顺从错误信息的适应性变色龙，二是拒绝采纳正确信息的固执的树懒。
此外，视频还分享了高级的交互策略，如策略性保留技巧。通过故意隐瞒用户身份或初始创意，可以有效减少模型的谄媚倾向和锚定效应，从而获取更客观、中立的反馈。
在安全防范方面，视频深入探讨了提示词注入风险。由于模型目前难以完全区分系统提示词与用户提示词，隐藏在网页或文档中的恶意指令可能导致安全漏洞。视频将揭秘这些攻击手段，并提供防御思路。
最后，视频还介绍了如何利用Claude中的Skills或Gemini中的Gems功能，将复杂的提示词转化为可重用的资产，而非仅仅依赖模型微调。

本视频非常适合AI开发者、提示词工程师，以及希望深入理解AI底层逻辑的科研人员或高级用户观看。如果你已经具备基础的AI对话经验，并且了解基本的提示词概念，那么这期视频将为你提供极具价值的进阶视角。

看完本视频后，你将能够清晰地理解AI处理信息的全过程，掌握如何通过管理上下文和利用策略性保留来优化模型输出。你将学会识别并防范提示词注入等安全威胁，并掌握将复杂指令转化为可重用技能的实操方法，从而在实际应用中更专业地驾驭各类AI工具。

章节
0:00 管理来源与上下文窗口
1:06 在ChatGPT中保存偏好
3:24 Claude的系统提示词与自定义指令
6:53 AI跨对话的记忆机制
9:44 将ChatGPT记忆导入Gemini
11:25 填满上下文窗口的一切内容
15:47 聊天隐私：你的对话会训练模型吗
18:41 RAG：检索增强生成
22:31 适应性变色龙还是固执的树懒
28:43 保存可重用提示词：Claude Skills 与 Gems
36:19 获取客观AI反馈的策略性保留
44:47 覆盖系统提示词与红队测试
50:01 来自网络文档的提示词注入
53:57 问答：连接器与提示词注入防御

原视频：AI Memory, RAG & Prompt Injection Explained | Stanford CS193T Lecture 3 with Cynthia Bailey
原作者：Stanford Online
发布日期：2026-11-11
视频链接：https://www.youtube.com/watch?v=8Ok6ZYILp2Q

## 文件下载

| 文件 | 说明 | 页面 | 直链 |
|---|---|---|---|
| AI Memory, RAG & Prompt Injection Explained Stanford CS193T Lecture 3 with Cynthia Bailey - 英语字幕（转写）.en.srt | 原文字幕（转写）（原片时间轴） | [查看 / 下载](89ad12/0cd20de6/AI%20Memory%2C%20RAG%20%26%20Prompt%20Injection%20Explained%20Stanford%20CS193T%20Lecture%203%20with%20Cynthia%20Bailey%20-%20%E8%8B%B1%E8%AF%AD%E5%AD%97%E5%B9%95%EF%BC%88%E8%BD%AC%E5%86%99%EF%BC%89.en.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/0W65D/89ad12/0cd20de6/AI%20Memory%2C%20RAG%20%26%20Prompt%20Injection%20Explained%20Stanford%20CS193T%20Lecture%203%20with%20Cynthia%20Bailey%20-%20%E8%8B%B1%E8%AF%AD%E5%AD%97%E5%B9%95%EF%BC%88%E8%BD%AC%E5%86%99%EF%BC%89.en.srt) |
| AI Memory, RAG & Prompt Injection Explained Stanford CS193T Lecture 3 with Cynthia Bailey - 中英双语字幕.srt | 双语字幕（原片时间轴） | [查看 / 下载](89ad12/2378e25f/AI%20Memory%2C%20RAG%20%26%20Prompt%20Injection%20Explained%20Stanford%20CS193T%20Lecture%203%20with%20Cynthia%20Bailey%20-%20%E4%B8%AD%E8%8B%B1%E5%8F%8C%E8%AF%AD%E5%AD%97%E5%B9%95.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/0W65D/89ad12/2378e25f/AI%20Memory%2C%20RAG%20%26%20Prompt%20Injection%20Explained%20Stanford%20CS193T%20Lecture%203%20with%20Cynthia%20Bailey%20-%20%E4%B8%AD%E8%8B%B1%E5%8F%8C%E8%AF%AD%E5%AD%97%E5%B9%95.srt) |
| dubbed.srt | 配音版字幕（配音版时间轴） | [查看 / 下载](89ad12/a04cb151/dubbed.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/0W65D/89ad12/a04cb151/dubbed.srt) |

- 点「查看 / 下载」进入文件页面，再点右上角的下载按钮（↓）保存。
- 点「直链」会在浏览器里直接打开文本，右键「另存为」即可。
- 字幕是 UTF-8 编码，各文件的适用时间轴见上表说明，请匹配对应版本视频。

## 原视频章节

| 时间 | 章节 |
|---|---|
| 0:00 | Managing sources and the context window |
| 1:06 | Saving preferences in ChatGPT |
| 3:24 | Claude's system prompt and custom instructions |
| 6:53 | How AI memory works across chats |
| 9:44 | Importing ChatGPT memories into Gemini |
| 11:25 | Everything that fills the context window |
| 15:47 | Chat privacy: do your chats train AI models? |
| 18:41 | RAG: retrieval-augmented generation |
| 22:31 | Adaptive Chameleon or Stubborn Sloth |
| 28:43 | Saving reusable prompts: Claude Skills, Gems |
| 36:19 | Strategic withholding for candid AI feedback |
| 44:47 | Overriding the system prompt and red teaming |
| 50:01 | Prompt injection from web documents |
| 53:57 | Q&A: connectors and prompt injection defenses |

## 原视频简介

Explore AI courses and programs from Stanford Online: https://stanford.io/4BYTekh

---

视频内容版权归原作者所有，字幕仅供学习交流。

<!-- dubline-subs {"title": "How LLM Models Work: Karpathy's 1-Hour Talk Explained", "author": "Ray Chui", "files": 3, "updated": "2026-12-01"} -->
# How LLM Models Work: Karpathy's 1-Hour Talk Explained

<img src="6d81d6/21dfc662/How%20LLM%20Models%20Work%20Karpathy%27s%201-Hour%20Talk%20Explained.webp" alt="封面" width="480">

| | |
|---|---|
| 原视频 | [youtube.com/watch?v=HOCV6RHwg88](https://www.youtube.com/watch?v=HOCV6RHwg88) |
| 发布 | 2026-11-18 |
| 时长 | 24 分 39 秒 |
| 语言 | 英语 |
| 原作者 | [Ray Chui](https://www.youtube.com/@raychuiai)（@raychuiai，6 订阅） |

## 中文信息

**标题**：【中配】140GB的Llama 2文件里到底藏了什么？带你拆解LLM底层逻辑

**原标题译文**：LLM 模型是如何工作的：解析 Karpathy 的 1 小时演讲

这期视频将带你深入拆解大型语言模型（LLM）的底层逻辑。我们以 Llama 2 模型中高达 140GB 的参数文件为切入点，通过解析人工智能专家 Andrej Karpathy 的核心观点，带你透视这些庞大的文件背后究竟隐藏着怎样的技术奥秘。视频将从模型的基础架构出发，全方位剖析模型是如何从海量数据中提取知识，并最终转化为我们现在看到的智能对话能力的。

通过本期视频的学习，你可以掌握以下核心知识点：
首先是关于 LLM 本质的理解，模型实际上是一种有损压缩，它通过预测下一个词的概率，将互联网上的海量知识压缩进参数文件中，这也是模型具备逻辑能力但同时容易产生幻觉的根本原因。
其次是模型的三阶段训练全流程，包括获取基础知识的预训练、让模型学会遵循人类指令的监督微调（SFT），以及让模型符合人类价值观的强化学习（RLHF）。
第三是核心架构原理，我们将深入探讨 Transformer 架构中的注意力机制，了解模型是如何通过计算词与词之间的关联强度来理解上下文信息的。
第四是 AI 的演进方向，包括模型如何从直觉式的快速反应（系统 1）向需要深度思考和推理的逻辑过程（系统 2）转变，以及像 DeepSeek R1 这样通过自我对弈和强化学习实现自我进化的逻辑。
第五是全新的架构类比，我们将模型视为 CPU，上下文窗口视为内存，而外部工具如搜索引擎、数据库和 API 则对应于外设和硬盘，这种操作系统式的视角能帮你建立全新的认知。
最后是安全挑战与防范，包括越狱攻击、提示词注入以及数据投毒等风险，并学习如何在实际应用中通过明确权限范围和保留人类最终确认权来建立防护机制。

本期视频非常适合对 AI 底层原理感兴趣的开发者或技术爱好者，同时也适合那些希望超越单纯使用工具层面，深入理解 LLM 逻辑的从业者。此外，对于需要了解 AI 安全风险、防范提示词注入等问题的系统架构师或产品经理来说，这期视频提供的系统性架构视角也将非常有帮助。

看完这期视频后，你将能够从底层逻辑上理解大型语言模型的运作原理，不再仅仅把 AI 当作一个黑盒工具，而是能够清晰地描述模型是如何通过预测概率来生成内容的。你将掌握模型训练的完整链路，能够辨析幻觉产生的技术成因，并学会用操作系统的视角去思考 AI 应用的架构设计。更重要的是，你将具备识别常见安全漏洞的能力，能够在构建 AI 系统时，从架构层面考虑如何防范提示词注入等风险，从而更专业地参与到 AI 相关产品的设计与开发中。

章节
00:00 为什么理解 LLM 比追逐新工具更重要
00:40 什么是 LLM：两个文件（Llama 2）
01:38 LLM 是如何训练的：预训练解析
04:06 Token 与下一个词预测
04:35 为什么 AI 会产生幻觉
07:18 从基础模型到 AI 助手（SFT）
09:22 RLHF 原理详解
10:41 为什么没人能修复模型的权重
12:26 Transformer 与注意力机制解析
13:22 我们仍然无法解释的 LLM 内部机制
14:27 系统 1 与系统 2：推理模型
16:03 多模态与定制化 AI
17:01 自我进化：从 AlphaGo 到 DeepSeek R1
18:41 将 LLM 视为操作系统
20:08 LLM 安全：越狱与提示词注入
23:21 总结

原视频：How LLM Models Work: Karpathy's 1-Hour Talk Explained
原作者：Ray Chui
发布日期：2026-11-18
视频链接：https://www.youtube.com/watch?v=HOCV6RHwg88

## 文件下载

| 文件 | 说明 | 页面 | 直链 |
|---|---|---|---|
| dubbed.srt | 配音版字幕（配音版时间轴） | [查看 / 下载](b6a1b9/0e3d4b80/dubbed.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/F79YH/b6a1b9/0e3d4b80/dubbed.srt) |
| How LLM Models Work Karpathy's 1-Hour Talk Explained - 英语字幕（转写）.en.srt | 原文字幕（转写）（原片时间轴） | [查看 / 下载](b6a1b9/8ffc7519/How%20LLM%20Models%20Work%20Karpathy%27s%201-Hour%20Talk%20Explained%20-%20%E8%8B%B1%E8%AF%AD%E5%AD%97%E5%B9%95%EF%BC%88%E8%BD%AC%E5%86%99%EF%BC%89.en.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/F79YH/b6a1b9/8ffc7519/How%20LLM%20Models%20Work%20Karpathy%27s%201-Hour%20Talk%20Explained%20-%20%E8%8B%B1%E8%AF%AD%E5%AD%97%E5%B9%95%EF%BC%88%E8%BD%AC%E5%86%99%EF%BC%89.en.srt) |
| How LLM Models Work Karpathy's 1-Hour Talk Explained - 中英双语字幕.srt | 双语字幕（原片时间轴） | [查看 / 下载](b6a1b9/b45848cd/How%20LLM%20Models%20Work%20Karpathy%27s%201-Hour%20Talk%20Explained%20-%20%E4%B8%AD%E8%8B%B1%E5%8F%8C%E8%AF%AD%E5%AD%97%E5%B9%95.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/F79YH/b6a1b9/b45848cd/How%20LLM%20Models%20Work%20Karpathy%27s%201-Hour%20Talk%20Explained%20-%20%E4%B8%AD%E8%8B%B1%E5%8F%8C%E8%AF%AD%E5%AD%97%E5%B9%95.srt) |

- 点「查看 / 下载」进入文件页面，再点右上角的下载按钮（↓）保存。
- 点「直链」会在浏览器里直接打开文本，右键「另存为」即可。
- 字幕是 UTF-8 编码，各文件的适用时间轴见上表说明，请匹配对应版本视频。

## 原视频章节

| 时间 | 章节 |
|---|---|
| 00:00 | Why understanding LLMs beats chasing new tools |
| 00:40 | What an LLM is: two files (Llama 2) |
| 01:38 | How LLMs are trained: pre-training explained |
| 04:06 | Tokens and next-word prediction |
| 04:35 | Why AI hallucinates |
| 07:18 | Base model to AI assistant (SFT) |
| 09:22 | RLHF explained |
| 10:41 | Why nobody can fix a model's weights |
| 12:26 | Transformer and attention explained |
| 13:22 | What we still can't interpret in LLMs |
| 14:27 | System 1 vs System 2: reasoning models |
| 16:03 | Multimodal and custom AI |
| 17:01 | Self-improvement: AlphaGo to DeepSeek R1 |
| 18:41 | The LLM as an operating system |
| 20:08 | LLM security: jailbreaks and prompt injection |
| 23:21 | Summary |

## 原视频简介

Learn how LLM models work, from training to hallucination, in plain language. This walks through Andrej Karpathy's Intro to Large Language Models talk.
Full article with the tools and prompts: https://www.patreon.com/posts/how-large-models-175411834

---

视频内容版权归原作者所有，字幕仅供学习交流。

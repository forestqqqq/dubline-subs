<!-- dubline-subs {"title": "Anthropic Researcher Explains How LLMs Are Built and Trained", "author": "Matthew Berman", "files": 2, "updated": "2026-12-20"} -->
# Anthropic Researcher Explains How LLMs Are Built and Trained

<img src="e0929a/2d542222/Anthropic%20Researcher%20Explains%20How%20LLMs%20Are%20Built%20and%20Trained.webp" alt="封面" width="480">

| | |
|---|---|
| 原视频 | [youtube.com/watch?v=Sjdvu4nHfDk](https://www.youtube.com/watch?v=Sjdvu4nHfDk) |
| 发布 | 2026-11-12 |
| 时长 | 56 分 15 秒 |
| 语言 | 英语 |
| 原作者 | [Matthew Berman](https://www.youtube.com/@matthew_berman)（@matthew_berman，约 65 万订阅） |

## 中文信息

**标题**：【中配】56分钟带你拆解LLM从底层数学到o1推理逻辑的演进

**原标题译文**：Anthropic 研究员讲解 LLM 是如何构建和训练的

这期视频将带你深度拆解大型语言模型（LLM）从最底层的数学原理到当前最前沿的推理模型演进的全过程。很多时候我们只是在调用API或者使用现成的模型，却往往忽略了这些模型背后复杂的逻辑链条。本视频旨在打破技术黑盒，通过系统性的梳理，带你从神经网络的数学基础出发，一步步推演到如今备受瞩目的o1和DeepSeek R1等推理模型是如何诞生的。

在视频的前半部分，我们将深入探讨神经网络的本质。你会了解到神经网络实际上是一个通用的函数拟合器，它的核心任务是通过不断调整权重参数，将复杂的输入映射到目标输出上。我们将深入剖析训练的核心逻辑，即如何通过最小化损失函数来减少预测值与真实值之间的偏差。此外，视频还会详细解释自动求导引擎（如PyTorch、Jax等）是如何利用微积分中的链式法则来计算梯度，并结合反向传播算法和学习率来指导参数更新的。这些基础数学原理是所有深度学习技术的基石，理解了这些，你才能真正明白模型是如何“学习”到真实世界的规律的。

接着，视频将进入语言模型的构建核心。我们会对比基础模型（Base Model）与指令模型（Instruction Model）之间的本质区别。基础模型本质上是海量数据驱动的自动补全引擎，它们并不具备助手人格，而是倾向于预测下一个Token。而指令微调技术则是如何通过特定的格式和用户与助手的对话数据，赋予模型特定的角色和遵循指令的能力。通过这一部分的讲解，你可以清晰地掌握模型是如何从一个“只会续写文字的机器”转变为一个“能听懂指令的AI助手”的。

视频的后半部分将聚焦于当前最热门的推理能力演进。我们将探讨为什么简单的提示词技术，如让模型“让我们一步步思考”，能够起到初步的引导作用。更重要的是，我们将深入剖析强化学习（RL）在推理模型中的关键作用。强化学习让模型不再仅仅是模仿人类的思考样式，而是通过在试错中不断迭代，获得真正的自主思考能力。视频还会详细讲解DeepSeek R1采用的GRPO算法原理，解释它是如何通过对同一问题生成多个回答并打分，计算优势值来更新模型参数的。同时，我们还会讨论在线策略训练（On-policy training）的重要性，即让模型利用自身的逻辑电路生成数据并自我强化，从而更好地保留并提升模型的推理能力。

这期视频非常适合对大模型底层原理感兴趣的开发者、研究者，以及想要深入了解DeepSeek R1或OpenAI o1等推理模型技术原理的AI爱好者。如果你具备基础的Python编程基础，并且对微积分的基本概念（如导数）有所了解，那么本视频的内容将为你提供极高的价值。

看完这期视频后，你将能够从底层数学角度理解神经网络的训练机制，掌握从预训练到指令微调的转化逻辑，并透彻理解当前推理模型背后的强化学习原理。你将不再仅仅满足于使用模型，而是能够从技术本质上理解模型是如何思考的，从而在未来的AI研究或工程实践中拥有更深厚的理论支撑。

原视频：Anthropic Researcher Explains How LLMs Are Built and Trained
原作者：Matthew Berman
发布日期：2026-11-12
视频链接：https://www.youtube.com/watch?v=Sjdvu4nHfDk

## 文件下载

| 文件 | 说明 | 页面 | 直链 |
|---|---|---|---|
| dubbed.srt | 配音版字幕（配音版时间轴） | [查看 / 下载](e0929a/1bf99286/dubbed.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/KB04K/e0929a/1bf99286/dubbed.srt) |
| Anthropic Researcher Explains How LLMs Are Built and Trained - 英语字幕.en.srt | 原文字幕（转写）（原片时间轴） | [查看 / 下载](e0929a/1f5b6df7/Anthropic%20Researcher%20Explains%20How%20LLMs%20Are%20Built%20and%20Trained%20-%20%E8%8B%B1%E8%AF%AD%E5%AD%97%E5%B9%95.en.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/KB04K/e0929a/1f5b6df7/Anthropic%20Researcher%20Explains%20How%20LLMs%20Are%20Built%20and%20Trained%20-%20%E8%8B%B1%E8%AF%AD%E5%AD%97%E5%B9%95.en.srt) |

- 点「查看 / 下载」进入文件页面，再点右上角的下载按钮（↓）保存。
- 点「直链」会在浏览器里直接打开文本，右键「另存为」即可。
- 字幕是 UTF-8 编码，各文件的适用时间轴见上表说明，请匹配对应版本视频。

## 原视频简介

Check out Jeremy on X: https://x.com/jeremyberman

---

视频内容版权归原作者所有，字幕仅供学习交流。

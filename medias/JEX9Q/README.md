<!-- dubline-subs {"title": "INTELLECT-4: Prime Intellect's 284B Model That Manages Its Own Memory", "author": "saffyk1", "files": 3, "updated": "2026-12-26"} -->
# INTELLECT-4: Prime Intellect's 284B Model That Manages Its Own Memory

<img src="f7c5e4/dc4f3ac7/INTELLECT-4%20Prime%20Intellect%27s%20284B%20Model%20That%20Manages%20Its%20Own%20Memory.webp" alt="封面" width="480">

| | |
|---|---|
| 原视频 | [youtube.com/watch?v=SWoJiYvinK8](https://www.youtube.com/watch?v=SWoJiYvinK8) |
| 发布 | 2026-12-22 |
| 时长 | 8 分 57 秒 |
| 语言 | 英语 |
| 原作者 | [saffyk1](https://www.youtube.com/@saffyk1)（@saffyk1，592 订阅） |

## 中文信息

**标题**：【中配】看完就能搞懂递归语言模型RLM如何自主派生子代理

**原标题译文**：INTELLECT-4：Prime Intellect 开发的能够自主管理内存的 284B 模型

这期视频将带大家深入了解由 Prime Intellect 开发的 INTELLECT-4 模型。这不仅仅是一个常规的大语言模型，它最核心的突破在于其作为递归语言模型（RLM）的特性。通过这期视频，我们将重点剖析模型如何通过持久化的 Python 内核来管理自身的记忆，如何精准地调用各种工具，以及最令人惊叹的——模型如何能够自主地派生出子代理来协同完成复杂任务。

在视频中，我们将详细拆解以下核心知识点：

首先是 RLM 的核心循环机制。我们将探讨模型是如何在自己的代理框架内进行训练的，它学会了在持久化的 Python 内核中编写代码，并能够有效地保留变量状态，从而在复杂的逻辑流中维持连续性。

其次是创新的记忆管理策略。面对高达 1M token 的超长上下文窗口，当接近上限时，模型采取了怎样的策略？视频将展示模型如何生成交接摘要，并利用这些摘要重新开始对话，同时确保内核和子代理的完整对话信息得以保留。

接着是关于模型架构的深度解析。我们将剖析其混合专家模型（MoE）的细节，包括在 284B 总参数的规模下，每个 token 如何激活 13B 参数，以及 256 个路由专家与 1 个共享专家的具体配置。

此外，视频还会揭示一个至关重要的行业真相：测试框架对得分的显著影响。我们将对比同一模型在不同代理框架下表现出的巨大差异，帮助大家建立更客观的评估标准。

最后，视频还会涵盖硬核的工程技术细节，包括在 456 块 B200 GPU 上进行的 RL 训练规模、不同推理强度的 token 消耗与表现对比，以及在 VLLM 路径下部署所需的具体硬件显存需求。

本期视频非常适合以下人群观看：如果您是对大模型架构、混合专家模型（MoE）感兴趣的开发者，或者正在研究 AI Agent、递归语言模型（RLM）以及长上下文管理技术的科研人员，这期内容将为您提供极具价值的参考。同时，对于需要了解高性能模型部署要求、关注 GPU 显存需求和推理优化路径的工程技术人员来说，视频中提供的硬件配置和托管价格信息也将非常有帮助。

看完这期视频后，您将能够清晰地理解递归语言模型的工作原理，掌握模型在处理超长上下文时的记忆压缩技巧，并能够准确评估不同代理框架对模型性能的影响。无论您是希望深入研究 AI 前沿技术的科研工作者，还是负责模型落地部署的工程人员，这期视频都将为您提供从模型原理到工程实践的全方位知识支持。

章节
0:00 它能管理自己的记忆吗？
0:31 模型基本信息
1:02 递归语言模型
1:39 训练过程
2:29 基准测试表
3:25 逐项对比
4:18 框架的影响
4:56 暂无独立评分
5:28 运行配置要求
6:29 托管访问与价格
7:06 开源技术栈
7:42 许可证说明
8:12 总结

原视频：INTELLECT-4: Prime Intellect's 284B Model That Manages Its Own Memory
原作者：saffyk1
发布日期：2026-12-22
视频链接：https://www.youtube.com/watch?v=SWoJiYvinK8

## 文件下载

| 文件 | 说明 | 页面 | 直链 |
|---|---|---|---|
| dubbed.srt | 配音版字幕（配音版时间轴） | [查看 / 下载](f7c5e4/4c02e105/dubbed.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/JEX9Q/f7c5e4/4c02e105/dubbed.srt) |
| INTELLECT-4 Prime Intellect's 284B Model That Manages Its Own Memory - 英语字幕（转写）.en.srt | 原文字幕（转写）（原片时间轴） | [查看 / 下载](f7c5e4/701d62db/INTELLECT-4%20Prime%20Intellect%27s%20284B%20Model%20That%20Manages%20Its%20Own%20Memory%20-%20%E8%8B%B1%E8%AF%AD%E5%AD%97%E5%B9%95%EF%BC%88%E8%BD%AC%E5%86%99%EF%BC%89.en.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/JEX9Q/f7c5e4/701d62db/INTELLECT-4%20Prime%20Intellect%27s%20284B%20Model%20That%20Manages%20Its%20Own%20Memory%20-%20%E8%8B%B1%E8%AF%AD%E5%AD%97%E5%B9%95%EF%BC%88%E8%BD%AC%E5%86%99%EF%BC%89.en.srt) |
| INTELLECT-4 Prime Intellect's 284B Model That Manages Its Own Memory - 中英双语字幕.srt | 双语字幕（原片时间轴） | [查看 / 下载](f7c5e4/d9fe350a/INTELLECT-4%20Prime%20Intellect%27s%20284B%20Model%20That%20Manages%20Its%20Own%20Memory%20-%20%E4%B8%AD%E8%8B%B1%E5%8F%8C%E8%AF%AD%E5%AD%97%E5%B9%95.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/JEX9Q/f7c5e4/d9fe350a/INTELLECT-4%20Prime%20Intellect%27s%20284B%20Model%20That%20Manages%20Its%20Own%20Memory%20-%20%E4%B8%AD%E8%8B%B1%E5%8F%8C%E8%AF%AD%E5%AD%97%E5%B9%95.srt) |

- 点「查看 / 下载」进入文件页面，再点右上角的下载按钮（↓）保存。
- 点「直链」会在浏览器里直接打开文本，右键「另存为」即可。
- 字幕是 UTF-8 编码，各文件的适用时间轴见上表说明，请匹配对应版本视频。

## 原视频章节

| 时间 | 章节 |
|---|---|
| 0:00 | It manages its own memory? |
| 0:31 | What the model is |
| 1:02 | A recursive language model |
| 1:39 | The training run |
| 2:29 | The benchmark table |
| 3:25 | Row by row |
| 4:18 | The harness matters |
| 4:56 | No independent score yet |
| 5:28 | What it takes to run |
| 6:29 | Hosted access and price |
| 7:06 | The open stack |
| 7:42 | The licence |
| 8:12 | Close |

## 原视频简介

INTELLECT-4 is out from Prime Intellect: a 284-billion-parameter mixture of experts with 13 billion active per token, a 1M-token context window, text only, and an MIT licence. What makes it different is how it was trained: as a recursive language model (RLM), inside its own agent harness — writing Python in a persistent kernel, calling tools from code, spawning sub-agents and compacting its own context with a handoff summary.

---

视频内容版权归原作者所有，字幕仅供学习交流。

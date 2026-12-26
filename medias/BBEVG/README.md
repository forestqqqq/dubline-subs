<!-- dubline-subs {"title": "INTELLECT-4: How Async RL Trains an Agent on Its Own Answers", "author": "Research Daily", "files": 3, "updated": "2026-12-26"} -->
# INTELLECT-4: How Async RL Trains an Agent on Its Own Answers

<img src="3b3a4c/f7f40193/INTELLECT-4%20How%20Async%20RL%20Trains%20an%20Agent%20on%20Its%20Own%20Answers.webp" alt="封面" width="480">

| | |
|---|---|
| 原视频 | [youtube.com/watch?v=-w9UBPXcg1I](https://www.youtube.com/watch?v=-w9UBPXcg1I) |
| 发布 | 2026-12-22 |
| 时长 | 10 分 17 秒 |
| 语言 | 英语 |
| 原作者 | [Research Daily](https://www.youtube.com/@research-dailyy)（@research-dailyy，3 订阅） |

## 中文信息

**标题**：【中配】264块GPU带飞，看INTELLECT-4如何用异步RL自我进化

**原标题译文**：INTELLECT-4：Async RL 如何通过 Agent 自己的回答来对其进行训练

这期视频我们将深入剖析 INTELLECT-4 模型如何通过异步强化学习（Async RL）实现自我进化。为了让复杂的算法逻辑更具象化，我们选取了一个经典的编程逻辑错误作为切入点：即如何正确判断1900年是否为闰年（世纪年需能被400整除）。通过这个具体的案例，我们将带大家揭开智能体在自主生成答案过程中，是如何通过复杂的奖励机制不断自我迭代、修复错误并最终提升性能的。

在视频中，你将系统学习到以下核心知识点：

首先是关于监督微调（SFT）与强化学习（RL）的本质区别。很多初学者可能会混淆这两者的训练逻辑，视频将明确指出：SFT主要让模型学习预测助手Token（约占48%），而RL的优势在于它允许模型在整个运行过程中进行学习。

其次是核心算法逻辑的深度拆解。我们将详细讲解gRPO中的关键技术，包括组内比较的实现方式、优势函数（Advantage）的计算逻辑，以及如何通过从组内奖励中减去平均值，确保成功的奖励为正、失败的奖励为负。同时，视频还会展示异步训练架构的优势，即如何将采样器和训练器分离，让训练器在等待慢速Rollout完成的同时，能够继续更新已经完成的组，从而极大提升训练效率。

此外，视频还会涵盖多个关键的技术细节：
1. 重要性比例（Importance Ratio）：我们将讲解如何利用IcePop规则，在0.2到5.0之间过滤掉不匹配的采样，确保训练的稳定性。
2. 精确分数中心化（Exact Score Centering）：这是防止模型在训练过程中发散的关键，通过减去预期得分，确保即使在掩码处理下，推力依然保持平衡。
3. 路由器重放（Router Replay）：针对混合专家模型（MoE），我们将探讨如何通过固定专家选择并重放路径，来降低不匹配的KL散度。
4. 成本敏感型奖励：为了防止模型为了追求低成本而过早放弃任务，我们将展示如何通过先过滤组再计算成本惩罚的逻辑来优化模型行为。
5. 加权平均策略：在处理不同长度的任务时，如何通过先在提示词组内求平均再对各组求平均，来保证不同任务之间的权重公平。

本期视频非常适合机器学习工程师、强化学习研究者以及AI模型训练架构师观看。如果你对模型训练的底层架构感兴趣，或者正在研究如何优化大模型的推理与训练成本，这期内容将为你提供极具价值的参考。

观看本视频后，你将能够清晰理解INTELLECT-4背后的技术架构，掌握异步强化学习在智能体自我进化中的核心原理，并学会如何利用复杂的奖励机制和优化策略来提升模型的实际表现。通过视频中展示的DeepSWE在线代码评估数据，你将看到Passat1通过率从38.0%提升到56.6%的真实效果，并理解模型如何在低投入情况下通过自我进化击败初始模型的最大投入表现。

原视频：INTELLECT-4: How Async RL Trains an Agent on Its Own Answers
原作者：Research Daily
发布日期：2026-12-22
视频链接：https://www.youtube.com/watch?v=-w9UBPXcg1I

## 文件下载

| 文件 | 说明 | 页面 | 直链 |
|---|---|---|---|
| dubbed.srt | 配音版字幕（配音版时间轴） | [查看 / 下载](3b3a4c/2e18b0e7/dubbed.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/BBEVG/3b3a4c/2e18b0e7/dubbed.srt) |
| INTELLECT-4 How Async RL Trains an Agent on Its Own Answers - 中英双语字幕.srt | 双语字幕（原片时间轴） | [查看 / 下载](3b3a4c/7c2cac14/INTELLECT-4%20How%20Async%20RL%20Trains%20an%20Agent%20on%20Its%20Own%20Answers%20-%20%E4%B8%AD%E8%8B%B1%E5%8F%8C%E8%AF%AD%E5%AD%97%E5%B9%95.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/BBEVG/3b3a4c/7c2cac14/INTELLECT-4%20How%20Async%20RL%20Trains%20an%20Agent%20on%20Its%20Own%20Answers%20-%20%E4%B8%AD%E8%8B%B1%E5%8F%8C%E8%AF%AD%E5%AD%97%E5%B9%95.srt) |
| INTELLECT-4 How Async RL Trains an Agent on Its Own Answers - 英语字幕（转写）.en.srt | 原文字幕（转写）（原片时间轴） | [查看 / 下载](3b3a4c/d042bfef/INTELLECT-4%20How%20Async%20RL%20Trains%20an%20Agent%20on%20Its%20Own%20Answers%20-%20%E8%8B%B1%E8%AF%AD%E5%AD%97%E5%B9%95%EF%BC%88%E8%BD%AC%E5%86%99%EF%BC%89.en.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/BBEVG/3b3a4c/d042bfef/INTELLECT-4%20How%20Async%20RL%20Trains%20an%20Agent%20on%20Its%20Own%20Answers%20-%20%E8%8B%B1%E8%AF%AD%E5%AD%97%E5%B9%95%EF%BC%88%E8%BD%AC%E5%86%99%EF%BC%89.en.srt) |

- 点「查看 / 下载」进入文件页面，再点右上角的下载按钮（↓）保存。
- 点「直链」会在浏览器里直接打开文本，右键「另存为」即可。
- 字幕是 UTF-8 编码，各文件的适用时间轴见上表说明，请匹配对应版本视频。

## 原视频章节

| 时间 | 章节 |
|---|---|
| 00:00 | Was 1900 a leap year? |
| 00:22 | Build the training loop |
| 00:39 | What SFT learns |
| 01:09 | Which lines the model should learn |
| 01:49 | Take away the demonstration |
| 02:23 | Advantage |
| 02:54 | When do we get the comparison |
| 03:21 | 264 GPUs and the 64-step limit |
| 03:47 | Sampler and trainer disagree |
| 04:00 | The importance ratio |
| 04:36 | The IcePop rule |
| 04:51 | The cancellation we broke |
| 06:00 | Exact score centering |
| 06:10 | Finding the exact mean |
| 06:45 | Router replay |
| 07:18 | Pricing effort |
| 08:03 | Filter first |
| 08:32 | Putting it together |
| 09:00 | What it bought |
| 09:35 | The harness tax |
| 10:00 | Back to the leap year |

## 原视频简介

INTELLECT-4 is Prime Intellect's open agent trained with asynchronous reinforcement learning, where the model is updated while its own rollouts are still running. This walks the whole loop on one worked example, a leap-year bug: which tokens the model is actually trained on, why sixteen identical passes teach it nothing, why masking a token breaks a cancellation, and how exact score centering puts the mean back at zero.

---

视频内容版权归原作者所有，字幕仅供学习交流。

<!-- dubline-subs {"title": "Cosmos-Latent-Policy: Video Foundation Model is Action Policy Learner in Latent Space", "author": "AI Papers Podcast Daily", "files": 2, "updated": "2026-12-27"} -->
# Cosmos-Latent-Policy: Video Foundation Model is Action Policy Learner in Latent Space

<img src="b55c40/cb620b07/Cosmos-Latent-Policy%20Video%20Foundation%20Model%20is%20Action%20Policy%20Learner%20in%20Latent%20Space.webp" alt="封面" width="480">

| | |
|---|---|
| 原视频 | [youtube.com/watch?v=LP-ZozhnPxc](https://www.youtube.com/watch?v=LP-ZozhnPxc) |
| 发布 | 2026-12-18 |
| 时长 | 32 分 36 秒 |
| 语言 | 英语 |
| 原作者 | [AI Papers Podcast Daily](https://www.youtube.com/@AIPapersPodcastDaily)（@AIPapersPodcastDaily，54 订阅） |

## 中文信息

**标题**：【中配】训练计算量减少2.7倍，这可能是目前最高效的机器人动作模型

**原标题译文**：Cosmos-Latent-Policy：视频基础模型是潜空间中的动作策略学习器

这期视频将带你深入了解 Cosmos-Latent-Policy 研究的核心技术，这是目前机器人动作模型领域的一项重大突破。该研究的核心目标是解决现有世界动作模型（World Action Models）在实际应用中的痛点：由于现有的模型往往需要逐像素生成视频，这导致了巨大的计算资源浪费和严重的推理延迟。Cosmos-Latent-Policy 的核心创新在于它成功实现了物理理解与像素渲染的解耦。简单来说，机器人并不需要实时去“看”或“生成”复杂的视频画面，它只需要利用视频基础模型中已经内化的物理直觉（例如对重力、动量等物理规律的理解）来执行高效、低延迟的动作控制。

通过观看本期视频，你可以掌握以下核心知识点：

首先是核心架构中的潜空间网关（Latent Gateway）。视频将详细讲解如何在冻结的视觉语言推理器与视频生成器之间，插入约 100 万参数的可学习查询层。这个网关作为唯一的 API 端点，能够高效地提取运动先验。

其次是关键的训练流程。视频涵盖了从网关预训练到动作专家（Action Expert）监督训练的完整路径。在第一阶段，模型利用流匹配（Flow Matching）技术，在包含 284 万个视频片段的数据集上训练，强制网关学会将复杂的物理规律压缩到极小的参数空间中。在第二阶段，模型彻底弃用视频生成器，连接轻量级的动作专家，直接从网关获取物理规律并输出电机指令。

此外，视频还会展示令人惊叹的效率提升数据。相比于基础模型，该策略将训练计算量减少了 2.7 倍，GPU 小时数减少了 1.9 倍，更重要的是，动作块的延迟降低了 5 倍。这些数据证明了该架构在实际部署中的巨大优势。

最后，视频还会展示模型在真实世界中的鲁棒性表现。模型在处理机器人初始状态扰动（如手臂位置偏移、物体旋转）时表现出极强的稳定性。在物理 UR7E 机器人手臂上的实验中，它成功完成了推、堆叠、组装等多个任务，并在复杂的组装任务上展现了远超对比模型的成功率。

本期视频非常适合具身人工智能（Embodied AI）研究者、机器人控制算法工程师，以及关注视频基础模型及其下游应用的科研人员观看。如果你对如何将大规模预训练模型的知识迁移到具体的机器人控制任务中感兴趣，这期内容将为你提供极具价值的参考。

观看本视频前，建议观众具备基础的深度学习概念、Transformer 架构、流匹配（Flow Matching）以及基本的机器人控制逻辑等前置知识。看完本期视频后，你将能够深入理解如何通过潜空间提取物理规律来优化机器人动作控制，掌握如何构建高效的潜空间网关架构，并了解如何在减少计算开销的同时提升机器人在复杂环境下的动作执行成功率。这不仅是理论上的突破，更为高性能机器人大脑在本地边缘硬件上运行、摆脱对云端高带宽连接的依赖提供了切实可行的技术路径。

原视频：Cosmos-Latent-Policy: Video Foundation Model is Action Policy Learner in Latent Space
原作者：AI Papers Podcast Daily
发布日期：2026-12-18
视频链接：https://www.youtube.com/watch?v=LP-ZozhnPxc

## 文件下载

| 文件 | 说明 | 页面 | 直链 |
|---|---|---|---|
| Cosmos-Latent-Policy Video Foundation Model is Action Policy Learner in Latent Space - 英语字幕.en.srt | 原文字幕（转写）（原片时间轴） | [查看 / 下载](b55c40/b6e413b1/Cosmos-Latent-Policy%20Video%20Foundation%20Model%20is%20Action%20Policy%20Learner%20in%20Latent%20Space%20-%20%E8%8B%B1%E8%AF%AD%E5%AD%97%E5%B9%95.en.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/Y9FM8/b55c40/b6e413b1/Cosmos-Latent-Policy%20Video%20Foundation%20Model%20is%20Action%20Policy%20Learner%20in%20Latent%20Space%20-%20%E8%8B%B1%E8%AF%AD%E5%AD%97%E5%B9%95.en.srt) |
| dubbed.srt | 配音版字幕（配音版时间轴） | [查看 / 下载](b55c40/b7d19dc5/dubbed.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/Y9FM8/b55c40/b7d19dc5/dubbed.srt) |

- 点「查看 / 下载」进入文件页面，再点右上角的下载按钮（↓）保存。
- 点「直链」会在浏览器里直接打开文本，右键「另存为」即可。
- 字幕是 UTF-8 编码，各文件的适用时间轴见上表说明，请匹配对应版本视频。

## 原视频简介

Most robot policies built on video world models pay twice: they train a giant video generator, then wait on it every time the robot moves. This preprint argues you can skip the video entirely and keep the benefit. If it holds, the physics a video model learns from watching the world could steer robots without the compute bill.

---

视频内容版权归原作者所有，字幕仅供学习交流。

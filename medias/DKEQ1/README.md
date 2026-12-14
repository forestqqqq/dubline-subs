<!-- dubline-subs {"title": "Beyond Zero-Skipping: Redundancy-Aware Architectures and Systems for Efficient AI Inference", "author": "UCFCompArch", "files": 2, "updated": "2026-12-14"} -->
# Beyond Zero-Skipping: Redundancy-Aware Architectures and Systems for Efficient AI Inference

<img src="8fd343/a67c9d91/Beyond%20Zero-Skipping%20Redundancy-Aware%20Architectures%20and%20Systems%20for%20Efficient%20AI%20Inference.webp" alt="封面" width="480">

| | |
|---|---|
| 原视频 | [youtube.com/watch?v=WF69XRIqSpU](https://www.youtube.com/watch?v=WF69XRIqSpU) |
| 发布 | 2026-10-16 |
| 时长 | 58 分 49 秒 |
| 语言 | 英语 |
| 原作者 | [UCFCompArch](https://www.youtube.com/@UCFCompArch)（@UCFCompArch，110 订阅） |

## 中文信息

**标题**：【中配】58分钟带你透视AI推理优化：超越简单的跳过零值

**原标题译文**：超越零跳过：面向高效 AI 推理的冗余感知架构与系统

这期视频将带你深入探索 AI 推理优化的前沿领域，核心目标是探讨如何超越传统的跳过零值策略，通过识别并利用模型中的计算冗余，以及在系统层面优化扩散式大语言模型（LLM）的调度机制，从而显著提升推理系统的吞吐量并降低延迟。随着模型规模不断扩大，简单的稀疏化技术已不足以应对复杂的计算瓶颈，我们需要从更深层次的乘积稀疏性、视觉语义冗余以及动态调度策略入手，来挖掘硬件和算法的极致性能。

通过本期视频的学习，你将掌握以下核心知识点：

首先是关于 Pro 稀疏性（乘积稀疏性）的深度解析。与单纯跳过零值不同，Pro 稀疏性的核心在于通过重用已经计算出的结果来减少重复工作。视频将详细讲解如何从位稀疏性扩展到乘积稀疏性，理解这种机制如何有效降低计算开销。

其次是针对不同模型架构的特定优化方案。视频将介绍 Prosperity 架构，该架构专门针对脉冲神经网络（SNN），利用 TCAM 寻找匹配项，并结合 pop count 排序确定执行顺序，通过检测器、修剪器、分发器和处理器模块的协同工作来实现显著的计算节省。同时，针对视觉语言模型（VLM），视频将展示 Focus 架构，通过语义浓缩器筛选重要的视觉标记，并利用相似性浓缩器在硬件适配粒度上压缩局部冗余。此外，还会探讨提前压缩策略，即如何将压缩步骤提前到前一个 GEM 的输出端，在减少计算量的同时降低层间的数据移动流量。

在系统级优化方面，视频将重点讲解块扩散（Block Diffusion, BD）的概念。该技术通过在每个请求内部增加并行性，实现一次前向传播预测多个位置，并提交符合置信度阈值的 token。为了平衡 Token 利用率与 GPU 利用率，视频将深入剖析分块解码（Chunked Decoding）和弹性调度（Elastic Scheduling）方案。你将了解到如何将执行窗口与训练块大小分离，通过流式生成和滑动窗口控制每步处理的工作量，并学习 Optimus 系统如何根据预测的 token 利用率和执行时间，动态选择最佳的块大小，在延迟目标和吞吐量之间寻找帕累托最优解。

本视频非常适合计算机架构研究者、AI 推理系统工程师以及深度学习框架开发者观看。为了更好地理解视频内容，建议观众具备一定的神经网络基础、GPU 推理原理、脉冲神经网络（SNN）概念以及基础的计算机体系结构知识。

看完这期视频后，你将能够透视 AI 推理中复杂的冗余识别机制，理解从 Prosperity 到 Focus 架构的底层逻辑，掌握块扩散与弹性调度的核心原理。你将具备从算法层面的稀疏化策略到系统层面的动态调度全方位视角，能够理解如何在真实 GPU 环境下通过 Optimus 系统等技术手段，实现在 50 毫秒延迟目标下，将服务能力提升至自回归基准的两倍以上。这不仅是技术的堆砌，更是对推理系统吞吐量与延迟权衡的深度思考。

原视频：Beyond Zero-Skipping: Redundancy-Aware Architectures and Systems for Efficient AI Inference
原作者：UCFCompArch
发布日期：2026-10-16
视频链接：https://www.youtube.com/watch?v=WF69XRIqSpU

## 文件下载

| 文件 | 说明 | 页面 | 直链 |
|---|---|---|---|
| dubbed.srt | 配音版字幕（配音版时间轴） | [查看 / 下载](8fd343/0e3d11a2/dubbed.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/DKEQ1/8fd343/0e3d11a2/dubbed.srt) |
| Beyond Zero-Skipping Redundancy-Aware Architectures and Systems for Efficient AI Inference - 英语字幕.en.srt | 原文字幕（转写）（原片时间轴） | [查看 / 下载](8fd343/a06cd167/Beyond%20Zero-Skipping%20Redundancy-Aware%20Architectures%20and%20Systems%20for%20Efficient%20AI%20Inference%20-%20%E8%8B%B1%E8%AF%AD%E5%AD%97%E5%B9%95.en.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/DKEQ1/8fd343/a06cd167/Beyond%20Zero-Skipping%20Redundancy-Aware%20Architectures%20and%20Systems%20for%20Efficient%20AI%20Inference%20-%20%E8%8B%B1%E8%AF%AD%E5%AD%97%E5%B9%95.en.srt) |

- 点「查看 / 下载」进入文件页面，再点右上角的下载按钮（↓）保存。
- 点「直链」会在浏览器里直接打开文本，右键「另存为」即可。
- 字幕是 UTF-8 编码，各文件的适用时间轴见上表说明，请匹配对应版本视频。

## 原视频简介

Abstract
The growing computational demands of AI raise a fundamental question: how much of the work performed during inference is actually necessary? Sparsity offers one answer by skipping zero-valued computations, yet many opportunities to avoid redundant work remain hidden in how models process information and how inference is executed. This talk explores these opportunities, beginning with fine-grained computational redundancy in the binary operations of spiking neural networks. It then moves beyond binary computation to examine structured redundancy in the richer, multi-bit representations of vision-language models, highlighting architectural approaches that translate these opportunities into lower inference latency. Finally, it considers how redundancy interacts with diffusion languag…

---

视频内容版权归原作者所有，字幕仅供学习交流。

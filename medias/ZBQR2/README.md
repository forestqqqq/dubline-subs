<!-- dubline-subs {"title": "How to Build a GPT from Scratch", "author": "Green Code Codes", "files": 3, "updated": "2026-12-17"} -->
# How to Build a GPT from Scratch

<img src="2b237e/808d4378/How%20to%20Build%20a%20GPT%20from%20Scratch.webp" alt="封面" width="480">

| | |
|---|---|
| 原视频 | [youtube.com/watch?v=3LWHYlmyqZ0](https://www.youtube.com/watch?v=3LWHYlmyqZ0) |
| 发布 | 2026-10-16 |
| 时长 | 1 小时 11 分 9 秒 |
| 语言 | 英语 |
| 原作者 | [Green Code Codes](https://www.youtube.com/@GreenCodeCodes)（@GreenCodeCodes，602 订阅） |

## 中文信息

**标题**：【中配】仅用 NumPy 手搓一个 GPT，硬核拆解 Transformer 底层数学

**原标题译文**：如何从零开始构建一个 GPT

这期视频将带你跳出 PyTorch 等高层深度学习框架的黑盒，仅利用基础的 NumPy 库，从零开始手把手教学如何构建 GPT 模型的核心架构。我们的目标是彻底拆解 Transformer 的底层数学原理，让你从最基础的矩阵运算出发，理解大模型是如何一步步构建出来的。通过这种纯粹的底层实现方式，你可以清晰地看到每一个数学公式是如何转化为代码逻辑的，从而建立起对模型内部运作机制的深刻直观认知。

在这一系列的教学中，你将学到以下具体的知识点：

首先是基础组件的构建，包括嵌入层如何将文字转换为高维向量，以及相似概念在嵌入空间中是如何聚集的。接着我们将深入探讨数值稳定性处理，学习在计算 Softmax 函数时如何通过减去最大 logit 值来防止指数运算溢出。同时，视频还会详细推导交叉熵损失函数，并展示如何将其优化为基于 logits 的高效计算方式。

核心的注意力机制是本视频的重头戏。我们将深入剖析自注意力机制中查询、键、值矩阵的定义，学习如何利用点积计算相似度得分。为了确保模型符合预测逻辑，我们将学习如何通过掩码操作实现因果注意力，从而屏蔽掉未来的信息。此外，为了提升工程效率，视频还会演示如何利用矩阵乘法、重塑和转置操作，实现多头注意力的一次性并行计算。

最后，我们将涵盖模型训练中至关重要的稳定性与结构设计。包括层归一化的原理及其引入可训练增益和偏置的逻辑，以及作为计算阶段的前馈网络结构设计。最后，我们将把所有组件整合在一起，通过残差连接结构解决深层网络中的梯度消失问题，最终构建出一个完整的 GPT 类模型。

本视频非常适合有 Python 基础，并且想要跳出框架限制、深入探索大模型底层数学本质和矩阵运算细节的开发者观看。无论你是想夯实自己的 AI 基础，还是在工程实践中感到困惑于 Transformer 的内部细节，这期视频都能为你提供最硬核的拆解。

看完这期视频后，你将能够独立用 NumPy 实现 GPT 的核心组件，从底层逻辑上理解每一个算子背后的数学含义。你将不再仅仅是调用现成的 API，而是能够从矩阵变换的角度去思考模型架构，掌握从嵌入层到多头注意力再到残差连接的完整链路，从而建立起对大模型底层原理的深度掌控力。

章节
0:00 介绍
1:08 什么是 GPT？
3:05 GPT 架构概览
3:54 嵌入层
9:34 Softmax
14:05 数值稳定性（Softmax）
16:53 交叉熵损失函数
20:39 稳定的交叉熵
24:18 注意力机制背景
27:33 自注意力（单个嵌入）
32:54 自注意力（所有嵌入）
38:38 带可训练权重的注意力
46:34 因果注意力
49:28 多头注意力
56:00 GPT 代码中的多头注意力
58:18 层归一化
1:01:58 前馈网络
1:04:46 Transformer 块
1:06:07 残差连接
1:09:08 完整的 GPT 类
1:09:49 结语与筹款

原视频：How to Build a GPT from Scratch
原作者：Green Code Codes
发布日期：2026-10-16
视频链接：https://www.youtube.com/watch?v=3LWHYlmyqZ0

## 文件下载

| 文件 | 说明 | 页面 | 直链 |
|---|---|---|---|
| How to Build a GPT from Scratch - 英语字幕（转写）.en.srt | 原文字幕（转写）（原片时间轴） | [查看 / 下载](437692/0a80d67f/How%20to%20Build%20a%20GPT%20from%20Scratch%20-%20%E8%8B%B1%E8%AF%AD%E5%AD%97%E5%B9%95%EF%BC%88%E8%BD%AC%E5%86%99%EF%BC%89.en.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/ZBQR2/437692/0a80d67f/How%20to%20Build%20a%20GPT%20from%20Scratch%20-%20%E8%8B%B1%E8%AF%AD%E5%AD%97%E5%B9%95%EF%BC%88%E8%BD%AC%E5%86%99%EF%BC%89.en.srt) |
| How to Build a GPT from Scratch - 中英双语字幕.srt | 双语字幕（原片时间轴） | [查看 / 下载](437692/27eb6906/How%20to%20Build%20a%20GPT%20from%20Scratch%20-%20%E4%B8%AD%E8%8B%B1%E5%8F%8C%E8%AF%AD%E5%AD%97%E5%B9%95.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/ZBQR2/437692/27eb6906/How%20to%20Build%20a%20GPT%20from%20Scratch%20-%20%E4%B8%AD%E8%8B%B1%E5%8F%8C%E8%AF%AD%E5%AD%97%E5%B9%95.srt) |
| dubbed.srt | 配音版字幕（配音版时间轴） | [查看 / 下载](437692/32d33ef0/dubbed.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/ZBQR2/437692/32d33ef0/dubbed.srt) |

- 点「查看 / 下载」进入文件页面，再点右上角的下载按钮（↓）保存。
- 点「直链」会在浏览器里直接打开文本，右键「另存为」即可。
- 字幕是 UTF-8 编码，各文件的适用时间轴见上表说明，请匹配对应版本视频。

## 原视频章节

| 时间 | 章节 |
|---|---|
| 0:00 | Intro |
| 1:08 | What is a GPT? |
| 3:05 | GPT architecture overview |
| 3:54 | Embedding layer |
| 9:34 | Softmax |
| 14:05 | Numerical stability (softmax) |
| 16:53 | Cross-entropy loss |
| 20:39 | Stable cross-entropy |
| 24:18 | Attention background |
| 27:33 | Self-attention (single embedding) |
| 32:54 | Self-attention (all embeddings) |
| 38:38 | Attention with Trainable weights |
| 46:34 | Causal attention |
| 49:28 | Multi-head attention |
| 56:00 | Multi-head attention in the GPT code |
| 58:18 | Layer normalization |
| 1:01:58 | Feed-forward network |
| 1:04:46 | Transformer block |
| 1:06:07 | Residual connections |
| 1:09:08 | Full GPT class |
| 1:09:49 | Outro & fundraiser |

## 原视频简介

Donate: https://gofund.me/31fe001f5 💚

---

视频内容版权归原作者所有，字幕仅供学习交流。

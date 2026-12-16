<!-- dubline-subs {"title": "Speed Always Wins: How the Fastest LLMs Are Built (FlashAttention, Mamba, MoE, Diffusion LLMs)", "author": "Dnyanesh Walwadkar", "files": 3, "updated": "2026-12-15"} -->
# Speed Always Wins: How the Fastest LLMs Are Built (FlashAttention, Mamba, MoE, Diffusion LLMs)

<img src="2101b3/ee5a1579/Speed%20Always%20Wins%20How%20the%20Fastest%20LLMs%20Are%20Built%20%28FlashAttention%2C%20Mamba%2C%20MoE%2C%20Diffusion%20LLMs%29.webp" alt="封面" width="480">

| | |
|---|---|
| 原视频 | [youtube.com/watch?v=Voonz_zlBdY](https://www.youtube.com/watch?v=Voonz_zlBdY) |
| 发布 | 2026-10-28 |
| 时长 | 27 分 39 秒 |
| 语言 | 英语 |
| 原作者 | [Dnyanesh Walwadkar](https://www.youtube.com/@dnyanesh)（@dnyanesh，122 订阅） |

## 中文信息

**标题**：【中配】综述440篇论文，揭秘最快大模型背后的架构奥秘

**原标题译文**：速度永远是核心：最快的 LLM 是如何构建的 (FlashAttention, Mamba, MoE, Diffusion LLMs)

这期视频将带你深入探索大语言模型（LLM）推理加速的核心奥秘。通过系统综述上海人工智能实验室等机构研究的440余篇核心论文，我们将揭开当前最快大模型背后的架构真相。视频的核心主旨是解析模型如何通过线性注意力、状态空间模型（SSM）、FlashAttention、混合专家模型（MoE）以及扩散模型等多种前沿技术手段，突破标准注意力机制带来的平方级计算复杂度以及KV Cache带来的内存瓶颈，从而实现极高的推理速度。

在观看过程中，你将获得以下具体的知识点：
首先是关于标准注意力机制的局限性分析，包括其复杂度随文本长度呈平方级增长（n^2）的原理，以及这如何导致长文本处理成本高昂和首字生成缓慢的问题。
其次是线性序列建模的技术路径，涵盖线性注意力通过移除Softmax将复杂度降至线性的原理，并结合门控机制和Delta规则处理记忆冲突，同时深入讲解Mamba、Mamba-2、S4、DeltaNet等状态空间模型如何用固定内存取代传统注意力机制。
第三是硬件与架构层面的核心优化，包括FlashAttention系列算法如何通过在SRAM中流式处理块数据来解决GPU内存墙问题，以及MQA（多查询注意力）、GQA（分组查询注意力）和MLA（多头潜在注意力）等KV Cache压缩技术的具体实现。
第四是混合专家模型（MoE）的深度解析，包括路由策略、负载均衡、细粒度专家配合共享专家及零专家的架构设计，以及DeepSeek-V3等模型中的应用。
最后是前沿的混合模型与扩散语言模型，包括Jamba、Hymba等在不同层或不同头之间交替使用注意力层与线性层的混合架构，以及扩散语言模型不同于自回归模型、不使用因果掩码且能并行预测多个token的原理。

本视频非常适合AI研究人员、机器学习工程师、模型架构师，以及对大模型推理加速、模型架构设计或AI前沿技术感兴趣的开发者观看。如果你希望深入了解模型底层逻辑，而非仅仅停留在应用层，这期视频将为你提供极具价值的参考。

看完本期视频后，你将能够清晰地梳理出当前大模型架构演进的技术路线图，理解不同模型架构在计算效率与性能之间的权衡。你将掌握从线性化转换到硬件加速、从KV Cache压缩到MoE路由的核心技术逻辑，能够基于这些知识点去分析不同模型的优劣，并为自己的模型优化工作或相关学术研究提供扎实的理论支撑和技术视野。

章节
0:00 开场白
1:11 为什么注意力机制昂贵（平方级成本和KV Cache）
2:59 高效架构地图
4:20 线性注意力
6:14 遗忘、门控与Delta规则
7:58 线性RNN与状态空间模型（S4, Mamba, Mamba-2）
9:54 测试时训练与统一视角
11:48 线性化：转换Transformer
12:55 在GPU上加速循环计算
14:16 稀疏注意力（静态、动态、NSA、MoBA）
16:27 FlashAttention 1, 2 和 3
18:43 缩小KV Cache（MQA, GQA, MLA）
20:11 混合专家模型：路由与负载均衡
21:43 专家架构与稠密到MoE的转换
23:03 混合架构（Jamba, MiniMax-01, Hymba）
24:28 扩散语言模型（LLaDA）
26:06 超越文本与未来趋势
27:28 订阅

原视频：Speed Always Wins: How the Fastest LLMs Are Built (FlashAttention, Mamba, MoE, Diffusion LLMs)
原作者：Dnyanesh Walwadkar
发布日期：2026-10-28
视频链接：https://www.youtube.com/watch?v=Voonz_zlBdY

## 文件下载

| 文件 | 说明 | 页面 | 直链 |
|---|---|---|---|
| dubbed.srt | 配音版字幕（配音版时间轴） | [查看 / 下载](202484/3abff7ab/dubbed.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/3Y0D1/202484/3abff7ab/dubbed.srt) |
| Speed Always Wins How the Fastest LLMs Are Built (FlashAttention, Mamba, MoE, Diffusion LLMs) - 英语字幕（转写）.en.srt | 原文字幕（转写）（原片时间轴） | [查看 / 下载](202484/e36bec9e/Speed%20Always%20Wins%20How%20the%20Fastest%20LLMs%20Are%20Built%20%28FlashAttention%2C%20Mamba%2C%20MoE%2C%20Diffusion%20LLMs%29%20-%20%E8%8B%B1%E8%AF%AD%E5%AD%97%E5%B9%95%EF%BC%88%E8%BD%AC%E5%86%99%EF%BC%89.en.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/3Y0D1/202484/e36bec9e/Speed%20Always%20Wins%20How%20the%20Fastest%20LLMs%20Are%20Built%20%28FlashAttention%2C%20Mamba%2C%20MoE%2C%20Diffusion%20LLMs%29%20-%20%E8%8B%B1%E8%AF%AD%E5%AD%97%E5%B9%95%EF%BC%88%E8%BD%AC%E5%86%99%EF%BC%89.en.srt) |
| Speed Always Wins How the Fastest LLMs Are Built (FlashAttention, Mamba, MoE, Diffusion LLMs) - 中英双语字幕.srt | 双语字幕（原片时间轴） | [查看 / 下载](202484/f92c913e/Speed%20Always%20Wins%20How%20the%20Fastest%20LLMs%20Are%20Built%20%28FlashAttention%2C%20Mamba%2C%20MoE%2C%20Diffusion%20LLMs%29%20-%20%E4%B8%AD%E8%8B%B1%E5%8F%8C%E8%AF%AD%E5%AD%97%E5%B9%95.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/3Y0D1/202484/f92c913e/Speed%20Always%20Wins%20How%20the%20Fastest%20LLMs%20Are%20Built%20%28FlashAttention%2C%20Mamba%2C%20MoE%2C%20Diffusion%20LLMs%29%20-%20%E4%B8%AD%E8%8B%B1%E5%8F%8C%E8%AF%AD%E5%AD%97%E5%B9%95.srt) |

- 点「查看 / 下载」进入文件页面，再点右上角的下载按钮（↓）保存。
- 点「直链」会在浏览器里直接打开文本，右键「另存为」即可。
- 字幕是 UTF-8 编码，各文件的适用时间轴见上表说明，请匹配对应版本视频。

## 原视频章节

| 时间 | 章节 |
|---|---|
| 0:00 | Cold open |
| 1:11 | Why attention is expensive (quadratic cost and the KV cache) |
| 2:59 | The map of efficient architectures |
| 4:20 | Linear attention |
| 6:14 | Forgetting, gating and the delta rule |
| 7:58 | Linear RNNs and state space models (S4, Mamba, Mamba-2) |
| 9:54 | Test-time training and the unified view |
| 11:48 | Linearization: converting Transformers |
| 12:55 | Making recurrences fast on GPUs |
| 14:16 | Sparse attention (static, dynamic, NSA, MoBA) |
| 16:27 | FlashAttention 1, 2 and 3 |
| 18:43 | Shrinking the KV cache (MQA, GQA, MLA) |
| 20:11 | Mixture of Experts: routing and load balancing |
| 21:43 | Expert architectures and dense-to-MoE conversion |
| 23:03 | Hybrid architectures (Jamba, MiniMax-01, Hymba) |
| 24:28 | Diffusion language models (LLaDA) |
| 26:06 | Beyond text and what comes next |
| 27:28 | Subscribe |

## 原视频简介

Why do today's fastest language models look so different under the hood? Standard attention costs grow with the square of the context length, and the KV cache eats GPU memory. "Speed Always Wins", a survey of more than 440 papers from Shanghai AI Lab and partners, maps every major route around that wall. In this video, Dnyanesh Walwadkar (Applied AI Scientist II, Oxford, UK) walks through the whole map, from the maths to the hardware, with the paper's figures rebuilt and animated.

---

视频内容版权归原作者所有，字幕仅供学习交流。

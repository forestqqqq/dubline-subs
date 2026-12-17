<!-- dubline-subs {"title": "NCM Is this the End of LLMs?", "author": "Kai", "files": 3, "updated": "2026-12-16"} -->
# NCM Is this the End of LLMs?

<img src="a0a509/eca899b8/NCM%20Is%20this%20the%20End%20of%20LLMs.webp" alt="封面" width="480">

| | |
|---|---|
| 原视频 | [youtube.com/watch?v=vLqswKyHS64](https://www.youtube.com/watch?v=vLqswKyHS64) |
| 发布 | 2026-10-19 |
| 时长 | 27 分 1 秒 |
| 语言 | 英语 |
| 原作者 | [Kai](https://www.youtube.com/@kaiexplainsYT)（@kaiexplainsYT，约 9 万订阅） |

## 中文信息

**标题**：【中配】31倍生成速度：斯坦福NCM如何打破LLM内存带宽瓶颈

**原标题译文**：NCM 是 LLM 的终结吗？

这期视频将带大家深入探讨斯坦福大学与 Together AI 提出的前沿技术——NCM（Next-Concept Modeling）。我们将重点剖析这项技术是如何通过全新的层级化生成逻辑，彻底打破传统大语言模型在单流推理过程中长期存在的内存带宽瓶颈。通过对 NCM 技术原理、对比实验以及硬件影响的全面解析，视频旨在揭示除了逐词生成之外，模型推理速度演进的另一种可能路径。

在视频中，你将学到以下核心知识点：
首先是关于传统 LLM 推理架构的痛点分析。我们将解释为什么目前的模型在生成每一个 Token 时，都需要读取一次全量的模型权重，导致推理速度往往受限于内存带宽而非计算能力。
其次是 NCM 的核心技术机制。视频将详细介绍 NCM 如何利用多尺度残差 VQ-VAE 技术，将文本压缩为金字塔层级的代码。模型不再是按照从左到右的顺序逐词输出，而是遵循先勾勒轮廓、后填充细节的生成逻辑。
接着是关于内存带宽优化的量化对比。我们将展示 NCM 如何通过减少权重读取次数（例如从 1024 次大幅降至 32 次），使生成过程更接近并行化的预填充模式。这种从带宽压力向算力压力的转化，对于消费级 GPU 用户具有巨大的意义。
此外，视频还会对比 NCM 在不同任务上的表现差异。例如，它在数独等逻辑推理任务上表现优异，但在德语到英语等高精度翻译任务中，仍需配合最小基础风险解码技术才能与传统模型持平。
最后，我们还会客观讨论 NCM 目前存在的局限性，包括其目前支持的最大参数规模（7.25 亿）、输出框固定的工程缺陷，以及 DiffusionGemma 等替代方案的现状。

本期视频非常适合对大模型推理架构、内存带宽瓶颈感兴趣的 AI 研究者或开发者观看。同时，如果你是关注本地 AI 推理优化、寻找突破逐词生成速度限制方案的硬件爱好者，或者想要深入了解 VQ-VAE、扩散模型以及 Transformer 架构原理的深度学习从业者，这期内容将为你提供极具价值的视角。

看完本期视频后，你将能够清晰理解为什么模型变强会导致推理变慢的架构税问题，并掌握 NCM 如何作为一种突破该限制的技术路径。你将能够分辨 NCM 在单流推理场景下的核心优势，并理解为什么这项技术对个人本地用户比对大规模数据中心更有意义。通过学习这些知识，你将能够更全面地评估当前模型推理技术的演进趋势，并对未来 AI 推理速度的突破点有更深刻的认知。

章节
0:00 为什么 AI 写作如此缓慢
0:52 31 倍快？那篇被 50 万人阅读的论文
2:00 一个 Token，一次全量权重读取
4:13 1% 对比 86%：数独测试结果
5:55 NCM 工作原理：先勾勒轮廓，后填充细节
9:20 NCM 对比扩散语言模型
11:40 31 倍速度到底衡量了什么
13:49 翻译任务：逐词生成依然胜出
15:49 计算你的 GPU 权重读取次数
18:41 为什么数据中心不需要这项技术
20:39 5 个字节：是什么让 NCM 还没到你的机器上
23:11 DiffusionGemma：今晚就能运行的模型
25:12 结论：买带宽，读算力线

原视频：NCM Is this the End of LLMs?
原作者：Kai
发布日期：2026-10-19
视频链接：https://www.youtube.com/watch?v=vLqswKyHS64

## 文件下载

| 文件 | 说明 | 页面 | 直链 |
|---|---|---|---|
| NCM Is this the End of LLMs - 英语字幕（转写）.en.srt | 原文字幕（转写）（原片时间轴） | [查看 / 下载](971b42/5dcaeffd/NCM%20Is%20this%20the%20End%20of%20LLMs%20-%20%E8%8B%B1%E8%AF%AD%E5%AD%97%E5%B9%95%EF%BC%88%E8%BD%AC%E5%86%99%EF%BC%89.en.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/H7CCD/971b42/5dcaeffd/NCM%20Is%20this%20the%20End%20of%20LLMs%20-%20%E8%8B%B1%E8%AF%AD%E5%AD%97%E5%B9%95%EF%BC%88%E8%BD%AC%E5%86%99%EF%BC%89.en.srt) |
| NCM Is this the End of LLMs - 中英双语字幕.srt | 双语字幕（原片时间轴） | [查看 / 下载](971b42/a3a2577d/NCM%20Is%20this%20the%20End%20of%20LLMs%20-%20%E4%B8%AD%E8%8B%B1%E5%8F%8C%E8%AF%AD%E5%AD%97%E5%B9%95.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/H7CCD/971b42/a3a2577d/NCM%20Is%20this%20the%20End%20of%20LLMs%20-%20%E4%B8%AD%E8%8B%B1%E5%8F%8C%E8%AF%AD%E5%AD%97%E5%B9%95.srt) |
| dubbed.srt | 配音版字幕（配音版时间轴） | [查看 / 下载](971b42/c96bc7a9/dubbed.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/H7CCD/971b42/c96bc7a9/dubbed.srt) |

- 点「查看 / 下载」进入文件页面，再点右上角的下载按钮（↓）保存。
- 点「直链」会在浏览器里直接打开文本，右键「另存为」即可。
- 字幕是 UTF-8 编码，各文件的适用时间轴见上表说明，请匹配对应版本视频。

## 原视频章节

| 时间 | 章节 |
|---|---|
| 0:00 | The 2 AM cursor: why AI writes so slowly |
| 0:52 | 31x faster? The post half a million people read |
| 2:00 | One token, one full weight read |
| 4:13 | 1% vs 86%: the Sudoku table |
| 5:55 | How NCM works: sketch first, words last |
| 9:20 | NCM vs diffusion language models |
| 11:40 | What the 31x actually measures |
| 13:49 | Translation: word by word still wins |
| 15:49 | Count the weight reads on your GPU |
| 18:41 | Why the data center doesn't need this |
| 20:39 | Five bytes: what keeps NCM off your machine |
| 23:11 | DiffusionGemma: what you can run tonight |
| 25:12 | Verdict: buy bandwidth today, read the compute line |

## 原视频简介

Is Stanford's Next-Concept Modeling (NCM) the end of LLMs? It writes text 31x faster, but against which model, and does any of it reach your GPU?

---

视频内容版权归原作者所有，字幕仅供学习交流。

<!-- dubline-subs {"title": "INTELLECT-4: architettura, benchmark, costi e limiti", "author": "Nebula", "files": 3, "updated": "2026-12-27"} -->
# INTELLECT-4: architettura, benchmark, costi e limiti

<img src="3c8e83/d2e094c0/INTELLECT-4%20architettura%2C%20benchmark%2C%20costi%20e%20limiti.webp" alt="封面" width="480">

| | |
|---|---|
| 原视频 | [youtube.com/watch?v=w9WxHIH-X4s](https://www.youtube.com/watch?v=w9WxHIH-X4s) |
| 发布 | 2026-12-21 |
| 时长 | 14 分 27 秒 |
| 语言 | 意大利语 |
| 原作者 | [Nebula](https://www.youtube.com/@Nebula-IT)（@Nebula-IT，1330 订阅） |

## 中文信息

**标题**：【中配】284B参数模型竟然这么省钱？INTELLECT-4 MoE架构全解析

**原标题译文**：INTELLECT-4：架构、基准测试、成本与限制

这期视频将带你深度解析由 Prime Intellect 开发的开源权重模型 INTELLECT-4。我们将重点探讨该模型如何利用 MoE 架构实现极高的运行效率与低廉的成本，并深入剖析它在处理长程 Agent 任务时的核心优势，以及在编程能力上的局限性。通过本期内容，你将全方位了解这款模型的技术底座与实际应用中的权衡。

在视频中，你将学到以下核心知识点：
首先是 MoE（Mixture of Experts）架构的运作原理。你会了解到模型如何通过仅激活 13B 参数来实现 284B 总参数的高效能，从而达到外科手术般的精准与低能耗。
其次是 RLM（Recursive Language Model）与持久内核机制。我们将讲解模型如何在隔离的持久内核中，通过不断编写、测试并修正 Python 代码来执行复杂的长期任务，并确保内存和变量在整个会话中保持活跃。
接着是自动上下文压缩技术。模型能够自动提取旧数据并总结为简短文本，从而释放内存空间，支持连续 100 万 token 的超长上下文处理。
此外，视频还会揭示套件效应（Harness Effect），解释为什么模型的实际表现高度依赖于与其匹配的软件支持环境，而非仅仅取决于模型权重本身。
最后，我们还会对比 INTELLECT-4 在 OpenRouter 上的极低推理成本，并讨论用户在追求极低运营成本时，需要面对的数据隐私权衡。

本视频非常适合 AI 工程师、企业架构师，以及对开源大模型（Open Weight）感兴趣的技术人员观看。如果你具备基础的 LLM 概念、了解 MoE 架构原理，并拥有基本的 Python 编程基础和 GPU 服务器部署常识，那么本期内容将为你提供极具价值的技术参考。

看完本期视频后，你将能够清晰理解 INTELLECT-4 的架构逻辑，掌握其在长程任务中的技术实现路径。你将能够评估该模型在不同基准测试中的表现，理解其在文档分析与编程精度上的权衡，并能够根据成本、性能与隐私需求，做出更科学的模型选型决策。

章节
00:00 284B参数的假象与MoE架构
00:49 什么是INTELLECT-4：开源权重与MIT许可证
01:28 递归语言模型RLM与持久内核
02:07 基于DeepSeek-V4-Flash的后训练
02:53 数据流量的公路类比
03:38 284B总参数对比13B激活参数的能效
04:26 内核原生工具：ipython与wait
05:06 上下文窗口与自动内存压缩
05:50 训练数据：1M token、9.5天与456块B200
06:32 OpenRouter上的API成本与可持续性
07:14 本地部署要求：296GB存储与高端显卡阵列
08:00 模型对决：基准测试对比
08:48 Apex Agents 1.1：文档分析领域的领先
09:27 DeepSWE 1.1：编程能力的显著落败
10:11 每个成功片段的理论推理成本
10:53 套件效应与Terminal Bench 2.1结果
12:15 免费方案的局限性与隐私权衡
12:59 官方对比中缺失的DeepSeek-V4.1
13:39 最终结论：三个核心要点

原视频：INTELLECT-4: architettura, benchmark, costi e limiti
原作者：Nebula
发布日期：2026-12-21
视频链接：https://www.youtube.com/watch?v=w9WxHIH-X4s

## 文件下载

| 文件 | 说明 | 页面 | 直链 |
|---|---|---|---|
| INTELLECT-4 architettura, benchmark, costi e limiti - 意大利语字幕（转写）.it.srt | 原文字幕（转写）（原片时间轴） | [查看 / 下载](188f62/186e13c4/INTELLECT-4%20architettura%2C%20benchmark%2C%20costi%20e%20limiti%20-%20%E6%84%8F%E5%A4%A7%E5%88%A9%E8%AF%AD%E5%AD%97%E5%B9%95%EF%BC%88%E8%BD%AC%E5%86%99%EF%BC%89.it.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/F1QWG/188f62/186e13c4/INTELLECT-4%20architettura%2C%20benchmark%2C%20costi%20e%20limiti%20-%20%E6%84%8F%E5%A4%A7%E5%88%A9%E8%AF%AD%E5%AD%97%E5%B9%95%EF%BC%88%E8%BD%AC%E5%86%99%EF%BC%89.it.srt) |
| dubbed.srt | 配音版字幕（配音版时间轴） | [查看 / 下载](188f62/1e6fb2ff/dubbed.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/F1QWG/188f62/1e6fb2ff/dubbed.srt) |
| INTELLECT-4 architettura, benchmark, costi e limiti - 中意双语字幕.srt | 双语字幕（原片时间轴） | [查看 / 下载](188f62/afb14a99/INTELLECT-4%20architettura%2C%20benchmark%2C%20costi%20e%20limiti%20-%20%E4%B8%AD%E6%84%8F%E5%8F%8C%E8%AF%AD%E5%AD%97%E5%B9%95.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/F1QWG/188f62/afb14a99/INTELLECT-4%20architettura%2C%20benchmark%2C%20costi%20e%20limiti%20-%20%E4%B8%AD%E6%84%8F%E5%8F%8C%E8%AF%AD%E5%AD%97%E5%B9%95.srt) |

- 点「查看 / 下载」进入文件页面，再点右上角的下载按钮（↓）保存。
- 点「直链」会在浏览器里直接打开文本，右键「另存为」即可。
- 字幕是 UTF-8 编码，各文件的适用时间轴见上表说明，请匹配对应版本视频。

## 原视频章节

| 时间 | 章节 |
|---|---|
| 00:00 | Il falso mito dei 284 miliardi di parametri e architettura MoE |
| 00:49 | Cos'è INTELLECT-4: open weight, Prime Intellect e licenza MIT |
| 01:28 | Recursive Language Model (RLM) e kernel Python persistente |
| 02:07 | Post-addestramento su DeepSeek-V4-Flash e Model Factory |
| 02:53 | Il traffico dei dati: l'analogia delle corsie autostradali |
| 03:38 | 284B parametri totali vs 13B attivi e risparmio energetico |
| 04:26 | Strumenti nativi nel kernel: ipython e wait |
| 05:06 | Finestra di contesto e compressione automatica della memoria |
| 05:50 | I numeri dell'addestramento: 1M token, 9,5 giorni e 456 B200 |
| 06:32 | Costi API su OpenRouter e sostenibilità per gli agenti |
| 07:14 | Self-hosting locale: 296 GB e server con B200, H200 e H100 |
| 08:00 | Sfida tra modelli: i benchmark di riferimento |
| 08:48 | Apex Agents 1.1: primato nell'analisi documentale |
| 09:27 | DeepSWE 1.1: la sconfitta nel coding contro Inkling 2 Small |
| 10:11 | Costo teorico di inferenza per episodio risolto |
| 10:53 | Effetto harness e risultati su Terminal Bench 2.1 |
| 12:15 | Limiti pratici e privacy sul piano gratuito di Prime Agent |
| 12:59 | L'assenza di DeepSeek-V4.1 nei confronti ufficiali |
| 13:39 | Verdetto finale in tre punti |

## 原视频简介

INTELLECT-4 284B parametri, costi bassissimi e limiti reali (Test e Benchmark)

---

视频内容版权归原作者所有，字幕仅供学习交流。

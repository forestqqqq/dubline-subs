<!-- dubline-subs {"title": "RAG Explained: From BM25 to Agentic RAG | Stanford CS329Z Lecture 3 with Diyi Yang", "author": "Stanford Online", "files": 3, "updated": "2026-12-15"} -->
# RAG Explained: From BM25 to Agentic RAG | Stanford CS329Z Lecture 3 with Diyi Yang

<img src="596f91/9bb47aa8/RAG%20Explained%20From%20BM25%20to%20Agentic%20RAG%20Stanford%20CS329Z%20Lecture%203%20with%20Diyi%20Yang.webp" alt="封面" width="480">

| | |
|---|---|
| 原视频 | [youtube.com/watch?v=psLc-46GqY0](https://www.youtube.com/watch?v=psLc-46GqY0) |
| 发布 | 2026-11-11 |
| 时长 | 1 小时 16 分 31 秒 |
| 语言 | 英语 |
| 原作者 | [Stanford Online](https://www.youtube.com/@stanfordonline)（@stanfordonline，约 138 万订阅） |

## 中文信息

**标题**：【中配】1 小时 16 分钟，带你刷透 RAG 的全技术栈

**原标题译文**：RAG 解析：从 BM25 到 Agentic RAG | Stanford CS329Z 第 3 讲，由 Diyi Yang 主讲

这期视频将带你深度解析检索增强生成（RAG）的全技术栈。我们将从最基础的检索与阅读器框架出发，逐步深入到复杂的工业级架构设计。视频不仅涵盖了数据预处理中的分块技术、向量检索算法，还会探讨如何通过混合搜索、知识图谱架构以及最前沿的 Agentic RAG 技术，让模型具备自我反思与动态决策的能力。无论你是想构建高性能的知识库系统，还是在研究如何解决模型幻觉问题，本视频都将为你提供全方位的技术路线图。

通过本视频的学习，你将掌握以下核心知识点：
首先是数据预处理与索引策略。你将学习到多种分块策略，包括传统的固定大小切分、带重叠的切分、语义切分，以及利用大语言模型检测断点的 AI 驱动动态分块。此外，视频还会介绍 Contextual Retrieval 如何通过为片段生成摘要来保留上下文，以及 Late Chunking 如何在保留长文档全局语义的同时进行切分。在结构化索引方面，我们将解析 RAPTOR 的层级树状结构以及 GraphRAG 如何利用知识图谱处理跨文档的复杂查询。

其次是检索算法与评估体系。视频将详细对比 BM25 精确词项匹配、DPR 稠密段落检索以及双编码器与交叉编码器的优劣。你将深入了解 HNSW 这一核心近似最近邻算法的原理，并学习如何利用 RRF 技术实现混合搜索，将精确匹配与语义理解完美融合。同时，视频还会涵盖 ColBERT 的后期交互机制，并介绍 Hit@K、Recall@K、NDCG@K 等关键评估指标。

最后是高级架构与 Agentic RAG。我们将探讨 Self-RAG 的反思标记机制、CRAG 的独立评估器判断逻辑，以及 Search-R1 的强化学习优化。你将了解到智能体在 RAG 系统中如何做出“是否检索”、“如何查询”以及“结果是否足够”的核心决策，并学会识别证据缺失、迷失在中间、证据冲突等常见的 RAG 失败模式。

本视频非常适合 AI 工程领域的学生、研究人员、软件工程师，或者对 RAG 系统架构感兴趣的开发者。如果你具备基础的深度学习概念、基本的 LLM 使用经验以及基础的 Python 编程基础，那么这期视频将为你提供极高的价值。看完本视频后，你将能够从底层原理到上层架构全面掌握 RAG 技术栈，具备设计和优化复杂检索增强系统的能力，能够针对不同的业务场景选择最合适的索引策略、检索算法和智能体架构，从而构建出更可靠、更具可解释性的 AI 应用。

章节
0:00 课程项目指南
5:53 为什么要用 RAG：基于证据的回答
8:55 从检索-阅读器 QA 到 RAG
20:22 问答：前沿模型还需要 RAG 吗？
23:28 索引：嵌入与分块策略
29:25 上下文检索与后期分块
36:27 层级与图 RAG：RAPTOR 与 GraphRAG
40:25 问答：GraphRAG 与复合错误
45:14 向量搜索：ANN 与 HNSW
48:42 BM25 与稠密检索（DPR）对比
55:42 检索指标与混合搜索
1:02:34 双编码器、交叉编码器与 ColBERT
1:08:18 Agentic RAG：Self-RAG、CRAG 与 Search-R1
1:14:29 RAG 失败模式

原视频：RAG Explained: From BM25 to Agentic RAG | Stanford CS329Z Lecture 3 with Diyi Yang
原作者：Stanford Online
发布日期：2026-11-11
视频链接：https://www.youtube.com/watch?v=psLc-46GqY0

## 文件下载

| 文件 | 说明 | 页面 | 直链 |
|---|---|---|---|
| RAG Explained From BM25 to Agentic RAG Stanford CS329Z Lecture 3 with Diyi Yang - 英语字幕（转写）.en.srt | 原文字幕（转写）（原片时间轴） | [查看 / 下载](73e852/0ec52923/RAG%20Explained%20From%20BM25%20to%20Agentic%20RAG%20Stanford%20CS329Z%20Lecture%203%20with%20Diyi%20Yang%20-%20%E8%8B%B1%E8%AF%AD%E5%AD%97%E5%B9%95%EF%BC%88%E8%BD%AC%E5%86%99%EF%BC%89.en.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/3XX5D/73e852/0ec52923/RAG%20Explained%20From%20BM25%20to%20Agentic%20RAG%20Stanford%20CS329Z%20Lecture%203%20with%20Diyi%20Yang%20-%20%E8%8B%B1%E8%AF%AD%E5%AD%97%E5%B9%95%EF%BC%88%E8%BD%AC%E5%86%99%EF%BC%89.en.srt) |
| RAG Explained From BM25 to Agentic RAG Stanford CS329Z Lecture 3 with Diyi Yang - 中英双语字幕.srt | 双语字幕（原片时间轴） | [查看 / 下载](73e852/aa6c701c/RAG%20Explained%20From%20BM25%20to%20Agentic%20RAG%20Stanford%20CS329Z%20Lecture%203%20with%20Diyi%20Yang%20-%20%E4%B8%AD%E8%8B%B1%E5%8F%8C%E8%AF%AD%E5%AD%97%E5%B9%95.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/3XX5D/73e852/aa6c701c/RAG%20Explained%20From%20BM25%20to%20Agentic%20RAG%20Stanford%20CS329Z%20Lecture%203%20with%20Diyi%20Yang%20-%20%E4%B8%AD%E8%8B%B1%E5%8F%8C%E8%AF%AD%E5%AD%97%E5%B9%95.srt) |
| dubbed.srt | 配音版字幕（配音版时间轴） | [查看 / 下载](73e852/b9ebc8f9/dubbed.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/3XX5D/73e852/b9ebc8f9/dubbed.srt) |

- 点「查看 / 下载」进入文件页面，再点右上角的下载按钮（↓）保存。
- 点「直链」会在浏览器里直接打开文本，右键「另存为」即可。
- 字幕是 UTF-8 编码，各文件的适用时间轴见上表说明，请匹配对应版本视频。

## 原视频章节

| 时间 | 章节 |
|---|---|
| 0:00 | Introduction & course project guidelines |
| 5:53 | Why RAG? Grounding answers in evidence |
| 8:55 | From retriever-reader QA to RAG |
| 20:22 | Q&A: do frontier models still need RAG? |
| 23:28 | Indexing: embeddings & chunking strategies |
| 29:25 | Contextual retrieval & late chunking |
| 36:27 | Hierarchical & graph RAG: RAPTOR, GraphRAG |
| 40:25 | Q&A: GraphRAG & compounding errors |
| 45:14 | Vector search: ANN & HNSW |
| 48:42 | BM25 vs. dense retrieval (DPR) |
| 55:42 | Retrieval metrics & hybrid search |
| 1:02:34 | Bi-encoders, cross-encoders & ColBERT |
| 1:08:18 | Agentic RAG: Self-RAG, CRAG, Search-R1 |
| 1:14:29 | RAG failure modes |

## 原视频简介

Browse Stanford's online courses in Agentic AI: https://stanford.io/4AIRb2z

---

视频内容版权归原作者所有，字幕仅供学习交流。

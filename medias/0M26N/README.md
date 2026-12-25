<!-- dubline-subs {"title": "Google Maps is unreasonably fast. Let me explain", "author": "Veritasium", "files": 2, "updated": "2026-12-25"} -->
# Google Maps is unreasonably fast. Let me explain

<img src="e66d1e/3682e5f0/Google%20Maps%20is%20unreasonably%20fast.%20Let%20me%20explain.webp" alt="封面" width="480">

| | |
|---|---|
| 原视频 | [youtube.com/watch?v=kS-CGkiPetQ](https://www.youtube.com/watch?v=kS-CGkiPetQ) |
| 发布 | 2026-05-30 |
| 时长 | 29 分 54 秒 |
| 语言 | 英语 |
| 原作者 | [Veritasium](https://www.youtube.com/@veritasium)（@veritasium，215 订阅） |

## 中文信息

**标题**：【中配】3.5万倍提速：Google Maps 背后复杂的路径规划算法

**原标题译文**：Google Maps 速度快得不合理，让我来解释一下

这期视频将带你深入探索地图应用背后的核心技术，揭开 Google Maps 等导航软件如何在处理包含数千万个节点的庞大路网时，依然能够实现毫秒级的极速路径规划。我们将从最基础的算法原理出发，逐步推演到工业级的复杂工程优化方案，带你领略从理论到实践的跨越。

通过本期视频的学习，你将掌握以下具体的知识点：

首先是基础算法的原理。我们将回顾广度优先搜索（BFS）作为基础搜索模型的局限性，并深入剖析 Dijkstra 算法作为单源最短路径核心理论的原理，理解它如何通过按代价从小到大顺序探索节点来确保全局最优。接着，我们将学习 A* 算法如何通过引入启发式函数（如直线距离）作为惩罚项来缩小搜索空间，这是游戏路径规划中常用的优化手段。

随后，视频将进入现实世界的复杂性讨论。我们将探讨最短路径与最快路径的区别，并重点讲解道路网络层级（Road Network Hierarchy）的重要性，即如何利用高速公路等关键节点来平衡查询速度与预处理成本。

在工业级工程优化部分，我们将深入剖析三大核心技术：
第一是嵌套剖分（Nested Partitioning），学习如何通过寻找图中的割点（例如河流或山脉）将海量节点建立成层级结构。
第二是捷径添加（Shortcuts），了解如何在预处理阶段建立虚拟边，从而修复因层级简化而导致的局部最优路径丢失问题。
第三是可定制收缩层级（CCH）算法。我们将详细拆解该算法分为节点排序、权重计算和实际搜索三个阶段的运作逻辑，并对比其在北美路网上的实测数据：CCH 算法相比传统 Dijkstra 算法提速约 3.5 万倍，将查询耗时从 7 秒降低至约 200 微秒，搜索空间缩小了约 4.4 万倍。

最后，视频还会强调算法设计的简洁性原则，这是确保程序可靠性、可维护性和高性能的基础。

本期视频非常适合以下人群观看：
如果你是对计算机科学、算法设计或图论感兴趣的爱好者，这期视频能为你提供深度的技术视角；如果你是想要了解地图应用底层技术原理的开发者，视频中提供的工程优化方案将极具参考价值；如果你是从事路径规划、物流优化或大规模网络分析的专业人士，视频中的 CCH 算法和嵌套剖分技术将是你的核心知识储备；此外，对于需要了解 Dijkstra 算法、A* 算法以及复杂工程优化方案的计算机专业学生，这期视频也是极佳的进阶素材。

看完这期视频，你将能够清晰地梳理出从基础路径算法到现代复杂路网优化技术的演进脉络。你不仅能理解 Dijkstra 和 A* 等经典算法的原理，还能掌握嵌套剖分、捷径添加以及 CCH 等工业级核心技术。通过学习，你将具备从工程角度审视大规模网络分析的能力，理解如何通过层级结构和预处理技术在海量数据中实现极速的路径规划，从而构建起对现代地图导航技术底层逻辑的深度认知。

章节
0:00 什么是最短路径算法？
3:30 Dijkstra 的 20 分钟算法
6:30 第一个路线规划器
10:31 A* 搜索算法
12:40 最短并不等于最快
15:08 道路网络层级
18:29 绘制北美地图 - 嵌套剖分
25:17 地图应用是如何工作的？
28:04 简洁是可靠性的前提

原视频：Google Maps is unreasonably fast. Let me explain
原作者：Veritasium
发布日期：2026-05-30
视频链接：https://www.youtube.com/watch?v=kS-CGkiPetQ

## 文件下载

| 文件 | 说明 | 页面 | 直链 |
|---|---|---|---|
| Google Maps is unreasonably fast. Let me explain - 英语字幕.en.srt | 原文字幕（转写）（原片时间轴） | [查看 / 下载](e66d1e/0d78cc1c/Google%20Maps%20is%20unreasonably%20fast.%20Let%20me%20explain%20-%20%E8%8B%B1%E8%AF%AD%E5%AD%97%E5%B9%95.en.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/0M26N/e66d1e/0d78cc1c/Google%20Maps%20is%20unreasonably%20fast.%20Let%20me%20explain%20-%20%E8%8B%B1%E8%AF%AD%E5%AD%97%E5%B9%95.en.srt) |
| dubbed.srt | 配音版字幕（配音版时间轴） | [查看 / 下载](e66d1e/37a778eb/dubbed.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/0M26N/e66d1e/37a778eb/dubbed.srt) |

- 点「查看 / 下载」进入文件页面，再点右上角的下载按钮（↓）保存。
- 点「直链」会在浏览器里直接打开文本，右键「另存为」即可。
- 字幕是 UTF-8 编码，各文件的适用时间轴见上表说明，请匹配对应版本视频。

## 原视频章节

| 时间 | 章节 |
|---|---|
| 0:00 | What is a ‘shortest path algorithm’? |
| 3:30 | Dijkstra’s 20 Minute Algorithm |
| 6:30 | The First Route Planner |
| 10:31 | A* Search Algorithm |
| 12:40 | Shortest Doesn’t Mean Fastest |
| 15:08 | Road Network Hierarchy |
| 18:29 | Mapping North America - Nested Dissection |
| 25:17 | How do map apps work? |
| 28:04 | Simplicity is prerequisite for reliability |

## 原视频简介

The math behind Google Maps. Sponsored by boot.dev - Click this link https://boot.dev/?promo=VERITASIUM and use our code VERITASIUM to get 25% off your first payment for boot.dev.

---

视频内容版权归原作者所有，字幕仅供学习交流。

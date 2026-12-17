<!-- dubline-subs {"title": "Who Guards the Guard? When Cloudflare's Shield Took Down Millions of Sites", "author": "Nino Labs", "files": 3, "updated": "2026-12-17"} -->
# Who Guards the Guard? When Cloudflare's Shield Took Down Millions of Sites

<img src="9c2bf8/b20e95f6/Who%20Guards%20the%20Guard%20When%20Cloudflare%27s%20Shield%20Took%20Down%20Millions%20of%20Sites.webp" alt="封面" width="480">

| | |
|---|---|
| 原视频 | [youtube.com/watch?v=ZhYITwqqUlE](https://www.youtube.com/watch?v=ZhYITwqqUlE) |
| 发布 | 2026-11-03 |
| 时长 | 15 分 10 秒 |
| 语言 | 英语 |
| 原作者 | [Nino Labs](https://www.youtube.com/@ninolabs_cs)（@ninolabs_cs，53 订阅） |

## 中文信息

**标题**：【中配】2019年Cloudflare全球瘫痪：一条没拦截任何人的规则如何搞垮数百万网站

**原标题译文**：谁在守护守护者？当 Cloudflare 的防护系统导致数百万网站下线时

这期视频将带你深度复盘2019年7月2日发生的全球性网络瘫痪事件。当时，全球数百万受Cloudflare保护的网站突然陷入瘫痪，大量用户遭遇502错误。这并非源于外部的恶意攻击，而是由一条看似不起眼的、甚至没有拦截任何人的规则错误引发的。通过对这一真实案例的剖析，我们将深入探讨在复杂的分布式系统架构中，单一的逻辑缺陷是如何通过多重漏洞的叠加，最终导致整个庞大网络系统崩溃的。这不仅是一次技术故障的复盘，更是对系统设计权衡、性能代价以及软件工程哲学的一次深刻反思。

在视频中，你将学到以下核心知识点：

首先是关于Cloudflare WAF架构的深度解析。作为全球领先的互联网基础设施，Cloudflare作为中间节点在解密请求后运行防火墙规则。我们将分析这些规则如何占用CPU资源，以及当规则处理逻辑出现问题时，是如何导致正常的配送请求也无法被处理，从而引发连锁反应。

其次是正则表达式回溯的性能陷阱。视频将深入技术细节，解析特定的正则表达式引擎在处理特定形状的文本时，由于尝试所有可能的划分方式，会导致计算步骤呈爆炸式增长。我们将对比线性增长、平方增长和指数级增长的复杂度曲线，解释为什么某些规则会导致CPU瞬间耗尽。

第三是系统理论的应用。我们将引入利特尔法则（Little's Law）来解释故障成因：当规则导致单个请求的处理时间剧增时，系统中的事物数量将随着到达速度的持续增加而无限增长，最终导致队列堆积并引发系统瘫痪。同时，我们将引入瑞士奶酪模型（Swiss cheese model）来分析故障的本质——系统崩溃并非源于单一错误，而是测试套件缺陷、测试模式仍耗CPU、快速分发通道等多个层面的漏洞在同一时刻对齐导致的。

此外，视频还将探讨软件工程中的切斯特顿栅栏（Chesterton's Fence）原则，提醒开发者在移除任何看似无用的代码或防线前，必须先搞清楚它最初存在的目的。最后，我们还将回顾1968年Ken Thompson提出的经典解决方案，对比不同算法复杂度，看如何将复杂的正则膨胀问题拉回线性水平。

本期视频非常适合软件工程师、系统架构师、网络安全从业者观看。如果你正在从事分布式系统的开发、维护，或者对网络安全中的性能瓶颈感兴趣，这期视频将为你提供极具价值的实战案例和理论支撑。它不仅能帮助你规避正则表达式中的性能陷阱，还能提升你对复杂系统故障分析的思维深度。

观看本视频后，你将能够理解大规模网络基础设施的运作原理，掌握识别和预防正则表达式回溯风险的方法，并学会运用利特尔法则和瑞士奶酪模型来分析复杂的系统故障。通过对Cloudflare案例的深度学习，你将建立起对系统复杂性和性能代价的严谨衡量观，学会在追求速度与安全的同时，更科学地权衡系统设计的各项指标。

章节
0:00 502
1:00 中间的那个
2:36 行李检查员
5:28 排练
8:33 谁来监管守卫
12:22 当守卫工作过度时

原视频：Who Guards the Guard? When Cloudflare's Shield Took Down Millions of Sites
原作者：Nino Labs
发布日期：2026-11-03
视频链接：https://www.youtube.com/watch?v=ZhYITwqqUlE

## 文件下载

| 文件 | 说明 | 页面 | 直链 |
|---|---|---|---|
| Who Guards the Guard When Cloudflare's Shield Took Down Millions of Sites - 英语字幕（转写）.en.srt | 原文字幕（转写）（原片时间轴） | [查看 / 下载](a2a65e/401934ad/Who%20Guards%20the%20Guard%20When%20Cloudflare%27s%20Shield%20Took%20Down%20Millions%20of%20Sites%20-%20%E8%8B%B1%E8%AF%AD%E5%AD%97%E5%B9%95%EF%BC%88%E8%BD%AC%E5%86%99%EF%BC%89.en.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/SMJRX/a2a65e/401934ad/Who%20Guards%20the%20Guard%20When%20Cloudflare%27s%20Shield%20Took%20Down%20Millions%20of%20Sites%20-%20%E8%8B%B1%E8%AF%AD%E5%AD%97%E5%B9%95%EF%BC%88%E8%BD%AC%E5%86%99%EF%BC%89.en.srt) |
| Who Guards the Guard When Cloudflare's Shield Took Down Millions of Sites - 中英双语字幕.srt | 双语字幕（原片时间轴） | [查看 / 下载](a2a65e/b4b36824/Who%20Guards%20the%20Guard%20When%20Cloudflare%27s%20Shield%20Took%20Down%20Millions%20of%20Sites%20-%20%E4%B8%AD%E8%8B%B1%E5%8F%8C%E8%AF%AD%E5%AD%97%E5%B9%95.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/SMJRX/a2a65e/b4b36824/Who%20Guards%20the%20Guard%20When%20Cloudflare%27s%20Shield%20Took%20Down%20Millions%20of%20Sites%20-%20%E4%B8%AD%E8%8B%B1%E5%8F%8C%E8%AF%AD%E5%AD%97%E5%B9%95.srt) |
| dubbed.srt | 配音版字幕（配音版时间轴） | [查看 / 下载](a2a65e/bbacccf6/dubbed.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/SMJRX/a2a65e/bbacccf6/dubbed.srt) |

- 点「查看 / 下载」进入文件页面，再点右上角的下载按钮（↓）保存。
- 点「直链」会在浏览器里直接打开文本，右键「另存为」即可。
- 字幕是 UTF-8 编码，各文件的适用时间轴见上表说明，请匹配对应版本视频。

## 原视频章节

| 时间 | 章节 |
|---|---|
| 0:00 | 502 |
| 1:00 | The one in the middle |
| 2:36 | The bag checker |
| 5:28 | The rehearsal |
| 8:33 | Who guards the guard? |
| 12:22 | When the guard works too hard |

## 原视频简介

2 July 2019. You open a website and get three numbers: 502. Then another site. And another.
For 27 minutes, millions of websites went quiet at once. No one attacked them.
The culprit was a rule written to protect them, and it was not even blocking anyone.
How does something that blocks no one end up blocking everyone? And who guards the guard?

---

视频内容版权归原作者所有，字幕仅供学习交流。

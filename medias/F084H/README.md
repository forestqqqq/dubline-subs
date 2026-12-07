<!-- dubline-subs {"title": "10 MOSFET Datasheet Parameters You Should NEVER Ignore | embedded, circuit, pcb, embeeded system", "author": "Inside Embedded | Polezero", "files": 3, "updated": "2026-12-06"} -->
# 10 MOSFET Datasheet Parameters You Should NEVER Ignore | embedded, circuit, pcb, embeeded system

<img src="2ff5bd/05a0b216/10%20MOSFET%20Datasheet%20Parameters%20You%20Should%20NEVER%20Ignore%20embedded%2C%20circuit%2C%20pcb%2C%20embeeded%20system.webp" alt="封面" width="480">

| | |
|---|---|
| 原视频 | [youtube.com/watch?v=jobIaFif7Ak](https://www.youtube.com/watch?v=jobIaFif7Ak) |
| 发布 | 2026-11-21 |
| 时长 | 28 分 4 秒 |
| 语言 | 英语 |
| 原作者 | [Inside Embedded \| Polezero](https://www.youtube.com/@PoleZero0)（@PoleZero0，约 4 万订阅） |

## 中文信息

**标题**：【中配】28 分钟带你读透 MOSFET 数据手册的实战选型

**原标题译文**：你绝对不能忽略的 10 个 MOSFET 数据手册参数 | embedded, circuit, pcb, embeeded system

在电子工程的实际设计中，很多初学者或新手工程师在面对 MOSFET 选型时，往往容易陷入一个误区：仅仅查看数据手册上的静态额定值，认为只要电压和电流没到上限就能正常工作。然而，在真实的 24V 电机驱动电路中，复杂的动态环境、温度变化以及瞬态电流往往是导致器件烧毁的真凶。本期视频将带你跳出纸面上的参数，通过一个 200W 级别的 24V DC 电机驱动案例，深度拆解如何科学、严谨地阅读 MOSFET 数据手册，并建立一套完整的实战选型逻辑。

通过本期视频的学习，你将掌握以下核心知识点：

首先是选型的基本习惯。我们将学习如何根据环境温度和散热条件保守地估算 MOSFET 的实际运行参数。你会了解到为什么要使用最大值和最小值而非典型值，以及如何根据温度比例修正手册中的图表数值。同时，视频会明确电压余量的原则，即建议选择漏源击穿电压为电源电压 2 到 2.5 倍的 MOSFET，并教你如何正确解读相关图表。

其次是关于损耗的定量计算。视频将详细对比导通电阻（RDS(on)）在高温下的变化，并结合 PWM 占空比计算实际的导通损耗。更重要的是，我们将深入探讨开关损耗，学习如何基于电压和电流的重叠时间（例如 100ns）进行计算，并分析栅极电荷（QGD）和米勒平台（Miller Plateau）对损耗的具体影响。

此外，视频还会涵盖电路保护与热管理的关键技术。我们将讨论续流二极管在电机驱动中的必要性，解释电感在开关频率下产生的能量如何可能导致重复雪崩效应，从而损坏 MOSFET。在热管理方面，我们将学习结温计算公式，理解功率损耗与热阻的关系，并实测展示 PCB 铜箔面积对热阻产生的巨大影响，教你如何在无散热片的情况下实现高效散热。

最后，我们将深入解析安全工作区（SOA）图表，这是评估启动浪涌、栅极电压不足或短路等极端情况下的关键工具。通过对比 IRFZ44N 与现代沟槽工艺 MOSFET 的实测表现，你还将了解到现代工艺是如何打破传统面积与电荷之间的权衡，同时降低导通电阻和栅极电荷的。

本视频非常适合电子工程专业的学生、硬件工程师、嵌入式系统开发者以及 PCB 设计师观看。只要你具备基础的电路原理知识、了解 MOSFET 基本结构并具备基本的数学计算能力，就可以通过本视频的学习，掌握从参数对比、损耗计算到热管理、SOA 评估的全方位选型流程。看完本视频后，你将能够摆脱盲目选型的习惯，学会通过科学的计算和严谨的逻辑，为你的项目挑选出最合适的功率器件，确保电路在各种极端工况下都能稳定可靠地运行。

章节
0:00 引言：该如何选择 MOSFET
0:38 案例电路：24V 电机低端开关
2:00 如何理解 MOSFET 数据手册布局
4:37 作为开关的 MOSFET
7:03 电压额定值
10:37 导通电阻与栅极电压
13:11 寄生电容与开关损耗
18:40 热阻与结温
23:26 安全工作区（SOA）
26:50 结果与 10 点检查清单
27:47 下一步：为什么你需要栅极驱动器

原视频：10 MOSFET Datasheet Parameters You Should NEVER Ignore | embedded, circuit, pcb, embeeded system
原作者：Inside Embedded | Polezero
发布日期：2026-11-21
视频链接：https://www.youtube.com/watch?v=jobIaFif7Ak

## 文件下载

| 文件 | 说明 | 页面 | 直链 |
|---|---|---|---|
| 10 MOSFET Datasheet Parameters You Should NEVER Ignore embedded, circuit, pcb, embeeded system - 中英双语字幕.srt | 双语字幕（原片时间轴） | [查看 / 下载](322561/bc287d69/10%20MOSFET%20Datasheet%20Parameters%20You%20Should%20NEVER%20Ignore%20embedded%2C%20circuit%2C%20pcb%2C%20embeeded%20system%20-%20%E4%B8%AD%E8%8B%B1%E5%8F%8C%E8%AF%AD%E5%AD%97%E5%B9%95.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/F084H/322561/bc287d69/10%20MOSFET%20Datasheet%20Parameters%20You%20Should%20NEVER%20Ignore%20embedded%2C%20circuit%2C%20pcb%2C%20embeeded%20system%20-%20%E4%B8%AD%E8%8B%B1%E5%8F%8C%E8%AF%AD%E5%AD%97%E5%B9%95.srt) |
| 10 MOSFET Datasheet Parameters You Should NEVER Ignore embedded, circuit, pcb, embeeded system - 英语字幕（转写）.en.srt | 原文字幕（转写）（原片时间轴） | [查看 / 下载](322561/d291d355/10%20MOSFET%20Datasheet%20Parameters%20You%20Should%20NEVER%20Ignore%20embedded%2C%20circuit%2C%20pcb%2C%20embeeded%20system%20-%20%E8%8B%B1%E8%AF%AD%E5%AD%97%E5%B9%95%EF%BC%88%E8%BD%AC%E5%86%99%EF%BC%89.en.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/F084H/322561/d291d355/10%20MOSFET%20Datasheet%20Parameters%20You%20Should%20NEVER%20Ignore%20embedded%2C%20circuit%2C%20pcb%2C%20embeeded%20system%20-%20%E8%8B%B1%E8%AF%AD%E5%AD%97%E5%B9%95%EF%BC%88%E8%BD%AC%E5%86%99%EF%BC%89.en.srt) |
| dubbed.srt | 配音版字幕（配音版时间轴） | [查看 / 下载](322561/e679bb3a/dubbed.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/F084H/322561/e679bb3a/dubbed.srt) |

- 点「查看 / 下载」进入文件页面，再点右上角的下载按钮（↓）保存。
- 点「直链」会在浏览器里直接打开文本，右键「另存为」即可。
- 字幕是 UTF-8 编码，各文件的适用时间轴见上表说明，请匹配对应版本视频。

## 原视频章节

| 时间 | 章节 |
|---|---|
| 0:00 | Intro: which MOSFET should you choose? |
| 0:38 | Example circuit: a 24 V motor low-side switch |
| 2:00 | How a MOSFET datasheet is laid out |
| 4:37 | The MOSFET as a switch |
| 7:03 | Voltage rating |
| 10:37 | On-resistance and gate voltage |
| 13:11 | Parasitic capacitance and switching losses |
| 18:40 | Heat: thermal resistance and junction temperature |
| 23:26 | Safe operating area (SOA) |
| 26:50 | Results and the 10-point checklist |
| 27:47 | Next: why you need a gate driver |

## 原视频简介

#embeddedsystems #embedded  #pcb #circuit  #MOSFET #PowerElectronics #electronicsengineering 
How to read a MOSFET datasheet for a real design. We choose a MOSFET for a 24 V DC motor low-side switch and go through the datasheet step by step: voltage rating, on-resistance (RDS(on)) at your gate voltage, gate charge and switching losses, thermal resistance, junction temperature and the safe operating area (SOA).

---

视频内容版权归原作者所有，字幕仅供学习交流。

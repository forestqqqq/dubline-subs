<!-- dubline-subs {"title": "RF Mixer Design Fundamentals - Mark Oude Alink | Circuit Insights - ESSERC 2026 (6)", "author": "IEEE Solid-State Circuits Society (SSCS)", "files": 3, "updated": "2026-12-15"} -->
# RF Mixer Design Fundamentals - Mark Oude Alink | Circuit Insights - ESSERC 2026 (6)

<img src="5b1305/5ed0653a/RF%20Mixer%20Design%20Fundamentals%20-%20Mark%20Oude%20Alink%20Circuit%20Insights%20-%20ESSERC%202026%20%286%29.webp" alt="封面" width="480">

| | |
|---|---|
| 原视频 | [youtube.com/watch?v=Hlx4IM6KC14](https://www.youtube.com/watch?v=Hlx4IM6KC14) |
| 发布 | 2026-10-19 |
| 时长 | 40 分 32 秒 |
| 语言 | 英语 |
| 原作者 | [IEEE Solid-State Circuits Society (SSCS)](https://www.youtube.com/@IEEESolidStateCircuitsSociety)（@IEEESolidStateCircuitsSociety，约 3 万订阅） |

## 中文信息

**标题**：【中配】40分钟讲透RF混频器，从频域原理到CMOS电路全覆盖

**原标题译文**：RF Mixer 设计基础 - Mark Oude Alink | Circuit Insights - ESSERC 2026 (6)

这期视频将带你深入探索射频（RF）混频器的核心设计基础，从最基础的频域原理出发，一路深入到复杂的CMOS电路实现。在现代无线通信系统中，混频器扮演着至关重要的角色，它不仅是实现信号频率转换的关键组件，更是降低ADC采样率要求、优化系统功耗、处理复杂干扰以及实现高效滤波的核心手段。通过这期视频，我们将全方位解析混频器在整个射频前端架构中的地位及其技术演进。

在视频中，你将学到以下具体的知识点：

首先是混频器的核心使命与必要性。我们将分析为什么在实际电路设计中，混频器是降低ADC功耗的关键。由于ADC带宽受限，混频器能够将高频信号下变频至可处理的中间频率（IF），从而显著降低对ADC采样率的要求。同时，我们还会探讨在RF端进行滤波的难点，以及混频器如何作为一种有效的处理手段。

其次是混频器的数学与物理原理。我们将从频域视角出发，揭示混频的本质：即时域信号与复指数相乘，这在频域中等同于卷积操作。通过建立这种数学联系，你可以更深刻地理解信号是如何在频率空间中移动的。此外，针对非平衡混频器带来的挑战，我们将详细讨论由于输入和LO均为单端实信号，导致输出中出现的DC偏移、LO信号以及多个谐波分量的成因。

接着是核心电路拓扑的深度对比。视频将涵盖多种主流混频器架构，包括：
1. Gilbert混频器：解析其如何利用差分对转向电流，实现高线性度和低LO摆幅的优势。
2. 开关跨导混频器：作为Gilbert混频器的重要替代方案，探讨它如何在低电压CMOS技术下解决压摆范围受限的难题。
3. 无源开关混频器：分析利用三极管在三极管区作为开关的原理，探讨其在高线性度、低1/f噪声以及处理强带外干扰方面的独特优势。
4. 电压模式混频器与N路径混频器：重点讲解N路径混频器如何通过并行排列带非重叠时钟的分支，同时实现混频功能与极低噪声的滤波功能。我们将给出具体数据，例如4个并行分支可达0.9 dB的噪声系数，而8个分支甚至可低至0.1 dB。

此外，视频还会涉及一系列关键的工程技术细节：
- 谐波下变频技术：利用LO的高次谐波进行频率转换，以降低LO生成功耗，并配合预滤波处理邻近干扰。
- LO占空比调节：通过调整占空比（如1/3）配合双平衡结构，有效消除特定次数的LO谐波。
- 硬件技术应用：包括在3.5微米技术中应用Schottky二极管以支持超过1 THz的频率。
- 设计权衡实战：深入分析在实际设计中，如何权衡开关尺寸、导通电阻、寄生电容与带宽之间的矛盾。例如，增大开关尺寸虽然能降低导通电阻以提高线性度，但也会增加寄生电容，进而导致带宽降低和串扰增加。

本视频非常适合集成电路设计工程师、射频电路研究人员，以及电子工程专业的学生观看。如果你已经具备基础的CMOS电路知识、信号处理基础（如傅里叶变换、频域概念）以及基本的射频系统架构认知，那么这期视频将为你提供极具价值的实战参考。

看完这期视频后，你将能够清晰地阐述混频器在系统中的交互作用，掌握从频域卷积到CMOS电路实现的完整逻辑，并能够根据不同的应用场景（如5G高频段、低功耗需求或强干扰环境）选择最合适的混频器拓扑结构。你将具备分析不同技术路线优劣的能力，并在实际设计中能够平衡线性度、带宽与噪声等核心参数，为你的射频前端设计提供扎实的理论支撑和技术指导。

原视频：RF Mixer Design Fundamentals - Mark Oude Alink | Circuit Insights - ESSERC 2026 (6)
原作者：IEEE Solid-State Circuits Society (SSCS)
发布日期：2026-10-19
视频链接：https://www.youtube.com/watch?v=Hlx4IM6KC14

## 文件下载

| 文件 | 说明 | 页面 | 直链 |
|---|---|---|---|
| dubbed.srt | 配音版字幕（配音版时间轴） | [查看 / 下载](c1fa28/9010777a/dubbed.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/1A236/c1fa28/9010777a/dubbed.srt) |
| RF Mixer Design Fundamentals - Mark Oude Alink Circuit Insights - ESSERC 2026 (6) - 英语字幕（转写）.en.srt | 原文字幕（转写）（原片时间轴） | [查看 / 下载](c1fa28/c30d0220/RF%20Mixer%20Design%20Fundamentals%20-%20Mark%20Oude%20Alink%20Circuit%20Insights%20-%20ESSERC%202026%20%286%29%20-%20%E8%8B%B1%E8%AF%AD%E5%AD%97%E5%B9%95%EF%BC%88%E8%BD%AC%E5%86%99%EF%BC%89.en.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/1A236/c1fa28/c30d0220/RF%20Mixer%20Design%20Fundamentals%20-%20Mark%20Oude%20Alink%20Circuit%20Insights%20-%20ESSERC%202026%20%286%29%20-%20%E8%8B%B1%E8%AF%AD%E5%AD%97%E5%B9%95%EF%BC%88%E8%BD%AC%E5%86%99%EF%BC%89.en.srt) |
| RF Mixer Design Fundamentals - Mark Oude Alink Circuit Insights - ESSERC 2026 (6) - 中英双语字幕.srt | 双语字幕（原片时间轴） | [查看 / 下载](c1fa28/e115496e/RF%20Mixer%20Design%20Fundamentals%20-%20Mark%20Oude%20Alink%20Circuit%20Insights%20-%20ESSERC%202026%20%286%29%20-%20%E4%B8%AD%E8%8B%B1%E5%8F%8C%E8%AF%AD%E5%AD%97%E5%B9%95.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/1A236/c1fa28/e115496e/RF%20Mixer%20Design%20Fundamentals%20-%20Mark%20Oude%20Alink%20Circuit%20Insights%20-%20ESSERC%202026%20%286%29%20-%20%E4%B8%AD%E8%8B%B1%E5%8F%8C%E8%AF%AD%E5%AD%97%E5%B9%95.srt) |

- 点「查看 / 下载」进入文件页面，再点右上角的下载按钮（↓）保存。
- 点「直链」会在浏览器里直接打开文本，右键「另存为」即可。
- 字幕是 UTF-8 编码，各文件的适用时间轴见上表说明，请匹配对应版本视频。

## 原视频简介

In this Circuit Insights presentation from ESSERC 2026, Prof. Mark Oude Alink (University of Twente) delivers an insightful masterclass on the fundamental principles, circuit topologies, and trade-offs in RF mixer design. Moving from frequency-domain representations to transistor-level CMOS implementations, he explains why mixers remain essential for mitigating extreme interference, avoiding kilowatt-range ADC power barriers, and facilitating low-pass filtering in modern wireless transceivers.

---

视频内容版权归原作者所有，字幕仅供学习交流。

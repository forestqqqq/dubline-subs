<!-- dubline-subs {"title": "How Does a 3-Phase Inverter Work? (Part 1) | FOC, SiC MOSFET, PWM, Gate Driver, Motor Control", "author": "Inside Embedded | Polezero", "files": 3, "updated": "2026-12-02"} -->
# How Does a 3-Phase Inverter Work? (Part 1) | FOC, SiC MOSFET, PWM, Gate Driver, Motor Control

<img src="6051a3/4834bb80/How%20Does%20a%203-Phase%20Inverter%20Work%20%28Part%201%29%20FOC%2C%20SiC%20MOSFET%2C%20PWM%2C%20Gate%20Driver%2C%20Motor%20Control.webp" alt="封面" width="480">

| | |
|---|---|
| 原视频 | [youtube.com/watch?v=pBXGYxMVsIY](https://www.youtube.com/watch?v=pBXGYxMVsIY) |
| 发布 | 2026-11-10 |
| 时长 | 36 分 24 秒 |
| 语言 | 英语 |
| 原作者 | [Inside Embedded \| Polezero](https://www.youtube.com/@PoleZero0)（@PoleZero0，约 3 万订阅） |

## 中文信息

**标题**：【中配】解析 Tesla Model 3 逆变器：从旋转磁场到 FOC 闭环全过程

**原标题译文**：三相变频器是如何工作的？（第一部分）| FOC, SiC MOSFET, PWM, Gate Driver, Motor Control

这期视频将带你深入拆解特斯拉 Model 3 的核心动力系统组件——三相逆变器。我们将从基础的物理原理出发，层层递进地剖析电池直流电是如何被精确转化为驱动电机的三相交流电的。通过对特斯拉真实硬件结构的分析，视频涵盖了从旋转磁场的物理基础，到复杂的 SVPWM 调制技术，再到门极驱动硬件特性，最后到完整的 FOC 闭环控制算法的全过程。无论你是想了解新能源汽车的底层技术，还是希望掌握工业级的电机控制知识，这期内容都将为你提供极具深度的技术视角。

在观看过程中，你将掌握以下核心知识点：
首先是旋转磁场原理。我们将讲解如何通过三个相位偏移 120 度的正弦电流驱动三个线圈，从而合成旋转矢量来驱动转子。
其次是 SVPWM 调制技术。视频将对比正弦 PWM 与 SVPWM 的差异，解析 SVPWM 如何通过在六边形区域分配有功矢量和零矢量时长，从而比正弦 PWM 提高约 15.5% 的相电压峰值。
接着是关键的硬件保护与补偿。我们将讨论直通短路风险，详细讲解特斯拉 Model 3 中设置的 800 纳秒死区时间原理，以及如何通过算法补偿由于电感阻碍电流突变而产生的电压误差。
随后进入门极驱动器细节。我们将分析门极驱动器如何负责低压信号转高压/大电流信号，并深入探讨高低压隔离、源端参考电压变化处理、CMTI、自举电路以及米勒钳位等关键硬件保护功能。
最后是 FOC 闭环控制全流程。这包括利用三相电流之和为零的特性进行电流采样，配合 PWM 定时器同步 ADC 采样以减少纹波影响；同时涵盖 Clark 变换、Park 变换、逆 Park 变换以及 PI 控制器的应用。此外，视频还会涉及 PMSM 转矩控制、IPMSM 的 MTPA 控制、高速下的弱磁控制以及动能回收原理。

本视频非常适合电机控制工程师、电力电子爱好者、嵌入式开发人员，以及对特斯拉硬件感兴趣的电子工程学生观看。如果你具备基础的电路知识、基本的 PWM 概念以及基础的电机原理基础，本视频将能帮助你快速建立起对高性能逆变器系统的系统性认知。

看完本视频后，你将能够清晰地描述三相逆变器的硬件架构与工作原理，理解 SVPWM 在提高电压利用率方面的核心优势，掌握死区时间补偿的逻辑，并能够梳理出从电流采样到 FOC 闭环控制的完整算法流程。这些知识不仅能帮助你理解特斯拉 Model 3 的动力逻辑，更能为你后续从事电机驱动、电力电子设计或嵌入式控制开发提供扎实的理论支撑和工程参考。

章节
0:00 Tesla Model 3 逆变器：它究竟在做什么
0:55 为什么需要三相？
2:58 六个开关，八种状态
6:06 六步驱动
7:47 正弦 PWM
12:18 SVPWM：提高 15.5% 的电压
16:13 直通与死区时间
19:37 门极驱动：驱动真实的 MOSFET
26:21 电流测量与一个 FOC 闭环
33:24 真实电路图总结

原视频：How Does a 3-Phase Inverter Work? (Part 1) | FOC, SiC MOSFET, PWM, Gate Driver, Motor Control
原作者：Inside Embedded | Polezero
发布日期：2026-11-10
视频链接：https://www.youtube.com/watch?v=pBXGYxMVsIY

## 文件下载

| 文件 | 说明 | 页面 | 直链 |
|---|---|---|---|
| How Does a 3-Phase Inverter Work (Part 1) FOC, SiC MOSFET, PWM, Gate Driver, Motor Control - 英语字幕（转写）.en.srt | 原文字幕（转写）（原片时间轴） | [查看 / 下载](498c26/29e0e25b/How%20Does%20a%203-Phase%20Inverter%20Work%20%28Part%201%29%20FOC%2C%20SiC%20MOSFET%2C%20PWM%2C%20Gate%20Driver%2C%20Motor%20Control%20-%20%E8%8B%B1%E8%AF%AD%E5%AD%97%E5%B9%95%EF%BC%88%E8%BD%AC%E5%86%99%EF%BC%89.en.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/QEQ6K/498c26/29e0e25b/How%20Does%20a%203-Phase%20Inverter%20Work%20%28Part%201%29%20FOC%2C%20SiC%20MOSFET%2C%20PWM%2C%20Gate%20Driver%2C%20Motor%20Control%20-%20%E8%8B%B1%E8%AF%AD%E5%AD%97%E5%B9%95%EF%BC%88%E8%BD%AC%E5%86%99%EF%BC%89.en.srt) |
| How Does a 3-Phase Inverter Work (Part 1) FOC, SiC MOSFET, PWM, Gate Driver, Motor Control - 中英双语字幕.srt | 双语字幕（原片时间轴） | [查看 / 下载](498c26/3c761cf6/How%20Does%20a%203-Phase%20Inverter%20Work%20%28Part%201%29%20FOC%2C%20SiC%20MOSFET%2C%20PWM%2C%20Gate%20Driver%2C%20Motor%20Control%20-%20%E4%B8%AD%E8%8B%B1%E5%8F%8C%E8%AF%AD%E5%AD%97%E5%B9%95.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/QEQ6K/498c26/3c761cf6/How%20Does%20a%203-Phase%20Inverter%20Work%20%28Part%201%29%20FOC%2C%20SiC%20MOSFET%2C%20PWM%2C%20Gate%20Driver%2C%20Motor%20Control%20-%20%E4%B8%AD%E8%8B%B1%E5%8F%8C%E8%AF%AD%E5%AD%97%E5%B9%95.srt) |
| dubbed.srt | 配音版字幕（配音版时间轴） | [查看 / 下载](498c26/94041083/dubbed.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/QEQ6K/498c26/94041083/dubbed.srt) |

- 点「查看 / 下载」进入文件页面，再点右上角的下载按钮（↓）保存。
- 点「直链」会在浏览器里直接打开文本，右键「另存为」即可。
- 字幕是 UTF-8 编码，各文件的适用时间轴见上表说明，请匹配对应版本视频。

## 原视频章节

| 时间 | 章节 |
|---|---|
| 0:00 | The Tesla Model 3 inverter: what it really does |
| 0:55 | Why three phases? |
| 2:58 | Six switches, eight states |
| 6:06 | Six-step drive |
| 7:47 | Sine PWM |
| 12:18 | SVPWM: 15.5% more voltage |
| 16:13 | Shoot-through and dead time |
| 19:37 | Gate drive: switching a real MOSFET |
| 26:21 | Current sensing and one FOC loop |
| 33:24 | Summary on the real schematic |

## 原视频简介

#Inverter #PowerElectronics #MotorControl

---

视频内容版权归原作者所有，字幕仅供学习交流。

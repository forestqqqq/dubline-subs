<!-- dubline-subs {"title": "Basics of Analog-to-Digital Converters - Maurits Ortmanns | Circuit Insights - ISSCC 2023 (5)", "author": "IEEE Solid-State Circuits Society (SSCS)", "files": 3, "updated": "2026-12-02"} -->
# Basics of Analog-to-Digital Converters - Maurits Ortmanns | Circuit Insights - ISSCC 2023 (5)

<img src="25c5aa/e2e165ec/Basics%20of%20Analog-to-Digital%20Converters%20-%20Maurits%20Ortmanns%20Circuit%20Insights%20-%20ISSCC%202023%20%285%29.webp" alt="封面" width="480">

| | |
|---|---|
| 原视频 | [youtube.com/watch?v=UpvJn8KgiOU](https://www.youtube.com/watch?v=UpvJn8KgiOU) |
| 发布 | 2026-10-29 |
| 时长 | 1 小时 2 分 53 秒 |
| 语言 | 英语 |
| 原作者 | [IEEE Solid-State Circuits Society (SSCS)](https://www.youtube.com/@IEEESolidStateCircuitsSociety)（@IEEESolidStateCircuitsSociety，约 3 万订阅） |

## 中文信息

**标题**：【中配】1小时讲透ADC：从信号处理理论到晶体管电路实现

**原标题译文**：模拟至数字转换器基础 - Maurits Ortmanns | Circuit Insights - ISSCC 2023 (5)

在现代电子系统和通信技术中，模数转换器（ADC）扮演着至关重要的角色。无论是处理音频信号、雷达探测数据，还是在复杂的汽车电子和国防应用中提取关键信息，ADC都是连接模拟世界与数字世界的桥梁。然而，很多初学者往往只知道ADC的作用，却并不真正理解模拟信号是如何在物理层面被转化为数字信息的。本期视频由Maurits Ortmanns教授主讲，旨在带你深入探索ADC的底层原理，从基础的信号处理理论出发，一路深入到晶体管级别的电路实现，全方位拆解ADC的核心技术和工程挑战。

通过这期视频的学习，你将能够系统掌握以下核心知识点：

首先是关于数字化本质的深度理解。信号的数字化并非简单的转换，它必须在时间域和数值域同时完成离散化。视频将详细讲解采样定理，解释为什么必须满足奈奎斯特-香农采样定理，以及如果不满足该定理会导致混叠现象，并说明配合抗混叠滤波器在实际工程中的必要性。同时，视频还会澄清量化与编码的区别，帮助你明确量化作为不可逆信息丢失过程的本质特征。

其次是量化误差的建模与分析。你将学习如何在理想情况下将量化误差建模为噪声，掌握量化误差功率公式 $\Delta^2/12$，并理解信噪比（SQNR）与位数之间的线性换算关系。此外，视频还会深入探讨非理想特性对实际性能的影响，包括电路热噪声、增益和偏移误差、单调性误差以及谐波失真（THD）等因素，这些因素在雷达信号等高精度应用中至关重要。

在物理电路实现方面，视频将带你走进电路内部。你将了解到采样是如何利用电容器存储模拟电荷实现的，以及量化是如何利用比较器或锁存器与参考值进行比对的。视频还会展示具体的硬件组件，如晶体管开关、采样电容、动态再生锁存器（Dynamic Regenerative Latches）以及预放大器的具体构造。

此外，视频还会对主流的ADC架构进行横向对比。你将学习到Flash架构如何通过并行比较实现高速转换，SAR架构如何通过逐次逼近的方法缩小搜索范围，以及$\Delta\Sigma$架构如何利用噪声整形和控制理论来最小化特定频带内的噪声。同时，视频还会探讨高分辨率和高速ADC面临的关键挑战，例如时钟抖动（Jitter）如何将相位噪声转化为幅度误差，以及分辨率提升带来的指数级成本增长问题。

本视频非常适合电子工程专业的学生、模拟或混合信号电路设计师，以及从事集成电路研究的专业人士。为了更好地跟随课程内容，建议观众在观看前具备基础的电路理论知识、信号处理基础知识，以及对基本晶体管电路原理有一定的理解。

看完这期视频后，你将能够从理论上透彻理解ADC的工作机制，掌握量化误差的数学模型，并能够辨析不同ADC架构的优缺点及其适用场景。更重要的是，通过对晶体管级电路实现的解析，你将能够建立起从抽象信号处理理论到具体硬件电路实现的完整知识链条，为后续从事模拟电路设计、信号处理系统开发或集成电路研发打下坚实的理论和技术基础。

原视频：Basics of Analog-to-Digital Converters - Maurits Ortmanns | Circuit Insights - ISSCC 2023 (5)
原作者：IEEE Solid-State Circuits Society (SSCS)
发布日期：2026-10-29
视频链接：https://www.youtube.com/watch?v=UpvJn8KgiOU

## 文件下载

| 文件 | 说明 | 页面 | 直链 |
|---|---|---|---|
| dubbed.srt | 配音版字幕（配音版时间轴） | [查看 / 下载](519343/0654d494/dubbed.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/MD5ZB/519343/0654d494/dubbed.srt) |
| Basics of Analog-to-Digital Converters - Maurits Ortmanns Circuit Insights - ISSCC 2023 (5) - 英语字幕（转写）.en.srt | 原文字幕（转写）（原片时间轴） | [查看 / 下载](519343/8b1f2915/Basics%20of%20Analog-to-Digital%20Converters%20-%20Maurits%20Ortmanns%20Circuit%20Insights%20-%20ISSCC%202023%20%285%29%20-%20%E8%8B%B1%E8%AF%AD%E5%AD%97%E5%B9%95%EF%BC%88%E8%BD%AC%E5%86%99%EF%BC%89.en.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/MD5ZB/519343/8b1f2915/Basics%20of%20Analog-to-Digital%20Converters%20-%20Maurits%20Ortmanns%20Circuit%20Insights%20-%20ISSCC%202023%20%285%29%20-%20%E8%8B%B1%E8%AF%AD%E5%AD%97%E5%B9%95%EF%BC%88%E8%BD%AC%E5%86%99%EF%BC%89.en.srt) |
| Basics of Analog-to-Digital Converters - Maurits Ortmanns Circuit Insights - ISSCC 2023 (5) - 中英双语字幕.srt | 双语字幕（原片时间轴） | [查看 / 下载](519343/dbcb7a75/Basics%20of%20Analog-to-Digital%20Converters%20-%20Maurits%20Ortmanns%20Circuit%20Insights%20-%20ISSCC%202023%20%285%29%20-%20%E4%B8%AD%E8%8B%B1%E5%8F%8C%E8%AF%AD%E5%AD%97%E5%B9%95.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/MD5ZB/519343/dbcb7a75/Basics%20of%20Analog-to-Digital%20Converters%20-%20Maurits%20Ortmanns%20Circuit%20Insights%20-%20ISSCC%202023%20%285%29%20-%20%E4%B8%AD%E8%8B%B1%E5%8F%8C%E8%AF%AD%E5%AD%97%E5%B9%95.srt) |

- 点「查看 / 下载」进入文件页面，再点右上角的下载按钮（↓）保存。
- 点「直链」会在浏览器里直接打开文本，右键「另存为」即可。
- 字幕是 UTF-8 编码，各文件的适用时间轴见上表说明，请匹配对应版本视频。

## 原视频简介

In this Circuit Insights presentation from ISSCC 2023, Prof. Maurits Ortmanns (University of Ulm) delivers a foundational masterclass on Analog-to-Digital Converters (ADCs). Exploring the critical interface between physical analog signals and digital processing, he covers time/amplitude domain discretization, anti-aliasing requirements, quantization noise models, and transistor-level realizations of sampling switches and dynamic comparators.

---

视频内容版权归原作者所有，字幕仅供学习交流。

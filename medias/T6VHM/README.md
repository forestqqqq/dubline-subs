<!-- dubline-subs {"title": "7 Serial Communication Technologies Explained | UART, I²C, SPI, CAN, RS-485, Modbus & I²S", "author": "Technifyi", "files": 3, "updated": "2026-12-17"} -->
# 7 Serial Communication Technologies Explained | UART, I²C, SPI, CAN, RS-485, Modbus & I²S

<img src="367799/79afd246/7%20Serial%20Communication%20Technologies%20Explained%20UART%2C%20I%C2%B2C%2C%20SPI%2C%20CAN%2C%20RS-485%2C%20Modbus%20%26%20I%C2%B2S.webp" alt="封面" width="480">

| | |
|---|---|
| 原视频 | [youtube.com/watch?v=BIKBeVQBVt0](https://www.youtube.com/watch?v=BIKBeVQBVt0) |
| 发布 | 2026-10-30 |
| 时长 | 25 分 11 秒 |
| 语言 | 英语 |
| 原作者 | [Technifyi](https://www.youtube.com/@Technifyi-en)（@Technifyi-en，约 13 万订阅） |

## 中文信息

**标题**：【中配】解析7种核心通信协议，从UART到工业级的RS-485

**原标题译文**：7种串行通信技术解析 | UART, I²C, SPI, CAN, RS-485, Modbus & I²S

在嵌入式开发和电子工程领域，掌握各种通信协议是连接微控制器与外部传感器、显示屏、电机驱动器甚至整个工业网络的基石。很多初学者在面对各种复杂的接口时，往往容易陷入死记硬背协议缩写的误区，而忽略了底层信号传输的本质逻辑。本期视频将带你跳出单纯的参数堆砌，从最基础的串行与并行通信对比入手，深入剖析七种核心通信协议的原理、硬件连接方式及其在不同实际场景下的应用差异。

通过本期视频的学习，你将掌握以下核心知识点：

首先是基础的 UART 协议。你将了解到作为异步点对点通信的 UART 如何依靠约定的波特率和特定的帧结构（如起始位、数据位、停止位）来确保数据传输，并学习常见的 8N1 配置示例。

其次是多设备共享的 I2C 协议。我们将解析 SDA 和 SCL 两根信号线如何通过设备地址寻址机制实现多设备连接，并探讨上拉电阻在多设备共享总线中的关键作用，这对于连接 OLED 屏幕或各类传感器至关重要。

接着是追求高性能的 SPI 协议。视频将详细讲解包含 SCLK、MOSI、MISO 和 ChipSelect 在内的四线全双工通信细节，包括如何根据时钟极性（CPOL）和相位（CPHA）来配置高吞吐量的传输。

此外，视频还会涵盖特殊的 OneWire 协议，展示如何通过单条数据线利用特定定时脉冲和唯一识别码在同一总线上识别多个节点，例如常见的 DS18B20 温度传感器。

针对工业级应用，我们将重点解析 RS-485 与 Modbus RTU 的结合。你会了解到差分信号如何有效应对工业环境中的电磁噪声，以及 Modbus RTU 如何通过消息格式和 CRC 校验确保工业设备如变频器、电能表和 PLC 之间的稳定通信。

对于复杂的网络通信，我们将剖析 CAN Bus 的广播机制与仲裁原理，深入解释显性位如何覆盖隐性位，从而确保高优先级消息在冲突时能够优先通过。

最后，针对多媒体应用，我们将解析 I2S 数字音频传输原理。视频将包含具体的计算示例，例如在 48kHz 采样率、双通道、32 位槽位配置下，如何推算出 3.072 MHz 的位时钟频率，并探讨 DMA 缓冲区在采样对齐中的关键作用。

本视频非常适合 ESP32 和 Arduino 的初学者、电子工程或电气工程专业的学生，以及从事物联网（IoT）和嵌入式系统开发的开发者。同时，如果你正在学习 PLC、变频器等工业自动化设备，或者需要从底层逻辑上掌握数字接口基础知识，本视频也将为你提供极大的帮助。

看完本视频后，你将能够从底层信号、时序和传输过程的角度理解各类协议的优劣，不再仅仅是盲目地调用库函数。你将具备根据项目需求（如是追求低功耗的传感器连接，还是高吞吐量的显示屏驱动，亦或是长距离的工业通信）自主选择最合适通信方案的能力，并能更从容地进行硬件电路设计与故障排查。

章节
00:00 介绍
01:05 串行与并行通信
03:45 UART 详解
06:55 I2C 详解
10:05 SPI 详解
12:30 CAN Bus 详解
14:52 RS-485 详解
17:49 Modbus RTU 详解
20:32 I2S 详解
22:56 如何选择正确的通信协议
24:00 总结

原视频：7 Serial Communication Technologies Explained | UART, I²C, SPI, CAN, RS-485, Modbus & I²S
原作者：Technifyi
发布日期：2026-10-30
视频链接：https://www.youtube.com/watch?v=BIKBeVQBVt0

## 文件下载

| 文件 | 说明 | 页面 | 直链 |
|---|---|---|---|
| dubbed.srt | 配音版字幕（配音版时间轴） | [查看 / 下载](da086b/17080185/dubbed.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/T6VHM/da086b/17080185/dubbed.srt) |
| 7 Serial Communication Technologies Explained UART, I²C, SPI, CAN, RS-485, Modbus & I²S - 英语字幕（转写）.en.srt | 原文字幕（转写）（原片时间轴） | [查看 / 下载](da086b/5fea3cf3/7%20Serial%20Communication%20Technologies%20Explained%20UART%2C%20I%C2%B2C%2C%20SPI%2C%20CAN%2C%20RS-485%2C%20Modbus%20%26%20I%C2%B2S%20-%20%E8%8B%B1%E8%AF%AD%E5%AD%97%E5%B9%95%EF%BC%88%E8%BD%AC%E5%86%99%EF%BC%89.en.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/T6VHM/da086b/5fea3cf3/7%20Serial%20Communication%20Technologies%20Explained%20UART%2C%20I%C2%B2C%2C%20SPI%2C%20CAN%2C%20RS-485%2C%20Modbus%20%26%20I%C2%B2S%20-%20%E8%8B%B1%E8%AF%AD%E5%AD%97%E5%B9%95%EF%BC%88%E8%BD%AC%E5%86%99%EF%BC%89.en.srt) |
| 7 Serial Communication Technologies Explained UART, I²C, SPI, CAN, RS-485, Modbus & I²S - 中英双语字幕.srt | 双语字幕（原片时间轴） | [查看 / 下载](da086b/dc6295b6/7%20Serial%20Communication%20Technologies%20Explained%20UART%2C%20I%C2%B2C%2C%20SPI%2C%20CAN%2C%20RS-485%2C%20Modbus%20%26%20I%C2%B2S%20-%20%E4%B8%AD%E8%8B%B1%E5%8F%8C%E8%AF%AD%E5%AD%97%E5%B9%95.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/T6VHM/da086b/dc6295b6/7%20Serial%20Communication%20Technologies%20Explained%20UART%2C%20I%C2%B2C%2C%20SPI%2C%20CAN%2C%20RS-485%2C%20Modbus%20%26%20I%C2%B2S%20-%20%E4%B8%AD%E8%8B%B1%E5%8F%8C%E8%AF%AD%E5%AD%97%E5%B9%95.srt) |

- 点「查看 / 下载」进入文件页面，再点右上角的下载按钮（↓）保存。
- 点「直链」会在浏览器里直接打开文本，右键「另存为」即可。
- 字幕是 UTF-8 编码，各文件的适用时间轴见上表说明，请匹配对应版本视频。

## 原视频章节

| 时间 | 章节 |
|---|---|
| 00:00 | Introduction |
| 01:05 | Serial vs Parallel Communication |
| 03:45 | UART Explained |
| 06:55 | I²C Explained |
| 10:05 | SPI Explained |
| 12:30 | CAN Bus Explained |
| 14:52 | RS-485 Explained |
| 17:49 | Modbus RTU Explained |
| 20:32 | I²S Explained |
| 22:56 | Choosing the Right Communication Protocol |
| 24:00 | Conclusion |

## 原视频简介

Learn 7 essential serial communication protocols used in ESP32 projects, embedded systems, electronics, and industrial automation. In this beginner-friendly tutorial, you'll understand how UART, I²C, SPI, CAN Bus, RS-485, Modbus RTU, and I²S work, how their signals travel, and when to use each interface.

---

视频内容版权归原作者所有，字幕仅供学习交流。

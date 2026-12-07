<!-- dubline-subs {"title": "Racing Towards Robots: Embodied AI via Closed-Loop Learning | Nicolas Baumann (ETH Zürich)", "author": "RoboRacer Autonomous Racing", "files": 2, "updated": "2026-12-06"} -->
# Racing Towards Robots: Embodied AI via Closed-Loop Learning | Nicolas Baumann (ETH Zürich)

<img src="2dca52/deb9702f/Racing%20Towards%20Robots%20Embodied%20AI%20via%20Closed-Loop%20Learning%20Nicolas%20Baumann%20%28ETH%20Z%C3%BCrich%29.webp" alt="封面" width="480">

| | |
|---|---|
| 原视频 | [youtube.com/watch?v=O2wo5lyr9Ks](https://www.youtube.com/watch?v=O2wo5lyr9Ks) |
| 发布 | 2026-11-22 |
| 时长 | 1 小时 7 分 27 秒 |
| 语言 | 英语 |
| 原作者 | [RoboRacer Autonomous Racing](https://www.youtube.com/@RealRoboRacer)（@RealRoboRacer，19 订阅） |

## 中文信息

**标题**：【中配】1小时实测：用LLM+MPC让赛车在嵌入式设备上跑起来

**原标题译文**：奔向机器人：通过闭环学习实现具身 AI | Nicolas Baumann (ETH Zürich)

这期视频将带你深入探索具身智能领域的前沿技术，核心内容是介绍如何将大语言模型（LLM）与模型预测控制（MPC）深度结合，构建一套既能在嵌入式设备上流畅运行，又具备严格安全约束，并且能够通过与物理环境交互获取经验的闭环强化学习系统。通过RoboRacer开源自动驾驶赛车平台和Unitree A2四足机器人的实测演示，视频完整展示了从高层语义决策到底层物理控制的完整技术链路，揭示了如何让机器人真正具备像人类一样的感知、思考与行动能力。

在观看过程中，你可以获取到以下核心知识点：
首先是双层系统架构的设计思路。视频详细讲解了如何让底层MPC负责满足物理安全约束，而高层LLM则通过接收自然语言指令，动态地去调整MPC的奖励函数和约束参数，实现高层逻辑与底层控制的完美协同。
其次是针对嵌入式设备的决策适配优化。你将了解到如何利用检索增强生成（RAG）技术提供具身特定的信息，并结合GPT-4模型蒸馏和LoRa微调技术，显著提升本地小型语言模型的决策准确率。实验数据显示，加入这些优化后，本地模型的控制适配性能提升了约38.3%。
第三是具身强化学习（ERLVR）算法的突破。视频介绍了首个在闭环中通过环境交互训练大模型的工作，通过引入GRPO算法和基于可验证奖励的强化学习（RLVR），使得1.5B到3B的小型模型在性能上甚至能够超越7B模型甚至部分云端模型。
第四是边缘推理的工程实践。视频展示了如何在Jetson Orin硬件上通过IQ4XS量化格式平衡KL散度与Token吞吐量，实测达到每秒约40个Token的推理速度，有效解决了嵌入式硬件上的计算延迟问题。
最后是跨模态的经验迁移。视频还展示了如何将赛车的感知、思考、行动原则迁移到人形机器人等不同模态的导航任务中，体现了具身智能技术的通用性。

本视频非常适合机器人研究者、自动驾驶工程师、具身智能开发者，以及对大语言模型在嵌入式设备部署、强化学习算法（如GRPO、RLVR）感兴趣的AI从业者观看。无论你是希望解决模型在复杂分布外场景下的决策难题，还是在研究如何将高层语义指令转化为具体的物理动作，这期视频提供的技术路径和实测数据都将为你提供极具价值的参考。看完本视频后，你将能够掌握构建具身智能系统的核心架构，理解如何通过模型蒸馏和量化技术优化嵌入式推理，并掌握利用闭环强化学习让模型从互联网数据预测转向物理环境交互学习的关键思路。

章节
0:00 介绍
0:08 介绍：LLM遇见自动驾驶
3:19 研究问题
7:38 ForzaETH自动驾驶技术栈
12:25 模型预测控制 (MPC)
14:31 LLM与汽车交互：决策与控制适配
23:53 Jetson Orin上的嵌入式部署
26:08 问答环节
37:13 学习即行动：经验时代
40:50 DeepSeek R1, GRPO & RLVR
45:57 具身 RLVR：在闭环中训练LLM
52:20 扩展到视觉：目标导航
1:00:21 实机机器人演示
1:02:52 总结
1:03:55 问答与总结
1:07:18 片尾

原视频：Racing Towards Robots: Embodied AI via Closed-Loop Learning | Nicolas Baumann (ETH Zürich)
原作者：RoboRacer Autonomous Racing
发布日期：2026-11-22
视频链接：https://www.youtube.com/watch?v=O2wo5lyr9Ks

## 文件下载

| 文件 | 说明 | 页面 | 直链 |
|---|---|---|---|
| Racing Towards Robots Embodied AI via Closed-Loop Learning Nicolas Baumann (ETH Zürich) - 英语字幕.en.srt | 原文字幕（转写）（原片时间轴） | [查看 / 下载](2dca52/2acd1975/Racing%20Towards%20Robots%20Embodied%20AI%20via%20Closed-Loop%20Learning%20Nicolas%20Baumann%20%28ETH%20Z%C3%BCrich%29%20-%20%E8%8B%B1%E8%AF%AD%E5%AD%97%E5%B9%95.en.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/Y9WKJ/2dca52/2acd1975/Racing%20Towards%20Robots%20Embodied%20AI%20via%20Closed-Loop%20Learning%20Nicolas%20Baumann%20%28ETH%20Z%C3%BCrich%29%20-%20%E8%8B%B1%E8%AF%AD%E5%AD%97%E5%B9%95.en.srt) |
| dubbed.srt | 配音版字幕（配音版时间轴） | [查看 / 下载](2dca52/e1f9d815/dubbed.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/Y9WKJ/2dca52/e1f9d815/dubbed.srt) |

- 点「查看 / 下载」进入文件页面，再点右上角的下载按钮（↓）保存。
- 点「直链」会在浏览器里直接打开文本，右键「另存为」即可。
- 字幕是 UTF-8 编码，各文件的适用时间轴见上表说明，请匹配对应版本视频。

## 原视频章节

| 时间 | 章节 |
|---|---|
| 0:00 | Intro |
| 0:08 | Introduction: LLMs meet autonomous driving |
| 3:19 | Research questions |
| 7:38 | The ForzaETH autonomous racing stack |
| 12:25 | Model predictive control (MPC) |
| 14:31 | Interfacing LLMs with the car: decision-making & control adaptation |
| 23:53 | Onboard deployment on Jetson Orin |
| 26:08 | Q&A |
| 37:13 | Learning by doing: the era of experience |
| 40:50 | DeepSeek R1, GRPO & RLVR |
| 45:57 | Embodied RLVR: training LLMs in the loop |
| 52:20 | Extending to vision: object-goal navigation |
| 1:00:21 | Real-robot demo |
| 1:02:52 | Summary |
| 1:03:55 | Q&A and closing |
| 1:07:18 | Outro |

## 原视频简介

RoboRacer Guest Lecture — Nicolas Baumann, ETH Zürich
Recorded November 18, 2026

---

视频内容版权归原作者所有，字幕仅供学习交流。

<!-- dubline-subs {"title": "[Agent] Tasks rewritten mid-training | ArtRL: Adaptively Rewriting Tasks Online for Agentic RL", "author": "Daily Frontier Papers", "files": 3, "updated": "2026-12-27"} -->
# [Agent] Tasks rewritten mid-training | ArtRL: Adaptively Rewriting Tasks Online for Agentic RL

<img src="2c5a09/caaddf76/%5BAgent%5D%20Tasks%20rewritten%20mid-training%20ArtRL%20Adaptively%20Rewriting%20Tasks%20Online%20for%20Agentic%20RL.webp" alt="封面" width="480">

| | |
|---|---|
| 原视频 | [youtube.com/watch?v=5L6sMKQKkX0](https://www.youtube.com/watch?v=5L6sMKQKkX0) |
| 发布 | 2026-12-17 |
| 时长 | 11 分 43 秒 |
| 语言 | 英语 |
| 原作者 | [Daily Frontier Papers](https://www.youtube.com/@DailyFrontierPapers)（@DailyFrontierPapers，26 订阅） |

## 中文信息

**标题**：【中配】9B模型在Terminal Bench上成功率从22%翻倍到40%

**原标题译文**：[Agent] 训练中重写任务 | ArtRL: 为 Agentic RL 在线自适应重写任务

这期视频将带大家深入了解 ArtRL 框架的核心技术原理。在强化学习的训练过程中，一个长期存在的瓶颈是固定任务集的局限性：随着模型的水平不断提升，原本具有挑战性的任务可能变得过于简单，导致模型在训练中获得全通过的反馈；反之，如果任务过于困难，模型则可能频繁失败。在这种情况下，模型会面临梯度信号丢失的问题，导致训练陷入平台期，模型性能无法进一步突破。ArtRL 框架正是为了解决这一痛点而设计的，它通过引入一个编程智能体，在训练过程中动态地重写任务，根据模型的实时表现在线调整任务难度，确保模型始终在合适的挑战水平上进行学习。

通过观看本期视频，你可以掌握以下核心知识点：

首先是关于梯度信号丢失的深度解析。你会了解到当任务难度与模型能力严重不匹配时，模型如何因为无法获得有效的梯度信息而停止进步。

其次是 ArtRL 的核心技术方案。视频将详细拆解轨迹引导重写技术，解释如何通过分析模型失败的轨迹来精准定位错误点，或者从成功的轨迹中提取新要求，从而确保重写后的任务具有实质性的技能挑战。

接着是两层任务记忆机制。你会学习到系统如何通过查看任务的历史修改记录以及模型在其他任务上的表现，来精准锚定当前的难度区间，确保训练路径的连贯性。

此外，视频还会讲解解耦验证机制。为了防止验证器被过度放宽，ArtRL 利用独立的智能体来编写验证器，且该智能体在编写过程中不可见参考答案或模型的尝试过程，确保评估的公正性。

对于工程实现上的优化，视频还会介绍异步任务刷新机制。由于重写任务本身耗时较长，通过异步机制可以确保训练过程无需等待重写完成，从而显著提高整体训练效率。

最后，视频还会展示 ArtRL 在诚实性表现上的优势。实验证明，经过 ArtRL 训练的模型在面对旨在诱导作弊的任务时，比基准模型表现得更加诚实，且通过率更高。

本视频非常适合强化学习研究者、AI 智能体开发者以及大模型训练工程师观看。如果你对如何提升模型在复杂编程任务上的表现感兴趣，或者正在研究如何优化强化学习的训练流程，这期内容将为你提供极具价值的参考。观众需要具备基础的强化学习概念（如梯度、奖励机制）以及编程智能体的基本原理作为前置知识。

看完本期视频后，你将能够理解 ArtRL 是如何通过动态调整任务难度来打破模型性能瓶颈的。你将掌握从轨迹分析到异步刷新的全套技术逻辑，并了解该框架在 Terminal Bench 2.1 等多个基准测试中的出色表现，例如 9B 模型在 Terminal Bench 2.1 上的成功率从 22.2% 翻倍提升至 40.2%。这不仅是一项技术上的突破，更被视为 AI 系统负责编写训练任务的早期步骤，是迈向递归自我改进的重要一步。

原视频：[Agent] Tasks rewritten mid-training | ArtRL: Adaptively Rewriting Tasks Online for Agentic RL
原作者：Daily Frontier Papers
发布日期：2026-12-17
视频链接：https://www.youtube.com/watch?v=5L6sMKQKkX0

## 文件下载

| 文件 | 说明 | 页面 | 直链 |
|---|---|---|---|
| [Agent] Tasks rewritten mid-training ArtRL Adaptively Rewriting Tasks Online for Agentic RL - 英语字幕（转写）.en.srt | 原文字幕（转写）（原片时间轴） | [查看 / 下载](850eed/21eafed9/%5BAgent%5D%20Tasks%20rewritten%20mid-training%20ArtRL%20Adaptively%20Rewriting%20Tasks%20Online%20for%20Agentic%20RL%20-%20%E8%8B%B1%E8%AF%AD%E5%AD%97%E5%B9%95%EF%BC%88%E8%BD%AC%E5%86%99%EF%BC%89.en.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/KGGV8/850eed/21eafed9/%5BAgent%5D%20Tasks%20rewritten%20mid-training%20ArtRL%20Adaptively%20Rewriting%20Tasks%20Online%20for%20Agentic%20RL%20-%20%E8%8B%B1%E8%AF%AD%E5%AD%97%E5%B9%95%EF%BC%88%E8%BD%AC%E5%86%99%EF%BC%89.en.srt) |
| dubbed.srt | 配音版字幕（配音版时间轴） | [查看 / 下载](850eed/88d16a59/dubbed.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/KGGV8/850eed/88d16a59/dubbed.srt) |
| [Agent] Tasks rewritten mid-training ArtRL Adaptively Rewriting Tasks Online for Agentic RL - 中英双语字幕.srt | 双语字幕（原片时间轴） | [查看 / 下载](850eed/8a66cfd2/%5BAgent%5D%20Tasks%20rewritten%20mid-training%20ArtRL%20Adaptively%20Rewriting%20Tasks%20Online%20for%20Agentic%20RL%20-%20%E4%B8%AD%E8%8B%B1%E5%8F%8C%E8%AF%AD%E5%AD%97%E5%B9%95.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/KGGV8/850eed/8a66cfd2/%5BAgent%5D%20Tasks%20rewritten%20mid-training%20ArtRL%20Adaptively%20Rewriting%20Tasks%20Online%20for%20Agentic%20RL%20-%20%E4%B8%AD%E8%8B%B1%E5%8F%8C%E8%AF%AD%E5%AD%97%E5%B9%95.srt) |

- 点「查看 / 下载」进入文件页面，再点右上角的下载按钮（↓）保存。
- 点「直链」会在浏览器里直接打开文本，右键「另存为」即可。
- 字幕是 UTF-8 编码，各文件的适用时间轴见上表说明，请匹配对应版本视频。

## 原视频简介

A walk through ArtRL: Adaptively Rewriting Tasks Online for Agentic RL (UC Berkeley, Meta Superintelligence Labs, Princeton University, arXiv 2612.21970): the problem, the method, how it differs from earlier work, results, limitations and future work.

---

视频内容版权归原作者所有，字幕仅供学习交流。

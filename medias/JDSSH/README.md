<!-- dubline-subs {"title": "Stanford CME295 Transformers & LLMs | Autumn 2026 | Lecture 4 - Reinforcement Learning with LLMs", "author": "Stanford Online", "files": 3, "updated": "2026-12-23"} -->
# Stanford CME295 Transformers & LLMs | Autumn 2026 | Lecture 4 - Reinforcement Learning with LLMs

<img src="507d76/dbeb41d2/Stanford%20CME295%20Transformers%20%26%20LLMs%20Autumn%202026%20Lecture%204%20-%20Reinforcement%20Learning%20with%20LLMs.webp" alt="封面" width="480">

| | |
|---|---|
| 原视频 | [youtube.com/watch?v=3Vaj0Oka_t4](https://www.youtube.com/watch?v=3Vaj0Oka_t4) |
| 发布 | 2026-10-19 |
| 时长 | 1 小时 43 分 26 秒 |
| 语言 | 英语 |
| 原作者 | [Stanford Online](https://www.youtube.com/@stanfordonline)（@stanfordonline，约 139 万订阅） |

## 中文信息

**标题**：【中配】1 小时 43 分钟，深度拆解 LLM 强化学习核心原理

**原标题译文**：Stanford CME295 Transformers & LLMs | 2026秋季 | 第4讲 - 使用LLMs进行强化学习

本期视频将带你深度拆解强化学习（RL）在大型语言模型（LLM）训练中的核心原理。我们将从基础的策略梯度数学推导出发，逐步深入到目前主流的 PPO 和 GRPO 算法，并重点探讨如何通过在策略蒸馏（On-policy Distillation）来解决强化学习中常见的信用分配和奖励作弊等核心技术难题。

通过本视频的学习，你可以掌握以下具体知识点：
首先是 LLM 强化学习的映射关系，包括如何将模型视为智能体，将输入视为状态，将采样 Token 视为动作，并将输出概率分布视为策略。
其次是策略梯度的数学推导，包括目标函数梯度公式的逻辑，以及如何利用重要性采样（Importance Sampling）来解决 Rollout 生成开销大且无法并行的问题。
接着是 PPO 算法的核心机制，包括如何通过最大化优势（Advantage）来降低方差，并利用比例裁剪和 KL 惩罚项来约束模型更新幅度。
此外，视频还会对比 GRPO 与 PPO 的原理，分析 GRPO 如何通过组内奖励平均值省去价值模型的开销，并讨论其导致的输出长度偏差等数学缺陷。
最后是关于在策略蒸馏（OPD）的方案，学习如何利用下一 Token 预测提供稠密监督信号，以及 OPSD 无策略自蒸馏和多教师蒸馏等变体。

本视频非常适合机器学习研究人员、AI 工程师，以及对大模型对齐（Alignment）和强化学习感兴趣的开发者观看。观看前建议具备基础的微积分梯度推导、概率论（如重要性采样、KL 散度）以及深度学习基础知识（如 Transformer 架构、交叉熵损失）。看完本视频后，你将能够从数学原理层面理解大模型对齐的核心逻辑，掌握主流强化学习算法的优缺点，并学会利用在策略蒸馏等替代方案来优化模型训练效果。

章节
00:00:00 Introduction
00:06:35 RL setup
00:09:32 Reward design
00:12:23 Policy gradient
00:17:12 Derivation of the gradient
00:23:50 REINFORCE
00:25:51 Importance sampling ratio
00:33:22 Challenges of policy gradients
00:40:34 Proximal Policy Optimization (PPO)
00:42:49 Value function and advantage
00:51:16 Policy ratio
00:53:03 Ratio clipping
00:57:45 KL Penalty
00:59:48 Connection with DPO
01:07:29 Group Relative Policy Optimization (GRPO)
01:09:42 Comparison of GRPO and PPO
01:18:25 Limitations of GRPO
01:22:41 DAPO, Dr. GRPO
01:25:17 On-Policy Distillation (OPD)
01:39:32 Self (OPSD) and Multi-Teacher (OPD) variants

原视频：Stanford CME295 Transformers & LLMs | Autumn 2026 | Lecture 4 - Reinforcement Learning with LLMs
原作者：Stanford Online
发布日期：2026-10-19
视频链接：https://www.youtube.com/watch?v=3Vaj0Oka_t4

## 文件下载

| 文件 | 说明 | 页面 | 直链 |
|---|---|---|---|
| dubbed.srt | 配音版字幕（配音版时间轴） | [查看 / 下载](07c0fe/3e8d88a5/dubbed.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/JDSSH/07c0fe/3e8d88a5/dubbed.srt) |
| Stanford CME295 Transformers & LLMs Autumn 2026 Lecture 4 - Reinforcement Learning with LLMs - 中英双语字幕.srt | 双语字幕（原片时间轴） | [查看 / 下载](07c0fe/40307ed2/Stanford%20CME295%20Transformers%20%26%20LLMs%20Autumn%202026%20Lecture%204%20-%20Reinforcement%20Learning%20with%20LLMs%20-%20%E4%B8%AD%E8%8B%B1%E5%8F%8C%E8%AF%AD%E5%AD%97%E5%B9%95.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/JDSSH/07c0fe/40307ed2/Stanford%20CME295%20Transformers%20%26%20LLMs%20Autumn%202026%20Lecture%204%20-%20Reinforcement%20Learning%20with%20LLMs%20-%20%E4%B8%AD%E8%8B%B1%E5%8F%8C%E8%AF%AD%E5%AD%97%E5%B9%95.srt) |
| Stanford CME295 Transformers & LLMs Autumn 2026 Lecture 4 - Reinforcement Learning with LLMs - 英语字幕（转写）.en.srt | 原文字幕（转写）（原片时间轴） | [查看 / 下载](07c0fe/6ef4b0cf/Stanford%20CME295%20Transformers%20%26%20LLMs%20Autumn%202026%20Lecture%204%20-%20Reinforcement%20Learning%20with%20LLMs%20-%20%E8%8B%B1%E8%AF%AD%E5%AD%97%E5%B9%95%EF%BC%88%E8%BD%AC%E5%86%99%EF%BC%89.en.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/JDSSH/07c0fe/6ef4b0cf/Stanford%20CME295%20Transformers%20%26%20LLMs%20Autumn%202026%20Lecture%204%20-%20Reinforcement%20Learning%20with%20LLMs%20-%20%E8%8B%B1%E8%AF%AD%E5%AD%97%E5%B9%95%EF%BC%88%E8%BD%AC%E5%86%99%EF%BC%89.en.srt) |

- 点「查看 / 下载」进入文件页面，再点右上角的下载按钮（↓）保存。
- 点「直链」会在浏览器里直接打开文本，右键「另存为」即可。
- 字幕是 UTF-8 编码，各文件的适用时间轴见上表说明，请匹配对应版本视频。

## 原视频章节

| 时间 | 章节 |
|---|---|
| 00:00:00 | Introduction |
| 00:06:35 | RL setup |
| 00:09:32 | Reward design |
| 00:12:23 | Policy gradient |
| 00:17:12 | Derivation of the gradient |
| 00:23:50 | REINFORCE |
| 00:25:51 | Importance sampling ratio |
| 00:33:22 | Challenges of policy gradients |
| 00:40:34 | Proximal Policy Optimization (PPO) |
| 00:42:49 | Value function and advantage |
| 00:51:16 | Policy ratio |
| 00:53:03 | Ratio clipping |
| 00:57:45 | KL Penalty |
| 00:59:48 | Connection with DPO |
| 01:07:29 | Group Relative Policy Optimization (GRPO) |
| 01:09:42 | Comparison of GRPO and PPO |
| 01:18:25 | Limitations of GRPO |
| 01:22:41 | DAPO, Dr. GRPO |
| 01:25:17 | On-Policy Distillation (OPD) |
| 01:39:32 | Self (OPSD) and Multi-Teacher (OPD) variants |

## 原视频简介

For more information about Stanford’s graduate programs, visit: 
https://stanford.io/grad-ed-cme295-A2026

---

视频内容版权归原作者所有，字幕仅供学习交流。

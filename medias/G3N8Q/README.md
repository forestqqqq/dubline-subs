<!-- dubline-subs {"title": "Cosmos-Latent-Policy (NVIDIA): 5× Faster Robots Without Video Rendering", "author": "daily paper study", "files": 3, "updated": "2026-12-27"} -->
# Cosmos-Latent-Policy (NVIDIA): 5× Faster Robots Without Video Rendering

<img src="276018/f9f0abb2/Cosmos-Latent-Policy%20%28NVIDIA%29%205%C3%97%20Faster%20Robots%20Without%20Video%20Rendering.webp" alt="封面" width="480">

| | |
|---|---|
| 原视频 | [youtube.com/watch?v=GcnG58M6sNE](https://www.youtube.com/watch?v=GcnG58M6sNE) |
| 发布 | 2026-12-18 |
| 时长 | 5 分 41 秒 |
| 语言 | 英语 |
| 原作者 | [daily paper study](https://www.youtube.com/@dailypaperstudy)（@dailypaperstudy，1 订阅） |

## 中文信息

**标题**：【中配】5倍加速！NVIDIA新技术让机器人无需渲染视频即可获取物理规律

**原标题译文**：Cosmos-Latent-Policy (NVIDIA)：无需视频渲染即可实现 5 倍更快的机器人

这期视频将带你深入了解 NVIDIA 等机构最新提出的 Cosmos-Latent-Policy 技术。在当前的具身智能研究中，传统的视频世界动作模型（Video WAMs）往往因为需要渲染复杂的视频帧而导致推理速度缓慢且计算成本高昂。而本期视频的核心内容就是介绍如何突破这一瓶颈：通过一个仅包含 100 万参数的潜空间网关，让机器人能够直接从视频基础模型中提取物理规律，从而在完全不需要生成任何视频帧的情况下，实现比传统模型快 5 倍的动作预测速度。

通过观看本期视频，你可以掌握以下核心知识点：
首先是该技术的底层逻辑转变，即机器人不再需要去渲染一段动作电影，而是通过潜空间网关直接获取动作指令，此时视频模型的核心作用是提供物理直觉，例如物体掉落、碰撞等物理规律的预判。
其次是架构上的创新，视频将详细拆解仅由 256 个可学习查询组成的潜空间网关，它作为冻结的推理器和生成器之间的唯一信息通道，极大地简化了模型结构。
接着是核心的两阶段训练法：第一阶段在冻结状态下训练网关以捕捉流匹配视频损失，第二阶段则抛弃视频生成器，转而训练 1.3B 参数的轻量化动作专家。
此外，你还将了解到该模型在数据支撑上的强大实力，包括利用包含 284 万个视频片段（约 3000 小时）和 20 万个机器人模拟回合的庞大训练集，涵盖了网络素材、第一人称视频及机器人片段。
视频还会展示具体的性能指标，包括推理速度提升至 240 毫秒的飞跃，以及在 Libero 和 SimplerNV 等基准测试中超越对比模型的表现。
最后，视频还会客观讨论模型的局限性，包括在极端随机场景下的表现以及高昂的基础设施成本。

本期视频非常适合机器人研究人员、AI 模型开发者，以及关注具身智能领域的从业者观看。如果你是需要了解如何优化视频生成模型以应用于实时机器人控制的工程师，这期视频提供的技术细节也将对你的工作极具参考价值。

看完本期视频后，你将能够清晰理解 Cosmos-Latent-Policy 的技术架构，掌握如何利用潜空间网关提取物理先验的思路。你将学会如何通过两阶段训练法来构建高效的动作专家模型，并能够理解模型在真实 UR7e 机器人上的实测表现，包括在圆环套入销钉等精细任务中的成功率。通过学习这些内容，你将能够掌握如何平衡模型性能与推理速度，为开发更快速、更智能的机器人控制系统提供理论支撑和技术灵感。

章节
00:00 无需渲染即可行动
00:28 视频世界动作模型的成本
00:57 100万参数的潜空间网关
01:31 第一阶段想象，第二阶段行动
02:06 284万片段与20万个回合
02:40 更小、更便宜、快5倍
03:17 模拟基准测试与运动探测
03:57 在真实UR7e机器人上的81%成功率
04:30 诚实的局限性分析
05:11 今日核心总结

原视频：Cosmos-Latent-Policy (NVIDIA): 5× Faster Robots Without Video Rendering
原作者：daily paper study
发布日期：2026-12-18
视频链接：https://www.youtube.com/watch?v=GcnG58M6sNE

## 文件下载

| 文件 | 说明 | 页面 | 直链 |
|---|---|---|---|
| Cosmos-Latent-Policy (NVIDIA) 5× Faster Robots Without Video Rendering - 中英双语字幕.srt | 双语字幕（原片时间轴） | [查看 / 下载](3acdae/695e9763/Cosmos-Latent-Policy%20%28NVIDIA%29%205%C3%97%20Faster%20Robots%20Without%20Video%20Rendering%20-%20%E4%B8%AD%E8%8B%B1%E5%8F%8C%E8%AF%AD%E5%AD%97%E5%B9%95.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/G3N8Q/3acdae/695e9763/Cosmos-Latent-Policy%20%28NVIDIA%29%205%C3%97%20Faster%20Robots%20Without%20Video%20Rendering%20-%20%E4%B8%AD%E8%8B%B1%E5%8F%8C%E8%AF%AD%E5%AD%97%E5%B9%95.srt) |
| dubbed.srt | 配音版字幕（配音版时间轴） | [查看 / 下载](3acdae/6a75acf3/dubbed.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/G3N8Q/3acdae/6a75acf3/dubbed.srt) |
| Cosmos-Latent-Policy (NVIDIA) 5× Faster Robots Without Video Rendering - 英语字幕（转写）.en.srt | 原文字幕（转写）（原片时间轴） | [查看 / 下载](3acdae/d88216e6/Cosmos-Latent-Policy%20%28NVIDIA%29%205%C3%97%20Faster%20Robots%20Without%20Video%20Rendering%20-%20%E8%8B%B1%E8%AF%AD%E5%AD%97%E5%B9%95%EF%BC%88%E8%BD%AC%E5%86%99%EF%BC%89.en.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/G3N8Q/3acdae/d88216e6/Cosmos-Latent-Policy%20%28NVIDIA%29%205%C3%97%20Faster%20Robots%20Without%20Video%20Rendering%20-%20%E8%8B%B1%E8%AF%AD%E5%AD%97%E5%B9%95%EF%BC%88%E8%BD%AC%E5%86%99%EF%BC%89.en.srt) |

- 点「查看 / 下载」进入文件页面，再点右上角的下载按钮（↓）保存。
- 点「直链」会在浏览器里直接打开文本，右键「另存为」即可。
- 字幕是 UTF-8 编码，各文件的适用时间轴见上表说明，请匹配对应版本视频。

## 原视频章节

| 时间 | 章节 |
|---|---|
| 00:00 | Act Without Rendering |
| 00:28 | The Cost of Video WAMs |
| 00:57 | A 1M-Param Latent Gateway |
| 01:31 | Stage 1 Imagine, Stage 2 Act |
| 02:06 | 2.84M Clips & 203k Episodes |
| 02:40 | Smaller, Cheaper, 5× Faster |
| 03:17 | Sim Benchmarks & Motion Probe |
| 03:57 | 81% on a Real UR7e Robot |
| 04:30 | Honest Limitations |
| 05:11 | Today's Takeaway |

## 原视频简介

Cosmos-Latent-Policy (NVIDIA, NTU, PKU) distills Cosmos3-Nano's video physics through a 1.05M latent gateway, then drops the video generator completely. The 9B policy acts 5x faster (240 ms) than its 16B base WAM and hits 81.0% on real UR7e tasks.

---

视频内容版权归原作者所有，字幕仅供学习交流。

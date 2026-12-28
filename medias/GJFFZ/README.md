<!-- dubline-subs {"title": "System Design Course – APIs, Databases, Caching, CDNs, Load Balancing & Production Infra", "author": "freeCodeCamp.org", "files": 3, "updated": "2026-12-27"} -->
# System Design Course – APIs, Databases, Caching, CDNs, Load Balancing & Production Infra

<img src="8b106d/67ea4e5d/System%20Design%20Course%20%E2%80%93%20APIs%2C%20Databases%2C%20Caching%2C%20CDNs%2C%20Load%20Balancing%20%26%20Production%20Infra.webp" alt="封面" width="480">

| | |
|---|---|
| 原视频 | [youtube.com/watch?v=C842vFY5kRo](https://www.youtube.com/watch?v=C842vFY5kRo) |
| 发布 | 2026-04-16 |
| 时长 | 2 小时 5 分 22 秒 |
| 语言 | 英语 |
| 原作者 | [freeCodeCamp.org](https://www.youtube.com/@freecodecamp)（@freecodecamp，约 1200 万订阅） |

## 中文信息

**标题**：【中配】2 小时从单机架构到生产级分布式系统全解析

**原标题译文**：系统设计课程 – APIs、数据库、缓存、CDN、负载均衡与生产基础设施

这期视频的核心目标是帮助处于职业成长期、希望从单纯的业务逻辑开发转向系统架构设计的软件工程师，系统性地梳理从单机架构演进到生产级分布式系统的全路径。作为一名中级开发人员，如果你经常面临系统性能瓶颈、高并发压力或复杂的权限管理难题，本视频将带你跳出代码细节的桎梏，从高层架构决策的角度出发，深入探讨如何构建高可用、可扩展且安全的生产就绪系统。

在视频中，我们将深入剖析分布式架构的核心基石。首先是数据库选型的深度权衡，我们将对比SQL数据库（如PostgreSQL、MySQL）提供的强一致性与ACID特性，以及NoSQL数据库（如MongoDB、Cassandra、Redis）在处理非结构化数据、低延迟需求和高扩展性方面的优势。接着，我们将探讨系统扩展的两大核心策略：垂直扩展与水平扩展的优劣对比，并以此引出负载均衡机制。我们将深度解析包括轮询、最少连接、最低响应时间、IP哈希、加权算法、地理位置算法以及一致性哈希在内的多种负载均衡算法原理，并涵盖健康检查等关键实现方式。

此外，视频还将涵盖现代互联网架构中至关重要的API设计与通信协议。我们将对比RESTful资源建模规范与GraphQL查询逻辑的差异，并根据不同业务场景选择合适的传输协议，包括基础的HTTP/HTTPS、用于实时双向通信的WebSockets、用于异步消息传递的AMQP，以及面向高性能微服务的gRPC。在网络传输层，我们也会回顾TCP与UDP的本质区别。

安全与身份验证是生产级系统的最后一道防线。本视频将详细讲解Session与JWT令牌认证的优劣对比，深入剖析OAuth 2.0与OpenID Connect的区别，并对比RBAC（基于角色）与ABAC（基于属性）等授权模型。最后，我们将汇总一系列实用的安全防御技术，包括速率限制（Rate Limiting）、CORS跨域策略、WAF防火墙、VPN、防范SQL/NoSQL注入、CSRF及XSS攻击等核心手段。

本视频非常适合具备基础编程能力、熟悉HTTP基础协议以及有一定数据库操作经验的中级开发人员观看。通过这2小时的系统学习，你将能够掌握从单纯写代码到掌握高层架构决策的转变，学会如何在不同技术栈之间进行权衡设计，并最终具备构建可扩展、高可用分布式系统的核心能力，为向高级工程师或架构师的转型打下坚实的技术基础。

章节
0:00:00 介绍
0:03:05 单服务器设置
0:07:12 数据库：SQL, NoSQL, 图数据库
0:13:32 垂直与水平扩展
0:16:22 负载均衡
0:25:08 健康检查
0:28:00 单点故障 (SPOF)
0:31:01 API 设计
0:47:17 API 协议
0:59:10 传输层：TCP, UDP
1:04:22 RESTful APIs
1:19:04 GraphQL
1:24:52 身份验证
1:45:51 授权
1:57:02 安全防护

原视频：System Design Course – APIs, Databases, Caching, CDNs, Load Balancing & Production Infra
原作者：freeCodeCamp.org
发布日期：2026-04-16
视频链接：https://www.youtube.com/watch?v=C842vFY5kRo

## 文件下载

| 文件 | 说明 | 页面 | 直链 |
|---|---|---|---|
| System Design Course – APIs, Databases, Caching, CDNs, Load Balancing & Production Infra - 中英双语字幕.srt | 双语字幕（原片时间轴） | [查看 / 下载](559cfe/06478175/System%20Design%20Course%20%E2%80%93%20APIs%2C%20Databases%2C%20Caching%2C%20CDNs%2C%20Load%20Balancing%20%26%20Production%20Infra%20-%20%E4%B8%AD%E8%8B%B1%E5%8F%8C%E8%AF%AD%E5%AD%97%E5%B9%95.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/GJFFZ/559cfe/06478175/System%20Design%20Course%20%E2%80%93%20APIs%2C%20Databases%2C%20Caching%2C%20CDNs%2C%20Load%20Balancing%20%26%20Production%20Infra%20-%20%E4%B8%AD%E8%8B%B1%E5%8F%8C%E8%AF%AD%E5%AD%97%E5%B9%95.srt) |
| dubbed.srt | 配音版字幕（配音版时间轴） | [查看 / 下载](559cfe/4add81d5/dubbed.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/GJFFZ/559cfe/4add81d5/dubbed.srt) |
| System Design Course – APIs, Databases, Caching, CDNs, Load Balancing & Production Infra - 英语字幕（转写）.en.srt | 原文字幕（转写）（原片时间轴） | [查看 / 下载](559cfe/fa2f4fa8/System%20Design%20Course%20%E2%80%93%20APIs%2C%20Databases%2C%20Caching%2C%20CDNs%2C%20Load%20Balancing%20%26%20Production%20Infra%20-%20%E8%8B%B1%E8%AF%AD%E5%AD%97%E5%B9%95%EF%BC%88%E8%BD%AC%E5%86%99%EF%BC%89.en.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/GJFFZ/559cfe/fa2f4fa8/System%20Design%20Course%20%E2%80%93%20APIs%2C%20Databases%2C%20Caching%2C%20CDNs%2C%20Load%20Balancing%20%26%20Production%20Infra%20-%20%E8%8B%B1%E8%AF%AD%E5%AD%97%E5%B9%95%EF%BC%88%E8%BD%AC%E5%86%99%EF%BC%89.en.srt) |

- 点「查看 / 下载」进入文件页面，再点右上角的下载按钮（↓）保存。
- 点「直链」会在浏览器里直接打开文本，右键「另存为」即可。
- 字幕是 UTF-8 编码，各文件的适用时间轴见上表说明，请匹配对应版本视频。

## 原视频章节

| 时间 | 章节 |
|---|---|
| 0:00:00 | Introduction |
| 0:03:05 | Single Server Setup |
| 0:07:12 | Databases: SQL, NoSQL, Graph |
| 0:13:32 | Vertical vs Horizontal Scaling |
| 0:16:22 | Load Balancing |
| 0:25:08 | Health Checks |
| 0:28:00 | Single Point of Failure (SPOF) |
| 0:31:01 | API Design |
| 0:47:17 | API Protocols |
| 0:59:10 | Transport Layer: TCP, UDP |
| 1:04:22 | RESTful APIs |
| 1:19:04 | GraphQL |
| 1:24:52 | Authentication |
| 1:45:51 | Authorization |
| 1:57:02 | Security |

## 原视频简介

Level up your system design skills! This course progresses from foundational concepts to production-ready systems, covering databases, scaling, and load balancing. Learn practical techniques for building and securing APIs, including RESTful and GraphQL.

---

视频内容版权归原作者所有，字幕仅供学习交流。

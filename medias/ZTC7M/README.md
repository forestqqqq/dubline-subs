<!-- dubline-subs {"title": "I Read All 4,030 Lines of the MS-DOS Kernel. Here's How It Works", "author": "CompuStory", "files": 3, "updated": "2026-12-17"} -->
# I Read All 4,030 Lines of the MS-DOS Kernel. Here's How It Works

<img src="c1bafb/036feb0a/I%20Read%20All%204%2C030%20Lines%20of%20the%20MS-DOS%20Kernel.%20Here%27s%20How%20It%20Works.webp" alt="封面" width="480">

| | |
|---|---|
| 原视频 | [youtube.com/watch?v=8VWGaaG31g4](https://www.youtube.com/watch?v=8VWGaaG31g4) |
| 发布 | 2026-11-25 |
| 时长 | 37 分 27 秒 |
| 语言 | 英语 |
| 原作者 | [CompuStory](https://www.youtube.com/@TheCompuStory)（@TheCompuStory，961 订阅） |

## 中文信息

**标题**：【中配】4030行汇编代码，带你彻底看透MS-DOS内核

**原标题译文**：我读完了 MS-DOS 内核的所有 4,030 行代码，这是它的工作原理

这期视频将带你深入到计算机世界的底层最深处，通过深度解析 MS-DOS 1.25 版本中包含的 4,030 行汇编源码，全方位拆解从硬件启动、内核交互、文件系统逻辑到程序运行的完整操作系统底层原理。我们将不再仅仅停留在理论层面，而是直接面对核心代码，剖析每一个字节是如何驱动硬件、管理数据以及支撑起整个操作系统的。

通过本期视频的学习，你将掌握以下核心知识点：首先是内核架构的宏观布局，了解 MS-DOS 内核由九个功能模块组成，涵盖前门、文件、磁盘和启动等核心职能。其次是系统的启动机制，学习系统如何通过磁盘首扇区的引导加载程序，将 I/O System 和内核加载至内存并唤醒硬件。在硬件抽象方面，我们将解析内核如何不直接操作硬件，而是通过包含 15 个核心例程的 I/O System 作为唯一沟通通道。关于文件系统，你将学到文件如何被视为由簇组成的链表，以及如何通过文件分配表（FAT）来追踪位置。此外，视频还会详细讲解系统调用机制，即程序如何通过 INT 21h 中断向内核请求服务，以及内核如何根据功能号跳转至对应例程。在程序运行流程上，我们将拆解 Command.com 如何腾出内存空间、生成文件头并请求内核读取字节来启动程序。最后，我们还会涉及源码构建工具链，包括如何使用汇编器处理源文件，以及如何通过工具生成可执行文件。

本视频非常适合对操作系统底层原理、汇编语言或计算机架构感兴趣的开发者观看。同时，如果你是想要深入理解文件系统（FAT）、中断处理和内存管理的计算机科学学生，或者是对复古计算技术和 MS-DOS 历史感兴趣的爱好者，这期视频也将为你提供极具价值的视角。

看完这期视频后，你将能够建立起对操作系统底层逻辑的清晰认知。你将能够理解操作系统是如何与硬件打交道的，明白文件在磁盘上究竟是如何存储和管理的，并掌握程序从加载到运行的完整生命周期。通过对这 4,030 行代码的透视，你将获得从宏观架构到微观指令的全面视野，为进一步研究现代操作系统或深入钻研底层技术打下坚实的基础。

章节
0:00 MS-DOS 内部是什么？
0:48 内核源码：MSDOS.ASM 的 9 个部分
1:35 从源码到可启动的软盘
3:22 启动过程：ROM、引导加载程序、I/O 系统
4:36 FAT 文件系统如何工作
6:13 内核启动：内存、中断、自我覆盖代码
8:34 程序如何调用 DOS：INT 21h 与内核函数
10:37 加载 COMMAND.COM：打开、读取、文件控制块
12:51 键盘输入如何工作
15:47 COMMAND.COM 如何运行命令
17:36 DOS 如何加载并运行程序
21:49 目录如何工作：查找、删除、创建文件
24:56 DOS 如何读取文件：簇与 12 位 FAT
27:50 磁盘驱动：扇区、重试、错误、写入
29:59 屏幕输出与时钟
32:17 I/O 系统：MS-DOS 如何与硬件通信
33:47 源码的其余部分：汇编器、HEX2BIN、TRANS
36:30 回顾：一个命令从开始到结束的完整流程

原视频：I Read All 4,030 Lines of the MS-DOS Kernel. Here's How It Works
原作者：CompuStory
发布日期：2026-11-25
视频链接：https://www.youtube.com/watch?v=8VWGaaG31g4

## 文件下载

| 文件 | 说明 | 页面 | 直链 |
|---|---|---|---|
| I Read All 4,030 Lines of the MS-DOS Kernel. Here's How It Works - 中英双语字幕.srt | 双语字幕（原片时间轴） | [查看 / 下载](aa9c68/5f0e1d0f/I%20Read%20All%204%2C030%20Lines%20of%20the%20MS-DOS%20Kernel.%20Here%27s%20How%20It%20Works%20-%20%E4%B8%AD%E8%8B%B1%E5%8F%8C%E8%AF%AD%E5%AD%97%E5%B9%95.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/ZTC7M/aa9c68/5f0e1d0f/I%20Read%20All%204%2C030%20Lines%20of%20the%20MS-DOS%20Kernel.%20Here%27s%20How%20It%20Works%20-%20%E4%B8%AD%E8%8B%B1%E5%8F%8C%E8%AF%AD%E5%AD%97%E5%B9%95.srt) |
| I Read All 4,030 Lines of the MS-DOS Kernel. Here's How It Works - 英语字幕（转写）.en.srt | 原文字幕（转写）（原片时间轴） | [查看 / 下载](aa9c68/9ce5476c/I%20Read%20All%204%2C030%20Lines%20of%20the%20MS-DOS%20Kernel.%20Here%27s%20How%20It%20Works%20-%20%E8%8B%B1%E8%AF%AD%E5%AD%97%E5%B9%95%EF%BC%88%E8%BD%AC%E5%86%99%EF%BC%89.en.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/ZTC7M/aa9c68/9ce5476c/I%20Read%20All%204%2C030%20Lines%20of%20the%20MS-DOS%20Kernel.%20Here%27s%20How%20It%20Works%20-%20%E8%8B%B1%E8%AF%AD%E5%AD%97%E5%B9%95%EF%BC%88%E8%BD%AC%E5%86%99%EF%BC%89.en.srt) |
| dubbed.srt | 配音版字幕（配音版时间轴） | [查看 / 下载](aa9c68/f6871b0d/dubbed.srt) | [直链](https://github.com/forestqqqq/dubline-subs/raw/main/medias/ZTC7M/aa9c68/f6871b0d/dubbed.srt) |

- 点「查看 / 下载」进入文件页面，再点右上角的下载按钮（↓）保存。
- 点「直链」会在浏览器里直接打开文本，右键「另存为」即可。
- 字幕是 UTF-8 编码，各文件的适用时间轴见上表说明，请匹配对应版本视频。

## 原视频章节

| 时间 | 章节 |
|---|---|
| 0:00 | What's inside MS-DOS? |
| 0:48 | The kernel source code: 9 parts of MSDOS.ASM |
| 1:35 | From source code to a bootable floppy |
| 3:22 | The boot process: ROM, boot loader, I/O system |
| 4:36 | How the FAT file system works |
| 6:13 | Kernel start-up: memory, interrupts, self-overwriting code |
| 8:34 | How programs call DOS: INT 21h and the kernel functions |
| 10:37 | Loading COMMAND.COM: OPEN, READ, file control blocks |
| 12:51 | How keyboard input works |
| 15:47 | How COMMAND.COM runs a command |
| 17:36 | How DOS loads and runs a program |
| 21:49 | How the directory works: finding, deleting, creating files |
| 24:56 | How DOS reads a file: clusters and the 12-bit FAT |
| 27:50 | The disk driver: sectors, retries, errors, writing |
| 29:59 | Screen output and the clock |
| 32:17 | The I/O system: how MS-DOS talks to hardware |
| 33:47 | The rest of the source: assembler, HEX2BIN, TRANS |
| 36:30 | Recap: one command, start to finish |

## 原视频简介

The source (MIT licence): https://github.com/microsoft/MS-DOS/tree/main/v1.25/source

---

视频内容版权归原作者所有，字幕仅供学习交流。

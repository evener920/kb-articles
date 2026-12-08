---
title: "Inkwell：一款专注于写作体验的现代化Markdown编辑器"
source: "https://mp.weixin.qq.com/s?__biz=MzkzMDI3OTgyNw==&mid=2247494694&idx=1&sn=428b64617245064c2d480c636520a465&chksm=c3a9ba07e5eda8c6788cdd18c87581f9ff373de02a5d8db9c192b54ee1c2a69a364350fb7459#rd"
category: "未分类"
author: "SQL编程思想"
date: 2026-12-02
tags: []
notion: "https://www.notion.so/42efeb00ed728130afa0f315f90867ea"
---

# Inkwell：一款专注于写作体验的现代化Markdown编辑器
> 💡 备注属性未写入，可能是备注属性名称或者类型被修改了，建议将字段类型设置为 rich_text，可以在小程序-操作-修改文章数据库页面进行调整
> 💡 原文链接:[https://mp.weixin.qq.com/s?__biz=MzkzMDI3OTgyNw==&mid=2247494694&idx=1&sn=428b64617245064c2d480c636520a465&chksm=c3a9ba07e5eda8c6788cdd18c87581f9ff373de02a5d8db9c192b54ee1c2a69a364350fb7459#rd](https://mp.weixin.qq.com/s?__biz=MzkzMDI3OTgyNw%3D%3D&mid=2247494694&idx=1&sn=428b64617245064c2d480c636520a465&chksm=c3a9ba07e5eda8c6788cdd18c87581f9ff373de02a5d8db9c192b54ee1c2a69a364350fb7459#rd)
Inkwell 是一款专注于写作体验的现代化 Markdown 编辑器，强调本地优先、隐私保护、轻量化和跨平台体验。
![](assets/42efeb00ed728130-1.png)
Inkwell 采用 Rust + Tauri v2 框架开发，不开放源代码，但是可以免费使用（PDF、HTML 导出功能除外）。
### 功能特性
- • **跨平台支持**：Inkwell 支持在 Windows、macOS 和 Linux 等主流桌面操作系统上运行，同时保持一致的用户体验。
- • **Markdown 编辑与实时预览**：Inkwell 提供现代化的 Markdown 写作体验，采用编辑区与预览区联动的实时渲染模式，让用户在编写内容的同时即时查看最终排版效果。
![](assets/42efeb00ed728130-2.png)
它可以兼容 GitHub Flavored Markdown（GFM），支持标题、表格、任务清单、代码块、引用、图片、链接等常用语法，并且集成 30+ 语言代码高亮。
- • **Mermaid 图表**：Inkwell 内置对 Mermaid 的原生支持，允许用户直接在文档中使用文本语法创建和渲染各种图表，包括流程图（Flowchart）、时序图（Sequence Diagram）、类图（Class Diagram）、状态图（State Diagram）、ER 图和甘特图（Gantt Chart）等多种常见图表类型。
![](assets/42efeb00ed728130-3.png)
- • **LaTeX 数学公式**：Inkwell 内置 KaTeX 渲染引擎，为 Markdown 文档提供完整的 LaTeX 数学公式支持，既能编写行内公式，也能创建复杂的块级数学表达式。
- • **工作区管理**：用户可以直接打开本地文件夹作为工作区，在统一界面中浏览、创建、编辑和组织多个 Markdown 文档。通过内置的文件树导航、最近文件记录和会话恢复功能，能够快速切换不同文档并保持连续的工作状态。
- • **专注模式**：提供专为沉浸式写作设计的专注模式，开启后可隐藏文件树、工具栏、菜单等与当前创作无关的界面元素，仅保留核心编辑区域，让用户将注意力集中在内容本身而非工具操作上。
![](assets/42efeb00ed728130-4.png)
- • **打字机模式**：Inkwell 内置打字机模式，通过自动保持当前编辑行位于屏幕中央区域，让光标始终处于最舒适的视觉焦点位置。
- • **图片与媒体支持**：提供便捷的图片与媒体处理能力，支持通过剪贴板直接粘贴图片、拖拽插入图片到 Markdown 文档，以及自动处理较大的图像资源，简化了文档创作流程。
- • **模板系统**：内置多种常用文档模板，覆盖会议记录（Meeting Notes）、日记（Daily Journal）、博客文章（Blog Post）、项目计划（Project Plan）和技术文档（Technical Document）等典型写作场景，帮助用户快速创建结构化内容。
![](assets/42efeb00ed728130-5.png)
- • **导出功能（付费）**：提供面向专业文档发布场景的导出能力，支持将 Markdown 内容转换为高质量的 PDF 和 HTML 格式。
- • **命令面板**：用户可通过快捷键快 Ctrl+K 速唤出统一的操作入口，以键盘驱动方式执行各种编辑和管理任务。
![](assets/42efeb00ed728130-6.png)
- • **高性能**：相比传统基于 Electron 的 Markdown 编辑器，能够显著降低内存占用、缩小安装包体积并且提升启动速度（小于 1 s）。
### 下载安装
Inkwell 官方网站提供了下载链接：
https://inkwell.4worlds.dev/download 
![](assets/42efeb00ed728130-7.png)
选择对应操作系统文件进行下载，解压后直接运行 inkwell.exe（Windows）：
![](assets/42efeb00ed728130-8.png)
新建文档或者打开已有 Markdown 文件/文件夹进行编辑。

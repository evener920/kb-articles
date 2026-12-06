---
title: "Notion、Jira、Miro三合一？开源神器Flowplan一次搞定知识库、项目管理和白板"
source: "https://mp.weixin.qq.com/s?__biz=MzkzMDI3OTgyNw==&mid=2247494572&idx=1&sn=ffc42cf3414b45a875b2d7577f199ace&chksm=c39ba6b72c2f787f12d942cb9ccb9851aaf468650675f013900959431ff53a8b1650e8a749ff#rd"
category: "未分类"
author: "SQL编程思想"
date: 2026-11-19
tags: []
notion: "https://www.notion.so/42efeb00ed7281b9a576e535b00ace2e"
---

# Notion、Jira、Miro三合一？开源神器Flowplan一次搞定知识库、项目管理和白板
> 💡 备注属性未写入，可能是备注属性名称或者类型被修改了，建议将字段类型设置为 rich_text，可以在小程序-操作-修改文章数据库页面进行调整
> 💡 原文链接:[https://mp.weixin.qq.com/s?__biz=MzkzMDI3OTgyNw==&mid=2247494572&idx=1&sn=ffc42cf3414b45a875b2d7577f199ace&chksm=c39ba6b72c2f787f12d942cb9ccb9851aaf468650675f013900959431ff53a8b1650e8a749ff#rd](https://mp.weixin.qq.com/s?__biz=MzkzMDI3OTgyNw%3D%3D&mid=2247494572&idx=1&sn=ffc42cf3414b45a875b2d7577f199ace&chksm=c39ba6b72c2f787f12d942cb9ccb9851aaf468650675f013900959431ff53a8b1650e8a749ff#rd)
Flowplan 是一个新兴的开源团队协作与知识管理平台，它将文档、数据库、白板、项目管理、团队协作和个人日记整合到统一工作空间中，同时提供自托管能力，强调隐私保护、轻量部署以及实时协作。
![](assets/42efeb00ed7281b9-1.png)
Flowplan 项目主要采用 TypeScript 语言开发，遵循 AGPLv3 开源协议，代码托管在 GitHub：
https://github.com/yannicschuller/flowplan 
### 功能特性
- • **跨平台支持**：Flowplan 采用了现代 Web 应用架构，用户可以通过浏览器直接访问，无需依赖特定操作系统。同时，官方还维护了独立的桌面客户端（macOS、Windows、Linux、Android、iPhone & iPad），进一步增强了本地化使用体验。
- • **文档管理**：Flowplan 文档管理功能围绕现代化的块编辑器构建，用户可以在树状页面结构中组织内容，通过标题、表格、任务清单、代码块、公式、Mermaid 图表、多列布局、折叠块和同步块等丰富组件构建文档，并且支持 Markdown 快捷输入与嵌入式内容管理。
![](assets/42efeb00ed7281b9-2.png)
同时，文档具备实时协作编辑、评论批注、@提及、变更建议、版本历史和权限控制等能力。
- • **数据库模块**：Flowplan 数据库模块将传统数据管理与项目协作深度融合，允许用户以同一份数据在表格、看板、日历、时间线、图库、列表、图表和表单等多种视图之间自由切换，无需重复维护数据。
![](assets/42efeb00ed7281b9-3.png)
它还内置关系、汇总、公式、记录模板、周期任务、提醒和记录级权限控制等高级能力，既能构建项目管理、CRM、产品路线图和任务跟踪系统，也能作为轻量级的低代码业务数据库使用。
- • **白板工具**：提供无限画布，用户可以自由添加便签、图形、连接线、框架、图片和手绘内容，构建思维导图、流程图、BPMN 业务流程图、UML 架构图和 ERD 数据模型图，并且支持投票、计时器和演示模式等团队协作功能。
![](assets/42efeb00ed7281b9-4.png)
- • **日记系统**：系统可以自动为用户创建每日页面，并且支持自定义模板、情绪追踪、睡眠记录、运动统计等个人习惯管理功能；未完成的任务可以自动延续到下一天，帮助用户持续跟踪工作进展。同时提供连续打卡（Streak）、活动热力图（Heatmap）以及“On This Day”历史回顾功能，方便复盘个人成长与项目历程。
![](assets/42efeb00ed7281b9-5.png)
- • **仪表盘**：通过 Dashboard 将文档、数据库、任务、通知和近期活动集中展示在同一个工作空间中。用户进入系统后可以快速查看最近编辑的页面、待处理任务、团队动态、数据库记录以及个人日记内容，并且通过全局搜索快速定位所需信息。
![](assets/42efeb00ed7281b9-6.png)
- • **实时协作**：支持多人同时编辑文档、数据库和白板内容，并且通过实时光标显示让成员能够即时看到彼此的操作位置和编辑状态。
- • **工作流**：建立在文档、数据库、任务、表单和实时协作模块的深度联动之上，让团队能够在同一个工作空间中完成从需求收集、方案设计、任务分配到进度跟踪的完整流程。
![](assets/42efeb00ed7281b9-7.png)
- • **AI 功能**：Flowplan 支持可选的 AI 集成，支持 Ollama 本地大模型、OpenAI、Anthropic Claude、Google Gemini 以及兼容 OpenAI API 的服务。在功能层面，Flowplan 提供 AI 写作助手、内容总结、知识库问答、数据库智能分析、语义搜索、页面关联推荐和 AI Action 工作流等能力。
![](assets/42efeb00ed7281b9-8.png)
- • **身份认证与集成**：平台支持传统邮箱密码登录、基于 WebAuthn 的 Passkey 无密码认证，以及与企业身份系统集成的 OpenID Connect（OIDC） 单点登录（SSO），能够对接 Microsoft Entra ID、Keycloak、Auth0 等主流身份提供商。
同时，Flowplan 提供 API Token、Webhooks、SDK、浏览器扩展和 n8n 集成能力，方便与外部业务系统、自动化流程和第三方服务打通。在运维层面，还具备审计日志、会话管理、Prometheus 监控指标、S3 备份以及 Litestream 增量同步等企业级管理能力。
### 在线体验
Flowplan 官方提供了一个在线演示环境：
https://app.flowplan.org/demo 
![](assets/42efeb00ed7281b9-9.png)
### 本地部署
Flowplan 支持单容器运行，底层使用 SQLite，执行以下 Docker 命令即可快速进行快速部署：
```
docker run -d \
  --name flowplan \
  -p 3000:3000 \
  -v $(pwd)/data:/app/data \
  ghcr.io/yannicschuller/flowplan:latest
```
然后在浏览器中输入以下地址进行访问：
http://localhost:3000 
Flowplan 桌面和移动客户端下载地址如下：
https://flowplan.org/download 
![](assets/42efeb00ed7281b9-10.png)
选择对应操作系统文件进行下载，安装完成之后运行 Flowplan.exe（Windows）：
![](assets/42efeb00ed7281b9-11.png)
首次登录需要设置 Flowplan 实例地址，或者可以使用官方服务。
参考文档：https://docs.flowplan.org/en

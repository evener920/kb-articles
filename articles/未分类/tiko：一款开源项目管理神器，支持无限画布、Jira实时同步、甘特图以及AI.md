---
title: "tiko：一款开源项目管理神器，支持无限画布、Jira实时同步、甘特图以及AI"
source: "https://mp.weixin.qq.com/s?__biz=MzkzMDI3OTgyNw==&mid=2247494977&idx=1&sn=14c2bb823e226863888803efcea5b914&chksm=c3d222fa3a327ebc48732b8a3d622e43580bf5243b104ccd12167b7f332fc5452f08dd0a2dab#rd"
category: "未分类"
author: "SQL编程思想"
date: 2026-12-23
tags: []
notion: "https://www.notion.so/43ffeb00ed728154a0cbf90c0aad9312"
---

# tiko：一款开源项目管理神器，支持无限画布、Jira实时同步、甘特图以及AI
> 💡 备注属性未写入，可能是备注属性名称或者类型被修改了，建议将字段类型设置为 rich_text，可以在小程序-操作-修改文章数据库页面进行调整
> 💡 原文链接:[https://mp.weixin.qq.com/s?__biz=MzkzMDI3OTgyNw==&mid=2247494977&idx=1&sn=14c2bb823e226863888803efcea5b914&chksm=c3d222fa3a327ebc48732b8a3d622e43580bf5243b104ccd12167b7f332fc5452f08dd0a2dab#rd](https://mp.weixin.qq.com/s?__biz=MzkzMDI3OTgyNw%3D%3D&mid=2247494977&idx=1&sn=14c2bb823e226863888803efcea5b914&chksm=c3d222fa3a327ebc48732b8a3d622e43580bf5243b104ccd12167b7f332fc5452f08dd0a2dab#rd)
tiko 是一款开源、支持自托管的可视化任务管理工具，通过无限画布将 Jira、GitHub 等平台中的任务转换为实时更新的卡片，让项目管理更加直观灵活。
![](assets/43ffeb00ed728154-1.png)
tiko 项目主要采用 TypeScript 语言开发，后端使用 PostgreSQL 存储数据，遵循 AGPLv3 开源协议，代码托管在 GitHub：
https://github.com/tiko-run/tiko 
### 功能特性
- • **跨平台部署**：tiko 支持 Windows、macOS 和 Linux 平台部署，基于 Docker 容器化技术，提供一键安装脚本和 Docker Compose 部署方式，无需复杂配置即可快速搭建运行环境。
- • **无限画布任务管理**：tiko 打破了传统任务列表和看板的布局限制，提供灵活的无限画布，让用户能够通过拖拽自由排列、组织和管理任务卡片。
![](assets/43ffeb00ed728154-2.png)
用户可以使用分组框整理相关任务，添加便签、文本和图形记录项目信息，并且通过连接箭头直观展示任务之间的依赖关系。
- • **实时任务同步**：可以连接 Jira、GitHub Issues、Linear 等任务管理平台，将不同项目中的任务以动态卡片形式集中展示在无限画布上。
![](assets/43ffeb00ed728154-3.png)
用户可以通过任务编号、链接或查询条件快速导入任务，卡片自动显示任务状态、负责人和任务类型等信息，并且在画布打开期间约每 30 秒刷新一次，及时反映源平台中的任务变化。
- • **可视化甘特图**：用户可以将任务卡片直接拖放到时间轴上，通过时间条清晰展示任务安排、项目进度和执行计划。
![](assets/43ffeb00ed728154-4.png)
甘特图支持任务状态自动同步、里程碑设置和依赖关系连线，并且可通过 Planning 模式进一步管理项目阶段、人员分配及工作负载。
- • **多人实时协作**：支持团队成员通过共享链接加入项目画布，并且根据协作需求设置权限。多个成员可以同时访问和编辑同一画布，任务布局、便签、注释及其他画布内容的修改能够实时同步，让所有参与者及时看到最新变化。
![](assets/43ffeb00ed728154-5.png)
- • **智能提醒与专注计时**：用户可以为任务卡片设置提醒，支持按照指定时间或任务状态变化自动触发通知，帮助及时跟进重要事项，避免遗漏关键任务。
![](assets/43ffeb00ed728154-6.png)
同时，tiko 内置专注计时器，支持计时和背景音乐播放，让用户在执行任务时保持专注、减少干扰。
- • **快速搜索**：内置统一的搜索和命令面板，用户可以通过快捷键打开搜索入口，迅速查找画布中的任务、卡片及相关内容，并且直接执行常用操作命令。
![](assets/43ffeb00ed728154-7.png)
- • **MCP 与 AI Agent 集成**：tiko 提供 MCP 服务器，允许 AI 智能体通过标准化 MCP 接口读取、访问和整理项目画布，并且通过 API 实现自动化操作。
- • **自托管与数据安全**：支持自托管部署，将项目画布、任务信息和相关数据保存在用户自己的服务器及 PostgreSQL 数据库中，允许关闭匿名使用统计和版本更新检查。系统通过用户身份认证、访问权限控制和画布共享权限管理，确保项目数据仅对授权用户开放。
### 在线体验
官方提供了一个免费的在线体验环境，访问地址如下：
https://demo.tiko.run/demo 
![](assets/43ffeb00ed728154-8.png)
### 安装部署
tiko 官方提供了快速安装命令，或者也可以直接使用 Docker 进行部署。
```
mkdir tiko && cd tiko

curl -fsSL https://github.com/tiko-run/tiko/releases/latest/download/compose.release.yml -o compose.yaml

docker compose up -d
```
启动服务之后，通过以下地址进行访问：
http://localhost:3000 
初始管理员密码可以通过安装日志获取。
参考文档：https://docs.tiko.run/

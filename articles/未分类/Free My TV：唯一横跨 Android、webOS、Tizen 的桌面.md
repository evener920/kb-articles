---
title: "Free My TV：唯一横跨 Android、webOS、Tizen 的桌面"
source: "https://mp.weixin.qq.com/s?__biz=MzY5ODA1OTIzNA==&mid=2247484593&idx=1&sn=66ab5fa26b95656172841d46f2564c84&chksm=f5770a9b6e670a8e03706c4ff644e66fd57cf2493715a0c0c5ad1d2dad1e02488e1dee0f26dc#rd"
category: "未分类"
author: "Yao.Zhang的寻觅记"
date: 2026-12-15
tags: []
notion: "https://www.notion.so/439feb00ed7281e2bb95c560776f6ced"
---

# Free My TV：唯一横跨 Android、webOS、Tizen 的桌面
> 💡 备注属性未写入，可能是备注属性名称或者类型被修改了，建议将字段类型设置为 rich_text，可以在小程序-操作-修改文章数据库页面进行调整
> 💡 原文链接:[https://mp.weixin.qq.com/s?__biz=MzY5ODA1OTIzNA==&mid=2247484593&idx=1&sn=66ab5fa26b95656172841d46f2564c84&chksm=f5770a9b6e670a8e03706c4ff644e66fd57cf2493715a0c0c5ad1d2dad1e02488e1dee0f26dc#rd](https://mp.weixin.qq.com/s?__biz=MzY5ODA1OTIzNA%3D%3D&mid=2247484593&idx=1&sn=66ab5fa26b95656172841d46f2564c84&chksm=f5770a9b6e670a8e03706c4ff644e66fd57cf2493715a0c0c5ad1d2dad1e02488e1dee0f26dc#rd)
开源电视桌面 · 单篇详解
## 家里有 LG、三星电视？这是少数能覆盖它们的开源方案，玻璃质感 + 日落自动切换明暗主题。
Free My TV 是唯一一个同时覆盖 Android TV、Google TV、LG webOS 和三星 Tizen 的选手——如果你家电视是 LG 或三星，它几乎是唯一的选择。
![](assets/439feb00ed7281e2-1.png)
### 它是什么
Free My TV 采用玻璃质感设计，MIT 协议开源，目前 6733 星。桌面可以自定义应用排列，显示天气、TMDB 影视信息和行情卡片，主题会根据当地日落时间自动切换明暗。
Android 版可以替换默认桌面并提供恢复原厂入口；LG 和三星版本作为独立应用运行，不直接替换原厂 HOME。OLED 版本带防烧屏时钟屏保。
### 长什么样
下面是官方仓库里的截图，包括白天/夜间主题对比和改造前的原厂界面。
![](assets/439feb00ed7281e2-2.jpg)
![](assets/439feb00ed7281e2-3.jpg)
![](assets/439feb00ed7281e2-4.jpg)
![](assets/439feb00ed7281e2-5.jpg)
### 核心亮点
- 一套设计覆盖 Android TV、Google TV、LG webOS 与三星 Tizen
- 玻璃质感主屏，显示天气、TMDB 影视信息与行情卡片
- 主题按当地日落时间自动切换明暗；OLED 版本带防烧屏时钟
- Android 版支持替换默认桌面并提供恢复入口；LG/三星版独立运行
- 英文界面为主，影视推荐需自己配置 TMDB API Key
| **项目** | **信息** |
| 最新版本 | v1.5.0 |
| GitHub Star | 6,733 |
| 覆盖系统 | Android / webOS / Tizen |
| 开源协议 | MIT |
| 安装包 | APK + IPK + WGT |
· · ·
### 安装与注意
**Android TV / Google TV：**下载 `FreeMyTV.apk`，U 盘或 ADB 安装后设为默认桌面。
**LG webOS：**下载 `FreeMyTV-webos.ipk`，通过开发者模式安装（配合 webOS Dev Manager 约两分钟），不用 Root，webOS 3.0 以上支持。
**三星 Tizen：**下载 `FreeMyTV-tizen.wgt`，用 Tizen Studio 或电视开发者模式安装。作为独立应用运行，不替换原厂桌面。
提醒：界面以英文为主，「影视推荐」功能需要自己申请并配置 TMDB API Key。如果你想要纯中文体验，这一款不太合适。LG / 三星版本不会替换原厂 HOME，只是独立应用。
### 适合谁
推荐给**家里有多个品牌电视**的用户，或者正在用 LG webOS、三星 Tizen 系统的人——这是少数能覆盖它们的开源方案。
能接受英文界面、愿意配置 API Key 的折腾党会玩得更顺手。
· · ·
想要这个安装包？
关注本公众号，私信回复关键词 **FreeMyTV**
FreeMyTV
即可获取安装包与详细安装教程
注：本文截图取自 simbasjungles/free-my-tv 官方仓库，版权归原作者所有，仅用于介绍。数据截至 2026-11-28，项目迭代较快，以官方最新文档为准。

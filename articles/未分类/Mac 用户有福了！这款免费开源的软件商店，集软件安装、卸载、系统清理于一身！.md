---
title: "Mac 用户有福了！这款免费开源的软件商店，集软件安装、卸载、系统清理于一身！"
source: "https://mp.weixin.qq.com/s?__biz=MzY0MDUwNDcxNg==&mid=2247487940&idx=2&sn=1851b283cc0ef3b60e308b6b370c385b&chksm=f161fcee1395f6eff5f01c4e4d04ea0db56cb5724f830f28c87db051a05a072c2bed3a92c43c#rd"
category: "未分类"
author: "开源精研社"
date: 2026-12-17
tags: []
notion: "https://www.notion.so/439feb00ed72814a9e69fe32969ca8a5"
---

# Mac 用户有福了！这款免费开源的软件商店，集软件安装、卸载、系统清理于一身！
> 💡 备注属性未写入，可能是备注属性名称或者类型被修改了，建议将字段类型设置为 rich_text，可以在小程序-操作-修改文章数据库页面进行调整
> 💡 原文链接:[https://mp.weixin.qq.com/s?__biz=MzY0MDUwNDcxNg==&mid=2247487940&idx=2&sn=1851b283cc0ef3b60e308b6b370c385b&chksm=f161fcee1395f6eff5f01c4e4d04ea0db56cb5724f830f28c87db051a05a072c2bed3a92c43c#rd](https://mp.weixin.qq.com/s?__biz=MzY0MDUwNDcxNg%3D%3D&mid=2247487940&idx=2&sn=1851b283cc0ef3b60e308b6b370c385b&chksm=f161fcee1395f6eff5f01c4e4d04ea0db56cb5724f830f28c87db051a05a072c2bed3a92c43c#rd)
大家好，我是程序员老李。
前几天给大家推荐了 10 款 Mac 装机必备软件，今天再补充一个挺实用的开源项目。
用 Mac 的程序员应该都知道 Homebrew，安装软件特别方便，敲一行命令就能搞定。
但是对普通用户来说，动不动就要打开终端敲命令，还是有一定使用门槛的。
最近发现一个叫 **OpenNavo** 的开源项目，给 Homebrew 做了一套类似于苹果应用商店的图形界面。
而且这玩意儿的功能远比我想象的丰富，软件安装、批量更新、应用卸载、垃圾清理、病毒扫描、硬件监控，它都给集成进去了。
![](assets/439feb00ed72814a-1.jpg)
OpenNavo 软件首页
支持简体中文，免费开源，不需要注册账号。
### 01 给 Homebrew 装上图形界面
OpenNavo 目前官网展示的软件目录已经收录了 5300 多款应用。
平时常用的 Chrome、VS Code、Obsidian、Docker Desktop、Raycast、IINA 等软件，都能在里面找到。
![](assets/439feb00ed72814a-2.jpg)
软件发现与分类页面
支持软件分类、热门排行榜、近期更新和应用合集，甚至可以通过中文、拼音和软件简称搜索。
每款软件都有独立的详情页，可以查看软件截图、功能介绍、系统要求、安装数量以及历史版本的更新日志。
更新日志还支持自动翻译成中文，这一点挺实用的，有些英文软件，不看翻译还真不知道是干啥的，可能会错过好多好用的工具。
![](assets/439feb00ed72814a-3.jpg)
软件详情与版本更新日志
点击安装按钮，它就会调用你电脑上的 Homebrew 来安装软件，执行的命令和运行日志都可以看到。
**软件安装包直接从上游来源下载，OpenNavo 本身不托管这些安装包。**
对于国内用户，它还支持清华、中科大、阿里云等 Homebrew 镜像源，可以在图形界面里直接切换。
![](assets/439feb00ed72814a-4.jpg)
切换国内软件源
### 02 还能替代 AppCleaner
OpenNavo 不仅能卸载通过 Homebrew 安装的软件，还能管理通过苹果应用商店、DMG 和 PKG 安装包安装的软件。
![](assets/439feb00ed72814a-5.jpg)
软件卸载和清理Mac 上卸载软件的时候，很多人习惯直接把软件拖进废纸篓，但是软件产生的缓存、配置文件和后台服务可能还留在电脑上。
OpenNavo 会在卸载前扫描这些关联文件，把具体的文件路径展示出来，让你确认哪些需要删除。
多个软件共用的文件默认不会被选中，卸载时删除的文件默认会放进废纸篓，误删了还有机会恢复。
这个功能和 AppCleaner 有点类似。
### 03 系统清理和硬件监控
我没想到一个 Homebrew 图形客户端，居然还集成了这么多系统管理功能。
它能扫描应用缓存、系统日志、浏览器缓存、废弃安装包，以及已经卸载的软件留下的残余文件。
![](assets/439feb00ed72814a-6.jpg)
电脑清理
对程序员来说，它还有几个特别实用的清理项目，比如 Homebrew 下载缓存、Xcode 缓存、长时间未使用的项目构建产物，以及 Docker 可以释放的磁盘空间。
清理项目会按照风险等级分类，涉及个人数据的文件不会默认勾选。
硬件监控也做进去了。
![](assets/439feb00ed72814a-7.jpg)
系统监控菜单栏
CPU、GPU、内存、磁盘、网络、温度、电池、风扇转速等信息，都可以直接放在 Mac 顶部菜单栏，还能查看哪些进程正在大量占用系统资源。
甚至支持手动调节风扇转速。
### 04 居然还内置了杀毒功能
OpenNavo 集成了开源杀毒引擎 ClamAV，可以在本地扫描恶意软件。
通过 OpenNavo 安装 Homebrew 应用时，可以在下载完成、正式安装之前扫描安装包。
除此之外，还支持全盘扫描、定时扫描、应用签名检查、启动项管理等功能。
![](assets/439feb00ed72814a-8.jpg)
安全检查
扫描过程在本地完成，不需要把文件上传到服务器。
不过 ClamAV 对 Mac 专属恶意软件的覆盖能力有限，这个功能更适合作为 macOS 原有安全机制的补充。
### 05 换新 Mac，不用再一个个装软件了
OpenNavo 支持导入和导出 Brewfile。
简单来说，就是把你需要安装的软件整理成一份清单。
![](assets/439feb00ed72814a-9.jpg)
软件合集
比如你经常用的十几款开发工具、办公软件、影音播放器，都可以放进这份清单里。
以后换了新 Mac，或者需要重新安装系统，把这份清单拿出来，就能通过 Homebrew 批量恢复这些软件。
对于经常折腾电脑的朋友，这个功能应该会比较实用。
OpenNavo 的桌面端采用 Rust + Tauri 2 开发，后端则使用 Go，整个项目采用 GPL-3.0 开源协议。
目前支持 macOS 13 及以上版本，苹果自研芯片和 Intel 芯片的 Mac 都能使用。
需要注意的是，它目前主要管理 Homebrew Cask 应用，像 Go、Redis 这类通过 Formula 安装的命令行工具，还是需要使用 Homebrew 命令来管理。
感兴趣的朋友可以直接去官网下载，安装包大小约 82MB。没有安装过 Homebrew 的用户，也可以按照软件首次启动时的提示完成安装。
**项目官网：**https://opennavo.com/
**开源地址：**https://github.com/opennavo/OpenNavo
推荐阅读：
[发现一款宝藏开源清理工具！免费、开源、无广告，Windows、Mac 都支持](https://mp.weixin.qq.com/s?__biz=MzY0MDUwNDcxNg%3D%3D&mid=2247486798&idx=1&sn=7e807a8860a63cd86f508a0e9ff5dfb6&scene=21#wechat_redirect)
[想学 Codex 的小白有福了！这本中文橙皮书免费开源，手把手教你上手](https://mp.weixin.qq.com/s?__biz=MzY0MDUwNDcxNg%3D%3D&mid=2247486916&idx=4&sn=c0eecf565ac6045b7be740da72283c53&scene=21#wechat_redirect)
[GitHub 又挖到宝了！这款免费的 AI PPT 工具，解决你 PPT 审美问题](https://mp.weixin.qq.com/s?__biz=MzY0MDUwNDcxNg%3D%3D&mid=2247486566&idx=1&sn=a8f13d6079ee814ba3bc38990d3d4dd1&scene=21#wechat_redirect)
[又是 Rust！不到一个月狂揽 3.3K Star，这款 Windows 文件管理器太丝滑了！](https://mp.weixin.qq.com/s?__biz=MzY0MDUwNDcxNg%3D%3D&mid=2247487273&idx=1&sn=5883c4dcab5857cb5bae121dda14ac8b&scene=21#wechat_redirect)
[DBDelve：用 Rust 打造的免费开源数据库工具，作者实测约 1.1 秒启动](https://mp.weixin.qq.com/s?__biz=MzY0MDUwNDcxNg%3D%3D&mid=2247486684&idx=1&sn=54dccebd27172cfa1ff1963d7ba20067&scene=21#wechat_redirect)

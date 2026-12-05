---
title: "一个App搞定5大音乐平台！网易云、QQ、酷狗、汽水音乐全都有，免费开源！"
source: "https://mp.weixin.qq.com/s?__biz=MzY0MDUwNDcxNg==&mid=2247487316&idx=1&sn=a58b162360b3aa5c5747d38e091e1cca&chksm=f107a42b1cf4e95233f36e194154fd051f23d1fa60b3a03016596ad68a811aa87e847d21b7d4#rd"
category: "未分类"
author: "开源精研社"
date: 2026-12-05
tags: []
notion: "https://www.notion.so/42dfeb00ed72813587c7dfa416a3ebae"
---

# 一个App搞定5大音乐平台！网易云、QQ、酷狗、汽水音乐全都有，免费开源！
> 💡 备注属性未写入，可能是备注属性名称或者类型被修改了，建议将字段类型设置为 rich_text，可以在小程序-操作-修改文章数据库页面进行调整
> 💡 原文链接:[https://mp.weixin.qq.com/s?__biz=MzY0MDUwNDcxNg==&mid=2247487316&idx=1&sn=a58b162360b3aa5c5747d38e091e1cca&chksm=f107a42b1cf4e95233f36e194154fd051f23d1fa60b3a03016596ad68a811aa87e847d21b7d4#rd](https://mp.weixin.qq.com/s?__biz=MzY0MDUwNDcxNg%3D%3D&mid=2247487316&idx=1&sn=a58b162360b3aa5c5747d38e091e1cca&chksm=f107a42b1cf4e95233f36e194154fd051f23d1fa60b3a03016596ad68a811aa87e847d21b7d4#rd)
大家好，我是程序员老李。
爱听音乐的人都知道，现在想听个歌也是挺折腾人的，有些歌网易云音乐有版权，有些歌只能去QQ音乐听，最近几年又冒出来一个汽水音乐。
手机里装了好几个音乐软件，有时候为了找一首歌，还得来回切换。
今天发现一个开源才20天，就已经收获500多个 Star 的音乐客户端——**Coda**。
它将网易云音乐、QQ音乐、酷狗音乐、汽水音乐、波点音乐这五大音乐平台整合到了一个软件里，而且界面做得相当漂亮，对颜值党来说很有吸引力。
**软件完全免费开源，支持 Mac、iPhone 和 iPad。**
![](assets/42dfeb00ed728135-1.jpg)
Mac 正在播放：同步歌词与流动背景
### 01一个软件，五大音乐平台
Coda 基于苹果原生的 SwiftUI 框架开发，目前已经接入了国内五个主流音乐平台：
- 网易云音乐
- QQ音乐
- 酷狗音乐
- 汽水音乐
- 波点音乐
你可以在 Coda 中分别登录这些平台的账号，查看自己收藏的音乐和歌单，也能搜索歌曲、歌手、专辑，查看每日推荐、私人雷达、排行榜等内容。
![](assets/42dfeb00ed728135-2.jpg)
网易云音乐 · QQ 音乐 · 酷狗音乐 · 汽水音乐 · 波点音乐
不同平台的账号登录状态、会员身份都会显示在软件中，想切换哪个平台，直接点一下就行。
还有一个比较实用的功能，它支持导出和导入登录凭证。比如你在 Mac 上已经登录了几个音乐平台，换到 iPhone 上，可以通过导入凭证的方式省去重复扫码登录的麻烦。
当然，这些凭证相当于你的账号登录信息，自己保存好就行，别随便发给别人。
### 02这个播放器的颜值确实不错
老李觉得，Coda 除了整合多平台音乐之外，最吸引人的地方就是它的界面设计。
![](assets/42dfeb00ed728135-3.jpg)
配图：不同歌曲的播放界面
它会自动提取歌曲专辑封面中的颜色，生成动态流光背景。切换不同的歌曲，整个播放界面的色调也会跟着变化，有点 Apple Music 的感觉。
不只是播放页面，专辑和歌单页面也采用了类似的设计。
对于歌词，Coda 做得也比较细致：
- 逐行、逐字同步滚动歌词。
- 自动从多个平台优选歌词。
- 支持外语歌词翻译。
- 支持日语罗马音和假名注音。
- 支持查看歌曲评论。
![](assets/42dfeb00ed728135-4.jpg)
配图：逐字歌词效果
尤其是喜欢听外语歌曲的朋友，不需要再额外找歌词翻译软件。
### 03针对苹果全家桶做了适配
现在很多跨平台软件，基本上就是把手机端的界面放大之后搬到平板上。
Coda 在这方面做得还不错，针对不同设备的屏幕尺寸和使用习惯进行了适配。
**iPhone：** 支持迷你播放栏、全屏歌词、横屏播放、歌单管理和音乐下载等功能。
![](assets/42dfeb00ed728135-5.jpg)
iPhone横屏和竖屏
**iPad：** 采用侧边栏布局，横屏状态下可以同时显示歌曲封面和歌词，或者一边听歌一边看评论。
![](assets/42dfeb00ed728135-6.jpg)
iPad适配
**Mac：** 提供完整的桌面端布局、悬浮播放栏、全屏播放界面，并内置软件自动更新功能。
![](assets/42dfeb00ed728135-7.jpg)
macOS · 推荐 · 探索 · 正在播放 · 评论 · 专辑 · 歌手
另外，最新版本还增加了自定义音源延迟检测、移动端播放页面常亮，以及允许与其他应用同时播放声音等功能。
### 04如何下载安装？
截至2026年11月30日，Coda 已经更新到了 v0.1.4 版本，安装包也不大。
- Mac：macOS 15及以上版本，ZIP 安装包约19.7MB。
- iPhone：iOS 16及以上版本。
- iPad：iPadOS 16及以上版本。
- 移动端 IPA 安装包约8.9MB。
Mac 用户直接下载、解压安装即可，由于软件暂未经过苹果公证，首次打开可能需要在系统设置的「隐私与安全性」中手动允许。
iPhone 和 iPad 用户则需要借助 AltStore 或 SideStore 等工具进行侧载安装。
**这里提醒一下，Coda 本身免费开源，但是各个平台的歌曲仍然可能受到版权、会员权限及接口变化的影响。**
项目目前采用 AGPL-3.0 开源许可证，对于喜欢听歌、有多个音乐平台账号的苹果用户来说，还是挺值得收藏的。
**项目地址：**https://github.com/Wow-CaiCai/Coda[1]
**项目官网：**https://wow-caicai.github.io/Coda/[2]
**软件下载：**https://github.com/Wow-CaiCai/Coda/releases/latest[3]
### 参考资料
1. [1]https://github.com/Wow-CaiCai/Coda↩︎
1. [2]https://wow-caicai.github.io/Coda/↩︎
1. [3]https://github.com/Wow-CaiCai/Coda/releases/latest↩︎
推荐阅读：
[发现一款宝藏开源英语 App！精听、跟读、口语复述全都有，手机安装就能用](https://mp.weixin.qq.com/s?__biz=MzY0MDUwNDcxNg%3D%3D&mid=2247486605&idx=1&sn=73effb6403df6bf55eca7ea9a823ee6b&scene=21#wechat_redirect)
[想学 Codex 的小白有福了！这本中文橙皮书免费开源，手把手教你上手](https://mp.weixin.qq.com/s?__biz=MzY0MDUwNDcxNg%3D%3D&mid=2247486916&idx=4&sn=c0eecf565ac6045b7be740da72283c53&scene=21#wechat_redirect)
[DBDelve：用 Rust 打造的免费开源数据库工具，作者实测约 1.1 秒启动](https://mp.weixin.qq.com/s?__biz=MzY0MDUwNDcxNg%3D%3D&mid=2247486684&idx=1&sn=54dccebd27172cfa1ff1963d7ba20067&scene=21#wechat_redirect)
[发现一款超好用的系统清理工具！免费、开源、无广告，支持 Windows和Mac](https://mp.weixin.qq.com/s?__biz=MzY0MDUwNDcxNg%3D%3D&mid=2247486798&idx=1&sn=7e807a8860a63cd86f508a0e9ff5dfb6&scene=21#wechat_redirect)
[再见 LyricsX！发现一款更漂亮的 Mac 开源桌面歌词软件](https://mp.weixin.qq.com/s?__biz=MzY0MDUwNDcxNg%3D%3D&mid=2247486916&idx=1&sn=25093574c5b0041f2fbac28039e10ff3&scene=21#wechat_redirect)

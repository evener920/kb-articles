---
title: "Tailscale 已成为我的 Mac 必装软件"
source: "https://mp.weixin.qq.com/s?__biz=MzI2MTAzMzcyNQ==&mid=2648569088&idx=1&sn=d708d0f7c42de41cef4bd60c1b9463ca&chksm=f3944bab1aa88a9897ec736dc5ee40e1b0108705bbd58eac59222bf27e5e82a29b0bef5c83a9#rd"
category: "未分类"
author: "黄杨ME"
date: 2026-12-21
tags: []
notion: "https://www.notion.so/43dfeb00ed72818bbf2dcb782bce3a59"
---

# Tailscale 已成为我的 Mac 必装软件
> 💡 备注属性未写入，可能是备注属性名称或者类型被修改了，建议将字段类型设置为 rich_text，可以在小程序-操作-修改文章数据库页面进行调整
> 💡 原文链接:[https://mp.weixin.qq.com/s?__biz=MzI2MTAzMzcyNQ==&mid=2648569088&idx=1&sn=d708d0f7c42de41cef4bd60c1b9463ca&chksm=f3944bab1aa88a9897ec736dc5ee40e1b0108705bbd58eac59222bf27e5e82a29b0bef5c83a9#rd](https://mp.weixin.qq.com/s?__biz=MzI2MTAzMzcyNQ%3D%3D&mid=2648569088&idx=1&sn=d708d0f7c42de41cef4bd60c1b9463ca&chksm=f3944bab1aa88a9897ec736dc5ee40e1b0108705bbd58eac59222bf27e5e82a29b0bef5c83a9#rd)
Tailscale 是我 2026 年最重要的软件工具之一，它甚至改变了我使用 Mac 的方式。现在我可以随时随地观看 Mac Studio 硬盘里下载的电影资源、访问 Mac Studio 共享文件和屏幕、用手机跟 Mac Studio 上的本地 AI Agent 对话、异地编程。
![](assets/43dfeb00ed72818b-1.png)
用 Mac 的朋友们应该知道 Mac 的「文件共享」、「屏幕共享」、「远程登录」这些功能，「文件共享」可以让其他设备访问 Mac 的本地文件，「屏幕共享」可以让你用一台 Mac 查看和控制另一台 Mac 的屏幕桌面。
这些 Mac 共享相关功能都在 macOS 系统设置的「通用 - 共享」里。
![](assets/43dfeb00ed72818b-2.jpeg)
但使用这些功能都有一个前提： **这些设备必须在同一个局域网下**，比如都连上了家里的路由器网络。一旦出门，换了网络（比如蜂窝网络或公司的 WiFi），这些好用的功能就发挥不出来了。
![](assets/43dfeb00ed72818b-3.png)
Tailscale 打破了 Mac「共享」相关功能只能在局域网里用的限制，相当于它把你的 Mac 和其他设备放在一个更大的「局域网」里，不管在哪，只要有网，就能访问异地的 Mac 共享。
![](assets/43dfeb00ed72818b-4.png)
而且不仅限于 Mac，任何安装了 Tailscale 的手机、Windows PC、Apple TV、Linux 服务器都可以实现异地访问。
世界再大，有了 Tailscale，你的所有设备都在一个屋檐下。
### 装上 Tailscale
Tailscale 针对个人用户免费，安装和使用都很简单，不过 iOS 和 macOS 版并没有上架中国大陆区的 App Store，macOS 版可以在官网（tailscale.com/download）下载安装，iPhone 上就只能通过 App Store 切换外区下载了。
iOS 版 Tailscale 第一次打开，会先让你添加配置，一定要点「允许」。
![](assets/43dfeb00ed72818b-5.png)
然后点 Connect（连接）按钮，第一次会要你先注册并登录，我是用我的国区 Apple ID 授权登录，安全又方便。
Tailscale 会给你的每一台登录了相同账号的设备分配一个 `100.`开头的 IP 地址，设备之间用这个地址就能找到彼此。你可以在任何设备上的 Tailscale 看到你的其他设备地址。设备名字前的小圆点显示绿色，表示设备打开了 Tailscale 连接。
![](assets/43dfeb00ed72818b-6.png)
我会在 iPhone 上把 Tailscale 开关添加到控制中心，屏幕右上角往下一滑，就可以直接点开连接。
![](assets/43dfeb00ed72818b-7.jpeg)
macOS 版也可以在菜单栏点 Tailscale 的图标快速连接，或者查看复制其他设备的地址。
![](assets/43dfeb00ed72818b-8.jpeg)
### 具体咋用？
Tailscale 的能力更底层，能做的事很多，我主要在以下场景使用它。
### 访问 Mac 共享文件
我的 Mac Studio 台式机 24 小时开机，也打开了「共享」相关功能，只要保持 Tailscale 常连，我就可以在任何地方获取 Mac Studio 的本地文件。
用另一台 Mac（比如 Mac 笔记本）时，我只要打开「访达」，按下「command - K」，在「连接服务器」窗口的地址框粘贴 Mac Studio 的 Tailscale 地址，点「连接」，接着选择要装载（连）到这台 Mac 的总卷（Mac Studio 共享文件夹位置）就行了。
![](assets/43dfeb00ed72818b-9.jpeg)
连上后，Mac Studio 的共享文件夹会出现在这台 Mac 笔记本访达左边栏，在笔记本异地打开家中 Mac Studio 的文件，就跟打开 Mac 笔记本本地文件一样简单方便。
![](assets/43dfeb00ed72818b-10.jpeg)
出门在外没带 Mac 笔记本，也可以用 iPhone 或 iPad 上的「文件」App 打开 Mac 上的共享文件，点「文件」App 右上角进入「连接服务器」，再输入要访问的 Mac Tailscale 地址就行了。
![](assets/43dfeb00ed72818b-11.jpeg)
#### 随时随地看自己下载的电影资源
我会把下载的影视资源文件放在 Mac Studio 连接的移动硬盘里，并把这个名叫「Movies Vault」的文件夹添加为共享文件夹，并开启 SMB 文件共享。
![](assets/43dfeb00ed72818b-12.jpeg)
我会在 Mac 笔记本、iPhone、iPad、Apple TV 上，借助 VidHub、Infuse 这样的播放器，通过 SMB 网络关联到 Mac Studio 的 Tailscale 地址。之后在任何有网的地方，我都可以在 MacBook、iPhone、Apple TV 上观看 Mac Studio 里保存的电影剧集。
![](assets/43dfeb00ed72818b-13.jpeg)
#### 访问控制 Mac 屏幕
Mac 内置的「屏幕共享」功能可以让同一局域网下面的所有 Mac 之间方便地访问和控制屏幕桌面，有了 TailScale，在外面临时想操作家里的 Mac Studio，用 Mac 笔记本打开「屏幕共享」，创建新共享时输入家里 Mac 的 Tailscale 分配 IP 地址，就可以异地控制了 。
![](assets/43dfeb00ed72818b-14.jpeg)
iPhone 或 iPad 没有内置「屏幕共享」功能，不过我们可以在 iPhone 上安装支持 VNC 屏幕共享服务的第三方 app 来实现，比如 「Screens 5」或「RealVNC Viewer」。「Screens 5」的体验很好，但是很贵。
我最近开发了一个 iOS 版的屏幕共享连接 App，正在测试阶段，还没有上架。感兴趣的朋友可以通过 TestFlight 安装测试版玩玩，期待大家多提意见和想法。
![](assets/43dfeb00ed72818b-15.jpeg)
![](assets/43dfeb00ed72818b-16.jpeg)
长按👇二维码加入「MyScreens」TestFlight 测试体验
![](assets/43dfeb00ed72818b-17.png)
#### 异地终端控制 Mac
还有一个我自己用得少，可能有些朋友会用的更多一些的场景，就是异地终端控制 Mac。
先在 Mac Studio 共享设置里打开「远程登录」，之后在另外一台 Mac 上就可以通过在终端输入`ssh yang@100.xx.xx.xx`来终端控制那台 Mac，其中`100.xx.xx.xx`是 Mac Studio 的 Tailscale IP 地址。
这里面可以干的事情就很开放了，会的人都懂。
没有带 Mac 怎么办？我开发的这个 iOS APP 除了支持屏幕共享，也可以连接终端，等到 APP 正式上架的时候 再来跟大家详细介绍吧。
#### 本地 AI 助理
Mac Studio 这么强的硬件配置不好好利用起来就浪费了，所以我最近尝试在 Mac Studio 上搭建了一个纯本地运行的 Hermes Agent(hermesagent.com) AI 助理，本地模型拥有无限的 token 额度，以及没有隐私安全担忧。更重要的是，我不想被绑定在单一的 AI 模型提供商身上。
在任何地方，我都可以拿起 Mac 笔记本或掏出 iPhone，连上 Tailscale，再打开 Hermes App，跟家里 Mac Studio 上的 Hermes AI 助理对话，让它在台式机上完成任务。
![](assets/43dfeb00ed72818b-18.jpeg)
如果大家对我具体是怎么搭建和使用这个本地 AI 助理感兴趣，我下次再单独写一篇分享。
Tailscale 让我的 Mac Studio 不再只是一台个人电脑，而是真正变成一台个人服务器、 家庭 NAS、本地 AI 助理。
** 推荐阅读 **
[能靠说的就别打](https://mp.weixin.qq.com/s?__biz=MzI2MTAzMzcyNQ%3D%3D&mid=2648569064&idx=1&sn=94d2c1771e4d0e8a661a15297ddab3c9&scene=21#wechat_redirect)
[能本地，就别上云](https://mp.weixin.qq.com/s?__biz=MzI2MTAzMzcyNQ%3D%3D&mid=2648568935&idx=1&sn=ab3e6a6594ddfa94491fb2c6e4f9d0f7&scene=21#wechat_redirect)
[有人记得我的第一个App吗？](https://mp.weixin.qq.com/s?__biz=MzI2MTAzMzcyNQ%3D%3D&mid=2648568818&idx=1&sn=fe498ddeeea0443b165f8552433da1da&scene=21#wechat_redirect)
[想做这款App我等了8年](https://mp.weixin.qq.com/s?__biz=MzI2MTAzMzcyNQ%3D%3D&mid=2648568603&idx=1&sn=cd6ea646b8f99a34bda5c863b9916f9a&scene=21#wechat_redirect)

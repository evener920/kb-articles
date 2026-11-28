---
title: "Mailflare：买了域名别浪费，免费给自己搭一套 Google Workspace！"
source: "https://mp.weixin.qq.com/s?__biz=Mzg4NTkyMDg1Mg==&mid=2247507240&idx=1&sn=17f055be40e2fd8296f37f2f8fcee52e&chksm=ce45a0cb2ee5fcec2e82adaebdd6b209555e1f43efe382986da9d6f7c43ba6a5975c39a7cd6a#rd"
category: "未分类"
author: "AI绘画教程网"
date: 2026-11-28
tags: []
notion: "https://www.notion.so/426feb00ed7281bda293fef555b1721f"
---

# Mailflare：买了域名别浪费，免费给自己搭一套 Google Workspace！
> 💡 备注属性未写入，可能是备注属性名称或者类型被修改了，建议将字段类型设置为 rich_text，可以在小程序-操作-修改文章数据库页面进行调整
> 💡 原文链接:[https://mp.weixin.qq.com/s?__biz=Mzg4NTkyMDg1Mg==&mid=2247507240&idx=1&sn=17f055be40e2fd8296f37f2f8fcee52e&chksm=ce45a0cb2ee5fcec2e82adaebdd6b209555e1f43efe382986da9d6f7c43ba6a5975c39a7cd6a#rd](https://mp.weixin.qq.com/s?__biz=Mzg4NTkyMDg1Mg%3D%3D&mid=2247507240&idx=1&sn=17f055be40e2fd8296f37f2f8fcee52e&chksm=ce45a0cb2ee5fcec2e82adaebdd6b209555e1f43efe382986da9d6f7c43ba6a5975c39a7cd6a#rd)
好家伙，买了域名之后，很多人的第一个想法就是：能不能弄个 `hi@自己的名字.com` 邮箱？
结果一查，好家伙，正规的企业邮箱还得按月付费，想自己搭邮件服务器又是一堆配置，SMTP、DNS、MX 记录，光想想就头大。
![](assets/426feb00ed7281bd-1.png)
最近看到一个开源项目 Mailflare，思路挺直接：把一套轻量办公工具部署到自己的域名上，对标 Google Workspace。
它不只有邮箱，还把日历、网盘、预约页面这些东西一起打包了。
有意思的是，它的邮件收发方案不需要你自己从零维护邮件服务器。
收信通过 Cloudflare Email Routing，发信可以接 Resend，提供每月 3000 封免费额度。个人使用或者小团队日常沟通，基本可以先跑起来。
另外还内置了 AI 邮件助手，能搜索邮件、起草回复、安排日程。东哥比较喜欢一个细节：AI 写好的邮件不会直接自动发出去，还需要人确认。
![](assets/426feb00ed7281bd-2.png)
这个权限边界挺重要，毕竟邮件里经常有客户信息、报价，AI 一不小心发错可不是闹着玩的。
部署也不复杂，Cloudflare 有一键部署入口，也支持 Docker 自托管。界面支持 34 种语言，包含中文。
不过东哥提醒一句：免费额度不等于完全零成本，域名、服务器以及邮件服务商的额度限制都得留意。尤其是发信域名的 SPF、DKIM、DMARC 配置，别到时候邮件全进垃圾箱。
**GitHub 地址：**hieunc229/mail — Mailflare
手里有闲置域名的兄弟，可以瞅瞅这个项目。自己折腾一套 `hello@yourname.com`，还顺便多了个日历和网盘，确实挺有意思。

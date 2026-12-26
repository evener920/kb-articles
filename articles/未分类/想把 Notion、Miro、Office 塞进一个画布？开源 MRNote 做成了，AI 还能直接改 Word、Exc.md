---
title: "想把 Notion、Miro、Office 塞进一个画布？开源 MRNote 做成了，AI 还能直接改 Word、Excel、PPT"
source: "https://mp.weixin.qq.com/s?__biz=MzYzMTk0MjA3Ng==&mid=2247484476&idx=1&sn=761deaf3b95af663b8a8d61714cd9398&chksm=f1304a1c44a9bb08855b0be0656d6c1fe2f8ffc5d227b15d355decefd2e379d1d0a911304507#rd"
category: "未分类"
author: "砂糖橘聊AI"
date: 2026-12-24
tags: []
notion: "https://www.notion.so/442feb00ed72815396a3f3858ef1b9af"
---

# 想把 Notion、Miro、Office 塞进一个画布？开源 MRNote 做成了，AI 还能直接改 Word、Excel、PPT
> 💡 备注属性未写入，可能是备注属性名称或者类型被修改了，建议将字段类型设置为 rich_text，可以在小程序-操作-修改文章数据库页面进行调整
> 💡 原文链接:[https://mp.weixin.qq.com/s?__biz=MzYzMTk0MjA3Ng==&mid=2247484476&idx=1&sn=761deaf3b95af663b8a8d61714cd9398&chksm=f1304a1c44a9bb08855b0be0656d6c1fe2f8ffc5d227b15d355decefd2e379d1d0a911304507#rd](https://mp.weixin.qq.com/s?__biz=MzYzMTk0MjA3Ng%3D%3D&mid=2247484476&idx=1&sn=761deaf3b95af663b8a8d61714cd9398&chksm=f1304a1c44a9bb08855b0be0656d6c1fe2f8ffc5d227b15d355decefd2e379d1d0a911304507#rd)
哈喽，小伙伴们又见面了。
不知道你有没有这种体验：文档在 Notion，画板在 Miro，表格和 PPT 又在 Office，几个人协作时，链接甩来甩去，最后没人知道哪个版本最新。
GitHub 上有个叫MRNote的项目，想把这些东西全放到一张画布上。
![](assets/442feb00ed728153-1.jpeg)
图源：GitHub @mrnote-ai/MRNote
它的定位很直白：Notion、Miro 和 Microsoft Office 的开源替代品。
但它不是把三类功能粗糙拼一下。笔记、白板、数据库、日历能在同一张画布并排摆；更关键的是，Word、Excel、PowerPoint、PDF 是真文件编辑，不是导出一张假预览图。
这意味着一张画布里可以同时开报告、表格和幻灯片，有人写报告，有人改幻灯片，有人更新销售数字，不用来回切软件。
AI 这块它做得也比较“实在”：不是只在侧边栏陪你聊天，而是能在文件内部直接动手。还提供 MCP 接口，可以接入 Claude、ChatGPT、Cursor、Codex 这些支持 MCP 的工具，让外面的 Agent 改你的 Office 文件。
我顺手点进官网的游客模式试了试，没登录也能直接新建文档。
界面很像 Word：顶部是开始、插入、绘图、设计、布局、引用、审阅、视图这些菜单，字体、字号、加粗、对齐、列表都摆在外面。我按 Markdown 的习惯，先敲了一个井号（#）加空格，再输入“MRNote 实测：一页管完文档和表格”，空格一打，整行自动变成标题；接着用短横线（-）加空格写“文档 / 表格 / 演示文稿”，回车就成了项目符号列表。平时习惯 Markdown 的人，能省掉“选中再改样式”那一步。
下面是我当时录的一小段实操：
不过也碰到一个门槛：点工具栏里的「AI 助手」，弹窗写着“使用助手需要账号”，得先免费注册。所以我这次只验证了游客模式下的文档编辑；表格、演示文稿和 AI 改文件这些，这次没测。
其它信息：
- 官网 mr-note.com，可以直接在线试，也有桌面版和 npm SDK；
- 协议是 AGPL-3.0，公司想拿去做闭源商业产品要看清条款；
- 它算是之前 MR Office 的延续，老项目在 GitHub 上有 5 千多星，不是完全从零冒出来的新坑。
缺点也摆在这儿：功能铺得很大，实际体验要自己试；让 AI 直接改正式文件，权限和备份得先管好，别把唯一一份交付稿交给它自由发挥。
如果你一个人写作、又经常同时碰表格和 PPT，或者小团队受够了三四个软件来回跳，可以拿它试一个真实项目。能不能替代 Office 另说，至少“一张画布全摆平”的思路，挺解气的。
项目地址：github.com/mrnote-ai/MRNote

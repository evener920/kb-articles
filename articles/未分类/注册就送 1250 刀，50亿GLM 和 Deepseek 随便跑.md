---
title: "注册就送 1250 刀，50亿GLM 和 Deepseek 随便跑"
source: "https://mp.weixin.qq.com/s?__biz=Mzk2NDgzODg2Nw==&mid=2247485873&idx=1&sn=bb55a316ef488b4f4c1691049816665e&chksm=c51b31d8c2cbf6db2c48dce62e8e47d0a1ff2e1f1e27f61f38190900fceda39d82104f7dd36e#rd"
category: "未分类"
author: "烧AI的穷学生"
date: 2026-12-31
tags: []
notion: "https://www.notion.so/448feb00ed7281b3a27dffdcf9e31286"
---

# 注册就送 1250 刀，50亿GLM 和 Deepseek 随便跑
> 💡 备注属性未写入，可能是备注属性名称或者类型被修改了，建议将字段类型设置为 rich_text，可以在小程序-操作-修改文章数据库页面进行调整
> 💡 原文链接:[https://mp.weixin.qq.com/s?__biz=Mzk2NDgzODg2Nw==&mid=2247485873&idx=1&sn=bb55a316ef488b4f4c1691049816665e&chksm=c51b31d8c2cbf6db2c48dce62e8e47d0a1ff2e1f1e27f61f38190900fceda39d82104f7dd36e#rd](https://mp.weixin.qq.com/s?__biz=Mzk2NDgzODg2Nw%3D%3D&mid=2247485873&idx=1&sn=bb55a316ef488b4f4c1691049816665e&chksm=c51b31d8c2cbf6db2c48dce62e8e47d0a1ff2e1f1e27f61f38190900fceda39d82104f7dd36e#rd)
这次的福利有点小夯了，注册就送一千刀额度能够用于模型微调用和训练，当然也可以用于跑 deepseek 和 glm 的模型用于写代码，大概能跑 30 多亿的 deepseek 和 50 亿的 glm，而且速度还不低
### 什么福利
新用户注册送 1000 Credits 大概为 1000 刀，当然还要邀请人的福利使用主播的邀请码还能再拿 250 刀 ，额度永不过期，不用绑卡。
![](assets/448feb00ed7281b3-1.png)
当然除了部署模型外，这些额度还能在这个平台上干三件事：调托管模型做推理、用 Adaptive Data 造和清洗数据集、用 AutoScientist 训练自己的模型。

如果按照1比3输出入，这个比例去调用deepseek和glm 5.3 flash大概能够有30亿和50亿
### 什么平台
![](assets/448feb00ed7281b3-2.jpg)
平台叫 Adaption （ adaptionlabs.ai ）， 2025 年成立，总部在旧金山，运营主体是 Numi Labs Inc.。
 2026 年 2 月拿到 5000 万美元种子轮，预计下轮还要再拿 10 亿融资，所以说还算安全
### 重点来了：怎么用
#### 首先先进入这个网站进行注册谷歌github都可以但是
#### 走主播的注册链接还能再多拿250刀，链接放下面：
```
https://adaptionlabs.ai/app/auth/referral?ref=f9c6e38483be4c0dda5e5924 
```
**然后我们这次只说用api调用吧，当然这个额度也可以在其官网进行stack部署使用，但是比较复杂而且大家应该不多感冒**
**第 1 步：建一个 API 密钥**。
进后台的 `API Keys` 页面直达：
```javascript
 https://adaptionlabs.ai/app/settings?tab=api_keys
```
 点 `Create key`。名字随便填（比如 大肥鱼`），点 Generate` 生成。密钥只显示一次，当场复制存好。
![](assets/448feb00ed7281b3-3.png)
**第 2 步：确认 1000 额度在账上**。
进 `Plans & Credits`，`Current balance` 显示 `1,000 Credits` 就行。不绑卡、不过期，右边的充值区不用管。
直达链接
```javascript
https://adaptionlabs.ai/app/plans
```
![](assets/448feb00ed7281b3-4.png)
**第 3 步：请求地址，外接必须**。
这点应该不用多教了，会调api的应该都会用
```
Base URL: https://api.prod.adaptionlabs.ai/api/v1 
```
```
API Key:  刚才生成的密钥（只填可信客户端） 
```
```
Model ID: glm-5.3-flash 
```
当然也可以使用其他模型这边以glm 5.3flash为例子，目前是支持8款：
| 模型 | Model ID （填这个） | 能力 |
| GLM 5.3 Flash | `glm-5.3-flash` | 文本 + 图片理解 |
| DeepSeek V4.1 Flash | `deepseek-v4.1-flash-1017` | 文本 + 图片理解 |
| GLM 5.2 | `glm-5.2` | 纯文本 |
| Qwen 4 35B A3B | `qwen4-35b-a3b` | 文本 + 图片理解 |
| Qwen 3.5 397B | `qwen3.5-397b` | 文本 + 图片理解 |
| Qwen-SEA-LION-v5-397B-A17B-Plus | `qwen-SEA-LION-v5-397b-a17b-plus` | 文本 + 图片理解 |
| Gemma 4 31B Instruct | `gemma-4-31b-it` | 文本 + 图片理解 |
| Gemma 4 26B A4B Instruct | `gemma-4-26b-a4b-it` | 文本 + 图片理解 |
| Nemotron-SEA-LION-v4.8-120B-A12B | `nemotron-SEA-LION-v4.8-120b-a12b` | 纯文本 |
**第 4 步：接入自己的工具进行使用了，无论是deepseek harnees还是其他的都能够使用，这里就不用多教了**
### 注意事项
- 免费档限速 25 次/分、 25 万 token/分，超了会返回 429 ，整体来看速度是还行。

- 平台托管 9 款模型，只支持文本生成和图片理解，不能生成视频或图片；唉用不了minimax h3了，平台是支持huggingface的模型，但也是基于上面几款的微调
- **这个平台海外的可能需要懂得都懂**
-  DeepSeek 目前是 1017 版，不是 1214 版，可能后续会更新可以先领后面用

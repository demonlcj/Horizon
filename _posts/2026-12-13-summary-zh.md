---
layout: default
title: "Horizon Summary: 2026-12-13 (ZH)"
date: 2026-12-13
lang: zh
---

> 从 27 条内容中筛选出 5 条重要资讯。

---

**科技新闻**
1. [Microsoft Edge 让 PWA 安装更简单](#item-tech-news-1) ⭐️ 6.0/10
2. [Datasette 支持 Bluesky 登录的新插件](#item-tech-news-2) ⭐️ 6.0/10
3. [Hacker News 用户对本地 AI 和可再生能源的乐观看法](#item-tech-news-3) ⭐️ 5.0/10
4. [TableTop-Beamer：桌面桌游投影映射](#item-tech-news-4) ⭐️ 5.0/10
5. [MiniMax M Plan 新增 DeepSeek Flash 模型](#item-tech-news-5) ⭐️ 5.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Microsoft Edge 让 PWA 安装更简单](https://blogs.windows.com/msedgedev/2026/12/10/making-the-web-a-better-place-to-discover-and-install-apps/) ⭐️ 6.0/10

Microsoft Edge 浏览器简化了 Progressive Web Apps \(PWAs\) 的安装流程。这项变更使安装 PWA 变得更加容易，让用户能够像安装原生应用一样轻松地将网页应用添加到设备上。该改进针对用户和开发者开放了更好的应用发现和安装体验，并参考了开源项目。

hackernews · sandromaglione · 12月13日 00:21 · [社区讨论](https://news.ycombinator.com/item?id=50871407)

**「Microsoft Edge PWA 安装支持」** 渐进式网页应用（PWA）允许用户将网页应用安装到设备主屏幕或任务栏，提供类似原生应用的体验，包括离线访问和推送通知。在 Microsoft Edge 中，用户可以通过将网站添加到任务栏或使用安装提示来安装 PWA。这些功能已在 Edge 中提供了一段时间，为用户提供了便捷的网页应用使用体验。

**「影响」** Edge 用户现在可以更方便地安装和使用 PWAs，这将帮助 Web 应用与原生应用竞争。

**「社区讨论」** 社区成员讨论了 Apple 公司是否会效仿这一功能，因为它涉及应用商店的收入问题。一些用户分享了在组织内部应用商店中使用此功能部署应用的经验，而其他人则指出开源项目可能未完全实现所述功能。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://learn.microsoft.com/en-us/microsoft-edge/progressive-web-apps/ux">Use Progressive Web Apps (PWAs) in Microsoft Edge</a></li>
<li><a href="https://www.ninjaone.com/blog/install-pwas-on-microsoft-edge-in-windows/">How to Install PWAs on Microsoft Edge in Windows 10 | NinjaOne</a></li>
<li><a href="https://www.thewindowsclub.com/install-pwa-using-the-new-microsoft-edge-browser">How to install PWA on Microsoft Edge browser - The Windows Club</a></li>

</ul>
</details>

**标签**: `#PWA`, `#Microsoft Edge`, `#Web Apps`, `#App Installation`, `#Web Standards`

---

<a id="item-tech-news-2"></a>
### [Datasette 支持 Bluesky 登录的新插件](https://simonwillison.net/2026/Dec/12/sign-in-with-bluesky/) ⭐️ 6.0/10

Simon Willison 发布了新的 Datasette 插件 datasette-auth-atproto 0.1，该插件允许用户使用 Bluesky 账户或任何兼容的 AT 协议标识符登录 Datasette 实例。

与之前的 datasette-auth-github 插件不同，此插件无需先配置 OAuth 提供商，直接安装即可使用。

视频还介绍了 Datasette 认证和权限的完整文档。

rss · Simon Willison · 12月12日 23:54

**「Datasette 身份验证与 AT 协议」** Datasette 是一个用于数据探索和分析的开源工具，它允许用户通过 Web 界面查询 SQLite 数据库。早在 0.44 版本中，Datasette 将身份验证和权限功能整合为核心特性，用户可以通过插件系统添加不同的身份验证方式。AT Protocol 是 Bluesky 等社交平台使用的去中心化协议，它允许用户使用其标识符（如 handle）进行身份验证，而无需传统的 OAuth 配置。

**「认证便利性提升」** Datasette 用户无需额外 OAuth 配置即可使用 Bluesky 登录，提升了实例的认证便利性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://bsky.network/docs/oauth-client/">OAuth | Bluesky Protocol Services</a></li>
<li><a href="https://github.com/simonw/datasette/blob/main/docs/authentication.rst">datasette / authentication .rst at main · simonw/ datasette · GitHub</a></li>
<li><a href="https://simonwillison.net/2020/Jun/12/annotated-release-notes/">Datasette 0.44: The annotated release notes | Simon Willison’s Weblog</a></li>

</ul>
</details>

**标签**: `#datasette`, `#authentication`, `#atproto`, `#bluesky`, `#permissions`

---

<a id="item-tech-news-3"></a>
### [Hacker News 用户对本地 AI 和可再生能源的乐观看法](https://news.ycombinator.com/item?id=50872798) ⭐️ 5.0/10

一个 Hacker News 线程“Ask HN: What are you optimistic about?”收集了用户对本地 AI 进步、可再生能源、去全球化和个人健康突破的乐观看法。用户分享了 Qwen4 在 Strata 硬件上以超过 40 tokens/s 的速度运行并支持 500k 上下文的体验，这在消费级笔记本电脑上实现了显著的 AI 性能提升。这代表了本地 AI 模型在消费者设备上的重大进步。此外，用户还讨论了文化去数字化趋势以及可再生能源成本下降带来的 CO2 排放减少和政治经济影响变化。

hackernews · joddystreet · 12月13日 04:16

**「Edge.org 年度问题」** Edge.org 年度问题系列始于 2007 年，由该平台发起的年度问题“您对什么感到乐观？”邀请思想家分享乐观观点。本次 Hacker News 讨论线程正是用户们对这一问题的集体回应，试图在社区中延续这一传统。

**「社区讨论」** 评论者强调本地 AI 模型如 Qwen4 在消费硬件上的实际运行体验，指出它比几年前需要 RPC 连接的模型智能得多。另一些用户提到文化去全球化和可再生能源改进带来的积极影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="http://www.edge.org/annual-question/what-are-you-optimistic-about">WHAT ARE YOU OPTIMISTIC ABOUT ? | Edge . org</a></li>

</ul>
</details>

**标签**: `#AI`, `#Hacker News`, `#local models`, `#renewable energy`, `#community discussion`

---

<a id="item-tech-news-4"></a>
### [TableTop-Beamer：桌面桌游投影映射](https://github.com/McFredward/TableTop-Beamer) ⭐️ 5.0/10

TableTop-Beamer 是一款开源的大气投影映射系统，专为桌面桌游设计。它使用投影仪和摄像头在桌面上投射视觉效果，增强了桌游的沉浸感。该系统构建于现有的 AR 概念之上，已在 GitHub 上开源，供爱好者使用。

hackernews · coconutrandom · 12月12日 17:02 · [社区讨论](https://news.ycombinator.com/item?id=50867196)

**「先前开发」** 投影映射、物理用户界面和手势等技术多年来一直存在，但将它们整合到用户可编程的编辑环境中是一个重要的先驱发展，如 DynamicLand 系统所展示的那样。这为将类似技术应用于桌面游戏提供了基础。

**「社区反馈」** SubiculumCode 表示该系统会分散玩家的想象力，并增加游戏主持人的准备负担。Animats 则认为它类似于 DynamicLand，具有游戏潜力。

<details><summary>参考链接</summary>
<ul>
<li>Notes from Dynamicland: Geokit | Hacker News</li>
<li>Dynamicland &amp; me - cwervo.com</li>
<li>A visit to Dynamicland « Gian Pablo Villamil</li>

</ul>
</details>

**标签**: `#projection mapping`, `#tabletop games`, `#augmented reality`, `#open source`, `#HCI`

---

<a id="item-tech-news-5"></a>
### [MiniMax M Plan 新增 DeepSeek Flash 模型](https://mp.weixin.qq.com/s/fKaKM2HxsXkFTxJJfubkvw) ⭐️ 5.0/10

MiniMax 于 12 月 13 日在其 M Plan 订阅套餐中上线自行部署的 DeepSeek Flash 模型。用户可在 MiniMax Code 及其他智能体工具中调用该模型。在常见基础研发任务中，M4 负责规划和把关，DeepSeek Flash 执行检索、编码和测试，效果接近 M4 单独运行，Token 成本降低 72%。

telegram · zaihuapd · 12月13日 08:25

**「DeepSeek V4.1 Flash 模型发布」** DeepSeek V4.1 Flash 模型已于 2026 年 10 月 17 日发布，其定价为每百万输入 token 0.30 美元和每百万输出 token 1.20 美元。

**「用户影响」** M Plan 订阅用户可将编码任务的 Token 成本降低 72%，同时保持接近 M4 单独运行的性能。

<details><summary>参考链接</summary>
<ul>
<li>DeepSeek V4.1 Flash 1017 Models - Intelligence, Performance &amp; Price Comparison | Artificial Analysis</li>

</ul>
</details>

**标签**: `#DeepSeek Flash`, `#MiniMax M Plan`, `#AI coding agents`, `#model integration`, `#token cost optimization`

---
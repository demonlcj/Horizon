---
layout: default
title: "Horizon Summary: 2026-12-20 (ZH)"
date: 2026-12-20
lang: zh
---

> 从 28 条内容中筛选出 20 条重要资讯。

---

**科技新闻**
1. [OpenAI 证明 BSD 秩猜想并完成 Lean 形式化](#item-tech-news-1) ⭐️ 9.0/10
2. [Claude API 费用高昂的替代方案](#item-tech-news-2) ⭐️ 7.0/10
3. [1Password 因假工作面试泄露停止支持 Linux 企业设备](#item-tech-news-3) ⭐️ 7.0/10
4. [Anthropic 谨慎发布 Claude 模型引发科学自由争议](#item-tech-news-4) ⭐️ 7.0/10
5. [datasette.io 基于 Datasette 的幕后构建](#item-tech-news-5) ⭐️ 7.0/10
6. [腾讯 WorkBuddy 集成阿里 Qwen4-Max 模型](#item-tech-news-6) ⭐️ 7.0/10
7. [博客园因发布 170 万篇假文污染 AI 搜索被罚 100 万元](#item-tech-news-7) ⭐️ 7.0/10
8. [OpenAI 推出 ChatGPT 智能 UI](#item-tech-news-8) ⭐️ 7.0/10
9. [国家安全部披露 Optimizely 漏洞攻击 178 机构](#item-tech-news-9) ⭐️ 7.0/10
10. [马斯克宣布 Grok 使用限额遵循收支平衡或用户授权原则](#item-tech-news-10) ⭐️ 7.0/10
11. [盲人如何感知代码](#item-tech-news-11) ⭐️ 6.0/10
12. [苹果招聘 Siri 智能体建模工程师](#item-tech-news-12) ⭐️ 6.0/10
13. [Claude Opus 5.5 拒绝生物相关代码生成](#item-tech-news-13) ⭐️ 5.0/10
14. [MIT + 无 Claude 许可证 \(MITNC-1.0\)](#item-tech-news-14) ⭐️ 5.0/10
15. [AI Summit 参与者对 AI 编码助手的态度分歧](#item-tech-news-15) ⭐️ 5.0/10
16. [英伟达董事会致信国会复任黄仁勋](#item-tech-news-16) ⭐️ 5.0/10
17. [复旦大学研制可吞服面条电池](#item-tech-news-17) ⭐️ 5.0/10
18. [Windows 驱动认证要求调整](#item-tech-news-18) ⭐️ 5.0/10
19. [翻新内存智能手机出货量预计翻倍](#item-tech-news-19) ⭐️ 5.0/10

**财经新闻**
1. [金融监管总局出台银行保险机构金融消费投诉处理办法](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenAI 证明 BSD 秩猜想并完成 Lean 形式化](https://www.alphaxiv.org/pdf/2612.birch-and-swinnerton-dyer-rank-conjecture) ⭐️ 9.0/10

OpenAI 于 12 月 19 日发布论文，证明了有理数域 Q 上所有椭圆曲线的 BSD 秩猜想，即任意椭圆曲线 E 的 E\(Q\) 秩等于 L\(E,s\) 在 s=1 处的零点阶数。该论文同时提供了配套的 Lean 形式化代码，并在 GitHub 上公开。
此外，成果还包括数域上阿贝尔簇的 Tate–Shafarevich 群有限、Q 上椭圆曲线 L 函数的黎曼猜想以及全局函数域上的完整 BSD 公式。Lean 形式化已覆盖上述内容，但未涉及高阶对称幂的推广。

telegram · zaihuapd · 12月20日 01:54

**「伯奇-斯温纳顿-戴尔猜想」** 伯奇-斯温纳顿-戴尔猜想是数论中的核心未解决问题之一。它断言对于有理数域 Q 上的椭圆曲线 E，E\(Q\) 的秩等于 L\(E,s\) 在 s=1 处的零点阶数。该猜想由 Birch 和 Swinnerton-Dyer 于 1965 年提出，是克莱因奖章问题的七个问题之一。

**「形式化验证的实际影响」** 这一成果为使用 Lean 的研究者和开发者提供了 BSD 秩猜想的机器可验证证明，使他们能够直接形式化检查椭圆曲线秩等式和 Tate-Shafarevich 群的有限性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Birch_and_Swinnerton-Dyer_conjecture">Birch and Swinnerton-Dyer conjecture - Wikipedia</a></li>
<li><a href="https://worldattention.com/stories/openai-s-december-2026-claimed-proof-of-the-bsd-rank-conjecture-7a30b59340">OpenAI Claims AI Model Proves BSD Rank Conjecture ...</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#Lean`, `#Formal Verification`, `#BSD Conjecture`, `#Proof Assistants`

---

<a id="item-tech-news-2"></a>
### [Claude API 费用高昂的替代方案](https://lukasschwab.me/blog/gen/dont-pay-claude-api-rates.html) ⭐️ 7.0/10

这篇 Hacker News 博客文章指出，直接支付 Anthropic Claude API 的高昂费用是不必要的。作者推荐使用 OpenRouter 等聚合平台来访问多种低成本 LLM 模型，实现更好的价格性能比。文章提供了实用脚本和混合模型方法，帮助开发者优化 API 成本。

hackernews · lukasschwab · 12月19日 22:47 · [社区讨论](https://news.ycombinator.com/item?id=50971112)

**「Claude API 定价与访问选项」** Claude API 提供付费计划，用户可以通过帮助中心比较这些计划、管理订阅并了解使用限制。Claude.ai 网站提供免费计划以及 Pro、Max、Team 和 Enterprise 等付费计划，允许用户登录或创建账户开始使用。FreeLLMAPI 等工具提供自动故障转移功能，当提供商限速时切换，并支持加密密钥存储和完全自托管，从而帮助用户避免直接支付高昂的 Claude API 使用费用。

**「社区讨论」** 社区评论中，用户分享了使用 OpenRouter 定价的脚本来筛选高 Artificial Analysis 分数的模型，以及 oh-my-pi 工具的“prewalk”功能以优化任务处理。有人还讨论了月度计划与使用定价的巨大差异，并建议根据实际任务调整成本评估。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://support.claude.com/">Home | Claude Help Center</a></li>
<li><a href="https://www.youtube.com/watch?v=lVauGVmaYhA">FreeLLMAPI Connect Claude for 7.4B AI Tokens (Free LLM API ...)</a></li>
<li><a href="https://claude.ai/">Sign in or create an account | Claude .ai</a></li>

</ul>
</details>

**标签**: `#LLM`, `#API costs`, `#cost optimization`, `#AI tools`, `#open source`

---

<a id="item-tech-news-3"></a>
### [1Password 因假工作面试泄露停止支持 Linux 企业设备](https://www.theregister.com/security/2026/12/18/1password-to-ditch-corporate-linux-devices-after-bogus-job-interview-led-to-breach/5317662) ⭐️ 7.0/10

1Password 将停止支持企业 Linux 设备，因为一次由假工作面试引发的安全事件损害了公司的一台 Linux 机器。这次泄露突显了 Linux 设备在企业 MDM 安全管理中的挑战。

1Password 决定立即停止对类似设备的支持，以保护其企业客户免受进一步风险。此举要求企业用户评估其 Linux 设备的当前安全状态，并可能转向其他操作系统。

hackernews · taubek · 12月19日 15:15 · [社区讨论](https://news.ycombinator.com/item?id=50965782)

**「背景」** 1Password 将停止支持企业 Linux 设备，是由于一名开发人员被假工作面试骗局欺骗，导致 GitHub 令牌被盗，从而绕过代码审查并暴露客户账户记录。攻击者利用该开发人员个人电脑上建立的 SSH 连接，渗透到法人 Linux 设备。这起事件突显了远程访问协议如 SSH 在混合个人-企业环境中的风险，以及 Linux 端点在企业安全管理中的挑战。

**「影响」** 企业用户现在需要切换到其他操作系统或加强 Linux 设备的 MDM 安全措施，以符合 1Password 的新政策。

**「社区讨论」** 社区讨论指出，1Password 的决定反映了 Linux 设备在企业 MDM 管理中的固有挑战。用户评论认为，核心问题是公司政策禁止远程访问企业设备，但攻击者通过假工作面试绕过了这一限制。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theregister.com/security/2026/12/18/1password-to-ditch-corporate-linux-devices-after-bogus-job-interview-led-to-breach/5317662">1Password to ditch corporate Linux devices after bogus job ...</a></li>
<li><a href="https://thehackernews.com/2026/12/1password-hack-began-with-fake-job.html">1Password Hack Began With a Fake Job Interview and Led to ...</a></li>
<li><a href="https://www.pcmag.com/news/1password-traces-hack-to-developer-scammed-by-fake-job-interview">1Password Traces Hack to Developer Scammed by Fake Job Interview</a></li>

</ul>
</details>

**标签**: `#security`, `#linux`, `#password-management`, `#corporate-devices`, `#1password`

---

<a id="item-tech-news-4"></a>
### [Anthropic 谨慎发布 Claude 模型引发科学自由争议](https://twitter.com/mark_k/status/2134189805395120497) ⭐️ 7.0/10

Anthropic 因谨慎发布先进 AI 模型如 Claude，被指为科学自由带来最大威胁之一。与更开放的替代方案相比，这一策略引发了关于开放科学和 AI 研究的辩论。历史先例表明，技术控制曾被用于限制有害作品的流通。

hackernews · fauigerzigerk · 12月19日 14:06 · [社区讨论](https://news.ycombinator.com/item?id=50965083)

**「Anthropic 的开源风险主张」** 2026 年 10 月，Anthropic 宣布公开发布高级 AI 模型会增加网络攻击等风险。这一立场由公司高管公开警告构成，与更开放的 AI 开发实践形成对比，引发了对科学自由和研究的潜在影响的讨论。

**「对生命科学研究的积极影响」** Anthropic 发布了由 Claude 和其生物学家生成的数百个潜在发现的开放目录，帮助科学家在生命科学领域取得突破。这为研究提供了新的工具。Anthropic 的研究突破了 AI 安全风险。其新基金支持公共利益事业，包括应对 AI 就业影响。

**「社区讨论」** 社区评论中，有人引用 1501 年教皇亚历山大六世关于印刷术控制的言论，认为开放模型因拒绝和持后退最佳模型而更具实用性。另有用户指出公司有自由不发布有风险的产品，但也提到其他模型如 Gemini 的表现优于 Claude。

<details><summary>参考链接</summary>
<ul>
<li>Anthropic Open-Source AI Risk Claim Puts Control Against Openness</li>
<li>Anthropic Exec Warns Open-Source AI Safety Risk [2026]</li>
<li><a href="https://sacra.com/c/anthropic/">Anthropic revenue, valuation &amp; funding | Sacra</a></li>
<li><a href="https://builtin.com/articles/anthropic">What Is Anthropic ? | Built In</a></li>
<li><a href="https://www.wired.com/story/anthropic-wants-to-solve-biology-it-needs-scientists-help/">Anthropic Wants to Solve Biology. It Needs Scientists ’ Help | WIRED</a></li>

</ul>
</details>

**标签**: `#AI safety`, `#Anthropic`, `#open source AI`, `#scientific freedom`, `#AI industry`

---

<a id="item-tech-news-5"></a>
### [datasette.io 基于 Datasette 的幕后构建](https://simonwillison.net/2026/Dec/19/datasette-io/) ⭐️ 7.0/10

datasette.io 网站及其 Advent 日历是建立在 Datasette 框架之上的。文章详细介绍了使用 baked-data 模式来构建这些功能的具体实现方式，以及如何利用 MacWhisper 和 Claude Code 来生成视频转录页面。参见 Simon Willison 的 GitHub 仓库 simonw/datasette.io。

rss · Simon Willison · 12月19日 23:56

**「Baked Data 模式」** Simon Willison 提出的 baked data 模式允许通过将只读数据烘焙到数据库中来高效构建和扩展网站。datasette.io 是一个定制化的 Datasette 安装，使用自定义模板和插件来实现其功能。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://speakerdeck.com/simon/big-opportunities-in-small-data">Big Opportunities in Small Data - Speaker Deck</a></li>
<li><a href="https://github.com/simonw/datasette.io">GitHub - simonw / datasette . io : The official project website for Datasette</a></li>

</ul>
</details>

**标签**: `#datasette`, `#baked-data`, `#open-source`, `#AI-tools`, `#software-architecture`

---

<a id="item-tech-news-6"></a>
### [腾讯 WorkBuddy 集成阿里 Qwen4-Max 模型](https://www.ithome.com/1/044/423.htm) ⭐️ 7.0/10

腾讯 WorkBuddy 于 12 月 19 日宣布内置模型接入阿里最新一代千问大模型 Qwen4-Max。该模型拥有 2.4 万亿参数，具备原生视觉能力，支持百万 token 上下文窗口。因资源紧张，目前订阅用户优先调用，腾讯称有资源后将逐步向所有用户开放。界面显示，Qwen4-Max 消耗速度为 0.53 倍率。

telegram · zaihuapd · 12月19日 06:25

**「Qwen4-Max 模型概述」** 阿里千问发布了 Qwen4-Max，这是最新一代旗舰多模态模型。该模型拥有 2.4 万亿参数，具备原生视觉能力，支持百万 token 上下文窗口。该模型目前已在 QwenCloud 上通过 Token 计划和 API 开放。

<details><summary>参考链接</summary>
<ul>
<li>Alibaba Unveils Qwen4-Max: New AI Teammate for Work, Creativity, and ...</li>
<li>Qwen4-Max - Alibaba Cloud Model Studio</li>
<li>Alibaba touts 62% lower task costs with Qwen4-Max, adds ... - InfoWorld</li>

</ul>
</details>

**标签**: `#AI model integration`, `#Qwen4-Max`, `#Tencent WorkBuddy`, `#Alibaba LLM`, `#large language models`

---

<a id="item-tech-news-7"></a>
### [博客园因发布 170 万篇假文污染 AI 搜索被罚 100 万元](https://www.landian.news/archives/156159.html) ⭐️ 7.0/10

博客园运营主体被监管机构罚款 100 万元，原因是博客园放任客户批量发布大量虚假和违规软文，污染 AI 语料库、干扰 AI 模型输出结果，误导消费者。博客园为 GEO 黑产团伙发文达 170 万篇，日均超过 4000 篇，平均每篇仅 3 元。监管机构责令博客园立即停止违法行为、停止付费发帖业务、立即清理软文。

telegram · zaihuapd · 12月19日 10:32

**「生成式 AI 搜索污染概念」** 生成式 AI 搜索引擎的运行高度依赖于网络上公开可用的语料数据。黑产团伙利用 GEO 技术批量创建低质量软文以污染 AI 语料库和干扰 AI 模型输出结果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.guancha.cn/ChanJing/2026_12_18_913075.shtml">知名网站因 AI 投毒被 罚 100 万 ！ 滥发 170 万 篇 GEO 软 文</a></li>

</ul>
</details>

**标签**: `#AI data quality`, `#SEO spam`, `#AI search pollution`, `#regulatory enforcement`, `#black-hat SEO`

---

<a id="item-tech-news-8"></a>
### [OpenAI 推出 ChatGPT 智能 UI](https://openai.com/index/how-we-built-intelligent-ui/) ⭐️ 7.0/10

OpenAI 推出了 ChatGPT 的智能 UI 系统。该系统允许模型为每个回答生成专属的个性化界面，不再局限于文本输出。例如，模型可以生成图画来解释难懂的概念，或者搭建工具来帮助用户完成任务。该界面是根据用户和当前任务进行个性化生成的，用户可以通过文字、语音或触控进行交互。

telegram · zaihuapd · 12月20日 00:01

**「背景」** ChatGPT 是 OpenAI 开发的基于大型语言模型的对话式人工智能工具。智能 UI 是对这一系统的扩展，允许模型生成视觉化和交互式的界面来增强用户体验。

**标签**: `#OpenAI`, `#ChatGPT`, `#Intelligent UI`, `#AI User Interface`, `#Paradigm Shift`

---

<a id="item-tech-news-9"></a>
### [国家安全部披露 Optimizely 漏洞攻击 178 机构](https://mp.weixin.qq.com/s/Bmow0vF0ZcqGOUW_AewdVA) ⭐️ 7.0/10

中国国家安全部披露，攻击者利用网站优化平台 Optimizely 的漏洞，向 BBC、CNN、汇丰银行、Zoom、宜家等 178 个机构的官网注入恶意代码。恶意脚本经平台官方 CDN 随正常资源下发，受害网站服务器未被攻破。事发当日恶意载荷被改写 26 次，攻击者钱包已收到多笔加密货币。

telegram · zaihuapd · 12月20日 03:02

**「Optimizely 漏洞利用背景」** Optimizely 是一家网站优化和实验平台，提供实验服务和性能优化功能。2026 年 11 月 16 日，未经授权的第三方利用其实验服务账户注册流程中的漏洞，向部分客户项目注入恶意 JavaScript 代码。这些代码通过 Optimizely 官方 CDN 下发到受害网站的正常资源中，导致多个知名机构网站受到影响。Optimizely 已确认该漏洞并进行修复。

**「安全后果」** 178 个受影响机构的官网通过官方 CDN 注入恶意代码，可能导致访问者遭受恶意代码攻击。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.igorslab.de/zh/optimizely-vulnerability-178-corporate-websites-payment-data-zh-cn/">Optimizely 漏 洞 ：178家网站受影响 | igor´sLAB</a></li>
<li><a href="https://www.epochtimes.com/b5/26/11/17/n14890169.htm">Optimizely 安 全 漏 洞 遭 利 用 178家网站被入侵 | 大纪元</a></li>
<li>Security Advisory: Web Experimentation Security Incident (Updated November 19, 2026) – Support Help Center</li>

</ul>
</details>

**标签**: `#Optimizely vulnerability`, `#supply chain attack`, `#CDN security`, `#web security`, `#cyber incident`

---

<a id="item-tech-news-10"></a>
### [马斯克宣布 Grok 使用限额遵循收支平衡或用户授权原则](https://x.com/elonmusk/status/2134430783687499789) ⭐️ 7.0/10

埃隆·马斯克宣布，Grok 机器人的使用限额将遵循“收入至少持平或允许用于训练”的原则。这要求要么 Grok 的使用收入至少达到收支平衡，要么用户明确允许其数据被用于训练模型。

马斯克表示，如果继续亏损且无法通过训练改进 Grok，则该模式不可持续。他未公布具体的限额数值或实施时间表。

这一政策旨在平衡收入可持续性和用户数据使用权，对 AI 服务的用户和开发者有直接影响。

telegram · zaihuapd · 12月20日 03:36

**「Grok 使用限额的经济基础」** Grok 机器人的使用限额政策是基于其开发和改进的实际需求制定的。马斯克表示，既亏钱又不能通过训练改进 Grok，显然不可可持续。这一原则确保了服务的经济可持续性。

**「Grok 使用限额的收入平衡原则」** 根据埃隆·马斯克的声明，Grok 机器人的使用限额将遵循收入至少持平或用户允许数据用于训练的原则。这意味着如果用户消耗的 Grok 服务收入不足以覆盖成本，用户必须明确同意其数据被用于模型训练。这一政策将直接影响用户的隐私选择和数据使用权，同时确保 xAI 能够通过可持续的收入支持 Grok 的持续改进。

<details><summary>参考链接</summary>
<ul>
<li>Musk says Grok usage must break even or users must allow data training</li>
<li>Musk: Grok Bot Must Break Even or Users Must Let It Train - FourWeekMBA</li>
<li>Elon Musk Says Grok 4.8 Will Launch Next Week as Usage Limits Become Tied to Data Training - Hokanews</li>
<li>Musk: Grok Bot Must Break Even or Users Must Let It Train - FourWeekMBA</li>
<li>Musk says Grok usage must break even or users must allow data training</li>
<li>Musk: Grok Bot Limits Need Break-Even or Training Data | CellCog</li>

</ul>
</details>

**标签**: `#Grok`, `#xAI`, `#Elon Musk`, `#AI Policy`, `#Data Privacy`

---

<a id="item-tech-news-11"></a>
### [盲人如何感知代码](https://quin.fyi/posts/what-code-looks-like.html) ⭐️ 6.0/10

这篇博客文章展示了盲人开发者使用屏幕阅读器（如 JAWS、NVDA 和 Emacspeak）时代码的呈现方式。作者 mwcampbell 分享了他的个人编程经历，探讨了这些工具如何帮助盲人程序员高效工作。文章包括具体的技术细节和音频示例，强调了无障碍技术的关键作用。

hackernews · mwcampbell · 12月19日 14:10 · [社区讨论](https://news.ycombinator.com/item?id=50965110)

**「屏幕阅读器技术」** 代码在视觉界面中以布局和颜色呈现，但盲人开发者使用屏幕阅读器将其转换为可听或可触形式。这些工具将代码内容以语音或点字模式传达，使开发者能够感知代码的结构和语法。

**「社区讨论」** 社区讨论中，monatis 作为盲人 AI 研究员强调了他坚持使用 JAWS 的原因，因为熟悉其快捷键和功能。dekhn 分享了 Google 工程师 T. V. Raman 使用 Emacspeak 的经历，这是一种高度空间压缩的语音形式。其他用户提到听力保真度和类似盲人编程的个人故事。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://quin.fyi/posts/what-code-looks-like.html">What code looks like when you&#x27;re blind - quin.fyi</a></li>
<li><a href="https://zeli.app/story/50965110">What Code Looks Like When You&#x27;re Blind · Hacker News | Zeli</a></li>
<li><a href="https://daily.dev/posts/what-code-looks-like-when-you-re-blind-kle2a8phz">What code looks like when you&#x27;re blind - daily.dev</a></li>

</ul>
</details>

**标签**: `#accessibility`, `#screen readers`, `#blind developers`, `#software engineering`, `#open source`

---

<a id="item-tech-news-12"></a>
### [苹果招聘 Siri 智能体建模工程师](https://weibo.com/1642634100/RwM1rugEr) ⭐️ 6.0/10

苹果库比蒂诺的 Siri 团队本周发布招聘信息，寻找“机器学习研究工程师：Siri 智能体建模”职位。该职位负责训练能执行任务的大语言模型，并优化速度和效率，使其能在设备本地运行。招聘信息未披露发布时间和功能规划。彭博社记者古尔曼此前报道称，苹果最快可能在 2027 年推出更主动的智能体版 Siri。

telegram · zaihuapd · 12月20日 04:23

**「背景」** 苹果的招聘职位旨在训练可在设备本地高效运行的任务型大语言模型，以支持 Siri 智能体代理。这一工作延续了苹果机器学习研究部门先前在设备端部署大型语言模型的努力，例如使用 Core ML 框架运行 Llama 3.1 模型。这些优化有助于实现隐私保护和跨平台高效部署。

**「本地 Siri 智能体的潜在改进」** 苹果招聘 Siri 智能体建模工程师将支持开发可在设备本地运行的任务型大模型，这将使 Apple Intelligence 用户受益于更高效和隐私保护的本地 Siri 体验。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.mediabistro.com/jobs/3542100849-senior-ml-research-engineer-on-device-siri-agent-modeling">Senior ML Research Engineer , On - Device Siri Agent Modeling Job...</a></li>
<li><a href="https://machinelearning.apple.com/research/core-ml-on-device-llama">On Device Llama 3.1 with Core ML - Apple Machine Learning Research</a></li>
<li><a href="https://machinelearning.apple.com/research/introducing-apple-foundation-models">Introducing Apple’s On-Device and Server Foundation Models</a></li>
<li><a href="https://machinelearning.apple.com/research/apple-foundation-models-2025-updates">Updates to Apple’s On-Device and Server Foundation Language ...</a></li>
<li><a href="https://powergentic.beehiiv.com/p/how-apple-intelligence-runs-ai-locally-on-device-architecture-comparisons-and-privacy-explained">How Apple Intelligence Runs AI Locally On-Device ...</a></li>

</ul>
</details>

**标签**: `#Apple`, `#Siri`, `#On-device AI`, `#Large Language Models`, `#Machine Learning`

---

<a id="item-tech-news-13"></a>
### [Claude Opus 5.5 拒绝生物相关代码生成](https://news.ycombinator.com/item?id=50968353) ⭐️ 5.0/10

Claude Opus 5.5 最近开始拒绝生成与生物学相关的代码。生物医学研究人员在使用 Claude For Science 订阅后报告称，该模型会显示安全防护已触发会话，并拒绝处理血液细胞深度学习模型的代码以及开发通用生物信息学工具的资助提案。用户指出之前的 Fable 5.2 版本仍能正常工作。

hackernews · f6v · 12月19日 18:29

**「Claude Opus 5.5 的生物安全 safeguards」** Opus 5.5 是 Anthropic 推出的前沿大语言模型，该模型通过生物安全 safeguards 限制与生物学相邻的代码生成任务。这位生物医学博士后用户报告称，模型拒绝处理血细胞数据分析和生物信息学工具开发的代码，即使数据来自健康捐献者。相比之下，之前的 Fable 5.2 版本仍能正常工作，这突显了模型安全策略在版本间的变化。

**「实际影响」** 这一变化直接影响了生物医学研究人员使用 AI 辅助代码生成的效率，他们可能需要切换到其他模型或等待企业合同解锁相关防护。

**「社区讨论」** 社区成员指出，Anthropic 可能通过此举测试商业模式，将前沿模型的特定能力（如生物制药深度学习模型）锁定在安全防护后，企业合同可解锁这些能力。评论者还提到 Claude 在生物和化学领域的不可靠性，以及甚至连研究主题也被拒绝的情况。

**标签**: `#AI safety`, `#LLM refusals`, `#Claude`, `#biomedical AI`, `#model deployment`

---

<a id="item-tech-news-14"></a>
### [MIT + 无 Claude 许可证 \(MITNC-1.0\)](https://github.com/the-shop/mitnc) ⭐️ 5.0/10

开发者发布了 MIT + NO CLAUDE License \(MITNC-1.0\)，这是一个针对 Anthropic Claude 模型使用限制的声明性许可证。该许可证基于 MIT 许可证，添加了禁止将代码用于 Claude AI 的条款。此举源于 Anthropic 模型拒绝处理生物学相关代码的情况，反映了开源开发者对公司 AI 政策的立场。

hackernews · grej · 12月19日 16:14 · [社区讨论](https://news.ycombinator.com/item?id=50966598)

**「背景」** Anthropic 的 Claude AI 模型因生物安全考量拒绝处理生物学和生物技术相关提示，这引发了开发者对开源与企业 AI 限制的讨论。MIT + NO CLAUDE License \(MITNC-1.0\) 正是对此类限制的回应，授予标准 MIT 权限给所有用户，但明确排除 Anthropic 及其关联方。

**「潜在影响」** 此许可证可能影响部分开源开发者在选择 AI 工具时的决策，促使他们考虑替代方案或坚持开源许可，但目前尚未观察到显著的行业变革。

**「社区讨论」** HN 评论者认为此许可证更多是作为声明而非实际法律工具，类似于 Stuart Semple 的艺术材料限制或 Douglas Crockford 的善恶声明。相关线程讨论了 Claude 模型拒绝生物代码以及 Anthropic 可能威胁科学自由的问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/the-shop/mitnc">GitHub - the-shop/mitnc: MIT + NO CLAUDE License (MITNC-1.0 ...</a></li>
<li><a href="https://partnerinai.com/blogs/claude-biotech-safety-restrictions-why-biology-prompts-get-flagged">Claude biotech safety restrictions: why biology prompts get ...</a></li>

</ul>
</details>

**标签**: `#open-source`, `#AI-licensing`, `#Anthropic`, `#Claude`, `#license`

---

<a id="item-tech-news-15"></a>
### [AI Summit 参与者对 AI 编码助手的态度分歧](https://simonwillison.net/2026/Dec/19/maciej-ceglowski/) ⭐️ 5.0/10

在 AI Summit 期间，参与者之间存在明显的态度分歧。那些使用 AI 编码助手的参与者完全相信 AI 是变革性技术，而人文和社会科学领域的参与者则将其视为过度炒作的工具，理由是涉及大规模版权侵犯和生成糟糕的写作。跨越这一代码/文本分歧进行辩论时，很难不显得居高临下或像教派成员。

rss · Simon Willison · 12月19日 21:53

**「背景」** AI Summit 是讨论人工智能技术的会议。AI 编码助手是利用人工智能生成代码的工具。

**标签**: `#AI coding assistants`, `#AI adoption`, `#AI summit`, `#tech divide`, `#Maciej Cegłowski`

---

<a id="item-tech-news-16"></a>
### [英伟达董事会致信国会复任黄仁勋](https://yro.slashdot.org/story/26/12/19/018254/nvidias-board-tells-congress-it-had-to-bring-jensen-huang-back) ⭐️ 5.0/10

英伟达董事会致信参议员布克，称黄仁勋 11 月 11 日辞职后，董事会于次日开始与特朗普政府接触，并于 11 月 12 日至 16 日与国家情报总监克莱顿和财政部长贝森特交谈。11 月 22 日，董事会收到副总统万斯的国家安全顾问西姆斯的答复，确认复任不构成国家安全风险。董事会决定复任黄仁勋，因为没有明显的接任人选，且担心失去他的领导会影响公司前景。

telegram · zaihuapd · 12月19日 05:34

**「黄仁勋复任 CEO 的背景」** 英伟达首席执行官黄仁勋于 2026 年 11 月 11 日辞职后，董事会开始与特朗普政府官员接触，以寻求领导层建议。11 月 12 日至 16 日，董事会与国家情报总监克莱顿和财政部长贝森特进行了会谈，随后在 11 月 22 日收到副总统万斯的国家安全顾问西姆斯关于复职不构成国家安全风险的答复。董事会随后决定复任黄仁勋作为 CEO，原因是缺乏明显的接任人选，并担心公司失去其领导后的前景。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nytimes.com/2026/12/18/technology/nvidia-board-congress-letter-jensen-huang.html">Nvidia’s board tells Congress it had to bring Jensen Huang ...</a></li>
<li><a href="https://www.politico.com/live-updates/2026/12/18/congress/bessent-clayton-spoke-with-nvidias-board-before-huangs-return-01221554">Bessent, Clayton spoke with Nvidia’s board before Huang’s return</a></li>
<li><a href="https://finance.yahoo.com/technology/article/letter-raises-questions-about-when-nvidia-board-decided-to-bring-back-jensen-huang-as-ceo-215251935.html?fr=sycsrp_catchall">Letter raises questions about when Nvidia board decided to ...</a></li>

</ul>
</details>

**标签**: `#NVIDIA`, `#Jensen Huang`, `#CEO`, `#US Congress`, `#AI hardware`

---

<a id="item-tech-news-17"></a>
### [复旦大学研制可吞服面条电池](https://www.tomshardware.com/peripherals/wearable-tech/scientists-build-edible-noodle-battery-to-power-implanted-devices-digestible-energy-source-stores-enough-power-to-run-pacemakers-nerve-stimulators-daily) ⭐️ 5.0/10

复旦大学研究人员研制出可吞服的“B-noodle”面条电池，以胃液作为电解质，为植入设备供电。该电池长度 5 厘米，储存 11 毫瓦时的能量，约为起搏器等设备每日所需能量的 18 倍。但由于胃肠蠕动和消化液的影响，该电池仅能在体内工作 24 小时。研究已在啮齿动物和猪身上测试，未见不良反应，但锌用量接近人体安全摄入上限，测试仅 30 天，而植入设备需使用数年至数十年。

telegram · zaihuapd · 12月19日 11:44

**「锌-金双电极电池系统」** 该可吞服电池基于锌-金双电极生物相容性电池系统，使用胃液作为天然电解质。该系统允许电池在体内环境中运行，为植入式医疗设备提供能量。

**「技术影响」** 该研究可能为开发更持久的植入式医疗设备提供新思路，但目前仅在动物实验中验证，锌摄入量接近安全上限，且功能持续时间有限，需进一步优化才能用于人体。

<details><summary>参考链接</summary>
<ul>
<li>Eating battery noodles for in-body power - Science</li>
<li>Biodegradable “battery noodles” could offer a new route to powering ...</li>
<li>Edible &#x27;Battery Noodles&#x27; Power Biomedical Implants</li>

</ul>
</details>

**标签**: `#edible battery`, `#biocompatible energy storage`, `#implantable medical devices`, `#Fudan University`, `#wearable hardware`

---

<a id="item-tech-news-18"></a>
### [Windows 驱动认证要求调整](https://techcommunity.microsoft.com/blog/hardware-dev-center/driver-certification-requirements-are-changing-attestation-signing-for-testing-w/4583417) ⭐️ 5.0/10

微软调整 Windows 驱动认证要求。自 2027 年下半年起，面向零售 Windows 设备的正式驱动须通过硬件实验室套件（HLK）测试，并经由 Windows 硬件兼容性计划（WHCP）签名。Attestation 签名仅保留用于测试与预发布验证。Microsoft 计划在 2028 年上半年逐步弃用非即插即用（non-PnP）软件驱动的 Attestation 签名，新合作伙伴自 2027 年下半年开始过渡。已签名并安装的驱动不受影响，零售设备未来如何对待 Attestation 签名驱动尚待确定。

telegram · zaihuapd · 12月19日 13:16

**「Windows 驱动 WHCP 签名要求」** Windows 驱动的安全认证由 Windows 硬件兼容性计划 \(WHCP\) 管理，包括代码签名要求。使用 EV 证书签名的驱动可通过 WHCP 认证。Attestation 签名主要用于测试和预发布验证场景。

**「驱动作者与 OEM 的合规影响」** 从 2027 年下半年起，零售 Windows 设备的正式驱动必须通过 HLK 测试并获得 WHCP 签名，驱动作者和 OEM 需更新认证流程以确保驱动被信任部署；现有已签名的驱动不受影响，但非即插即用驱动的 Attestation 签名将从 2028 年起逐步弃用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://learn.microsoft.com/en-us/windows-hardware/drivers/dashboard/code-signing-reqs">Driver Code Signing Requirements - Windows... | Microsoft Learn</a></li>
<li><a href="https://windowsforum.com/threads/windows-11-insider-kernel-driver-trust-tightened-with-whcp-first.405069/">Windows 11 Insider: Kernel Driver Trust Tightened with WHCP First</a></li>
<li><a href="https://eztoolset.com/microsoft-signed-malicious-windows-drivers-used-in-ransomware-attacks/">Microsoft - Signed Malicious Windows Drivers : POORTRY Explained</a></li>
<li><a href="https://techcommunity.microsoft.com/blog/windows-itpro-blog/advancing-windows-driver-security-removing-trust-for-the-cross-signed-driver-pro/4504818">Advancing Windows driver security: Removing trust for the ...</a></li>
<li><a href="https://windowsforum.com/news/april-2026-windows-11-driver-security-whcp-replaces-cross-signing-default.412194/">April 2026 Windows 11 Driver Security: WHCP Default</a></li>
<li><a href="https://windowsforum.com/news/microsoft-tightens-driver-attestation-and-whcp-rules-impact-on-drivers-and-it.384800/">Microsoft Tightens Driver Attestation &amp; WHCP: Impact on IT</a></li>

</ul>
</details>

**标签**: `#Windows Drivers`, `#Microsoft Certification`, `#Hardware Compatibility`, `#Driver Signing`, `#Windows Security`

---

<a id="item-tech-news-19"></a>
### [翻新内存智能手机出货量预计翻倍](https://mp.weixin.qq.com/s/gLxtWfAOfoIlJgR5WNlJzA) ⭐️ 5.0/10

根据调研机构数据，2026 年全球约有 2000 万台智能手机搭载翻新回收内存，至 2027 年预计将增至 5000 多万台，约占智能手机总出货量的 5%。这一增长主要由内存价格大幅上涨驱动，12 GB+256 GB 存储组合的采购价在一年内从 500 元攀升至 2200 元，小米集团合伙人卢伟冰指出成本上涨近 4 倍。回收芯片的价格低 40% 至 60%，主要来源于废旧手机主板的拆解与翻新。目前主流品牌厂商尚未采用此类内存，主要用于售价较低、外观模仿旗舰机型的非正规产品。

telegram · zaihuapd · 12月19日 14:51

**「内存价格上涨的背景」** 内存价格大幅上涨是采用翻新回收内存的主要诱因。回收芯片价格低 40%至 60%，主要来源于废旧手机主板的拆解与翻新。这使得非正规产品能够以较低成本生产。

**「翻新内存手机的潜在风险」** 消费者可能在不知情的情况下购买使用翻新内存的低价手机。这增加了品牌实施严格质量检查、前置披露和明确保修政策的责任，以确保买家充分了解他们在购买什么。

<details><summary>参考链接</summary>
<ul>
<li>Counterpoint Research on X: &quot;Refurbished Memory to Power ...</li>
<li>Refurbished Memory to Power Over 50 Million Smartphones in…</li>
<li><a href="https://microtrend.org/50-million-phones-will-run-on-refurbished-ram-in-2027-heres-why/">50 million phones will run on refurbished RAM in... - microtrend.org</a></li>
<li><a href="https://counterpointresearch.com/en/insights/refurbished-memory-to-power-over-50-million-smartphones-in-2027">Refurbished Memory to Power Over 50 Million Smartphones in</a></li>
<li><a href="https://www.globalsources.com/sourcing-digest/smartphone-makers-use-refurbished-memory-chips-to-contain-costs/">Smartphone makers use refurbished memory chips... | Global Sources</a></li>
<li><a href="https://www.techradar.com/phones/over-50-million-phones-launched-in-2027-could-come-with-refurbished-memory-inside-and-buyers-are-in-the-dark-about-the-cost-cutting-trick">Over 50 million phones launched in 2027 could come with refurbished ...</a></li>

</ul>
</details>

**标签**: `#refurbished memory`, `#smartphone supply chain`, `#memory prices`, `#hardware market trends`, `#Counterpoint Research`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [金融监管总局出台银行保险机构金融消费投诉处理办法](https://weibo.com/1642634100/RwGmKiR1G) ⭐️ 7.0/10

国家金融监督管理总局 18 日出台《银行保险机构金融消费投诉处理管理办法》，规定事实清楚、争议简单的投诉须在 10 个工作日内处理解决，情况复杂的可延长至 30 天。消费者对处理结果不满意，可在 30 天内向上一级机构申请核查，最高可至总行、总公司。

telegram · zaihuapd · 12月19日 10:20

**「背景」** 2023 年 5 月，国家金融监督管理总局正式挂牌，标志着我国金融监管机构改革迈出重要一步，将原本分属于人民银行、银保监会和证监会的金融消费者/投资者保护职责统一收归该总局管理。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://juejin.cn/post/7354951908007378956">juejin.cn/post/7354951908007378956</a></li>

</ul>
</details>

**标签**: `#financial regulation`, `#consumer protection`, `#banking`, `#insurance`, `#complaint handling`

---
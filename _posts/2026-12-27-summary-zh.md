---
layout: default
title: "Horizon Summary: 2026-12-27 (ZH)"
date: 2026-12-27
lang: zh
---

> 从 23 条内容中筛选出 15 条重要资讯。

---

**科技新闻**
1. [Rust 重写的开源微信客户端，复刻原生协议](#item-tech-news-1) ⭐️ 8.0/10
2. [Proxmox VE 容器控制台漏洞允许主机 root 权限](#item-tech-news-2) ⭐️ 7.0/10
3. [朝鲜黑客利用美国 AI 行窃逾 1400 名受害者文件](#item-tech-news-3) ⭐️ 7.0/10
4. [Antigravity 开放云端部署，所有用户可直接发布应用](#item-tech-news-4) ⭐️ 7.0/10
5. [笔记本大小开源模型接近前沿 AI](#item-tech-news-5) ⭐️ 6.0/10
6. [软件开发供需失衡：AI 代理时代的困境](#item-tech-news-6) ⭐️ 6.0/10
7. [抖音限制同质化 AI 短剧上传](#item-tech-news-7) ⭐️ 6.0/10
8. [小红书发布 redminitool v0.2.2 CLI 工具](#item-tech-news-8) ⭐️ 6.0/10
9. [生物学的苦涩教训：计算并非总是取胜](#item-tech-news-9) ⭐️ 5.0/10
10. [OpenAI Codex 额度每日重置](#item-tech-news-10) ⭐️ 5.0/10
11. [蚂蚁百灵开源 Ling-3.3-flash 模型](#item-tech-news-11) ⭐️ 5.0/10
12. [中国计划加快数据规则制定，支持 AI 合法使用数据](#item-tech-news-12) ⭐️ 5.0/10
13. [中国芯片设备进口额创纪录 转向东南亚](#item-tech-news-13) ⭐️ 5.0/10
14. [黑客利用 AI 攻击支付机构结算账户，企业损失数百万元](#item-tech-news-14) ⭐️ 5.0/10

**财经新闻**
1. [中国前 11 月工业企业利润增长 14.8%](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Rust 重写的开源微信客户端，复刻原生协议](https://github.com/thisnick/agent-wechat) ⭐️ 8.0/10

GitHub 项目 thisnick/agent-wechat 发布了一个基于 Rust 的开源微信客户端。该客户端完全从零复刻了微信原生协议栈，无需依赖官方客户端或 DLL Hook，支持音视频通话、朋友圈、红包等功能。该项目可编译到 WASM，并提供跨平台支持，包括桌面端、CLI、API 和 AI Agent。作者在不到 11 个月内以单人带 AI 方式完成了 75 万行代码。

telegram · zaihuapd · 12月26日 14:33

**「背景」** 微信原生协议栈复杂，包括加密和 Linux 下的官方数据库读写能力。之前实现依赖官方客户端或 Hook 方式存在版权和稳定性问题。此次 Rust 重写实现了端到端协议复刻，为独立客户端开发提供了新范例。

**「影响」** 该项目为开发者提供了无需官方依赖的独立微信客户端实现，支持 AI Agent 集成。开发者可利用该项目构建兼容性强的跨平台应用，可能影响开源社区和隐私保护工具的开发。

**标签**: `#Rust`, `#Protocol Implementation`, `#WeChat`, `#Open Source`, `#AI Agents`

---

<a id="item-tech-news-2"></a>
### [Proxmox VE 容器控制台漏洞允许主机 root 权限](https://www.stepsecurity.io/blog/proxmox-cve-2026-157312-spiceterm-console-root) ⭐️ 7.0/10

Proxmox VE 存在安全漏洞，允许具有容器控制台访问权限的用户在主机上以 root 权限运行命令。该漏洞影响使用 KVM 和 LXC 技术的 Proxmox VE 超管程序。容器控制台用户通过 VNC 或 SPICE 访问容器后，可以执行主机 root 命令。这不是典型的容器逃逸，而是控制台访问机制中的特权提升缺陷。

hackernews · acossta · 12月26日 17:35 · [社区讨论](https://news.ycombinator.com/item?id=51063954)

**「Proxmox VE 的 LXC 容器控制台访问机制」** Proxmox VE 是一个开源的超融合平台，支持 KVM 虚拟机和 LXC 容器。容器控制台（VNC/SPICE）是 Proxmox VE 提供给用户访问 LXC 容器的接口，此前该接口存在安全漏洞，允许具有容器控制台访问权限的用户在主机上以 root 身份执行命令。

**「主机 root 权限提升」** Proxmox VE 容器控制台用户可通过 spiceterm 或 vncterm 在主机上执行命令并获得 root 权限，这打破了容器与主机的隔离，可能导致整个超虚拟化器被接管。受影响用户应立即升级到修复版本 spiceterm 3.4.3，并限制容器控制台访问权限。

**「社区讨论」** 社区讨论指出，此漏洞允许主机用户通过容器 VNC/SPICE 控制台权限提升为 root，但这并非容器逃逸。用户担心恶意软件可能利用此漏洞感染超管程序，并建议使用微虚拟机替代 LXC 容器以降低风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.stepsecurity.io/blog/proxmox-cve-2026-157312-spiceterm-console-root">Proxmox VE CVE-2026-157312: Console Flaw Lets Container Users ...</a></li>
<li><a href="https://www.stepsecurity.io/blog/proxmox-cve-2026-157312-spiceterm-console-root">Proxmox VE CVE-2026-157312: Console Flaw Lets Container Users ...</a></li>
<li><a href="https://www.rescana.com/post/proxmox-ve-spiceterm-vncterm-cve-2026-157312-hypervisor-takeover-upgrade-now">Proxmox VE Console Flaws Enable Root Hypervisor Takeover (CVE ...</a></li>
<li><a href="https://www.it-connect.tech/proxmox-ve-a-simple-console-access-can-lead-to-full-hypervisor-takeover-cve-2026-157312/">Proxmox VE Console Flaws Allow Root Hypervisor Takeover</a></li>

</ul>
</details>

**标签**: `#Proxmox`, `#LXC`, `#Container Security`, `#Hypervisor Vulnerability`, `#Privilege Escalation`

---

<a id="item-tech-news-3"></a>
### [朝鲜黑客利用美国 AI 行窃逾 1400 名受害者文件](https://www.wsj.com/tech/cybersecurity/north-koreas-hackers-used-american-ai-to-steal-faces-files-and-crypto-64824c5b?st=6SzTEH) ⭐️ 7.0/10

据《华尔街日报》调查，朝鲜黑客利用美国 AI 工具 Claude 开发恶意软件，相关服务器存有窃自超过 1400 名受害者的文件。今年 10 月币安 60 亿美元失窃案前，该团伙已入侵至少 5 名币安员工的电脑，包括 2 名高管。

黑客的 Claude 聊天记录显示，他们试图窃取密码和键盘输入。常见手法是通过虚假视频通话偷录受害者，诱导对方“更新”应用以植入恶意软件，盗取加密货币，并用录像诱骗下一人。

telegram · zaihuapd · 12月26日 05:56

**「人工智能在网络攻击中的作用」** 人工智能工具在网络攻击中的应用已成为国家支持的黑客行动的重要组成部分。朝鲜黑客利用美国 AI 服务如 Claude 来开发恶意软件并策划网络钓鱼攻击，窃取受害者的敏感文件。根据华尔街日报调查，此类活动影响了超过 1400 名受害者，包括币安等加密货币平台的员工。

**「对受害者的数据安全影响」** 朝鲜黑客利用美国 AI 工具针对超过 1400 名受害者，包括币安员工和两名高管，窃取了他们的文件，这直接增加了加密货币平台用户和组织的敏感数据泄露风险，可能导致身份盗用和进一步的网络攻击。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.jpost.com/international/article-919428">North Korean hackers used AI to steal $400M in crypto , WSJ reports</a></li>
<li><a href="https://www.aa.com.tr/en/asia-pacific/north-korean-hackers-use-us-ai-tools-to-steal-over-400m-in-crypto-report/4171981">North Korean hackers use US AI tools to steal over $400M in crypto ...</a></li>
<li><a href="https://www.ainvest.com/news/binance-6-3-billion-heist-haul-frozen-hours-ai-question-answer-2610/">Binance &#x27;s $ 6 .3 Billion Heist: Half the Haul Was Frozen in... | AInvest</a></li>
<li><a href="https://www.jpost.com/international/article-919428">North Korean hackers used AI to steal $400M in crypto, WSJ reports</a></li>
<li><a href="https://www.aa.com.tr/en/asia-pacific/north-korean-hackers-use-us-ai-tools-to-steal-over-400m-in-crypto-report/4171981">Anadolu Ajansı: North Korean hackers use US AI tools to steal over...</a></li>

</ul>
</details>

**标签**: `#AI misuse in cybersecurity`, `#state-sponsored hacking`, `#crypto security threats`, `#Claude AI exploitation`, `#phishing techniques`

---

<a id="item-tech-news-4"></a>
### [Antigravity 开放云端部署，所有用户可直接发布应用](https://x.com/_mohansolo/status/2136898716070227969) ⭐️ 7.0/10

Google DeepMind 宣布 Antigravity 开放云端部署，所有用户可直接发布应用。所有 Antigravity 用户可直接从 Google Cloud 远程代理部署应用，无需本地配置云工具。符合条件的 Google AI Pro 或 Ultra 个人账号免绑信用卡，最多免费部署 10 个线上应用。用户在对话中描述应用后，系统会自动配置 Cloud Run、Firestore、Google 登录，并生成可分享的 HTTPS 链接。

telegram · zaihuapd · 12月27日 03:00

**「Antigravity 平台早期部署教程」** Antigravity 是 Google DeepMind 开发的 AI 代理平台，由 Varun Mohan 领导开发。2026 年 11 月 25 日，Varun Mohan 在 LinkedIn 上分享了其团队最近几周推出的 Gemini 4 Neon 以及代理能力，这为 Antigravity 的功能扩展奠定了基础。2026 年 9 月 8 日发布的 codelab 教程详细指导了如何使用 Antigravity 构建并部署到 Google Cloud，这为最近开放云端部署功能的推出提供了技术基础。

**「部署便利性提升」** 这一功能让符合条件的 Google AI 账号用户无需信用卡即可免费部署最多 10 个应用到 Google Cloud，并获得自动生成的分享链接，简化了 AI 应用从聊天到云端的发布流程。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.linkedin.com/pulse/google-antigravity-lead-varun-mohan-antigravitys-new-agentic-capabilities-pm5fc">Google Antigravity lead Varun Mohan on Antigravity’s new ...</a></li>
<li><a href="https://antigravity.google/docs/apps/">Deploy and host apps | Google Antigravity Docs</a></li>
<li><a href="https://codelabs.developers.google.com/build-and-deploy-gcp-with-antigravity">Build and Deploy to Google Cloud with Antigravity</a></li>

</ul>
</details>

**标签**: `#Google DeepMind`, `#Antigravity`, `#cloud deployment`, `#Google Cloud Run`, `#AI app publishing`

---

<a id="item-tech-news-5"></a>
### [笔记本大小开源模型接近前沿 AI](https://epoch.ai/data-insights/laptop-open-models-eci-gap) ⭐️ 6.0/10

约 27-35B 参数的开源模型在 ECI 基准测试中接近前沿 AI（如 GPT-5）的性能。这些模型通过量化技术可以运行在笔记本电脑上，比初始前沿模型发布晚约 11 个月。

这一变化为本地部署前沿 AI 提供了可能。

hackernews · ksec · 12月26日 16:19 · [社区讨论](https://news.ycombinator.com/item?id=51062875)

**「能力指数 \(ECI\) 与开放模型追赶前沿 AI」** Epoch AI 开发的‘能力指数’\(ECI\)是一个综合基准，它结合了 50 多个基准测试的结果来衡量 AI 模型的整体能力。前沿模型如 GPT-5 在 ECI 上的分数约为 150。自 2024 年 1 月以来，适合在 48GB MacBook Pro 上运行的最强开放权重模型平均需要 11.2 个月才能达到前沿模型的性能水平。

**「实际影响」** 开发者现在可以在个人笔记本上运行接近前沿水平的 AI 模型，从而减少对云服务的依赖。

**「社区讨论」** 社区成员对 GPT-5 与 Qwen 3.8 27B 的比较提出质疑，认为前者在上下文窗口、函数调用和稳定性方面更可靠。另有用户分享了在 128GB RAM MacBook 上运行 Mistral 5 Nano 的实际体验。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://epoch.ai/data-insights/laptop-open-models-eci-gap">Laptop-sized open models match frontier 11 months later ...</a></li>
<li><a href="https://iqmetrics.org/news/epoch-capabilities-index-explained-what-an-eci-of-169-means-and-why-it-is-not-an-iq/">Epoch Capabilities Index: ECI Scores Explained | IQ Metrics</a></li>

</ul>
</details>

**标签**: `#open source models`, `#large language models`, `#AI performance`, `#model quantization`, `#frontier AI`

---

<a id="item-tech-news-6"></a>
### [软件开发供需失衡：AI 代理时代的困境](https://news.ycombinator.com/item?id=51061881) ⭐️ 6.0/10

最近 Hacker News 上的一篇帖子指出软件开发领域存在严重的供需失衡。每天都有数千个非“火与遗忘的垃圾”项目被发布，但几乎无人安装和使用。特别是在 AI 代理普及的背景下，利基社区成员花费大量时间为自己社区构建专属工具，却很少尝试他人开发的类似项目。这导致大量代码缺乏方向，没有人担任领导角色，许多 AI 代理本应提供多选列表让用户选择代币用途，并由大型组织定义任务以产出有价值成果。

hackernews · thelamer · 12月26日 15:10

**「AI 代理的兴起」** AI 代理的兴起降低了构建软件的门槛。开发者现在可以轻松创建自定义工具，而无需依赖成熟的第三方解决方案。2025 年和 2026 年的报告显示这一趋势在 IT 行业中的采用率持续攀升，这为开发者社区中自建项目的激增提供了背景。

**「社区讨论」** 社区评论者认为，许多开发者享受构建仅供自己使用的软件，这是一种积极的现象。有人将当前阶段比作早期留声机的测试录音，指出人们还在探索表达想象力的阶段。另有用户指出，软件行业可能已死，因为开发者大量产出代码但求职困难，而另一些人则认为使用自制工具是合理的选择。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.idc.com/resource-center/blog/agent-adoption-the-it-industrys-next-great-inflection-point/">Agent Adoption: The IT Industry’s Next Great ... - IDC</a></li>
<li><a href="https://www.gradually.ai/en/ai-agent-statistics/">AI Agent Statistics 2026: Adoption, Market &amp; Facts</a></li>
<li><a href="https://www.digitalapplied.com/blog/state-of-ai-agents-2026-200-data-points">State of AI Agents 2026: 200+ Data Points Compiled</a></li>

</ul>
</details>

**标签**: `#open source`, `#AI agents`, `#software adoption`, `#developer tools`, `#Hacker News`

---

<a id="item-tech-news-7"></a>
### [抖音限制同质化 AI 短剧上传](https://www.163.com/dy/article/LF2QKSNR0519DDQ2.html) ⭐️ 6.0/10

抖音集团短剧创作者中心发布公告称，将治理同质化 AI 剧，首批严重同质化内容集中的账号将被限制当月 AI 短剧上传数量。平台每月识别此类账号（含关联账号），当月新剧额度为上月上架剧数减去其中严重同质化剧数，达到额度后原则上不能继续上传 AI 短剧。公告还禁止通过更换主体、新开或借用账号规避治理。

telegram · zaihuapd · 12月26日 07:40

**「AI 短剧同质化治理背景」** AI 短剧在抖音平台上因其低成本和高效生成的特点而迅速流行，但同质化内容问题也随之显现。平台方为维护内容生态质量，启动专项治理措施。

**「首批同质化 AI 短剧账号上传量受限」** 首批严重同质化 AI 短剧账号当月 AI 短剧上传量将限制为上月上架剧数减去其中严重同质化剧数，达到额度后原则上不能继续上传 AI 短剧。平台禁止通过更换主体、新开或借用账号等方式规避治理。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://k.sina.com.cn/article_7879922982_1d5ae15260680bbcs4.html?from=ent">AI 短 剧 “千人一面”能 治 好吗？ 红果 短 剧 出手整 治 高频 AI ... | 新浪网</a></li>
<li><a href="https://www.pai.com.cn/p/01k2bb61g5qkmbbc3mb0d980qb">抖 音 AI 短 剧 突然爆火，播放量十几亿，网友边看边骂：太癫了 - 电商派</a></li>
<li><a href="https://www.kucoin.com/news/flash/douyin-to-limit-ai-short-drama-uploads-for-accounts-with-homogeneous-content">Douyin to Limit AI Short Drama Uploads for Accounts with ...</a></li>
<li><a href="https://finance.biggo.com/news/bba9decd-ba66-4f20-b0cd-f8ddf07b00c4">Douyin Group Imposes Upload Caps on Homogeneous AI Short ...</a></li>
<li><a href="https://www.binance.com/en/square/post/12-26-2026-douyin-to-limit-uploads-by-accounts-posting-homogeneous-ai-short-dramas-402965539160995">Douyin to Limit Uploads by Accounts Posting Homogeneous AI ...</a></li>

</ul>
</details>

**标签**: `#AI content moderation`, `#Douyin platform policy`, `#short drama regulation`, `#content governance`, `#platform announcements`

---

<a id="item-tech-news-8"></a>
### [小红书发布 redminitool v0.2.2 CLI 工具](https://miniapp-sandbox.xiaohongshu.com/minitool/guide/docs/agent-setup) ⭐️ 6.0/10

小红书发布了 redminitool v0.2.2 官方 CLI 工具，配套开源 Skill 和 MCP Server，支持扫码登录、本地模拟器、真机预览及传包提审。个人实名号可申请开通付费与赞赏功能。工具容器内置 DeepSeek 等大模型接口，调用无需 API Key 且免收开发者 Token 费用，但该接口目前仍在内测加白阶段。

telegram · zaihuapd · 12月27日 02:23

**「背景」** 小红书平台支持开发者创建和管理小工具，AI Agent 开发需要 Skill 和 MCP Server 等标准化接口支持。之前主要依赖网页端工具，缺乏官方 CLI 工具。

**「影响」** 小红书小工具开发者可使用官方 CLI 工具进行开发、预览和提交审核，个人实名号可开通付费与赞赏功能。

**标签**: `#AI Agents`, `#Mini Apps`, `#CLI Tools`, `#Xiaohongshu`, `#Open Source Development`

---

<a id="item-tech-news-9"></a>
### [生物学的苦涩教训：计算并非总是取胜](https://aaronfeller.substack.com/p/the-bitter-lesson-of-biology) ⭐️ 5.0/10

文章指出，生物学未能从增加计算中获益，与人工智能形成鲜明对比。原因在于生物分子缺乏标准化的接口。DNA、RNA 和蛋白质等没有明确的 API 边界，相互作用复杂且受多种因素影响。这使得生物系统难以通过单纯扩展计算实现可预测进步，而 AI 则受益于标准化架构和大规模数据训练。

hackernews · JohnHammersley · 12月26日 14:51 · [社区讨论](https://news.ycombinator.com/item?id=51061657)

**「人工智能的苦涩教训」** Rich Sutton 在人工智能领域提出了“苦涩教训”的原则。该原则认为通用方法利用计算往往能超越依赖人类精心设计的领域知识。在生物学中，这一原则不成立，因为生物分子缺乏标准化接口边界，数据稀缺且嘈杂，需要在湿实验室中合成和测量。

**「社区讨论」** 合成生物学专家同意文章观点，强调生物无 API 边界。另一用户指出时间点数据问题影响建模，并链接至一篇关于自然系统归纳偏置的论文。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aaronfeller.substack.com/p/the-bitter-lesson-of-biology">The Bitter Lesson of Biology - by Aaron Feller</a></li>
<li><a href="https://daily.dev/posts/the-bitter-lesson-of-biology-compute-doesn-t-always-win-4jfsnpgee">The bitter lesson of biology: Compute doesn’t always win</a></li>

</ul>
</details>

**标签**: `#biology`, `#artificial intelligence`, `#scaling laws`, `#bitter lesson`, `#synthetic biology`

---

<a id="item-tech-news-10"></a>
### [OpenAI Codex 额度每日重置](https://x.com/thsottiaux/status/2136713824992731588) ⭐️ 5.0/10

OpenAI 核心产品与平台负责人 Tibo 宣布，未来几天内 Codex 额度将每天重置一次，以回应用户对额度重置方式的投诉。这项政策调整适用于 Codex API 的开发者用户。Tibo 在 X 平台上表示“等着瞧”，回应了评论区用户的怀疑。

telegram · zaihuapd · 12月26日 06:58

**「Codex 配额重置背景」** OpenAI Codex API 通过配额限制机制来维持服务稳定性。Tibo Sottiaux 作为 Codex 工程负责人，会在用户反馈或技术问题时通过 X 平台宣布配额重置。此次公告回应了用户对配额重置方式的抱怨，计划在未来几天每天重置一次。

**「对 Codex API 开发者的影响」** 开发者可利用此临时政策在未来几天内每日重置 Codex 额度，以优化 API 使用计划，但该安排为短期措施。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://x.com/thsottiaux">x.com/ thsottiaux</a></li>
<li><a href="https://developers.openai.com/api/docs/guides/rate-limits">Rate limits | OpenAI API</a></li>
<li><a href="https://opentherank.com/codex-reset/">Will Codex Reset Today? Tibo&#x27;s Codex Reset Tracker &amp; Calendar</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#Codex API`, `#API quotas`, `#developer tools`, `#AI announcements`

---

<a id="item-tech-news-11"></a>
### [蚂蚁百灵开源 Ling-3.3-flash 模型](https://www.bjnews.com.cn/detail/1798260168129048.html) ⭐️ 5.0/10

蚂蚁百灵于 12 月 26 日发布并开源 Ling-3.3-flash 模型，该模型支持 1M Token 上下文长度。模型定价为每百万 Token 输入 2.2 元、输出 8.8 元，缓存命中 0.22 元。根据第三方机构 Artificial Analysis 的智能指数，该模型得分从上一代的 30 分升至 41 分，在全球开源模型中排名第二，在开源 Flash 模型中居首。

telegram · zaihuapd · 12月26日 07:55

**「Ling 模型系列背景」** 蚂蚁百灵此前于 2026 年 10 月 15 日开源了 Ling-3.1-flash 模型，该模型为 560B 参数的混合专家模型，激活参数 25B，支持 1M Token 上下文窗口。本次发布的 Ling-3.3-flash 是该系列的增量版本，已同步适配平头哥真武系列 AI 芯片。

**「开源 Ling-3.3-flash 的开发者影响」** 全球开发者可通过 MIT 许可免费使用 Ant Group 开源的 Ling-3.3-flash 多模态 MoE 模型，该模型支持原生 1M 文本、图像和视频上下文，并在 AutomationBench-AA 基准测试中获得 78.7 分。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://picx.dev/news/iughKe">Ant Group open - sources Ling - 3 .1- flash ... | PicX AI News</a></li>
<li><a href="https://www.zhitongcaijing.com/content/detail/1542921.html">蚂 蚁 百 灵 Ling - 3 . 3 - flash 发布 并同步适配平头哥芯片</a></li>
<li><a href="https://finance.yahoo.com/technology/ai/articles/ant-group-open-sources-ling-070000399.html?fr=sycsrp_catchall">Ant Group Open-Sources Ling-3.3-flash with Major Agentic ...</a></li>
<li><a href="https://aitoolcn.com/en/news/2026-12-26-ant-ling-3-3-flash-deepseek-image-search-qwen-audio-vllm-dify">Ant Open-Sources Ling-3.3-flash, DeepSeek Launches Image ...</a></li>
<li><a href="https://digintoai.com/en/articles/ant-ling-3-3-flash-mit-560b-25b-pricing-and-benchmarks-ce2e8fd5d324">Ant Group Open-Sources Ling-3.3-flash Under MIT (Dec 26 ...</a></li>

</ul>
</details>

**标签**: `#LLM`, `#open source`, `#model release`, `#context length`, `#AI benchmarks`

---

<a id="item-tech-news-12"></a>
### [中国计划加快数据规则制定，支持 AI 合法使用数据](https://www.bloomberg.com/news/articles/2026-12-26/china-to-speed-up-data-rules-to-back-ai-training-cctv-reports) ⭐️ 5.0/10

中国国家数据局计划加快数据规则的制定，以支持人工智能训练和推理使用合法获取的数据。据中央电视台 12 月 26 日报道，国家数据局将制定更细化的指引，涵盖数据权属、收益分配和安全治理等方面。报道未公布这些规则的具体时间表。

telegram · zaihuapd · 12月26日 11:05

**「数据治理框架」** 中国通过分层的数据和网络安全法律、特定服务规则和技术标准来治理人工智能，而非单一的 AI 法案。这为数据权属、收益分配和安全治理等领域的规则制定提供了必要的基础框架。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://gaeedu.org/ai-governance-profiles/china">China AI Governance Framework 2026 | AIGW Policy Observatory</a></li>

</ul>
</details>

**标签**: `#China AI policy`, `#data governance`, `#data regulations`, `#artificial intelligence`, `#technology regulation`

---

<a id="item-tech-news-13"></a>
### [中国芯片设备进口额创纪录 转向东南亚](https://www.tomshardware.com/tech-industry/semiconductors/chinas-chipmaking-equipment-imports-hit-a-record-usd31-5-billion-us-suppliers-pivot-to-southeast-asia-as-tight-asml-supply-limits-lithography-buys) ⭐️ 5.0/10

中国 2026 年前 11 个月半导体生产设备进口额达到创纪录的 315 亿美元。尽管市场预期中国芯片厂商会在 MATCH 法案于 2026 年底生效前加速采购光刻设备，实际采购却转向刻蚀与沉积设备，光刻系统购买有所放缓。与此同时，美国供应商扩大在东南亚的生产，新加坡和马来西亚已成为中国晶圆厂设备的重要来源地。

telegram · zaihuapd · 12月26日 12:13

**「供应链区域化背景」** 半导体设备供应链的区域化是理解中国芯片设备进口变化的重要背景。根据分析，中国芯片制造供应链正通过东南亚国家深化，美国供应商在该地区扩大生产，新加坡和马来西亚已成为中国晶圆厂设备的重要来源地。2025 年，中国从马来西亚和新加坡的芯片设备进口大幅上升，超过来自美国的进口。

**「影响」** 中国晶圆厂设备采购转向东南亚供应商，可能缓解光刻设备供应紧张。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://eastasiaforum.org/2026/06/20/chinas-chipmaking-supply-chain-runs-through-southeast-asia/">China’s chipmaking supply chain runs through Southeast Asia</a></li>
<li><a href="https://asia.nikkei.com/business/technology/tech-asia/china-snaps-up-us-chip-tools-via-southeast-asia-amid-supply-chain-shift">China snaps up US chip tools via Southeast Asia amid supply ...</a></li>

</ul>
</details>

**标签**: `#semiconductors`, `#China`, `#lithography`, `#ASML`, `#supply chain`

---

<a id="item-tech-news-14"></a>
### [黑客利用 AI 攻击支付机构结算账户，企业损失数百万元](https://finance.caixin.com/2026-12-26/102519369.html) ⭐️ 5.0/10

据财新 12 月 26 日报道，50 多家第三方支付机构的银企直连业务端口结算账户遭黑客利用 AI 工具入侵。攻击者通过漏洞进入企业侧 ERP 和 OA 系统，修改系统代码后向银行下发划款指令，导致多起企业账户被盗划数百万元。这是自 2026 年 9 月末以来黑客借 AI 密集攻击全球金融系统的首个中国内地案例。

telegram · zaihuapd · 12月26日 15:08

**「AI 工具在网络攻击中的使用」** 2026 年 9 月以来，黑客借助 AI 工具对全球金融系统发动密集攻击。此前报道显示，中国 AI 黑客工具如 Artex 帮助犯罪分子以惊人速度发动此类攻击。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.forbes.com/sites/thomasbrewster/2026/12/10/ai-cyberattacks-using-china-tech/">Chinese AI Hacking Tools Are Behind An Explosion In Global ...</a></li>
<li><a href="https://www.business-standard.com/world-news/ai-driven-cyberattacks-hit-china-s-payment-firms-on-christmas-eve-126122700172_1.html">AI-driven cyberattacks hit China&#x27;s payment firms on Christmas ...</a></li>
<li><a href="https://www.firstpost.com/tech/hackers-use-ai-tools-to-steal-millions-of-yuan-from-50-chinese-payment-firms-14069256.html">Hackers use AI tools to steal millions of Yuan from 50 ...</a></li>

</ul>
</details>

**标签**: `#AI`, `#cybersecurity`, `#financial systems`, `#hacking`, `#enterprise security`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [中国前 11 月工业企业利润增长 14.8%](https://www.peopleapp.com/column/30053859878-500007847075) ⭐️ 7.0/10

国家统计局 12 月 27 日公布的数据显示，2026 年前 11 个月中国工业企业利润同比增长 14.8%，利润总额达 7.45 万亿元人民币。其中，电子设备制造商利润同比激增 103.1%。

telegram · zaihuapd · 12月27日 04:27

**「工业企业利润数据」** 国家统计局 12 月 27 日公布数据显示，2026 年前 11 个月中国工业企业利润同比增长 14.8%，利润总额达 7.45 万亿元人民币，其中电子设备制造商利润同比激增 103.1%，主要受人工智能相关设备的持续需求驱动。

**标签**: `#Chinese Economy`, `#Industrial Profits`, `#Electronics Manufacturing`, `#AI Sector`, `#Economic Data`

---
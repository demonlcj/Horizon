---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: zh
---

> 从 39 条内容中筛选出 16 条重要资讯。

---

**科技新闻**
1. [glibc 26 年漏洞：无需密码即可获得 root 权限](#item-tech-news-1) ⭐️ 8.0/10
2. [为什么大家都在制作同一个游戏](#item-tech-news-2) ⭐️ 7.0/10
3. [纳德拉质疑 AI 能否真正改善普通人生活](#item-tech-news-3) ⭐️ 7.0/10
4. [Telegram 开源 TinyASR 语音识别模型，支持 75 种语言](#item-tech-news-4) ⭐️ 7.0/10
5. [英伟达客户开始考虑替代芯片，谷歌预计 2027 年产量追平](#item-tech-news-5) ⭐️ 7.0/10
6. [字节跳动发布 SeedWorld 世界模型](#item-tech-news-6) ⭐️ 7.0/10
7. [韩国明年试点青年 AI 就业补助，每人每月最高 235 万韩元](#item-tech-news-7) ⭐️ 7.0/10
8. [HN：最佳简短信息密集型书籍推荐](#item-tech-news-8) ⭐️ 6.0/10
9. [软件创新下一波浪潮来自移除层级](#item-tech-news-9) ⭐️ 6.0/10
10. [索尼更新隐私政策 个人数据或用于 AI 训练](#item-tech-news-10) ⭐️ 6.0/10
11. [从零构建小型语言模型的艺术项目](#item-tech-news-11) ⭐️ 5.0/10
12. [QR 码发明者受围棋启发](#item-tech-news-12) ⭐️ 5.0/10
13. [隐私是手段而非目标](#item-tech-news-13) ⭐️ 5.0/10
14. [Amos Wenger：AI 赋予编程新能动性](#item-tech-news-14) ⭐️ 5.0/10
15. [RTX 5090 经韩国走私流入中国，售价涨至 1.2 万美元](#item-tech-news-15) ⭐️ 5.0/10
16. [谷歌 Gemini 测试端侧离线对话，可下载 Gemma 4 模型](#item-tech-news-16) ⭐️ 5.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [glibc 26 年漏洞：无需密码即可获得 root 权限](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

Linux glibc 核心库存在潜伏 26 年的漏洞，普通用户只需修改语言设置、无需密码就能取得 root 权限。Wakefield 的 AI 智能体在测试德语报错信息时发现了该漏洞。该漏洞已在 Ubuntu、Debian、Fedora 等发行版上验证，修复于 12 月 8 日。

hackernews · MrFinch · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**「背景知识」** glibc 是 GNU C 库，是 Linux 和 Unix 系统的基础库，用于处理系统调用和标准库函数。该漏洞源于 UTF-7 字符集处理不当，报错信息可被用来以 root 权限写内存。

**「安全影响」** 受影响用户可通过修改语言环境设置获得 root 权限。系统管理员应立即更新 glibc 以修复此漏洞。

**「社区讨论」** 评论者指出字符串操作存在安全隐患，如黑名单遗漏、NUL 分隔符等问题。有人提到 CVE-2026-136270 和 OUTPUT\_CHARSET 环境变量。

**标签**: `#glibc`, `#privilege escalation`, `#Linux security`, `#vulnerability`, `#open source`

---

<a id="item-tech-news-2"></a>
### [为什么大家都在制作同一个游戏](https://hkattelu.com/blog/why-is-everyone-making-the-same-game/) ⭐️ 7.0/10

Hacker News 线程分析指出，生成式 AI 是为什么大家都在制作同一个游戏的主要驱动因素。开发者利用 AI 快速尝试各种创意并分享成功案例，导致独立游戏内容高度相似。历史先例包括 RPG Maker 平台上充斥的最终幻想山寨游戏，以及 Flash 浏览器游戏时代的同质化内容。

hackernews · chungusman · 12月29日 22:09 · [社区讨论](https://news.ycombinator.com/item?id=51110905)

**「游戏同质化现象的背景」** 游戏开发中同质化现象的根源在于易于获取的创作工具降低了进入门槛。早在 RPG Maker 时代，大多数游戏都是《最终幻想》的翻版，而 Flash 浏览器游戏时代，爱好者们也制作出许多类似内容。随着 AI 工具的普及，开发者可以轻松生成和分享游戏想法，这解释了为什么社交媒体上出现大量同质化游戏。

**「社区评论」** Hacker News 评论者强调，AI 能力是游戏同质化的共同点，类似于过去 RPG Maker 社区中大量最终幻想山寨游戏的比例。有人提到 Flash 游戏时代后进入应用商店时代，但 AI 可能重现类似趋势。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://hkattelu.com/blog/why-is-everyone-making-the-same-game/">Why is everyone making the same game ? · Himanshu&#x27;s Blog</a></li>

</ul>
</details>

**标签**: `#AI`, `#Game Development`, `#Generative AI`, `#Indie Games`, `#Hacker News`

---

<a id="item-tech-news-3"></a>
### [纳德拉质疑 AI 能否真正改善普通人生活](https://www.windowscentral.com/microsoft/microsoft-ceo-admits-hes-not-convinced-ai-is-improving-peoples-lives-i-sometimes-catch-myself-wondering-whether-any-of-this-will-actually-leave-people-better-off) ⭐️ 7.0/10

微软 CEO 萨提亚·纳德拉在社交媒体上发文，质疑当前 AI 革命是否真的改善了普通人的生活。他承认自己的看法每天都在变化，不断扩大模型规模有时让他感到像获得了超能力，但他有时也会想，这一切是否真能让人们过得更好。纳德拉以文艺复兴作类比，称历史虽对那个时代充满好感，但亲历者未必都从中受益。他表示，目标不应只是造出后代惊叹的东西，更要改善当下人们的生活，并承认 AI 行业尚未证明这项技术能让多数人生活得更好。

telegram · zaihuapd · 12月29日 13:24

**「背景」** 纳德拉的观点反映了科技行业对 AI 技术快速发展的反思。文艺复兴类比强调历史进步与普通人福祉的关系，在 AI 快速发展背景下，此类质疑显得尤为重要。

**标签**: `#artificial intelligence`, `#Satya Nadella`, `#Microsoft`, `#AI societal impact`, `#technology industry`

---

<a id="item-tech-news-4"></a>
### [Telegram 开源 TinyASR 语音识别模型，支持 75 种语言](https://github.com/dkaraush/tinyasr) ⭐️ 7.0/10

Telegram 在 GitHub 和 Hugging Face 上发布了开源语音识别库 TinyASR，其中包含 INT4 量化后的 Zipformer 模型，支持 75 种语言，单个模型大小约 30-38 MiB。该模型专为边缘设备优化，可在手机、电脑和浏览器（WebAssembly）上高效运行，并免费用于商业项目。创始人 Pavel Durov 称其为 Hugging Face 全类别排名第一的模型，也是 75 种语言里最好的端侧语音转文字模型。

telegram · zaihuapd · 12月29日 16:11

**「TinyASR 模型背景」** Telegram 最初为自家应用训练了 TinyASR 语音识别模型。该模型是 INT4 量化模型，带来 75 种语言的竞争性多语言语音识别准确性，每个模型大小仅约 30–38 MiB，可在手机、电脑和浏览器（WebAssembly）上运行。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/dkaraush/tinyasr">GitHub - dkaraush/tinyasr: Lightweight speech recognition ...</a></li>
<li><a href="https://x.com/durov/status/2137949554876313742">Pavel Durov on X: &quot;Telegram’s TinyASR is now the #1 model on ...</a></li>
<li><a href="https://github.com/dkaraush/tinyasr/tree/main/models">tinyasr/models at main · dkaraush/tinyasr · GitHub</a></li>

</ul>
</details>

**标签**: `#speech recognition`, `#open source`, `#AI models`, `#edge AI`, `#machine learning`

---

<a id="item-tech-news-5"></a>
### [英伟达客户开始考虑替代芯片，谷歌预计 2027 年产量追平](https://www.reuters.com/world/nvidias-grip-ai-market-loosens-huangs-troubles-persist-2026-12-29/) ⭐️ 7.0/10

路透社 12 月 29 日援引知情人士报道，英伟达客户越来越愿意讨论改用谷歌和 AMD 芯片。谷歌预计 2027 年芯片产量追平英伟达。Meta 已同意向谷歌与黑石的合资公司租用 2027 年大部分 TPU 产能。

telegram · zaihuapd · 12月30日 02:09

**「AI 芯片竞争背景」** AI 芯片市场竞争日益激烈，谷歌等超大规模数据中心运营商开发定制 ASIC 芯片以减少对英伟达 GPU 的依赖。谷歌 TPU 是其自研 AI 芯片的重要代表，AMD 等竞争对手也提供替代方案，客户开始考虑这些选项。

**「Meta 租赁谷歌 TPU 产能」** Meta 已同意向谷歌与黑石合资公司租用 2027 年大部分 TPU 产能，这为 Meta 等 AI 客户提供了替代英伟达芯片的选项，可能缓解英伟达芯片供不应求的局面。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2025/11/21/nvidia-gpus-google-tpus-aws-trainium-comparing-the-top-ai-chips.html">Nvidia Blackwell, Google TPUs, AWS Trainium: Comparing top AI ...</a></li>
<li><a href="https://hakia.com/tech-insights/ai-chip-wars/">The AI Chip Wars: NVIDIA, AMD, and Custom Silicon Explained ...</a></li>
<li>Nvidia faces rising chip competition as customers weigh Google and AMD - Reuters By Investing.com</li>
<li>Google&#x27;s TPU Output to Match Nvidia Next Year as Meta Turns to Leasing, Cracks Appear in AI Chip Monopoly — BigGo Finance</li>
<li>Nvidia&#x27;s grip on AI market loosens as Huang&#x27;s troubles persist | Reuters</li>

</ul>
</details>

**标签**: `#NVIDIA AI chips`, `#Google TPU`, `#AMD competition`, `#AI hardware market`, `#Meta Google partnership`

---

<a id="item-tech-news-6"></a>
### [字节跳动发布 SeedWorld 世界模型](https://mp.weixin.qq.com/s/VaHAb42hmulKEKkz_8ZdrQ) ⭐️ 7.0/10

字节跳动 Seed 团队于 12 月 29 日发布交互式 AI 世界模型 SeedWorld，该模型可通过提示词或图片生成可实时交互的虚拟环境。团队宣称其 1.0 Preview 版在五项公开基准测试中领先此前最佳结果，物理预测得分达到 61.00（第二名 55.10）。用户可通过键盘鼠标或文字指令控制视角、物体运动及事件，并可拖动物体指定轨迹，声音同步生成；该模型还可用于训练机器人以提升真机任务成功率。预览版目前仅向受邀企业开放，其他用户可申请候补。

telegram · zaihuapd · 12月30日 03:04

**「世界模型概念」** 世界模型是人工智能领域模拟物理世界动态变化的核心技术框架，能够让智能体在虚拟环境中进行推理、规划和交互，而无需直接接触真实世界。字节跳动 Seed 团队发布的 SeedWorld 正是这一技术的最新应用，该模型可根据提示词或图片生成实时可交互的虚拟世界，并宣称在五项公开基准上超过此前最佳结果。

**「影响」** 受邀企业可使用 SeedWorld 进行虚拟世界交互和机器人训练。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aicrier.com/post/m62tw0fwsezvzet2jnsb">Dreamina to add ByteDance SeedWorld model — AICrier</a></li>
<li><a href="https://techimo.ru/news/bytedance-predstavila-seedworld-mirovuyu-ii-model-dlya-sozdaniya-3d-sred">ByteDance представила SeedWorld : мировую... - Techimo</a></li>
<li><a href="https://www.youtube.com/watch?v=TlbKmk-_huk">I Prompted Alibaba&#x27;s Playable AI World — Watch It Break... - YouTube</a></li>

</ul>
</details>

**标签**: `#World Models`, `#AI`, `#ByteDance`, `#Robotics`, `#Benchmark`

---

<a id="item-tech-news-7"></a>
### [韩国明年试点青年 AI 就业补助，每人每月最高 235 万韩元](https://www.korea.kr/news/policyNewsView.do?newsId=148978931) ⭐️ 7.0/10

韩国雇佣劳动部和韩国产业人力公团于 12 月 29 日发布招募公告，明年起试点“青年 AI 首份工作经历支持项目”。该项目对雇用完成政府 AI 培训的未就业青年、安排 AI 转型（AX）项目与岗位的企业，每名青年每月最高补助 235 万韩元。补助包括每名青年每月最高 225 万韩元人工费和 10 万韩元导师费。申请企业须为 5 人以上 AI 开发或供应企业，或正在、计划推进 AI 转型的 10 人以上、不足 1000 人企业。申请期为明年 1 月 6 日至 21 日。

telegram · zaihuapd · 12月30日 04:21

**「背景」** 此项“青年 AI 首份工作经历支持项目”是韩国政府推出的试点计划，旨在支持青年在 AI 领域的就业并促进企业 AI 转型。补助由雇佣劳动部和韩国产业人力公团提供，针对特定规模的 AI 企业或 AX 项目。

**「影响」** 此补助将为 AI 企业提供每月最高 235 万韩元的资金支持，帮助中小企业招聘青年 AI 人才并推进 AI 转型。

**标签**: `#AI employment subsidy`, `#South Korea policy`, `#youth AI training`, `#company incentives`, `#tech workforce`

---

<a id="item-tech-news-8"></a>
### [HN：最佳简短信息密集型书籍推荐](https://news.ycombinator.com/item?id=51109767) ⭐️ 6.0/10

Hacker News 发布了一篇 Ask HN 帖子，寻求编程和逻辑领域简短但信息密集型书籍的推荐。帖子作者分享了《生命的机械》一书，该书仅 150 页，通过大量可视化解释了蛋白质制造和细胞过程等内容，并引用了 Karpathy 关于高“eurekas per second”的学习理念。该帖子在 449 分、333 条评论的热门讨论中引发了广泛兴趣。

hackernews · ex-aws-dude · 12月29日 20:50

**「背景」** 信息密集型短书的理念源于计算机科学中的经典著作，如《C 编程语言》，它以简洁方式教授编程语言并包含底层细节。牛津大学出版的《非常短导读》系列是另一例，提供针对各种主题的简短介绍性书籍，帮助读者快速掌握复杂概念。

**「影响」** 这些书籍帮助软件工程师和计算机科学学习者高效获取知识，避免冗长教材。

**「社区讨论」** 社区成员强烈推荐了《小 Schemer》和《C 编程语言》等书籍，认为它们信息密度高且适合学习编程和逻辑。有人将 Lewis Carroll 的《符号逻辑》视为基础教材，强调其对面向对象编程的启发。

**标签**: `#books`, `#programming`, `#computer science`, `#hacker news`, `#learning`

---

<a id="item-tech-news-9"></a>
### [软件创新下一波浪潮来自移除层级](https://serce.me/posts/2026-12-29-the-next-wave-of-software-innovation-will-come-from-removing-layers) ⭐️ 6.0/10

Hacker News 帖子主张，软件创新的下一波浪潮将来自移除层级，而不是添加抽象。这将使软件实现更直接和简单。作者认为，这种简化将取代当前复杂的架构模式。

hackernews · theanonymousone · 12月29日 15:33 · [社区讨论](https://news.ycombinator.com/item?id=51105149)

**「软件层级抽象的概念」** 软件抽象层级的概念自编程早期以来就一直存在。2022 年黑客新闻线程“十年反对软件中的劳动分工”倡导移除不必要的间接层级，以简化软件的理解和维护。自编程最早时期以来，我们一直面临创建更大软件系统的挑战，迄今为止我们取得进展的唯一方式是添加一层又一层抽象。

**「社区讨论」** 社区评论中，一位用户指出这种移除层级的哲学源于对自然的模仿，目标是简化人类工作。另一用户分享了用简单 deploy.sh 脚本替换 CI/CD 工具的经历，强调这将消除多余的开发者服务。有人认为代理也能从更简单的抽象中受益，但仍需一定层级。

<details><summary>参考链接</summary>
<ul>
<li>Ten years against division of labor in software | Hacker News</li>
<li><a href="https://serce.me/posts/2026-12-29-the-next-wave-of-software-innovation-will-come-from-removing-layers">The next wave of software innovation will come from removing ...</a></li>

</ul>
</details>

**标签**: `#software architecture`, `#abstraction layers`, `#minimalism`, `#software philosophy`, `#AI agents`

---

<a id="item-tech-news-10"></a>
### [索尼更新隐私政策 个人数据或用于 AI 训练](https://therecord.media/playstation-privacy-policy-ai) ⭐️ 6.0/10

索尼已向 PlayStation 用户发送邮件，通知其隐私政策更新允许个人数据用于开发和训练人工智能及机器学习模型。该政策修订于 9 月 29 日生效，但相关变更直至圣诞节后才通过邮件告知用户。新政策未提供拒绝将数据用于模型训练的选项，用户仅可限制数据收集范围、关闭定向广告及语音转录收集。索尼称此次调整旨在使政策“更一致、更易理解”，但未说明具体哪些数据会被用于训练，也未回应是否已实际部署。

telegram · zaihuapd · 12月30日 01:24

**「索尼 PlayStation 隐私政策更新」** 索尼 PlayStation 隐私政策在第 10 版中新增条款，明确允许使用 PlayStation 账户持有者的个人数据开发和训练人工智能及机器学习模型。该政策修订于 9 月 29 日生效，但用户直到圣诞节后才通过邮件收到通知。

**「PlayStation 用户数据用于 AI 训练」** 索尼 PlayStation 隐私政策修订后，用户个人信息可用于开发和训练人工智能模型，且无拒绝选项，这将影响数百万玩家的隐私权。

<details><summary>参考链接</summary>
<ul>
<li>Sony updates PlayStation privacy policy with AI rules users can&#x27;t opt out of - Notebookcheck News</li>
<li>PlayStation Quietly Changes Privacy Policy, and Your Data Can Now Train AI</li>
<li>PlayStation has been training AI on your personal data for months | The Verge</li>
<li>PlayStation Quietly Changes Privacy Policy, and Your Data Can Now Train AI</li>
<li>Sony’s PlayStation Privacy Policy uses your personal data for AI training, with no way to opt out</li>
<li>Sony updates PlayStation privacy policy with AI rules users can&#x27;t opt out of - Notebookcheck News</li>

</ul>
</details>

**标签**: `#AI Privacy`, `#Sony PlayStation`, `#Data Usage`, `#Machine Learning`, `#Tech Industry`

---

<a id="item-tech-news-11"></a>
### [从零构建小型语言模型的艺术项目](https://media.ccc.de/v/40c3-3594-small-quirky-needy-building-language-models-from-scratch) ⭐️ 5.0/10

Chaos Communication Conference 2026 的演讲中，Aurelie Herbelot 团队展示了如何使用 Flask 框架从零构建一个 10M 参数的语言模型聊天机器人 Botchen。该模型在 300,000 个单词的训练数据上专注于小型动物和环保主题，作为一个艺术项目旨在突出大型语言模型的局限性并促进 LLM 技术的普及。演讲强调了小型模型在个人硬件上的可行性。

hackernews · freelaptops · 12月29日 16:30 · [社区讨论](https://news.ycombinator.com/item?id=51106023)

**「背景」** 大型语言模型通常依赖海量数据和计算资源，但小型模型如 10M 参数的 Botchen 展示了通过有限数据训练也能实现特定领域的对话能力。

**「社区讨论」** 评论者讨论了模型在表达否定、量化等语言方面存在的省略问题。另一用户询问了是否可以用 8GB VRAM 的硬件运行该模型。

**标签**: `#machine learning`, `#artificial intelligence`, `#llm`, `#open source`, `#education`

---

<a id="item-tech-news-12"></a>
### [QR 码发明者受围棋启发](https://mainichi.jp/english/articles/20261228/p2a/00m/0na/011000c) ⭐️ 5.0/10

日本工程师 Masahiro Hara 在研究条形码图案时，受与父亲下围棋的启发，发明了 QR 码。他与同事们检查了约 6000 页印刷材料，发现了一种罕见的黑白黑白黑宽度比例 1:1:3:1:1，这种比例在印刷品中很少见。这种设计使 QR 码在不同光线和角度下都能被可靠扫描。

hackernews · giuliomagnifico · 12月29日 17:06 · [社区讨论](https://news.ycombinator.com/item?id=51106581)

**「围棋启发 QR 码发明」** QR 码是一种二维条形码，由日本工程师 Masahiro Hara 于 1994 年发明。它通过黑白方块的排列来编码信息。在发明过程中，Masahiro Hara 受到父亲下围棋的启发，这让他发现了 QR 码独特的图案设计。

**「社区讨论」** HN 社区用户分享了 Veritasium 关于 QR 码历史的视频，并提供了围棋学习教程。有人提到 Isaac Asimov 在 1957 年小说中描述了类似的想法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theguardian.com/technology/2020/dec/11/qr-code-inventor-relish-its-role-in-tackling-covid">&#x27;I&#x27;m pleased it is being used for people&#x27;s safety&#x27;: QR code ...</a></li>
<li><a href="https://spectrum.ieee.org/how-a-board-game-and-skyscrapers-inspired-the-development-of-the-qr-code">How a Board Game and Skyscrapers Inspired the... - IEEE Spectrum</a></li>
<li>Masahiro Hara - Wikipedia</li>
<li>Japan engineer behind QR code drew inspiration from Go board games with father - The Mainichi</li>

</ul>
</details>

**标签**: `#QR code`, `#technology history`, `#Go board game`, `#barcode scanning`, `#Japanese innovation`

---

<a id="item-tech-news-13"></a>
### [隐私是手段而非目标](https://media.ccc.de/v/40c3-3134-we-have-forgotten-that-privacy-is-a-means-not-a-goal) ⭐️ 5.0/10

Chaos Communication Congress 大会上，演讲者提出隐私不应是最终目标，而是实现更广泛目标的手段。该演讲批判了隐私增强技术（PETs）在应对恶意使用和意图方面的局限性。这对隐私倡导者和安全从业者提出了新的哲学视角，要求重新评估隐私在数字权利中的定位。

hackernews · layer8 · 12月29日 19:14 · [社区讨论](https://news.ycombinator.com/item?id=51108394)

**「Chaos Communication Congress 背景」** Chaos Communication Congress（CCC）是由 Chaos Computer Club 组织的年度会议，专注于安全、密码学、隐私和在线自由等技术与政治议题。该视频演讲来自 40C3 会议，主题强调隐私是实现更广泛目标的手段而非终极目标。

**「社区反应」** 部分评论者认为隐私作为可实现的事物正在被摧毁，如某些国家要求真实 ID 和禁止 VPN，因此哲学讨论变得不重要。另一些人则认为演讲将 PETs 等同于隐私，并质疑是否隐私仍是目标，强调这是语义问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Chaos_Communication_Congress">Chaos Communication Congress - Wikipedia</a></li>

</ul>
</details>

**标签**: `#privacy`, `#PETs`, `#cryptography`, `#computer security`, `#digital rights`

---

<a id="item-tech-news-14"></a>
### [Amos Wenger：AI 赋予编程新能动性](https://simonwillison.net/2026/Dec/30/amos-wenger/) ⭐️ 5.0/10

阿莫斯·温格反思了人工智能如何扩展了他在编程中的能动性。他在二十多岁时享受手工编写代码，就像他喜欢争论基于零索引还是基于一索引一样。但对他来说，这感觉像是他已毕业进入了一个新的能动性水平。他从未想成为一名软件工程师或手工艺程序员。作为一个孩子？他想成为一名发明家。

rss · Simon Willison · 12月30日 01:19

**「Amos Wenger 的背景」** Amos Wenger 是一位软件工程师，他以 fasterthanli 的身份在 fasterthanli.me 上发布了文章《Where to find me 2027》。在文章中，他分享了自己从手工编码到 AI 辅助编程的转变，描述这种转变为他带来了新的编程代理感，并重申了他小时候想成为发明家的愿望。Simon Willison 在博客中分享了这一引述。

<details><summary>参考链接</summary>
<ul>
<li>fasterthanlime (Amos Wenger) · GitHub</li>
<li>fasterthanli.me</li>
<li>fasterthanlime (Amos Wenger) / Repositories · GitHub</li>

</ul>
</details>

**标签**: `#ai-assisted-programming`, `#llms`, `#generative-ai`, `#ai`, `#software-engineering`

---

<a id="item-tech-news-15"></a>
### [RTX 5090 经韩国走私流入中国，售价涨至 1.2 万美元](https://www.tomshardware.com/pc-components/gpus/south-korea-emerges-as-a-new-route-for-rtx-5090-smuggling-into-china-gpus-reportedly-surface-with-korean-market-warranty-stickers) ⭐️ 5.0/10

韩媒 ETNews 报道，英伟达 RTX 5090 显卡正通过韩国走私流入中国。深圳华强北市场出现带有韩国正品标贴和保修标签的货品。该卡因美国出口管制，官方渠道对华销售已被切断。

报道称，中国需求推高韩国售价：2026 年上半年均价约 540 万韩元（约 4000 美元），如今最高达 1600 万韩元（约 1.2 万美元）。一名半导体行业人士称，若走私证据增加，美国可能视韩国为高风险规避通道，削减对韩 GPU 配额。

telegram · zaihuapd · 12月29日 14:20

**「美国出口管制」** 美国对中国的先进半导体出口管制禁止英伟达向中国直接销售 RTX 5090 等旗舰显卡，导致官方渠道被切断。韩国因此成为替代走私路线。

**「影响」** 中国消费者可能面临更高价格的 RTX 5090 显卡供应。美国可能因走私证据增加而削减对韩 GPU 配额。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tomshardware.com/pc-components/gpus/south-korea-emerges-as-a-new-route-for-rtx-5090-smuggling-into-china-gpus-reportedly-surface-with-korean-market-warranty-stickers">South Korea emerges as a new route for RTX 5090 smuggling ...</a></li>
<li><a href="https://en.etnews.com/20261229200005">Nvidia RTX 5090 graphics cards bound for South Korea diverted ...</a></li>
<li><a href="https://pro-gamer.gg/rtx-5090-south-korea-china-smuggling/">RTX 5090 Hits $12,000 in South Korea Amid China Smuggling</a></li>

</ul>
</details>

**标签**: `#RTX 5090`, `#GPU Smuggling`, `#Export Controls`, `#China Market`, `#NVIDIA Hardware`

---

<a id="item-tech-news-16"></a>
### [谷歌 Gemini 测试端侧离线对话，可下载 Gemma 4 模型](https://www.androidauthority.com/google-gemini-offline-chat-apk-teardown-3750608/) ⭐️ 5.0/10

谷歌正在测试 Gemini 的端侧离线对话功能，用户可下载 Gemma 4 模型离线生成回复，并在同一对话中切换云端与端侧模型。根据安卓版 Google 应用 APK 拆解，Gemma 4 模型下载包约 2.6 GB，包含后台下载、校验和失败重试机制。谷歌尚未公布上线时间，目前无法实际测试离线回复效果。

telegram · zaihuapd · 12月29日 15:26

**「Gemini 端侧离线对话测试」** 谷歌此前测试了 Gemini 的离线聊天功能，用户可查看最近的对话和图像，并在离线时排队发送语音提示。现在，Android 应用 APK 拆解显示，Gemini 正在测试端侧离线对话，用户可下载 Gemma 4 模型进行本地生成回复，并在同一对话中切换云端与端侧模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.androidauthority.com/gemini-offline-chats-voice-prompts-apk-teardown-3741996/">Google is working on offline chat and voice prompts for ...</a></li>
<li><a href="https://nerdschalk.com/gemini-is-preparing-a-gemma-4-switch-for-offline-chats-apk-teardown/">Gemini Is Preparing a Gemma 4 Switch for Offline Chats [APK ...</a></li>

</ul>
</details>

**标签**: `#Gemini`, `#on-device AI`, `#Gemma`, `#Google AI`, `#offline chat`

---
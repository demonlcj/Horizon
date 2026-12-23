---
layout: default
title: "Horizon Summary: 2026-12-23 (ZH)"
date: 2026-12-23
lang: zh
---

> 从 38 条内容中筛选出 9 条重要资讯。

---

**科技新闻**
1. [SpaceX Starship Flight 16 助推器成功回收](#item-tech-news-1) ⭐️ 7.0/10
2. [Blood 编程语言发布](#item-tech-news-2) ⭐️ 7.0/10
3. [OpenRouter 推出 Verified ZDR 政策](#item-tech-news-3) ⭐️ 7.0/10
4. [Mistral Discovery：前沿 AI 赋能科学家](#item-tech-news-4) ⭐️ 7.0/10
5. [使用 OpenTelemetry 追踪在 Datasette 中修复慢 SQL 查询](#item-tech-news-5) ⭐️ 7.0/10
6. [Cloudflare 负责 AI 页面删除不训练 LLM 声明](#item-tech-news-6) ⭐️ 5.0/10
7. [Anthropic 发布 Claude 生成的加密笔记](#item-tech-news-7) ⭐️ 5.0/10
8. [llm-anthropic 0.32 发布，支持 Claude 新模型](#item-tech-news-8) ⭐️ 5.0/10

**财经新闻**
1. [标普将英伟达信用评级下调至 AA-](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [SpaceX Starship Flight 16 助推器成功回收](https://www.space.com/news/live/spacex-starship-flight-16-live-updates-december-22-2026-starship-launch-double-landing-attempt) ⭐️ 7.0/10

SpaceX 在 Starship Flight 16 任务中成功回收了助推器，这是该程序的重大里程碑。此次飞行中，助推器成功着陆并完成回收，这是 SpaceX 多年努力实现可重复使用火箭的关键进步。这次成功为 SpaceX 降低太空访问成本提供了可能。

hackernews · iamronaldo · 12月22日 19:46 · [社区讨论](https://news.ycombinator.com/item?id=51012156)

**「Starship Flight 16 的背景」** Starship Flight 16 是 2026 年第五次 Starship 测试飞行，也是本年度的最后一次飞行。SpaceX 在成功发射后，通过塔臂成功抓住 Super Heavy 助推器，这标志着该程序首次实现完整的轨道火箭回收。

**「降低 LEO 访问成本」** 此次成功使 SpaceX 预计 LEO 访问成本可降至每公斤约 17 美元，仅燃料成本即达此水平。如果实现航空公司级可靠性，这一成本将进一步降低。

**「社区讨论」** 社区用户对 Starship Flight 16 的成功回收表示高度赞扬，认为这是历史性里程碑，类似于莱特兄弟的首次飞行，将显著降低太空成本。另有用户计算了燃料成本，指出如果实现航空公司级可靠性，LEO 访问成本将大幅下降。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.space.com/space-exploration/launches-spacecraft/spacex-starship-flight-16-ship-landing-holy-grail-of-rocketry-success">SpaceX achieves &#x27;holy grail of rocketry&#x27; with back-to-back Starship ...</a></li>
<li><a href="https://interestingengineering.com/space/spacex-starship-flight-16-super-heavy-booster-catch">SpaceX catches massive Super Heavy booster during Starship Flight ...</a></li>
<li><a href="https://www.jpost.com/science/space/article-919064">SpaceX Starship completes first full orbital rocket recovery in Texas...</a></li>

</ul>
</details>

**标签**: `#Starship`, `#SpaceX`, `#reusable rockets`, `#space technology`, `#engineering milestone`

---

<a id="item-tech-news-2"></a>
### [Blood 编程语言发布](https://github.com/anomalyco/blood) ⭐️ 7.0/10

Blood 编程语言已宣布推出，这是一门新颖的编程语言，其编译器创新引起了黑客新闻社区的显著兴趣。该语言采用了增量检查和形式验证等先进编译器技术，开发者反馈积极。该语言开源，方便开发者探索和使用。

hackernews · closetheloopdev · 12月22日 20:37 · [社区讨论](https://news.ycombinator.com/item?id=51013015)

**「增量检查与形式验证」** 增量检查和形式验证是编译器设计中的成熟技术。它们允许在编译阶段逐步验证代码并提供形式化正确性证明。这些技术为新型系统编程语言提供了基础，支持内存安全、类型化效果和内置验证。

**「社区讨论」** 社区成员对 Blood 编程语言的编译器创新表示积极反馈。一位开发者指出其增量检查器性能令人印象深刻，并分享了相关视频链接；另一用户则对语言未来发展与人工智能集成表示担忧。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blood-lang.org/">Blood: a stupidly fast language for building anything</a></li>
<li><a href="https://github.com/anomalyco/blood">GitHub - anomalyco/blood: A stupidly fast language for ...</a></li>

</ul>
</details>

**标签**: `#programming-languages`, `#compilers`, `#formal-methods`, `#open-source`, `#software-engineering`

---

<a id="item-tech-news-3"></a>
### [OpenRouter 推出 Verified ZDR 政策](https://openrouter.ai/blog/announcements/verified-zdr/) ⭐️ 7.0/10

OpenRouter 推出了 Verified ZDR 政策，该政策专门针对 AI 模型请求中的数据使用进行规范。这项政策旨在提升数据隐私透明度和使用合规性，适用于通过 OpenRouter 平台请求 AI 模型的所有开发者。

hackernews · Seattle3503 · 12月22日 20:33 · [社区讨论](https://news.ycombinator.com/item?id=51012951)

**「零数据保留 \(ZDR\) 政策」** 零数据保留 \(ZDR\) 意味着 AI 提供商在完成推理后不存储用户的提示或响应。OpenRouter 推出 Verified ZDR 作为新的 ZDR 层，要求提供商通过每季度独立审计或严格的第三方风险管理审查来验证合规。

**「社区讨论」** 社区成员对 Verified ZDR 的可信度提出质疑，有人指出其依赖自动化 CSAM 检测器可能存在误报问题。另有用户认为公司曾使用未经授权数据，并建议使用支持受信任执行环境的替代服务如 tinfoil.sh。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openrouter.ai/blog/announcements/verified-zdr/">Introducing Verified ZDR on OpenRouter</a></li>
<li><a href="https://openrouter.ai/blog/insights/zero-data-retention/">Zero Data Retention ( ZDR ): What It Means for AI APIs</a></li>

</ul>
</details>

**标签**: `#AI APIs`, `#Data Privacy`, `#LLM Services`, `#OpenRouter`, `#Content Moderation`

---

<a id="item-tech-news-4"></a>
### [Mistral Discovery：前沿 AI 赋能科学家](https://mistral.ai/news/mistral-discovery/) ⭐️ 7.0/10

Mistral 宣布推出 Discovery 计划，通过紧凑型高性能模型和跨机构合作，将前沿 AI 能力交付给科学家。该计划与 CNRS、INRIA、CERN、ASML 和 Samsung 等机构合作，为科学和工业界奠定新研究工具基础，并让科学难题反馈到 AI 研究中。采用类似 OpenAI Voyager 的代理方法，模型以开放权重形式发布。

hackernews · notfried · 12月22日 15:58 · [社区讨论](https://news.ycombinator.com/item?id=51008586)

**「Mistral Discovery 研究团队」** Mistral AI 宣布推出 Mistral Discovery，这是一个专注于通过开放、主权和前沿 AI 模型推进科学发现的研究团队。该团队已经运作了几个月，包含大约 12 名科学家。通过与 CNRS、INRIA、大学、CERN、ASML 和 Samsung 的合作伙伴关系，团队为科学和工业中的新研究工具奠定基础，同时让其最艰巨的问题反馈到研究中。

**「社区讨论」** 社区成员对 Mistral nano 模型的紧凑高智能表现印象深刻，认为其是 Qwen 3.8 Flash Next 的良好替代品。部分用户将其与 OpenAI Voyager 程序进行比较，关注实际应用效果和公众信任差异。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://mistral.ai/news/mistral-discovery/">Mistral Discovery : Open Science Research Team | Mistral</a></li>
<li><a href="https://news.ycombinator.com/item?id=51008586">Mistral Discovery : Frontier AI in the hands of scientists</a></li>
<li><a href="https://dzen.ru/a/ayqvPgazlxOlZodM">Mistral Discovery объединяет разработку ИИ и научные... | Дзен</a></li>

</ul>
</details>

**标签**: `#AI model release`, `#scientific computing`, `#research tools`, `#open weights`, `#European AI`

---

<a id="item-tech-news-5"></a>
### [使用 OpenTelemetry 追踪在 Datasette 中修复慢 SQL 查询](https://simonwillison.net/2026/Dec/22/opentelemetry-traces/) ⭐️ 7.0/10

Alex Garcia 今年早些时候为 Datasette 添加了 OpenTelemetry 支持。在今天的 Datasette Advent 视频中，他使用该功能追踪了一个基于 700 万航班数据的仪表板中的慢 SQL 查询，并通过添加索引来修复了它。该视频还介绍了三个由 Alex 创建的插件：datasette-otel-viewer 用于本地调试追踪，datasette-otel-otlp-exporter 用于发送追踪到 OTLP 端点，以及 datasette-otel-file-exporter 用于将追踪导出到 JSON 或 Parquet 文件。

rss · Simon Willison · 12月22日 23:58

**「背景」** OpenTelemetry 是一个开源的可观测性框架，用于追踪、指标和日志。在 Datasette 中集成 OpenTelemetry 支持，使得开发者能够追踪数据库查询的性能，从而帮助识别和优化慢查询。

**「影响」** 开发者可以使用这些插件在 Datasette 应用中追踪和优化 SQL 查询，提升整体性能。

**标签**: `#opentelemetry`, `#datasette`, `#sql performance`, `#tracing`, `#open source`

---

<a id="item-tech-news-6"></a>
### [Cloudflare 负责 AI 页面删除不训练 LLM 声明](https://news.ycombinator.com/item?id=51016411) ⭐️ 5.0/10

Cloudflare 在其负责 AI 页面上删除了关于不使用客户数据训练大型语言模型（LLM）的声明。该页面此前声称“我们不自己训练 LLM，因此客户无需担心其数据被用于训练 LLM”。这一移除发生在 2026 年 12 月 8 日至 12 月 15 日之间。Cloudflare 于 2026 年 10 月发布了自家模型 Clef 和 Clef-flash，这些模型基于 Qwen 进行微调。

hackernews · brushfoot · 12月23日 00:28

**「Cloudflare 移除不训练 LLMs 声明」** Cloudflare 于 2026 年 10 月发布了其开源权重决策模型 Clef 和 Clef-flash，这些模型是基于 Qwen 的微调版本。这使得之前在 Responsible AI 页面上宣称“我们不训练大型语言模型”的说法不再准确，因此该句子在 12 月 15 日的页面快照中被移除。

**「社区讨论」** 社区成员指出，Cloudflare 于 2026 年 10 月发布了自家模型 Clef 和 Clef-flash，这些模型基于 Qwen 微调，因此之前关于不训练 LLM 的声明不再准确。部分讨论还涉及 AI 网关流量可能用于 RL 微调，但缺乏官方确认。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://dzen.ru/a/aytKKKUNiES9n4CH">Cloudflare больше не заявляет об отказе от обучения... | Дзен</a></li>
<li><a href="https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai/">Introducing Clef 2: our most accurate decision model , now on Workers...</a></li>

</ul>
</details>

**标签**: `#cloudflare`, `#ai`, `#llm`, `#data-privacy`, `#responsible-ai`

---

<a id="item-tech-news-7"></a>
### [Anthropic 发布 Claude 生成的加密笔记](https://github.com/anthropics/crypto-notes) ⭐️ 5.0/10

Anthropic 在 GitHub 仓库 crypto-notes 中发布了 Claude 生成的加密笔记，探索了公钥加密方案的可验证下界。这些笔记包含门复杂性定理，例如存在公钥加密方案使用 n 个门来加密且破译需要超过 n\(log n\)^c 个门的定理。Claude 生成的这些技术文档旨在为密码学提供可验证的下界，但社区评论指出这些尝试尚未达到突破性水平。

hackernews · madars · 12月22日 19:56 · [社区讨论](https://news.ycombinator.com/item?id=51012335)

**「可验证下界定理」** 在密码学中，可验证下界定理是研究公钥加密方案效率和安全性的基础。这些定理通过数学证明限制了加密操作的计算复杂度。

**「社区讨论」** 评论者认为 Claude 生成的定理过于弱化，加密和破译之间的门数差异仅为 log n 的 c 次方，这对密码学应用不够强有力。另一个讨论焦点在于代码的可读性，指出未列出的指令时间不是固定的。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/anthropics/crypto-notes/tree/main">GitHub - anthropics/crypto-notes</a></li>
<li><a href="https://aiweekly.co/alerts/anthropic-posts-222-claude-authored-crypto-notes-to-github">Anthropic Posts 222 Claude-Authored Crypto Notes to GitHub</a></li>

</ul>
</details>

**标签**: `#Anthropic`, `#Claude`, `#Cryptography`, `#AI`, `#GitHub`

---

<a id="item-tech-news-8"></a>
### [llm-anthropic 0.32 发布，支持 Claude 新模型](https://simonwillison.net/2026/Dec/22/llm-anthropic/) ⭐️ 5.0/10

llm-anthropic 0.32 版本发布，新增了对 claude-opus-5.6 和 claude-sonnet-5.6 模型的支持。这两个模型是 Anthropic Claude 系列的最新版本。现有使用 llm CLI 工具的用户现在可以直接调用这些模型进行交互。

rss · Simon Willison · 12月22日 23:53

**「llm-anthropic 插件背景」** llm 是一个由 Simon Willison 开发的开源命令行工具，用于与大型语言模型交互。llm-anthropic 是该工具的 Anthropic 插件，用于支持 Claude 系列模型。版本 0.32 添加了对 claude-opus-5.6 和 claude-sonnet-5.6 模型的支持。

**「用户影响」** 现有 llm CLI 用户现在可以直接使用这些新模型，无需额外配置。

**标签**: `#llm`, `#anthropic`, `#claude`, `#open-source`, `#cli`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [标普将英伟达信用评级下调至 AA-](https://www.spglobal.com/ratings/en/regulatory/article/-/view/type/HTML/id/3679945) ⭐️ 7.0/10

标普全球评级 12 月 22 日将英伟达长期发行人信用评级从 AA 下调至 AA-，展望为负面。英伟达股价当日收跌 4.6%。

telegram · zaihuapd · 12月23日 01:43

**「背景」** 标普全球评级在 2026 年 11 月将英伟达的信用评级 AA 恢复后不久将其置于展望下。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.investing.com/news/stock-market-news/sp-downgrades-nvidia-by-one-notch-amid-governance-concerns-export-scrutiny-5100827">S &amp; P downgrades Nvidia by one notch amid governance concerns...</a></li>

</ul>
</details>

**标签**: `#NVIDIA`, `#S&amp;P credit downgrade`, `#AA- rating`, `#semiconductor industry`, `#export controls`

---
---
layout: default
title: "Horizon Summary: 2026-12-13 (EN)"
date: 2026-12-13
lang: en
---

> From 27 items, 5 important content pieces were selected

---

**Technology News**
1. [Edge Simplifies PWA Installation](#item-tech-news-1) ⭐️ 6.0/10
2. [datasette-auth-atproto: Bluesky sign-in plugin](#item-tech-news-2) ⭐️ 6.0/10
3. [HN Thread: Optimism on Local AI, Renewables, and Health](#item-tech-news-3) ⭐️ 5.0/10
4. [TableTop-Beamer: Projection Mapping for Tabletop Games](#item-tech-news-4) ⭐️ 5.0/10
5. [MiniMax Adds DeepSeek Flash to M Plan](#item-tech-news-5) ⭐️ 5.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Edge Simplifies PWA Installation](https://blogs.windows.com/msedgedev/2026/12/10/making-the-web-a-better-place-to-discover-and-install-apps/) ⭐️ 6.0/10

Microsoft Edge has simplified Progressive Web App \(PWA\) installation, allowing users to discover and add web apps more easily directly from the browser. This update benefits developers promoting web-based applications and end users on Windows and other platforms seeking native-like experiences. The change reduces dependence on app stores and improves web platform competitiveness.

hackernews · sandromaglione · Dec 13, 00:21 · [Discussion](https://news.ycombinator.com/item?id=50871407)

**「PWA Installation in Microsoft Edge」** Progressive Web Apps \(PWAs\) are web applications that can be installed on a user&\#x27;s device, offering a native-like experience with features such as offline access and push notifications. In Microsoft Edge, installing a PWA has traditionally involved clicking an icon in the address bar or using dedicated installation prompts to add the app to the start menu or taskbar.

**「Community Discussion」** Hacker News users note that Apple is unlikely to implement similar PWA features, citing WebKit&\#x27;s standards position issues as evidence that app store revenue is the primary barrier. One commenter reported a working implementation in Chrome for internal organizational apps, where users install from a published catalog with one click.

<details><summary>References</summary>
<ul>
<li><a href="https://learn.microsoft.com/en-us/microsoft-edge/progressive-web-apps/ux">Use Progressive Web Apps (PWAs) in Microsoft Edge</a></li>
<li><a href="https://www.ninjaone.com/blog/install-pwas-on-microsoft-edge-in-windows/">How to Install PWAs on Microsoft Edge in Windows 10 | NinjaOne</a></li>
<li><a href="https://www.thewindowsclub.com/install-pwa-using-the-new-microsoft-edge-browser">How to install PWA on Microsoft Edge browser - The Windows Club</a></li>

</ul>
</details>

**Tags**: `#PWA`, `#Microsoft Edge`, `#Web Apps`, `#App Installation`, `#Web Standards`

---

<a id="item-tech-news-2"></a>
### [datasette-auth-atproto: Bluesky sign-in plugin](https://simonwillison.net/2026/Dec/12/sign-in-with-bluesky/) ⭐️ 6.0/10

The datasette-auth-atproto 0.1 plugin has been released for Datasette, adding the ability to sign in using Bluesky accounts or any compatible AT Protocol identifier. Unlike datasette-auth-github, it requires no OAuth provider configuration and starts working immediately after installation. The plugin is introduced in Simon Willison&\#x27;s Advent Day 12 video tutorial.

rss · Simon Willison · Dec 12, 23:54

**「AT Protocol and Datasette Authentication」** Bluesky accounts authenticate using the AT Protocol, with protocol-level OAuth documentation available at atproto.com. Datasette introduced authentication and permissions as core concepts in version 0.44.

**「Simplified authentication」** Datasette users can now authenticate with Bluesky without setting up third-party OAuth integrations, reducing configuration overhead for open data tools and instances.

<details><summary>References</summary>
<ul>
<li><a href="https://bsky.network/docs/oauth-client/">OAuth | Bluesky Protocol Services</a></li>
<li><a href="https://simonwillison.net/2020/Jun/12/annotated-release-notes/">Datasette 0.44: The annotated release notes | Simon Willison’s Weblog</a></li>

</ul>
</details>

**Tags**: `#datasette`, `#authentication`, `#atproto`, `#bluesky`, `#permissions`

---

<a id="item-tech-news-3"></a>
### [HN Thread: Optimism on Local AI, Renewables, and Health](https://news.ycombinator.com/item?id=50872798) ⭐️ 5.0/10

A Hacker News thread titled &quot;Ask HN: What are you optimistic about?&quot; posted on December 13, 2026, collected user opinions on optimism in local AI advancements, renewable energy, de-globalization, and personal health breakthroughs. Participants noted Qwen4 running at 40+ tokens per second with 500k context on a gaming laptop, which users described as noticeably smarter than earlier local models that required RPC setups across multiple devices. They also highlighted cost reductions in photovoltaic panels and batteries that could lower CO2 emissions and reduce the political influence of fossil-fuel states, alongside cultural de-globalization where AI content saturation may drive demand for real human interactions and idiosyncrasies. One user expressed optimism for a blood cancer cure based on rapid medical progress over the past five years.

hackernews · joddystreet · Dec 13, 04:16

**「Edge Annual Question」** The Edge Foundation has posed the annual question &quot;What are you optimistic about?&quot; since 2007, inviting a wide range of thinkers to share their optimistic views. This Hacker News thread mirrors that tradition by inviting users to express optimism on topics such as local AI advancements and renewable energy.

**「Community Discussion」** Users reported specific experiences with local AI models like Qwen4 achieving high performance on consumer hardware, describing it as a leap forward from previous setups. Several commenters shared philosophical takes on de-globalization, arguing that AI-generated content will create a backlash craving authentic human connections, similar to reactions against the Industrial Revolution.

<details><summary>References</summary>
<ul>
<li><a href="http://www.edge.org/annual-question/what-are-you-optimistic-about">WHAT ARE YOU OPTIMISTIC ABOUT ? | Edge . org</a></li>

</ul>
</details>

**Tags**: `#AI`, `#Hacker News`, `#local models`, `#renewable energy`, `#community discussion`

---

<a id="item-tech-news-4"></a>
### [TableTop-Beamer: Projection Mapping for Tabletop Games](https://github.com/McFredward/TableTop-Beamer) ⭐️ 5.0/10

TableTop-Beamer, an open-source atmospheric projection mapping system, has been released to enhance tabletop board games with projected visuals. The system uses a projector and camera aimed at the table, with software that interprets the game state to overlay dynamic content. It builds on existing AR concepts such as DynamicLand, offering hobbyists an immersive alternative to flat screens.

hackernews · coconutrandom · Dec 12, 17:02 · [Discussion](https://news.ycombinator.com/item?id=50867196)

**「Dynamicland Projection Mapping」** Projection mapping onto physical surfaces for interactive applications has been demonstrated in programmable systems such as Dynamicland. This earlier work integrated ceiling projectors with cameras and software to support physical UIs and gestures on tables, as explored in 2018.

**「Community Discussion」** Users compared the project to DynamicLand and highlighted potential for visualizing game states in titles like Magic: The Gathering. Some commenters noted it could increase game master preparation burden by requiring extensive asset creation and scene design.

<details><summary>References</summary>
<ul>
<li>Notes from Dynamicland: Geokit | Hacker News</li>
<li>Dynamicland &amp; me - cwervo.com</li>

</ul>
</details>

**Tags**: `#projection mapping`, `#tabletop games`, `#augmented reality`, `#open source`, `#HCI`

---

<a id="item-tech-news-5"></a>
### [MiniMax Adds DeepSeek Flash to M Plan](https://mp.weixin.qq.com/s/fKaKM2HxsXkFTxJJfubkvw) ⭐️ 5.0/10

MiniMax has added the DeepSeek Flash model to its M Plan subscription tier. Users can now call the model in MiniMax Code and other agent tools. In common development tasks, M4 handles planning and review while DeepSeek Flash executes retrieval, coding, and testing, delivering near-M4 performance at a 72% lower token cost.

telegram · zaihuapd · Dec 13, 08:25

**「DeepSeek Flash Model and M Plan Context」** DeepSeek Flash is a lightweight non-reasoning variant from the DeepSeek V4.1 series optimized for efficient coding and agent tasks, with competitive pricing of $0.30 per million input tokens and $1.20 per million output tokens. MiniMax&\#x27;s M Plan subscription tiers previously centered on its proprietary M4 model, and the addition of self-hosted DeepSeek Flash enables users to select it directly in MiniMax Code or via agent tools using their subscription key. This supports a hybrid workflow in which M4 handles planning and quality control while DeepSeek Flash manages retrieval, coding, and testing, delivering performance comparable to standalone M4 at a 72% token cost reduction for common development tasks.

<details><summary>References</summary>
<ul>
<li><a href="https://news.cocoloop.cn/en/2026/12/minimax-m-plan-deepseek-flash/">MiniMax adds DeepSeek Flash to M Plan, claims 72% lower token ...</a></li>
<li><a href="https://blog.lynxflow.co/en/posts/minimax-integrates-deepseek-flash-into-m-plan-subscription/">MiniMax Integrates DeepSeek Flash into M Plan Subscription</a></li>
<li>DeepSeek V4.1 Flash 1017 Models - Intelligence, Performance &amp; Price Comparison | Artificial Analysis</li>

</ul>
</details>

**Tags**: `#DeepSeek Flash`, `#MiniMax M Plan`, `#AI coding agents`, `#model integration`, `#token cost optimization`

---
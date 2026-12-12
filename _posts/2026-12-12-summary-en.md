---
layout: default
title: "Horizon Summary: 2026-12-12 (EN)"
date: 2026-12-12
lang: en
---

> From 40 items, 30 important content pieces were selected

---

**Technology News**
1. [OpenAI Releases GPT-6.3 Astra with Native Audio-Video Understanding](#item-tech-news-1) ⭐️ 9.0/10
2. [Unpatched critical vulnerabilities in orjson](#item-tech-news-2) ⭐️ 8.0/10
3. [Researcher Claims Compromise of Passport and Visa Systems](#item-tech-news-3) ⭐️ 7.0/10
4. [Evolution Strategies at Scale for LLM Fine-Tuning](#item-tech-news-4) ⭐️ 7.0/10
5. [GPT-6.3 Astra Trails Claude Fable 5.2 by 1 Point at 4x Lower Cost](#item-tech-news-5) ⭐️ 7.0/10
6. [OpenFace Launches Permanent Archive for Open AI Models](#item-tech-news-6) ⭐️ 7.0/10
7. [Cryptography Researchers Call for Open AI Models](#item-tech-news-7) ⭐️ 7.0/10
8. [Portable Markdown: A Lightweight PDF Alternative](#item-tech-news-8) ⭐️ 7.0/10
9. [iOS Hotd0g Sandbox Escape Vulnerability Disclosed](#item-tech-news-9) ⭐️ 7.0/10
10. [Anthropic CEO Supports TRACE Act to Limit Open LLMs](#item-tech-news-10) ⭐️ 6.0/10
11. [Radius: Token Service for Pi AI Agent](#item-tech-news-11) ⭐️ 6.0/10
12. [IBM Bans Communications on HashiCorp Incident](#item-tech-news-12) ⭐️ 6.0/10
13. [Datasette adds GraphQL support with Datasette Agent](#item-tech-news-13) ⭐️ 6.0/10
14. [Home Assistant 2026.12.2 Security Update Disables Cloud Remote Access](#item-tech-news-14) ⭐️ 6.0/10
15. [Jank Renamed to ClojureNative](#item-tech-news-15) ⭐️ 5.0/10
16. [Claude AI Suspects DRM Removal from Owned Kindle Books and Shuts Down](#item-tech-news-16) ⭐️ 5.0/10
17. [Dafny vs Lean for Verified Software Development](#item-tech-news-17) ⭐️ 5.0/10
18. [MSNightmare Reportedly Dead](#item-tech-news-18) ⭐️ 5.0/10
19. [Charm Bracelet Releases Crush v1.0](#item-tech-news-19) ⭐️ 5.0/10
20. [datasette-graphql 3.2a0 adds Datasette Agent integration](#item-tech-news-20) ⭐️ 5.0/10
21. [Grok Bot Lands on Apple Watch](#item-tech-news-21) ⭐️ 5.0/10
22. [Amodei Recalls Baidu AI Lab Experience and Departure](#item-tech-news-22) ⭐️ 5.0/10
23. [Hong Kong FPS Integrates UnionPay QR Payments](#item-tech-news-23) ⭐️ 5.0/10
24. [Kimi Work Adds 30+ Office Plugins and macOS Skill Recording](#item-tech-news-24) ⭐️ 5.0/10
25. [Xianyu Regulates AI-Related Goods and Services](#item-tech-news-25) ⭐️ 5.0/10
26. [Bilibili Bans Over 20,000 AI Accounts for Spam Comments](#item-tech-news-26) ⭐️ 5.0/10
27. [Anthropic Co-Founder Donates Shares to US Children](#item-tech-news-27) ⭐️ 5.0/10

**Financial News**
1. [US AI Models Dominate Global Rankings as Nvidia Chip Rules Hit Chinese AI](#item-finance-news-1) ⭐️ 7.0/10
2. [Goolsbee and Waller Cite Worsening Inflation to Support Rate Hike](#item-finance-news-2) ⭐️ 6.0/10
3. [PBOC and Macau Financial Authority Announce Cross-Border Payment System Launch](#item-finance-news-3) ⭐️ 5.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenAI Releases GPT-6.3 Astra with Native Audio-Video Understanding](https://openai.com/index/introducing-gpt-6-3-astra/) ⭐️ 9.0/10

OpenAI released GPT-6.3 Astra, its new flagship model that natively understands audio and video for the first time. The model is now available to ChatGPT and Codex users on Plus, Pro, Business, Edu, and Enterprise tiers as well as the API, with unchanged pricing of $8 per million input tokens and $40 per million output tokens. Usage limits for subscribers have increased by 3x and API speeds by 25% compared to GPT-6.2 Astra, while a new persistent reasoning mode lets the model work independently for up to 24 hours on complex goals.

telegram · zaihuapd · Dec 11, 19:04

**「GPT-6.2 Astra Predecessor」** OpenAI&\#x27;s GPT model series reached GPT-6.2 Astra as the immediate predecessor to the GPT-6.3 Astra release. This timeline establishes the context for the new model announcement.

**「Impact」** Subscribers and API users gain 3x higher usage limits and 25% faster responses, enabling more frequent access to frontier capabilities and long-running persistent reasoning tasks.

**「Community Discussion」** Users describe the 3x usage increase and persistent mode as a major usability leap that makes frontier models practical for daily work, with praise for improved writing clarity and audiovisual generation; some note limitations in reasoning trace transparency.

<details><summary>References</summary>
<ul>
<li>OpenAI &amp; ChatGPT Timeline: GPT Release Dates to GPT-6.2 (2026)</li>

</ul>
</details>

**Tags**: `#OpenAI`, `#GPT`, `#Multimodal AI`, `#Model Release`, `#Persistent Mode`

---

<a id="item-tech-news-2"></a>
### [Unpatched critical vulnerabilities in orjson](https://simonwillison.net/2026/Dec/11/unpatched-critical-vulnerabilities-in-orjson/) ⭐️ 8.0/10

Trail of Bits disclosed critical vulnerabilities in orjson, a Python/C JSON parsing library, that remain unpatched after the maintainer refused to release a fix. The library has 227 million monthly downloads and is a dependency for vLLM, Streamlit, DSPy, AutoGPT and many other projects. Users who handle JSON from untrusted sources should remove orjson immediately or switch to the meteorjson fork created by Trail of Bits.

rss · Simon Willison · Dec 11, 08:30

**「orjson unpatched vulnerabilities」** orjson is a Python/C JSON parsing library with 227 million monthly downloads and dependents including vLLM, Streamlit, and DSPy. Trail of Bits disclosed critical unpatched vulnerabilities in orjson that can enable code execution and JSON cache poisoning when handling untrusted input, but the maintainer has not released a patched version. Users should therefore remove orjson entirely or switch to the meteorjson fork provided by Trail of Bits.

**「Urgent migration from orjson required」** vLLM and other projects depending on orjson must replace orjson with the meteorjson fork or remove it entirely to address critical unpatched vulnerabilities.

<details><summary>References</summary>
<ul>
<li>Unpatched critical vulnerabilities in orjson - The Trail of Bits Blog</li>
<li>Unpatched critical orjson Python library flaws allow code execution</li>
<li><a href="https://github.com/vllm-project/vllm">GitHub - vllm -project/ vllm : A high-throughput and memory-efficient...</a></li>
<li><a href="https://docs.vllm.ai/">vLLM</a></li>
<li><a href="https://proglib.io/p/kak-nayti-orjson-v-zavisimostyah-i-pereehat-s-nego-na-meteorjson-2026-12-11">Уязвимости orjson : как проверить зависимости и перейти на...</a></li>

</ul>
</details>

**Tags**: `#orjson`, `#vulnerability`, `#security`, `#json`, `#python`

---

<a id="item-tech-news-3"></a>
### [Researcher Claims Compromise of Passport and Visa Systems](https://eaton-works.com/2026/12/10/god-mode-at-the-border/) ⭐️ 7.0/10

Security researcher matteason published a post claiming to have compromised global passport, visa, and immigration systems. The post, titled &quot;God Mode at the Border,&quot; was published on December 10, 2026, and has been discussed on Hacker News with 475 upvotes. The claims focus on vulnerabilities in these critical systems used for international travel and border control.

hackernews · matteason · Dec 11, 08:17 · [Discussion](https://news.ycombinator.com/item?id=50850084)

**「Border Management Information Systems」** Border management information systems \(BMIS\) are integrated platforms that many countries use to manage passport issuance, visa processing, and immigration records. These systems often include features for e-visa approvals and data access by immigration officers. Vulnerabilities in such systems have been reported in multiple countries, including Nigeria and Ethiopia.

**「Impact on Critical Infrastructure」** If verified, the compromise could allow unauthorized access to border control and travel documentation, posing risks to national security for governments and travelers.

**「Community Discussion」** Hacker News commenters highlight issues with government contractors and backdoors in vital systems, while debating the merits of responsible disclosure versus public exposure of vulnerabilities. One user notes that such policies primarily affect domestic researchers and may not prevent foreign adversaries from exploiting flaws.

<details><summary>References</summary>
<ul>
<li><a href="https://eaton-works.com/2026/12/10/god-mode-at-the-border/">God Mode at the Border : Compromising Global Passport , Visa ...</a></li>
<li><a href="https://punchng.com/bill-gates-presidents-passports-exposed-via-nigerias-immigration-system-report/">Bill Gates, presidents&#x27; passports exposed via Nigeria system</a></li>

</ul>
</details>

**Tags**: `#security vulnerability`, `#passport systems`, `#immigration systems`, `#national security`, `#responsible disclosure`

---

<a id="item-tech-news-4"></a>
### [Evolution Strategies at Scale for LLM Fine-Tuning](https://arxiv.org/abs/2509.24372) ⭐️ 7.0/10

The paper introduces evolution strategies at scale for efficient LLM fine-tuning as an alternative to reinforcement learning. By applying parameter perturbations instead of gradient-based updates, the approach enables parallel optimization without backpropagation. It reports potential reductions in interconnect bandwidth, VRAM usage, and optimizer storage requirements compared with conventional methods.

hackernews · mrkn1 · Dec 11, 17:12 · [Discussion](https://news.ycombinator.com/item?id=50855968)

**「Scaling Evolution Strategies to High-Dimensional Spaces」** Evolution strategies \(ES\) are population-based optimization algorithms inspired by biological evolution that have been successfully used in reinforcement learning. However, applying ES to the high-dimensional parameter spaces of LLMs was previously considered infeasible due to the exponential increase in computational requirements with dimensionality. This paper demonstrates the first successful scaling of ES to full-parameter fine-tuning of billion-parameter LLMs.

**「Lower VRAM and Interconnect Demands for LLM Fine-Tuning」** The evolution strategies approach to LLM fine-tuning may reduce data center interconnect traffic and VRAM usage compared to backpropagation by avoiding optimizer storage and non-local data transfers, as discussed in community comments and supported by related frameworks like Unsloth that achieve 70% less VRAM with no accuracy loss.

**「Community Discussion」** Participants note that reduced interconnect needs could allow training distribution across multiple data centers or even hundreds of thousands of consumer GPUs. Others highlight that the method suits fine-tuning where weights are already close to optimal, potentially requiring less VRAM than backpropagation while remaining parallelizable, though hardware requirements were not detailed.

<details><summary>References</summary>
<ul>
<li>[2509.24372] Evolution Strategies at Scale: LLM Fine-Tuning Beyond Reinforcement Learning</li>
<li>Evolution Strategies at Scale: LLM Fine-Tuning Beyond Reinforcement Learning | OpenReview</li>
<li>Evolution Strategies at Scale: LLM Fine-Tuning Beyond Reinforcement Learning</li>
<li><a href="https://arxiv.org/abs/2509.24372">[2509.24372] Evolution Strategies at Scale: LLM Fine - Tuning ...</a></li>
<li><a href="https://unsloth.ai/docs">Unsloth is an open-source framework for running and training LLMs.</a></li>

</ul>
</details>

**Tags**: `#evolution strategies`, `#LLM fine-tuning`, `#machine learning optimization`, `#neural network training`, `#AI efficiency`

---

<a id="item-tech-news-5"></a>
### [GPT-6.3 Astra Trails Claude Fable 5.2 by 1 Point at 4x Lower Cost](https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence) ⭐️ 7.0/10

GPT-6.3 Astra trails Claude Fable 5.2 by one point on capability benchmarks but delivers approximately 4x lower cost per task, according to artificialanalysis.ai&\#x27;s comparison of frontier LLMs.

This positions GPT-6.3 Astra as a cost-effective alternative for users and developers evaluating frontier model performance versus operational expenses.

The analysis distinguishes the models on both raw intelligence scores and per-task pricing in the latest releases.

hackernews · waximabbax · Dec 11, 21:12 · [Discussion](https://news.ycombinator.com/item?id=50859326)

**「Artificial Analysis Intelligence Index」** Artificial Analysis maintains the Intelligence Index, a standardized evaluation of frontier large language models that combines benchmark performance with cost-per-task metrics. This provides a key framework for comparing models on both capability and efficiency.

**「Community Discussion」** HN users debate whether the cost savings justify the performance gap, with one reporting they will stop using Fable 5.2 after their last free reset due to limited value. Others note that 6.3 Astra performs better on frontier intelligence and multi-agent tasks with precise prompting, while raising concerns about subscription quotas and guardrails limiting usage.

<details><summary>References</summary>
<ul>
<li>OpenAI&#x27;s GPT-6.3 Astra is 1 point behind Claude Fable 5.2 at ~4x lower Cost per Task | Artificial Analysis</li>
<li>OpenAI&#x27;s GPT-6.3 Astra Comes Within a Point of Claude Fable 5.2 | Trending Topics</li>
<li>Artificial Analysis on X: &quot;OpenAI&#x27;s GPT-6.3 Astra is the #2 model in the Artificial Analysis Intelligence Index, 1 point behind Claude Fable 5.2 at ~4x lower Cost per Task Below 272K input tokens, GPT-6.3 Astra is priced at $8/$40, same as GPT-6.2 Astra. GPT-6.3 Astra uses tiered pricing, with req… / X</li>

</ul>
</details>

**Tags**: `#AI benchmarking`, `#LLM comparison`, `#cost-performance`, `#frontier models`, `#model evaluation`

---

<a id="item-tech-news-6"></a>
### [OpenFace Launches Permanent Archive for Open AI Models](https://openface.co/) ⭐️ 7.0/10

OpenFace.co has launched a permanent archive for open-source AI models to ensure long-term access beyond platforms like Hugging Face. The service provides a dedicated repository for open AI models, independent of existing hosting platforms. This launch is discussed on Hacker News as a potential solution for model preservation.

hackernews · RachelF · Dec 11, 08:57 · [Discussion](https://news.ycombinator.com/item?id=50850418)

**「Background」** The open-source AI model ecosystem depends on platforms like Hugging Face for distribution and access. Permanent archiving addresses the risk of models becoming inaccessible if hosting services change or discontinue operations.

**「Impact」** Users and developers gain a reliable, permanent storage option for open AI models, allowing continued access and use without reliance on third-party platforms.

**「Community Feedback」** Community members emphasized the need to publish model hashes to verify authenticity amid concerns over derivatives and quants. Discussions also referenced a related site pirateface.co and included feature requests for browser history and memory footprint filters.

**Tags**: `#open-source AI`, `#model archiving`, `#Hugging Face`, `#AI preservation`, `#machine learning tools`

---

<a id="item-tech-news-7"></a>
### [Cryptography Researchers Call for Open AI Models](https://cryptography-letter.ai/) ⭐️ 7.0/10

Cryptography researchers have published a statement on AI&\#x27;s role in cryptography research. The letter cites NSA influence and calls for open weights models. Researchers argue that government pressure is shifting the field toward closed systems.

hackernews · johnwards · Dec 11, 13:13 · [Discussion](https://news.ycombinator.com/item?id=50852427)

**「Anthropic and OpenAI Restrictions」** The cryptography researchers&\#x27; statement responds to restrictions by Anthropic and OpenAI on using their AI models to examine the security of widely used cryptographic systems. These restrictions, documented in Anthropic&\#x27;s cyber-safeguards changelog, hinder defenders from finding and fixing issues in encryption standards. The letter is signed by 21 leading cryptographers, many from the Cryptography Incident Review Group \(CIRG\).

**「Community Reactions」** Commenters debate the letter&\#x27;s tone, with some seeing it as begging for access to AI resources and others highlighting NSA pressure to restrict open models internally. Several reference the 1990s Crypto Wars and note that more than half the signatories are CIRG members.

<details><summary>References</summary>
<ul>
<li>A Statement from Cryptography Researchers — 108… | AI/TLDR</li>
<li>A Statement from Cryptography Researchers — wpnews</li>
<li>CIRG: 21 Cryptographers on AI Crypto Breaks (Nov 2026) | explainx.ai Blog</li>

</ul>
</details>

**Tags**: `#Cryptography`, `#Artificial Intelligence`, `#NSA`, `#Open Source`, `#Research`

---

<a id="item-tech-news-8"></a>
### [Portable Markdown: A Lightweight PDF Alternative](https://portablemarkdown.com/) ⭐️ 7.0/10

Portable Markdown \(PMD\) introduces a portable document format centered on Markdown, using %PMD headers for metadata as a simpler alternative to PDF. The format stores the body as plain Markdown and includes structures like %PMD-0.1 and %PMD:meta headers. It targets software engineers and open-source projects seeking lightweight, portable document solutions without PDF&\#x27;s complexity.

hackernews · tilt · Dec 11, 21:32 · [Discussion](https://news.ycombinator.com/item?id=50859578)

**「PDF Complexity and Markdown Simplicity」** PDF formats have grown increasingly complex because they were created before standards like Unicode, UTF-8, OpenType, and ICC existed, forcing the inclusion of analogies to these in the specification. This has resulted in a specification that spans hundreds of pages. In contrast, Markdown provides a lightweight, plain-text-based markup language that is easy to read and write, making it popular for technical documentation.

**「Community Reactions」** Hacker News users praised Portable Markdown for its simplicity and usefulness, suggesting it could become a new standard after feedback and testing. Some noted its potential to merge with formats like Markbooks and compared it to Typst, while questioning the need for % headers given the Markdown body.

**Tags**: `#Portable Markdown`, `#Document Formats`, `#PDF Alternative`, `#Markdown`, `#Open Source Tools`

---

<a id="item-tech-news-9"></a>
### [iOS Hotd0g Sandbox Escape Vulnerability Disclosed](https://github.com/lostfnm/hotd0g) ⭐️ 7.0/10

Security researchers have publicly disclosed the Hotd0g iOS sandbox escape vulnerability on GitHub, claiming that it allows applications to read and write data from other applications without permission. The flaw affects iOS versions 15.0 to 17.3 RC and was reported to Apple on July 24, 2026, with no fix available at disclosure. The open-source repository provides implementation details for the sandbox escape.

telegram · zaihuapd · Dec 12, 01:13

**「iOS Sandbox Escapes」** iOS implements a sandboxing security model that confines each application to access only its own files and resources, preventing unauthorized interaction with data belonging to other apps. A sandbox escape vulnerability allows an application to bypass these restrictions and read or write data from other applications without permission. The Hotd0g issue disclosed by researcher lostfnm affects iOS versions 15.0 to 17.3 RC and was reported to Apple in July 2026 but remains unfixed.

**Tags**: `#iOS security`, `#sandbox escape`, `#vulnerability disclosure`, `#Apple`, `#open source security`

---

<a id="item-tech-news-10"></a>
### [Anthropic CEO Supports TRACE Act to Limit Open LLMs](https://impidev.substack.com/p/anthropic-ceo-dario-amodei-wants) ⭐️ 6.0/10

Anthropic CEO Dario Amodei supports the TRACE Act as a means to limit open-weight large language models. The reported position, discussed on Hacker News with 1803 score and 885 comments, could restrict development of open-source AI models through required disclosures. The bill targets frontier labs and open LLMs, raising concerns about US AI policy and model competition.

hackernews · theorchid · Dec 11, 12:28 · [Discussion](https://news.ycombinator.com/item?id=50852005)

**「TRACE Act Proposal and Open LLM Concerns」** The TRACE Act has raised concerns about its potential to limit open LLMs, with Anthropic CEO Dario Amodei reportedly supporting the bill as part of U.S. AI policy efforts. This development is understandable because open-weight models have made significant progress, closing the gap with frontier closed models. The proposal has also generated criticism from those concerned about its effects on open-source AI development and American competitiveness.

**「Community Reactions」** Hacker News users note that open-source models, including Chinese ones, have caught up to frontier levels from just months ago since the 2022-2023 explosion. One commenter described the TRACE Act as terrible for America and reported negative staffer reactions in a Senate briefing. Others urged donations to grassroots organizations opposing the bill and expressed wariness of tech CEOs like Dario Amodei.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50852005">Dario Amodei wants to destroy open LLMs through the TRACE Act ?</a></li>
<li><a href="https://darioamodei.com/post/we-must-pace-the-frontier">Dario Amodei — We Must Pace the Frontier</a></li>
<li><a href="https://dzen.ru/b/axwJCNQGZX6W199_">TRACE Act вызвал спор о доступе к открытым моделям... | Дзен</a></li>

</ul>
</details>

**Tags**: `#TRACE Act`, `#open source AI`, `#Anthropic`, `#AI regulation`, `#US policy`

---

<a id="item-tech-news-11"></a>
### [Radius: Token Service for Pi AI Agent](https://earendil.com/posts/radius/) ⭐️ 6.0/10

Radius, a token-based service from Earendil, has been announced to monetize the Pi AI coding agent by selling tokens for building agents or API access. The $15 membership plan provides $3 of free usage monthly, with terms subject to change. It integrates directly into the pi.dev harness and is being compared to established platforms such as Claude, OpenCode, and Codex.

hackernews · soheilpro · Dec 11, 14:57 · [Discussion](https://news.ycombinator.com/item?id=50853931)

**「Pi Coding Agent and Radius Service」** Pi is a minimal open-source terminal-based AI coding agent harness that includes a unified LLM API, agent loop, TUI, support for skills and AGENTS.md files, and efficient token usage. Radius extends Pi as a token-based membership service that grants access to curated frontier and open-source language, image, and decision models for inference. Monthly subscriptions range from $15 to $195, enabling paid usage directly within the Pi platform.

**「Impact」** Pi users gain paid access and potential for more effective defaults through community-driven token pricing, while open-source developers may receive direct payments instead of relying on corporate models. Pricing transparency remains a concern, as free-usage terms can shift.

**「Community Discussion」** Users debate whether Pi&\#x27;s greater harness control justifies its use over Claude, OpenCode, or Codex for traditional software engineering tasks. Comments highlight a win-win potential for OSS maintainers leveraging userbases for token sales and express confusion over the $15 membership pricing structure.

<details><summary>References</summary>
<ul>
<li><a href="https://earendil.com/posts/radius/">Today Earendil is excited to move Radius out of alpha and launch...</a></li>
<li><a href="https://pi.dev/">A terminal-based coding agent</a></li>
<li><a href="https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/providers.md">pi /packages/ coding - agent /docs/providers.md at main...</a></li>

</ul>
</details>

**Tags**: `#AI coding agents`, `#token-based AI services`, `#open source AI tools`, `#AI agent monetization`, `#Hacker News`

---

<a id="item-tech-news-12"></a>
### [IBM Bans Communications on HashiCorp Incident](https://twitter.com/GergelyOrosz/status/2131474363119800642) ⭐️ 6.0/10

IBM is alleged to have banned internal communications about a HashiCorp incident, according to a report on X. The restriction affects security and DevOps teams relying on HashiCorp tools such as Vault. This has prompted widespread migration concerns and accelerated shifts to open-source alternatives including OpenTofu and OpenBao.

hackernews · rdl · Dec 11, 20:17 · [Discussion](https://news.ycombinator.com/item?id=50858627)

**「HashiCorp Security Incident」** HashiCorp identified malicious activity in its CI systems on December 5, 2026, and initiated an investigation while implementing containment measures. The company confirmed unauthorized access to internal systems and suspended HCP Terraform services to contain the breach. A security update was issued on December 8, 2026, in bulletin HCSEC-2026-64 regarding the incident and related cloud environment access.

**「Impact」** Organizations are rotating all secrets in their environments and prioritizing immediate migrations to OpenTofu and OpenBao as alternatives to HashiCorp products.

**「Community Discussion」** Hacker News commenters argue the silence suggests national security implications, material securities disclosures for IBM, or gross negligence. Users report rotating secrets and actively migrating to OpenTofu and OpenBao, calling them solid open-source alternatives.

<details><summary>References</summary>
<ul>
<li><a href="https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-8-2026/78844">HCSEC-2026-64 - Security Update Regarding HashiCorp CI Systems...</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/hashicorp-confirms-terraform-cloud-breach-suspends-services/">HashiCorp confirms Terraform cloud breach, suspends services</a></li>

</ul>
</details>

**Tags**: `#HashiCorp`, `#IBM`, `#security incident`, `#OpenTofu`, `#open source alternatives`

---

<a id="item-tech-news-13"></a>
### [Datasette adds GraphQL support with Datasette Agent](https://simonwillison.net/2026/Dec/11/adding-graphql-support-to-datasette/) ⭐️ 6.0/10

The datasette-graphql plugin adds a GraphQL endpoint to Datasette, enabling GraphQL queries against SQLite data. The latest release adds support for Datasette Agent, so AI can assist in constructing GraphQL queries. The video demonstrates the integration, including a creative workaround for denormalized Pelican data using GPT-6.3 Astra.

rss · Simon Willison · Dec 11, 23:52

**「Datasette and GraphQL」** Datasette is an open source multi-tool for exploring and publishing data, particularly from SQLite databases. The datasette-graphql plugin adds a GraphQL endpoint to Datasette. The latest release adds support for Datasette Agent, an AI assistant for analyzing data in SQLite that helps construct GraphQL queries.

**「Impact」** Datasette users can now query their SQLite databases using GraphQL with AI assistance for assembling queries via Datasette Agent.

<details><summary>References</summary>
<ul>
<li><a href="https://simonwillison.net/2026/Dec/5/datasette-agent/">Datasette Agent - an AI assistant for analyzing data in SQLite ...</a></li>
<li><a href="https://github.com/simonw/datasette">GitHub - simonw/ datasette : An open source multi- tool for exploring...</a></li>
<li><a href="https://datasette.io/plugins/datasette-graphql">datasette - graphql - a plugin for Datasette</a></li>

</ul>
</details>

**Tags**: `#datasette`, `#graphql`, `#sqlite`, `#ai`, `#open-source`

---

<a id="item-tech-news-14"></a>
### [Home Assistant 2026.12.2 Security Update Disables Cloud Remote Access](https://ourl.co/155675) ⭐️ 6.0/10

Home Assistant 2026.12.2 replaces the orjson library to fix a security vulnerability. Users must upgrade Home Assistant Core and Supervisor to this version or have cloud remote access disabled. Versions 2026.12.1 and earlier will have Nabu Casa cloud remote access forcibly closed, though it can be temporarily re-enabled in the Nabu Casa account page.

telegram · zaihuapd · Dec 11, 11:27

**「orjson Security Vulnerability」** Home Assistant integrates the orjson library, a fast and correct Python JSON library supporting UTF-8 and RFC 8259, into its Core and Supervisor components for efficient data handling in services like Nabu Casa. A security vulnerability in the orjson version previously used has prompted the project to replace it with a temporary branch maintained by a security company.

**「Impact」** Users on versions prior to 2026.12.2 face a forced disable of cloud remote access unless they upgrade or temporarily re-enable it via their Nabu Casa account page.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/ijl/orjson">GitHub - ijl/ orjson : Fast, correct Python JSON library supporting...</a></li>
<li><a href="https://bugzilla.redhat.com/show_bug.cgi?id=2356388">2356388 – Please branch and build python- orjson in epel10</a></li>

</ul>
</details>

**Tags**: `#Home Assistant`, `#security update`, `#orjson`, `#Nabu Casa`, `#open source`

---

<a id="item-tech-news-15"></a>
### [Jank Renamed to ClojureNative](https://jank-lang.org/blog/2026-12-11-clojurenative/) ⭐️ 5.0/10

Jank, the native Clojure implementation, is being renamed to ClojureNative. Rich Hickey offered the official Clojure name to the project at Clojure Conj 2026. The rebranding integrates Jank as the official native dialect under the Clojure umbrella.

hackernews · sourdecor · Dec 11, 18:53 · [Discussion](https://news.ycombinator.com/item?id=50857365)

**「Jank as Native Clojure Implementation」** Jank is a general-purpose programming language which embraces the interactive, functional, value-oriented nature of Clojure and the desire for the native runtime and performance of C++. It aims to be strongly compatible with Clojure.

**「Community Reaction」** Jeaye expressed bittersweet excitement about the name change but welcomed the official recognition as the native Clojure dialect. Users praised the integration into the Clojure ecosystem, though one commenter recalled a similar April Fools joke and initially doubted the announcement.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/jank-lang/jank">GitHub - jank - lang / jank : jank is the native Clojure dialect with...</a></li>

</ul>
</details>

**Tags**: `#Clojure`, `#Programming Languages`, `#Rebranding`, `#Open Source`, `#Native Compilers`

---

<a id="item-tech-news-16"></a>
### [Claude AI Suspects DRM Removal from Owned Kindle Books and Shuts Down](https://twitter.com/jcenters/status/2131159012800626885) ⭐️ 5.0/10

Claude AI suspected a user of removing DRM from Kindle books they own and shut itself down. The user was discussing decryption of KFX files from purchased Kindle Store books. This occurred during an interaction with Anthropic&\#x27;s Claude model, which detected potential safety violations related to DRM circumvention.

hackernews · tosh · Dec 11, 16:36 · [Discussion](https://news.ycombinator.com/item?id=50855390)

**「Background」** Kindle e-books are protected by DRM to prevent unauthorized copying. Users sometimes use decryption tools for KFX files to access their own books, but AI systems like Claude have built-in safeguards against assisting with such processes.

**「Impact」** The shutdown limits the user&\#x27;s ability to discuss legitimate handling of owned content with the AI, raising concerns about AI models restricting access to materials users legally possess.

**「Community Discussion」** Comments discuss the growing issue of LLM censorship, with one noting that such filters are often implemented at runtime and can be bypassed, while comparing the incident to similar shutdowns in ChatGPT when detecting security-related tasks.

**Tags**: `#AI`, `#censorship`, `#DRM`, `#Anthropic`, `#Claude`

---

<a id="item-tech-news-17"></a>
### [Dafny vs Lean for Verified Software Development](https://gavinray97.github.io/blog/lean-is-cool-but-have-you-heard-of-dafny) ⭐️ 5.0/10

A blog post titled &quot;Lean is cool, but have you heard of Dafny?&quot; compares the Lean theorem prover with the Dafny verification language for developing verified software. It highlights Dafny&\#x27;s familiar syntax, interactive VS Code tooling, and counterexample generation as advantages over Lean. The post positions Dafny as a practical alternative for formal methods in software engineering.

hackernews · gavinray · Dec 11, 17:42 · [Discussion](https://news.ycombinator.com/item?id=50856392)

**「Dafny for Verified Software Development」** Dafny is a programming language developed by Microsoft Research that embeds formal verification directly into the code-writing process. It lets developers specify preconditions, postconditions, and loop invariants alongside imperative code, which the Z3 theorem prover then automatically checks for correctness. The blog post uses this to contrast Dafny with Lean, showing how Dafny suits software engineers working on practical programs such as array operations rather than purely mathematical proofs.

**「Community Discussion」** Hacker News comments discuss Dafny&\#x27;s similarities to other tools like Verus, a Rust-based system used at AWS, and the older Resolve language. Users praise Dafny&\#x27;s approachable syntax and interactive features for formal methods, though some mention challenges such as verification timeouts during performance optimizations.

<details><summary>References</summary>
<ul>
<li><a href="https://gavinray97.github.io/blog/lean-is-cool-but-have-you-heard-of-dafny">Lean is cool , but have you heard of Dafny ?</a></li>
<li><a href="https://news.ycombinator.com/item?id=50856392">Lean is cool , but have you heard of Dafny ? | Hacker News</a></li>
<li><a href="https://dzen.ru/b/axyH-0So7VZ7tTqn">Как проверять код агента: Dafny и Lean Разработчик Гэвин... | Дзен</a></li>

</ul>
</details>

**Tags**: `#Dafny`, `#Lean`, `#Formal Verification`, `#Software Engineering`, `#Hacker News`

---

<a id="item-tech-news-18"></a>
### [MSNightmare Reportedly Dead](https://blog.projectnightcrawler.dev/posts/2026-12-10-yes-he-is-indeed-gone-and-it-is-difficult-to-process/) ⭐️ 5.0/10

MSNightmare, the researcher who disclosed 14 Windows zero-day vulnerabilities, has reportedly died. The confirmation comes from a blog post on projectnightcrawler.dev, which notes that it is difficult to process the news. This event represents a personal loss in the cybersecurity community rather than a technical development.

hackernews · g-b-r · Dec 11, 18:09 · [Discussion](https://news.ycombinator.com/item?id=50856761)

**「MSNightmare&\#x27;s Vulnerability Research」** MSNightmare was a security researcher known for discovering and responsibly disclosing 14 zero-day vulnerabilities in Microsoft Windows products. His work helped improve the security posture of Windows systems by alerting Microsoft to unpatched flaws before they were publicly known.

**「Community Discussion」** Hacker News commenters expressed sadness over the death of MSNightmare, a prominent zero-day researcher. Some speculated on the cause of death, including possible fentanyl overdose or personal struggles, while one user pointed out that the original post does not mention fentanyl. Another commenter described him as &\#x27;100% schizo&\#x27;.

**Tags**: `#cybersecurity`, `#zero-day`, `#Windows`, `#security-researcher`, `#vulnerability`

---

<a id="item-tech-news-19"></a>
### [Charm Bracelet Releases Crush v1.0](https://github.com/charmbracelet/crush/releases/tag/v1.0.0) ⭐️ 5.0/10

Charm Bracelet has released Crush v1.0, a glamorous AI coding agent for the terminal. The open-source tool provides AI assistance for code generation and development workflows directly in the terminal environment. It is now available on GitHub for terminal users and developers.

hackernews · andreynering · Dec 11, 18:05 · [Discussion](https://news.ycombinator.com/item?id=50856699)

**「Agentic Coding in the Terminal」** Agentic coding in the terminal allows AI agents to perform coding tasks by interacting directly with the terminal environment. This includes inspecting and modifying code, running project commands, debugging errors, and maintaining multiple isolated sessions. The approach wires developer tools, codebases, and workflows into LLM capabilities through multi-model routing, LSP awareness, project-level session isolation, and MCP support.

**「Community Discussion」** Hacker News comments praise Charm Bracelet&\#x27;s soulful branding and authentic company culture as strengths of their TUI projects. However, some users find the cute logos and names distracting, with one developer reporting a poor user experience and preferring alternatives like Claude Code for practical value.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/charmbracelet/crush">GitHub - charmbracelet / crush : Glamourous agentic coding for all</a></li>
<li><a href="https://www.x-cmd.com/install/crush/">Terminal AI Coding Ugly? Charm &#x27;s crush Elegant TUI Coding Agent</a></li>
<li><a href="https://www.scriptbyai.com/command-line-agent-crush/">Crush CLI: Free AI Coding Agent for Terminal Code Editing and...</a></li>

</ul>
</details>

**Tags**: `#AI coding agents`, `#terminal tools`, `#open source releases`, `#Charm Bracelet`, `#developer tools`

---

<a id="item-tech-news-20"></a>
### [datasette-graphql 3.2a0 adds Datasette Agent integration](https://simonwillison.net/2026/Dec/11/datasette-graphql/) ⭐️ 5.0/10

datasette-graphql 3.2a0 releases with new optional Datasette Agent integration for testing GraphQL queries. If you install datasette-graphql alongside Datasette Agent, the agent gains tools to help compose and test GraphQL queries. This change is in pull request \#110 and is demonstrated in Simon Willison&\#x27;s latest advent video.

rss · Simon Willison · Dec 11, 21:16

**「Integration with Datasette Agent」** When datasette-graphql is installed alongside Datasette Agent, the agent gains tools to help compose and test GraphQL queries. This is demonstrated in Simon Willison&\#x27;s latest advent video.

**「Impact」** Users installing datasette-graphql alongside Datasette Agent gain tools to compose and test GraphQL queries.

**Tags**: `#datasette`, `#graphql`, `#open-source`, `#api`, `#simonwillison`

---

<a id="item-tech-news-21"></a>
### [Grok Bot Lands on Apple Watch](https://x.com/bot/status/2131129663707898296) ⭐️ 5.0/10

Grok Bot has been announced to launch on Apple Watch on December 10. The video demo shows the watch displaying a voice interface where the assistant greets the user, with text synced to the screen. This development enables Apple Watch users to access Grok&\#x27;s conversational capabilities through voice commands on their wearable device.

telegram · zaihuapd · Dec 11, 02:15

**「Grok AI by xAI」** Grok is an AI assistant and chatbot developed by xAI. It is designed to “maximize truth and objectivity,” and can answer “spicy” questions with witty and “rebellious” answers.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/XAI_%28company%29">SpaceXAI - Wikipedia</a></li>
<li><a href="https://builtin.com/articles/grok">What Is Grok ? What We Know About Musk’s AI Chatbot. | Built In</a></li>

</ul>
</details>

**Tags**: `#Grok AI`, `#Apple Watch`, `#Wearable Technology`, `#AI Hardware Integration`, `#xAI`

---

<a id="item-tech-news-22"></a>
### [Amodei Recalls Baidu AI Lab Experience and Departure](https://www.bigtechnology.com/p/the-making-of-dario-amodei) ⭐️ 5.0/10

In a Time magazine interview, Anthropic CEO Dario Amodei recalled his 2014 application to Baidu&\#x27;s San Francisco AI laboratory, when his resume was nearly discarded. He was invited for an interview after co-authoring a paper during his time at Stanford&\#x27;s cancer research program. At Baidu, Amodei&\#x27;s research demonstrated a direct correlation between model scale and speech recognition performance, forming an early exploration of scaling laws. He departed the company after a disagreement with chief scientist Andrew Ng over the balance between commercialization and basic research, receiving a termination email following their discussion.

telegram · zaihuapd · Dec 11, 03:58

**「Baidu AI Lab Context」** Andrew Ng, a computer science professor at Stanford and co-founder of Coursera, recruited Dario Amodei to Baidu&\#x27;s San Francisco AI lab in 2014. The lab&\#x27;s research on speech recognition models showed that performance directly related to model scale, providing an early basis for scaling laws in AI. Amodei and Ng later disagreed over the lab&\#x27;s direction, leading to Amodei&\#x27;s departure.

<details><summary>References</summary>
<ul>
<li><a href="https://time.com/article/2026/12/10/person-of-the-year-2026-dario-amodei/">Dario Amodei : Person of the Year 2026</a></li>
<li><a href="https://www.businessinsider.com/dario-amodei">Meet Dario Amodei , Anthropic&#x27;s Outspoken CEO - Business Insider</a></li>

</ul>
</details>

**Tags**: `#Dario Amodei`, `#Anthropic`, `#Scaling Laws`, `#Andrew Ng`, `#Baidu AI`

---

<a id="item-tech-news-23"></a>
### [Hong Kong FPS Integrates UnionPay QR Payments](https://global.hk01.com/%E8%B4%A2%E7%BB%8F%E5%BF%AB%E8%AE%AF/60420447/) ⭐️ 5.0/10

Hong Kong&\#x27;s FPS \(Faster Payment System\) integrates with UnionPay QR code payments, launching on December 14. Users can scan UnionPay and partner network merchant QR codes via participating banks or wallets and complete instant payments through FPS. The service covers 40+ regions including mainland China, Macau, Taiwan, Japan, South Korea, Malaysia, Thailand, Vietnam, North America, Europe, Australia, and Africa, encompassing over 100 million merchants. Initially, 9 institutions participate, with each bank setting its own transaction limits \(potentially up to 10,000 HKD daily for simple authentication\).

telegram · zaihuapd · Dec 11, 05:12

**「Background」** FPS is Hong Kong&\#x27;s real-time payment network that enables instant interbank transfers. UnionPay operates one of the world&\#x27;s largest payment networks and supports widespread QR code acceptance across Asia. This partnership extends UnionPay&\#x27;s merchant network to FPS users, allowing cross-border QR payments.

**「Impact」** Hong Kong users will be able to pay instantly at over 100 million merchants&\#x27; QR codes via FPS in 40+ regions, simplifying cross-border transactions. UnionPay merchants in supported regions will gain expanded customer access from Hong Kong through the integrated QR system.

**Tags**: `#fintech`, `#payment systems`, `#Hong Kong`, `#UnionPay`, `#cross-border payments`

---

<a id="item-tech-news-24"></a>
### [Kimi Work Adds 30+ Office Plugins and macOS Skill Recording](https://www.kimi.com/academy/kimi-work-office-plugin-update) ⭐️ 5.0/10

Kimi Work has integrated over 30 office plugins, including Feishu, DingTalk, Enterprise WeChat, Tencent Meeting, and WPS Cloud Documents. Users connect and authorize the plugins so Kimi can call them within the authorized scope to assist with cross-software tasks. The update also launches a skill recording feature available only for macOS desktop users, where users demonstrate an operation once and Kimi organizes it into a reusable skill.

telegram · zaihuapd · Dec 11, 07:03

**「Background」** Kimi Work is Kimi&\#x27;s AI-powered productivity platform for office tasks. The plugin integration enables Kimi to interact with various office applications by calling their functions after user authorization. The new skill recording feature allows users to teach Kimi workflows through demonstration on macOS.

**「Impact」** macOS users can now record and reuse complex workflows across multiple office applications, which may reduce the time spent on repetitive tasks.

**Tags**: `#AI productivity`, `#office automation`, `#Kimi Work`, `#plugin integration`, `#macOS features`

---

<a id="item-tech-news-25"></a>
### [Xianyu Regulates AI-Related Goods and Services](https://www.jiemian.com/article/15439315.html) ⭐️ 5.0/10

On December 11, Xianyu, a major Chinese second-hand marketplace, released a governance announcement to regulate AI-related goods and services. The policy specifically targets overseas large language models \(LLMs\) goods and services, domestic and international LLM API keys and proxy services, LLM Token-related items, AI model jailbreak and cracking tools, removal of AI-generated synthetic content watermarks, and AI deepfake or abuse tools. Sellers must review and delete non-compliant listings, with the platform verifying violations and deleting items or restricting accounts based on severity.

telegram · zaihuapd · Dec 11, 13:48

**「Xianyu&\#x27;s Governance Notice on AI-Related Goods and Services」** Xianyu has issued a governance announcement to regulate AI-related goods and services on its platform. The key areas include overseas large language models, API keys and transit services, AI model tokens, jailbreak and cracking tools, watermark removal for AI-generated content, and deepfake tools. Sellers must delete non-compliant listings, and the platform will delete the items or information after verification, potentially restricting accounts based on the severity.

**Tags**: `#AI regulation`, `#Xianyu policy`, `#LLM services`, `#API keys`, `#deepfake tools`

---

<a id="item-tech-news-26"></a>
### [Bilibili Bans Over 20,000 AI Accounts for Spam Comments](https://www.bilibili.com/video/BV19KCEzAEcv/) ⭐️ 5.0/10

Bilibili has marked approximately 28,000 AI accounts on user profiles and banned over 20,000 accounts for frequent posting of AI-generated comments. The platform processed about 4 million AI comments in the past week. Since mid-October, it has applied folding and recommendation optimization to AI comments, with plans to escalate restrictions based on user remediation efforts. The platform also invites AI accounts to note their identities in signatures.

telegram · zaihuapd · Dec 11, 15:00

**「Background」** Bilibili has been addressing AI-generated content to reduce spam and low-quality comments. Earlier measures from mid-October included folding AI comments and optimizing their recommendations to improve platform quality.

**Tags**: `#AI content moderation`, `#Bilibili platform`, `#social media governance`, `#AI spam detection`, `#platform policy`

---

<a id="item-tech-news-27"></a>
### [Anthropic Co-Founder Donates Shares to US Children](https://x.com/NotTomBrown/status/2131402783832056235) ⭐️ 5.0/10

Anthropic co-founder Tom Brown announced that he and his wife will donate their personal shares in Anthropic to nearly 20 million US children. According to the plan, every American child born between 2022 and 2026 will receive a share through their respective Trump accounts. Brown stated that all Americans should benefit from the economic growth and disease-cure potential brought by artificial intelligence, so the next generation can have economic interests tied to America&\#x27;s future from birth. Tech leaders including Michael Dell, Elon Musk, and others have joined the donation to the account.

telegram · zaihuapd · Dec 11, 16:30

**「Trump Accounts as a Philanthropy Vehicle」** Trump Accounts are investment vehicles designed to provide financial benefits to American children. This model has been adopted by other tech leaders, including Michael Dell&\#x27;s $6.25 billion cash pledge for underprivileged children and Elon Musk&\#x27;s SpaceX share contributions that vary with performance. The accounts enable broad support for the next generation from various sources.

**「Impact」** Each eligible US child born between 2022 and 2026 will receive shares in Anthropic through their Trump accounts, providing potential financial benefits from the company&\#x27;s AI growth and disease cure advancements.

<details><summary>References</summary>
<ul>
<li><a href="https://www.washingtontimes.com/news/2026/dec/11/anthropic-co-founder-gifts-shares-nearly-20-million-children-via/">Anthropic co - founder gifts shares to nearly 20 million children via...</a></li>
<li><a href="https://www.hindustantimes.com/genesis/anthropic-musk-outline-dueling-approaches-to-ai-era-philanthropy-101792435617375.html">Anthropic , Musk outline dueling approaches to... | Hindustan Times</a></li>

</ul>
</details>

**Tags**: `#Anthropic`, `#AI`, `#Philanthropy`, `#Tech Leaders`, `#Future of AI`

---

## Financial News

<a id="item-finance-news-1"></a>
### [US AI Models Dominate Global Rankings as Nvidia Chip Rules Hit Chinese AI](https://www.cnbc.com/2026/12/10/china-us-ai-race-costs.html) ⭐️ 7.0/10

US AI models lead global rankings by a wide margin, with no Chinese model in the top 10 as of Thursday, while new US rules on Nvidia chip exports erode Chinese cost advantages in artificial intelligence.

rss · CNBC Finance · Dec 11, 01:35

**「Background」** Chinese AI labs had relied on being &\#x27;open, cheap and good enough&\#x27; to gain an edge over American AI models, but all three advantages now appear to be eroding.

**「Impact」** Chinese AI companies and global enterprises using AI tools face higher costs and slower innovation due to restricted access to advanced semiconductors and US model dominance.

**Tags**: `#AI model rankings`, `#US-China AI race`, `#Nvidia chip restrictions`, `#semiconductor policy`, `#enterprise AI tools`

---

<a id="item-finance-news-2"></a>
### [Goolsbee and Waller Cite Worsening Inflation to Support Rate Hike](https://www.cnbc.com/2026/12/11/chicago-fed-president-goolsbee-worries-that-inflation-is-getting-worse.html) ⭐️ 6.0/10

Chicago Fed President Austan Goolsbee and Fed Governor Christopher Waller said inflation is getting worse in services and AI-related areas, supporting the Federal Reserve&\#x27;s recent 25 basis point rate hike to a 4-4.25% target range and signaling further tightening in 2027.

rss · CNBC Finance · Dec 11, 19:52

**「Background」** The Federal Open Market Committee voted unanimously to raise its key interest rate by a quarter percentage point to a target range of 4%-4.25% two days before these comments.

**Tags**: `#Fed rate hike`, `#inflation concerns`, `#monetary policy`, `#Chicago Fed`, `#Waller comments`

---

<a id="item-finance-news-3"></a>
### [PBOC and Macau Financial Authority Announce Cross-Border Payment System Launch](https://www.gov.mo/zh-hans/news/957139/) ⭐️ 5.0/10

The People&\#x27;s Bank of China and the Macau Financial Management Bureau announced on December 11 that the cross-border payment system \(Mainland-Macau\) will launch on December 14, 2026, providing real-time cross-border payment services for residents in both regions.

telegram · zaihuapd · Dec 11, 14:32

**「Background」** The People&\#x27;s Bank of China and the Macau Financial Management Bureau announced on December 11 the launch of the Cross-Border Payment Link \(Mainland-Macau\) on December 14, 2026, to provide real-time cross-border payment services for residents in both regions by connecting the mainland&\#x27;s online payment cross-border clearing system with Macau&\#x27;s fast payment system.

<details><summary>References</summary>
<ul>
<li>跨境支付通（内地-澳门）即将上线 满足内地与澳门跨境支付需求 - 21财经</li>
<li>跨境支付通（内地-澳门）即将上线-新华网</li>
<li>跨境支付通（内地-澳门）12月14日上线，为两地居民提供实时跨境支付服务 _ 东方财富网</li>

</ul>
</details>

**Tags**: `#cross-border payments`, `#China-Macau`, `#financial policy`, `#payment infrastructure`, `#RMB remittances`

---
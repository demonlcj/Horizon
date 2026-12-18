---
layout: default
title: "Horizon Summary: 2026-12-18 (EN)"
date: 2026-12-18
lang: en
---

> From 45 items, 33 important content pieces were selected

---

**Technology News**
1. [Rune: Rust-native desktop and web apps as Electron alternative](#item-tech-news-1) ⭐️ 8.0/10
2. [Anthropic Publishes Claude Conjectures and Validation Grants](#item-tech-news-2) ⭐️ 8.0/10
3. [Mistral 5 Nano and Flash Models Released](#item-tech-news-3) ⭐️ 7.0/10
4. [PHP CVE-2026-128988: Shell Escaping Bypass in Legacy Charsets](#item-tech-news-4) ⭐️ 7.0/10
5. [Gmail Retains Send As for Third-Party Accounts](#item-tech-news-5) ⭐️ 7.0/10
6. [1Password Autofill Leaks Personal Data](#item-tech-news-6) ⭐️ 7.0/10
7. [Bill C-22 Privacy Legislation Passage](#item-tech-news-7) ⭐️ 7.0/10
8. [BX3D Engine Brings 3D to NES](#item-tech-news-8) ⭐️ 7.0/10
9. [Keycloak Authentication Bypass Vulnerability Disclosed](#item-tech-news-9) ⭐️ 7.0/10
10. [Datasette Paper: Collaborative Markdown Documents](#item-tech-news-10) ⭐️ 7.0/10
11. [Tencent Releases Hy Image 3.5 AI Image Model](#item-tech-news-11) ⭐️ 7.0/10
12. [China Merchants Report: Red Fruit AI Short Drama Platform 224M DAU](#item-tech-news-12) ⭐️ 7.0/10
13. [EU Fines TikTok 1.91 Billion Euros Under DSA](#item-tech-news-13) ⭐️ 7.0/10
14. [Anthropic Opens Public Beta for Zero Data Retention Enterprise Safeguards](#item-tech-news-14) ⭐️ 7.0/10
15. [Magnolia Launches Free Post-Quantum Certificate Authority](#item-tech-news-15) ⭐️ 6.0/10
16. [China Solar Ingot Equipment Exports Spike to US](#item-tech-news-16) ⭐️ 6.0/10
17. [Reflections on xkcd&\#x27;s Internet Friends](#item-tech-news-17) ⭐️ 5.0/10
18. [USB LiDAR for VL53L9CX ToF Sensor](#item-tech-news-18) ⭐️ 5.0/10
19. [Go 1.28 Release Candidate Released](#item-tech-news-19) ⭐️ 5.0/10
20. [Gilad Edelman on AI Slop Eroding Literary Trust](#item-tech-news-20) ⭐️ 5.0/10
21. [Brecon Beacons Fit Upside Down in Grand Canyon](#item-tech-news-21) ⭐️ 5.0/10
22. [Alibaba Leads China&\#x27;s AI Programming Market with 47.6% Share](#item-tech-news-22) ⭐️ 5.0/10
23. [AMD Discloses Radeon vBIOS Vulnerability, No Fixes for RX 5000 and RX 6000](#item-tech-news-23) ⭐️ 5.0/10
24. [Musk Announces Grok 4.8 Next Week and Grok 4.9 in 3-4 Weeks](#item-tech-news-24) ⭐️ 5.0/10
25. [MIIT Requires AI for Anti-Fraud Resource Monitoring](#item-tech-news-25) ⭐️ 5.0/10
26. [NVIDIA Proposes Revenue-Sharing Model for Cloud Providers](#item-tech-news-26) ⭐️ 5.0/10

**Technology Blog**
1. [vLLM Ascend&\#x27;s Async EPLB for MoE Load Balancing](#item-tech-blog-1) ⭐️ 8.0/10
2. [The Internet Didn&\#x27;t Get Worse, You Just Got Old](#item-tech-blog-2) ⭐️ 4.0/10

**Financial News**
1. [Chicago Fed President Warns of AI Inflation Threat](#item-finance-news-1) ⭐️ 7.0/10
2. [JPMorgan Launches AI Platform with 25+ Agents for Wealth Advisors](#item-finance-news-2) ⭐️ 6.0/10
3. [Smaller Cybersecurity Companies May Gain Edge Against AI Attacks](#item-finance-news-3) ⭐️ 5.0/10
4. [Small businesses hedge risks with prediction markets](#item-finance-news-4) ⭐️ 5.0/10
5. [Kuaishou Fined 417 Million Yuan for Ghost Takeout](#item-finance-news-5) ⭐️ 5.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Rune: Rust-native desktop and web apps as Electron alternative](https://opencode.ai/changelog/v2.6.0) ⭐️ 8.0/10

OpenCode.ai released Rune v2.6.0, a framework for building native desktop and web applications entirely in Rust as an Electron replacement. It delivers 14.6x faster first paint and 14.9x faster input-ready performance compared to Electron on Windows warm startup. The update targets developers seeking improved startup times and lower memory usage for cross-platform apps.

hackernews · wondersky · Dec 17, 15:01 · [Discussion](https://news.ycombinator.com/item?id=50936753)

**「Electron Limitations and Rune Framework」** Electron has been a standard for desktop apps but its use of Chromium leads to high CPU and memory usage as well as slow startup. The Rune framework is a native GPU-rendered Rust UI library for desktop and web, offering a lightweight and fast alternative.

**「Performance Benefits」** Developers and organizations replacing Electron with Rune gain 14.6x faster first paint and 14.9x faster input readiness along with better memory efficiency for desktop and web applications.

**「Community Discussion」** Hacker News commenters praise Rust for memory efficiency and performance but highlight compilation requiring substantial disk space and being slow. One user questions the 100x speedup claim, citing measured 14.6x first-paint and 14.9x input-ready gains instead.

<details><summary>References</summary>
<ul>
<li><a href="https://opencode.ai/changelog/v2.6.0">Goodbye Electron: Native Desktop and Web on Rune - opencode.ai</a></li>
<li><a href="https://news.ycombinator.com/?p=7">Hacker News</a></li>

</ul>
</details>

**Tags**: `#Rust`, `#Electron`, `#Desktop Applications`, `#Performance`, `#Open Source`

---

<a id="item-tech-news-2"></a>
### [Anthropic Publishes Claude Conjectures and Validation Grants](https://www.anthropic.com/conjectures) ⭐️ 8.0/10

Anthropic has published the Claude Conjectures catalog, listing hundreds of biological hypotheses that Claude agents derived from public genome data and that have not yet been confirmed in experiments. The company is offering up to $100 million for academic or nonprofit researchers to test them. Each conjecture can receive one award of $120,000 in cash plus $100,000 in Claude credits, with review beginning the first week of January.

hackernews · acossta · Dec 17, 17:05 · [Discussion](https://news.ycombinator.com/item?id=50938868)

**「AI Agents Generating Biological Hypotheses」** Claude Conjectures applies frontier AI agents to publicly available genomics data to generate novel biological hypotheses. Anthropic&\#x27;s biology team used collaborating AI agents to process genome mining campaigns, forming clear hypotheses before human review and refinement.

**「Grants for Validating Claude Biology Conjectures」** Academic and nonprofit researchers can receive grants of up to $100 million to experimentally validate hundreds of Claude-generated biological conjectures in their labs, with each project including $120,000 in cash and $100,000 in Claude credits.

**「Community discussion」** Commenters argued that hypothesis generation in a data center still leaves experimental work, and its bottlenecks, to outside labs. One researcher with wet-lab experience questioned whether $120,000 covers consumables, while another said the grants may mainly legitimize the claim that Claude can produce actionable novel ideas rather than simply fund open science.

<details><summary>References</summary>
<ul>
<li><a href="https://fortune.com/2026/12/17/anthropic-claude-ai-agents-biology-discoveries-conjectures-100-million-grants/">Anthropic ’s AI agents make tens of thousands of possible... | Fortune</a></li>
<li><a href="https://www.unite.ai/anthropic-launches-claude-conjectures-with-grants-for-lab-testing/">Anthropic Launches Claude Conjectures with Grants for Lab Testing</a></li>
<li>Introducing Claude Conjectures \ Anthropic</li>
<li>Anthropic releases hundreds of AI biology ‘conjectures’ — and offers $100 million for testing them | Nature</li>
<li>Anthropic’s AI agents make tens of thousands of possible breakthroughs in biology | Fortune</li>

</ul>
</details>

**Tags**: `#AI`, `#Scientific Discovery`, `#Anthropic`, `#Claude`, `#Biology`

---

<a id="item-tech-news-3"></a>
### [Mistral 5 Nano and Flash Models Released](https://mistral.ai/news/mistral-5/) ⭐️ 7.0/10

Mistral has released the Nano and Flash variants of its fifth model generation. These efficient models achieve 64 on the AA cybersecurity index and 41 out of 43 on data analytics benchmarks, showing strong performance gains over prior versions. They support local deployment on hardware such as the DGX Spark and Strix Halo through 5-bit or 6-bit quantization, making them suitable for cybersecurity scanning and data tasks.

hackernews · terramex · Dec 17, 18:33 · [Discussion](https://news.ycombinator.com/item?id=50940325)

**「NemoChonks Series Overview」** The NemoChonks series comprises the Mistral 5 Nano and Mistral 5 Flash models, which were developed in partnership with NVIDIA as part of the Nemotron Coalition. These open-weight models leverage advanced Mixture-of-Experts architectures to achieve frontier performance with reduced resource demands. The Mistral 5 Flash model features 422 billion total parameters with 24 billion active parameters, enabling efficient serving and a 1M token context window for agentic and coding applications.

**「Community Discussion」** Users praise the Nano model&\#x27;s high cybersecurity benchmark scores for enabling always-on security scanning and auditing on every commit using modest hardware like the DGX Spark or Strix Halo. The Flash variant is noted for landing on the pareto frontier in data analytics exams with 41/43 correct, marking a significant improvement over previous generations such as Mistral Large 4.

<details><summary>References</summary>
<ul>
<li><a href="https://mistral.ai/news/mistral-5/">Mistral 5. Nano and Flash</a></li>
<li><a href="https://docs.mistral.ai/models/mistral-5-flash">Mistral 5 Flash | Mistral documentation</a></li>

</ul>
</details>

**Tags**: `#Mistral AI`, `#LLM Efficiency`, `#Model Benchmarking`, `#AI Deployment`, `#Parameter Optimization`

---

<a id="item-tech-news-4"></a>
### [PHP CVE-2026-128988: Shell Escaping Bypass in Legacy Charsets](https://github.com/php/php-src/security/advisories/GHSA-8w5p-3fr7-83xp) ⭐️ 7.0/10

A PHP security advisory reports CVE-2026-128988 as a command injection vulnerability caused by a shell escaping bypass in legacy charsets. The issue affects PHP applications interfacing with shell commands on systems using legacy character encodings. Review the GitHub advisory GHSA-8w5p-3fr7-83xp for technical details and mitigation steps.

hackernews · petecooper · Dec 17, 14:22 · [Discussion](https://news.ycombinator.com/item?id=50936130)

**「Shell Escaping Bypass in Legacy Charsets」** PHP&\#x27;s shell escaping functions, such as escapeshellarg\(\), neutralize special characters in user input to prevent command injection when passing data to shell commands. These functions fail to handle legacy character sets and encodings, especially in non-UTF8 system locales used for CJK languages, allowing externally influenced input to construct OS commands. This results in command injection, as defined in CWE-78.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/php/php-src/security/advisories/GHSA-8w5p-3fr7-83xp">Shell escaping bypass with legacy charsets can lead to ...</a></li>
<li><a href="https://www.herodevs.com/vulnerability-directory/cve-2026-128988?php">EOL Fix Available | CVE-2026-128988 | PHP</a></li>

</ul>
</details>

**Tags**: `#PHP`, `#Security Vulnerability`, `#Command Injection`, `#Shell Escaping`, `#Legacy Charsets`

---

<a id="item-tech-news-5"></a>
### [Gmail Retains Send As for Third-Party Accounts](https://support.google.com/mail/answer/17101213?hl=en) ⭐️ 7.0/10

Google will retain the Send as feature for third-party accounts in Gmail instead of removing it. The decision follows direct user feedback and is confirmed on the official support page. This change prevents the need for widespread migration to Google Workspace or other email providers by users who have relied on the feature for years.

hackernews · nreece · Dec 17, 06:42 · [Discussion](https://news.ycombinator.com/item?id=50931799)

**「Background」** The Send as feature lets users send emails from custom domain addresses while using their Gmail account as the client. Google had previously planned to discontinue support for third-party accounts, which prompted migration concerns among users. User requests led to the retention decision rather than a full removal.

**「Impact」** Users can continue sending from custom domains via Gmail without migrating to Google Workspace, avoiding additional costs and setup work. The feature remains available indefinitely for affected accounts.

**「Community Reaction」** Users praised the retention, with one noting years of reliance and the significant migration effort avoided. Another expressed relief at not needing to switch providers, while a third raised concerns about potential changes to POP server settings starting in 2027.

**Tags**: `#Gmail`, `#custom domains`, `#email services`, `#Google Workspace`, `#user feedback`

---

<a id="item-tech-news-6"></a>
### [1Password Autofill Leaks Personal Data](https://www.terra.security/blog/1leak-1password-autofill-leak) ⭐️ 7.0/10

1Password&\#x27;s autofill feature leaked user names, emails, and partial card numbers. This affects users who enabled autofill in their browser extensions. The leak stems from insufficient isolation when the password manager injects form data into the browser&\#x27;s untrusted sandbox.

hackernews · mkmk · Dec 17, 17:43 · [Discussion](https://news.ycombinator.com/item?id=50939439)

**「Browser Security Model」** The browser security model integrates password manager extensions directly into the page rendering process, placing them in the same sandbox as web content. This allows malicious webpages to observe autofill menus and infer user credentials through side-channel techniques. 1Password addressed specific aspects of this exposure in recent updates.

**「Impact」** Users risk exposure of their personal data to attackers via browser autofill. Organizations should review extension configurations and consider native autofill or self-hosted alternatives like KeePass.

**「Community Discussion」** Users debate abandoning browser extensions for native autofill or KeePass to mitigate risks, citing browser security model failures and 1Password&\#x27;s shift to full extension-based architecture after Manifest V2 changes. Some view KeePass as excessive while emphasizing passkeys and unique passwords as better defenses.

<details><summary>References</summary>
<ul>
<li><a href="https://www.terra.security/blog/1leak-1password-autofill-leak">1Password Autofill Leaked Name, Email &amp; Card Digits</a></li>
<li><a href="https://tldr.tech/story/f57d45b8-e9ac-4c21-89b5-d1a140505e74">1Password Autofill Leaked Name, Email &amp; Card Digits | TLDR</a></li>

</ul>
</details>

**Tags**: `#1Password`, `#autofill`, `#browser security`, `#password managers`, `#data leaks`

---

<a id="item-tech-news-7"></a>
### [Bill C-22 Privacy Legislation Passage](https://openmedia.org/press/item/bill-c-22s-passage-is-a-generational-mistake) ⭐️ 7.0/10

Bill C-22 has passed into law in Canada, a development criticized by privacy advocates as a generational mistake that undermines data privacy protections. The legislation raises concerns over lawful access requirements, mandatory data retention, and regulations for AI chatbot services, driving tech companies to leave the Canadian market. This affects developers and organizations handling personal data in the country.

hackernews · laurex · Dec 17, 14:24 · [Discussion](https://news.ycombinator.com/item?id=50936183)

**「Bill C-22 Lawful Access Bill」** Bill C-22, formally An Act respecting lawful access, allows law enforcement to compel electronic service providers to disclose user data based on reasonable grounds that a crime has been or will be committed. The bill has cleared the House of Commons and is advancing, with the minister open to shortening the data retention period. VPN providers have threatened to leave Canada over concerns that the legislation creates a backdoor into encrypted data, raising privacy risks for users.

**「Windscribe Leaving Canada Over Bill C-22」** Windscribe has announced it is leaving Canada following the enactment of Bill C-22, stating that continued operation would require weakening the privacy protections it provides to users. Similar threats of departure have come from other companies including NordVPN and Signal over the bill&\#x27;s lawful access requirements.

**「Community Discussion」** Users discuss the bill&\#x27;s implications, with one noting that overreach like this often leads to greater organizing, as seen after the US Communications Decency Act. Another highlights C-34 legislation that could limit zero-data-retention AI models by broadly defining chatbot services, while developers call for decentralized apps and encryption to avoid walled gardens.

<details><summary>References</summary>
<ul>
<li><a href="https://ca.news.yahoo.com/jay-goldberg-senators-must-stand-210037302.html">JAY GOLDBERG: Senators must stand up to... - Yahoo News Canada</a></li>
<li><a href="https://www.ipolitics.ca/2026/06/18/lawful-access-bill-clears-the-house-before-start-of-summer-recess/">Lawful access bill clears the House before start of summer... - iPolitics</a></li>
<li><a href="https://www.theepochtimes.com/world/minister-open-to-shortening-data-retention-period-in-lawful-access-bill-6045714">Minister Open to Shortening Data Retention Period in Lawful Access ...</a></li>
<li><a href="https://globalnews.ca/news/12196284/tech-company-fleeing-canada-bill-c22/">Windscribe says it is fleeing Canada over Liberal ‘lawful access’ bill ...</a></li>
<li><a href="https://news.ycombinator.com/item?id=50927980">Tell HN: Canada just passed privacy -destroying Bill C - 22 , companies ...</a></li>
<li><a href="https://windscribe.com/blog/windscribe-is-leaving-canada/">Windscribe is Leaving Canada</a></li>

</ul>
</details>

**Tags**: `#privacy legislation`, `#Canada tech policy`, `#AI compliance`, `#data privacy`, `#lawful access`

---

<a id="item-tech-news-8"></a>
### [BX3D Engine Brings 3D to NES](https://www.bxfoundry.com/bx3d/) ⭐️ 7.0/10

The BX3D Engine adapts sophisticated 3D techniques to the NES, rendering recognizable scenes under extreme 1980s hardware limits in an elegant and impressive demo. This is achieved with the console&\#x27;s limited resources, such as 2KB CHR ROM and constrained RAM. The result is a technical achievement that stands out in retro computing circles.

hackernews · npongratz · Dec 17, 14:05 · [Discussion](https://news.ycombinator.com/item?id=50935913)

**「Generative AI for Legacy Hardware」** Large language models have begun to be applied to the development of software for vintage hardware platforms. OpenAI&\#x27;s GPT-6.3 Astra model, in particular, has been employed to prototype intricate systems such as 3D rendering engines. These applications demonstrate how generative AI can accelerate innovation in retro computing.

**「Community Discussion」** Supplied comments praise the engine&\#x27;s interpretability and elegance, calling it attractive and impressive despite potential for visual incomprehensibility in similar projects. Users note its novelty compared to demoscene on other platforms and draw comparisons to Rare&\#x27;s Project Dream and games like The Eidolon.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bxfoundry.com/bx3d/">BX3D Engine for NES - bxfoundry.com</a></li>
<li><a href="https://www.xda-developers.com/someone-used-gpt-6-3-astra-build-3d-game-engine-43-year-old-nes-looks-shockingly-good/">Someone used GPT-6.3 Astra to build a 3D game engine for the ...</a></li>
<li><a href="https://www.tomshardware.com/video-games/nintendo/retro-enthusiast-vibe-codes-prototype-3d-engine-for-nes-with-gpt-6-3-astra-bx3d-brings-mario64-style-action-to-the-43-year-old-8-bit-console">Retro enthusiast vibe codes prototype 3D engine for NES with ...</a></li>

</ul>
</details>

**Tags**: `#retro computing`, `#NES`, `#3D rendering`, `#hardware optimization`, `#demoscene`

---

<a id="item-tech-news-9"></a>
### [Keycloak Authentication Bypass Vulnerability Disclosed](https://nvd.nist.gov/vuln/detail/cve-2026-127227) ⭐️ 7.0/10

A security advisory has disclosed CVE-2026-127227, an authentication bypass vulnerability in Keycloak that enables account takeovers. The flaw allows attackers to switch users by exploiting mutable session state in the authNotes map. This affects open-source Keycloak IAM users, particularly those using federated login or passkeys.

hackernews · mahmoudimus · Dec 17, 20:44 · [Discussion](https://news.ycombinator.com/item?id=50942394)

**「Keycloak Identity Brokering Post-Login Flag」** Keycloak provides identity brokering to support federated authentication with external identity providers. During the post-broker login process, it sets an auth state note in the session&\#x27;s mutable authNotes map to indicate successful IdP response. The CVE-2026-127227 flaw allows an attacker to manipulate this flag, enabling account takeover.

**「Keycloak Account Takeover Risk」** The authentication bypass in Keycloak enables account takeover and user session switching, affecting Red Hat Build of Keycloak deployments that use federated login or passkeys. Organizations should upgrade to the patched version immediately to prevent unauthorized access.

**「Community Discussion」** Hacker News discussion centered on the root cause as a mutable session object and authNotes map enabling user switching. Commenters noted it may not be as severe internally but remains concerning for federated logins and passkeys, alongside frustration over recurring security issues in the complex software.

<details><summary>References</summary>
<ul>
<li><a href="https://access.redhat.com/security/cve/cve-2026-127227">CVE - 2026 - 127227 - Red Hat Customer Portal</a></li>
<li><a href="https://blog.ostorlab.co/keycloak-broker-account-takeover-cve-2026-127227.html">Keycloak Identity Brokering Account Takeover ( CVE - 2026 - 127227 )</a></li>
<li><a href="https://github.com/keycloak/keycloak/issues/56244">[ CVE - 2026 - 127227 ] Account takeover in 26.8.2: post-broker login flag...</a></li>
<li>CVE-2026-127227 – Authentication Bypass / Account Takeover – Red Hat Build of Keycloak and Red Hat S - IONIX</li>

</ul>
</details>

**Tags**: `#Keycloak`, `#authentication vulnerability`, `#security advisory`, `#account takeover`, `#open source`

---

<a id="item-tech-news-10"></a>
### [Datasette Paper: Collaborative Markdown Documents](https://simonwillison.net/2026/Dec/17/datasette-paper/) ⭐️ 7.0/10

Alex Garcia has released Datasette Paper, a collaborative Markdown editor plugin for Datasette. The plugin supports simultaneous multi-author editing of Markdown documents and allows embedding of filtered tables or custom SQL queries directly into the documents. This integration is demonstrated in the Datasette Advent Day 17 video.

rss · Simon Willison · Dec 17, 21:14

**「Background」** Datasette provides a web-based interface for querying and publishing data from SQLite databases using SQL. Datasette Paper extends this platform by combining collaborative Markdown editing with the ability to embed live data widgets such as filtered tables and SQL query results.

**「Impact」** This enables collaborative teams to author and edit documentation or reports that include live, filtered data views from Datasette, with real-time updates visible to multiple authors.

**Tags**: `#datasette`, `#open-source`, `#collaborative-editing`, `#markdown`, `#data-tools`

---

<a id="item-tech-news-11"></a>
### [Tencent Releases Hy Image 3.5 AI Image Model](https://mp.weixin.qq.com/s/-QoneSVOidO5HAzHU0A8yg) ⭐️ 7.0/10

Tencent has released Hy Image 3.5, its professional AI image generation model. The model supports text-to-image, image-to-image generation, up to 2K resolution, and multi-turn continuous editing. New features include transparent generation, group image generation, and visual reference, aimed at commercial visual design such as posters, drama storyboards, UI design, and game visuals. Internal blind testing shows the formal version improves over 30% overall compared to preview, with Chinese text-to-image up 20%, image-to-image up 27%, and multi-turn consistency nearly 50%. The model is available in apps like Yuanbao and WorkBuddy, and Tencent Cloud API prices 2K images at 0.20 yuan each.

telegram · zaihuapd · Dec 17, 08:59

**「Background」** Preview versions of Hy Image models have been available for internal testing. The formal release of Hy Image 3.5 provides enhanced capabilities for professional visual design workflows requiring consistent multi-turn edits and high-resolution outputs.

**「Impact」** Designers and developers can now generate and edit 2K-resolution images with improved multi-turn consistency through Tencent Cloud API at 0.20 yuan per image or integrated apps like Yuanbao and WorkBuddy, directly supporting commercial projects in UI design and game visuals.

**Tags**: `#AI Image Generation`, `#Tencent Hy Image`, `#Model Release`, `#Visual AI`, `#Creative Tools`

---

<a id="item-tech-news-12"></a>
### [China Merchants Report: Red Fruit AI Short Drama Platform 224M DAU](https://weibo.com/1642634100/RwmRiDDh3) ⭐️ 7.0/10

According to the China Merchants Securities report on AI short dramas, the Red Fruit platform recorded 224 million daily active users in November with an average of 173 minutes of daily usage per user. This exceeds the metrics of leading Chinese platforms including Douyin, Bilibili, WeChat, and Xiaohongshu. The report outlines ByteDance&\#x27;s integrated ecosystem, where Seedance and Jimeng provide content creation tools, Tomato supplies IP, and Douyin and Red Fruit handle distribution and monetization to form a closed loop.

telegram · zaihuapd · Dec 17, 10:04

**「AI Short Drama Ecosystem」** AI short dramas represent an emerging trend in Chinese digital content creation, where artificial intelligence is used to generate short-form videos. ByteDance has built a closed-loop ecosystem for this format, utilizing tools such as Seedance and JiMeng for production, Tomato for IP supply, and platforms like Douyin and 红果 for distribution and monetization. This model has supported strong platform performance in the competitive short video market.

<details><summary>References</summary>
<ul>
<li>报告称红果短剧11月日活达2.24亿，人均单日使用时长接近3小时|b站|小红书|知名企业|中国网络视听发展研究报告（2026）_网易订阅</li>
<li>中金报告：红果11月DAU达2.24亿，人均单日使用173分钟，AI短剧闭环受关注</li>
<li>报告称红果平台11月日活达2.24亿，用户人均单日使用时长173分钟，持续高于抖音、B站、微信和小红书；10月红果总榜前五名均由AI短剧包揽</li>

</ul>
</details>

**Tags**: `#AI Short Dramas`, `#User Engagement Metrics`, `#China Tech Industry`, `#Content Creation`, `#AI Applications`

---

<a id="item-tech-news-13"></a>
### [EU Fines TikTok 1.91 Billion Euros Under DSA](https://digital-strategy.ec.europa.eu/en/news/commission-fines-tiktok-eur191-billion-breaching-digital-services-act?hl=zh-CN) ⭐️ 7.0/10

The European Commission has fined TikTok 1.91 billion euros under the Digital Services Act for its addictive design features that pose risks to users, especially minors. The infinite scroll, autoplay, and personalized recommendations were found to lack sufficient mitigation measures. TikTok has opposed the decision, stating it is based on political reasons rather than objective evidence, and announced plans to appeal to the EU Court.

telegram · zaihuapd · Dec 17, 14:32

**「Digital Services Act Risk Management」** The Digital Services Act \(DSA\) requires very large online platforms \(VLOPs\) to identify, assess and mitigate systemic risks to users&\#x27; physical and mental well-being. Articles 34 and 35 of the DSA specifically govern these obligations for VLOPs such as TikTok.

**「TikTok must redesign addictive features」** TikTok, which has 189 million users in the EU, must modify its platform design by May 2027 by disabling key addictive features such as infinite scroll and autoplay, introducing effective screen-time breaks, and preventing minors from using the platform at night. The company has been fined €1.91 billion and plans to appeal the decision to the EU courts.

<details><summary>References</summary>
<ul>
<li><a href="https://digital-strategy.ec.europa.eu/en/news/commission-fines-tiktok-eur191-billion-breaching-digital-services-act">Commission fines TikTok € 1 . 91 billion for breaching the Digital...</a></li>
<li><a href="https://www.euronews.com/2026/12/17/eu-fines-tiktok-191-billion-and-orders-overhaul-of-addictive-features">EU fines TikTok € 1 . 91 billion and orders overhaul of addictive features</a></li>
<li><a href="https://www.rte.ie/news/europe/2026/1217/1603233-tiktok-fine/">TikTok fined € 1 . 91 bn by EU over harmful, addictive design</a></li>
<li><a href="https://www.rte.ie/news/europe/2026/1217/1603233-tiktok-fine/">TikTok fined € 1 . 91 bn by EU over harmful, addictive design</a></li>
<li><a href="https://www.euronews.com/2026/12/17/eu-fines-tiktok-191-billion-and-orders-overhaul-of-addictive-features">EU fines TikTok € 1 . 91 billion and orders overhaul of addictive features</a></li>
<li><a href="https://www.aa.com.tr/en/europe/eu-fines-tiktok-more-than-2b-over-addictive-design-risks-to-users-well-being/4162759">EU fines TikTok more than $2B over addictive design , risks to users...</a></li>

</ul>
</details>

**Tags**: `#Digital Services Act`, `#TikTok`, `#addictive design`, `#EU regulation`, `#social media algorithms`

---

<a id="item-tech-news-14"></a>
### [Anthropic Opens Public Beta for Zero Data Retention Enterprise Safeguards](https://claude.com/resources/articles/offer-zero-data-retention-with-enterprise-frontier-safeguards) ⭐️ 7.0/10

Anthropic is opening a public beta for its Enterprise Frontier Safeguards \(EFS\) zero data retention service, allowing companies that build products on the Claude platform to offer it to qualified enterprise customers. This service was previously limited to internal enterprise use only. Automated security monitoring data is stored exclusively in the customer&\#x27;s or developer&\#x27;s own storage, with neither Anthropic nor cloud providers retaining it. Both parties must qualify, and support for Microsoft Foundry is expected to launch soon.

telegram · zaihuapd · Dec 18, 01:31

**「Enterprise Frontier Safeguards \(EFS\)」** Enterprise Frontier Safeguards \(EFS\) is Anthropic&\#x27;s enterprise solution that provides zero data retention \(ZDR\) while incorporating advanced safeguards against AI misuse. It achieves this by storing all data in cloud infrastructure controlled by the customer, with neither Anthropic nor cloud providers retaining any information. EFS was announced on September 1, 2026, to support privacy-focused enterprise AI deployments.

**「Zero Data Retention for Claude Enterprise Customers」** Companies building products on the Claude platform can now offer Enterprise Frontier Safeguards with zero data retention to qualified customers in public beta, where data used for automated security monitoring is stored in the customer&\#x27;s own storage and not retained by Anthropic or cloud providers. This service was previously only available for internal enterprise use.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/news/enterprise-frontier-safeguards">Developing Enterprise Frontier Safeguards with our customers</a></li>
<li><a href="https://www.mindstudio.ai/blog/anthropic-zero-data-retention-enterprise-safeguards">Anthropic &#x27;s Zero Data Retention : What It Really Means... | MindStudio</a></li>
<li><a href="https://www.cxtoday.com/security-privacy-compliance/anthropic-zero-data-retention-enterprise-ai/">Anthropic Adopts Zero Data Retention After Enterprise ... - CX Today</a></li>
<li><a href="https://privacy.anthropic.com/en/articles/8956058-i-have-a-zero-data-retention-agreement-with-anthropic-what-products-does-it-apply-to">I have a zero data retention agreement with Anthropic .</a></li>

</ul>
</details>

**Tags**: `#Anthropic`, `#Claude`, `#Enterprise AI`, `#Data Privacy`, `#Zero Data Retention`

---

<a id="item-tech-news-15"></a>
### [Magnolia Launches Free Post-Quantum Certificate Authority](https://blog.magnolia-ca.eu/hello/) ⭐️ 6.0/10

Magnolia has launched a free post-quantum certificate authority operated in Europe. The service issues TLS certificates using Merkle Tree Certificates to support post-quantum cryptography. It is available to organizations seeking quantum-resistant certificate authorities without cost.

hackernews · toomuchtodo · Dec 17, 20:30 · [Discussion](https://news.ycombinator.com/item?id=50942178)

**「Post-Quantum Cryptography Transition」** The global shift toward post-quantum cryptography is driven by the advancing capabilities of quantum computers, which threaten to break widely used public-key encryption methods. The NSA has issued an immediate transition advisory, and a joint statement from industry leaders reinforces the need for proactive adoption in protocols like TLS. Magnolia&\#x27;s free post-quantum CA in Europe addresses this by providing an alternative to commercial certificate authorities during the transition.

**「Impact」** Organizations can obtain free post-quantum TLS certificates from the new European CA, but adoption may require client and server updates for Merkle Tree Certificate support as well as root store inclusion.

**「Community Discussion」** Commenters praised the talent and expertise of the Magnolia team. Others raised concerns that a new CA would face slow adoption without client, server, and root store support for Merkle Tree Certificates, plus potential resource competition with established providers like Let&\#x27;s Encrypt.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50730738">NSA advises immediate transition to post-quantum cryptography ...</a></li>
<li><a href="https://news.ycombinator.com/item?id=50740554">Joint statement on transition to post-quantum cryptography ...</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#certificate authority`, `#Merkle Tree Certificates`, `#TLS security`, `#open source`

---

<a id="item-tech-news-16"></a>
### [China Solar Ingot Equipment Exports Spike to US](https://newsletter.semianalysis.com/p/ingot-we-trust-musks-moves-towards) ⭐️ 6.0/10

China exported 2,102 crystal pullers to the US between July and October 2026, worth $624 million, marking a sudden spike from near-zero levels in prior months. The US took 94% of China&\#x27;s worldwide puller exports by units and 97% by value over that period. This was accompanied by 507 wire saws worth $157 million and other wafer tools, suggesting a factory ramp-up. SemiAnalysis&\#x27;s ChipBook OSINT flagged this anomaly in October 2026, linking it to Musk&\#x27;s solar initiatives aimed at US solar supremacy.

rss · Semianalysis · Dec 17, 15:05

**「Musk&\#x27;s Solar Ambitions」** Elon Musk&\#x27;s solar ambitions are connected to the growing electricity requirements of artificial intelligence, data centers, electric vehicles, and industrial infrastructure. The spike in imports of solar ingot production equipment from China, as detected through customs data by SemiAnalysis&\#x27;s ChipBook, suggests the early stages of large-scale solar manufacturing projects in the US.

**「Impact」** US solar manufacturers and projects may gain accelerated access to ingot and wafer production equipment, potentially speeding up domestic solar capacity expansion.

<details><summary>References</summary>
<ul>
<li><a href="https://elonbuzz.com/elon-musks-worlds-first-1000gw-solar-factory-shocked-energy-industry/">Elon Musk &#x27;s World&#x27;s First 1000GW Solar Factory SHOCKED Energy...</a></li>

</ul>
</details>

**Tags**: `#solar energy`, `#supply chain analysis`, `#customs data`, `#OSINT`, `#Elon Musk`

---

<a id="item-tech-news-17"></a>
### [Reflections on xkcd&\#x27;s Internet Friends](https://www.standingpad.org/posts/2026/12/reflections-on-xkcd-s-internet-friends/) ⭐️ 5.0/10

The blog post reflects on xkcd&\#x27;s “Internet Friends” comic, highlighting the contrast between the unstructured internet forums of the past and modern algorithmic platforms. The author notes how early internet connections created a stronger feeling of &quot;connecting the world&quot; in random, unstructured ways. This reflection draws from personal experiences and cultural shifts in online communities.

hackernews · standingpad · Dec 17, 05:55 · [Discussion](https://news.ycombinator.com/item?id=50931374)

**「xkcd Internet Friends Comic」** The xkcd comic &\#x27;Internet Friends&\#x27; \(3338\) is a long vertical strip that traces Cueball&\#x27;s internet journey from dial-up bulletin boards in the 1990s to modern algorithmic platforms. Created by Randall Munroe, it contrasts the unstructured, community-driven early forum era with today&\#x27;s centralized services, providing the cultural reference point for nostalgic reflections on internet history.

**「Nostalgia and Selection Bias」** Hacker News comments express strong nostalgia for the old internet&\#x27;s unstructured nature, with users recalling random connections and community feel from their youth. Several discuss selection bias, noting that early users were more exceptional due to access barriers, while today&\#x27;s platforms cater to average preferences. Additional points include AI text reducing the value of personal writing and Discord&\#x27;s resemblance to old forum experiences.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Xkcd">xkcd - Wikipedia</a></li>
<li><a href="https://xkcd.com/">xkcd : Internet Friends</a></li>
<li><a href="https://www.explainxkcd.com/wiki/index.php/3338:_Internet_Friends">3338: Internet Friends - explain xkcd</a></li>

</ul>
</details>

**Tags**: `#xkcd`, `#internet culture`, `#nostalgia`, `#tech history`, `#hacker news`

---

<a id="item-tech-news-18"></a>
### [USB LiDAR for VL53L9CX ToF Sensor](https://github.com/RemiFM/USB-LiDAR-VL53L9) ⭐️ 5.0/10

The GitHub repository RemiFM/USB-LiDAR-VL53L9 demonstrates USB connectivity for the VL53L9CX 8x8 time-of-flight sensor. This enables maker applications such as USB MIDI controllers and robot vision modules. The open-source interface maps 64 depth pixels to control changes plus blob tracking for embedded systems and robotics.

hackernews · kristianpaul · Dec 17, 15:17 · [Discussion](https://news.ycombinator.com/item?id=50937027)

**「VL53L9 dToF Matrix LiDAR」** STMicroelectronics&\#x27; VL53L9CX is an advanced direct Time-of-Flight \(dToF\) matrix LiDAR sensor. This sensor is packaged with a 6-axis IMU into a plug-and-play USB-C device.

**「Community Discussion」** A user connected the sensor via an Adafruit breakout to a QT Py RP2040 to build a USB MIDI controller that sends 64 CCs for depth pixels and three more for X/Y/Z blob tracking, paired with a custom FM synth app. Another developer combined the ToF sensor with an RGB camera to create a robot and drone vision module.

<details><summary>References</summary>
<ul>
<li>GitHub - RemiFM/USB-LiDAR-VL53L9: USB accessory device with VL53L9 Time of Flight sensor (dToF 3D LiDAR) &amp; 6-axis IMU · GitHub</li>
<li>USB-LiDAR-VL53L9/README.md at main · RemiFM/USB-LiDAR-VL53L9 · GitHub</li>
<li>Validated firmware &amp; demo application by RemiFM · Pull Request #2 · RemiFM/USB-LiDAR-VL53L9 · GitHub</li>

</ul>
</details>

**Tags**: `#hardware`, `#open source`, `#ToF sensor`, `#robotics`, `#embedded systems`

---

<a id="item-tech-news-19"></a>
### [Go 1.28 Release Candidate Released](https://go.dev/doc/go1.28) ⭐️ 5.0/10

Go 1.28 Release Candidate is released featuring small language syntax improvements such as blank struct literals and new analysis tools. The update also includes changes to gofmt and doc comments, where ASCII quote sequences \(&\#x27;&\#x27;, \`\`\) are no longer rewritten into Unicode. These enhancements are available for testing in the Go 1.28 RC, with the final release anticipated shortly.

hackernews · typical182 · Dec 17, 17:08 · [Discussion](https://news.ycombinator.com/item?id=50938897)

**「Go Release Cadence」** Go releases follow a six-month cadence. The prior version, Go 1.27, was released in August 2026. Go 1.28 is now in its release candidate phase, with a full release expected in February 2027.

**「Community Discussion」** Hacker News comments describe the release as a large update with an overview provided. Users appreciate the vetfiles tool for closing a library usability gap and note that gofmt no longer rewrites ASCII quotes in doc comments, while one commenter likens the blank struct literal syntax to C++ initialization.

<details><summary>References</summary>
<ul>
<li><a href="https://go.dev/doc/go1.28">Go 1.28 Release Notes - The Go Programming Language</a></li>
<li><a href="https://go.dev/doc/go1.27">Go 1.27 Release Notes - The Go Programming Language</a></li>

</ul>
</details>

**Tags**: `#Go`, `#Programming Languages`, `#Release`, `#Syntax Improvements`, `#Developer Tools`

---

<a id="item-tech-news-20"></a>
### [Gilad Edelman on AI Slop Eroding Literary Trust](https://simonwillison.net/2026/Dec/18/gilad-edelman/) ⭐️ 5.0/10

The Atlantic published an opinion piece by Gilad Edelman arguing that AI-generated content from tools like ChatGPT is eroding trust in traditional literature and the publishing industry. Edelman claims that writers who produce work through traditional methods at great emotional cost are losing opportunities to polished but hollow &quot;slop&quot; created by AI prompts, affecting their chances at audience and recognition. The piece further states that this undermines readers&\#x27; trust in gatekeepers at journals and publishing houses, and warns that the literary establishment may struggle to regain lost credibility once trust is eroded.

rss · Simon Willison · Dec 18, 00:27

**「Gilad Edelman on AI and Literary Publishing」** Gilad Edelman, senior editor at The Atlantic, published &quot;The Literary Industry Is Destroying Its Own Credibility&quot; in December 2026. The piece argues that literary journals and award committees are natural candidates to lead the fight against AI-generated writing passed off as human work but are hindered by challenges in distinguishing AI text from human writing. The Atlantic posted about the article on X, noting that calling into doubt the tools to distinguish human and AI texts is helping chatbot authors deceive the public.

**「Eroding Trust in Literary Publishing」** Readers&\#x27; trust in literary gatekeepers and journals is being undermined by AI-generated slop, with the literary establishment at risk of permanently losing credibility once readers&\#x27; trust is eroded.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theatlantic.com/ideas/2026/12/pangram-ai-literature-denial/689790/">The Literary Industry Is Destroying Its Own Credibility</a></li>
<li><a href="https://www.theatlantic.com/author/gilad-edelman/">Gilad Edelman - The Atlantic</a></li>
<li><a href="https://x.com/TheAtlantic/status/2133536447978147933">The Atlantic on X: &quot;Some literary institutions are calling ...</a></li>
<li><a href="https://www.linkedin.com/posts/daily-ai-wire_ai-generated-slop-pollutes-online-content-activity-7453128320587546625-befP">AI - Generated &#x27; Slop &#x27; Pollutes Online Content, Eroding Trust</a></li>

</ul>
</details>

**Tags**: `#AI`, `#Generative AI`, `#Literature`, `#Publishing`, `#Societal Impact`

---

<a id="item-tech-news-21"></a>
### [Brecon Beacons Fit Upside Down in Grand Canyon](https://simonwillison.net/2026/Dec/17/fits-in-grand-canyon/) ⭐️ 5.0/10

Simon Willison has released a web tool that uses GPT-6.3 Astra and custom prompting to demonstrate the Brecon Beacons mountain range fitting upside down into the Grand Canyon. The tool generates a video visualization after Willison pondered the idea during a visit to the South Rim. It provides an AI-powered answer to whether the UK mountains would fit in the canyon hole.

rss · Simon Willison · Dec 17, 22:32

**「AI Geospatial Visualization」** The Brecon Beacons are the largest mountain range in South Wales near Willison&\#x27;s hometown in Gloucestershire. The Grand Canyon is a major geological feature in Arizona. The demonstration relies on advanced LLM prompting techniques to create creative geospatial visualizations.

**Tags**: `#artificial intelligence`, `#prompt engineering`, `#Simon Willison`, `#visualization`, `#fun demonstration`

---

<a id="item-tech-news-22"></a>
### [Alibaba Leads China&\#x27;s AI Programming Market with 47.6% Share](https://m.sohu.com/a/1050974756_115831/?pvid=000115_3w_a) ⭐️ 5.0/10

IDC&\#x27;s July 16 report states that Alibaba holds a 47.6% revenue share in China&\#x27;s AI programming market for 2025, ahead of the combined shares of the second to fifth places. Zhipu CodeGeeX ranks second with 11.5%, followed by SenseTime Raccoon at 10.5%, Tencent CodeBuddy at 6.9%, and Baidu Comate at 6.0%. The market is valued at 3.99 billion RMB in 2025 and is projected to reach 11.73 billion RMB by the end of 2026.

telegram · zaihuapd · Dec 17, 12:16

**「Context of the AI Programming Market Report」** The AI programming market encompasses revenue generated by AI-assisted coding tools and platforms that help developers with code generation, debugging, and optimization. IDC, a global market research firm, regularly publishes reports to measure competitive shares and growth trends in China&\#x27;s technology sectors.

<details><summary>References</summary>
<ul>
<li><a href="https://www.aliyun.com/analyst-reports/idc-aicoding-2025">IDC发布《2025年中国AI编程市场份额报告》，阿里云份额第一-阿里云</a></li>
<li>IDC发布2025年中国AI编程市场份额报告：阿里市场份额第一 超第二至第五名总和_新浪财经_新浪网</li>

</ul>
</details>

**Tags**: `#AI Programming`, `#Chinese Market`, `#IDC Report`, `#Alibaba`, `#AI Tools`

---

<a id="item-tech-news-23"></a>
### [AMD Discloses Radeon vBIOS Vulnerability, No Fixes for RX 5000 and RX 6000](https://news.qq.com/rain/a/20261216A07S9B00) ⭐️ 5.0/10

AMD disclosed two security advisories on December 8, 2026, detailing vulnerabilities in the vBIOS firmware of Radeon graphics cards. The RX 5000 and RX 6000 series will not receive firmware updates due to hardware limitations, with no planned fixes. RX 7000 series cards already have fixed firmware available, while RX 9000 series is unaffected. The most critical issue, CVE-2023-20502, carries a CVSS 4.0 score of 8.5 and requires local access privileges to exploit.

telegram · zaihuapd · Dec 17, 15:02

**「AMD Radeon vBIOS Vulnerabilities and Firmware Limitations」** AMD Radeon graphics cards use vBIOS firmware to initialize the GPU hardware at boot. The company disclosed multiple security vulnerabilities in the vBIOS of RX 5000 and RX 6000 series, with the most severe CVE-2023-20502 carrying a CVSS rating of 8.5. Due to hardware limitations that prevent post-manufacturing firmware updates, AMD has no security fixes planned for these older generations, unlike the RX 7000 series which includes mitigation paths.

**「No firmware updates for RX 5000 and RX 6000 GPUs」** Users of AMD Radeon RX 5000 and RX 6000 series cards cannot receive firmware updates to address the disclosed vBIOS vulnerabilities due to hardware limitations, leaving them exposed to risks including CVE-2023-20502 \(CVSS 8.5\) that could enable out-of-bounds memory reads or writes and result in loss of confidentiality or integrity. RX 7000 series cards have mitigation paths via firmware updates.

<details><summary>References</summary>
<ul>
<li><a href="https://wccftech.com/amd-reveals-serious-security-flaws-affecting-radeon-rx-5000-rx-6000-rx-7000-gpus-but-older-cards-wont-receive-fixes/">AMD Reveals Serious Security Flaws Affecting Radeon RX 5000 , RX ...</a></li>
<li><a href="https://www.guru3d.com/story/amd-radeon-vbios-security-flaws-leave-rx-5000-and-rx-6000-owners-without-fixes/">AMD Radeon vBIOS Security Flaws Leave RX 5000 and RX 6000 ...</a></li>
<li><a href="https://www.techpowerup.com/355850/amd-details-security-flaws-behind-radeon-rx-7000-vbios-updates">AMD Details Security Flaws Behind Radeon RX 7000 vBIOS Updates</a></li>
<li><a href="https://www.pcgamer.com/hardware/graphics-cards/generations-of-amd-radeon-gpus-have-a-potentially-nasty-vbios-vulnerability-but-only-a-handful-of-cards-will-actually-get-a-fix-for-it/">Generations of AMD Radeon GPUs have a potentially nasty vBIOS ...</a></li>
<li><a href="https://wccftech.com/amd-reveals-serious-security-flaws-affecting-radeon-rx-5000-rx-6000-rx-7000-gpus-but-older-cards-wont-receive-fixes/">AMD Reveals Serious Security Flaws Affecting Radeon RX 5000, RX ...</a></li>
<li><a href="https://www.guru3d.com/story/amd-radeon-vbios-security-flaws-leave-rx-5000-and-rx-6000-owners-without-fixes/">AMD Radeon vBIOS Security Flaws Leave RX 5000 and RX 6000...</a></li>

</ul>
</details>

**Tags**: `#AMD Radeon`, `#vBIOS`, `#vulnerability`, `#GPU`, `#firmware security`

---

<a id="item-tech-news-24"></a>
### [Musk Announces Grok 4.8 Next Week and Grok 4.9 in 3-4 Weeks](https://x.com/elonmusk/status/2133743338071212488) ⭐️ 5.0/10

Elon Musk announced that Grok 4.8 will release next week, powered by reinforcement learning on the Grok 1.7T model and delivering major gains over Grok 4.7, though it is not yet the leading model. Grok 4.9 is scheduled for release in 3 to 4 weeks using the Grok 1.8T model with a cyclic architecture, and training for a 3.6T cyclic model is planned to start before Christmas. These details outline xAI&\#x27;s upcoming model development plans, shifting focus to advanced training techniques such as reinforcement learning and cyclic architectures.

telegram · zaihuapd · Dec 18, 02:54

**「Grok Base Model Development」** xAI is advancing its Grok AI models through new base models with trillions of parameters. The Grok 1.7T and Grok 1.8T models, incorporating reinforcement learning and cyclic architectures, will form the foundation for the upcoming Grok 4.8 and 4.9 versions, following the Grok 4.7 release.

**「Impact」** Grok users will soon experience major performance improvements with the Grok 4.8 release next week through reinforcement learning on the Grok 1.7T model and further advancements with Grok 4.9 in 3-4 weeks using the Grok 1.8T cyclic architecture.

<details><summary>References</summary>
<ul>
<li>Musk Says Grok 4.8 Is Due Next Week, With Grok 4.9 in January | TeslaNorth.com</li>
<li>Elon Musk on X: &quot;Grok 1.7T is in RL and releases next week as Grok 4.8. Major improvement over Grok 4.7, but not yet a leading model. Grok 1.8T, which is looped and has much improved data, finishes training next week, then moves to RL and releases in about 3 or 4 weeks as Grok 4.9. All signs sugge… / X</li>
<li>Musk Sets Grok 4.8 Launch for Next Week and Grok 4.9 for Later | TokenPost</li>

</ul>
</details>

**Tags**: `#Grok`, `#xAI`, `#Elon Musk`, `#AI model release`, `#reinforcement learning`

---

<a id="item-tech-news-25"></a>
### [MIIT Requires AI for Anti-Fraud Resource Monitoring](https://www.news.cn/legal/20261217/7baf412d04154ddc8a184f8187c209c8/c.html) ⭐️ 5.0/10

On December 17, China&\#x27;s Ministry of Industry and Information Technology held a meeting on front-end governance of telecom network fraud and required accelerated use of artificial intelligence to empower anti-fraud governance. The goal is to achieve intelligent monitoring and disposal of fraud-related resources. Key measures include strengthening phone card in-network control and channel management, cleaning up high-risk network accounts, advancing regulation of apps and cloud services, and increasing law enforcement and accountability efforts.

telegram · zaihuapd · Dec 18, 04:20

**「Background」** The directive addresses telecom network fraud, a persistent challenge in China&\#x27;s information and communications sector. It was announced during a specific meeting focused on front-end governance of such fraud.

**「Impact」** Telecom operators and app developers must integrate AI systems for monitoring and removing fraud-related resources, which may require system upgrades and compliance efforts.

**Tags**: `#AI applications`, `#cybersecurity`, `#anti-fraud systems`, `#China tech policy`, `#telecom regulation`

---

<a id="item-tech-news-26"></a>
### [NVIDIA Proposes Revenue-Sharing Model for Cloud Providers](https://www.bloomberg.com/news/articles/2026-12-17/nvidia-proposes-new-revenue-sharing-terms-to-cloud-providers?srnd=phx-technology) ⭐️ 5.0/10

NVIDIA has begun proposing a new revenue-sharing model to cloud service providers. Under this arrangement, NVIDIA retains ownership of servers in data centers outside the United States and shares revenue with the providers. Cloud providers are to make multi-year commitments to use NVIDIA&\#x27;s Vera Rubin 200 chips, with the revenue split based on the prices charged to customers, typically calculated on an hourly GPU rental basis.

telegram · zaihuapd · Dec 18, 05:00

**「NVIDIA&\#x27;s Cloud Provider Revenue-Sharing Proposal」** NVIDIA has been actively expanding its data center offerings to meet the rising demand for AI infrastructure. In response, the company has begun proposing a new commercial model to cloud service providers. This model involves NVIDIA retaining ownership of data center servers outside the US and sharing revenue with the providers, with commitments from cloud service providers to use the Vera Rubin 200 chips for multiple years.

<details><summary>References</summary>
<ul>
<li><a href="https://finance.yahoo.com/technology/ai/articles/nvidia-proposes-revenue-sharing-terms-184055921.html">Nvidia Proposes New Revenue - Sharing Terms to Cloud Providers</a></li>

</ul>
</details>

**Tags**: `#NVIDIA`, `#cloud computing`, `#revenue sharing`, `#AI hardware`, `#Vera Rubin`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [vLLM Ascend&\#x27;s Async EPLB for MoE Load Balancing](https://vllm.ai/blog/2026-12-18-vllm-ascend-eplb) ⭐️ 8.0/10

rss · vLLM Blog · Dec 18, 00:00

**「Background」** Serving large Mixture-of-Experts models across multiple NPUs with Expert Parallelism faces challenges from skewed token routing, where popular experts saturate some NPUs while others remain idle. Synchronization across ranks means the slowest NPU holds back the entire cluster, increasing Time to First Token and Time Per Output Token.

**「Solution」** vLLM Ascend introduces an async EPLB architecture with three decoupled planes for planning, movement, and inference that run asynchronously with layer-by-layer commits. Its STAIR policy uses covariance-aware risk modeling and hysteresis gates to handle bursty traffic without oscillation, while HIXL one-sided transfers enable native FRACTAL\_NZ weight movement without host copies or format casts. ACL graph optimizations fuse gating with routing lookups for static replay compatibility, and phase-filtered load collection supports colocated deployments, as shown by 7.5% throughput gains and reduced latencies in A5 node benchmarks.

**「Takeaway」** This async EPLB eliminates NPU stalls in skewed MoE workloads through covariance-aware scheduling, one-sided transfers, and graph-safe optimizations, delivering improved throughput and lower latency for production serving.

**Tags**: `#Mixture-of-Experts`, `#Expert Parallelism`, `#vLLM Ascend`, `#load balancing`, `#Ascend NPU`

---

<a id="item-tech-blog-2"></a>
### [The Internet Didn&\#x27;t Get Worse, You Just Got Old](https://seangoedecke.com/the-internet-didnt-get-worse-you-just-got-old/) ⭐️ 4.0/10

rss · Sean Goedecke · Dec 18, 00:00

**「Background」** The pre-2005 internet, centered on forums and IRC channels, appeared vibrant and novel to its teenage users engaged in text-based discussions and inside jokes. As maturity sets in and interest in niche communities wanes, this era seems to have declined, fueling nostalgia for a simpler online world.

**「Solution」** The author&\#x27;s key insight is that the excitement of novelty, free time for subcultures, and obsession with inside jokes are hallmarks of adolescence rather than the internet&\#x27;s condition, as each generation experiences similar thrills on platforms from phpBB forums to Discord and Twitch. Nostalgia dangerously whitewashes the old internet&\#x27;s misogyny, gatekeeping, and contempt culture, where anonymous spaces like 4chan still exist but often feature regressive trends. While modern tools such as small subreddits, Bluesky, and Discord make niche communities more accessible without algorithmic feeds, the author no longer pursues them due to reduced personal interest rather than increased barriers. The teenage experience of first encounters with new ideas and people can be recaptured by cultivating a childlike sense of wonder, independent of technological changes.

**「Takeaway」** Ultimately, the internet has not declined; what has changed is the author&\#x27;s own maturity and diminished enthusiasm for subcultures. The real loss is the irreplaceable first-time experiences of youth, which can be approached with curiosity in any era.

**Tags**: `#Internet Culture`, `#Nostalgia`, `#Online Communities`, `#Web History`, `#Generational Differences`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Chicago Fed President Warns of AI Inflation Threat](https://www.cnbc.com/2026/12/17/ai-inflation-goolsbee-fed.html) ⭐️ 7.0/10

Chicago Federal Reserve President Austan Goolsbee warned that inflationary pressures from artificial intelligence are becoming embedded in the U.S. economy, transitioning into dangerous, persistent overheating inflation from AI data center buildout. The comments follow the Fed&\#x27;s recent rate hike to 4%-4.25% and come ahead of next week&\#x27;s PCE inflation data.

rss · CNBC Finance · Dec 17, 19:40

**「Background」** Chicago Fed President Austan Goolsbee warned that AI data center buildout is transitioning the U.S. inflation picture into overheating, demand-driven inflation that is more persistent than historical patterns from energy and tariffs, eight days after the Federal Reserve raised its benchmark interest rate to 4%-4.25% amid inflation running above its 2% target for nearly six years.

**「AI Inflation Warning May Influence Fed Rate Decisions」** Goolsbee&\#x27;s warning of AI data center buildout driving persistent overheating inflation could lead the Federal Reserve to maintain higher rates, raising borrowing costs for households and businesses while pressuring tech and data center industries.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/17/ai-inflation-goolsbee-fed.html">AI is posing &#x27;dangerous&#x27; inflation threat, Chicago Fed&#x27;s Goolsbee warns</a></li>
<li><a href="https://qz.com/goolsbee-ai-data-center-inflation-fed-121726">Chicago Fed&#x27;s Goolsbee warns AI spending fuels persistent inflation</a></li>
<li><a href="https://theprimary.com/business/2026-10-13/goolsbee-ai-inflation-warning">Austan Goolsbee warns AI demand threatens broader inflation</a></li>
<li>AI is posing &#x27;dangerous&#x27; inflation threat, Chicago Fed&#x27;s Goolsbee warns</li>
<li>Quantifying the AI hit to US inflation | CIBC Private Wealth US</li>
<li>The &quot;AI Blind Spot&quot; Lurking in the Fed&#x27;s Rate-Hike Cycle: Labor Share Hits Record Low as Productivity Revolution Rattles Monetary Policy — BigGo Finance</li>

</ul>
</details>

**Tags**: `#AI inflation threat`, `#Chicago Fed Goolsbee`, `#Fed rate hike expectations`, `#PCE inflation forecast`, `#overheating economy`

---

<a id="item-finance-news-2"></a>
### [JPMorgan Launches AI Platform with 25+ Agents for Wealth Advisors](https://www.cnbc.com/2026/12/17/jpmorgan-wealth-management-ai-agents.html) ⭐️ 6.0/10

JPMorgan is launching an AI platform with over 25 specialized agents to assist its 10,893 wealth management advisors in tasks such as portfolio analysis and client outreach. The platform aims to standardize top-performer behaviors and serves $5.01 trillion in client assets.

rss · CNBC Finance · Dec 17, 14:30

**「Background」** The system builds on a simple chatbot JPMorgan began developing in 2023 and uses an AI coordinator to select agents and models for different tasks.

**「Impact」** The AI tools are expected to boost advisor productivity by handling routine tasks, allowing more time for clients and business growth, and giving JPMorgan a competitive edge in wealth management.

**Tags**: `#JPMorgan`, `#AI agents`, `#Wealth management`, `#Private banking`, `#Artificial intelligence`

---

<a id="item-finance-news-3"></a>
### [Smaller Cybersecurity Companies May Gain Edge Against AI Attacks](https://www.cnbc.com/2026/12/17/ai-cyberattacks-up-and-coming-cybersecurity-firms-may-help-win-fight.html) ⭐️ 5.0/10

Smaller cybersecurity companies are developing solutions to prevent breaches targeting business-critical software, potentially gaining an edge against AI-driven cyberattacks, according to Threat Point Chief Cryptography Officer Zulfikar Ramzan. The First Trust NASDAQ Cybersecurity ETF \(CIBR\) rose 16% over the past month and nearly 52% year-to-date.

rss · CNBC Finance · Dec 17, 13:51

**「Background」** As technology proliferates and more code is written, niche areas such as vulnerabilities in business applications are becoming prominent critical security problems, creating opportunities for smaller cybersecurity companies to develop targeted solutions against artificial intelligence-driven attacks, unlike the infrastructure focus of larger firms like CrowdStrike and Palo Alto Networks.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/17/ai-cyberattacks-up-and-coming-cybersecurity-firms-may-help-win-fight.html">AI cyberattacks: Up-and-coming cybersecurity firms may help win fight</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#AI`, `#cryptography`, `#ETF`, `#industry trends`

---

<a id="item-finance-news-4"></a>
### [Small businesses hedge risks with prediction markets](https://www.cnbc.com/2026/12/17/prediction-market-small-business-hedges-risk-loss.html) ⭐️ 5.0/10

Small businesses are using prediction markets to hedge against weather and operational risks, buying contracts as small as $20 that can pay $2,000 if snowfall is below 2 inches in December.

rss · CNBC Finance · Dec 17, 05:07

**「Prediction Markets for Small Business Hedging」** Small businesses are using prediction markets on Kalshi, a CFTC-regulated Designated Contract Market, to hedge against risks such as weather by purchasing event contracts that pay out if the adverse event occurs.

<details><summary>References</summary>
<ul>
<li><a href="https://kalshi.com/market-integrity/regulation">How are prediction markets regulated? - Kalshi</a></li>
<li><a href="https://kalshi.com/about">About Kalshi - Company History &amp; Founders Profile</a></li>
<li><a href="https://www.britannica.com/money/Kalshi-Inc">Kalshi | Prediction Market Exchange, History, &amp; Regulation ...</a></li>

</ul>
</details>

**Tags**: `#prediction markets`, `#small business hedging`, `#Kalshi`, `#weather risk management`, `#alternative derivatives`

---

<a id="item-finance-news-5"></a>
### [Kuaishou Fined 417 Million Yuan for Ghost Takeout](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=3951529932942218615) ⭐️ 5.0/10

Chinese regulators fined the Kuaishou platform 417 million yuan and ordered a 3-month halt to new food delivery business after failing to qualify 3740 catering shops for ghost takeout.

telegram · zaihuapd · Dec 17, 10:30

**「Background」** Chinese rules require online food platforms to check that restaurants have the licenses needed to sell meals, and “ghost takeout” refers to shops offering delivery without those qualifications.

**Tags**: `#Kuaishou`, `#food safety regulation`, `#regulatory fine`, `#platform economy`, `#ghost takeout`

---
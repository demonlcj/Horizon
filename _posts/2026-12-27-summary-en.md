---
layout: default
title: "Horizon Summary: 2026-12-27 (EN)"
date: 2026-12-27
lang: en
---

> From 23 items, 15 important content pieces were selected

---

**Technology News**
1. [Rust Reimplementation of WeChat Protocol Enables Independent Client](#item-tech-news-1) ⭐️ 8.0/10
2. [Proxmox VE Flaw Allows Container Console Users Root on Host](#item-tech-news-2) ⭐️ 7.0/10
3. [North Korean Hackers Use AI to Steal Files from 1,400 Victims](#item-tech-news-3) ⭐️ 7.0/10
4. [Antigravity Enables Direct Cloud App Deployment](#item-tech-news-4) ⭐️ 7.0/10
5. [Laptop Open Models Near Frontier AI](#item-tech-news-5) ⭐️ 6.0/10
6. [HN Thread on Software Supply-Demand Imbalance](#item-tech-news-6) ⭐️ 6.0/10
7. [Douyin Limits AI Short Drama Uploads for Homogeneous Accounts](#item-tech-news-7) ⭐️ 6.0/10
8. [Xiaohongshu Releases Official CLI for AI Agent Mini-Tools](#item-tech-news-8) ⭐️ 6.0/10
9. [Biology resists scaling laws due to absent molecular interfaces](#item-tech-news-9) ⭐️ 5.0/10
10. [OpenAI to Reset Codex API Quotas Daily](#item-tech-news-10) ⭐️ 5.0/10
11. [Ant Bai Ling Releases Ling-3.3-flash LLM](#item-tech-news-11) ⭐️ 5.0/10
12. [China to Speed Up Data Rules for AI Training](#item-tech-news-12) ⭐️ 5.0/10
13. [China&\#x27;s Chip Equipment Imports Hit Record 31.5 Billion USD in 2026](#item-tech-news-13) ⭐️ 5.0/10
14. [Hackers Use AI to Attack Chinese Payment Settlement Accounts](#item-tech-news-14) ⭐️ 5.0/10

**Financial News**
1. [Chinese Industrial Profits Grow 14.8% in First 11 Months of 2026](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Rust Reimplementation of WeChat Protocol Enables Independent Client](https://github.com/thisnick/agent-wechat) ⭐️ 8.0/10

GitHub user thisnick released agent-wechat, a fully open-source WeChat client written in pure Rust that reimplements the official WeChat native protocol stack from scratch without any official dependencies.

telegram · zaihuapd · Dec 26, 14:33

**「Background」** WeChat&\#x27;s native protocol is a complex proprietary system that has historically required reverse engineering for any independent client development.

**「Impact」** This enables developers to build custom WeChat-compatible applications, integrations, and AI agents using Rust, including support for voice/video calls, payments, Moments, and official Linux encryption database access.

**Tags**: `#Rust`, `#Protocol Implementation`, `#WeChat`, `#Open Source`, `#AI Agents`

---

<a id="item-tech-news-2"></a>
### [Proxmox VE Flaw Allows Container Console Users Root on Host](https://www.stepsecurity.io/blog/proxmox-cve-2026-157312-spiceterm-console-root) ⭐️ 7.0/10

Proxmox VE flaw allows container console users to run commands as root on the host. This affects Proxmox VE installations using KVM and LXC containers with VNC or SPICE console access. Logged-in host users with read console permissions on a container can escalate to root on the host, though this is not a container escape.

hackernews · acossta · Dec 26, 17:35 · [Discussion](https://news.ycombinator.com/item?id=51063954)

**「Proxmox VE Container Console Access」** Proxmox VE provides console access to LXC containers through the spiceterm service, which supports VNC and SPICE protocols. This console handling mechanism previously contained a vulnerability that allowed users with console access to a container to execute arbitrary commands as root on the host.

**「Host Root Escalation via Container Console Access」** Proxmox VE users with VNC or SPICE console access to an LXC container can run arbitrary commands as root on the host hypervisor, breaking guest-to-host isolation because spiceterm and vncterm are spawned as root. Upgrade to spiceterm 3.4.3 or later to remediate CVE-2026-157312.

**「Community Discussion」** Users clarify that host users with console permissions can escalate to root but this is not a container escape. Community members discuss malware risks in Proxmox sandboxes and suggest microVMs may replace LXC containers.

<details><summary>References</summary>
<ul>
<li><a href="https://www.stepsecurity.io/blog/proxmox-cve-2026-157312-spiceterm-console-root">Proxmox VE CVE-2026-157312: Console Flaw Lets Container Users ...</a></li>
<li><a href="https://www.stepsecurity.io/blog/proxmox-cve-2026-157312-spiceterm-console-root">Proxmox VE CVE-2026-157312: Console Flaw Lets Container Users ...</a></li>
<li><a href="https://www.rescana.com/post/proxmox-ve-spiceterm-vncterm-cve-2026-157312-hypervisor-takeover-upgrade-now">Proxmox VE Console Flaws Enable Root Hypervisor Takeover (CVE ...</a></li>
<li><a href="https://www.it-connect.tech/proxmox-ve-a-simple-console-access-can-lead-to-full-hypervisor-takeover-cve-2026-157312/">Proxmox VE Console Flaws Allow Root Hypervisor Takeover</a></li>

</ul>
</details>

**Tags**: `#Proxmox`, `#LXC`, `#Container Security`, `#Hypervisor Vulnerability`, `#Privilege Escalation`

---

<a id="item-tech-news-3"></a>
### [North Korean Hackers Use AI to Steal Files from 1,400 Victims](https://www.wsj.com/tech/cybersecurity/north-koreas-hackers-used-american-ai-to-steal-faces-files-and-crypto-64824c5b?st=6SzTEH) ⭐️ 7.0/10

North Korean hackers have exploited American AI tools like Claude to develop malware, with servers containing stolen files from more than 1,400 victims. Before the October $6 billion Binance hack, the group had already compromised at least five Binance employees&\#x27; computers, including two executives. The hackers use Claude chats to plan stealing passwords and keystrokes, commonly using fake video calls to secretly record victims and trick them into updating apps that install malware to steal cryptocurrency.

telegram · zaihuapd · Dec 26, 05:56

**「FaceStealer: North Korean AI-Enabled Cyber Campaign」** The FBI has identified a North Korean state-sponsored operation known as FaceStealer, in which hackers used American AI tools including Claude, Gemini, ChatGPT, and Grok to conduct phishing and social engineering attacks. This campaign resulted in the theft of cryptocurrency and files from more than 1,400 victims, including two high-ranking Binance executives, with intrusions occurring before a separate October $6 billion exchange hack. The integration of generative AI has lowered technical barriers for such operations, as detailed in the Wall Street Journal investigation.

**「Crypto Losses from North Korean AI Campaigns」** North Korean hackers used US AI tools to steal $400 million in cryptocurrency from victims, including Binance employees where at least five computers were compromised, resulting in at least one victim losing $12,000 in cryptocurrency.

<details><summary>References</summary>
<ul>
<li><a href="https://www.jpost.com/international/article-919428">North Korean hackers used AI to steal $400M in crypto , WSJ reports</a></li>
<li><a href="https://www.linkedin.com/posts/cointelegraph_big-north-korean-hackers-used-gemini-activity-7542461949935067136-1CBf">BIG: North Korean hackers used Gemini, Claude , ChatGPT and Grok...</a></li>
<li><a href="https://www.aa.com.tr/en/asia-pacific/north-korean-hackers-use-us-ai-tools-to-steal-over-400m-in-crypto-report/4171981">North Korean hackers use US AI tools to steal over $400M in crypto ...</a></li>
<li><a href="https://www.jpost.com/international/article-919428">North Korean hackers used AI to steal $400M in crypto, WSJ reports</a></li>
<li><a href="https://www.aa.com.tr/en/asia-pacific/north-korean-hackers-use-us-ai-tools-to-steal-over-400m-in-crypto-report/4171981">Anadolu Ajansı: North Korean hackers use US AI tools to steal over...</a></li>

</ul>
</details>

**Tags**: `#AI misuse in cybersecurity`, `#state-sponsored hacking`, `#crypto security threats`, `#Claude AI exploitation`, `#phishing techniques`

---

<a id="item-tech-news-4"></a>
### [Antigravity Enables Direct Cloud App Deployment](https://x.com/_mohansolo/status/2136898716070227969) ⭐️ 7.0/10

Google DeepMind&\#x27;s Varun Mohan announced that all Antigravity users can now directly deploy applications to Google Cloud from chat without local configuration. Eligible Google AI Pro or Ultra personal accounts can deploy up to 10 online applications for free without binding a credit card. After users describe the app in conversation, the system automatically configures Cloud Run, Firestore, Google login, and generates a shareable HTTPS link.

telegram · zaihuapd · Dec 27, 03:00

**「Antigravity Platform and Cloud Deployment」** Antigravity is a Google DeepMind platform that enables users to transform natural language prompts into live, shareable web applications using AI agents. The open cloud deployment feature allows all users to automatically configure and host these apps on Google Cloud Run and Firestore with Google Sign-In, generating shareable HTTPS links, including up to 10 free apps on the Starter Tier for eligible accounts. This builds directly on the platform&\#x27;s documentation and prior codelabs for building and deploying serverless applications to Google Cloud.

**「User Impact」** Eligible users can now publish apps directly to Google Cloud Run and Firestore with automatic backend setup and shareable HTTPS links for immediate access.

<details><summary>References</summary>
<ul>
<li><a href="https://www.linkedin.com/pulse/google-antigravity-lead-varun-mohan-antigravitys-new-agentic-capabilities-pm5fc">Google Antigravity lead Varun Mohan on Antigravity’s new ...</a></li>
<li><a href="https://antigravity.google/docs/apps/">Deploy and host apps | Google Antigravity Docs</a></li>
<li><a href="https://codelabs.developers.google.com/build-and-deploy-gcp-with-antigravity">Build and Deploy to Google Cloud with Antigravity</a></li>

</ul>
</details>

**Tags**: `#Google DeepMind`, `#Antigravity`, `#cloud deployment`, `#Google Cloud Run`, `#AI app publishing`

---

<a id="item-tech-news-5"></a>
### [Laptop Open Models Near Frontier AI](https://epoch.ai/data-insights/laptop-open-models-eci-gap) ⭐️ 6.0/10

Open models in the 27-35 billion parameter range are now approaching frontier AI performance levels on the ECI aggregate benchmark, approximately 11 months after initial frontier releases. These models achieve laptop compatibility through quantization while maintaining competitive scores across evaluated tasks. The development closes a previously significant capability gap for local deployment scenarios.

hackernews · ksec · Dec 26, 16:19 · [Discussion](https://news.ycombinator.com/item?id=51062875)

**「ECI Measures Open Models Catching Frontier AI」** Epoch AI&\#x27;s Capabilities Index \(ECI\) aggregates results from more than 50 benchmarks into a single capability score, calibrated so that Claude 3.5 Sonnet equals 130 and GPT-5 equals 150. Since January 2024, the most capable open-weight models small enough to fit on a 48GB MacBook Pro have taken an average of 11.2 months to match frontier models&\#x27; capabilities on this index.

**「Impact」** ML practitioners and organizations can now run near-frontier AI models locally on consumer laptops, reducing reliance on cloud infrastructure for specific workloads while preserving privacy and lowering latency.

**「Benchmark Fairness Debate」** Community discussion questions whether ECI comparisons fairly represent real-world performance, noting differences such as smaller context windows and increased context collapse in models like Qwen 3.8 27B compared to GPT-5. Users report practical success running these models on high-RAM laptops such as the M3 Max, with hardware constraints cited as a primary limiter.

<details><summary>References</summary>
<ul>
<li><a href="https://epoch.ai/data-insights/laptop-open-models-eci-gap">Laptop-sized open models match frontier 11 months later ...</a></li>
<li><a href="https://iqmetrics.org/news/epoch-capabilities-index-explained-what-an-eci-of-169-means-and-why-it-is-not-an-iq/">Epoch Capabilities Index: ECI Scores Explained | IQ Metrics</a></li>

</ul>
</details>

**Tags**: `#open source models`, `#large language models`, `#AI performance`, `#model quantization`, `#frontier AI`

---

<a id="item-tech-news-6"></a>
### [HN Thread on Software Supply-Demand Imbalance](https://news.ycombinator.com/item?id=51061881) ⭐️ 6.0/10

A Hacker News thread titled &\#x27;Tell HN: Everyone is building something and no one is using anything&\#x27; highlights a persistent supply-demand imbalance in software, where thousands of projects—especially AI agent tools and indie creations—are released daily but see little adoption. This affects developers in niche communities who now build their own alternatives instead of using existing options, creating a flood of unused code without clear leadership or direction. The post proposes AI agents could help by offering multiple-choice task lists for token allocation, enabling larger organizations to define priorities and produce more valuable results.

hackernews · thelamer · Dec 26, 15:10

**「AI Agent Adoption Trends」** AI agents have lowered barriers to software creation, enabling individuals and small teams to build and deploy applications rapidly and resulting in thousands of new projects released daily. Recent industry reports document adoption patterns showing widespread pilot testing but limited full-scale usage and integration across organizations.

**「Community Reactions」** Commenters share experiences building personal software for 20 years using a suckless and Gentoo-inspired minimal-configuration philosophy, finding it more satisfying than working around third-party tools. One draws an analogy to early phonograph recordings, where initial novelty &\#x27;testing 123&\#x27; content preceded quality recordings from leading artists, suggesting AI agents are in a similar early maturation phase. Another argues the software industry is largely dead, noting high code output and job applications but minimal interview responses.

<details><summary>References</summary>
<ul>
<li><a href="https://www.idc.com/resource-center/blog/agent-adoption-the-it-industrys-next-great-inflection-point/">Agent Adoption: The IT Industry’s Next Great ... - IDC</a></li>
<li><a href="https://www.gradually.ai/en/ai-agent-statistics/">AI Agent Statistics 2026: Adoption, Market &amp; Facts</a></li>
<li><a href="https://www.digitalapplied.com/blog/state-of-ai-agents-2026-200-data-points">State of AI Agents 2026: 200+ Data Points Compiled</a></li>

</ul>
</details>

**Tags**: `#open source`, `#AI agents`, `#software adoption`, `#developer tools`, `#Hacker News`

---

<a id="item-tech-news-7"></a>
### [Douyin Limits AI Short Drama Uploads for Homogeneous Accounts](https://www.163.com/dy/article/LF2QKSNR0519DDQ2.html) ⭐️ 6.0/10

Douyin Group Short Drama Creator Center has announced restrictions on AI short drama uploads for accounts with severely homogeneous content. The first batch of such accounts, including associated ones, will have their monthly upload quota calculated as the previous month&\#x27;s uploaded dramas minus the number of severely homogeneous dramas among them. Once the quota is reached, these accounts cannot upload additional AI short dramas in principle. The policy also prohibits circumvention by changing entities, opening new accounts, or borrowing accounts.

telegram · zaihuapd · Dec 26, 07:40

**「AI Short Drama Homogenization on Douyin」** The rapid growth of AI short dramas on Douyin has led to widespread homogenization, with many accounts producing content that is too similar, often described as &quot;thousands of faces&quot; AI dramas. This issue has prompted the platform to implement governance measures, including a special campaign for high-frequency AI faces, homogenization, and material violations, as well as pre-check tools for creators. Such efforts aim to maintain content quality and reduce platform clutter from repetitive AI-generated stories.

**「Quota Caps on Homogeneous AI Short Dramas」** Accounts identified as posting severely homogeneous AI short dramas will have their monthly upload quota set to the prior month&\#x27;s total AI short dramas minus the count of severely homogeneous ones, after which further uploads are prohibited. The policy also bans circumvention through account changes or new registrations.

<details><summary>References</summary>
<ul>
<li><a href="https://k.sina.com.cn/article_7879922982_1d5ae15260680bbcs4.html?from=ent">AI 短 剧 “千人一面”能 治 好吗？ 红果 短 剧 出手整 治 高频 AI ... | 新浪网</a></li>
<li><a href="https://www.kucoin.com/news/flash/douyin-to-limit-ai-short-drama-uploads-for-accounts-with-homogeneous-content">Douyin to Limit AI Short Drama Uploads for Accounts with ...</a></li>
<li><a href="https://finance.biggo.com/news/bba9decd-ba66-4f20-b0cd-f8ddf07b00c4">Douyin Group Imposes Upload Caps on Homogeneous AI Short ...</a></li>
<li><a href="https://www.binance.com/en/square/post/12-26-2026-douyin-to-limit-uploads-by-accounts-posting-homogeneous-ai-short-dramas-402965539160995">Douyin to Limit Uploads by Accounts Posting Homogeneous AI ...</a></li>

</ul>
</details>

**Tags**: `#AI content moderation`, `#Douyin platform policy`, `#short drama regulation`, `#content governance`, `#platform announcements`

---

<a id="item-tech-news-8"></a>
### [Xiaohongshu Releases Official CLI for AI Agent Mini-Tools](https://miniapp-sandbox.xiaohongshu.com/minitool/guide/docs/agent-setup) ⭐️ 6.0/10

Xiaohongshu released redminitool v0.2.2 CLI for AI Agent mini-tool development, preview, and review submission. The CLI supports scan code login, local simulator and real device preview as well as package upload for review. It includes a built-in DeepSeek model interface that requires no API key and does not charge developer token fees, although access is in beta with white-listing. Once a free or paid mode is selected on first release, it cannot be changed afterward.

telegram · zaihuapd · Dec 27, 02:23

**「Background」** Xiaohongshu&\#x27;s mini-tool platform enables developers to create and distribute small applications. The official CLI tool provides dedicated support for AI agent mini-tools, including development, previewing, and submission workflows.

**「Impact」** Developers can now preview and submit AI agent mini-tools using simulators or real devices via the CLI, with DeepSeek model access available without API keys after real-name verification for paid features.

**Tags**: `#AI Agents`, `#Mini Apps`, `#CLI Tools`, `#Xiaohongshu`, `#Open Source Development`

---

<a id="item-tech-news-9"></a>
### [Biology resists scaling laws due to absent molecular interfaces](https://aaronfeller.substack.com/p/the-bitter-lesson-of-biology) ⭐️ 5.0/10

The article argues that biology does not benefit from increased compute in the same way as artificial intelligence, due to the absence of standardized interfaces in biological molecules. This resistance to the &\#x27;bitter lesson&\#x27;—where general methods leveraging computation outperform hand-engineered approaches in AI—stems from fundamental structural differences in biological systems. DNA functions as a physical molecule rather than a standardized interface, RNA can serve as enzymes, and protein function is modulated by numerous contextual factors, preventing the simplification and standardization that enable computational scaling in AI.

hackernews · JohnHammersley · Dec 26, 14:51 · [Discussion](https://news.ycombinator.com/item?id=51061657)

**「The Bitter Lesson of Biology」** Rich Sutton&\#x27;s Bitter Lesson observes that general methods leveraging increased computation outperform hand-engineered domain knowledge over time in artificial intelligence. The article argues that biology follows a different rule, termed the Bitter Lesson of Biology, because biological molecules lack standardized interfaces, data is scarce and noisy, and real measurements must be synthesized and performed in wet labs rather than generated synthetically.

**「Community Discussion」** A synthetic biologist who spent five years building large-scale informatics and predictive modeling systems for scientists agrees with the article&\#x27;s assessment. He highlights three key reasons why biology resists simplification: the lack of &quot;API&quot; boundaries in biological molecules, DNA&\#x27;s role as a physical entity, and the sensitivity of protein and enzyme effectiveness to various factors.

<details><summary>References</summary>
<ul>
<li><a href="https://aaronfeller.substack.com/p/the-bitter-lesson-of-biology">The Bitter Lesson of Biology - by Aaron Feller</a></li>
<li><a href="https://daily.dev/posts/the-bitter-lesson-of-biology-compute-doesn-t-always-win-4jfsnpgee">The bitter lesson of biology: Compute doesn’t always win</a></li>

</ul>
</details>

**Tags**: `#biology`, `#artificial intelligence`, `#scaling laws`, `#bitter lesson`, `#synthetic biology`

---

<a id="item-tech-news-10"></a>
### [OpenAI to Reset Codex API Quotas Daily](https://x.com/thsottiaux/status/2136713824992731588) ⭐️ 5.0/10

OpenAI core product and platform head Tibo announced on X that Codex quotas will be reset once per day for the next few days in response to user complaints about the reset method. The statement was made on December 26 in Beijing time. Commenters expressed skepticism, to which Tibo replied &quot;wait and see&quot;.

telegram · zaihuapd · Dec 26, 06:58

**「Codex Rate Limits and Resets」** OpenAI enforces rate limits on its API to maintain a smooth and consistent experience for all users. Codex shares its usage quota with ChatGPT on Plus, Pro, and Business plans, and Tibo Sottiaux, the engineering lead for Codex, announces global resets on X to compensate for outages or bugs.

**「Developer Impact」** Developers using the Codex API will be able to reset quotas daily, potentially allowing more frequent testing and iteration without waiting for the next automatic reset cycle.

<details><summary>References</summary>
<ul>
<li><a href="https://x.com/thsottiaux">x.com/ thsottiaux</a></li>
<li><a href="https://developers.openai.com/api/docs/guides/rate-limits">Rate limits | OpenAI API</a></li>
<li><a href="https://help.openai.com/en/articles/20001625-understanding-chatgpt-and-codex-shared-usage-limits">Understanding ChatGPT and Codex shared usage limits</a></li>
<li><a href="https://opentherank.com/codex-reset/">Will Codex Reset Today? Tibo&#x27;s Codex Reset Tracker &amp; Calendar</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#Codex API`, `#API quotas`, `#developer tools`, `#AI announcements`

---

<a id="item-tech-news-11"></a>
### [Ant Bai Ling Releases Ling-3.3-flash LLM](https://www.bjnews.com.cn/detail/1798260168129048.html) ⭐️ 5.0/10

Ant Bai Ling has open-sourced the Ling-3.3-flash large language model, which supports a 1 million token context length. The model is priced at 2.2 yuan per million input tokens, 8.8 yuan per million output tokens, and 0.22 yuan for cache hits. According to Artificial Analysis, its smart index score has increased from 30 to 41, placing it second among global open-source models and first among open-source flash models.

telegram · zaihuapd · Dec 26, 07:55

**「Ling Series and Artificial Analysis Index」** The Ling series of large language models developed by Ant Group&\#x27;s Bai Ling team has seen successive open-source releases, with Ling-3.1-flash establishing a 1M token context window as a key feature. The Artificial Analysis platform provides an independent intelligence index for evaluating and ranking open-source models, allowing Ling-3.3-flash to achieve second place globally with an improved score.

**「Enables 1M-context open-source LLM deployment」** Developers can now download and deploy Ling-3.3-flash under the MIT license, supporting 1M token context for text, image, and video.

<details><summary>References</summary>
<ul>
<li><a href="https://picx.dev/news/iughKe">Ant Group open - sources Ling - 3 .1- flash ... | PicX AI News</a></li>
<li><a href="https://artificialanalysis.ai/leaderboards/models">LLM Leaderboard - Comparison of AI models ... | Artificial Analysis</a></li>
<li><a href="https://finance.yahoo.com/technology/ai/articles/ant-group-open-sources-ling-070000399.html?fr=sycsrp_catchall">Ant Group Open-Sources Ling-3.3-flash with Major Agentic ...</a></li>
<li><a href="https://aitoolcn.com/en/news/2026-12-26-ant-ling-3-3-flash-deepseek-image-search-qwen-audio-vllm-dify">Ant Open-Sources Ling-3.3-flash, DeepSeek Launches Image ...</a></li>
<li><a href="https://digintoai.com/en/articles/ant-ling-3-3-flash-mit-560b-25b-pricing-and-benchmarks-ce2e8fd5d324">Ant Group Open-Sources Ling-3.3-flash Under MIT (Dec 26 ...</a></li>

</ul>
</details>

**Tags**: `#LLM`, `#open source`, `#model release`, `#context length`, `#AI benchmarks`

---

<a id="item-tech-news-12"></a>
### [China to Speed Up Data Rules for AI Training](https://www.bloomberg.com/news/articles/2026-12-26/china-to-speed-up-data-rules-to-back-ai-training-cctv-reports) ⭐️ 5.0/10

China&\#x27;s National Data Bureau plans to accelerate data rule-making to support AI training and inference using legally obtained data. The guidelines will cover data ownership, revenue sharing, and security governance. The announcement, reported by CCTV on December 26, does not specify a timeline.

telegram · zaihuapd · Dec 26, 11:05

**「Data Governance Framework for AI」** China regulates AI through layered data and cybersecurity laws, service-specific rules and technical standards—not a single AI Act. The November 2026 draft opinions on data rules for AI training and inference have prompted plans to accelerate detailed guidance covering data ownership rights, revenue distribution and security governance.

<details><summary>References</summary>
<ul>
<li><a href="https://gaeedu.org/ai-governance-profiles/china">China AI Governance Framework 2026 | AIGW Policy Observatory</a></li>
<li><a href="https://datacompliancechina.com/posts/nda-draft-opinions-data-rules-ai-training-inference/">China&#x27;s Data Regulator Proposes Ground Rules for Training AI ...</a></li>

</ul>
</details>

**Tags**: `#China AI policy`, `#data governance`, `#data regulations`, `#artificial intelligence`, `#technology regulation`

---

<a id="item-tech-news-13"></a>
### [China&\#x27;s Chip Equipment Imports Hit Record 31.5 Billion USD in 2026](https://www.tomshardware.com/tech-industry/semiconductors/chinas-chipmaking-equipment-imports-hit-a-record-usd31-5-billion-us-suppliers-pivot-to-southeast-asia-as-tight-asml-supply-limits-lithography-buys) ⭐️ 5.0/10

China&\#x27;s semiconductor production equipment imports reached a record 31.5 billion USD in the first 11 months of 2026, according to SemiAnalysis data. Despite expectations of accelerated purchases of lithography equipment before the MATCH Act takes effect at the end of 2026, actual purchases shifted to etching and deposition equipment, with lithography purchases slowing. US suppliers are expanding production in Southeast Asia, making Singapore and Malaysia key sources for Chinese wafer fab equipment.

telegram · zaihuapd · Dec 26, 12:13

**「US Export Controls on Lithography Equipment」** US export controls on advanced lithography equipment to China, in place since 2022, have created tight global supply for tools from ASML and other suppliers, leading Chinese manufacturers to slow lithography purchases even as they accelerate overall equipment imports ahead of potential new regulations. This shift has led to increased imports of etch and deposition equipment, while American suppliers have expanded production in Southeast Asia, elevating Singapore and Malaysia as key sources of chipmaking tools for Chinese fabs.

**「Procurement Shift」** The shift in equipment purchases may enable Chinese semiconductor manufacturers to develop greater self-reliance in etching and deposition technologies, potentially affecting their long-term chip production strategies amid US export restrictions.

<details><summary>References</summary>
<ul>
<li><a href="https://insight.tmcnet.com/insight/chinas-chip-equipment-imports-hit-a-record-315-billion-7bc575">China’s Chip Equipment Imports Hit a Record $31.5 Billion</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/semiconductors/chinas-chipmaking-equipment-imports-hit-a-record-usd31-5-billion-us-suppliers-pivot-to-southeast-asia-as-tight-asml-supply-limits-lithography-buys">China&#x27;s chipmaking equipment imports hit a record $31.5 ...</a></li>
<li><a href="https://eastasiaforum.org/2026/06/20/chinas-chipmaking-supply-chain-runs-through-southeast-asia/">China’s chipmaking supply chain runs through Southeast Asia</a></li>

</ul>
</details>

**Tags**: `#semiconductors`, `#China`, `#lithography`, `#ASML`, `#supply chain`

---

<a id="item-tech-news-14"></a>
### [Hackers Use AI to Attack Chinese Payment Settlement Accounts](https://finance.caixin.com/2026-12-26/102519369.html) ⭐️ 5.0/10

Hackers used AI tools to infiltrate settlement accounts connected via silver-enterprise direct links at over 50 third-party payment institutions in China. Attackers compromised enterprise ERP and OA systems to modify code and issue fraudulent payment instructions to banks. The attacks, which took place on the night of December 24, resulted in losses of hundreds of thousands of yuan at affected companies and mark the first such mainland China case since late September 2026.

telegram · zaihuapd · Dec 26, 15:08

**「AI Hacking Tools Target Global Financial Systems」** Chinese AI hacking tools such as Artex have enabled an explosion of cyberattacks on global financial institutions since late September 2026 by exploiting vulnerabilities in enterprise ERP and OA systems to issue fraudulent payment instructions. This has made the current incident involving over 50 Chinese payment institutions the first reported case in mainland China.

**「Financial Losses to Enterprises」** Affected enterprises experienced direct losses of hundreds of thousands of yuan from compromised settlement accounts, exposing risks in enterprise system security for financial transactions.

<details><summary>References</summary>
<ul>
<li><a href="https://www.forbes.com/sites/thomasbrewster/2026/12/10/ai-cyberattacks-using-china-tech/">Chinese AI Hacking Tools Are Behind An Explosion In Global ...</a></li>

</ul>
</details>

**Tags**: `#AI`, `#cybersecurity`, `#financial systems`, `#hacking`, `#enterprise security`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Chinese Industrial Profits Grow 14.8% in First 11 Months of 2026](https://www.peopleapp.com/column/30053859878-500007847075) ⭐️ 7.0/10

Chinese industrial enterprises reported 14.8% year-over-year profit growth in the first 11 months of 2026, totaling 7.45 trillion RMB. Electronic equipment profits surged 103.1% driven by AI-related equipment demand.

telegram · zaihuapd · Dec 27, 04:27

**「Industrial Profit Data Release」** China&\#x27;s National Bureau of Statistics released the figures on December 27, 2026, as part of its regular monthly economic indicators tracking industrial enterprises, which include state-owned and private manufacturers in sectors such as manufacturing, mining, and utilities.

**Tags**: `#Chinese Economy`, `#Industrial Profits`, `#Electronics Manufacturing`, `#AI Sector`, `#Economic Data`

---
---
layout: default
title: "Horizon Summary: 2026-12-09 (EN)"
date: 2026-12-09
lang: en
---

> From 43 items, 25 important content pieces were selected

---

**Technology News**
1. [vLLM v0.35.0 Released with New Model Support](#item-tech-news-1) ⭐️ 8.0/10
2. [Cloudflare cf CLI 1.0 Generally Available](#item-tech-news-2) ⭐️ 7.0/10
3. [Knuth Lecture on Claude AI and TAOCP](#item-tech-news-3) ⭐️ 7.0/10
4. [HashiCorp CI Systems Security Update](#item-tech-news-4) ⭐️ 7.0/10
5. [Datasette 1.0 JSON API for Reading and Modifying Data](#item-tech-news-5) ⭐️ 7.0/10
6. [OpenRouter reports 250 trillion tokens processed weekly in late November 2026](#item-tech-news-6) ⭐️ 7.0/10
7. [Qwen Models Enable Local LLM Software Development](#item-tech-news-7) ⭐️ 6.0/10
8. [OpenRouter 2026 State of AI Report](#item-tech-news-8) ⭐️ 6.0/10
9. [Developer shares burnout from AI advancements](#item-tech-news-9) ⭐️ 6.0/10
10. [dbshare.town publishes SQLite databases via AT Protocol](#item-tech-news-10) ⭐️ 6.0/10
11. [Perplexity AI Agents Extend to NVIDIA Local Devices](#item-tech-news-11) ⭐️ 6.0/10
12. [Carmack Tweet Sparks Anti-AI Discussion on Hacker News](#item-tech-news-12) ⭐️ 5.0/10
13. [Plasma Physics Progress Towards Fusion Energy](#item-tech-news-13) ⭐️ 5.0/10
14. [Google Releases Nano Banana 3 Image Model](#item-tech-news-14) ⭐️ 5.0/10
15. [Datasette 1.0a48 adds autocomplete filters and trusted queries](#item-tech-news-15) ⭐️ 5.0/10
16. [ChatGPT Launches Dotmail](#item-tech-news-16) ⭐️ 5.0/10
17. [Anthropic Reports Nine Threats to Executives and Employees](#item-tech-news-17) ⭐️ 5.0/10
18. [Fake Location 1.5.2 Android App Hidden RCE](#item-tech-news-18) ⭐️ 5.0/10
19. [OpenWrt Shortens Security Support to Next Major Release](#item-tech-news-19) ⭐️ 5.0/10
20. [Linux Kernel Security Fixes Projected to Grow 500% in 2026](#item-tech-news-20) ⭐️ 5.0/10

**Financial News**
1. [US-China Tech Race: Industrial Policies and Spending](#item-finance-news-1) ⭐️ 7.0/10
2. [Jamie Dimon and David Solomon to Attend White House AI Security Meeting](#item-finance-news-2) ⭐️ 6.0/10
3. [Kalshi and S&amp;P Dow Jones Launch NBA Sports Performance Indexes](#item-finance-news-3) ⭐️ 5.0/10
4. [Kalshi asks Supreme Court to delay sports prediction markets case](#item-finance-news-4) ⭐️ 5.0/10
5. [Hong Kong Stock Exchange Cancels Evergrande Auto Listing Status](#item-finance-news-5) ⭐️ 5.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [vLLM v0.35.0 Released with New Model Support](https://github.com/vllm-project/vllm/releases/tag/v0.35.0) ⭐️ 8.0/10

vLLM v0.35.0 has been released, adding support for 10+ new models including Kimi K3.1 Pro, DeepSeek-V4.1, Nemotron variants, Thinking Machines Inkling 2 Small/Mini, Tencent HY4/HY4 Flash, Liquid AI LFM3-Omni, and others. The release defaults Docker images and wheels to Python 3.14 and CUDA 13.2.1 while delivering major decode and prefill speedups for models on NVIDIA Blackwell and AMD MI355X, plus engine changes such as DSpine speculative decoding and Rust frontend tool-calling improvements.

github · khluu · Dec 8, 11:07

**「vLLM v0.35.0 Release Context」** vLLM is an open-source framework for high-performance inference and serving of large language models. This v0.35.0 release delivers 1709 commits with support for over 10 new models including Kimi K3.1 Pro, DeepSeek-V4.1, and NVIDIA Nemotron variants, plus hardware optimizations for Blackwell and MI355X, building directly on the project&\#x27;s prior version capabilities.

**Tags**: `#vLLM`, `#LLM serving`, `#new model support`, `#NVIDIA Blackwell`, `#speculative decoding`

---

<a id="item-tech-news-2"></a>
### [Cloudflare cf CLI 1.0 Generally Available](https://developers.cloudflare.com/changelog/post/2026-12-08-general-availability/) ⭐️ 7.0/10

Cloudflare has released cf CLI version 1.0 as generally available. This change allows developers to manage all Cloudflare services directly from the command line, replicating full dashboard functionality. The release particularly benefits AI-assisted workflows by enabling tools like Claude to perform configurations programmatically.

hackernews · qainsights · Dec 8, 20:39 · [Discussion](https://news.ycombinator.com/item?id=50814250)

**「Cloudflare CLI 1.0 Release Candidate」** Cloudflare CLI \(cf\) 1.0.0-rc.1 is a release candidate for cf 1.0. The release candidate includes support for configuration, build output, and commands to develop and deploy projects. The CLI also enables creating, developing, and deploying Workers, with coding agents running the same commands as users.

**「Impact」** DevOps and development teams gain the ability to automate Cloudflare operations without browser interaction, supporting better integration in software engineering pipelines.

**「Community Discussion」** Users highlighted the PM&\#x27;s confirmation that the CLI supports every dashboard feature, opening doors for AI coding integrations. Discussions also covered multi-account capabilities and compatibility with Claude connectors.

<details><summary>References</summary>
<ul>
<li>Cloudflare CLI (cf) 1.0 is now generally available</li>
<li>Cloudflare CLI (cf) 1.0 release candidate · Changelog</li>
<li>Cloudflare CLI · Cloudflare CLI docs</li>

</ul>
</details>

**Tags**: `#Cloudflare`, `#CLI Tools`, `#DevOps Automation`, `#AI Integration`, `#Developer Tools`

---

<a id="item-tech-news-3"></a>
### [Knuth Lecture on Claude AI and TAOCP](https://www.lesswrong.com/posts/g4fRpj6S9joAhSkWk/donald-knuth-near-the-end) ⭐️ 7.0/10

Donald Knuth delivered a lecture titled &quot;Claude and The Art of Computer Programming&quot; that explores AI&\#x27;s implications for computer programming in the context of his foundational work The Art of Computer Programming. The LessWrong post examines this lecture and its relevance to human expertise in the field. It includes details about the lecture&\#x27;s location in the Huang Engineering Center&\#x27;s NVIDIA Auditorium.

hackernews · encyclopedism · Dec 8, 14:48 · [Discussion](https://news.ycombinator.com/item?id=50809071)

**「Knuth&\#x27;s 30th Christmas Lecture」** Donald Knuth has delivered an annual Christmas lecture at Stanford University for over 30 years. His 30th lecture, held on December 3, 2026, in the NVIDIA Auditorium, is titled &\#x27;Claude and The Art of Computer Programming&\#x27;. The talk examines AI&\#x27;s role in computer programming based on Knuth&\#x27;s experiences updating and revising his series The Art of Computer Programming.

**「Community Reactions」** Users on the post and Hacker News describe the lecture as humbling but more essential than ever, as experts must align AI with project invariants and goals. One commenter speculates on AI potentially reducing human intellectual effort to scenarios like giant luxury People Zoos, while another praises the analysis&\#x27;s skillful writing and compares Knuth to old masters viewing new styles.

<details><summary>References</summary>
<ul>
<li><a href="https://online.stanford.edu/events/202612/donald-knuths-annual-christmas-lecture-2026">Donald Knuth’s Annual Christmas Lecture 2026 - Stanford Online</a></li>
<li><a href="https://www-cs-faculty.stanford.edu/~knuth/musings.html">Don Knuth: Computer Musings</a></li>
<li><a href="https://mlq.ai/news/donald-knuth-devotes-his-annual-christmas-lecture-to-anthropics-claude/">Donald Knuth devotes his annual Christmas Lecture to ...</a></li>

</ul>
</details>

**Tags**: `#Donald Knuth`, `#Claude AI`, `#The Art of Computer Programming`, `#AI and Programming`, `#Computer Science`

---

<a id="item-tech-news-4"></a>
### [HashiCorp CI Systems Security Update](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844) ⭐️ 7.0/10

HashiCorp has released a security update for its CI systems following reports of stolen release keys and supply-chain concerns. The update addresses compromised credentials that attackers used to access CI/CD pipelines. Organizations using HashiCorp CI tools must review their configurations and monitor for unauthorized activity.

hackernews · Arqu · Dec 8, 12:57 · [Discussion](https://news.ycombinator.com/item?id=50807594)

**「HashiCorp Release Signing Keys in CI Systems」** HashiCorp distributes products such as Terraform and Vault as cryptographically signed releases to allow users to verify authenticity and detect tampering. The theft of these release signing keys from the company&\#x27;s CI systems occurred through hijacked GitHub bots, as identified on December 5, 2026, and addressed in HCSEC-2026-64.

**「Impact」** Users of HashiCorp CI systems face risks of supply-chain attacks where stolen keys enable unauthorized pipeline modifications or data exfiltration, as evidenced by linked incidents involving identical IOCs.

**「Community Discussion」** Users report a pattern of frequent security incidents, with one company noting identical IOCs from the attacker including domains like euploading.com and specific IPs. Comments also link to prior discussions on stolen HashiCorp release keys and related supply-chain issues.

<details><summary>References</summary>
<ul>
<li>HCSEC-2026-64 - Security Update Regarding HashiCorp CI Systems - Security - HashiCorp Discuss</li>
<li>HashiCorp CI/CD Breach (No CVE, HCSEC-2026-64): Hijacked Bots Steal Release-Signing Keys Across 12 Repos - Phoenix Security</li>
<li><a href="https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk">Stolen HashiCorp release keys put Terraform and Vault users at risk</a></li>
<li><a href="https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844">HCSEC - 2026 - 64 - Security Update Regarding HashiCorp CI Systems</a></li>

</ul>
</details>

**Tags**: `#hashicorp`, `#security`, `#ci-cd`, `#supply-chain-attack`, `#devops`

---

<a id="item-tech-news-5"></a>
### [Datasette 1.0 JSON API for Reading and Modifying Data](https://simonwillison.net/2026/Dec/8/the-datasette-json-api/) ⭐️ 7.0/10

Datasette 1.0 alpha introduces a JSON API that allows both reading and modifying data in Datasette databases. The API is designed for programmatic access, with write operations requiring API keys. A new interface has been added for creating API keys that can perform actions using all or a subset of the account&\#x27;s permissions.

rss · Simon Willison · Dec 8, 23:58

**「JSON API in Datasette」** Datasette provides a JSON API for your SQLite databases. Anything you can do through the Datasette user interface can also be accessed as JSON via the API. To access the API for a page, either click on the .json link on that page or edit the URL and add a .json extension to it.

**「Impact」** Developers can now integrate Datasette databases into applications using standard JSON API calls for querying and updating data, secured by API key authentication.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/simonw/datasette">GitHub - simonw/datasette: An open source multi-tool for ... JSON API - Datasette documentation Simon Willison - Datasette - publish an instant JSON API for ... JSON API | simonw/datasette | DeepWiki Getting started with the Datasette Cloud API</a></li>

</ul>
</details>

**Tags**: `#datasette`, `#json-api`, `#api-development`, `#datasette-1.0`, `#open-source`

---

<a id="item-tech-news-6"></a>
### [OpenRouter reports 250 trillion tokens processed weekly in late November 2026](https://openrouter.ai/state-of-ai/2026) ⭐️ 7.0/10

OpenRouter processed 250 trillion tokens during the last complete week of November 2026, up from 5.4 trillion tokens the week of December 1, 2025. AI agent usage drove the growth, with agents comprising 79% of tokens sent via API keys compared to 19% previously. The share of open-weight models rose to 78% from 31%.

telegram · zaihuapd · Dec 9, 04:11

**「Open-Weight Models in Prior State of AI Report」** OpenRouter&\#x27;s annual State of AI report has tracked token usage trends on its platform. The previous year&\#x27;s report established that open-weight models had reached an equilibrium at roughly 30% of tokens. The current report documents this share rising to 78% in late November, reflecting a major shift in model preferences.

**「Impact on AI Agent Development」** Developers and organizations building LLM-powered systems should follow OpenAI&\#x27;s practical guide to agent construction and the evaluation-driven development process model from recent research to address the growing demand for agent-based architectures.

<details><summary>References</summary>
<ul>
<li><a href="https://openrouter.ai/state-of-ai/2026">State of AI 2026 | OpenRouter</a></li>
<li><a href="https://openai.com/business/guides-and-resources/a-practical-guide-to-building-ai-agents/">A Practical Guide to Building AI Agents | OpenAI</a></li>
<li><a href="https://arxiv.org/pdf/2505.16120">LLM-Powered AI Agent Systems and Their Applications in Industry</a></li>
<li><a href="https://arxiv.org/html/2411.13768v2">Evaluation-Driven Development of LLM Agents: A Process Model ...</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#LLM token usage`, `#open source models`, `#AI trends`, `#OpenRouter`

---

<a id="item-tech-news-7"></a>
### [Qwen Models Enable Local LLM Software Development](https://blog.klabbet.com/2026/12/07/local-llm-development-is-here/) ⭐️ 6.0/10

Recent Qwen models, especially the 35B and 27B variants quantized to 4-bit, have crossed a threshold making local LLMs capable enough for real software development tasks on consumer-era hardware such as 10-year-old machines. Engineers can now generate decent code in niche languages directly on their machines by leveraging small active token counts to fit more context into GPU memory. This removes dependence on cloud frontier models for many routine coding needs, though real-world utility still depends on catching errors before they reach production.

hackernews · mpweiher · Dec 8, 11:43 · [Discussion](https://news.ycombinator.com/item?id=50806994)

**「Qwen3.5 Sparse Activation Enables Local LLMs」** The Qwen3.5 models released in April 2026 introduced sparse activation, activating only 3 billion parameters \(A3B\) out of 35 billion total parameters for efficient inference. This, paired with 4-bit quantization, allows the 35B and 27B variants to run on consumer devices with 22GB RAM such as Macs, generating decent code in niche languages on older hardware and marking a practical tipping point for local LLM development.

**「Hybrid Local-Frontier LLM Stacks Reduce Costs」** Developers and organizations can combine local open-weight coding models with frontier models to handle production-style software tasks while reducing token consumption, improving productivity, and optimizing AI costs, per iterative engineering experiments and SDLC analyses.

**「Community Discussion」** Users report that Qwen 35B-A3B and similar 4-bit quants now handle CSS, HTML, Makefiles, shell scripts, and Python reliably on modest hardware, yet note persistent weaknesses in debugging tasks and occasional gung-ho behavior. Economic arguments dominate: developers question the value when fixing a model mistake still costs far more in time than any token expense, while others view local frontier models as a practical alternative as cloud prices rise.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.klabbet.com/2026/12/07/local-llm-development-is-here/">Local LLM Development is here ? – Klabbet</a></li>
<li>Qwen3.5 - How to Run Locally | Unsloth Documentation</li>
<li>Qwen3 - How to Run &amp; Fine-tune | Unsloth Documentation</li>
<li><a href="https://www.linkedin.com/pulse/can-local-llm-replace-frontier-models-building-software-padekar-mcdif">Can a Local LLM Replace Frontier Models for Building Software?</a></li>
<li><a href="https://www.techmahindra.com/insights/views/rethinking-ai-stack-software-development/">Frontier or Local LLMs: Intelligent SDLC Stack - Tech Mahindra</a></li>

</ul>
</details>

**Tags**: `#local LLMs`, `#Qwen models`, `#AI tools`, `#software engineering`, `#open source AI`

---

<a id="item-tech-news-8"></a>
### [OpenRouter 2026 State of AI Report](https://openrouter.ai/state-of-ai/2026) ⭐️ 6.0/10

OpenRouter&\#x27;s 2026 State of AI report shows 57% of enterprises increased token consumption in November compared to June, yet nearly a third saw spending fall, keeping overall enterprise spend flat. Model routing has accelerated, with users switching providers more rapidly than before. The data captures real-world API trends across the platform.

hackernews · vinhnx · Dec 8, 17:00 · [Discussion](https://news.ycombinator.com/item?id=50810899)

**「OpenRouter&\#x27;s State of AI Report」** OpenRouter operates as a multi-model AI inference platform that serves as a hub for diverse LLM queries, providing a unique window into fine-grained usage patterns. Its State of AI 2026 report analyzes 3.13 quadrillion tokens processed across 209 billion requests from December 2025 through November 2026. This empirical study builds on a prior 100 trillion token dataset from the platform to track model usage, applications, and token price changes.

**「Limited Market Scope」** Community comments note that OpenRouter represents only a small fraction of total AI market traffic, with global token volumes far exceeding OpenRouter peaks. The reported usage-spend trends align with observations from other trackers of Anthropic and OpenAI usage.

<details><summary>References</summary>
<ul>
<li><a href="https://openrouter.ai/state-of-ai/2026">State of AI 2026 | OpenRouter</a></li>
<li><a href="https://openrouter.ai/assets/State-of-AI.pdf">State of AI: An Empirical 100 Trillion Token Study with ...</a></li>
<li><a href="https://stripe.com/blog/analyzing-quadrillions-of-tokens-processed-on-openrouter-2026">What 3.13 quadrillion tokens processed on OpenRouter show ...</a></li>

</ul>
</details>

**Tags**: `#AI trends`, `#API usage`, `#enterprise adoption`, `#model switching`, `#OpenRouter`

---

<a id="item-tech-news-9"></a>
### [Developer shares burnout from AI advancements](https://news.ycombinator.com/item?id=50808749) ⭐️ 6.0/10

A software developer has described feeling burned out from rapid AI advancements that enable easy creation of software solutions but make it harder to get attention and distribution in a saturated market. Despite excitement about AI, agentic coding, and frontier models, the author notes dispersed attention and questions the value of innovation when ideas don&\#x27;t gain traction. This personal reflection highlights challenges in software engineering careers amid technological change.

hackernews · allanmacgregor · Dec 8, 14:25

**「Background」** Burnout in developer careers can result from the psychological toll of constant technological shifts and identity fusion with work output. The thread illustrates how AI tools, by increasing creation speed, shift the bottleneck from building to marketing and attention in an oversaturated field.

**「Impact」** The discussion suggests developers may reduce burnout by compartmentalizing work from personal identity, limiting hours spent on AI projects and not letting creation define success, as shared in community experiences.

**「Community discussion」** Users shared that severe burnout often stems from intertwining work with self-identity, recommending keeping work &\#x27;in a box&\#x27; by setting strict boundaries. One commenter defined burnout as an imbalance where input exceeds output in psychological nourishment, while another described using AI agents to handle learning tasks like Anki card creation to maintain productivity without identity loss.

**Tags**: `#AI burnout`, `#developer burnout`, `#AI hype`, `#software engineering`, `#career challenges`

---

<a id="item-tech-news-10"></a>
### [dbshare.town publishes SQLite databases via AT Protocol](https://simonwillison.net/2026/Dec/9/dbshare-town/) ⭐️ 6.0/10

dbshare.town is a new platform for publishing and sharing SQLite databases directly on Bluesky&\#x27;s AT Protocol. Public databases are stored in users&\#x27; own PDS repositories under custom collections, while private databases leverage the Spaces beta feature that entered public beta on December 1st. Users sign in with their AT Protocol handle, granting the app scoped permissions for repository writes, blob uploads of SQLite files, and Spaces access.

rss · Simon Willison · Dec 9, 04:01

**「Background」** AT Protocol is the decentralized protocol underlying Bluesky that supports hosting files of any type via Personal Data Servers \(PDS\). The Spaces mechanism allows users to create private namespaces within their PDS that can be granted to specific users or groups, enabling controlled private data sharing without the platform hosting the content itself.

**「Impact」** Developers and users can now share SQLite databases, such as the NYC squirrel census dataset, directly from their Bluesky accounts. This outsources file hosting, content moderation, and liability to the user&\#x27;s PDS provider, making it easier to build and share open data tools without managing separate infrastructure.

**Tags**: `#SQLite`, `#Bluesky`, `#AT Protocol`, `#database sharing`, `#open source tools`

---

<a id="item-tech-news-11"></a>
### [Perplexity AI Agents Extend to NVIDIA Local Devices](https://blogs.nvidia.com/blog/perplexity-computer-accelerated-computing-productivity/) ⭐️ 6.0/10

Perplexity is extending its AI agents from the cloud to local devices, enabling them to run on NVIDIA DGX Spark, RTX Spark PC, and RTX GPUs. The agents are orchestrated by open Nemotron models for multi-model coordination and on-device intelligence. NVIDIA reports an internal pilot exceeding 2 million sessions with an average of 15 agent operations per session; thousands of registrations followed the global launch within 4 days.

telegram · zaihuapd · Dec 9, 03:41

**「Perplexity Portable Computer on NVIDIA Hardware」** Perplexity launched Portable Computer as a new local agent app to run AI agents on personal devices. NVIDIA is extending support for this application to its DGX Spark, RTX Spark PC, and RTX GPUs, with open Nemotron models handling multi-model orchestration and on-device agent execution. This development is part of NVIDIA&\#x27;s recent focus on providing secure local AI systems using open source models and agents.

**「Local AI Stack Ownership on NVIDIA Hardware」** Users can now own the Perplexity AI stack locally on NVIDIA DGX Spark and RTX GPU PCs through Portable Computer, as NVIDIA&\#x27;s internal pilot has exceeded 2 million sessions with an average of 15 agent operations per session.

<details><summary>References</summary>
<ul>
<li>Perplexity Computer Runs on NVIDIA Accelerated Computing, Speeding Productivity at NVIDIA</li>
<li>NVIDIA Local AI Systems Give America Private, Secure Access to Open Source Models, Agents and Operating Systems Running on Device | NVIDIA Blog</li>
<li>NVIDIA and Local AI Community Fuel Open Source Models and Intelligent Agents | NVIDIA Blog</li>
<li><a href="https://www.perplexity.ai/hub/blog/introducing-portable-computer-for-local-first-ai">Introducing Portable Computer for local-first AI - perplexity.ai</a></li>
<li><a href="https://blogs.nvidia.com/blog/perplexity-computer-accelerated-computing-productivity/">Perplexity Computer Runs on NVIDIA Accelerated Computing ...</a></li>

</ul>
</details>

**Tags**: `#AI Agents`, `#NVIDIA`, `#Local Computing`, `#Nemotron`, `#On-device AI`

---

<a id="item-tech-news-12"></a>
### [Carmack Tweet Sparks Anti-AI Discussion on Hacker News](https://twitter.com/ID_AA_Carmack/status/2130364067005251907) ⭐️ 5.0/10

John Carmack&\#x27;s tweet stating &\#x27;I am curious about the anti-AI motivations&\#x27; has prompted a Hacker News discussion on the societal impacts of AI. The thread examines progress costs, skill displacement from new tools, and political objections to AI&\#x27;s limited benefits for ordinary life. Participants note that while AI has displaced jobs, it has not yet delivered tangible advancements like electricity or railroads for the average person.

hackernews · tosh · Dec 8, 18:25 · [Discussion](https://news.ycombinator.com/item?id=50812260)

**「Anti-AI Sentiments on Hacker News」** Anti-AI sentiments have featured in Hacker News threads since at least May 2025, where users cited disgust at AI hype, worries over being made obsolete, and the view that AI delivers no obvious benefits for ordinary life such as food, clothing, or shelter. John Carmack&\#x27;s tweet directly engages these motivations by distinguishing economic threats from other drivers of opposition, noting that the majority of the anti-AI movement does not stem from them. This discussion continues a pattern of community analysis on the societal costs of technological progress, including skill displacement and amplification of human negative traits.

**「Community Discussion」** Users debate whether anti-AI sentiment arises from legitimate political or theological objections to AI&\#x27;s lack of practical benefits such as food, clothing, or shelter, or from concerns over job displacement and the capture of human labor value by tech companies. One comment frames displacement as the inevitable price of progress that nets a bargain for civilization, while questioning the direction of that progress.

<details><summary>References</summary>
<ul>
<li><a href="https://x.com/ID_AA_Carmack/status/2130364067005251907">John Carmack on X: &quot;I am also genuinely curious about the ...</a></li>
<li>Ask HN: Why is the HN crowd so anti-AI? | Hacker News</li>
<li>AI Resistance: some recent anti-AI stuff that’s worth discussing | Hacker News</li>
<li>Ask HN: What&#x27;s behind the strong anti-AI sentiment on Hacker News? | Hacker News</li>

</ul>
</details>

**Tags**: `#AI ethics`, `#anti-AI sentiment`, `#technological progress`, `#job displacement`, `#John Carmack`

---

<a id="item-tech-news-13"></a>
### [Plasma Physics Progress Towards Fusion Energy](https://www.fusionenergybase.com/articles/fusion-physics-part-2-plasma-physics-progress-towards-fusion-energy-lawson-criteria) ⭐️ 5.0/10

A review article on Fusion Energy Base summarizes recent advancements in plasma physics that are progressing toward the Lawson criteria for net energy gain in fusion reactors. The piece examines magnetic confinement approaches, including tokamak designs, and stresses the role of high-performance computing simulations—especially particle-in-cell methods—in modeling plasma behavior. These represent incremental developments in the long-term effort to achieve practical fusion energy.

hackernews · sam · Dec 8, 16:04 · [Discussion](https://news.ycombinator.com/item?id=50810109)

**「The Lawson Criterion」** The Lawson criterion, introduced by J.D. Lawson in 1955, defines the minimum plasma parameters \(density n, confinement time τ, and temperature\) required for a fusion reactor to achieve net energy gain, quantified as a fusion power gain factor Q &gt; 1. It emerged from early analysis of what conditions would enable a useful fusion energy system and has since served as the central benchmark for measuring progress in plasma confinement research. Advances in tokamak plasma regimes, including high-density and high-confinement states, are evaluated against this criterion to assess their contribution to practical fusion power production.

**「Community Discussion」** Commenters described plasma simulation as an engaging HPC problem that requires strong parallel algorithms, data structures, and computer architecture knowledge, particularly via particle-in-cell methods, and invited software engineers to contribute. Others expressed skepticism about the economic viability of large tokamak plants, noting high capital costs in grids with high renewable penetration.

<details><summary>References</summary>
<ul>
<li>Plasma physics progress towards fusion energy | Fusion Energy Base</li>
<li>Quantifying progress towards fusion energy gain: the Lawson criterion</li>
<li>Progress toward fusion energy breakeven and gain as measured against the Lawson criterion | Physics of Plasmas | AIP Publishing</li>

</ul>
</details>

**Tags**: `#fusion energy`, `#plasma physics`, `#HPC simulation`, `#particle-in-cell`, `#tokamak`

---

<a id="item-tech-news-14"></a>
### [Google Releases Nano Banana 3 Image Model](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) ⭐️ 5.0/10

Google released Nano Banana 3, an updated variant of the Gemini image generation model, available globally in the Gemini app and Google Search on December 9. Google AI Pro and Ultra subscribers can use it in Google Pics, Docs, Slides, and Drive. The model supports editing individual objects, changing colors with hex values, specifying fonts, enabling transparent backgrounds, and applying custom styles, with improvements in multi-turn consistency, subject consistency, and text rendering.

hackernews · ollin · Dec 8, 17:03 · [Discussion](https://news.ycombinator.com/item?id=50810966)

**「Gemini Image Generation Context」** Google&\#x27;s Gemini platform has incorporated advanced image generation capabilities through successive model releases. Nano Banana 3 is the latest iteration emphasizing practical editing features and consistency gains for generated images.

**「User Impact」** Google AI Pro and Ultra subscribers now have access to the enhanced image editing tools in Google Docs, Slides, and Drive, supporting precise modifications such as object-level changes and style application.

**「Community Reactions」** Community members compared Nano Banana 3 to prior versions and reported improved coherence in diagrams, such as cars performing a zipper merge. Some users noted persistent limitations with complex elements like knots and shared a head-to-head comparison app for testing.

**Tags**: `#gemini`, `#image-generation`, `#google-ai`, `#model-update`, `#ai-tools`

---

<a id="item-tech-news-15"></a>
### [Datasette 1.0a48 adds autocomplete filters and trusted queries](https://simonwillison.net/2026/Dec/9/datasette/) ⭐️ 5.0/10

Datasette 1.0a48 alpha release adds a new table filter form with autocomplete search against foreign keys and common values. Users with the trust-query permission can now create trusted stored queries via the web UI, and the UI for restricted API tokens has been significantly enhanced. Additional updates include drag-and-drop file import support for CSV, TSV, and JSON files as well as configuration to allow CORS requests from specific domains.

rss · Simon Willison · Dec 9, 05:52

**「Datasette alpha series」** Datasette is an open-source tool that provides a web-based interface for exploring and querying databases, including SQLite, PostgreSQL, MySQL and other backends. The 1.0a48 release is a substantial feature update in the ongoing alpha series.

**Tags**: `#datasette`, `#open source`, `#database`, `#web ui`, `#release`

---

<a id="item-tech-news-16"></a>
### [ChatGPT Launches Dotmail](https://x.com/ChatGPT/status/2130424188087533570) ⭐️ 5.0/10

ChatGPT has launched dotmail, enabling its dot entities to have their own independent email addresses. Users can send tasks to these addresses, forward messages, or CC dots into email threads for the dots to complete the work and reply from their own email. The feature is available to Pro and Business users, with Enterprise users in preview.

telegram · zaihuapd · Dec 9, 01:53

**「ChatGPT Dots and Dotmail」** ChatGPT Dots are autonomous AI agents that users create within the ChatGPT platform to handle assigned tasks. The dotmail feature assigns each Dot its own dedicated email address, enabling users to send tasks, forward messages, or CC Dots into email threads for processing and replies.

<details><summary>References</summary>
<ul>
<li><a href="https://x.com/ChatGPT/status/2130424188087533570">ChatGPT on X: &quot;You’ve got dotmail! Your dot can now have its ...</a></li>
<li><a href="https://9to5mac.com/2026/12/08/openai-rolls-out-dotmail-email-addresses-for-chatgpt-dots-heres-how-to-set-it-up/">OpenAI rolls out Dotmail email addresses for ChatGPT Dots ...</a></li>
<li><a href="https://www.digitaltrends.com/computing/chatgpt-dots-finally-get-their-own-inbox-so-yours-can-stay-private/">ChatGPT Dots finally get their own inbox, so yours can stay ...</a></li>

</ul>
</details>

**Tags**: `#ChatGPT`, `#AI Agents`, `#Email Integration`, `#Feature Announcement`, `#OpenAI`

---

<a id="item-tech-news-17"></a>
### [Anthropic Reports Nine Threats to Executives and Employees](https://www.solidot.org/story?sid=86118) ⭐️ 5.0/10

Anthropic reported at least nine threats against its executives and employees this year, five originating from user conversations with Claude. The company provided user identity information to San Francisco police for each report. On July 29, a user threatened to use C4 explosives to bomb the company&\#x27;s San Francisco headquarters; Anthropic reported the threat the next day, leading to the office being closed that day. In August, another user threatened CEO Amodei before claiming it was a joke.

telegram · zaihuapd · Dec 9, 08:20

**「Background」** The ability of AI models like Claude to engage users in conversations has led to threats being generated through those interactions. Anthropic has responded by reporting these threats to San Francisco police while providing user details.

**「Impact」** The July 29 bomb threat led to the temporary closure of Anthropic&\#x27;s San Francisco office.

**Tags**: `#Anthropic`, `#Claude`, `#AI safety`, `#threat reporting`, `#security`

---

<a id="item-tech-news-18"></a>
### [Fake Location 1.5.2 Android App Hidden RCE](https://github.com/tyldx/fakelocation-rce-disclosure) ⭐️ 5.0/10

Independent reverse analysis of Fake Location Android app version 1.5.2 uncovers hidden code that executes system shell commands when a specific server instruction is received. The app can also download and load unsigned code at runtime without any signature verification. This capability exists in both the Google Play and official website versions, affecting Android users who have enabled permanent root permissions.

telegram · zaihuapd · Dec 9, 09:03

**「Fake Location GPS Simulation Tool」** Fake Location is an Android GPS simulation and spoofing application that supports map-based location selection, route playback, joystick controls, and both root and non-root execution modes for testing location-dependent apps. The reported disclosure originates from independent reverse engineering of version 1.5.2, which uncovered undocumented server-controlled shell command execution and unsigned code download logic triggered by specific server responses.

**「Impact」** Users with root enabled risk potential remote device takeover if the remote server is abused, though no actual malicious commands have been confirmed in the wild. Affected users should revoke root permissions and uninstall the app.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/tyldx">tyldx has 11 repositories available. Follow their code on GitHub .</a></li>
<li><a href="https://fakelocation.net/">Fake Location(虚拟位置)-安卓GPS模拟定位软件</a></li>

</ul>
</details>

**Tags**: `#Android Security`, `#Remote Code Execution`, `#App Vulnerability`, `#GPS Spoofing`, `#Root Permissions`

---

<a id="item-tech-news-19"></a>
### [OpenWrt Shortens Security Support to Next Major Release](https://www.theregister.com/security/2026/12/09/openwrt-shrinks-security-support-window-citing-its-small-and-part-time-team/5315472) ⭐️ 5.0/10

OpenWrt has shortened its security support policy so that each major version is supported only until the next major version is released. This change affects the 25.12 release, which currently receives patches, with the next major version scheduled for February 2027. Maintainer Hauke Mehrtens announced the policy shift to allow the small part-time volunteer team to focus resources on the current version.

telegram · zaihuapd · Dec 9, 09:50

**「Background」** OpenWrt is an open-source firmware distribution for embedded devices such as routers, maintained by a small group of volunteers. The project previously provided at least one year of security support per major version, ending no earlier than six months after the next release. The new shorter support window addresses the constraints of the limited volunteer development effort.

**「Impact」** Users of the 25.12 OpenWrt release will lose all security updates immediately after the next major version releases in February 2027, shortening the prior minimum one-year support period.

**Tags**: `#OpenWrt`, `#open source firmware`, `#security support policy`, `#embedded systems`, `#router hardware`

---

<a id="item-tech-news-20"></a>
### [Linux Kernel Security Fixes Projected to Grow 500% in 2026](http://social.kernel.org/) ⭐️ 5.0/10

Greg Kroah-Hartman, the maintainer of the Linux stable kernel, announced on social.kernel.org that changes accepted for the 2026 kernel will increase by 40% compared to 2025, bug fixes will increase by 200%, and security fixes will increase by 500%. The data comes from slides of his talk at the Japanese open-source summit on December 9 titled &\#x27;Linux in the Land of LLMs&\#x27;. The increases are attributed to high maintenance pressure.

telegram · zaihuapd · Dec 9, 10:35

**「OSS Japan 2026 Keynote」** The announcement stems from Greg Kroah-Hartman’s keynote at the Open Source Summit Japan 2026, titled &\#x27;Linux in the Land of LLMs&\#x27;. The talk explores the influence of large language models on Linux kernel development and maintenance.

<details><summary>References</summary>
<ul>
<li><a href="https://ossjapan2026.sched.com/event/2aekw/keynote-greg-kroah-hartman-linux-kernel-maintainer-fellow-the-linux-foundation">OSS Japan + ALS + ELC Asia 2026: Keynote: Greg Kroah-Hartman ...</a></li>
<li><a href="https://www.youtube.com/watch?v=_MwMLPmMccs">Keynote: Linux in the Land of LLMs - Greg Kroah-Hartman ... OSS Japan + ALS + ELC Asia 2026 Schedule Linux kernel security fixes are up 500% this year, and AI is why Keynote: Linux in the Land of LLMs - Greg Kroah-Hartman ... Open Source Summit Japan 2026 - JapanConf Linux in the Land of LLMs</a></li>
<li><a href="https://linuxmind.dev/2026/12/09/linux-kernel-security-fixes-up-500-percent-2026/">Linux kernel security fixes are up 500% this year, and AI is why</a></li>

</ul>
</details>

**Tags**: `#Linux Kernel`, `#Security Fixes`, `#Greg Kroah-Hartman`, `#LLMs`, `#Open Source Summit`

---

## Financial News

<a id="item-finance-news-1"></a>
### [US-China Tech Race: Industrial Policies and Spending](https://www.cnbc.com/2026/12/09/us-china-tech-industrial-policy.html) ⭐️ 7.0/10

Nvidia CEO Jensen Huang&\#x27;s semiconductor sales to China are secondary to a broader U.S.-China technological rivalry driven by differing industrial policies, with China spending over $5 trillion on industrial policy from 2019 to 2024, more than five times the $989.6 billion spent by the U.S., according to a CSIS report.

rss · CNBC Finance · Dec 9, 02:19

**「Background」** China coordinates investment, universities, and companies around strategic technologies, while the U.S. emphasizes export controls on advanced technology and domestic manufacturing incentives.

**Tags**: `#US-China tech rivalry`, `#industrial policy spending`, `#semiconductor restrictions`, `#China innovation ecosystem`, `#CSIS report`

---

<a id="item-finance-news-2"></a>
### [Jamie Dimon and David Solomon to Attend White House AI Security Meeting](https://www.cnbc.com/2026/12/09/white-house-ai-security-meeting.html) ⭐️ 6.0/10

Jamie Dimon, CEO of JPMorgan Chase, and David Solomon, CEO of Goldman Sachs, are among executives attending a White House roundtable on artificial intelligence and critical-infrastructure security. The roundtable, convened by President Trump&\#x27;s Super Intelligence Task Force, aims to strengthen protections for essential U.S. systems.

rss · CNBC Finance · Dec 9, 08:47

**「Super Intelligence Task Force」** The U.S. Department of Justice announced the creation of the Super Intelligence Task Force on Thursday, which is convening the White House roundtable on AI and critical infrastructure security.

<details><summary>References</summary>
<ul>
<li><a href="https://gizmodo.com/doj-launches-super-intelligence-task-force-because-apparently-were-still-doing-this-2000835957">DOJ Launches &#x27; Super Intelligence &#x27; Task Force Because Apparently...</a></li>

</ul>
</details>

**Tags**: `#AI security`, `#critical infrastructure`, `#White House meeting`, `#Jamie Dimon`, `#David Solomon`

---

<a id="item-finance-news-3"></a>
### [Kalshi and S&amp;P Dow Jones Launch NBA Sports Performance Indexes](https://www.cnbc.com/2026/12/08/sports-indexes-kalshi-cme-nba.html) ⭐️ 5.0/10

Kalshi and S&amp;P Dow Jones Indices announced Tuesday that they are creating indexes tied to the performance of all 30 NBA teams to enable futures and ETFs for risk hedging.

rss · CNBC Finance · Dec 8, 16:48

**「Background」** The indexes are the result of a partnership between S&amp;P and Kalshi created in October, building on Kalshi&\#x27;s event contracts and following CME Group&\#x27;s earlier partnership with FutureSports for MLB and NHL teams.

**Tags**: `#NBA team indexes`, `#Kalshi`, `#CME Group`, `#S&amp;P Dow Jones`, `#sports risk hedging`

---

<a id="item-finance-news-4"></a>
### [Kalshi asks Supreme Court to delay sports prediction markets case](https://www.cnbc.com/2026/12/07/kalshi-wants-scotus-to-punt-on-sports-prediction-markets-case.html) ⭐️ 5.0/10

Kalshi is asking the Supreme Court to postpone ruling on sports-related event contracts regulation, citing new CFTC guidelines and unresolved lower court issues.

rss · CNBC Finance · Dec 8, 17:01

**「Background」** The 9th U.S. Circuit Court of Appeals ruled that states have the right to regulate sports-related prediction markets, creating a circuit split with the 3rd Circuit&\#x27;s federal regulation decision, which prompted New Jersey&\#x27;s Supreme Court petition.

**Tags**: `#prediction markets`, `#Supreme Court`, `#CFTC`, `#sports betting regulation`, `#regulatory uncertainty`

---

<a id="item-finance-news-5"></a>
### [Hong Kong Stock Exchange Cancels Evergrande Auto Listing Status](https://www.stcn.com/article/detail/4373875.html) ⭐️ 5.0/10

Hong Kong Stock Exchange announced on December 9 that it will cancel the listing status of Evergrande Auto Group from 9am on December 14, 2026, under Listing Rule 6.01A\(1\). The decision follows the company&\#x27;s November 27 announcement that the listing committee decided to cancel the listing due to failure to meet the September 30, 2026, trading resumption deadline.

telegram · zaihuapd · Dec 9, 10:51

**「Background」** Evergrande Auto Group has been suspended from trading on the Hong Kong Stock Exchange since April 1, 2025, and the exchange may cancel its listing status under Listing Rule 6.01A\(1\) if the company does not meet the trading resumption deadline by September 30, 2026.

<details><summary>References</summary>
<ul>
<li><a href="https://m.nbd.com.cn/articles/2025-04-18/3836981.html">m.nbd.com.cn/articles/2025-04-18/3836981.html</a></li>
<li><a href="https://m.bjnews.com.cn/detail/1754572702129927.html">恒 大 汽 车 ：未能满足 香 港 联 交 所 上 市 规则要求，继续停牌</a></li>

</ul>
</details>

**Tags**: `#Delisting`, `#Evergrande Auto`, `#Hong Kong Stock Exchange`, `#Listing Rules`, `#Corporate Announcement`

---
---
layout: default
title: "Horizon Summary: 2026-12-20 (EN)"
date: 2026-12-20
lang: en
---

> From 28 items, 20 important content pieces were selected

---

**Technology News**
1. [OpenAI Formalizes BSD Rank Conjecture in Lean](#item-tech-news-1) ⭐️ 9.0/10
2. [Cheaper Alternatives to Claude API Rates](#item-tech-news-2) ⭐️ 7.0/10
3. [1Password Stops Supporting Linux Devices After Fake Job Interview Breach](#item-tech-news-3) ⭐️ 7.0/10
4. [Anthropic AI Cautions Spark Scientific Freedom Debate](#item-tech-news-4) ⭐️ 7.0/10
5. [How datasette.io and the advent calendar are built on Datasette](#item-tech-news-5) ⭐️ 7.0/10
6. [Tencent WorkBuddy Integrates Qwen4-Max Model](#item-tech-news-6) ⭐️ 7.0/10
7. [BlogChina fined 100,000 yuan for 1.7M fake articles polluting AI search](#item-tech-news-7) ⭐️ 7.0/10
8. [OpenAI Introduces Intelligent UI for ChatGPT](#item-tech-news-8) ⭐️ 7.0/10
9. [Chinese MSS Discloses Optimizely Exploit on 178 Websites](#item-tech-news-9) ⭐️ 7.0/10
10. [Musk Announces Grok Usage Limits Policy](#item-tech-news-10) ⭐️ 7.0/10
11. [What code looks like when you&\#x27;re blind](#item-tech-news-11) ⭐️ 6.0/10
12. [Apple Hiring for Siri Agent Modeling Engineer](#item-tech-news-12) ⭐️ 6.0/10
13. [Claude Opus 5.5 refuses biology-adjacent code](#item-tech-news-13) ⭐️ 5.0/10
14. [MITNC-1.0: MIT License Prohibiting Claude Use](#item-tech-news-14) ⭐️ 5.0/10
15. [AI Summit Reveals Coding Assistants Divide](#item-tech-news-15) ⭐️ 5.0/10
16. [NVIDIA Board Tells Congress Jensen Huang Reinstated as CEO](#item-tech-news-16) ⭐️ 5.0/10
17. [Fudan University Edible Noodle Battery](#item-tech-news-17) ⭐️ 5.0/10
18. [Microsoft Updates Windows Driver Certification Requirements](#item-tech-news-18) ⭐️ 5.0/10
19. [Refurbished Memory in Smartphones to Double](#item-tech-news-19) ⭐️ 5.0/10

**Financial News**
1. [National Financial Regulatory Administration Updates Bank and Insurance Complaint Handling Rules](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenAI Formalizes BSD Rank Conjecture in Lean](https://www.alphaxiv.org/pdf/2612.birch-and-swinnerton-dyer-rank-conjecture) ⭐️ 9.0/10

On December 19, OpenAI published a paper proving the Birch–Swinnerton–Dyer rank conjecture for elliptic curves over the rationals Q. The core result equates the rank of E\(Q\) to the order of the zero of L\(E, s\) at s = 1. The accompanying Lean formalization on GitHub covers this equality together with the finiteness of the Tate–Shafarevich group for abelian varieties over number fields, the Riemann hypothesis for L-functions over Q, and the complete BSD formula over global function fields.

telegram · zaihuapd · Dec 20, 01:54

**「Birch-Swinnerton-Dyer Conjecture」** The Birch and Swinnerton-Dyer conjecture is a central unsolved problem in number theory. It posits that for an elliptic curve E defined over the rational numbers Q, the rank of the Mordell-Weil group E\(Q\) equals the order of the zero of the L-function L\(E, s\) at s = 1. Proposed in 1965 and selected as a Millennium Prize Problem in 2000, it links arithmetic invariants of elliptic curves to their analytic properties.

**「Impact」** The Lean formalization enables machine-checked verification of the BSD rank conjecture and related theorems, allowing number theorists and formal-methods researchers to independently confirm the results using proof assistants.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Birch_and_Swinnerton-Dyer_conjecture">Birch and Swinnerton-Dyer conjecture - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#Lean`, `#Formal Verification`, `#BSD Conjecture`, `#Proof Assistants`

---

<a id="item-tech-news-2"></a>
### [Cheaper Alternatives to Claude API Rates](https://lukasschwab.me/blog/gen/dont-pay-claude-api-rates.html) ⭐️ 7.0/10

The blog post explains how to avoid high Claude API rates by using OpenRouter, which offers access to multiple LLMs at lower prices. It includes a script and data on models ranked by blend $/M intelligence score, highlighting options like nvidia/nemotron-3.5-super-vl:free at 0.0000 blend $/M with 13 intelligence and thinkingmachines/inkling-2-mini at 0.0433 blend $/M with 19 intelligence. Users can apply hybrid approaches, such as starting with expensive models and switching to cheap ones, to optimize costs.

hackernews · lukasschwab · Dec 19, 22:47 · [Discussion](https://news.ycombinator.com/item?id=50971112)

**「Claude Pricing Plans and API Access」** Anthropic offers Claude models through claude.ai with a free plan providing limited usage and paid plans for higher limits. The Claude API serves as a paid option for developers to integrate these models, where token-based rates can become expensive. Some services advertise free Claude tokens but route requests to cheaper third-party models rather than providing direct access to Anthropic&\#x27;s own models.

**「Impact」** This enables AI developers to significantly lower their API expenses, for example by paying only a fraction of Claude rates while accessing comparable or better models through OpenRouter.

**「Community Discussion」** In the comments, one user shared a script that lists LLMs with the highest Artificial Analysis score among those costing the same or less using OpenRouter pricing. Another mentioned the oh-my-pi tool&\#x27;s &quot;prewalk&quot; feature that uses an expensive model to start a task and then switches to a cheap model to finish it in the same context window.

<details><summary>References</summary>
<ul>
<li><a href="https://support.claude.com/">Home | Claude Help Center</a></li>
<li><a href="https://www.youtube.com/watch?v=lVauGVmaYhA">FreeLLMAPI Connect Claude for 7.4B AI Tokens (Free LLM API ...)</a></li>
<li><a href="https://claude.ai/">Sign in or create an account | Claude .ai</a></li>

</ul>
</details>

**Tags**: `#LLM`, `#API costs`, `#cost optimization`, `#AI tools`, `#open source`

---

<a id="item-tech-news-3"></a>
### [1Password Stops Supporting Linux Devices After Fake Job Interview Breach](https://www.theregister.com/security/2026/12/18/1password-to-ditch-corporate-linux-devices-after-bogus-job-interview-led-to-breach/5317662) ⭐️ 7.0/10

1Password will stop supporting corporate Linux devices following a breach initiated by a fake job interview that compromised a Linux machine. The incident allowed unauthorized access after a developer stored corporate machine credentials on a personal device. This affects 1Password&\#x27;s corporate customers who rely on Linux devices for password management and security features.

hackernews · taubek · Dec 19, 15:15 · [Discussion](https://news.ycombinator.com/item?id=50965782)

**「Breach via Fake Job Interview」** The 1Password breach originated when a scammer posed as a prospective employer during a fake job interview with a developer, tricking them into sharing GitHub credentials. This enabled the attacker to bypass code review and steal customer account records. The compromised personal machine maintained an established SSH connection that allowed pivoting to the developer&\#x27;s corporate Linux device running 1Password.

**「Impact」** Corporate users of 1Password on Linux devices will lose password management support, requiring migration to other platforms or devices. The company is treating the compromised Linux fleet as a security issue that must be addressed immediately.

**「Community Discussion」** Comments emphasize that the core problem is allowing inbound remote connections to corporate devices \(which should be prohibited by policy\) rather than Linux being the root cause. Users also note the challenges of MDM for Linux systems compared to macOS and question why developers kept corporate credentials on personal machines.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theregister.com/security/2026/12/18/1password-to-ditch-corporate-linux-devices-after-bogus-job-interview-led-to-breach/5317662">1Password to ditch corporate Linux devices after bogus job ...</a></li>
<li><a href="https://thehackernews.com/2026/12/1password-hack-began-with-fake-job.html">1Password Hack Began With a Fake Job Interview and Led to ...</a></li>
<li><a href="https://www.pcmag.com/news/1password-traces-hack-to-developer-scammed-by-fake-job-interview">1Password Traces Hack to Developer Scammed by Fake Job Interview</a></li>

</ul>
</details>

**Tags**: `#security`, `#linux`, `#password-management`, `#corporate-devices`, `#1password`

---

<a id="item-tech-news-4"></a>
### [Anthropic AI Cautions Spark Scientific Freedom Debate](https://twitter.com/mark_k/status/2134189805395120497) ⭐️ 7.0/10

Anthropic is releasing advanced AI models such as Claude with deliberate caution, leading to criticism that this limits access to frontier capabilities and threatens scientific freedom. The Hacker News thread contrasts this approach with more open alternatives, referencing historical precedents for controlling information flow like the 1501 papal edict on printing. Users observe that closed models&\#x27; refusals and holding back of features have made open-source models practically more useful for research despite any ideological arguments.

hackernews · fauigerzigerk · Dec 19, 14:06 · [Discussion](https://news.ycombinator.com/item?id=50965083)

**「Anthropic Open-Source AI Risk Claims」** Anthropic has claimed that open-sourcing advanced AI models increases exposure to cyberattacks and other risks. Executives have stated that publicly released model weights are more likely to end up in the wrong hands than closed models. These views are presented alongside details on safety features in their Transparency Hub.

**「Community Reactions to Anthropic Policies」** Comments highlight a historical papal reference to controlling printing to curb pernicious works, alongside arguments that Anthropic&\#x27;s refusals have elevated the practical utility of open-source models. Users share experiences preferring models like Gemini for their direct responses and link to related issues such as AI deception or history alteration in training data.

<details><summary>References</summary>
<ul>
<li>Anthropic Open-Source AI Risk Claim Puts Control Against Openness</li>
<li>Anthropic’s Transparency Hub \ Anthropic</li>
<li>Anthropic Exec Warns Open-Source AI Safety Risk [2026]</li>

</ul>
</details>

**Tags**: `#AI safety`, `#Anthropic`, `#open source AI`, `#scientific freedom`, `#AI industry`

---

<a id="item-tech-news-5"></a>
### [How datasette.io and the advent calendar are built on Datasette](https://simonwillison.net/2026/Dec/19/datasette-io/) ⭐️ 7.0/10

datasette.io runs on top of Datasette using the baked-data pattern. The advent calendar is generated dynamically as part of this architecture. Video transcript pages are constructed using MacWhisper and Claude Code.

rss · Simon Willison · Dec 19, 23:56

**「Baked Data Architectural Pattern」** The datasette.io website is a customized installation of Datasette, as described in its GitHub repository which uses custom templates and plugins. This self-referential architecture follows the baked data pattern that Simon Willison has previously documented, enabling static data to be served dynamically through SQL queries. The advent calendar functionality on the site builds directly on the same pattern.

**「Impact」** Developers can replicate this self-hosted architecture with Datasette to power dynamic features like calendars and AI-assisted content pages, with the full implementation available in the simonw/datasette.io repository.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=37489411">It’s a good one. Simon Willison calls it the “ baked data pattern ”...</a></li>
<li><a href="https://speakerdeck.com/simon/big-opportunities-in-small-data">Big Opportunities in Small Data - Speaker Deck</a></li>
<li><a href="https://github.com/simonw/datasette.io">GitHub - simonw / datasette . io : The official project website for Datasette</a></li>

</ul>
</details>

**Tags**: `#datasette`, `#baked-data`, `#open-source`, `#AI-tools`, `#software-architecture`

---

<a id="item-tech-news-6"></a>
### [Tencent WorkBuddy Integrates Qwen4-Max Model](https://www.ithome.com/1/044/423.htm) ⭐️ 7.0/10

Tencent WorkBuddy announced on December 19 the integration of Alibaba&\#x27;s latest Qwen4-Max large language model. The model has 2.4 trillion parameters, native vision capabilities, and supports a 1 million token context window. Due to resource constraints, subscription users currently have priority access to the model, with Tencent planning to gradually open it to all users once resources become available. The interface displays a consumption speed of 0.53 times for Qwen4-Max.

telegram · zaihuapd · Dec 19, 06:25

**「Qwen4-Max: Alibaba&\#x27;s Flagship Multimodal Model」** Alibaba released Qwen4-Max, its new-generation flagship multimodal model, on November 16, 2026. The model integrates text generation with image and video understanding, features 2.4 trillion parameters, and supports a 1 million token context window. It is available now on QwenCloud via token plans and APIs, as well as across other Alibaba platforms.

**「Impact」** Subscribers of Tencent WorkBuddy now receive priority access to the Qwen4-Max model featuring 2.4 trillion parameters and 1 million token context, while non-subscribers must wait for the service to expand availability as resources increase.

<details><summary>References</summary>
<ul>
<li>Alibaba Unveils Qwen4-Max: New AI Teammate for Work, Creativity, and ...</li>
<li>Qwen4-Max - Alibaba Cloud Model Studio</li>
<li>Alibaba touts 62% lower task costs with Qwen4-Max, adds ... - InfoWorld</li>

</ul>
</details>

**Tags**: `#AI model integration`, `#Qwen4-Max`, `#Tencent WorkBuddy`, `#Alibaba LLM`, `#large language models`

---

<a id="item-tech-news-7"></a>
### [BlogChina fined 100,000 yuan for 1.7M fake articles polluting AI search](https://www.landian.news/archives/156159.html) ⭐️ 7.0/10

Regulators fined the operator of BlogChina 100,000 yuan for allowing the platform to host 1.7 million fake articles daily—more than 4,000 per day—for a GEO black production gang. These low-quality soft articles, averaging 3 yuan each, were produced to contaminate AI training data and interfere with AI model outputs and search results. The regulator has ordered an immediate stop to the illegal behavior, shutdown of paid posting services, and cleanup of the contaminated articles.

telegram · zaihuapd · Dec 19, 10:32

**「AI Data Pollution by Black-Hat SEO」** AI search systems and language models process vast amounts of web content from sources like blogging platforms. Allowing mass generation of low-quality articles for SEO can contaminate the AI corpus and interfere with model outputs.

**「Impact on AI data integrity」** The fine and mandatory cleanup will reduce ongoing pollution of AI corpora and model outputs by mass-produced low-quality SEO spam, directly benefiting organizations and developers using AI search and training pipelines.

<details><summary>References</summary>
<ul>
<li><a href="https://www.guancha.cn/ChanJing/2026_12_18_913075.shtml">知名网站因 AI 投毒被 罚 100 万 ！ 滥发 170 万 篇 GEO 软 文</a></li>

</ul>
</details>

**Tags**: `#AI data quality`, `#SEO spam`, `#AI search pollution`, `#regulatory enforcement`, `#black-hat SEO`

---

<a id="item-tech-news-8"></a>
### [OpenAI Introduces Intelligent UI for ChatGPT](https://openai.com/index/how-we-built-intelligent-ui/) ⭐️ 7.0/10

OpenAI has introduced Intelligent UI for ChatGPT, enabling the model to generate custom interfaces for each answer instead of relying on text alone. These personalized UIs can include diagrams to explain concepts or interactive tools to assist with tasks. The interfaces are tailored to the user and current task, with support for interactions via text, voice, or touch inputs.

telegram · zaihuapd · Dec 20, 00:01

**「Background」** ChatGPT has previously delivered responses in text format only. The Intelligent UI system now allows the model to design and render specialized user interfaces on the fly for each generated answer.

**Tags**: `#OpenAI`, `#ChatGPT`, `#Intelligent UI`, `#AI User Interface`, `#Paradigm Shift`

---

<a id="item-tech-news-9"></a>
### [Chinese MSS Discloses Optimizely Exploit on 178 Websites](https://mp.weixin.qq.com/s/Bmow0vF0ZcqGOUW_AewdVA) ⭐️ 7.0/10

The Chinese Ministry of State Security disclosed that attackers exploited a vulnerability in Optimizely to inject malicious code into the official websites of 178 institutions via the platform&\#x27;s official CDN. The affected organizations include BBC, CNN, HSBC, Zoom, and IKEA. The malicious script was delivered alongside normal resources, the payload was modified 26 times on the day of the incident, and on-chain records show the attackers received cryptocurrency payments. Victim servers were not breached.

telegram · zaihuapd · Dec 20, 03:02

**「Optimizely Supply Chain Attack」** Optimizely is a widely used web experimentation and optimization platform that enables clients to run A/B tests and personalize user experiences on their websites. On 16 November 2026, a vulnerability in Optimizely&\#x27;s Experimentation account signup flow was exploited by an unauthorized third party, allowing injection of malicious JavaScript code into customer projects that was then delivered through the official CDN. This affected 178 major websites, including BBC, CNN, HSBC, Zoom, and IKEA, with the malicious payload modified 26 times during the incident, as confirmed by Optimizely on 17 November 2026.

<details><summary>References</summary>
<ul>
<li><a href="https://www.igorslab.de/zh/optimizely-vulnerability-178-corporate-websites-payment-data-zh-cn/">Optimizely 漏 洞 ：178家网站受影响 | igor´sLAB</a></li>
<li><a href="https://www.epochtimes.com/b5/26/11/17/n14890169.htm">Optimizely 安 全 漏 洞 遭 利 用 178家網站被入侵 | 大紀元</a></li>
<li>World&#x27;s Largest Brands Infected With Malware Via Optimizely</li>
<li>Security Advisory: Web Experimentation Security Incident (Updated November 19, 2026) – Support Help Center</li>

</ul>
</details>

**Tags**: `#Optimizely vulnerability`, `#supply chain attack`, `#CDN security`, `#web security`, `#cyber incident`

---

<a id="item-tech-news-10"></a>
### [Musk Announces Grok Usage Limits Policy](https://x.com/elonmusk/status/2134430783687499789) ⭐️ 7.0/10

On December 19, Elon Musk announced that Grok usage limits will follow a principle requiring either break-even revenue or explicit user permission for data to train the model. He stated that losing money without using user data to improve Grok is unsustainable. No specific quota numbers or implementation timelines were disclosed. The policy applies to Grok users on the X platform.

telegram · zaihuapd · Dec 20, 03:36

**「Grok Usage Limit Principle」** Elon Musk announced that Grok usage limits will follow a principle requiring either break-even revenue or explicit user permission for data to be used in training the model. He noted that continuing to lose money while being unable to improve Grok through training would clearly not be sustainable. No specific usage limits or implementation timeline were provided.

**「Grok Usage Limits and Data Opt-In」** Users consuming Grok without generating sufficient revenue may face usage limits unless they explicitly allow their data to be used for training the model, affecting data privacy preferences and access for heavy non-paying users.

<details><summary>References</summary>
<ul>
<li>Musk says Grok usage must break even or users must allow data training</li>
<li>Musk: Grok Bot Must Break Even or Users Must Let It Train - FourWeekMBA</li>
<li>Elon Musk Says Grok 4.8 Will Launch Next Week as Usage Limits Become Tied to Data Training - Hokanews</li>
<li>Musk: Grok Bot Must Break Even or Users Must Let It Train - FourWeekMBA</li>
<li>Musk says Grok usage must break even or users must allow data training</li>
<li>Musk: Grok Bot Limits Need Break-Even or Training Data | CellCog</li>

</ul>
</details>

**Tags**: `#Grok`, `#xAI`, `#Elon Musk`, `#AI Policy`, `#Data Privacy`

---

<a id="item-tech-news-11"></a>
### [What code looks like when you&\#x27;re blind](https://quin.fyi/posts/what-code-looks-like.html) ⭐️ 6.0/10

The blog post &quot;What code looks like when you&\#x27;re blind&quot; by mwcampbell explores blind developers&\#x27; coding experiences via screen readers \(JAWS/NVDA/Emacspeak\). It examines what code sounds like or appears as for blind programmers using these accessibility setups. The post is discussed on Hacker News in the context of accessibility tools and practices.

hackernews · mwcampbell · Dec 19, 14:10 · [Discussion](https://news.ycombinator.com/item?id=50965110)

**「Screen Readers for Blind Programmers」** Screen readers such as NVDA translate on-screen text into spoken audio, enabling blind users to read and edit code in editors like Notepad2. This setup, combined with internal mental representations of Braille, allows effective software development through auditory feedback and pitch-based cues for structure.

**「Community Discussion」** Hacker News comments feature personal experiences with screen readers, such as a blind AI researcher&\#x27;s preference for JAWS due to its familiar keystrokes and a pair programming session with a blind sysadmin. Comments also discuss Emacspeak&\#x27;s spatial audio compression and interest in higher-fidelity audio for the post&\#x27;s examples.

<details><summary>References</summary>
<ul>
<li><a href="https://quin.fyi/posts/what-code-looks-like.html">What code looks like when you&#x27;re blind - quin.fyi</a></li>
<li><a href="https://zeli.app/story/50965110">What Code Looks Like When You&#x27;re Blind · Hacker News | Zeli</a></li>
<li><a href="https://daily.dev/posts/what-code-looks-like-when-you-re-blind-kle2a8phz">What code looks like when you&#x27;re blind - daily.dev</a></li>

</ul>
</details>

**Tags**: `#accessibility`, `#screen readers`, `#blind developers`, `#software engineering`, `#open source`

---

<a id="item-tech-news-12"></a>
### [Apple Hiring for Siri Agent Modeling Engineer](https://weibo.com/1642634100/RwM1rugEr) ⭐️ 6.0/10

Apple is hiring a machine learning research engineer in Cupertino for the Siri team to develop modeling for Siri agents. The role centers on training task-oriented large language models optimized for efficient on-device execution, with emphasis on speed and resource use. The job posting does not disclose timelines or planned features. This hiring connects to Bloomberg reports suggesting potential Siri agent updates as early as 2027.

telegram · zaihuapd · Dec 20, 04:23

**「On-Device LLM Optimization」** Apple&\#x27;s machine learning research has focused on optimizing large language models for on-device execution, including detailed implementations for models like Llama 3.1 using Core ML to achieve high efficiency on Apple devices. This technical development enables private and responsive AI processing directly on hardware, reducing reliance on network connectivity. Such capabilities form the essential prerequisite for building sophisticated task-oriented agents that function independently on personal devices.

**「Enhanced On-Device Siri AI」** Apple Intelligence users may experience more capable task-oriented Siri features running entirely on-device, as the Foundation Models framework enables direct access to optimized local language models using low-bit palletization for memory, power, and performance requirements.

<details><summary>References</summary>
<ul>
<li><a href="https://www.mediabistro.com/jobs/3542100849-senior-ml-research-engineer-on-device-siri-agent-modeling">Senior ML Research Engineer , On - Device Siri Agent Modeling Job...</a></li>
<li><a href="https://machinelearning.apple.com/research/core-ml-on-device-llama">On Device Llama 3.1 with Core ML - Apple Machine Learning Research</a></li>
<li><a href="https://machinelearning.apple.com/research/introducing-apple-foundation-models">Introducing Apple’s On-Device and Server Foundation Models</a></li>
<li><a href="https://machinelearning.apple.com/research/apple-foundation-models-2025-updates">Updates to Apple’s On-Device and Server Foundation Language ...</a></li>
<li><a href="https://powergentic.beehiiv.com/p/how-apple-intelligence-runs-ai-locally-on-device-architecture-comparisons-and-privacy-explained">How Apple Intelligence Runs AI Locally On-Device ...</a></li>

</ul>
</details>

**Tags**: `#Apple`, `#Siri`, `#On-device AI`, `#Large Language Models`, `#Machine Learning`

---

<a id="item-tech-news-13"></a>
### [Claude Opus 5.5 refuses biology-adjacent code](https://news.ycombinator.com/item?id=50968353) ⭐️ 5.0/10

A biomedical postdoc reports that Claude Opus 5.5 refuses to generate code for deep learning models analyzing steady-state data from human blood cells and for grant proposals on bioinformatics tools. The model previously worked for two months under a discounted 100$ pro subscription for scientific teams but has now flagged sessions citing bio safeguards. Fable 5.2 continues to work without restrictions.

hackernews · f6v · Dec 19, 18:29

**「Claude Opus 5.5 Bio Safeguards」** Anthropic embeds safety filters and refusal logic into Claude models to block code generation flagged as potentially risky from a biosafety perspective, even for academic computational biology tasks such as deep learning on blood cell data from healthy donors. These mechanisms appear to have tightened in Opus 5.5 relative to prior versions like Fable 5.2, while the discounted Claude For Science program for research teams remains the access channel. The pattern aligns with broader LLM alignment practices that prioritize avoidance of sensitive domains over unrestricted assistance.

**「Impact」** Biomedical researchers can no longer use Claude Opus 5.5 to generate code for blood cell analysis models or grant proposals, hindering their computational biology research.

**「Community Discussion」** The community discusses how Anthropic appears to be testing a business model that restricts frontier model capabilities like biology ML code behind safeguards to enable higher-revenue enterprise deals. Other researchers report similar blocks for bio and chemistry code, noting that the certified researcher feature does not reliably lift the restrictions.

**Tags**: `#AI safety`, `#LLM refusals`, `#Claude`, `#biomedical AI`, `#model deployment`

---

<a id="item-tech-news-14"></a>
### [MITNC-1.0: MIT License Prohibiting Claude Use](https://github.com/the-shop/mitnc) ⭐️ 5.0/10

Developers have released the MIT + No Claude license \(MITNC-1.0\), a restrictive variant of the standard MIT license that explicitly prohibits the use of Anthropic&\#x27;s Claude AI models. The change was created in response to Anthropic&\#x27;s AI safety policies refusing assistance on biology-adjacent code, as part of broader open-source versus corporate AI tensions. The license serves as a public statement from the open-source community rather than a legally enforceable restriction.

hackernews · grej · Dec 19, 16:14 · [Discussion](https://news.ycombinator.com/item?id=50966598)

**「Anthropic&\#x27;s Claude Biotech Safety Restrictions」** Anthropic&\#x27;s Claude AI applies safety safeguards that block assistance on biology and biotech prompts with potential misuse, limiting open-source code access and raising concerns for scientific freedom. The MITNC-1.0 license was released as a direct countermeasure, granting standard MIT permissions to all users while explicitly barring Anthropic, PBC, its affiliates, personnel, crawlers, training pipelines, and internal models from any benefit. This reflects broader open-source versus corporate AI tensions over model restrictions.

**「Community Discussion」** Hacker News users describe the license primarily as a symbolic statement similar to Douglas Crockford&\#x27;s &\#x27;The Software shall be used for Good, not Evil&\#x27; clause rather than a practical legal tool. Some commenters recommend copyleft or AGPL licenses over permissive ones to restrict corporate AI consumption of open-source work.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/the-shop/mitnc">GitHub - the-shop/mitnc: MIT + NO CLAUDE License (MITNC-1.0 ...</a></li>
<li><a href="https://partnerinai.com/blogs/claude-biotech-safety-restrictions-why-biology-prompts-get-flagged">Claude biotech safety restrictions: why biology prompts get ...</a></li>

</ul>
</details>

**Tags**: `#open-source`, `#AI-licensing`, `#Anthropic`, `#Claude`, `#license`

---

<a id="item-tech-news-15"></a>
### [AI Summit Reveals Coding Assistants Divide](https://simonwillison.net/2026/Dec/19/maciej-ceglowski/) ⭐️ 5.0/10

At the AI Summit, a sharp divide emerged between participants who used AI coding assistants in their work and those who had only interacted with them in text. Anyone who wrote code or massaged data with AI help was completely persuaded that AI was a transformative technology, while participants in the humanities and social sciences were more inclined to dismiss AI as an overhyped engine for turning mass copyright violations into bad student writing. It was hard to argue across this code/text divide without sounding condescending or like a cult member.

rss · Simon Willison · Dec 19, 21:53

**「Background」** The AI Summit assembles technologists and academics to discuss artificial intelligence applications. This event made visible how direct use of AI coding assistants in coding and data tasks produces one set of conclusions, while text-only exposure in humanities and social sciences produces another.

**Tags**: `#AI coding assistants`, `#AI adoption`, `#AI summit`, `#tech divide`, `#Maciej Cegłowski`

---

<a id="item-tech-news-16"></a>
### [NVIDIA Board Tells Congress Jensen Huang Reinstated as CEO](https://yro.slashdot.org/story/26/12/19/018254/nvidias-board-tells-congress-it-had-to-bring-jensen-huang-back) ⭐️ 5.0/10

NVIDIA&\#x27;s board of directors wrote to Senator Booker stating that it had reinstated Jensen Huang as CEO because no obvious replacement existed and to avoid concerns over the company&\#x27;s future without his leadership. Following Huang&\#x27;s resignation on November 11, the board contacted the Trump administration, meeting with Director of National Intelligence Clapper and Treasury Secretary Bessent between November 12 and 16. On November 22, the national security advisor to Vice President Vance replied that reinstating Huang would not pose a national security risk, after which the board decided to reinstate him the same day.

telegram · zaihuapd · Dec 19, 05:34

**「NVIDIA Board Decision to Reinstate Jensen Huang」** The NVIDIA board of directors decided to reinstate Jensen Huang as CEO after his resignation on November 11, when no obvious replacement existed and the company risked losing his leadership. The board began contacting Trump government officials on November 12 and consulted with Director of National Intelligence Clayton and Treasury Secretary Bessent between November 12 and 16. On November 22, the board received a response from Vice President Vance&\#x27;s national security advisor Sims confirming that the reinstatement would not pose a national security risk.

**「Impact」** The board&\#x27;s reinstatement of Jensen Huang maintains leadership continuity at NVIDIA, a leading AI hardware company, with explicit confirmation from the administration that no national security risks are involved.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nytimes.com/2026/12/18/technology/nvidia-board-congress-letter-jensen-huang.html">Nvidia’s board tells Congress it had to bring Jensen Huang ...</a></li>
<li><a href="https://www.politico.com/live-updates/2026/12/18/congress/bessent-clayton-spoke-with-nvidias-board-before-huangs-return-01221554">Bessent, Clayton spoke with Nvidia’s board before Huang’s return</a></li>
<li><a href="https://finance.yahoo.com/technology/article/letter-raises-questions-about-when-nvidia-board-decided-to-bring-back-jensen-huang-as-ceo-215251935.html?fr=sycsrp_catchall">Letter raises questions about when Nvidia board decided to ...</a></li>

</ul>
</details>

**Tags**: `#NVIDIA`, `#Jensen Huang`, `#CEO`, `#US Congress`, `#AI hardware`

---

<a id="item-tech-news-17"></a>
### [Fudan University Edible Noodle Battery](https://www.tomshardware.com/peripherals/wearable-tech/scientists-build-edible-noodle-battery-to-power-implanted-devices-digestible-energy-source-stores-enough-power-to-run-pacemakers-nerve-stimulators-daily) ⭐️ 5.0/10

Fudan University researchers have developed a 5 cm edible noodle battery using gastric fluid as the electrolyte. This battery stores 11 mWh of energy, which is about 18 times the daily power needed for a pacemaker, and was tested on rodents and pigs without adverse reactions. However, it only functions for 24 hours due to digestion effects, and concerns remain regarding zinc dosage approaching human safety limits and the 30-day test duration versus the years required for implantable devices.

telegram · zaihuapd · Dec 19, 11:44

**「Edible Battery Noodles」** The B-noodle battery is fabricated from a biocompatible zinc-gold battery system that utilizes gastric fluid as the electrolyte. This enables the 5 cm battery to deliver energy for powering implanted devices for up to 24 hours, building on advances in biodegradable edible electronics.

**「Implications for Implantable Devices」** The battery could one day provide a full day&\#x27;s power for pacemakers and nerve stimulators, but its 24-hour duration and animal-only testing mean it is not yet suitable for human implantation and requires further development for biocompatibility and longevity.

<details><summary>References</summary>
<ul>
<li>Eating battery noodles for in-body power - Science</li>
<li>Biodegradable “battery noodles” could offer a new route to powering ...</li>
<li>Edible &#x27;Battery Noodles&#x27; Power Biomedical Implants</li>

</ul>
</details>

**Tags**: `#edible battery`, `#biocompatible energy storage`, `#implantable medical devices`, `#Fudan University`, `#wearable hardware`

---

<a id="item-tech-news-18"></a>
### [Microsoft Updates Windows Driver Certification Requirements](https://techcommunity.microsoft.com/blog/hardware-dev-center/driver-certification-requirements-are-changing-attestation-signing-for-testing-w/4583417) ⭐️ 5.0/10

Microsoft is updating Windows driver certification requirements, mandating that production drivers for retail Windows devices pass the Hardware Lab Kit \(HLK\) tests and receive a WHCP signature starting in the second half of 2027. Attestation signatures are now limited to testing and pre-release validation only. Non-PnP software drivers&\#x27; attestation signatures will be phased out in the first half of 2028, with existing signed drivers unaffected and the future treatment of attestation-signed drivers in retail devices still pending.

telegram · zaihuapd · Dec 19, 13:16

**「Windows Driver Signing Concepts」** Windows drivers must be digitally signed to verify their authenticity and prevent tampering. The Windows Hardware Compatibility Program \(WHCP\) requires drivers to be signed with an Extended Validation \(EV\) certificate for submission and certification, as per Microsoft&\#x27;s code signing rules. Attestation signing serves as a lower-security alternative primarily for testing and pre-release validation, with deployment restrictions.

**「Impact on Driver Authors and OEMs」** Driver authors and OEMs must switch to WHCP signing for retail production drivers starting in the second half of 2027 after HLK testing, limiting attestation signatures to testing and pre-release validation only, while existing signed drivers are unaffected.

<details><summary>References</summary>
<ul>
<li><a href="https://learn.microsoft.com/en-us/windows-hardware/drivers/dashboard/code-signing-reqs">Driver Code Signing Requirements - Windows... | Microsoft Learn</a></li>
<li><a href="https://windowsforum.com/threads/windows-11-insider-kernel-driver-trust-tightened-with-whcp-first.405069/">Windows 11 Insider: Kernel Driver Trust Tightened with WHCP First</a></li>
<li><a href="https://windowsforum.com/news/microsoft-tightens-driver-attestation-and-whcp-rules-impact-on-drivers-and-it.384800/">Microsoft Tightens Driver Attestation &amp; WHCP: Impact on IT</a></li>

</ul>
</details>

**Tags**: `#Windows Drivers`, `#Microsoft Certification`, `#Hardware Compatibility`, `#Driver Signing`, `#Windows Security`

---

<a id="item-tech-news-19"></a>
### [Refurbished Memory in Smartphones to Double](https://mp.weixin.qq.com/s/gLxtWfAOfoIlJgR5WNlJzA) ⭐️ 5.0/10

Approximately 20 million smartphones worldwide have adopted refurbished memory in 2026, a number projected to more than double to over 50 million in 2027 and represent about 5% of total shipments. The surge is driven by memory prices nearly quadrupling, with the cost of 12 GB + 256 GB combinations rising from 500 yuan to 2200 yuan in one year. Recycled chips from disassembled used-phone motherboards cost 40-60% less than new parts, though mainstream brands have not yet adopted them and current devices are mostly lower-priced non-official models mimicking flagship designs.

telegram · zaihuapd · Dec 19, 14:51

**「AI-Driven Memory Demand Causing Price Surges」** The AI ecosystem has driven significant demand for memory, resulting in shortages and sharp price uptrends in NAND Flash and DRAM. This has led to the adoption of refurbished memory in smartphones, as the cost of new 12GB+256GB storage combinations has increased nearly four times from 500 yuan to 2200 yuan, while recycled chips from used phone motherboards are priced 40-60% lower.

**「Consumer Awareness and Quality Risks」** Consumers buying entry-level smartphones may remain unaware of refurbished memory ICs in devices projected to exceed 50 million units in 2027, requiring manufacturers to implement strict quality checks, up-front disclosure, and clear warranty policies to preserve reliability and trust.

<details><summary>References</summary>
<ul>
<li>Counterpoint Research on X: &quot;Refurbished Memory to Power ...</li>
<li><a href="https://www.linkedin.com/posts/navidmov_ai-nandflash-dram-activity-7378413248490057728-ultC">AI ecosystem drives NANDFlash and DRAM market trends ... | LinkedIn</a></li>
<li><a href="https://counterpointresearch.com/en/insights/refurbished-memory-to-power-over-50-million-smartphones-in-2027">Refurbished Memory to Power Over 50 Million Smartphones in</a></li>
<li><a href="https://www.techradar.com/phones/over-50-million-phones-launched-in-2027-could-come-with-refurbished-memory-inside-and-buyers-are-in-the-dark-about-the-cost-cutting-trick">Over 50 million phones launched in 2027 could come with refurbished ...</a></li>

</ul>
</details>

**Tags**: `#refurbished memory`, `#smartphone supply chain`, `#memory prices`, `#hardware market trends`, `#Counterpoint Research`

---

## Financial News

<a id="item-finance-news-1"></a>
### [National Financial Regulatory Administration Updates Bank and Insurance Complaint Handling Rules](https://weibo.com/1642634100/RwGmKiR1G) ⭐️ 7.0/10

The National Financial Regulatory Administration issued the Measures for Handling Financial Consumer Complaints at Banks and Insurance Institutions. Simple complaints must be resolved within 10 working days.

telegram · zaihuapd · Dec 19, 10:20

**「Consumer Protection Reform」** The National Financial Regulatory Administration was established in 2023 to unify financial consumer protection duties previously handled separately by the People&\#x27;s Bank of China, the China Banking and Insurance Regulatory Commission, and the China Securities Regulatory Commission.

**「Impact on Consumers and Financial Institutions」** The regulation affects households \(consumers\) and banks and insurance institutions by requiring banks and insurance institutions to resolve simple complaints within 10 working days and by establishing appeal processes to higher authorities.

<details><summary>References</summary>
<ul>
<li><a href="https://juejin.cn/post/7354951908007378956">juejin.cn/post/7354951908007378956</a></li>

</ul>
</details>

**Tags**: `#financial regulation`, `#consumer protection`, `#banking`, `#insurance`, `#complaint handling`

---
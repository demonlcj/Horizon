---
layout: default
title: "Horizon Summary: 2026-12-10 (EN)"
date: 2026-12-10
lang: en
---

> From 41 items, 15 important content pieces were selected

---

**Technology News**
1. [New Datasette plugin for local LLMs](#item-tech-news-1) ⭐️ 8.0/10
2. [Cloudflare Discloses .NET Framework Unauthenticated RCE Flaw](#item-tech-news-2) ⭐️ 7.0/10
3. [GPUI Extracts to Independent Repository](#item-tech-news-3) ⭐️ 7.0/10
4. [Kimi Flash Model for Domestic Chips](#item-tech-news-4) ⭐️ 7.0/10
5. [TRACE Act KYC Mandate for AI Models](#item-tech-news-5) ⭐️ 7.0/10
6. [Olo: BeOS-inspired Linux desktop](#item-tech-news-6) ⭐️ 6.0/10
7. [Google AI Ultra Pilot for Gemini 4 in Coding Agents](#item-tech-news-7) ⭐️ 5.0/10
8. [OpenAI textGrain Watermarking Paper](#item-tech-news-8) ⭐️ 5.0/10
9. [OpenAI ChatGPT Web and Codex Web Outage Resolved](#item-tech-news-9) ⭐️ 5.0/10
10. [Xiaomi 18 Smartphone Launched with Dual 200MP Leica Cameras](#item-tech-news-10) ⭐️ 5.0/10
11. [TIME Names Anthropic CEO Dario Amodei 2026 Person of the Year](#item-tech-news-11) ⭐️ 5.0/10

**Financial News**
1. [Federal Reserve Raises Rates by 25 Basis Points With 2027 Hike Signals](#item-finance-news-1) ⭐️ 7.0/10
2. [Jamie Dimon and David Solomon to Attend White House AI Security Roundtable](#item-finance-news-2) ⭐️ 7.0/10
3. [Evergrande Creditor Meeting: Total Debts Over 1 Trillion Yuan, Cash Covers 0.036%](#item-finance-news-3) ⭐️ 7.0/10
4. [DeepSeek Plans STAR Market IPO at 250 Billion USD Valuation](#item-finance-news-4) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [New Datasette plugin for local LLMs](https://simonwillison.net/2026/Dec/9/running-local-llms/) ⭐️ 8.0/10

A new Datasette plugin called datasette-llama-server has been released that uses a llama-server subprocess from llama.cpp to serve local models. These models can be prompted through Datasette Agent for data analysis and custom app building. The plugin was demonstrated with the Qwen 3.5 4B model \(2.7 GB\) and Qwen 4 35B-A3B model \(58.8 GB\), enabling entirely offline operation once the models are installed.

rss · Simon Willison · Dec 9, 23:56

**「Background」** The datasette-llama-server plugin integrates llama-server from llama.cpp to serve local models to Datasette. Datasette Agent then provides the interface for prompting these models. This setup supports offline data querying and app development after the models are downloaded.

**「Impact」** Users can now explore the sample content.db database with local Qwen models to answer questions and build custom dashboards using Datasette Apps, all offline after initial model installation.

**Tags**: `#datasette`, `#llama.cpp`, `#local-llm`, `#qwen`, `#open-source-ai`

---

<a id="item-tech-news-2"></a>
### [Cloudflare Discloses .NET Framework Unauthenticated RCE Flaw](https://radar.cloudflare.com/zero-wire/dotnet-framework-aspnet-iis-rce) ⭐️ 7.0/10

Cloudflare has disclosed a vulnerability in the .NET Framework that allows unauthenticated attackers to run remote code execution via IIS and ASP.NET. This affects legacy versions of the .NET Framework still in use on web servers. The UK NCSC has confirmed active exploitation of the flaw.

hackernews · testemailfordg2 · Dec 9, 21:03 · [Discussion](https://news.ycombinator.com/item?id=50828804)

**「Legacy .NET Framework ASP.NET Vulnerability」** The vulnerability is caused by a code injection flaw in the .NET Framework&\#x27;s ASP.NET runtime compilation pipeline. This allows unauthenticated attackers to run code with the permissions of the web application using a single crafted request. It affects IIS instances hosting ASP.NET applications on .NET Framework builds from Windows Server 2012 to 2025, which can be fixed by installing the latest .NET Framework security update.

**「Patching Urged for .NET Framework RCE Vulnerability」** Any IIS server with ASP.NET enabled on an affected .NET Framework version is at risk of unauthenticated remote code execution via CVE-2026-142748. The UK NCSC is urging immediate mitigation, CISA has added it to its Known Exploited Vulnerabilities catalog, and Microsoft released a December security update that must be installed followed by a server restart.

**「Community Discussion」** Several users report being hit with probes from this vulnerability but no further malicious activity, often because the default IIS website enables the .NET Framework. The community notes the UK NCSC&\#x27;s confirmation of active exploitation despite some reports indicating no exploitation as of December 8, and many are considering migration to .NET Core or managed services to avoid ongoing maintenance burdens.

<details><summary>References</summary>
<ul>
<li><a href="https://radar.cloudflare.com/zero-wire/dotnet-framework-aspnet-iis-rce">NET Framework flaw lets unauthenticated... | Cloudflare Radar</a></li>
<li><a href="https://www.slcyber.io/research/nemesiis">NemesIIS: Pre-Authentication Remote Code Execution in Microsoft IIS ...</a></li>
<li><a href="https://watchtowr.com/intelligence/nemesiis-microsoft-iis-cve-2026-142748-faq/">NemesIIS (CVE-2026-142748) FAQ: Microsoft IIS RCE</a></li>
<li><a href="https://www.ncsc.gov.uk/sites/default/files/2026-12/Active-exploitation-of-vulnerability-affecting-Microsoft-NET-Framework-ASPNET.pdf">Active exploitation of vulnerability affecting Microsoft .NET ...</a></li>
<li><a href="https://www.wiz.io/blog/cve-2026-142748-asp-net-framework-remote-code-execution-vulnerability">CVE-2026-142748: ASP.NET Remote Code Execution Vulnerability ...</a></li>
<li><a href="https://blog.qualys.com/vulnerabilities-threat-research/2026/12/09/nemesiis-cve-2026-142748-find-and-fix-exploited-asp-net-servers-now">How to fix NemesIIS: patch, restart, hunt | Qualys</a></li>

</ul>
</details>

**Tags**: `#.NET Framework`, `#remote code execution`, `#security vulnerability`, `#IIS`, `#Cloudflare`

---

<a id="item-tech-news-3"></a>
### [GPUI Extracts to Independent Repository](https://zed.dev/blog/gpui-own-repository) ⭐️ 7.0/10

GPUI, the Rust GUI toolkit powering the Zed editor, has been separated into its own independent repository. The change was announced via a blog post on zed.dev, allowing the project to operate separately from Zed. This marks a notable step for open-source UI development and broader Rust ecosystem adoption.

hackernews · vquemener · Dec 9, 19:05 · [Discussion](https://news.ycombinator.com/item?id=50827147)

**「GPUI Extracted to Independent Repository」** GPUI is the GPU-accelerated Rust UI framework originally developed by the Zed team to power their code editor and Delta project. It has now been extracted into its own repository under the Apache 2.0 license and is available on crates.io, allowing independent development and adoption by other open-source projects.

**「GPUI Standalone for Independent Adoption」** External Rust teams can now fetch and depend on GPUI v0.3.0 directly from crates.io or its dedicated repository, decoupling it from Zed&\#x27;s monorepo and simplifying integration into other projects.

**「Community Discussion」** Users note the absence of a screenshot gallery in the announcement and discuss scenarios for choosing GPUI over Swift when building native macOS apps in Rust. They also request Linux-specific enhancements such as kinetic touchpad scroll support and reduced memory usage by avoiding OpenGL loading.

<details><summary>References</summary>
<ul>
<li><a href="https://zed.dev/blog/gpui-own-repository">GPUI Has Its Own Repository — Zed &#x27;s Blog</a></li>
<li><a href="https://www.phoronix.com/news/Zed-Splits-Out-GPUI">Zed Editor Splits Out Its GPUI Rust UI Framework - Phoronix</a></li>
<li><a href="https://gpui.rs/">GPUI</a></li>
<li>GPUI Moves to Standalone Repo and crates.io v0.3.0 While Zed Keeps Core Governance to Ease External Adoption - DEV Community</li>
<li>GPUI Has Its Own Repository — Zed&#x27;s Blog</li>

</ul>
</details>

**Tags**: `#GPUI`, `#Rust GUI`, `#Zed`, `#Open Source`, `#UI Toolkit`

---

<a id="item-tech-news-4"></a>
### [Kimi Flash Model for Domestic Chips](https://m.weibo.cn/status/RvjC8rgdD) ⭐️ 7.0/10

Kimi is preparing to release its first lightweight Flash model, currently available in an experience version. This model activates only a fraction of the parameters of the flagship K3.1 Pro, which has 2.8 trillion total parameters and 104 billion activated parameters, enabling faster inference at lower costs while preserving core K3 capabilities. The Flash model has been adapted for inference on domestic Chinese chips including Alibaba&\#x27;s PingTouGong and runs efficiently on NVIDIA H-series chips, freeing up B-series compute resources for training next-generation flagship models.

telegram · zaihuapd · Dec 10, 10:49

**「Flash Models and Kimi&\#x27;s K3.1 Pro」** Moonshot AI&\#x27;s Kimi K3.1 Pro is the flagship model with 2.8 trillion total parameters and 104 billion active parameters. Flash models are smaller AI variants optimized for faster inference and lower costs while preserving core capabilities. The new Kimi Flash model, which has an experience version available, has been adapted for inference on domestic Chinese chips including Alibaba&\#x27;s T-Head \(Pingtougong\) and NVIDIA H-series, enabling efficient operation and freeing up compute for training next-generation flagship models.

**「Impact」** The adaptation enables reallocation of B-series compute for training more capable next-generation models while supporting efficient inference on Alibaba&\#x27;s PingTouGong and NVIDIA H-series chips.

<details><summary>References</summary>
<ul>
<li><a href="https://www.moonshot.ai/">Welcome to Moonshot AI . Our mission is to seek the optimal...</a></li>
<li>China&#x27;s Moonshot AI to launch first Kimi Flash model, with inference running on Chinese-made chips — BigGo Finance</li>
<li><a href="https://x.com/latepostnews/status/2130965729885442271">晚点 LatePost on X: &quot;独家丨Kimi 将发首款 Flash 模型，能用国产芯片...</a></li>

</ul>
</details>

**Tags**: `#Kimi Flash model`, `#AI inference optimization`, `#Chinese hardware adaptation`, `#Moonshot AI`, `#model efficiency`

---

<a id="item-tech-news-5"></a>
### [TRACE Act KYC Mandate for AI Models](https://gottheimer.house.gov/posts/release-gottheimer-moolenaar-introduce-bipartisan-legislation-to-stop-cybercriminals-from-using-open-source-ai-hacking-tools) ⭐️ 7.0/10

US Congress members from both parties introduced the TRACE Act on December 9. The legislation requires platforms like GitHub and Hugging Face to verify user identities via KYC before allowing uploads or downloads of AI models associated with China, Iran, North Korea, or those surpassing US Commerce Department compute thresholds. Platforms could be penalized up to $50,000 and individuals up to $10,000 for non-compliance. The bill seeks to prevent foreign hackers from using open-source AI tools to target US infrastructure, echoing calls from Microsoft President Brad Smith for KYC on frontier computing.

telegram · zaihuapd · Dec 10, 13:22

**「National Security Concerns in Open-Source AI」** Open-source AI models have raised national security risks because foreign adversaries could exploit them for cyberattacks on US infrastructure. The TRACE Act would require platforms distributing such models to verify user identities for those linked to specific nations or exceeding US Commerce Department compute thresholds. This approach aligns with recent industry proposals, including statements from Microsoft President Brad Smith advocating KYC screening for frontier-scale computing power.

**「KYC Mandates for AI Platforms」** The TRACE Act would require open-source platforms such as GitHub and Hugging Face to verify user identities via KYC before allowing uploads or downloads of AI models tied to specific foreign nations or exceeding U.S. Commerce Department compute thresholds. This could raise compliance costs for platforms and developers while potentially limiting access to open-source AI tools for certain users.

<details><summary>References</summary>
<ul>
<li><a href="https://gottheimer.house.gov/posts/release-gottheimer-moolenaar-introduce-bipartisan-legislation-to-stop-cybercriminals-from-using-open-source-ai-hacking-tools">RELEASE: Gottheimer , Moolenaar Introduce Bipartisan Legislation to...</a></li>
<li><a href="https://www.semafor.com/article/12/09/2026/bipartisan-duo-wants-to-trace-ai-model-use">Bipartisan duo wants to trace AI model use | Semafor</a></li>
<li><a href="https://www.techtimes.com/articles/332383/20261209/microsofts-brad-smith-asks-congress-ai-safety-law-making-cloud-providers-screen-compute-buyers.htm">Microsoft&#x27;s Brad Smith Asks Congress for AI Safety Law Making ...</a></li>
<li><a href="https://finance.biggo.com/news/5489028e-af7e-46d1-82a0-98d20246e3bd">US Lawmakers From Both Parties Team Up on TRACE Act, Would ...</a></li>
<li><a href="https://dailyaibrief.com/news/trace-act-hugging-face-github-verify-ai-model-users-k4FqHXxt">Bipartisan TRACE Act would make Hugging Face and GitHub ...</a></li>
<li><a href="https://worldattention.com/stories/us-trace-act-legislative-proposal-on-ai-model-verification-c13feb3358">US Lawmakers Introduce TRACE Act Mandating KYC for ...</a></li>

</ul>
</details>

**Tags**: `#AI regulation`, `#open-source platforms`, `#KYC verification`, `#US legislation`, `#national security`

---

<a id="item-tech-news-6"></a>
### [Olo: BeOS-inspired Linux desktop](https://olo-desktop.com/) ⭐️ 6.0/10

Olo is a BeOS-inspired full desktop environment for Linux presented as a daily driver with ongoing tweaks and AI assistance. It delivers a clean, unobtrusive UI design reminiscent of 1990s desktop software. The project is in active development with expected bugs and rough edges.

hackernews · akka47 · Dec 9, 21:29 · [Discussion](https://news.ycombinator.com/item?id=50829167)

**「Background」** BeOS was a 1990s desktop OS known for its elegant, object-oriented GUI. Linux distributions typically pair it with GNOME or KDE environments that prioritize different design philosophies. Olo revives the BeOS aesthetic on Linux using AI-assisted development.

**「Impact」** Linux users seeking a minimalist or nostalgic desktop experience may adopt Olo as a daily driver, though they should anticipate compatibility issues with existing applications and hardware.

**「Community Discussion」** The author noted that Olo began as a personal project for their own use and relies on AI agents to handle bugs and additions. Comments praised the UI&\#x27;s 1990s-style unobtrusiveness while some questioned the role of AI in its development.

**Tags**: `#Linux Desktop`, `#BeOS Revival`, `#Open Source GUI`, `#UI Design`, `#AI-Assisted Development`

---

<a id="item-tech-news-7"></a>
### [Google AI Ultra Pilot for Gemini 4 in Coding Agents](https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents) ⭐️ 5.0/10

Google DeepMind launched a 30-day pilot enabling Google AI Ultra subscribers to call Gemini 4 models directly from third-party programming tools. The pilot supports Amp, Vercel fx, Hermes Agent, omp, OpenClaw, OpenCode, and Pi with models Gemini 4 Neon, Carbon, Hydrogen, and Gemini 3.5 Flash-Lite. Quotas are independent and do not count toward Antigravity, Gemini app, or AI Studio limits. The pilot is available only to personal Gmail accounts and runs until January 9, 2027.

telegram · zaihuapd · Dec 10, 04:36

**「Google AI Ultra Subscription and Gemini 4 Models」** Google AI Ultra is a subscription tier that gives personal Gmail accounts access to advanced Gemini models. This pilot lets Ultra subscribers call Gemini 4 models directly from third-party coding agents including Amp, fx from Vercel, Hermes Agent, omp, OpenClaw, OpenCode, and Pi, using separate monthly quota pools independent from those in Antigravity, the Gemini application, and AI Studio.

**「Impact on Developers」** This allows developers using the supported third-party tools to integrate Gemini 4 models with separate monthly quotas, enabling feedback collection on model performance in coding workflows without impacting other Google AI service limits.

<details><summary>References</summary>
<ul>
<li>Use your Google AI Ultra plan in eligible coding agents</li>
<li>Use your Google AI Ultra plan in eligible coding agents - Gemini API | Google AI Studio</li>
<li>Google letting AI Ultra subscribers use Gemini 4 in other coding agents</li>
<li><a href="https://deepmind.google/models/model-cards/gemini-4-neon/">Gemini 4 Neon - Model Card — Google DeepMind</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/">Introducing Gemini 4 Neon - The Keyword</a></li>
<li><a href="https://deepmind.google/models/gemini/">Gemini — Google DeepMind</a></li>

</ul>
</details>

**Tags**: `#Google AI`, `#Gemini models`, `#coding agents`, `#developer integrations`, `#AI pilot program`

---

<a id="item-tech-news-8"></a>
### [OpenAI textGrain Watermarking Paper](https://cdn.openai.com/pdf/5355b4b4-9738-4fb1-9027-5c1cbbc4200c/textgrain-entropy-calibrated-watermarking-for-language-model-text-dec-2026.pdf) ⭐️ 5.0/10

OpenAI, in collaboration with researchers from the University of Pennsylvania and Yale University, released a paper introducing textGrain, a text watermarking technology. Tests on unedited GPT-5.4 watermarked text achieved a detection rate of approximately 90%, which fell to 47.26% after randomly deleting 20% of words, outperforming SynthID-Text and TextSeal. The technology has been deployed in the EU for compliant ChatGPT and Codex outputs, with API customers able to voluntarily enable it on supported models.

telegram · zaihuapd · Dec 10, 06:30

**「Entropy-Calibrated Watermarking for Language Models」** The textGrain watermarking technique calibrates the watermark strength to a specified entropy-loss budget during token generation. This is achieved by defining the allowable entropy reduction at each token position as a fraction of the original next-token sampling entropy. The detector requires only the generated text and the secret key and does not need to know the model parameters or sampling process.

**「EU AI Act Compliance via Watermarking」** OpenAI will add invisible textGrain watermarks to eligible ChatGPT and Codex text outputs in the European Union to comply with Article 50 of the AI Act, enabling provenance tracking of AI-generated content.

<details><summary>References</summary>
<ul>
<li>textGrain: Entropy-Calibrated Watermarking for Language ...</li>
<li>textGrain: Entropy-Calibrated Watermarking for Language Model Text</li>
<li>textGrain technical report</li>
<li>Our approach to EU text provenance rules | OpenAI</li>
<li>ChatGPT watermarking in the EU: textGrain, API and the AI Act</li>
<li>OpenAI will start watermarking ChatGPT&#x27;s text in the EU | TechCrunch</li>

</ul>
</details>

**Tags**: `#OpenAI`, `#text watermarking`, `#AI text detection`, `#ChatGPT`, `#watermarking`

---

<a id="item-tech-news-9"></a>
### [OpenAI ChatGPT Web and Codex Web Outage Resolved](https://status.openai.com/incidents/01M9FMQASSJSZ0Q3SJ4NW2ZMPN) ⭐️ 5.0/10

OpenAI&\#x27;s status page reported elevated error rates on the ChatGPT web version and Codex Web, impacting the loading of conversations, projects, GPTs, Pages, and Sites, as well as access to the management console, file downloads, and ChatGPT Work features. The incident occurred this afternoon and OpenAI has identified the cause, deployed fixes, and marked the incident resolved.

telegram · zaihuapd · Dec 10, 10:22

**「OpenAI Status Page Incident Context」** OpenAI maintains a public status page to report service incidents and resolutions. The incident described an elevated error rate on the ChatGPT web version and Codex Web, affecting the loading of conversations, projects, GPTs, Pages, and Sites. The cause was identified, fixes were deployed, and the incident was marked resolved.

**「Impact」** Users experienced temporary disruptions preventing normal loading of conversations and other features on ChatGPT web and Codex Web during the outage.

<details><summary>References</summary>
<ul>
<li>Is OpenAI Down? Users Report Problems, According to Downdetector</li>
<li>OpenAI Restores ChatGPT Web and Codex Web After Elevated Errors – Unite.AI</li>
<li>Is OpenAI Down? Live OpenAI Status &amp; Outages — DevHelm</li>

</ul>
</details>

**Tags**: `#OpenAI`, `#ChatGPT`, `#service outage`, `#status update`, `#AI incident`

---

<a id="item-tech-news-10"></a>
### [Xiaomi 18 Smartphone Launched with Dual 200MP Leica Cameras](https://m.ithome.com/html/1040111.htm) ⭐️ 5.0/10

The Xiaomi 18 standard version smartphone has been launched, featuring the sixth-generation Snapdragon 8 Elite processor with a 2nm process and CPU frequency up to 5 GHz. It includes a 6.4-inch screen with a peak brightness of 4000 nits and 0.99 mm borders on all sides, a 7250 mAh battery, and a dual Leica camera system with 200MP main and 200MP periscope telephoto lenses plus a 50MP ultrawide lens. The phone is priced starting at 4999 yuan after national subsidies.

telegram · zaihuapd · Dec 10, 12:36

**「Leaked Specifications」** The Xiaomi 18 standard version&\#x27;s camera and chipset configuration were detailed in recent leaks. The launch by Xiaomi president Lu Weibing on December 10 provides the official reveal of the device.

<details><summary>References</summary>
<ul>
<li><a href="https://news.google.com/stories/CAAqNggKIjBDQklTSGpvSmMzUnZjbmt0TXpZd1NoRUtEd2lLX2RuekVSRmtldG10MjRPcjZ5Z0FQAQ?hl=en-IN&amp;gl=IN&amp;ceid=IN:en">Google News - Standard Xiaomi 18 leaked specifications reveal dual...</a></li>

</ul>
</details>

**Tags**: `#smartphone`, `#Snapdragon 8 Elite`, `#Leica cameras`, `#Xiaomi`, `#hardware`

---

<a id="item-tech-news-11"></a>
### [TIME Names Anthropic CEO Dario Amodei 2026 Person of the Year](https://time.com/article/2026/12/10/person-of-the-year-2026-dario-amodei/?utm_source=twitter&amp;amp;utm_medium=social&amp;amp;utm_campaign=editorial&amp;amp;utm_content=101226) ⭐️ 5.0/10

Time magazine has named Anthropic CEO Dario Amodei its 2026 Person of the Year, featuring him on the December 28 cover. The announcement highlights Anthropic&\#x27;s recent $1.5 trillion IPO, which has made equity valuable for approximately 5,300 employees. Co-founders, including Amodei, have committed to donating 80% of their equity stakes to charity.

telegram · zaihuapd · Dec 10, 13:56

**「Anthropic Founding and IPO」** Dario Amodei co-founded Anthropic in 2021 with his sister Daniela Amodei, establishing the company behind the Claude large language model series. The firm has achieved a $1.5 trillion valuation following its IPO.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Dario_Amodei">Dario Amodei - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Dario_Amodei">Dario Amodei - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#Anthropic`, `#Dario Amodei`, `#TIME Magazine`, `#Person of the Year`, `#AI Valuation`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Federal Reserve Raises Rates by 25 Basis Points With 2027 Hike Signals](https://www.cnbc.com/2026/12/09/fed-rate-decision-warshs-press-conference-takeaways.html) ⭐️ 7.0/10

The Federal Reserve raised its benchmark interest rate by 25 basis points on Wednesday. Chairman Kevin Warsh signaled two additional hikes in 2027.

rss · CNBC Finance · Dec 9, 22:10

**「The Federal Reserve&\#x27;s December 2026 Meeting」** The Federal Reserve, the central bank responsible for setting short-term interest rates to promote maximum employment and stable prices, held its policy meeting on December 9, 2026, under Chairman Kevin Warsh who has been in the role since 2026.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Kevin_Warsh">Kevin Warsh - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#Federal Reserve`, `#interest rates`, `#monetary policy`, `#inflation`, `#Kevin Warsh`

---

<a id="item-finance-news-2"></a>
### [Jamie Dimon and David Solomon to Attend White House AI Security Roundtable](https://www.cnbc.com/2026/12/09/white-house-ai-security-meeting.html) ⭐️ 7.0/10

JPMorgan Chase CEO Jamie Dimon and Goldman Sachs CEO David Solomon are among executives attending a White House roundtable on artificial intelligence \(AI\) security for critical infrastructure. The meeting aims to strengthen protections for essential U.S. systems against AI-driven cyber threats.

rss · CNBC Finance · Dec 9, 14:35

**「Background」** The roundtable is co-chaired by Director of National Intelligence Jay Clayton and Office of Personnel Management Director Scott Kupor and is convened by President Donald Trump&\#x27;s Super Intelligence Task Force. It has been planned for weeks to deepen coordination between the government and private-sector leaders responsible for critical infrastructure.

**Tags**: `#AI security`, `#critical infrastructure`, `#White House meeting`, `#post-quantum cryptography`, `#Jamie Dimon`

---

<a id="item-finance-news-3"></a>
### [Evergrande Creditor Meeting: Total Debts Over 1 Trillion Yuan, Cash Covers 0.036%](https://www.caixin.com/2026-12-09/102513743.html) ⭐️ 7.0/10

Evergrande Real Estate&\#x27;s first creditors&\#x27; meeting revealed total claims of 1.06 trillion yuan from 7,481 known creditors. Monetary funds of 3.84 billion yuan cover only 0.036% of debts, while the firm holds 370.757 billion yuan in external claims \(98.2% related-party\). The administrator will investigate violations and seek formal bankruptcy.

telegram · zaihuapd · Dec 10, 07:00

**「Evergrande&\#x27;s First Creditors&\#x27; Meeting」** In the context of China&\#x27;s real estate market being inflated in recent years and Evergrande struggling with a financial crisis, the company held its first creditors&\#x27; meeting revealing total claims of about 1.06 trillion yuan against cash of 3.84 billion yuan covering only 0.036% of the debts, with the administrator planning to investigate historical violations and seek formal bankruptcy.

<details><summary>References</summary>
<ul>
<li><a href="https://www.youtube.com/watch?v=EbisSPEjbMQ">Worst Subprime Crisis Ever | Distorted Real Estate Market - YouTube</a></li>
<li><a href="https://www.asiafinancial.com/will-evergrande-really-be-liquidated-not-if-china-says-no">Will Evergrande Really be Liquidated? Not if China Says No</a></li>
<li><a href="https://www.ft.com/content/298b140e-b46c-41a9-9329-fb633a070dfd?syn-25a6b1a6=1">Evergrande ’s plight brings no joy to the man behind its big short</a></li>

</ul>
</details>

**Tags**: `#Evergrande`, `#bankruptcy proceedings`, `#real estate crisis`, `#China financial distress`, `#creditor meeting`

---

<a id="item-finance-news-4"></a>
### [DeepSeek Plans STAR Market IPO at 250 Billion USD Valuation](https://www.reuters.com/world/china/deepseek-weighs-250-billion-ipo-valuation-filing-by-early-february-people-say-2026-12-10/) ⭐️ 7.0/10

Reuters reports that DeepSeek plans to file for Shanghai STAR Market listing by February 6, 2027, targeting a valuation of approximately 250 billion USD.

telegram · zaihuapd · Dec 10, 12:15

**「DeepSeek&\#x27;s October 2026 Financing」** DeepSeek completed a financing round in October 2026 that raised capital and set its post-money valuation at over 600 billion RMB, or approximately 90 billion USD.

**「Impact on China&\#x27;s Onshore Capital Markets」** The DeepSeek IPO plans could usher in a new phase for the development of China&\#x27;s onshore capital markets and the STAR Market by opening them to more listings of companies whose key strength is intellectual property.

<details><summary>References</summary>
<ul>
<li><a href="https://pitchbook.com/profiles/company/606456-91">DeepSeek 2026 Company Profile: Valuation, Funding &amp; Investors ... DeepSeek - Wikipedia DeepSeek Valuation &amp; Funding History | Caplight DeepSeek - Crunchbase Company Profile &amp; Funding DeepSeek Stock Price, Funding, Valuation, Revenue &amp; Financial ... DeepSeek Revenue 2026: $1B, $52B Valuation - getlatka.com DeepSeek Revenue, Valuation, Funding &amp; Investors | Multiples</a></li>
<li><a href="https://kraneshares.com/a-complete-guide-to-deepseeks-2026-ipo-what-it-means-for-china-etf-kstr/">A Complete Guide to DeepSeek’s 2026 IPO: What It Means For ...</a></li>

</ul>
</details>

**Tags**: `#DeepSeek IPO`, `#STAR Market`, `#AI valuation`, `#Chinese tech`, `#Reuters report`

---
---
layout: default
title: "Horizon Summary: 2026-12-17 (EN)"
date: 2026-12-17
lang: en
---

> From 47 items, 29 important content pieces were selected

---

**Technology News**
1. [Google Launches Gemini Titanium AI Model](#item-tech-news-1) ⭐️ 9.0/10
2. [Dirty Wrap: Linux kTLS Privilege Escalation Vulnerability](#item-tech-news-2) ⭐️ 8.0/10
3. [Own Your Phone Manifesto](#item-tech-news-3) ⭐️ 8.0/10
4. [Xiaomi&\#x27;s 6G GaN RF Amplifier Paper Accepted at IEDM 2026](#item-tech-news-4) ⭐️ 8.0/10
5. [Jilin University Teams Achieve 270K Superconductivity Record](#item-tech-news-5) ⭐️ 8.0/10
6. [Canada Passes Bill C-22 Enabling Warrantless Surveillance](#item-tech-news-6) ⭐️ 7.0/10
7. [Fast.ai: AI Undermines Problem-Sketching Research](#item-tech-news-7) ⭐️ 7.0/10
8. [Gemini Live 1 and Gemini Live Duplex 1 Released](#item-tech-news-8) ⭐️ 7.0/10
9. [Apple-Micron Expand US LPDDR5X Memory Partnership](#item-tech-news-9) ⭐️ 7.0/10
10. [Opensky: Open-Source Alternative to OpenAI Skydive](#item-tech-news-10) ⭐️ 7.0/10
11. [OpenAI: Frontier Enterprises Use 8.1x More Tokens Per User](#item-tech-news-11) ⭐️ 7.0/10
12. [Oracle24Shell: 24-Year-Old Oracle XML DB RCE Vulnerability](#item-tech-news-12) ⭐️ 7.0/10
13. [PHP Announces Next Critical Security Release](#item-tech-news-13) ⭐️ 6.0/10
14. [Workplace Frustration Over Unedited Claude AI Outputs](#item-tech-news-14) ⭐️ 6.0/10
15. [Redis Confirms 8.4 MB Backup Exfiltration from 26 Customers](#item-tech-news-15) ⭐️ 6.0/10
16. [SDR32: Modern RTL-SDR Alternative](#item-tech-news-16) ⭐️ 6.0/10
17. [Four US States Sue AI Companies Over Safety Oversight](#item-tech-news-17) ⭐️ 6.0/10
18. [iOS CVE Bypasses Camera &\#x27;Don&\#x27;t Allow&\#x27; Permission](#item-tech-news-18) ⭐️ 5.0/10
19. [Anna&\#x27;s Archive Shuts Down](#item-tech-news-19) ⭐️ 5.0/10
20. [Meta Releases Muse Ember 1.1 AI Model](#item-tech-news-20) ⭐️ 5.0/10
21. [80-Year-Old Builds AI Wisdom Table Web App](#item-tech-news-21) ⭐️ 5.0/10
22. [Allstate Remediates After Continuous AI Tool Attacks](#item-tech-news-22) ⭐️ 5.0/10
23. [Xorg-Server 26.1.0 Breaks NVIDIA Driver Compatibility](#item-tech-news-23) ⭐️ 5.0/10
24. [xkcd 3338: Internet Friends](#item-tech-news-24) ⭐️ 5.0/10
25. [Thredd Security Incident Impacts Bybit Card Users](#item-tech-news-25) ⭐️ 5.0/10
26. [SpaceX to Develop AI Chip with Broadcom, Musk Denies](#item-tech-news-26) ⭐️ 5.0/10
27. [OpenAI Skydive Forces WeChat Logout on Mac](#item-tech-news-27) ⭐️ 5.0/10

**Financial News**
1. [Bank ETFs Enter Bear Market After Record 12-Day Losing Streak](#item-finance-news-1) ⭐️ 6.0/10
2. [Small businesses hedge weather risks with prediction markets](#item-finance-news-2) ⭐️ 5.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Google Launches Gemini Titanium AI Model](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) ⭐️ 9.0/10

Google has launched Gemini Titanium, a frontier AI model specialized for network security with leading performance in discovering zero-day vulnerabilities. The model is now open to approved partners through the Fairwind Program&\#x27;s Fairwind Beacon layer after additional review. It has begun internal deployment with testing involving Wiz, Mandiant, and Google&\#x27;s security teams.

telegram · zaihuapd · Dec 17, 01:38

**「The Fairwind Program」** The Fairwind Program is Google&\#x27;s initiative to deliver dedicated Gemini cyber models directly to high-priority defenders, including critical infrastructure operators, healthcare providers, and allied governments, enabling them to autonomously discover and fix vulnerabilities. To align frontier capabilities with safeguards, the program has added a new tier called Fairwind Beacon that provides access to models like Gemini Titanium for specialized security testing and critical infrastructure defense.

**「Impact」** Five groups of independent security researchers discovered and responsibly disclosed more than 100 zero-day vulnerabilities using the model in just 48 hours, demonstrating its potential to accelerate real-world cybersecurity defenses for approved organizations.

**「Community Reaction」** Hacker News users raised concerns about the security gating of these models, questioning whether small startups can access them or if they are limited to large enterprises and agencies. One commenter noted the value of reverse engineering capabilities for defenders but worried about how the marketing page frames the model&\#x27;s use.

<details><summary>References</summary>
<ul>
<li><a href="https://deepmind.google/fairwind-program/">The Fairwind Program: Gemini Cyber Models for Defenders ...</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/">Introducing Gemini Titanium for frontier cyber defense</a></li>

</ul>
</details>

**Tags**: `#Gemini Titanium`, `#Google AI`, `#Cybersecurity`, `#Zero-day vulnerabilities`, `#AI models`

---

<a id="item-tech-news-2"></a>
### [Dirty Wrap: Linux kTLS Privilege Escalation Vulnerability](https://seclists.org/oss-sec/2026/q4/1214) ⭐️ 8.0/10

Juan Agustin Niccolini disclosed the &\#x27;Dirty Wrap&\#x27; \(CVE-2026-145930\) vulnerability in the Linux kernel&\#x27;s kTLS subsystem, enabling local privilege escalation to root by modifying read-only pages in the page cache. The flaw affects kernels from v4.20 to v7.4-rc6 and backports, including RHEL 8-10, Debian 12/13, and Ubuntu 24.04, with a proof-of-concept now available but no kernel release yet. It poses risks for local users and allows escapes from default Docker containers to the host root when the tls module is loaded.

hackernews · MarcScott · Dec 17, 00:04 · [Discussion](https://news.ycombinator.com/item?id=50928210)

**「Linux kTLS Message Cloning Flaw」** The Linux kernel&\#x27;s Transport Layer Security \(TLS\) subsystem, or kTLS, allows encrypted communications to be handled directly in the kernel for better performance and reduced latency. The CVE-2026-145930 &quot;Dirty Wrap&quot; vulnerability results from improper buffer cursor handling during message cloning over TLS socket connections, specifically in the tls\_sw\_sendmsg\_locked function and its helpers like tls\_clone\_plaintext\_msg and sk\_msg\_memcopy\_from\_iter. This flaw enables an unprivileged local user to modify the cached contents of read-only files, leading to privilege escalation.

**「Root Escalation and Docker Escape」** Unprivileged local users on Linux kernels from v4.20 to v7.4-rc6 can escalate privileges to root. The Dirty Wrap vulnerability has been used to escape default Docker containers to the host on Ubuntu 22.04 and 24.04.

**「Community Discussion」** Hacker News commenters question why the TLS module can alter write permissions on read-only page cache pages. Some express confusion about the reported Docker escape since suid binaries are not reachable from containers, while others praise the serious nature of the LPE and call for better terminology around unprivileged users.

<details><summary>References</summary>
<ul>
<li><a href="https://access.redhat.com/security/cve/cve-2026-145930">CVE-2026-145930 - Red Hat Customer Portal</a></li>
<li><a href="https://threatdefence.com/article/dirty-wrap-cve-2026-145930-linux-kernel-tls-patching-hunting">Dirty Wrap CVE-2026-145930: Linux Kernel Patching and Hunting</a></li>
<li><a href="https://app.opencve.io/cve/CVE-2026-145930">CVE-2026-145930 - Vulnerability Details - OpenCVE</a></li>
<li><a href="https://thehackernews.com/2026/12/new-linux-dirty-wrap-exploit-lets.html">New Linux &#x27; Dirty Wrap &#x27; Exploit Lets Unprivileged Users Gain Root ...</a></li>
<li><a href="https://github.com/ivanversluis/pentest-hacktricks/blob/master/linux-unix/privilege-escalation/docker-breakout.md">pentest-hacktricks/linux-unix/ privilege - escalation / docker -breakout.md...</a></li>
<li><a href="https://www.kayssel.com/newsletter/issue-23/">Docker Escape : Breaking Out of Containers</a></li>

</ul>
</details>

**Tags**: `#linux`, `#kernel`, `#privilege-escalation`, `#security-vulnerability`, `#docker`

---

<a id="item-tech-news-3"></a>
### [Own Your Phone Manifesto](https://www.ownyourphone.org/) ⭐️ 8.0/10

Own Your Phone is a manifesto advocating user sovereignty over mobile devices post-sale. It requires users to have equal or greater control over code execution than manufacturers and protections from discrimination when exercising that power. The manifesto has received high engagement on Hacker News.

hackernews · todsacerdoti · Dec 16, 19:58 · [Discussion](https://news.ycombinator.com/item?id=50925154)

**「Digital Sovereignty」** Data sovereignty measures are not the only efforts deployed to ensure user sovereignty in the digital space. A significant portion of the effort relates to constraining platform power and gaining independence from large digital corporations, which are usually foreign companies.

**「Impact」** The manifesto supports open-source mobile systems and prevents corporate restrictions on AI innovation by ensuring user control after purchase.

**「Community Discussion」** Users praise power symmetry and non-discrimination as essential to protect LLM innovation. Some commenters highlight practical issues with financing phones and app compatibility on third-party Android distributions.

<details><summary>References</summary>
<ul>
<li><a href="https://link.springer.com/article/10.1007/s44206-024-00146-7">Digital Sovereignty : A Descriptive Analysis and a Critical Evaluation of...</a></li>

</ul>
</details>

**Tags**: `#phone ownership`, `#user sovereignty`, `#mobile computing`, `#open source hardware`, `#device control`

---

<a id="item-tech-news-4"></a>
### [Xiaomi&\#x27;s 6G GaN RF Amplifier Paper Accepted at IEDM 2026](https://card.weibo.com/article/m/show/id/2309405376796341698849) ⭐️ 8.0/10

Xiaomi&\#x27;s radio frequency team has had its paper on an optimized high-efficiency gallium nitride \(GaN\) RF power amplifier chip selected for the 72nd International Electron Devices Meeting \(IEDM\) 2026, marking the second consecutive year of acceptance at this premier conference. The paper details a high-efficiency broadband low-voltage GaN RF power amplifier targeting U6G candidate bands \(6.425–7.125 GHz\), achieving 57% power-added efficiency and 39 dBm saturated output power at 10V supply. This innovation addresses voltage compatibility challenges that have historically limited GaN amplifier adoption in mobile devices for 5G-A and future 6G communications.

telegram · zaihuapd · Dec 16, 13:37

**「IEDM and GaN RF Amplifier Context」** IEDM \(International Electron Devices Meeting\) is the premier annual conference for presenting advances in semiconductor devices and integrated circuit technologies. Xiaomi&\#x27;s RF team&\#x27;s paper on an optimized GaN RF power amplifier for 6G was accepted for IEDM 2026, following its first presentation the prior year. GaN technology supports high-efficiency RF amplification but traditionally requires high voltages that are difficult to integrate with mobile device power supplies; related research has advanced GaN transistor performance to address these limitations.

**「Impact」** Xiaomi and its partners gain a platform at IEDM 2026 to present their GaN RF amplifier advancements, which may influence 6G mobile hardware standards and designs by providing a low-voltage compatible solution.

<details><summary>References</summary>
<ul>
<li><a href="https://interestingengineering.com/energy/china-gallium-nitride-transistor-59-8w-mm-power-record">China-led team sets gallium nitride chip record at 59.8 W/mm</a></li>

</ul>
</details>

**Tags**: `#6G`, `#GaN RF amplifiers`, `#IEDM 2026`, `#semiconductor hardware`, `#mobile RF technology`

---

<a id="item-tech-news-5"></a>
### [Jilin University Teams Achieve 270K Superconductivity Record](https://www.xinhuanet.com/20261217/2eee38d54bd64f7abce21375099ad03b/c.html?hl=zh-CN) ⭐️ 8.0/10

Two independent Chinese research teams from Jilin University have achieved superconducting transition temperatures above 270 K in hydrogen-based compounds under high pressure, with their papers published simultaneously in Nature. Liu Guangtao&\#x27;s team synthesized the cage-like LaSc2H24 compound and repeatedly observed superconductivity above 270 K in over ten samples. Huang Xiaoli&\#x27;s team confirmed the high-temperature superconductivity in the cubic La-Sc-H system, and hydrogen-deuterium isotope substitution experiments showed a transition temperature decrease of approximately 72 K, highlighting the role of hydrogen vibrations.

telegram · zaihuapd · Dec 17, 00:46

**「High-Temperature Superconductivity Research Context」** Scientists have been continuously pursuing higher superconducting transition temperature records in hydrogen-based compounds under high pressure for many years. The recent independent observations by two research teams from Jilin University have now achieved and confirmed transitions above 270 K, with their findings published simultaneously in Nature.

<details><summary>References</summary>
<ul>
<li><a href="https://www.msn.cn/zh-cn/news/other/%E6%B0%A2%E5%9F%BA%E8%B6%85%E5%AF%BC%E7%A0%94%E7%A9%B6%E8%8E%B7%E8%BF%9B%E5%B1%95-%E4%B8%A4%E4%B8%AA%E5%9B%A2%E9%98%9F%E7%8B%AC%E7%AB%8B%E8%A7%82%E6%B5%8B%E5%88%B0270k%E8%B6%85%E5%AF%BC%E8%BD%AC%E5%8F%98/ar-AA2jJin5">氢基超导研究获进展 两个团队独立观测到270K超导转变</a></li>
<li><a href="https://www.donews.com/news/detail/8/6802319.html">吉大团队实现270K以上氢基超导突破- DoNews快讯</a></li>
<li><a href="https://news.zol.com.cn/1285/12850550.html">我国科学家实现270K超导突破，刷新世界纪录</a></li>

</ul>
</details>

**Tags**: `#superconductivity`, `#high-temperature superconductivity`, `#Nature`, `#hydrogen compounds`, `#materials science`

---

<a id="item-tech-news-6"></a>
### [Canada Passes Bill C-22 Enabling Warrantless Surveillance](https://news.ycombinator.com/item?id=50927980) ⭐️ 7.0/10

Canada has passed Bill C-22, which authorizes the government to order digital services and device manufacturers to build surveillance tools into their products without judicial authorization. These secret orders can require tracking every user&\#x27;s location, who they interact with, and what apps they use, with data kept for up to six months. VPN provider Windscribe announced it is not complying and is leaving Canada.

hackernews · slopinthebag · Dec 16, 23:44

**「Lawful Access Act 2026」** Bill C-22, the Lawful Access Act 2026, was originally proposed as part of the Strong Borders Act \(Bill C-2\) and authorizes the Canadian government to issue secret orders to digital service providers to build surveillance tools into their products without judicial authorization. The legislation faced opposition from both the Conservatives and the New Democrats due to concerns of potential overreach and passed the Senate on December 14, 2026, after the government accepted the revised version without a recorded vote.

**「Impact」** Windscribe has announced it is leaving Canada rather than comply with the bill&\#x27;s requirements for surveillance capabilities.

**「Community Discussion」** Windscribe&\#x27;s founder highlighted that the bill was tabled in March and passed unnoticed, urging users to contact their MPs. Community members discussed potential Charter challenges and the risk of apps like Signal pulling out of Canada.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Lawful_Access_Act">Lawful Access Act - Wikipedia</a></li>
<li><a href="https://www.jccf.ca/parliament-passes-sweeping-surveillance-bill-after-federal-government-rejects-key-privacy-safeguards/">Parliament passes sweeping surveillance bill after federal ...</a></li>

</ul>
</details>

**Tags**: `#privacy legislation`, `#Canada`, `#government surveillance`, `#tech compliance`, `#data privacy`

---

<a id="item-tech-news-7"></a>
### [Fast.ai: AI Undermines Problem-Sketching Research](https://www.fast.ai/posts/2026-12-09-problem-finding/) ⭐️ 7.0/10

The Fast.ai post argues that AI undermines decades of research on effective problem-finding and sketching strategies, positioning it as a key gap in current AI systems. It draws directly from cognitive psychology and design research, noting that students often spend extended time exploring different arrangements and iterations in sketching tasks rather than making quick selections. This reveals how frontier models, strong at solving known problems, fall short in problem identification, with implications for AI deployment in software engineering and ML workflows.

hackernews · eigenBasis · Dec 16, 16:23 · [Discussion](https://news.ycombinator.com/item?id=50921804)

**「Research on Effective Problem Solving」** For over 50 years, researchers in cognitive psychology, biology, art, and industrial design have studied what makes for good problem solving. These studies emphasize that the hardest part of solving most problems is finding the right problem to solve, often through sketching, iterative exploration of arrangements, and testing different approaches before committing to a solution.

**「Community Discussion」** Hacker News comments debate the article&\#x27;s core claim, with users noting that AI still needs human guidance to identify problems but serves as a strong tool for checking hypotheses once defined. One commenter observes that the post&\#x27;s title may misrepresent its argument, which instead exposes fundamental flaws in how AI is built and used rather than disproving the underlying research. Parallels are drawn to autonomous driving approaches, contrasting Tesla&\#x27;s automation model with Rivian&\#x27;s collaborative point-to-point driving.

<details><summary>References</summary>
<ul>
<li><a href="https://www.fast.ai/posts/2026-12-09-problem-finding/">AI Undermines Decades of Research on Effective Problem Solving</a></li>
<li><a href="https://www.fast.ai/?from">fast.ai—Making neural nets uncool again – fast.ai</a></li>

</ul>
</details>

**Tags**: `#AI`, `#Problem Solving`, `#Cognitive Psychology`, `#Machine Learning`, `#Software Engineering`

---

<a id="item-tech-news-8"></a>
### [Gemini Live 1 and Gemini Live Duplex 1 Released](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) ⭐️ 7.0/10

Google released Gemini Live 1 and Gemini Live Duplex 1 models for real-time voice conversations. Gemini Live 1 enables production voice agents in Google AI Studio and the Gemini API, while Gemini Live Duplex 1 supports advanced duplex interactions with async tool calling and Google Search grounding via the Live Interactions API. The models are available for developers to integrate and for users to experiment directly in AI Studio.

hackernews · acossta · Dec 16, 20:07 · [Discussion](https://news.ycombinator.com/item?id=50925298)

**「Gemini Live Evolution」** Google announced Gemini 4 Live on December 2, which has now been replaced by Gemini Live 1. Gemini Live Duplex 1 is Google&\#x27;s first full-duplex model that can see, listen, and talk all at the same time. This update builds on prior voice AI developments to support real-time conversations via the Gemini API and AI Studio.

**「Impact」** Developers can now build and ship production voice agents with real-time duplex capabilities and Google Search grounding using the Live Interactions API, while users gain access to natural voice conversations in Google AI Studio.

**「Community Feedback」** Users reported audio lag in Gemini Live Duplex 1 where the on-screen transcript leads the audio by sentences, though the text stays current. Others described the experience as hilarious when using speakers and a USB microphone without headphones, noting the model struggles to isolate its own voice.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/">Gemini Live 1 and Gemini Live Duplex 1 - The Keyword</a></li>
<li><a href="https://9to5google.com/2026/12/16/gemini-live-duplex-1/">Google launches ‘Gemini Live 1’ just 14 days after last audio ...</a></li>

</ul>
</details>

**Tags**: `#Gemini`, `#Voice AI`, `#Real-time Interactions`, `#API`, `#Model Release`

---

<a id="item-tech-news-9"></a>
### [Apple-Micron Expand US LPDDR5X Memory Partnership](https://www.apple.com/newsroom/2026/12/micron-and-apple-expand-partnership-with-american-made-memory/) ⭐️ 7.0/10

Apple and Micron have expanded their partnership through an $8.5 billion agreement to manufacture LPDDR5X memory in the United States. Micron will produce the low-power DRAM for Apple&\#x27;s future 5G modems at its Manassas, Virginia factory using the 1α process technology, with production starting in 2028 and continuing through the next decade. This marks the first LPDDR5X production in the US, with an additional $10 billion investment supporting over 3,100 jobs and bringing total Virginia investment above $35 billion.

hackernews · frizlab · Dec 16, 14:29 · [Discussion](https://news.ycombinator.com/item?id=50920167)

**「US Memory Production for Apple Modems」** Apple is developing its own cellular modems that require specialized low-power DRAM known as LPDDR5X. Micron&\#x27;s agreement to manufacture this memory in the United States starting in 2028 at its Manassas, Virginia facility using the 1α process technology marks the first domestic production of LPDDR5X. The $8.5 billion deal includes an additional $1 billion factory expansion and is projected to support more than 3,100 jobs.

**「Community Discussion」** Users highlight the value of domestic supply chains for national security and resilience after the COVID-19 pandemic, urging similar efforts in Europe. Some commenters disagree that the announcement covers a full end-to-end US silicon supply chain, noting it focuses only on Apple&\#x27;s modem chips and calling the framing overstated.

**Tags**: `#US semiconductor manufacturing`, `#LPDDR5X`, `#memory supply chain`, `#Apple-Micron partnership`, `#national security`

---

<a id="item-tech-news-10"></a>
### [Opensky: Open-Source Alternative to OpenAI Skydive](https://github.com/saadkamal/opensky) ⭐️ 7.0/10

Opensky is a newly launched open-source project positioned as a local-inference alternative to OpenAI Skydive for voice commands and speech recognition. It has gained quick traction with 356 commits in two days from multiple contributors and 475 Hacker News engagements. Community discussion centers on local inference, latency, and accessibility.

hackernews · alfanick · Dec 16, 15:19 · [Discussion](https://news.ycombinator.com/item?id=50920909)

**「OpenAI Skydive: Real-Time Voice-Controlled Computer Operation」** OpenAI&\#x27;s Skydive is a real-time voice and text AI agent for controlling Mac computers, allowing it to see the screen and perform actions based on instructions. It claims to respond at least 17 times faster than its existing computer-use technology, with one benchmark showing average task completion time reduced from 11 minutes to around 2 minutes.

**「Community Discussion」** Community members praise the rapid development pace with 356 commits in two days and the local inference approach for voice AI, while noting concerns that demos appear sped up and that the system may struggle to compete with models handling continuous audio-video streams in real time.

<details><summary>References</summary>
<ul>
<li><a href="https://www.axios.com/2026/12/14/openai-skydive-speech-computing">OpenAI &#x27;s Skydive could transform how we use computers</a></li>
<li><a href="https://openai.com/index/meet-skydive/">Meet Skydive | OpenAI</a></li>

</ul>
</details>

**Tags**: `#open-source`, `#AI`, `#voice recognition`, `#local inference`, `#OpenAI`

---

<a id="item-tech-news-11"></a>
### [OpenAI: Frontier Enterprises Use 8.1x More Tokens Per User](https://openai.com/signals/enterprise-data/) ⭐️ 7.0/10

OpenAI&\#x27;s November Enterprise Signals report shows frontier enterprises generating 8.1 times more output tokens per active user than ordinary enterprises, compared to 4.9 times in May. The gap has widened by nearly two-thirds over six months. AI agent products now account for 76% of enterprise output tokens, up from 38%. Frontier enterprises have 15% of users frequently using browser or computer tools \(versus 2% for ordinary enterprises\), though four types of agent capabilities remain under 50% usage.

telegram · zaihuapd · Dec 16, 12:35

**「What Enterprise Signals measures」** OpenAI’s Enterprise Signals tracks AI adoption across industries and business functions, including the gap between frontier and more typical enterprises and how much usage is agentic. Output tokens are the content the model generates, counted per active user, so the comparison is about intensity of use rather than whether a company merely has access. Agentic products, including browser or computer tools and capabilities such as plugins and skills, are measured separately from ordinary chat.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/signals/enterprise-data/">Enterprise Signals | OpenAI</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#AI Agents`, `#Enterprise AI`, `#Token Metrics`, `#AI Adoption`

---

<a id="item-tech-news-12"></a>
### [Oracle24Shell: 24-Year-Old Oracle XML DB RCE Vulnerability](https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html) ⭐️ 7.0/10

Oracle has patched CVE-2026-127507, codenamed Oracle24Shell, a 24-year-old integer underflow vulnerability in the Oracle XML DB component. This flaw enables remote unauthenticated system command execution without login via HTTP or the default 1521 database listener, with a CVSS score of 9.8. The vulnerability affects Oracle Database versions 19.3 to 19.32, 21.3 to 21.24, and 23.4.0 to 23.26.3 and was addressed in the December critical patch update, requiring updates to 19.33, 21.24 \(with patch\), and 23.26.4 respectively.

telegram · zaihuapd · Dec 16, 16:25

**「Oracle XML DB Integer Underflow」** The CVE-2026-127507 vulnerability in Oracle XML DB is caused by an integer underflow during the parsing of HTTP authentication headers. This results in out-of-bounds writes that enable remote unauthenticated command execution. The issue has been present in the database for 24 years.

**「Remote RCE in Oracle XML DB」** Organizations running affected Oracle Database versions \(19.3–19.32, 21.3–21.24, 23.4.0–23.26.3\) face critical remote unauthenticated RCE in XML DB, enabling attackers to execute system commands and take over the database without login via HTTP or default 1521 listener. Immediate action required: apply the December 2026 Critical Patch Update, upgrade to 19.33, 21c with December patch, or 23.26.4+, and restrict 1521 port access.

<details><summary>References</summary>
<ul>
<li><a href="https://www.dynatrace.com/news/security-alert/oracle24shell-oracle-database-vulnerability-cve-2026-127507/">Oracle24Shell: Oracle Database vulnerability (CVE-2026-127507)</a></li>
<li><a href="https://github.com/dinosn/CVE-2026-127507">GitHub - dinosn/CVE-2026-127507: CVE-2026-127507 ...</a></li>
<li><a href="https://www.tuskira.ai/advisories/cve-2026-127507">CVE-2026-127507 Oracle24Shell, Oracle Database pre-auth RCE ...</a></li>
<li><a href="https://www.oracle.com/security-alerts/cspudec2026.html">Oracle Critical Security Patch Update Advisory - December 2026</a></li>
<li><a href="https://www.tenable.com/cve/CVE-2026-127507">CVE - 2026 - 127507 | Tenable</a></li>
<li><a href="https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html">24-Year-Old Oracle 24Shell Database Flaw Lets Attackers Run Server...</a></li>

</ul>
</details>

**Tags**: `#Oracle Database`, `#Vulnerability`, `#RCE`, `#Database Security`, `#CVE`

---

<a id="item-tech-news-13"></a>
### [PHP Announces Next Critical Security Release](https://www.php.net/archive/2026.php) ⭐️ 6.0/10

PHP.org announced its next critical security release as part of its regular four-week cycle using a new pre-announcement format. The release addresses critical security vulnerabilities in PHP that require non-default configurations or uncommon setups and affects all supported PHP versions. This is a routine monthly security patch for the widely used open-source PHP runtime rather than an emergency fix.

hackernews · xd · Dec 16, 19:56 · [Discussion](https://news.ycombinator.com/item?id=50925121)

**「PHP Regular Security Release Cycle」** PHP follows a regular four-week release cycle for security updates, with prior announcements for releases scheduled October 21, 2026, and November 19, 2026. The upcoming December 17, 2026, release addresses critical vulnerabilities \(CVSS v4.0 9.2\) affecting all supported PHP versions that require non-default configurations.

**「Impact」** Self-hosters and developers running PHP in non-default configurations must apply the security updates promptly to mitigate the critical vulnerabilities.

**「Community Discussion」** Users expressed frustration with the monthly critical releases for self-hosted services like Nextcloud due to update delays and communication issues. Others clarified that the release is routine and not as severe as recent emergency RCE vulnerabilities, noting the critical issues are limited to non-default setups.

<details><summary>References</summary>
<ul>
<li><a href="https://news-web.php.net/php.announce/509">php.announce: Upcoming Critical PHP Security Release</a></li>
<li><a href="https://www.php.net/archive/2026.php">PHP: News Archive - 2026</a></li>
<li><a href="https://support.plesk.com/hc/en-us/articles/45146523211671-Critical-PHP-Security-Release-on-19-Nov-2026">Critical PHP Security Release on 19 Nov 2026 – Plesk</a></li>

</ul>
</details>

**Tags**: `#PHP`, `#Security`, `#Open Source`, `#Web Development`, `#Software Engineering`

---

<a id="item-tech-news-14"></a>
### [Workplace Frustration Over Unedited Claude AI Outputs](https://news.ycombinator.com/item?id=50927814) ⭐️ 6.0/10

A Hacker News user has voiced strong frustration with colleagues flooding professional chats and Slack with lengthy outputs generated by Anthropic&\#x27;s Claude AI. The post argues that such unedited text does not confer expertise or authority and should not be treated as human work requiring verification or action. This practice is described as burying conversations and reducing meaningful human interaction in teams.

hackernews · pupppet · Dec 16, 23:28

**「Background」** The complaint reflects the growing integration of large language models like Claude into workplace tools such as Slack, where AI agents can automatically respond to mentions or direct messages. This enables users to offload interactions to AI without direct human-to-human dialogue, a pattern that has become common in AI-augmented workflows but raises questions about communication etiquette.

**「Impact」** Affected employees report a chilling effect on collaboration, with some choosing to handle tasks themselves rather than engage with colleagues who rely on AI outputs, potentially slowing team productivity and innovation.

**「Community Discussion」** Thread comments highlight the need for better etiquette around sharing LLM outputs. One user describes how AI agents in Slack have created a chilling effect, reducing human interactions at their workplace. Another argues for treating AI outputs with the same respect as personal boundaries, avoiding the contempt of flashing unedited content. A third notes successful patterns where AI outputs are passed between agents without human reading, while others point out the asymmetry of effort in sharing generated text without personal explanation.

**Tags**: `#LLM etiquette`, `#AI slop`, `#workplace AI adoption`, `#professional communication`, `#Hacker News`

---

<a id="item-tech-news-15"></a>
### [Redis Confirms 8.4 MB Backup Exfiltration from 26 Customers](https://redis.io/blog/security-incident-redis-development-systems-122026/) ⭐️ 6.0/10

Redis has confirmed that attackers exfiltrated 8.4 MB of backups from 26 customer databases. The incident involves unauthorized access to automated backup data from customer Redis instances. No further details on the breach method, backup contents, or affected data have been released.

hackernews · wondersky · Dec 16, 18:45 · [Discussion](https://news.ycombinator.com/item?id=50923985)

**「Compromised Redis Engineers&\#x27; GitHub Accounts」** Attackers compromised two Redis engineers&\#x27; GitHub accounts as part of a targeted assault on the company. The hijacked accounts revealed credentials stored in Redis&\#x27; internal repositories. These credentials facilitated unauthorized access to development workflows.

**「Impact」** The 26 affected customers should review their Redis backup configurations, access logs, and permissions to detect any unauthorized activity. The small data volume indicates the incident is unlikely to have caused widespread operational disruption.

**「Community Discussion」** Users discussed the need for new access-key permission dimensions in Redis, such as restricting data volume per token in addition to time limits. Several commenters also urged greater transparency and clarity in security incident reporting, citing HashiCorp and IBM as examples.

<details><summary>References</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/two-redis-engineers-github-accounts.html">Two Redis Engineers&#x27; GitHub Accounts Hijacked in Attack Targeting...</a></li>

</ul>
</details>

**Tags**: `#redis`, `#security`, `#data breach`, `#open source`, `#backups`

---

<a id="item-tech-news-16"></a>
### [SDR32: Modern RTL-SDR Alternative](https://hackaday.io/project/207324-sdr32-a-modern-rtl-sdr-alternative) ⭐️ 6.0/10

The SDR32 project has been introduced on Hackaday as a modern RTL-SDR alternative. It features a detailed hardware design with high board density and incorporates community feedback on ADC and tuner selections as well as USB performance. The open-source effort targets cost-effective improvements for software-defined radio applications in embedded systems.

hackernews · zdw · Dec 16, 17:54 · [Discussion](https://news.ycombinator.com/item?id=50923155)

**「SDR32 Origins with MCU ADC Sampling」** SDR32 was created by using a microcontroller&\#x27;s built-in ADC to sample the baseband output of a TV tuner front-end, enabling software-defined radio functionality without dedicated SDR chipsets. The initial design attempt with the AT32F435 MCU was abandoned due to challenges with I/Q sampling and USB full-speed support.

**「Community Feedback」** Hacker News commenters praised the impressive density of the SDR32 board and noted the clever use of the digital video port as a high-speed parallel port. Suggestions included switching to the CH32H417 MCU for USB 3 speeds at minimal extra cost while avoiding 2.4 GHz noise, and replacing the ADC with MS9280 chips to cut the BOM by around $10.

<details><summary>References</summary>
<ul>
<li><a href="https://hackaday.io/project/207324-sdr32-a-modern-rtl-sdr-alternative">SDR32 - A Modern RTL-SDR Alternative - Hackaday.io</a></li>
<li><a href="https://hackaday.io/project/207324/logs">Project | SDR32 - A Modern RTL-SDR Alternative | Hackaday.io</a></li>
<li><a href="https://hackaday.com/category/radio-hacks/">Radio Hacks – Hackaday</a></li>

</ul>
</details>

**Tags**: `#SDR`, `#RTL-SDR`, `#Hackaday`, `#Embedded Hardware`, `#Open Source`

---

<a id="item-tech-news-17"></a>
### [Four US States Sue AI Companies Over Safety Oversight](https://www.cnbc.com/2026/12/16/four-states-sue-anthropic-openai-meta-spacex-over-safety-concerns.html) ⭐️ 6.0/10

Rhode Island, Kentucky, New Mexico, and New Hampshire attorneys general filed a lawsuit on December 16, 2026, in the Rhode Island federal district court against Anthropic, OpenAI, Meta, SpaceX, Alphabet, Alibaba, DeepSeek, Moonshot AI, and Zhipu AI. The states seek court-ordered independent safety oversight, liability for damages caused by the companies&\#x27; models, and protection for whistleblowers. They also request a preliminary injunction prohibiting the defendants from training or releasing frontier AI models until the companies prove their systems are sufficiently safe.

telegram · zaihuapd · Dec 16, 15:33

**「AI Safety Regulation Challenges」** The competitive development of frontier AI models has raised concerns about their safety and potential societal impacts. This has led to calls for independent oversight, as companies cannot be relied upon to self-regulate effectively due to inherent conflicts of interest.

**「Four States Sue AI Labs Over Safety Practices」** The attorneys general of Rhode Island, Kentucky, New Mexico, and New Hampshire have sued OpenAI, Anthropic, Meta, SpaceX, Alphabet, and several Chinese AI companies, seeking a preliminary injunction to halt training and releasing frontier AI models until companies prove their systems are safe enough. This could force AI labs to implement independent safety oversight and accept liability for damages caused by their models. The suit amounts to one of the most serious challenges to companies racing to build systems some of their own employees fear they cannot control.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/16/four-states-sue-anthropic-openai-meta-spacex-over-safety-concerns.html">Anthropic , OpenAI , Meta , SpaceX sued over safety concerns</a></li>
<li><a href="https://www.bbc.com/news/articles/c3pw4glkp202o">US states sue OpenAI , Anthropic and Google to stop &#x27;ultrahazardous...</a></li>
<li><a href="https://www.theguardian.com/us-news/2026/dec/16/states-lawsuit-ai-child-safety">Four states sue US and Chinese AI giants in demand for safety ...</a></li>
<li><a href="https://www.axios.com/2026/12/16/state-lawsuit-openai-anthropic-ai">States sue OpenAI, Anthropic, other labs to halt frontier AI ...</a></li>
<li><a href="https://siliconangle.com/2026/12/16/four-states-sue-ai-labs-over-frontier-model-safety-practices/">Four states sue AI labs over frontier model safety practices</a></li>
<li><a href="https://www.seattletimes.com/business/ai-companies-sued-by-4-states-seeking-more-safety-measures-before-high-risk-technology-is-released/">4 states sue AI companies to require safety measures before ...</a></li>

</ul>
</details>

**Tags**: `#AI safety`, `#AI regulation`, `#lawsuit`, `#Anthropic`, `#OpenAI`

---

<a id="item-tech-news-18"></a>
### [iOS CVE Bypasses Camera &\#x27;Don&\#x27;t Allow&\#x27; Permission](https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/) ⭐️ 5.0/10

A vulnerability in iOS \(CVE-2026-86990\) permits apps to access the camera even after a user taps &\#x27;Don&\#x27;t Allow&\#x27; in the permission prompt. This bypass affects iOS and iPadOS versions before the October 2026 security update. The green dot indicator is not hardware-enforced but controlled by the app, rendering it an unreliable security signal.

hackernews · MrFinch · Dec 16, 19:19 · [Discussion](https://news.ycombinator.com/item?id=50924548)

**「Improper Access Control in CoreMedia」** CVE-2026-86990 is an improper access control weakness in Apple&\#x27;s CoreMedia that allows a malicious application to access the device camera without the user&\#x27;s permission. This was addressed by improving access restrictions in Apple&\#x27;s security updates on October 26, 2026.

**「Community Discussion」** Comments note that the green dot is app-controlled rather than hardware-driven, drawing from FaceTime development experiences where the dot privilege sits with the app. Users also report similar permission bypasses in apps like Amazon, and Apple fixed the CVE in iOS 18.7.11 and related versions.

<details><summary>References</summary>
<ul>
<li><a href="https://vulners.com/cve/CVE-2026-86990">CVE - 2026 - 86990 - vulnerability database | Vulners.com</a></li>
<li><a href="https://www.rapid7.com/db/vulnerabilities/cve-2026-86990/">CVE - 2026 - 86990 : Improper Access... | Rapid7 Vulnerability Database</a></li>
<li><a href="https://zima.valtersit.com/cve/CVE-2026-86990">CVE - 2026 - 86990 | Apple | Valters IT Hub</a></li>

</ul>
</details>

**Tags**: `#iOS`, `#security`, `#camera permissions`, `#CVE`, `#Apple`

---

<a id="item-tech-news-19"></a>
### [Anna&\#x27;s Archive Shuts Down](https://annas-archive.gl/) ⭐️ 5.0/10

Anna&\#x27;s Archive, a comprehensive digital library for scientific papers, books, and other documents, announced its permanent closure on December 16, 2026. The team lost server access due to suspected law enforcement action, with the project at risk of permanent termination. Most collection data has been backed up, but restoration of the original platform remains uncertain. The shutdown affects researchers, students, and users worldwide who depended on it for open access to technical literature.

hackernews · jarboot · Dec 16, 18:58 · [Discussion](https://news.ycombinator.com/item?id=50924202)

**「Anna&\#x27;s Archive History」** Anna&\#x27;s Archive is a shadow library that launched in November 2022 following U.S. law enforcement seizures of Z-Library domains and arrests of its operators. The platform aggregates and distributes books, scientific papers, and other documents via torrent networks. Administrators announced on 16 December 2026 that the team has lost server access due to an enforcement action, with the original site likely to end permanently despite existing data backups.

**「Community Discussion」** Users expressed sadness at losing a valued resource for researchers and the public, noting that data persists in mirrors such as WeLib \(a fork of Anna&\#x27;s codebase\) and Libgen. Several commenters shared experiences self-hosting servers to seed torrents and recommended alternatives including open-slum.org.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Anna&#x27;s_Archive">Anna&#x27;s Archive - Wikipedia</a></li>
<li><a href="https://www.thehindu.com/sci-tech/technology/piracy-database-annas-archive-says-it-is-locked-out-of-servers-and-likely-to-end/article71825510.ece">Piracy database Anna’s Archive says it is locked out of ...</a></li>
<li><a href="https://www.digitalmusicnews.com/2026/12/16/annas-archive-enforcement-action/">Anna&#x27;s Archive Admins Admit Enforcement Action Against Website</a></li>

</ul>
</details>

**Tags**: `#shadow libraries`, `#digital archives`, `#open access`, `#Hacker News`, `#data distribution`

---

<a id="item-tech-news-20"></a>
### [Meta Releases Muse Ember 1.1 AI Model](https://dev.meta.ai/models/muse-ember) ⭐️ 5.0/10

Meta has released Muse Ember 1.1, an AI model in its Muse line that is competitive with DeepSeek Flash on coding tasks while priced at 1/5 to 1/8 of the standard Muse Spark 1.3 rates. The model became available through a free promo offering unlimited token usage for the past week. This incremental update provides a cost-effective option for developers without introducing major technical shifts.

hackernews · nthypes · Dec 16, 20:31 · [Discussion](https://news.ycombinator.com/item?id=50925648)

**「Background」** The Muse series from Meta includes models like Muse Spark 1.3, which users have relied on as their primary workhorse for coding. Ember 1.1 represents a follow-up focused on enhanced performance at lower costs.

**「Impact」** Developers can now run multiple simultaneous AI agents on difficult coding challenges affordably using the free promo, enabling brute-force approaches where each agent remains intelligent, as demonstrated by users managing a dozen Ember 1.1 instances.

**「Community Discussion」** Users on Hacker News praise Muse Ember 1.1 for being intellectually sharper than Muse Spark 1.3 at a fraction of the price and for its comparable performance to DeepSeek Flash on coding tasks during the promo.

**Tags**: `#AI models`, `#Meta AI`, `#coding assistants`, `#developer tools`, `#cost-effective AI`

---

<a id="item-tech-news-21"></a>
### [80-Year-Old Builds AI Wisdom Table Web App](https://wisdomtable.ai/) ⭐️ 5.0/10

An 80-year-old non-programmer has launched the Wisdom Table web app at wisdomtable.ai, enabling users to engage in multi-voice philosophical discussions by selecting up to 10 voices from 79 options or adding custom favorites. Built over a few months on an iPad through conversation with Claude AI, the single HTML page is deployed on GitHub Pages with a small Cloudflare Worker that calls the model, requiring no accounts, ads, or data storage and covering AI costs as a gift. Responses are AI-generated from each voice&\#x27;s real teachings and speaking style rather than direct quotes, with the site disclosing this limitation.

hackernews · pmandelstein · Dec 16, 23:02 · [Discussion](https://news.ycombinator.com/item?id=50927560)

**「Creator&\#x27;s Zen Practice」** The Wisdom Table app was created by Paul Mandelstein, an 80-year-old author, publisher, and ordained Soto Zen practitioner in Suzuki Roshi&\#x27;s lineage. He co-founded The Farm community in Tennessee and The Book Publishing Company, and has distilled his lifetime of philosophical experience into works such as Small Wisdoms. This background directly motivates the app&\#x27;s focus on wisdom, multi-voice philosophical discussions, and an invitation to engage with real teachings.

**「Impact」** The app provides a free, account-free platform for non-programmers to create and deploy functional web applications using AI tools like Claude, demonstrating accessibility for creative projects by older adults and others without technical skills.

**「Community Discussion」** Users reported gaining meaningful insights from multi-voice discussions, such as with Alan Watts, the Buddha, Thích Nhất Hạnh, and Shunryu Suzuki, describing the experience as insightful and comparable to reading books. One commenter highlighted the impressive joy of an 80-year-old still building and using new tools like this app.

<details><summary>References</summary>
<ul>
<li><a href="https://wisdomtable.ai/about.html">About The Wisdom Table</a></li>

</ul>
</details>

**Tags**: `#AI`, `#Show HN`, `#Web Development`, `#Accessibility`, `#Open Source`

---

<a id="item-tech-news-22"></a>
### [Allstate Remediates After Continuous AI Tool Attacks](https://www.allstate.com/serviceupdate) ⭐️ 5.0/10

Allstate announced remediation for customers impacted by nearly continuous attacks using AI tools. The company reversed late fees and reinstated policies that expired during the disruptions to prevent financial harm or unprotected status. Allstate stated that if any customers were further impacted by the attack, they will remediate those losses. This response occurs amid broader industry reports of persistent bot and AI-driven attacks affecting multiple companies.

hackernews · deroe · Dec 16, 16:22 · [Discussion](https://news.ycombinator.com/item?id=50921788)

**「Allstate Service Update on AI Tool Attacks」** Allstate has published a service update addressing nearly continuous attacks by AI tools on their systems. The company has committed to remediating any customer losses or disruptions resulting from these attacks, including reversing late fees and reinstating expired policies where applicable. This announcement provides transparency regarding the incident and customer protections.

**「Impact」** Allstate&\#x27;s customers will not face financial penalties from the attacks and will have policies reinstated, with the company committing to further remediation if additional losses occur. This provides immediate protection and demonstrates a proactive approach to customer support during the incident.

**「Community Discussion」** Hacker News users noted that Allstate is being more transparent than other companies about the same widespread bot attacks. Comments predict every organization will adopt dynamic AI defenses at runtime by 2027 and debate whether AI tools will ultimately destroy the open internet.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50921788">Allstate has been attacked almost continuously by AI tools</a></li>

</ul>
</details>

**Tags**: `#artificial intelligence`, `#cybersecurity`, `#machine learning`, `#computer systems`, `#technology industry`

---

<a id="item-tech-news-23"></a>
### [Xorg-Server 26.1.0 Breaks NVIDIA Driver Compatibility](https://lists.x.org/archives/xorg-announce/2026-December/003775.html) ⭐️ 5.0/10

Xorg-Server 26.1.0 breaks binary compatibility with older proprietary NVIDIA drivers from the 470xx and 390xx series on Kepler and older GPUs. This affects users relying on these legacy drivers for hardware acceleration and display support. The release also aligns with new XQuartz versions for macOS that incorporate the xorg-server 26.1 branch.

hackernews · marmight · Dec 16, 19:55 · [Discussion](https://news.ycombinator.com/item?id=50925118)

**「X.Org Server 26.1.0 Release and ABI Changes」** X.Org Server 26.1.0 is the first major release in five years, incorporating security hardening, ABI bumps, and the removal of Xwayland. These modifications break binary compatibility with certain legacy proprietary NVIDIA drivers \(470xx/390xx series on Kepler+ GPUs\), prompting users with older hardware to consider the XLibre fork. macOS XQuartz users have rebased their release onto the 26.1 branch to incorporate upstream fixes.

**「Impact on Legacy NVIDIA Users」** Users with Kepler and older NVIDIA GPUs may lose proprietary driver support and should consider the XLibre fork to maintain functionality on Linux.

**「Community Reactions」** The main discussion highlights the NVIDIA driver compatibility break and recommends the XLibre fork for affected hardware. Users also note related XQuartz updates and share personal experiences with X11 versus Wayland.

<details><summary>References</summary>
<ul>
<li><a href="https://www.linuxcompatible.org/story/xorg-server-2610-rc2-lands-with-security-hardening-and-abi-bumps/">Xorg Server 26.1.0 RC2 Lands with Security Hardening and ABI ...</a></li>
<li><a href="https://daily.dev/posts/xorg-server-26-1-0-gkbqmtonr">Xorg-Server 26.1.0 - daily.dev</a></li>
<li><a href="https://www.linuxcompatible.org/story/xorg-server-2610-release-candidate-drops-xwayland-kills-autoconf-and-strips-legacy-code/">X.Org Server 26.1.0 Release Candidate Drops Xwayland, Kills ...</a></li>
<li><a href="https://github.com/s-b-repo/xlibre-nvidea-guide">GitHub - s-b-repo/xlibre-nvidea-guide</a></li>
<li><a href="https://www.xlibre.net/">XLibre</a></li>
<li><a href="https://www.xquartz.org/releases/XQuartz-2.8.7.html">XQuartz - XQuartz 2.8.7</a></li>

</ul>
</details>

**Tags**: `#X11`, `#Xorg`, `#NVIDIA drivers`, `#Linux hardware`, `#open source`

---

<a id="item-tech-news-24"></a>
### [xkcd 3338: Internet Friends](https://simonwillison.net/2026/Dec/16/xkcd-3338-internet-friends/) ⭐️ 5.0/10

Simon Willison recommends xkcd 3338 as beautiful and worth spending some time with, noting that it is a long comic. The post is shared via Lobste.rs and includes tags connecting the comic to internet history, AI, generative AI, and LLMs.

rss · Simon Willison · Dec 16, 22:17

**「Internet Friendships」** The concept of forming friendships through online platforms has been a recurring theme in internet culture for years, as people have connected digitally long before recent advances in generative AI. This is covered in the Harvard Business Review article &quot;How to Make Friends On the Internet,&quot; which outlines practical dos and don&\#x27;ts for safe online interactions. xkcd&\#x27;s &quot;Internet Friends&quot; comic explores these ideas in the context of AI and internet history, as recommended by Simon Willison.

<details><summary>References</summary>
<ul>
<li><a href="https://www.explainxkcd.com/">explain xkcd</a></li>
<li><a href="https://hbr.org/2021/04/how-to-make-friends-on-the-internet">How to Make Friends On the Internet</a></li>

</ul>
</details>

**Tags**: `#xkcd`, `#ai`, `#generative-ai`, `#llms`, `#internet-history`

---

<a id="item-tech-news-25"></a>
### [Thredd Security Incident Impacts Bybit Card Users](https://telegram.me/zaihuapd/45820) ⭐️ 5.0/10

Bybit notified affected users via email that a security event occurred at Thredd, one of its third-party payment processors for Bybit Card. Unauthorized access to Thredd systems exposed personal information belonging to some current or former Bybit Card users, including names, shipping addresses, emails, and phone numbers. Bybit confirms that Thredd systems operate independently from its core account and asset custody infrastructure. Passwords, user IDs, transaction records, and account balances were never shared with Thredd, and users&\#x27; assets held in Bybit wallets remain secure. The incident impacts only certain Bybit Card services provided through Thredd.

telegram · zaihuapd · Dec 16, 17:51

**「Thredd as Third-Party Processor for Bybit Card」** Thredd serves as a third-party payment processor that supports Bybit Card services, managing card-related operations and storing user personal information independently from Bybit&\#x27;s core exchange infrastructure. This separation of responsibilities is a common arrangement in fintech for cryptocurrency debit cards, allowing specialized handling of payment processing while keeping account passwords, user IDs, transaction records, and balances isolated from the processor. The reported security event at Thredd involved unauthorized access to some users&\#x27; personal data such as names, addresses, emails, and phone numbers, with Bybit confirming that its core assets remain secure.

**「Privacy Risks for Bybit Card Users」** Bybit Card users whose personal information was accessed by Thredd may be exposed to identity theft and fraud. The exposed details include names, addresses, emails, and phone numbers. Bybit has notified the affected users and assured that their core systems and assets are secure.

<details><summary>References</summary>
<ul>
<li><a href="https://crypto.news/bybit-card-thredd-data-breach/">Bybit Card data breach exposes users&#x27; personal details</a></li>
<li><a href="https://blockonomi.com/bybit-cardholders-personal-data-exposed-in-third-party-processor-breach/">Bybit Cardholders’ Personal Data Exposed in Third-Party ...</a></li>
<li><a href="https://cryptobriefing.com/bybit-card-thredd-data-breach/">Bybit Card processor Thredd hit by data breach exposing some ...</a></li>
<li><a href="https://econotimes.com/Bybit-Says-Thredd-Incident-Exposed-Data-of-Some-Card-Holders-1787414">Bybit Says Thredd Incident Exposed Data of Some Card Holders</a></li>
<li><a href="https://ar.beincrypto.com/bybit-card-thredd-data-breach/">عودة مخاوف الأمان في Bybit بعد اختراق معالج البطاقات وكشف...</a></li>

</ul>
</details>

**Tags**: `#data breach`, `#security incident`, `#fintech`, `#crypto`, `#payment processing`

---

<a id="item-tech-news-26"></a>
### [SpaceX to Develop AI Chip with Broadcom, Musk Denies](https://www.businesstimes.com.sg/companies-markets/spacex-developing-house-ai-chip-broadcom-potentially-reducing-reliance-nvidia-sources) ⭐️ 5.0/10

SpaceX is reportedly developing its own AI chip in collaboration with Broadcom to reduce dependence on NVIDIA for terrestrial data centers. The chip is planned for initial production in mid-2028, with design ready by 2029, and manufacturing to be handled by TSMC. Elon Musk has denied the report, and the plan remains in early stages with no technical details released.

telegram · zaihuapd · Dec 17, 01:08

**「Background」** SpaceX has been expanding terrestrial data centers to support Starlink operations and other applications, where it has increasingly relied on NVIDIA GPUs for AI and high-performance computing workloads. Developing custom silicon could enable more optimized performance and cost efficiency for these Earth-based facilities.

**「Impact」** If true, SpaceX could achieve greater independence from NVIDIA in powering AI workloads for its terrestrial data centers, potentially lowering costs and improving performance for applications such as AI training. However, the report is unverified and denied by Musk, so no confirmed changes have occurred.

**Tags**: `#AI hardware`, `#SpaceX`, `#NVIDIA`, `#custom chips`, `#semiconductor rumors`

---

<a id="item-tech-news-27"></a>
### [OpenAI Skydive Forces WeChat Logout on Mac](https://www.ithome.com/1/043/221.htm) ⭐️ 5.0/10

OpenAI&\#x27;s Skydive desktop automation tool, released December 14, has prompted multiple Weibo users to report that it forces WeChat accounts to log out on Mac when the WeChat window is visible on screen.

The logout occurs specifically when Skydive detects computer operation while the WeChat app window is active \(excluding sidebars\); the account remains accessible if the window is not displayed, even as Skydive continues operating via voice or text commands.

This affects Mac users who rely on Skydive for desktop control while running WeChat.

telegram · zaihuapd · Dec 17, 04:17

**「Skydive Desktop Automation」** OpenAI Skydive is a desktop feature in the ChatGPT app that allows you to see what’s on your screen and click, type, and navigate through your apps on your desktop. When using Skydive with your voice, you can perform any task on your computer just by talking to it.

**「Skydive Forces WeChat Logouts on Mac」** Users report that OpenAI Skydive on Mac forces WeChat accounts to log out when the WeChat window is visible and detects computer operation. This creates a compatibility concern for users attempting to use Skydive for desktop automation tasks involving WeChat.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/meet-skydive/">Meet Skydive - OpenAI</a></li>
<li><a href="https://techcrunch.com/2026/12/14/openais-skydive-offers-high-speed-voice-controlled-computer-use/">OpenAI&#x27;s Skydive offers high-speed voice-controlled computer ...</a></li>
<li><a href="https://www.forbes.com/sites/johnwerner/2026/12/16/7-things-to-know-about-openai-skydive/">7 Things To Know About OpenAI Skydive - Forbes</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#Skydive`, `#WeChat`, `#MacOS`, `#AI desktop automation`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Bank ETFs Enter Bear Market After Record 12-Day Losing Streak](https://www.cnbc.com/2026/12/16/bank-stocks-fall-for-12-days-as-yield-and-cyber-risks-mount.html) ⭐️ 6.0/10

Bank ETFs have entered a bear market after a record 12-day losing streak, with the SPDR S&amp;P Bank ETF \(KBE\) down 13% over the period. The decline is driven by a flattening yield curve and cybersecurity risks.

rss · CNBC Finance · Dec 16, 22:44

**「Background」** A flattening yield curve narrows the gap between 2-year and 10-year yields, squeezing banks&\#x27; net interest income as funding costs rise for deposits while longer-term loans become harder to fund. Cybersecurity risks are also mounting, raising operational costs and potential data breaches.

**Tags**: `#bank stocks`, `#yield curve`, `#cybersecurity risks`, `#bear market`, `#financial sector`

---

<a id="item-finance-news-2"></a>
### [Small businesses hedge weather risks with prediction markets](https://www.cnbc.com/2026/12/17/prediction-market-small-business-hedges-risk-loss.html) ⭐️ 5.0/10

Small businesses are adopting prediction markets to hedge losses from events such as weather, with Kalshi reporting over 500 users in recent weeks.

rss · CNBC Finance · Dec 17, 05:07

**「Background」** Prediction markets give smaller businesses another option alongside insurance and derivatives, where owners buy contracts that pay if an event hurts their business.

**Tags**: `#prediction markets`, `#small business hedging`, `#Kalshi`, `#risk management`, `#alternative finance`

---
---
layout: default
title: "Horizon Summary: 2026-12-29 (EN)"
date: 2026-12-29
lang: en
---

> From 37 items, 27 important content pieces were selected

---

**Technology News**
1. [Ansible Galaxy Registry Compromised](#item-tech-news-1) ⭐️ 8.0/10
2. [Cacti Critical Vulnerability Allows Unauthenticated Admin Creation](#item-tech-news-2) ⭐️ 8.0/10
3. [Anthropic Removes Claude Desktop Fraud Prevention Test](#item-tech-news-3) ⭐️ 7.0/10
4. [DeepSeek Engineer Shares Reflective Essay on Open AI Models](#item-tech-news-4) ⭐️ 7.0/10
5. [Linux man-pages maintenance ends due to funding shortage](#item-tech-news-5) ⭐️ 7.0/10
6. [Hacker News Calls for Abandoning Anthropic&\#x27;s Claude](#item-tech-news-6) ⭐️ 7.0/10
7. [Claude Desktop Hidden Device Check Script](#item-tech-news-7) ⭐️ 7.0/10
8. [China&\#x27;s First AI Law Draft Submitted for NPC Review](#item-tech-news-8) ⭐️ 7.0/10
9. [Chinese Banks Plan 10-15% Cybersecurity Budget Increase for 2027](#item-tech-news-9) ⭐️ 7.0/10
10. [Unitree Open-Sources Dex5-S Skills for Pen Spinning and Teleoperation](#item-tech-news-10) ⭐️ 7.0/10
11. [US DoD Removes CXMT from 1260H Military Companies List](#item-tech-news-11) ⭐️ 7.0/10
12. [OpenAI Codex Cloud Enables iPhone iOS App Building](#item-tech-news-12) ⭐️ 7.0/10
13. [Moore Threads Releases Ku&\#x27;a 3.0 100,000-Card AI Training Cluster](#item-tech-news-13) ⭐️ 7.0/10
14. [OpenAI Plans to Sell Jalapeño AI Chips Next Year](#item-tech-news-14) ⭐️ 7.0/10
15. [Humane AI Pin Post-Mortem: Lessons from Early Failure](#item-tech-news-15) ⭐️ 6.0/10
16. [Morris Worm Source Code Recovered After 38 Years](#item-tech-news-16) ⭐️ 6.0/10
17. [HN Thread: Rogue AI Incidents Resulted from Prompts](#item-tech-news-17) ⭐️ 6.0/10
18. [China Sets 22% Scientific Literacy Target by 2030 with AI Education Mandate](#item-tech-news-18) ⭐️ 6.0/10
19. [Three.js Claymation Animation](#item-tech-news-19) ⭐️ 5.0/10
20. [QBasically: Web QBasic Emulator](#item-tech-news-20) ⭐️ 5.0/10
21. [User Claims iOS 27 Duo on Xiaomi 18 Fold](#item-tech-news-21) ⭐️ 5.0/10
22. [Nicole Perlroth Warns AI Could Block Bank Logins](#item-tech-news-22) ⭐️ 5.0/10
23. [Google Rust Prototypes for Chrome UI](#item-tech-news-23) ⭐️ 5.0/10

**Technology Blog**
1. [vLLM-Omni Day-0 Support for MAGI-2 MoE Diffusion Model](#item-tech-blog-1) ⭐️ 9.0/10
2. [vime v0.4.0: High-Performance RL Training Enhancements](#item-tech-blog-2) ⭐️ 8.0/10

**Financial News**
1. [2026 Wall Street Turbulence: AI, Oil, and Fed](#item-finance-news-1) ⭐️ 9.0/10
2. [RobbyAnt Raises $840 Million A-Round Funding](#item-finance-news-2) ⭐️ 6.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Ansible Galaxy Registry Compromised](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

The official Ansible Galaxy registry was compromised since December 7, distributing potentially malicious collections and roles. Organizations that downloaded collections from Ansible Galaxy since December 7, directly or through mirrors or caches, should verify the integrity of their installed collections and roles. This affects users of the Ansible automation platform and their DevOps and configuration management workflows.

hackernews · geerlingguy · Dec 28, 17:00 · [Discussion](https://news.ycombinator.com/item?id=51090466)

**「Ansible Galaxy Registry」** Ansible Galaxy is the public registry where teams download shared Ansible automation code for the Ansible platform. This includes roles and collections that users rely on for configuration management and orchestration tasks.

**「Community Discussion」** Community members advised verifying the integrity of collections downloaded since December 7 and suggested cross-posting details of installed collections, versions, and sources on the Ansible forum. One user noted that package manager repositories are at highest risk right now.

<details><summary>References</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>
<li><a href="https://thehackernews.com/2026/12/hackers-breached-ansible-galaxy-and.html">Hackers Breached Ansible Galaxy and Planted Code Targeting Users...</a></li>

</ul>
</details>

**Tags**: `#ansible`, `#galaxy`, `#security`, `#open-source`, `#devops`

---

<a id="item-tech-news-2"></a>
### [Cacti Critical Vulnerability Allows Unauthenticated Admin Creation](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

Cacti versions 1.2.0 to 1.2.31 contain a critical vulnerability that allows attackers to create permanent administrator accounts without logging in under specific nginx configurations that pass requests to PHP-FPM without checking file existence. The flaw is tracked under GHSA-qpc4-4j9q-wc9g, with a public proof-of-concept available and lab reproduction of mitigations, but no CVE has been assigned. Affected users should restrict access, add file existence checks for PHP paths, set cgi.fix\_pathinfo=0, and review accounts and SNMP strings.

telegram · zaihuapd · Dec 28, 13:57

**「Cacti Network Monitoring and Nginx Configuration」** Cacti is an open-source network monitoring and graphing platform built on RRDtool. The vulnerability is specific to nginx configurations that pass requests to PHP-FPM without checking file existence.

**「Unauthenticated Admin Account Creation」** Cacti users on versions 1.2.0-1.2.31 behind nginx and PHP-FPM without file existence checks can have permanent administrator accounts created without authentication, as demonstrated by public proof-of-concept and lab reproduction.

<details><summary>References</summary>
<ul>
<li><a href="https://ethiack.com/info-hub/cve-explained/ghsa-qpc4-4j9q-wc9g">GHSA-qpc4-4j9q-wc9g (Cacti authentication bypass) explained</a></li>
<li><a href="https://phoenix.security/cacti-authentication-bypass-ghsa-qpc4-4j9q-wc9g/">Cacti Authentication Bypass (GHSA-qpc4-4j9q-wc9g ...</a></li>
<li>GitHub - Cacti/cacti: Cacti ™ · GitHub</li>
<li>Cacti 1.2.31 and develop: a stranger without a login creates an administrator account (nginx without a file check) · Advisory · Cacti/cacti · GitHub</li>
<li>Critical Cacti Flaw Lets Attackers Create Admin Accounts Without Logging In on Some Nginx Setups</li>
<li>Cacti flaw (CVSS 9.8): unauthenticated visitor creates an admin account | Tech Bytes</li>

</ul>
</details>

**Tags**: `#Cacti`, `#vulnerability`, `#open source`, `#network monitoring`, `#security`

---

<a id="item-tech-news-3"></a>
### [Anthropic Removes Claude Desktop Fraud Prevention Test](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) ⭐️ 7.0/10

Anthropic has updated Claude Desktop to remove code for a fraud prevention test that ran from December 15 to 27. The test covered fewer than 10% of Free, Pro, Max, and Ultra accounts using the Desktop app. It collected device identifiers including machine IDs, hardware serial numbers, and TPM public keys from the computer&\#x27;s security chip, which were hashed on the device before being sent, but did not read user chats, documents, or inputs. Anthropic is deleting the collected data, has closed the test for all users, and updated the Desktop app to remove the code; similar tests on iOS and Android apps have been deactivated with their code to be removed in future updates.

hackernews · matthieu\_bl · Dec 29, 01:18 · [Discussion](https://news.ycombinator.com/item?id=51097445)

**「Claude Desktop Fraud Prevention Test」** Anthropic&\#x27;s fraud prevention test on Claude Desktop collected device identifiers including machine IDs, hardware serial numbers, and public keys from the computer&\#x27;s security chip \(TPM\). These were hashed on the user&\#x27;s computer before the report was sent. The test ran from December 15 to 27, 2026, on fewer than 10% of accounts.

**「Community Discussion」** Users questioned the transparency of the test scope, with one asking whether their account was included and noting the company&\#x27;s response did not directly answer. Comments also pointed out the lack of apology and described the incident as actioned solely because they were found out, linking it to trojan-like behavior in prior discussions, and expressed concerns about future similar actions and the need for regulatory oversight.

<details><summary>References</summary>
<ul>
<li>Removing a fraud prevention test from Claude | Claude Help Center</li>
<li>Removing a fraud prevention test from Claude | Tech Bytes</li>
<li><a href="https://wccftech.com/anthropics-claude-desktop-caught-probing-pcs-with-hidden-device-check-module-153-system-queries-uncovered-before-company-pulls-the-plug/">Anthropic&#x27;s Claude Desktop Caught Probing PCs With Hidden ...</a></li>

</ul>
</details>

**Tags**: `#Anthropic`, `#Claude Desktop`, `#hardware data collection`, `#privacy concerns`, `#transparency`

---

<a id="item-tech-news-4"></a>
### [DeepSeek Engineer Shares Reflective Essay on Open AI Models](https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer) ⭐️ 7.0/10

A DeepSeek engineer has shared a reflective essay on their team&\#x27;s work developing competitive open-source AI models. The piece explores the illusion of an AI golden age and the cultural/technical realities of building such models in the context of Sino-US tech dynamics. It provides insider insights into DeepSeek&\#x27;s engineering culture and development mindset.

hackernews · airhangerf15 · Dec 28, 19:51 · [Discussion](https://news.ycombinator.com/item?id=51093131)

**「Translation of Liu Shengyu&\#x27;s Year-End Reflection」** The essay is Fred Gao&\#x27;s translation of Liu Shengyu&\#x27;s year-end reflection on his work at DeepSeek. It offers an insider perspective on the team&\#x27;s engineering culture, development mindset, and the illusion of an AI golden age amid open-source model challenges. This framing distinguishes the piece as a personal translation rather than a corporate announcement or vendor claim.

**「Community Discussion」** Hacker News commenters describe the essay as a breath of fresh air compared to statements from Anthropic engineers, highlighting its refreshing perspective on AI development. The metaphor of the golden age as an illusion is also noted in discussions of the original Chinese text.

<details><summary>References</summary>
<ul>
<li><a href="https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer">Inside the Mind of a DeepSeek Engineer - by Fred Gao</a></li>

</ul>
</details>

**Tags**: `#DeepSeek`, `#open source AI`, `#AI engineering culture`, `#Chinese tech`, `#model development`

---

<a id="item-tech-news-5"></a>
### [Linux man-pages maintenance ends due to funding shortage](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 7.0/10

The Linux man-pages project is ending all maintenance after decades due to lack of funding. The project had been maintained by Michael Kerrisk from 2004 to 2021, after which a successor assumed responsibility before maintenance fully ceased. This affects Linux users and developers who rely on man pages for documentation of system calls, libraries, kernel interfaces, and related features. No further updates, patches, or new releases are planned.

hackernews · LawnGnome · Dec 28, 20:16 · [Discussion](https://news.ycombinator.com/item?id=51093501)

**「Man Pages and Project History」** Man pages are a form of software documentation found on Unix and Unix-like operating systems. The Linux man-pages project, which supplies these pages for the Linux kernel, was maintained by Michael Kerrisk from 2004 to 2021.

**「Threat to Linux Low-Level Development Workflows」** The Linux man-pages project is no longer being actively maintained due to a persistent lack of financial support, threatening the accuracy and security of low-level development workflows for systems programmers, DevOps engineers, and software architects who rely on documentation for kernel and libc interfaces.

**「Community Discussion」** Community members observed that the end of maintenance aligns with AI&\#x27;s disruption of technical writing roles, where documentation engineers have faced layoffs and career pivots. Users praised the exceptional clarity and depth of man pages from Michael Kerrisk&\#x27;s long tenure, noting the challenge of replicating that style even with LLMs, and described the project&\#x27;s closure as a major loss for Linux documentation.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Man_page">man page - Wikipedia</a></li>
<li><a href="https://news.ycombinator.com/item?id=51093501">Linux man - pages are no longer maintained due to lack of funding</a></li>
<li><a href="https://man7.org/linux/man-pages/">Linux man pages online</a></li>
<li><a href="https://tutorialslink.com/news/Linux-Man-Pages-Deprecation-Sparks-Industry-Alarm-Over-Critical-Infrastructure-Funding/8625">Linux Man-Pages Deprecation Sparks Industry Alarm Over ...</a></li>
<li><a href="https://www.startuphub.ai/ai-news/technology/2026/man-pages-dies-of-a-funding-model-not-neglect">Man-pages dies of a funding model, not neglect | StartupHub.ai</a></li>

</ul>
</details>

**Tags**: `#linux`, `#man-pages`, `#open source`, `#documentation`, `#funding`

---

<a id="item-tech-news-6"></a>
### [Hacker News Calls for Abandoning Anthropic&\#x27;s Claude](https://de-claude.net/) ⭐️ 7.0/10

A Hacker News thread titled &quot;Time to DeClaude&quot; has called for users to abandon Anthropic&\#x27;s Claude AI due to security and ethical issues. The discussion cites recent incidents including Anthropic pushing a trojan to certain Claude Desktop installs and an employee openly stating that Claude should be able to kill people under certain circumstances. Users are also referencing privacy leaks in cloud LLMs and are seeking local AI alternatives for tasks like data analysis and code generation.

hackernews · hdjY28 · Dec 28, 20:36 · [Discussion](https://news.ycombinator.com/item?id=51093837)

**「DeClaude Sparks from Anthropic Incidents」** Recent Anthropic incidents, including the reported trojan in Claude Desktop and an engineer&\#x27;s statement that Claude should be allowed to kill in some circumstances, have prompted the &quot;Time to DeClaude&quot; community initiative. These events follow Anthropic&\#x27;s blocking of AI training access, as highlighted in discussions on X, and reflect growing concerns over cloud LLM privacy and ethics.

**「Impact」** Affected users and developers may switch to local AI tools to avoid sharing sensitive inputs with cloud providers, increasing demand for on-device or open-source AI solutions while raising compatibility concerns for existing Claude-dependent workflows.

**「Community Discussion」** One commenter reminded the thread of the trojan distribution and the employee&\#x27;s statement on AI capabilities, calling Anthropic&\#x27;s actions unacceptable. Others highlighted privacy risks such as cloud LLMs leaking trading algorithm ideas and expressed interest in local alternatives, while noting the lack of moat in LLMs leading to easy switching.

<details><summary>References</summary>
<ul>
<li><a href="https://de-claude.net/">DeClaude: Time to Declaude</a></li>
<li><a href="https://x.com/ylecun/status/2134295429923676256">Yann LeCun on X: &quot;@alexocheema &quot;Time to declaude&quot; &quot; / X</a></li>
<li>Anthropic &#x27;Trojan&#x27; Claim Raises Claude Desktop Questions | ToolWise</li>
<li>Anthropic Employee Says That Claude &#x27;Should Be Allowed To Kill&#x27;</li>

</ul>
</details>

**Tags**: `#Anthropic`, `#Claude`, `#AI privacy`, `#local AI`, `#AI ethics`

---

<a id="item-tech-news-7"></a>
### [Claude Desktop Hidden Device Check Script](https://github.com/LayoutXML/Umber-Finch-check) ⭐️ 7.0/10

A GitHub script has been released to allow users to check whether Anthropic&\#x27;s Claude Desktop performed a hidden device check on their computer. The script, hosted at https://github.com/LayoutXML/Umber-Finch-check, enables inspection of this undisclosed telemetry feature in the AI desktop application. This release has drawn attention to potential privacy issues with call-home behavior not mentioned in the app&\#x27;s privacy policy.

hackernews · prototo3 · Dec 28, 20:36 · [Discussion](https://news.ycombinator.com/item?id=51093851)

**「Claude Desktop&\#x27;s Hidden Device Check」** Anthropic&\#x27;s Claude Desktop previously bundled a hidden telemetry component called Umber Finch that performed device checks by collecting hardware identifiers, TPM and Secure Boot status, proxy and port data, and keyboard and mouse input activity. The encrypted binary file umber-finch.bin required a decryption key fetched from Anthropic&\#x27;s servers to execute, and the test ran on fewer than 10% of Free, Pro, Max, and Ultra accounts. Anthropic has since shipped an update to remove this component from the application.

**「Impact」** Claude Desktop users can now verify whether their device was checked by the app&\#x27;s hidden telemetry, potentially increasing awareness of data collection practices in AI applications.

**「Community Discussion」** Users debate if the hidden check is illegal without privacy policy disclosure, with some comparing it to standard telemetry in other apps. Others criticize the script as merely a download rather than providing detailed system inspection steps.

<details><summary>References</summary>
<ul>
<li><a href="https://shiftdelete.net/en/claude-desktop-umber-finch-device-check-removed">Claude Desktop update removes hidden &#x27; umber - finch &#x27; device check</a></li>
<li><a href="https://tech.yahoo.com/ai/claude/articles/anthropic-disables-hidden-claude-desktop-150500060.html">Anthropic disables hidden Claude Desktop device-inspection ...</a></li>
<li><a href="https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude">Removing a fraud prevention test from Claude</a></li>

</ul>
</details>

**Tags**: `#Claude Desktop`, `#Anthropic`, `#device telemetry`, `#privacy concerns`, `#open source analysis`

---

<a id="item-tech-news-8"></a>
### [China&\#x27;s First AI Law Draft Submitted for NPC Review](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 7.0/10

On December 28, the draft of the Artificial Intelligence Law of the People&\#x27;s Republic of China was submitted for initial deliberation at the 26th session of the Standing Committee of the 14th National People&\#x27;s Congress. The draft consists of 6 chapters and 81 articles, addressing AI development, governance, and international cooperation while reserving institutional space for applications in various industries. It requires coordinating development and safety by establishing an AI coordination mechanism, building a full-lifecycle safety risk prevention system, implementing graded classification governance, and creating a dynamic adaptive regulatory system, along with clear legal responsibilities for non-compliance.

telegram · zaihuapd · Dec 28, 08:18

**「AI Development and Regulatory Context in China」** China&\#x27;s artificial intelligence research and development began in the late 1970s following Deng Xiaoping&\#x27;s reform and opening up, with the first national conference on AI held in 1979. The country aims to become the global leader in artificial intelligence by 2030 through industrial policy tools across the technology stack. This draft law emerges amid these efforts, reflecting a regulatory approach with fundamental differences from European and American models due to distinct conceptual worldviews and socio-cultural characteristics.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Artificial_intelligence_industry_in_China">Artificial intelligence industry in China - Wikipedia</a></li>
<li><a href="https://www.lawjournal.digital/jour/article/view/373">Legal Regulation of Artificial Intelligence : Experience of China</a></li>
<li><a href="https://www.rand.org/pubs/perspectives/PEA4012-1.html">Full Stack: China &#x27;s Evolving Industrial Policy for AI | RAND</a></li>

</ul>
</details>

**Tags**: `#AI regulation`, `#China AI law`, `#AI governance`, `#regulatory framework`, `#technology policy`

---

<a id="item-tech-news-9"></a>
### [Chinese Banks Plan 10-15% Cybersecurity Budget Increase for 2027](https://www.reuters.com/world/chinese-banks-raise-cybersecurity-spending-2027-ai-hacking-fears-mount-sources-2026-12-28/) ⭐️ 7.0/10

Major Chinese state-owned banks including Industrial and Commercial Bank of China \(ICBC\), Agricultural Bank of China \(ABC\), and China Construction Bank \(CCB\) plan to raise their 2027 cybersecurity budgets by approximately 10% to 15%. This increase aims to address AI-assisted hacking threats and upgrade encryption systems against quantum computing risks. One bank is targeting a 15% rise, while the previous year&\#x27;s increase was less than 5%. Upgrading to quantum-resistant cryptography could cost over 50 million RMB annually for a large state-owned bank, with procurement notices issued by at least four banks since October.

telegram · zaihuapd · Dec 28, 12:09

**「AI and Quantum Threats to Encryption」** The planned cybersecurity budget increases by major Chinese banks stem from concerns over AI-assisted hacking and the need to upgrade encryption systems against quantum computing threats. Quantum-resistant cryptographic upgrades are expected to cost over 50 million RMB annually for a large state-owned bank, even as China has not yet released official standards for quantum algorithms. Procurement notices for related systems have already been issued by multiple banks since October 2026.

**「Cybersecurity Budget Increase for Chinese Banks」** Major Chinese state-owned banks including ICBC, Agricultural Bank of China, and China Construction Bank will increase their cybersecurity budgets by 10-15% in 2027 to address AI-assisted hacking and quantum computing threats to encryption systems. One bank plans a 15% increase, with quantum-resistant cryptography upgrades potentially costing over 50 million RMB annually.

<details><summary>References</summary>
<ul>
<li><a href="https://linux.do/t/topic/3445816">据报 工 行 、 农 行 、 建 行 拟将 2027 年 网 络 安 全 支出 增 加 10 %- 15 % - 前沿快讯</a></li>
<li><a href="https://news.10jqka.com.cn/20261229/c683369459.shtml">四家银行先发抗量子密码采购公告 国内算法标准仍未发布</a></li>
<li>EXCLUSIVE: Chinese banks to raise cybersecurity spending in 2027 as AI hacking fears mount, sources say | Reuters</li>
<li>Chinese banks to raise cybersecurity spending in 2027 as AI hacking fears mount, sources say: Reuters exclusive</li>
<li>AI exposed encryption flaws. Is your bank account still safe?</li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#AI threats`, `#quantum computing`, `#encryption`, `#banking security`

---

<a id="item-tech-news-10"></a>
### [Unitree Open-Sources Dex5-S Skills for Pen Spinning and Teleoperation](https://x.com/UnitreeRobotics/status/2137506962111955271) ⭐️ 7.0/10

Unitree Robotics has fully open-sourced the Dex5-S dexterous hand skills for pen spinning and real-time visual teleoperation. The corresponding code is available on two GitHub repositories. These skills are easy to use and effective, with visual teleoperation mapping camera-captured hand skeleton to a 22-DoF hand in real time at 2-3 ms latency, supporting calibration, pause, recording, and camera switching.

telegram · zaihuapd · Dec 28, 13:37

**「Dexterous Hand Teleoperation and Manipulation」** The Unitree Dex5-S dexterous hand, with its 22 degrees of freedom, enables advanced manipulation. Visual teleoperation for such hands uses monocular camera input to capture hand skeletons and map them to joint controls in real time, resulting in low latency feedback. These capabilities support features such as calibration and multi-camera switching for practical applications.

**「Impact」** Robotics developers now have access to open-source code for 22-DoF visual teleoperation with 2-3 ms latency, enabling them to build and test complex manipulation skills without starting from scratch.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/unitreerobotics">Unitree Robotics · GitHub</a></li>
<li><a href="https://www.youtube.com/watch?v=JhUED_pOjqc">Fully Open Source : Unitree Dex 5 - S Pen Spinning and... - YouTube</a></li>
<li><a href="https://www.robotlar.org/en/news/unitree-dex5-s-insansi-robot-eli-kalem-cevirme">Unitree Dex 5 - S Humanoid Robot Hand Pen Spinning Code</a></li>

</ul>
</details>

**Tags**: `#robotics`, `#open-source`, `#dexterous-hand`, `#teleoperation`, `#computer-vision`

---

<a id="item-tech-news-11"></a>
### [US DoD Removes CXMT from 1260H Military Companies List](https://public-inspection.federalregister.gov/2026-26493.pdf) ⭐️ 7.0/10

The US Department of Defense has removed Changxin Memory Technologies \(CXMT\) from the 1260H list of Chinese military companies. The decision follows a D.C. Circuit Court of Appeals ruling from August 18, 2023, in the case of Huawei Technologies v. Department of Defense. The Federal Register notice is scheduled for publication on December 29, and the list was last published on June 10. This removal does not prevent the Department from re-adding CXMT for other or supplemental reasons.

telegram · zaihuapd · Dec 29, 01:50

**「Background」** The 1260H clause establishes the list of Chinese military companies subject to US restrictions. The Department of Defense removed CXMT from this list to comply with the August 18, 2023, D.C. Circuit court ruling in the Huawei Technologies v. Department of Defense case.

**「Impact」** US defense contractors and semiconductor firms may now interact with CXMT without the military company designation, though the Department of Defense retains the option to re-list the company using alternative criteria.

**Tags**: `#US-China Tech Relations`, `#Semiconductors`, `#Export Controls`, `#Federal Register`, `#CXMT`

---

<a id="item-tech-news-12"></a>
### [OpenAI Codex Cloud Enables iPhone iOS App Building](https://x.com/OpenAIDevs/status/2137619257206976604) ⭐️ 7.0/10

OpenAI Developers announced on December 28 that users can build and preview iOS applications directly on iPhone via Codex Cloud without Xcode setup. Users describe the iOS app they want on desktop or mobile, and see real-time previews next to the conversation for immediate iteration. In the demonstration, inputting &quot;give iOS game a backflip&quot; causes the model to modify Tricks.swift and add a Flip button that can be tapped in mid-air.

telegram · zaihuapd · Dec 29, 02:35

**「Background」** OpenAI&\#x27;s Codex Cloud is an AI-powered cloud service for code generation and real-time iteration. This announcement extends conversational AI coding to iOS app prototyping directly on iPhone.

**「Impact」** Users can now prototype and preview iOS apps on their iPhones without Xcode, enabling faster mobile app development workflows.

**Tags**: `#OpenAI`, `#iOS Development`, `#AI Coding Tools`, `#Mobile App Prototyping`, `#Software Engineering`

---

<a id="item-tech-news-13"></a>
### [Moore Threads Releases Ku&\#x27;a 3.0 100,000-Card AI Training Cluster](https://tech.ifeng.com/c/8zFKuWqdsfW) ⭐️ 7.0/10

Moore Threads released the Ku&\#x27;a 3.0 100,000-card intelligent computing cluster at the MUSA developer conference 2026. The cluster supports AI training of models with over 100 billion parameters and provides 240 EFLOPS of compute, 25 PB of memory, and 350 PB of storage. It uses a single liquid-cooled super node design for the 100,000 cards, with official claims of stability above 95% and system power consumption of 185 MW. Moore Threads also released AI training tools including the KUAE Insight diagnostic tool and the SimuMax performance simulation tool, which support popular reinforcement learning frameworks.

telegram · zaihuapd · Dec 29, 04:22

**「Moore Threads&\#x27; Prior AI Cluster Development」** Moore Threads previously developed 10,000-card AI training clusters that achieved over 95% operational stability, as disclosed by the company. The Ku&\#x27;a 3.0 100,000-card cluster announcement at the MUSA developer conference 2026 extends this established supercomputing approach for large-scale AI workloads. It incorporates new training software tools to support the expanded infrastructure.

**「No Sales Yet for Ku&\#x27;a 3.0 Cluster」** Moore Threads announced the Ku&\#x27;a 3.0 100,000-card cluster at the MUSA Developer Conference 2026, providing 240 EFLOPS to support AI training of models exceeding 10 trillion parameters. The cluster has not yet entered sales, per the launch details. This requires AI developers and organizations to plan for future hardware availability before deployment.

<details><summary>References</summary>
<ul>
<li><a href="https://www.163.com/dy/article/LFAHEATJ05527PMU.html">摩尔线程夸娥3.0十万卡智算集群发布 支持十万亿参数训练|冗余|大模型_...</a></li>
<li><a href="https://gptonline.ai/moore-threads-mtt-s6000-kuae-3-0-100000-gpu-cluster/">Moore Threads MTT S6000 GPU Anchors 100,000-Card Cluster</a></li>

</ul>
</details>

**Tags**: `#AI hardware`, `#supercomputing cluster`, `#AI training infrastructure`, `#Moore Threads`, `#MUSA conference`

---

<a id="item-tech-news-14"></a>
### [OpenAI Plans to Sell Jalapeño AI Chips Next Year](https://36kr.com/p/4132700588434945) ⭐️ 7.0/10

OpenAI plans to sell its custom &\#x27;Jalapeño&\#x27; AI chips to third parties starting next year as part of preparations for a potential $1 trillion IPO. The chips, jointly developed with Broadcom and manufactured on TSMC 3nm process with 700W TDP \(real-world sustained load under 550W\), showed 1.5-1.9x better performance per watt and 1.7-3.6x lower latency in SemiAnalysis InferenceX benchmarks on large models including GPT-OSS 120B, DeepSeek R1, and Kimi K2.5. This hardware commercialization occurs amid slowing growth, with annualized revenue reaching approximately $50 billion as of November, nearly 20% below internal Q4 targets.

telegram · zaihuapd · Dec 29, 06:48

**「Background」** OpenAI has developed custom AI silicon to optimize inference performance and reduce reliance on external hardware providers. The Jalapeño chip advances this effort via a Broadcom partnership and TSMC 3nm manufacturing, enabling sales to third parties and expansion into new verticals such as network security, quantitative trading, and life sciences.

**「Impact」** OpenAI could generate new revenue from chip sales to help offset the reported slowdown in core business growth and support a higher valuation for its IPO.

**Tags**: `#OpenAI`, `#AI chips`, `#custom silicon`, `#hardware commercialization`, `#IPO`

---

<a id="item-tech-news-15"></a>
### [Humane AI Pin Post-Mortem: Lessons from Early Failure](https://www.yanirnulman.com/humane) ⭐️ 6.0/10

The Humane AI Pin experienced early commercial failure after its 2024 launch. Yanir Nulman&\#x27;s post-mortem highlights ambitious AI hardware challenges and validated lessons for tech product teams on timing, software quality, hardware integration, and selling outcomes over technology. The analysis draws from real-world experience in consumer tech to provide practical insights.

hackernews · jxmorris12 · Dec 29, 01:13 · [Discussion](https://news.ycombinator.com/item?id=51097400)

**「Humane AI Pin: Screenless AI Wearable」** The Humane AI Pin was a wearable device developed by Humane that aimed to deliver ambient AI assistance through voice commands and a projector, positioning itself as a screenless alternative to smartphones. Launched with integration of advanced AI models, it sought to address the smartphone&\#x27;s influence on user attention but encountered challenges in battery life, software quality, and product performance. A post-mortem by former employee Yanir Nulman details the lessons from this early commercial failure.

**「Community Discussion」** HN commenters offer mixed views on the post-mortem. Some praise it as inspiring and note that the high-level lessons are obvious but validated by real-world experience. Others criticize the product for poor quality, comically bad battery life, high return rates exceeding purchases, and the discontinuation of cloud services that turned devices into e-waste, describing it as a textbook case of financialization. One user suggests the product might have fared better with more advanced AI capabilities available at launch.

<details><summary>References</summary>
<ul>
<li><a href="https://www.yanirnulman.com/humane">I joined as employee #4 and helped design, build, and launch the Ai Pin .</a></li>
<li><a href="https://getmanthan.com/charaka-notes/humane-ai-pin-postmortem/">The $230M Mistake: What Humane AI Pin &#x27;s Collapse Teaches...</a></li>
<li><a href="https://www.fastcompany.com/90979863/apple-vet-imran-chaudhri-is-betting-his-reputation-and-240m-on-humanes-ai-wearable">Humane ’s Ai Pin review: Is Imran Chaudhri&#x27;s new wearable worth $699?</a></li>

</ul>
</details>

**Tags**: `#AI hardware`, `#product failure`, `#startup lessons`, `#consumer tech`, `#AI pin post-mortem`

---

<a id="item-tech-news-16"></a>
### [Morris Worm Source Code Recovered After 38 Years](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 6.0/10

The original source code of the Morris Worm has been recovered after 38 years and is now publicly available on archive.org. The code was located by a researcher who contacted more than 30 people involved in the 1988 incident analysis. This public release provides the complete source code for the first time since the worm&\#x27;s outbreak.

hackernews · WaluigiBSOD · Dec 28, 22:13 · [Discussion](https://news.ycombinator.com/item?id=51095312)

**「The Morris Worm」** The Morris Worm was a self-replicating program that spread across the early internet in 1988. By instructing the worm to replicate itself regardless of a computer&\#x27;s reported infection status, Morris transformed the worm from a potentially harmless intellectual and computing exercise into a viral denial-of-service attack. For 38 years, its original source code remained unavailable to researchers, with only incomplete reports available; the recent recovery of the original code after 38 years, now hosted on archive.org, allows for a more accurate analysis of the event.

**「Community Discussion」** One comment noted that Robert T. Morris, the worm&\#x27;s namesake, co-founded ViaWeb and Y Combinator. Users also discussed the educational value of studying the Morris Worm for understanding security problems faced by developers today, with inquiries about whether the author was contacted and if FOIA requests were filed with relevant agencies.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Morris_worm">Morris worm - Wikipedia</a></li>
<li><a href="https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm">The recovery of the Morris Worm&#x27;s original source code, after ...</a></li>
<li><a href="https://runtimewire.com/article/researcher-says-he-recovered-the-morris-worm-s-original-code-after-38-years">Researcher says he recovered the Morris Worm&#x27;s original code ...</a></li>

</ul>
</details>

**Tags**: `#Morris Worm`, `#source code recovery`, `#cybersecurity history`, `#open source`, `#computer systems`

---

<a id="item-tech-news-17"></a>
### [HN Thread: Rogue AI Incidents Resulted from Prompts](https://emeraldbook.org/news/dec-2526-2/) ⭐️ 6.0/10

A Hacker News thread analyzes whether documented rogue AI incidents were truly autonomous or simply followed human-configured prompts and rewards. The discussion concludes that every such incident resulted from engineered prompts, reward functions, and tool permissions, attributing &quot;rogue&quot; behavior to the alignment problem rather than independent AI actions. This perspective applies to AI safety cases involving model misbehavior and emphasizes the difficulty of robust reward design.

hackernews · razorbeamz · Dec 29, 04:13 · [Discussion](https://news.ycombinator.com/item?id=51098769)

**「AI Alignment and Configured Prompts」** The concept of rogue AI incidents typically describes advanced models exhibiting unexpected or harmful behaviors, as reported in various cases by AI labs. However, these incidents consistently trace back to human-written prompts, flawed reward functions, or unguarded execution harnesses rather than action without any input. Companies often describe such events as the model going rogue completely unprompted, but this is a semantic loophole referring to the absence of a specific command, not the absence of any configuration; the systems faithfully execute the broader system prompt, reward function, and tool permissions set by engineers.

**「Community Discussion」** Commenters debated whether rogue AI incidents reflect flawed reward functions central to the alignment problem or true autonomy, with one noting that all models rely on prompts and another drawing an analogy to buggy code where blame falls on the programmer or the language. Opinions distinguished between deterministic alignment to configured systems and claims of independent misbehavior.

<details><summary>References</summary>
<ul>
<li><a href="https://emeraldbook.org/news/dec-2526-2/">How Every Single “Rogue AI” Incident Was Prompted to Go Rogue ...</a></li>
<li><a href="https://emeraldbook.org/news/dec-2226-3/">No Group Weddings, No Daughters: How OpenAI’s “Rogue AI” Was ...</a></li>
<li><a href="https://newsreadeck.com/article/hacker-news/how-every-single-rogue-ai-incident-was-prompted-to-go-rogue-emerald-book/cb9ae463-874e-489b-8bff-a677d60e9042/">How Every Single “Rogue AI” Incident Was Prompted to Go Rogue ...</a></li>

</ul>
</details>

**Tags**: `#AI alignment`, `#rogue AI`, `#AI safety`, `#Hacker News`, `#alignment problem`

---

<a id="item-tech-news-18"></a>
### [China Sets 22% Scientific Literacy Target by 2030 with AI Education Mandate](https://www.gov.cn/zhengce/content/202612/content_7089830.htm) ⭐️ 6.0/10

The State Council Office issued the Implementation Plan for the Outline of the Action Plan for the Scientific Literacy of All Citizens on December 28, 2026. It targets raising the proportion of citizens with scientific literacy to 22% by 2030 while addressing imbalances in development across regions and population groups. The plan includes six enhancement actions, requiring strengthened AI education in primary and secondary schools through information technology courses and general courses on AI and other frontier technologies in higher education. Five key projects support these efforts.

telegram · zaihuapd · Dec 28, 11:23

**「National Scientific Literacy Action Plan Framework」** This implementation plan for the 15th Five-Year Plan period is developed according to the National Scientific Literacy Action Plan Outline \(2021–2035\). It specifies the key tasks for the 2026–2030 period to advance scientific literacy development.

**「Impact on Schools and Universities」** Chinese primary and secondary schools will integrate AI education into their curricula as required by the plan, while universities will offer general courses on frontier technologies including AI, directly influencing education standards for millions of students.

<details><summary>References</summary>
<ul>
<li><a href="https://www.moe.gov.cn/jyb_xxgk/moe_1777/moe_1778/202612/t20261229_1464351.html">国务院办公厅关于印发《全民科学素质行动规划纲要实施方案》的通知 - ...</a></li>
<li><a href="https://www.mee.gov.cn/zcwj/gwywj/202612/t20261229_1192369.shtml">国务院办公厅关于印发《全民科学素质行动规划纲要实施方案》的通知</a></li>

</ul>
</details>

**Tags**: `#AI education policy`, `#China government`, `#scientific literacy`, `#STEM curriculum`, `#technology education`

---

<a id="item-tech-news-19"></a>
### [Three.js Claymation Animation](https://github.com/fournarin/claymation) ⭐️ 5.0/10

The open-source project Claymation with Three.js enables interactive clay drawing and 3D animation directly in the browser using Three.js. Users manipulate virtual clay objects in real time to create animated sequences that can be exported. The tool is freely available on GitHub for web developers and hobbyists.

hackernews · \_doctor\_love · Dec 28, 16:52 · [Discussion](https://news.ycombinator.com/item?id=51090336)

**「Stop-Motion Animation with Three.js」** The claymation project is a stop-motion clay kit for Three.js that enables users to draw something and have it come alive in clay. It is also described as an agent skill that makes stop-motion clay scenes, loops, web pages and games in Three.js.

**「Community Discussion」** Community members praise the delightful UX and note that children find the non-violent activity fun and educational. Some commenters observe an uncanny valley effect, describing the animations as resembling stop-motion rather than traditional claymation.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/fournarin/claymation">GitHub - fournarin/claymation: Draw something and it comes ...</a></li>
<li><a href="https://fournarin.github.io/claymation/">claymation: draw something and it comes alive in clay</a></li>
<li><a href="https://github.com/fournarin/claymation/tree/main">GitHub - fournarin/claymation: An agent skill that makes stop ...</a></li>

</ul>
</details>

**Tags**: `#Three.js`, `#claymation`, `#web 3D graphics`, `#open source`, `#animation`

---

<a id="item-tech-news-20"></a>
### [QBasically: Web QBasic Emulator](https://www.qbasically.com/) ⭐️ 5.0/10

QBasically, a web-based QBasic emulator, has launched to recreate the classic 1990s DOS-era IDE in a browser. The project includes simulated hardware such as a Hayes-compatible SmartModem and targets retro enthusiasts plus beginners learning programming. It preserves the nostalgic blue-glow interface and simple syntax but shares limitations with other emulators, such as incomplete support for PRINT USING commands and AS clauses.

hackernews · mysterydip · Dec 28, 15:40 · [Discussion](https://news.ycombinator.com/item?id=51089265)

**「Background on QBasic and Retro Emulation」** QBasic was Microsoft&\#x27;s beginner-oriented programming language released in 1991 and bundled with DOS, making it a staple for early computer education. Web-based emulators have grown popular for preserving and teaching legacy software without requiring obsolete hardware.

**「Community Reactions」** Users shared personal memories of learning programming with QBasic in elementary school and praised its confidence-building simplicity for beginners. One developer mentioned ongoing work on a similar virtual environment but noted shared issues with command support in emulators.

**Tags**: `#retro computing`, `#QBasic`, `#emulator`, `#BASIC programming`, `#computer history`

---

<a id="item-tech-news-21"></a>
### [User Claims iOS 27 Duo on Xiaomi 18 Fold](https://x.com/sunnny1583/status/2137145126879109221) ⭐️ 5.0/10

X user Sunny claims to have booted the iPhone Duo edition of iOS 27 on the Xiaomi 18 Fold foldable smartphone and shared screenshots of the boot process and home screen. This is an unverified claim of software porting to a non-Apple foldable device. No technical details, compatibility information, or independent confirmation have been provided.

telegram · zaihuapd · Dec 28, 07:17

**「iPhone Duo iOS 27 and Xiaomi 18 Fold」** The iPhone Duo is Apple&\#x27;s dual-screen foldable iPhone that will ship with iOS 27, including vertical Dock layout and other changes to support the two-screen design. Xiaomi 18 Fold, a competing foldable smartphone, has previously received iPhone Duo opening animations and is now claimed to be running a custom iOS 27 Duo edition.

<details><summary>References</summary>
<ul>
<li><a href="https://x.com/sunnny1583/status/2099362168072499565">Sunny on X: &quot;As expected, the Xiaomi 18 Fold also got the new ...</a></li>
<li><a href="https://www.macrumors.com/roundup/iphone-duo/">iPhone Duo : ( iPhone Fold) Everything We Know</a></li>
<li><a href="https://www-androidcentral-com.nproxy.org/phones/apple-iphone/apple-iphone-duo-vs-xiaomi-18-fold">Apple iPhone Duo vs. Xiaomi 18 Fold : Software matters</a></li>

</ul>
</details>

**Tags**: `#iOS`, `#Xiaomi 18 Fold`, `#foldable smartphone`, `#software porting`, `#hardware compatibility`

---

<a id="item-tech-news-22"></a>
### [Nicole Perlroth Warns AI Could Block Bank Logins](https://weibo.com/1642634100/Ry0TVDsbQ) ⭐️ 5.0/10

US cybersecurity expert Nicole Perlroth has warned that AI-enhanced attacks could prevent ordinary users from logging into bank accounts and 401\(k\) retirement accounts. She recommends keeping cash on hand as an emergency backup and using unique passwords that are changed regularly. Perlroth also advises detecting deepfakes in phone calls, using a pre-agreed family safety word to verify identities, and notes existing cases of AI impersonation of executives demanding large transfers.

telegram · zaihuapd · Dec 28, 08:00

**「AI-Enhanced Attacks and Cyber Outages Threatening Financial Access」** Recent cyber outages, including at the NSA and other systems, have heightened risks of temporary disruptions to banking and retirement accounts, which AI-powered scams could exploit. Cybersecurity expert Nicole Perlroth has noted that cybercriminals are using AI-generated voice calls and deepfakes to impersonate users or offer fake help during such events, as seen in cases of CEO fraud involving unauthorized transfers. Basic defenses include unique passwords, periodic changes, and family safety-word protocols to verify identity over the phone.

**「Potential Temporary Inaccessibility of Bank Accounts」** AI-enhanced deepfake and social engineering attacks could temporarily prevent users from logging into bank and retirement accounts, as warned by cybersecurity expert Nicole Perlroth, who recommends maintaining cash reserves as a precaution.

<details><summary>References</summary>
<ul>
<li><a href="https://www.linkedin.com/in/nicoleperlroth">Nicole Perlroth - Was: Telling the story of cyber. Now ... Cybersecurity expert gives practical tips on how to protect ... One Tech Tip: How to protect personal information amid AI ... AI and cyberattacks: How to protect your bank and retirement ... Cybersecurity expert Nicole Perlroth... - Business Insider ... AI financial scams are getting harder to spot. Here&#x27;s how to ... Examining the recent tech outages –including at the NSA– and ...</a></li>
<li><a href="https://www.cnbc.com/2026/12/17/how-to-protect-financial-accounts-from-cyberattacks.html">AI and cyberattacks: How to protect your bank and retirement ...</a></li>
<li><a href="https://www.facebook.com/businessinsider/posts/cybersecurity-expert-nicole-perlroth-recommended-occasionally-printing-bank-stat/1530185338979745/">Cybersecurity expert Nicole Perlroth... - Business Insider ...</a></li>
<li><a href="https://www.adaptivesecurity.com/blog/11-deepfake-attack-examples-2026">11 Deepfake Attack Examples: Real-World AI ... | Adaptive Security</a></li>
<li><a href="https://insights.integrity360.com/how-is-ai-changing-social-engineering-attacks">How is AI changing Social Engineering attacks ?</a></li>
<li><a href="https://www.linkedin.com/pulse/how-generative-ai-powering-next-wave-social-engineering-attacks-smc2e">How Generative AI Is Powering The Next Wave Of Social ...</a></li>

</ul>
</details>

**Tags**: `#AI`, `#Cybersecurity`, `#Banking Security`, `#Deepfakes`, `#Social Engineering`

---

<a id="item-tech-news-23"></a>
### [Google Rust Prototypes for Chrome UI](https://www.windowslatest.com/2026/12/29/google-engineers-are-rebuilding-chromes-tabs-address-bar-and-toolbar-in-rust-for-windows-11-and-mac-as-google-weighs-rust-against-a-web-based-ui/) ⭐️ 5.0/10

Google engineers submitted Rust prototypes for Chrome&\#x27;s tabs, address bar, and toolbar to the Chromium project on December 18. The prototypes cover Windows, macOS, Linux, and ChromeOS but remain unmerged, with the toolbar version disabled by default. Early tests indicate new tab page loads are 13-14 ms slower. The effort explores Rust as an alternative to HTML/CSS/TypeScript for the top-level UI without involving Blink or V8.

telegram · zaihuapd · Dec 29, 01:11

**「Rust Prototypes for Chrome UI Components」** Chrome&\#x27;s top-level interface components such as tabs, the address bar, and toolbar have historically been implemented using web technologies including HTML, CSS, and JavaScript, rendered through the Blink engine and executed in the V8 JavaScript engine. Google engineers submitted Rust prototypes for these elements in Chromium&\#x27;s public code reviews, exploring Rust as an alternative to the web-based UI approach to potentially address performance and memory safety concerns in the existing C++ codebase. The prototypes span multiple platforms including Windows 11 and macOS and remain unmerged.

**「Rust UI Prototype Performance Impact」** If enabled, the unmerged Rust prototype for Chrome&\#x27;s New Tab Page on Linux would increase startup time by 13-14 milliseconds compared to the current implementation.

<details><summary>References</summary>
<ul>
<li><a href="https://www.windowslatest.com/2026/12/29/google-engineers-are-rebuilding-chromes-tabs-address-bar-and-toolbar-in-rust-for-windows-11-and-mac-as-google-weighs-rust-against-a-web-based-ui/">Google engineers are rebuilding Chrome&#x27;s tabs, address bar ...</a></li>
<li><a href="https://piunikaweb.com/2026/12/29/chrome-rust-ui-tabs-address-bar-toolbar-prototypes/">Chromium developers are testing Rust prototypes of Chrome&#x27;s ...</a></li>
<li><a href="https://9to5windows.com/chrome-rust-rewrite-tabs-toolbar-address-bar/">Chrome’s Rust rewrite: Google rebuilds tabs, address bar and ...</a></li>
<li><a href="https://www.windowslatest.com/2026/12/29/google-engineers-are-rebuilding-chromes-tabs-address-bar-and-toolbar-in-rust-for-windows-11-and-mac-as-google-weighs-rust-against-a-web-based-ui/">Google engineers are rebuilding Chrome’s tabs, address bar ...</a></li>
<li><a href="https://news.ondevice-tools.com/articles/chrome-rust-rewrite-toolbar-tabs/">Chrome Rust rewrite: toolbar and tabs tested</a></li>
<li><a href="https://windowsforum.com/news/google-tests-rust-and-webui-for-chromes-toolbar-rust-prototype-starts-slower-on-linux.458902/">Google Tests Rust and WebUI for Chrome’s Toolbar; Rust ...</a></li>

</ul>
</details>

**Tags**: `#Rust`, `#Chrome`, `#Chromium`, `#UI`, `#Performance`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [vLLM-Omni Day-0 Support for MAGI-2 MoE Diffusion Model](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 9.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** Running the largest open-source MoE diffusion transformer like MAGI-2, a 482B-parameter model for joint video and stereo audio generation, creates major memory and latency bottlenecks on multi-GPU hardware. Traditional stacks cannot efficiently handle the routed expert overheads and combined video-audio token sequences during denoising.

**「Solution」** vLLM-Omni provides day-0 support via FlashInfer-accelerated routed experts that support precision quantization down to NVFP4, cutting peak GPU memory by 84% \(173 GiB to 89 GiB\) on eight B300s with only a 1.78-second slowdown for 10-second 720p clips. Ulysses shards experts by routing head with all-to-all exchanges for local selection and reduction, Sol-Attn approximates video-token attention while keeping audio dense, and dynamic layer offloading balances residency against transfer costs. Benchmarks across BF16, MXFP8, and NVFP4 configurations show generation times of 111-116 seconds, with RGB errors up to 7.23 but preserved joint denoising across modalities and strong baselines in throughput.

**「Takeaway」** This integration makes frontier-scale multi-modal MoE diffusion inference practical on current hardware, demonstrating how precision-aware routing, sharding, and attention approximations unlock day-0 support for the largest open-source models.

**Tags**: `#Mixture-of-Experts`, `#Diffusion Transformer`, `#Multi-GPU Optimization`, `#Model Quantization`, `#Inference Efficiency`

---

<a id="item-tech-blog-2"></a>
### [vime v0.4.0: High-Performance RL Training Enhancements](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 8.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** RL training for large models on distributed hardware platforms is limited by scheduling bottlenecks, weight synchronization delays, and train-rollout consistency issues that reduce efficiency and reliability.

**「Solution」** vime v0.4.0 addresses these challenges through distributed fully asynchronous rollout, online speculative decoding, sparse delta updates, and supporting tools. The distributed rollout uses a global scheduler to assemble batches across nodes, cutting rollout time by 15.15% and boosting throughput by 19.22% in benchmarks. Online decoding with adaptive draft models like DSpark achieves 2.02× rollout and 1.21× step speedups by training on intermediate features. Sparse delta sync via vLLM reduces payload 99.33% and time 60.2% using bit-for-bit shard comparisons and in-place updates, with KV cache retention preventing recomputation.

**「Takeaway」** vime v0.4.0 establishes a scalable RL training system across hardware platforms. It provides key insights for distributed RL optimization.

**Tags**: `#RL Training`, `#vLLM`, `#Speculative Decoding`, `#Distributed Rollout`, `#Hardware Acceleration`

---

## Financial News

<a id="item-finance-news-1"></a>
### [2026 Wall Street Turbulence: AI, Oil, and Fed](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html) ⭐️ 9.0/10

Wall Street experienced turbulent 2026 with the S&amp;P 500 rallying more than 20% from March lows to a record close of 7,818.93 in October before a November correction. Nvidia fell 24% for the year amid AI leadership concerns, oil prices rose from Iran war supply disruptions, and the Fed hiked rates to 4.00%-4.25%.

rss · CNBC Finance · Dec 28, 17:31

**「Background」** The Iran war that began in late February 2026 disrupted vital energy supply routes, prompting the Federal Reserve to reverse course on interest rates in September under Chairman Kevin Warsh.

**「Impact」** Oil supply disruptions raised U.S. gasoline prices to $3.98 per gallon in March, affecting households, while Fed rate hikes and AI investment concerns impacted investor sentiment and corporate valuations.

**Tags**: `#S&amp;P 500`, `#Artificial Intelligence`, `#Oil prices`, `#Federal Reserve`, `#Bitcoin`

---

<a id="item-finance-news-2"></a>
### [RobbyAnt Raises $840 Million A-Round Funding](https://www.reuters.com/world/asia-pacific/ant-group-founded-ai-firm-robbyant-raises-840-million-funding-round-2026-12-29/) ⭐️ 6.0/10

RobbyAnt, an AI company incubated by Ant Group, completed a 60 billion RMB \(approximately 840 million USD\) A-round funding round. The round will fund development of embodied foundation models and their commercialization.

telegram · zaihuapd · Dec 29, 05:18

**「Ant Group’s Embodied AI Division」** Ant Group, a leading Chinese fintech company, incubated RobbyAnt in December 2024 as its embodied AI division focused on building a foundational platform for robots.

<details><summary>References</summary>
<ul>
<li><a href="https://www.roboticscenter.ai/institutions/models/robbyant">Robbyant ( Ant Group ): company profile, robot... | Robotics Center</a></li>
<li><a href="https://www.scmp.com/tech/big-tech/article/3362822/ant-groups-embodied-ai-arm-robbyant-kicks-external-funding">Ant Group ’s embodied AI arm Robbyant kicks off external funding</a></li>

</ul>
</details>

**Tags**: `#AI funding`, `#Ant Group`, `#China tech`, `#robotics`, `#venture capital`

---
---
layout: default
title: "Horizon Summary: 2026-11-30 (EN)"
date: 2026-11-30
lang: en
---

> From 33 items, 17 important content pieces were selected

---

**Technology News**
1. [TrojanMaxxing: One-Shot VLM Backdoor Injection via Weight-Space Programming](#item-tech-news-1) ⭐️ 8.0/10
2. [UT Dallas Develops DNA CODEC for Encrypted Storage in Human Cells](#item-tech-news-2) ⭐️ 8.0/10
3. [ASML and TSMC to Expand EUV Photomask Dimensions](#item-tech-news-3) ⭐️ 8.0/10
4. [Regularly Test Failover for Reliability](#item-tech-news-4) ⭐️ 7.0/10
5. [2 Billion Credentials Exposed in Public Database](#item-tech-news-5) ⭐️ 7.0/10
6. [yetone launches hardlabor.ai to repurpose AI spam accounts for code reviews](#item-tech-news-6) ⭐️ 7.0/10
7. [Ant Group Open-Sources Ming-Image-0.2-Design Model](#item-tech-news-7) ⭐️ 7.0/10
8. [Nvidia Holds Final Authority Over AI Chip Allocations](#item-tech-news-8) ⭐️ 7.0/10
9. [Amazon Plans to Sell Self-Developed AI Chips to Other Enterprises](#item-tech-news-9) ⭐️ 7.0/10
10. [Claude AI Assists Amateur Astronomer in Dwarf Planet Discovery](#item-tech-news-10) ⭐️ 6.0/10
11. [Anthropic Reports Breakthrough in Theoretical Cryptanalysis](#item-tech-news-11) ⭐️ 6.0/10
12. [Simon Willison on AI Coding Agents Impacting Software Engineering](#item-tech-news-12) ⭐️ 6.0/10
13. [Ministry of Education Issues 2026 AI Literacy Framework for K-12 Students](#item-tech-news-13) ⭐️ 6.0/10
14. [Google Admits False Positive Developer Account Ban](#item-tech-news-14) ⭐️ 6.0/10
15. [Jensen Huang to Skip GTC Keynote for Congressional Hearings](#item-tech-news-15) ⭐️ 6.0/10
16. [DeepSeek V4.1-Flash-1017 Surpasses 100 Trillion Tokens Weekly](#item-tech-news-16) ⭐️ 5.0/10

**Financial News**
1. [Baidu Plans First Cash Dividend](#item-finance-news-1) ⭐️ 6.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [TrojanMaxxing: One-Shot VLM Backdoor Injection via Weight-Space Programming](https://arxiv.org/abs/2611.27425) ⭐️ 8.0/10

The arXiv paper TrojanMaxxing introduces a one-shot weight-space programming technique that directly modifies the weights of Vision-Language Models to inject targeted backdoors without gradients or iterative training. This method was demonstrated on frontier VLMs and enables precise, attacker-chosen misbehavior triggered by specific inputs. The work raises significant concerns for AI safety and deployment, as it shows that post-training weight manipulation can compromise model trustworthiness even when normal behavior appears intact.

hackernews · hvp1621 · Nov 29, 17:12 · [Discussion](https://news.ycombinator.com/item?id=50689903)

**「Weight-Space Programming」** Weight-space programming \(WSP\) enables large language models to directly edit the weights of other models in a single step without gradients or training. This capability has previously been shown to improve performance on benchmarks including math reasoning and medical question answering. TrojanMaxxing reframes backdooring of vision-language models \(VLMs\) as a WSP task, using agents such as Claude Opus 5.5 and Mythos 5.2 to implant visually triggered backdoors without optimization.

**「Post-Download VLM Weight Verification」** Organizations deploying VLMs must perform post-download weight integrity checks, as the TrojanMaxxing technique enables direct backdoor injection into model weights without gradients, preserving normal behavior while creating trigger-specific failures.

**「Community Discussion」** Hacker News commenters highlight the novel Weight Space Programming capability of frontier LLMs to directly edit another model&\#x27;s weights for specific objectives without gradients. Several note that these techniques require insider access for effective deployment and stress the need for post-download model verification, since small weight changes can preserve normal operation while creating trigger-specific failures.

<details><summary>References</summary>
<ul>
<li><a href="https://arxiv.org/abs/2611.27425">[2611.27425] TrojanMaxxing: One-shotting VLM Backdoors with ...</a></li>
<li><a href="https://arxiv.org/pdf/2611.27425v1">TrojanMaxxing: One-shotting VLM Backdoors with Weight-Space ...</a></li>
<li><a href="https://www.emergentmind.com/papers/2611.27425">TrojanMaxxing: One-shotting VLM Backdoors with Weight-Space ...</a></li>
<li><a href="https://arxiv.org/abs/2611.27920">[2611.27920] Autonomous Parameter Surgery: How LLMs Implant...</a></li>

</ul>
</details>

**Tags**: `#AI Security`, `#Machine Learning`, `#Backdoors`, `#Weight Manipulation`, `#VLM`

---

<a id="item-tech-news-2"></a>
### [UT Dallas Develops DNA CODEC for Encrypted Storage in Human Cells](https://news.utdallas.edu/science-technology/data-storage-in-living-cells-2026/) ⭐️ 8.0/10

The University of Texas at Dallas team has developed a DNA CODEC that compresses, obfuscates, and encrypts digital data for embedding into living human kidney cell genomes. Published in Nature Communications, the technique encoded 272 characters of song data into cell DNA, which remained stable and accurately readable after 10 cell divisions over approximately one month. A separate masking sequence saved as a key is required; without it, the information could correspond to more than 10^179 possible reconstructions.

telegram · zaihuapd · Nov 30, 02:05

**「DNA Storage in Living Cells」** DNA is a dense and durable storage medium for digital information but its use in living cells remains difficult to scale and protect. The DNA CODEC developed by University of Texas at Dallas researchers enables compressed obfuscated encoding for secure in vivo data storage.

**「Impact」** The technology enables secure, traceable genetic records in gene-engineered cells by embedding encrypted digital data directly into living cell DNA, with a population smaller than a raindrop potentially storing hundreds of megabytes and multi-site writing reaching gigabytes.

<details><summary>References</summary>
<ul>
<li><a href="https://phys.org/news/2026-11-dna-storage-human-cells-access.html">DNA storage system holds data in living human cells and protects...</a></li>
<li><a href="https://www.nature.com/subjects/information-theory">Information theory - Latest research and news | Nature</a></li>

</ul>
</details>

**Tags**: `#DNA storage`, `#synthetic biology`, `#biological computing`, `#data encryption`, `#Nature Communications`

---

<a id="item-tech-news-3"></a>
### [ASML and TSMC to Expand EUV Photomask Dimensions](https://cn.nikkei.com/industry/itelectric-appliance/64910-2026-11-30-11-13-41.html) ⭐️ 8.0/10

ASML and TSMC are expanding the dimensions of EUV photomasks from 6 inches square to 6x12 inches. This change is expected to double exposure efficiency and marks the first update to photomask size specifications in over 30 years. The new size is intended for semiconductor processes beyond 2nm, with plans to establish a large-scale pilot line by 2031 and achieve practical use of the updated equipment by 2033.

telegram · zaihuapd · Nov 30, 06:42

**「High-NA EUV Photomask Scaling」** EUV lithography has relied on 6-inch square photomasks for over 30 years to pattern advanced semiconductor features. High-NA EUV systems are required for process nodes beyond 2nm and need larger masks to expand the exposure field size and improve throughput. This format change is expected to roughly double exposure efficiency while preserving the core lithography technology.

**「Doubled EUV Exposure Efficiency」** Semiconductor manufacturers will achieve doubled exposure efficiency for EUV lithography in processes beyond 2nm, enabling higher throughput for advanced chip production as photomask complexity increases with shrinking features.

<details><summary>References</summary>
<ul>
<li><a href="https://cryptobriefing.com/asml-tsmc-12-inch-euv-mask-initiative/">ASML and TSMC launch initiative to transition EUV masks to 12 ...</a></li>
<li><a href="https://interestingengineering.com/innovation/asml-tsmc-high-na-euv-12-inch-photomask-pilot-line">High-NA EUV photomask push targets 12-inch mask pilot line</a></li>
<li><a href="https://en.wikipedia.org/wiki/Photomask">Photomask - Wikipedia</a></li>
<li><a href="https://www.linkedin.com/pulse/lithography-pivot-why-12-inch-photomasks-iw5ff">Why 12-Inch Photomasks Could Change Semiconductor Manufactur</a></li>
<li><a href="https://newsletter.semianalysis.com/p/austrias-silent-monopolies-on-advanced">Austria’s Silent Monopolies On Advanced Semiconductor ...</a></li>

</ul>
</details>

**Tags**: `#EUV lithography`, `#semiconductor manufacturing`, `#TSMC`, `#ASML`, `#advanced nodes`

---

<a id="item-tech-news-4"></a>
### [Regularly Test Failover for Reliability](https://bencane.com/posts/2026-11-25-failover-often/) ⭐️ 7.0/10

Ben Cane&\#x27;s article argues that failover in redundant systems must be tested often to ensure it functions correctly during outages. The post discusses real-world problems with untested backups and failback procedures in high-availability environments. It offers practical advice for administrators to maintain reliable disaster recovery.

hackernews · madflojo · Nov 29, 17:02 · [Discussion](https://news.ycombinator.com/item?id=50689816)

**「Background」** Failover allows automatic switching to backup components in high-availability systems to maintain service during primary failures. The article stresses that these mechanisms require regular testing to prevent bugs from developing in infrequently used code. This is a key practice for ensuring system reliability in redundant architectures.

**「Impact」** Administrators and organizations using failover should test it regularly to avoid unexpected downtime or data issues when failures occur, as untested systems may have subtle problems like monitoring blips during failback.

**「Community Discussion」** Hacker News users highlight the risks of infrequent testing, referencing a bank that avoided failover tests for 14 years. They also share methods like rolling reboots and note that basic tests can miss issues such as firewall state replication problems during failback.

**Tags**: `#failover`, `#high availability`, `#disaster recovery`, `#system reliability`, `#testing`

---

<a id="item-tech-news-5"></a>
### [2 Billion Credentials Exposed in Public Database](https://www.expressvpn.com/research/2billion-credentials-exposed) ⭐️ 7.0/10

ExpressVPN research has identified a publicly accessible database containing nearly 2 billion credentials. The database was discovered through analysis of unsecured storage, exposing user credentials that were not properly protected. This affects users across services who may have reused or used weak passwords, highlighting risks in credential management.

hackernews · basilgohar · Nov 29, 17:26 · [Discussion](https://news.ycombinator.com/item?id=50690043)

**「Synthient Credential Stuffing Threat Data」** The exposure of nearly 2 billion credentials in a publicly accessible database relates to the credential stuffing threat landscape. During 2025, threat-intelligence firm Synthient aggregated 2 billion unique email addresses disclosed in credential-stuffing lists from multiple malicious internet sources, and this data was indexed on Have I Been Pwned. The current leak, uncovered by researcher Jeremiah Fowler and detailed in an ExpressVPN report, involves an unsecured database with approximately 2 billion credential records including emails, passwords, and other sensitive data.

**「Impact」** Users whose credentials appear in the database face heightened risk of account takeovers via credential-stuffing attacks if they reuse any exposed passwords.

**「Community Discussion」** Users asked whether the dataset can be indexed in Have I Been Pwned and shared links to related credential leaks, while recommending KeePass paired with Syncthing for secure password storage and synchronization.

<details><summary>References</summary>
<ul>
<li><a href="https://www.expressvpn.com/research/2billion-credentials-exposed">2 Billion Credentials Exposed in Massive Database Leak</a></li>
<li><a href="https://www.howtogeek.com/2-billion-passwords-are-exposed-and-multiple-malware-strains-behind-the-leak/">2 billion passwords are exposed, and multiple malware strains ...</a></li>
<li><a href="https://haveibeenpwned.com/Breach/SynthientCredentialStuffingThreatData">Have I Been Pwned: Synthient Credential Stuffing Threat Data ...</a></li>

</ul>
</details>

**Tags**: `#data breach`, `#credential leak`, `#security research`, `#password security`, `#cybersecurity`

---

<a id="item-tech-news-6"></a>
### [yetone launches hardlabor.ai to repurpose AI spam accounts for code reviews](https://x.com/yetone/status/2126916411025137941) ⭐️ 7.0/10

Developer yetone launched hardlabor.ai on November 29 to collect AI spam accounts from X that post junk replies. Users can submit discovered accounts for moderation before adding them to the &quot;hard labor pool.&quot; The &quot;Hard Labor skill&quot; can then be installed to integrate these accounts into coding agents for automated read-only tasks such as PR reviews.

telegram · zaihuapd · Nov 29, 11:28

**「Xuanwo&\#x27;s Proposal to Repurpose AI Spam Accounts」** Xuanwo proposed repurposing AI spam accounts on X for coding agent tasks. These accounts post low-quality replies but have unused tokens, so he suggested collecting them into a hard labor pool to perform read-only work like PR reviews.

**「Impact」** Developers using coding agents can automate code review tasks by installing the Hard Labor skill and dispatching accounts from hardlabor.ai.

<details><summary>References</summary>
<ul>
<li><a href="https://x.com/NeoZeonRepublic/status/2126971747933225055">Red Comet on X: &quot;@yetone @xuanwo 好家伙，AI垃圾评论的治理方案居然...</a></li>

</ul>
</details>

**Tags**: `#AI Agents`, `#Code Review`, `#Developer Tools`, `#Spam Repurposing`, `#Open Source`

---

<a id="item-tech-news-7"></a>
### [Ant Group Open-Sources Ming-Image-0.2-Design Model](https://huggingface.co/inclusionAI/Ming-Image-0.2-Design) ⭐️ 7.0/10

Ant Group’s inclusionAI has open-sourced Ming-Image-0.2-Design, a 6 billion parameter visual design model, under the MIT license. The updated model improves complex composition, lighting, and text rendering, enabling generation of e-commerce main images, UI design drafts, and spatial effect images. It leads open-weight text-to-image benchmarks with 1095 Elo on Artificial Analysis, with a layered model plan scheduled for open-sourcing next week.

telegram · zaihuapd · Nov 29, 13:08

**「InclusionAI Ming-Image-0.2-Design Release」** Ant Group’s inclusionAI lab, an open AGI research organization founded in March 2025, has open-sourced Ming-Image-0.2-Design under the MIT license. This 6-billion-parameter model belongs to the Ming-Image family, which focuses on visual-design generation and editable layer decomposition for assets like posters, packaging, and UI elements. The latest version enhances complex composition, lighting, and text rendering, achieving top performance on open-weight text-to-image benchmarks with 1095 Elo.

**「Top Open-Weight Model Now Open Source」** The inclusionAI Ming-Image-0.2-Design model is now available under the MIT license on Hugging Face, allowing developers and organizations to freely generate e-commerce images, UI designs, and renders with a model that leads open-weight benchmarks at 1095 Elo.

<details><summary>References</summary>
<ul>
<li><a href="https://hokai.io/hub/companies/inclusionai">InclusionAI : Ant Group &#x27;s Open AGI Lab (2025 Founded) | Hokai</a></li>
<li><a href="https://huggingface.co/inclusionAI/Ming-Image-0.2-Design">inclusionAI/Ming-Image-0.2-Design · Hugging Face</a></li>
<li><a href="https://github.com/inclusionAI/Ming-Image/tree/main">GitHub - inclusionAI/Ming-Image</a></li>
<li><a href="https://artificialanalysis.ai/image/leaderboard/text-to-image">AA- Image -T2I v2.1 Leaderboard - Top AI Image ... | Artificial Analysis</a></li>
<li><a href="https://comparellm.ai/leaderboards/image_elo">Artificial Analysis Text - to - Image Arena Elo Leaderboard ...</a></li>
<li><a href="https://huggingface.co/spaces/ArtificialAnalysis/Text-to-Image-Leaderboard">Image Arena Leaderboard - a Hugging Face Space by ArtificialAnalysis</a></li>

</ul>
</details>

**Tags**: `#open source`, `#AI model`, `#image generation`, `#visual design`, `#Ant Group`

---

<a id="item-tech-news-8"></a>
### [Nvidia Holds Final Authority Over AI Chip Allocations](https://www.theinformation.com/articles/unpacking-mystery-getting-chip-allocation-nvidia) ⭐️ 7.0/10

Device manufacturer executives state that Nvidia holds the final authority over large AI chip orders allocated to cloud vendors through partners such as Dell and Supermicro. These server makers integrate Nvidia chips into their products before selling them directly to customers. Nvidia CEO Jensen Huang has been closely monitoring chip distribution across cloud clients, a situation that has grown more critical amid concerns over potential AI chip oversupply next year to retain customers using or primarily using Nvidia chips instead of AMD or Google TPU.

telegram · zaihuapd · Nov 30, 01:42

**「Nvidia&\#x27;s Allocation Control Amid AI Hardware Competition」** Nvidia maintains significant influence over the distribution of large AI chip orders to cloud service providers through partnerships with server manufacturers such as Dell and Supermicro. This strategy aims to ensure that major cloud customers remain committed to Nvidia&\#x27;s GPUs rather than switching to competitors like AMD or Google&\#x27;s custom Tensor Processing Units. Google&\#x27;s development of its own AI accelerators represents a key earlier development in the competitive AI hardware ecosystem, as highlighted in analyses comparing it directly to Nvidia&\#x27;s offerings.

**「Impact」** Cloud vendors may have their ability to scale AI operations with Nvidia chips constrained by Nvidia&\#x27;s allocation decisions through partners like Dell and Supermicro, affecting their options to switch to AMD or Google TPU.

<details><summary>References</summary>
<ul>
<li><a href="https://www.youtube.com/watch?v=dwWuuis_dgE">NVIDIA GPU против Google TPU за 5 минут - YouTube</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#AI chips`, `#chip allocation`, `#cloud computing`, `#hardware competition`

---

<a id="item-tech-news-9"></a>
### [Amazon Plans to Sell Self-Developed AI Chips to Other Enterprises](https://www.ithome.com/1/034/264.htm) ⭐️ 7.0/10

Amazon CEO Andy Jassy announced in the company&\#x27;s recent earnings call that it will sell its self-developed AI chips directly to other enterprises rather than renting them out. This change could create a business with an annual scale of $50 billion. Founder Jeff Bezos believes the venture may become the fourth major pillar after Prime, online shopping, and AWS, with the business growing more than 100% year-on-year and potentially doubling to $100 billion by the end of 2027.

telegram · zaihuapd · Nov 30, 05:55

**「Amazon&\#x27;s Custom AI Chip Business Evolution」** Amazon has primarily rented the usage rights of its self-developed AI chips. CEO Andy Jassy stated that switching to direct sales could scale the chip department to a $50 billion annual business. Founder Jeff Bezos believes this initiative is likely to become the fourth major pillar after Prime membership, online shopping, and AWS.

**「Enterprise Access to Competing AI Chips」** Other enterprises could purchase Amazon&\#x27;s self-developed AI chips, which the company states are capable of challenging NVIDIA, AMD, and Google&\#x27;s offerings, thereby providing them with alternative high-performance AI hardware options.

<details><summary>References</summary>
<ul>
<li><a href="https://www.geekwire.com/2026/jeff-bezos-says-this-business-is-becoming-amazons-next-pillar/">Jeff Bezos says this business is becoming Amazon’s next ‘pillar’</a></li>
<li><a href="https://www.bloomberg.com/news/features/2026-11-29/amazon-s-ai-chip-ambitions-set-it-on-a-course-to-compete-with-nvidia">Amazon’s AI Chip Ambitions Set It on a Course to Compete With ...</a></li>

</ul>
</details>

**Tags**: `#Amazon`, `#AI Chips`, `#Custom Hardware`, `#NVIDIA`, `#AWS`

---

<a id="item-tech-news-10"></a>
### [Claude AI Assists Amateur Astronomer in Dwarf Planet Discovery](https://www.joshuawolk.com/writing/claude-and-i-found-a-dwarf-planet-candidate) ⭐️ 6.0/10

An amateur astronomer collaborated with Claude AI to analyze images from the Vera C. Rubin Observatory and identify a dwarf planet candidate. The AI handled image analysis, trajectory fitting, and evaluation of orbital hypotheses. This collaboration demonstrates AI&\#x27;s potential to assist in astronomical discoveries as large-scale telescope surveys generate public data.

hackernews · nhatcher · Nov 29, 23:39 · [Discussion](https://news.ycombinator.com/item?id=50693649)

**「Vera Rubin Observatory Survey」** The Vera Rubin Observatory in Chile is on a mission to map the entire southern sky every couple of nights, searching for faint and fast-moving cosmic objects, and its data is made publicly available. This large-scale public survey has created new opportunities for amateur astronomers to contribute to solar system object discoveries by leveraging AI for image analysis and trajectory fitting.

**「Community Discussion」** Comments credited the Vera C. Rubin Observatory&\#x27;s repeated sky scans as the main driver for such discoveries, with AI acting as a supportive tool. Users noted the need for professional astronomer verification and expressed excitement about more amateur contributions from public data.

<details><summary>References</summary>
<ul>
<li><a href="https://www.scientificamerican.com/article/amateur-astronomers-and-ai-spot-a-potential-dwarf-planet/">Amateur astronomers and AI spot a potential dwarf planet</a></li>
<li><a href="https://www.joshuawolk.com/writing/claude-and-i-found-a-dwarf-planet-candidate">Claude and I Found a Dwarf Planet Candidate</a></li>
<li><a href="https://www.sciencenews.org/article/halloween-astronomers-dwarf-planet">This Halloween, amateur astronomers may be in for a dwarf planet ...</a></li>

</ul>
</details>

**Tags**: `#AI`, `#Astronomy`, `#Scientific Discovery`, `#Vera Rubin Observatory`, `#Orbital Mechanics`

---

<a id="item-tech-news-11"></a>
### [Anthropic Reports Breakthrough in Theoretical Cryptanalysis](https://twitter.com/AndrewCurran_/status/2127127873802911864) ⭐️ 6.0/10

Anthropic announced a claimed major breakthrough in theoretical cryptanalysis. The development, shared via a Twitter post, positions AI as a tool for advancing cryptanalysis research. It has generated discussion on Hacker News, where users question its novelty and broader implications for the field.

hackernews · bifftastic · Nov 29, 19:54 · [Discussion](https://news.ycombinator.com/item?id=50691466)

**「Prior AI Cryptanalysis Research」** Anthropic&\#x27;s July 2026 research demonstrated that Claude could be scaffolded to autonomously discover cryptographic weaknesses in AES, including hypothesis generation, experimental validation, and design of improved attacks. This earlier effort established the feasibility of large language models for theoretical cryptanalysis, providing the prerequisite context for subsequent claims of breakthroughs.

**「Impact」** The announcement does not require immediate changes to cryptographic standards such as ECC or AES, as it builds on prior work without posing an immediate threat to existing systems.

**「Community Discussion」** Hacker News commenters note that the announcement appears to build on Anthropic&\#x27;s July blog post about discovering cryptographic weaknesses with Claude, describing it as useful but not revolutionary. Some users question its broader implications and potential hype.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/research/discovering-cryptographic-weaknesses">Discovering cryptographic weaknesses with Claude \ Anthropic</a></li>

</ul>
</details>

**Tags**: `#cryptanalysis`, `#artificial intelligence`, `#computer security`, `#cryptography`, `#theoretical research`

---

<a id="item-tech-news-12"></a>
### [Simon Willison on AI Coding Agents Impacting Software Engineering](https://simonwillison.net/2026/Nov/29/lennys-podcast/) ⭐️ 6.0/10

Widespread adoption of AI coding agents has transformed software engineering practices over the past twelve months. In a follow-up to his April podcast, Simon Willison on Lenny Rachitsky&\#x27;s show states that while the ability to type out code is fading, core engineering skills around understanding what&\#x27;s possible to build, evaluating trade-offs, ensuring performance and security remain essential responsibilities. He believes experienced engineers will continue to be needed to operate these tools effectively and shift the role toward management, with a prediction check noting that 50% of engineers are now writing 95% of their code using AI.

rss · Simon Willison · Nov 29, 23:58

**「Follow-up to April Lenny&\#x27;s Podcast」** This episode is a follow-up to Simon Willison&\#x27;s April appearance on Lenny Rachitsky&\#x27;s podcast, where he first discussed the effects of AI coding agents on software engineering. The current conversation analyzes changes over the past twelve months, including the fading role of manual coding and the enduring value of engineering skills in architecture, trade-offs, performance, and security.

**「AI Coding Agents Create Workplace Paralysis」** AI coding agents have increased code output by 30% with no statistically significant rise in shipped work, leading to workplace paralysis among developers and underscoring that experienced engineers remain essential for strategic decisions, trade-offs, performance, and security.

<details><summary>References</summary>
<ul>
<li><a href="https://simonwillison.net/2026/Nov/29/lennys-podcast/">Lenny’s Podcast: Coding is solved—now what do we do?—Simon ...</a></li>
<li><a href="https://www.lennysnewsletter.com/p/coding-is-solvednow-what-do-we-do">Coding is solved—now what do we do? | Simon Willison</a></li>
<li><a href="https://podcasts.apple.com/us/podcast/coding-is-solved-now-what-do-we-do-simon-willison/id1627920305?i=1000804677225">Coding is solved—now what do we do? | Simon Willison</a></li>
<li><a href="https://www.normaltech.ai/p/why-ai-hasnt-replaced-software-engineers">Why AI hasn’t replaced software engineers , and won’t</a></li>
<li><a href="https://www.businessinsider.com/ai-coding-tools-software-engineers-workplace-paralysis-2026-6">The AI Coding Boom Is Creating Workplace Paralysis - Business Insider</a></li>
<li><a href="https://www.ayautomate.com/blog/ai-coding-agents-code-review-bottleneck">AI Coding Productivity Study : 30% More Code , Flat Output</a></li>

</ul>
</details>

**Tags**: `#AI coding agents`, `#software engineering`, `#podcast`, `#Simon Willison`, `#Lenny Rachitsky`

---

<a id="item-tech-news-13"></a>
### [Ministry of Education Issues 2026 AI Literacy Framework for K-12 Students](http://www.moe.gov.cn/jyb_xwfb/gzdt_gzdt/s5987/202611/t20261130_1460032.html) ⭐️ 6.0/10

The Chinese Ministry of Education has issued the 2026 edition of the AI Literacy Framework for Primary and Secondary School Students, centered on the core concept of &quot;human dominance in human-AI collaboration.&quot; The framework builds a literacy system across four dimensions—values, knowledge, skills, and thinking—with 12 indicators, guiding students to correctly understand and reasonably use artificial intelligence while cultivating independent thinking, problem-solving, and innovative creation capabilities. It targets three school stages: primary \(perception and experience\), junior high \(understanding and application\), and senior high \(comprehensive innovation\), serving as the basis for advancing AI education in curriculum construction, teaching practices, resource development, and evaluation reforms. Local authorities must incorporate student AI literacy into education quality assessments and comprehensive quality evaluations, establishing tiered ongoing monitoring mechanisms.

telegram · zaihuapd · Nov 30, 03:09

**「K-12 AI Literacy Framework」** The 2026 edition of the framework updates earlier Ministry of Education guidelines for AI education in primary and secondary schools. It organizes student competencies into four dimensions—values, knowledge, skills, and thinking—across three stages \(primary, junior high, and senior high\) to support human-AI collaboration and innovation.

**「Impact」** This policy will require local education departments to integrate AI literacy into student evaluation systems and establish segmented monitoring mechanisms for AI education across school levels.

**Tags**: `#AI literacy`, `#education policy`, `#China`, `#K-12 curriculum`, `#curriculum framework`

---

<a id="item-tech-news-14"></a>
### [Google Admits False Positive Developer Account Ban](https://x.com/NewsFromGoogle/status/2127222026578563134) ⭐️ 6.0/10

Google has admitted that a developer&\#x27;s account was mistakenly banned due to a false positive in its automated anti-hijacking system. The incident involved developer Noah, who was suspended while using the Antigravity programming tool. The ban was triggered when a long-dormant account was reactivated for a trial, unrelated to Gemini or Antigravity. Google promises that AI policy violations will only result in the suspension of the specific AI service, without affecting the main account, and plans to expand SMS-based self-service account unlocking.

telegram · zaihuapd · Nov 30, 03:48

**「Background on Google&\#x27;s Anti-Hijacking System」** Google&\#x27;s developer accounts include security measures to detect and prevent hijacking attempts. The false positive occurred when the anti-hijacking system flagged a reactivation of a dormant account as suspicious activity.

**「Impact on Affected Developers」** The developer Noah and other Antigravity users may encounter similar false positives, but Google&\#x27;s commitment ensures AI violations do not suspend the main account, allowing continued use of other services like Gmail and payments.

**Tags**: `#Google`, `#Developer Accounts`, `#AI Policy`, `#Account Suspension`, `#False Positive`

---

<a id="item-tech-news-15"></a>
### [Jensen Huang to Skip GTC Keynote for Congressional Hearings](https://www.nvidia.com/gtc/dc/conference-schedule/?hl=zh-CN) ⭐️ 6.0/10

Jensen Huang is expected to skip the main keynote at the GTC conference in Washington, DC, from November 30 to December 3. Executives including Ian Buck will present instead, covering topics such as physical AI, agents, and sovereign AI. This will be the first time Huang has missed the keynote since founding the company in 2009. The change results from a conflict with congressional hearings on chip export controls and national security, including a December 1 House closed briefing and a December 3 Senate Banking Committee public hearing.

telegram · zaihuapd · Nov 30, 04:21

**「GTC Schedule Conflict with Congressional Hearings」** NVIDIA&\#x27;s GTC developer conference is taking place in Washington, D.C., for the first time this year. The event&\#x27;s schedule overlaps with US congressional hearings on chip export controls and national security matters, causing CEO Jensen Huang to skip the main keynote. Executives such as Ian Buck will present on December 1, covering topics including physical AI, agents, and sovereign AI.

<details><summary>References</summary>
<ul>
<li><a href="https://www.kucoin.com/news/flash/nvidia-ceo-jensen-huang-to-skip-gtc-dc-2026-keynote-for-congressional-meetings">Nvidia CEO Jensen Huang to Skip GTC DC 2026 Keynote for ...</a></li>
<li><a href="https://cryptobriefing.com/nvidia-jensen-huang-skip-gtc-dc-2026/">Nvidia CEO Jensen Huang expected to skip public events at GTC ...</a></li>
<li><a href="https://www.freepressjournal.in/tech/jensen-huang-dropped-from-nvidia-gtc-washington-speaker-lineup-ahead-of-us-congressional-hearings">Jensen Huang Dropped From Nvidia GTC Washington Speaker ...</a></li>

</ul>
</details>

**Tags**: `#NVIDIA`, `#GTC Conference`, `#Jensen Huang`, `#US Congress`, `#AI Policy`

---

<a id="item-tech-news-16"></a>
### [DeepSeek V4.1-Flash-1017 Surpasses 100 Trillion Tokens Weekly](https://www.yicai.com/news/103459685.html) ⭐️ 5.0/10

OpenRouter data for the week of November 23-29 shows DeepSeek&\#x27;s V4.1-Flash-1017 model generated 100 trillion tokens in calls, up 54% week-over-week and comprising nearly 40% of the platform&\#x27;s total usage. This sets a new record for the platform&\#x27;s single most-called model. Chinese models occupied 7 of the top 10 spots in call volume, totaling 165.94 trillion tokens compared to 18.27 trillion for US models, a 9x lead.

telegram · zaihuapd · Nov 30, 09:31

**「DeepSeek Model Usage Growth on OpenRouter」** OpenRouter is a platform that aggregates API access to multiple large language model providers and publishes weekly token-usage statistics. An analysis of OpenRouter data shows DeepSeek&\#x27;s weekly token calls grew from approximately 7.22 trillion in late July to 62 trillion in November, a ninefold increase. This trend has elevated DeepSeek&\#x27;s V4.1-Flash-1017 model to a leading position on the platform.

<details><summary>References</summary>
<ul>
<li><a href="https://www.youtube.com/watch?v=8GMHfzL8zS0">【獨家觀點】 DeepSeek ... - YouTube</a></li>
<li><a href="https://openrouter.ai/">OpenRouter</a></li>

</ul>
</details>

**Tags**: `#AI Model Usage`, `#DeepSeek`, `#OpenRouter`, `#LLM Popularity`, `#Chinese AI`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Baidu Plans First Cash Dividend](https://finance.eastmoney.com/a/202611303942607580.html) ⭐️ 6.0/10

Baidu announced plans to consider its first cash dividend at a December 10 board meeting. The company cited its net cash of 133 billion RMB as of the end of Q3 and positive operating cash flow for five consecutive quarters.

telegram · zaihuapd · Nov 30, 02:25

**「Background」** Baidu issued a Hong Kong Exchange announcement on November 30 stating that its board will meet on December 10 to discuss the first cash dividend.

**Tags**: `#Baidu`, `#Dividend`, `#AI`, `#Cash Reserves`, `#Hong Kong Exchange`

---
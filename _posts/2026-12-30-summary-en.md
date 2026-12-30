---
layout: default
title: "Horizon Summary: 2026-12-30 (EN)"
date: 2026-12-30
lang: en
---

> From 39 items, 16 important content pieces were selected

---

**Technology News**
1. [26-Year-Old glibc Bug Allows Root Without Password](#item-tech-news-1) ⭐️ 8.0/10
2. [Why is everyone making the same game?](#item-tech-news-2) ⭐️ 7.0/10
3. [Nadella Questions AI&\#x27;s Benefit to Daily Life](#item-tech-news-3) ⭐️ 7.0/10
4. [Telegram Releases TinyASR Open-Source ASR Model for 75 Languages](#item-tech-news-4) ⭐️ 7.0/10
5. [NVIDIA Customers Explore Google and AMD AI Chip Alternatives](#item-tech-news-5) ⭐️ 7.0/10
6. [ByteDance Releases SeedWorld World Model](#item-tech-news-6) ⭐️ 7.0/10
7. [South Korea Pilots Youth AI Job Subsidy](#item-tech-news-7) ⭐️ 7.0/10
8. [HN thread recommends short information-dense books](#item-tech-news-8) ⭐️ 6.0/10
9. [Software innovation from removing layers](#item-tech-news-9) ⭐️ 6.0/10
10. [Sony PlayStation Privacy Policy Update for AI Data Use](#item-tech-news-10) ⭐️ 6.0/10
11. [Building a 10M-Parameter LLM Chatbot Botchen](#item-tech-news-11) ⭐️ 5.0/10
12. [QR Code Inspired by Go Game with Father](#item-tech-news-12) ⭐️ 5.0/10
13. [Privacy as Means Not Goal: CCC Talk](#item-tech-news-13) ⭐️ 5.0/10
14. [Amos Wenger on AI Expanding Programming Agency](#item-tech-news-14) ⭐️ 5.0/10
15. [RTX 5090 Smuggled from South Korea to China](#item-tech-news-15) ⭐️ 5.0/10
16. [Google Tests On-Device Offline Gemini with Gemma 4](#item-tech-news-16) ⭐️ 5.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [26-Year-Old glibc Bug Allows Root Without Password](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

A 26-year-old vulnerability in glibc enabling local privilege escalation to root without a password has been fixed. The flaw was triggered by setting a specific language environment variable, specifically using a UTF-7 encoded charset name in locale settings. An AI agent discovered it while testing German error messages on Ubuntu, Debian, and Fedora systems. The bug allowed memory writes with root privileges and was patched on December 8.

hackernews · MrFinch · Dec 29, 20:01 · [Discussion](https://news.ycombinator.com/item?id=51109070)

**「glibc Locale Handling」** glibc is the GNU C Library providing essential runtime functions for Linux and Unix systems. The vulnerability occurs in locale charset name processing, which accepts programmable substitution rules, ignores unknown options, and uses UTF-7 encoding to smuggle bytes that alter string lengths computed by functions such as strlen. This combination enabled unintended memory writes with elevated privileges.

**「Privilege Escalation Risk」** Affected users on glibc-based Linux distributions can escalate to root by configuring locale settings, though the fix requires immediate glibc updates. The issue also impacts setuid programs that initialize with glibc.

**「Community Reactions」** Comments emphasize that string operations in glibc are error-prone and highlight how the UTF-7 smuggling and programmable charset rules enabled the exploit. One user noted that AI vulnerability discovery has validated GrapheneOS criticisms of the desktop Linux stack.

**Tags**: `#glibc`, `#privilege escalation`, `#Linux security`, `#vulnerability`, `#open source`

---

<a id="item-tech-news-2"></a>
### [Why is everyone making the same game?](https://hkattelu.com/blog/why-is-everyone-making-the-same-game/) ⭐️ 7.0/10

The blog post &quot;Why is everyone making the same game?&quot; published on Hacker News analyzes the trend of everyone making the same game, attributing it to generative AI tools. This change affects indie game developers and players in the game market. The post references past creative platform eras, including RPG Maker Final Fantasy ripoffs and Flash browser games.

hackernews · chungusman · Dec 29, 22:09 · [Discussion](https://news.ycombinator.com/item?id=51110905)

**「Social Media Game Title Trends」** The blog post describes experiencing a sense of déjà vu upon opening social media feeds, where title screens for the game Neon Breaker are shown side by side in Chinese and English. This observation is presented in a piece categorized under Games and AI, highlighting the intersection of artificial intelligence and game development trends.

**「Community Discussion」** HN comments discuss the trend, with one user recalling that in RPG Maker communities over 20 years ago, most games were Final Fantasy ripoffs and the proportions of successful games remained consistent. Another commenter identifies AI capabilities as the common denominator, noting the incentive to use up AI quotas on profitable ideas and the sunk cost fallacy in tool subscriptions.

<details><summary>References</summary>
<ul>
<li><a href="https://hkattelu.com/blog/why-is-everyone-making-the-same-game/">Why is everyone making the same game ? · Himanshu&#x27;s Blog</a></li>

</ul>
</details>

**Tags**: `#AI`, `#Game Development`, `#Generative AI`, `#Indie Games`, `#Hacker News`

---

<a id="item-tech-news-3"></a>
### [Nadella Questions AI&\#x27;s Benefit to Daily Life](https://www.windowscentral.com/microsoft/microsoft-ceo-admits-hes-not-convinced-ai-is-improving-peoples-lives-i-sometimes-catch-myself-wondering-whether-any-of-this-will-actually-leave-people-better-off) ⭐️ 7.0/10

Microsoft CEO Satya Nadella expressed skepticism about whether AI is truly improving ordinary people&\#x27;s lives. He noted that scaling AI models often feels like gaining superpowers, but he sometimes wonders if any of this will actually leave people better off. Drawing an analogy to the Renaissance, Nadella argued that while history is full of good things, not all participants benefited equally, and the goal should be to improve current well-being rather than just create things that later generations admire. He admitted that the AI industry has yet to prove that this technology can make most people&\#x27;s lives better.

telegram · zaihuapd · Dec 29, 13:24

**「Background」** The Renaissance analogy compares AI development to a historical period of profound change that transformed culture but did not equally benefit all individuals. Nadella&\#x27;s comments reflect on the rapid scaling of AI models, which has created a sense of superhuman capability among those involved in the technology.

**Tags**: `#artificial intelligence`, `#Satya Nadella`, `#Microsoft`, `#AI societal impact`, `#technology industry`

---

<a id="item-tech-news-4"></a>
### [Telegram Releases TinyASR Open-Source ASR Model for 75 Languages](https://github.com/dkaraush/tinyasr) ⭐️ 7.0/10

Telegram has released TinyASR, an open-source speech recognition library featuring an INT4-quantized Zipformer model that supports 75 languages. The model, approximately 30–38 MiB in size, runs efficiently on edge devices including mobile phones, personal computers, and web browsers via WebAssembly. It is free for commercial use and has been positioned by Pavel Durov as the top-ranked model on Hugging Face for multilingual speech-to-text tasks.

telegram · zaihuapd · Dec 29, 16:11

**「Prerequisites for the TinyASR Release」** Telegram released TinyASR, a lightweight speech recognition library and collection of quantized INT4 models for 75 languages with a download size of approximately 30–38 MiB per model. These models support efficient on-device deployment on mobile, desktop, and browser platforms through WebAssembly. Pavel Durov stated that Telegram’s TinyASR is now the \#1 model on Hugging Face across all categories and the best on-device speech-to-text model in 75 languages; it was trained for Telegram apps but is free for anyone to use in their own projects.

**「Impact」** Developers and organizations can integrate this high-performance ASR system into their applications without licensing fees, enabling on-device deployment for improved privacy and reduced latency in speech recognition tasks.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/dkaraush/tinyasr">GitHub - dkaraush/tinyasr: Lightweight speech recognition ...</a></li>
<li><a href="https://x.com/durov/status/2137949554876313742">Pavel Durov on X: &quot;Telegram’s TinyASR is now the #1 model on ...</a></li>
<li><a href="https://github.com/dkaraush/tinyasr/tree/main/models">tinyasr/models at main · dkaraush/tinyasr · GitHub</a></li>

</ul>
</details>

**Tags**: `#speech recognition`, `#open source`, `#AI models`, `#edge AI`, `#machine learning`

---

<a id="item-tech-news-5"></a>
### [NVIDIA Customers Explore Google and AMD AI Chip Alternatives](https://www.reuters.com/world/nvidias-grip-ai-market-loosens-huangs-troubles-persist-2026-12-29/) ⭐️ 7.0/10

NVIDIA customers are increasingly open to discussing alternatives to its AI chips, including Google and AMD options, according to Reuters citing sources. Google targets 2027 production parity with NVIDIA, while Meta has agreed to lease the majority of TPU capacity from a joint venture between Google and Blackstone for 2027. NVIDIA expects 75% revenue growth in its next fiscal year despite ongoing supply shortages, and Microsoft plans to continue developing its own chips independently.

telegram · zaihuapd · Dec 30, 02:09

**「Custom AI Chips from Hyperscalers」** Custom ASICs, or application-specific integrated circuits, are now being designed by all the major hyperscalers, from Google&\#x27;s TPU to Amazon&\#x27;s Trainium and OpenAI&\#x27;s plans with Broadcom. The AI chip market was valued at close to 169 billion U.S. dollars in 2026, with the market&\#x27;s year-over-year growth running at nearly 78 percent. Comparisons of top AI chips illustrate the competitive landscape between NVIDIA&\#x27;s GPUs and these custom silicon solutions.

**「Customers Gain Google TPU Alternative」** Meta has agreed to lease most of the 2027 TPU capacity from the Crux AI joint venture between Google and Blackstone, providing a direct alternative to NVIDIA chips for AI training. Google&\#x27;s target to match NVIDIA production volume by 2027 further supports diversification for major customers including Meta and Microsoft.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2025/11/21/nvidia-gpus-google-tpus-aws-trainium-comparing-the-top-ai-chips.html">Nvidia Blackwell, Google TPUs, AWS Trainium: Comparing top AI ...</a></li>
<li><a href="https://www.statista.com/topics/6153/artificial-intelligence-ai-chips/">AI chips - statistics &amp; facts | Statista</a></li>
<li><a href="https://hakia.com/tech-insights/ai-chip-wars/">The AI Chip Wars: NVIDIA, AMD, and Custom Silicon Explained ...</a></li>
<li>Nvidia faces rising chip competition as customers weigh Google and AMD - Reuters By Investing.com</li>
<li>Google&#x27;s TPU Output to Match Nvidia Next Year as Meta Turns to Leasing, Cracks Appear in AI Chip Monopoly — BigGo Finance</li>
<li>Nvidia&#x27;s grip on AI market loosens as Huang&#x27;s troubles persist | Reuters</li>

</ul>
</details>

**Tags**: `#NVIDIA AI chips`, `#Google TPU`, `#AMD competition`, `#AI hardware market`, `#Meta Google partnership`

---

<a id="item-tech-news-6"></a>
### [ByteDance Releases SeedWorld World Model](https://mp.weixin.qq.com/s/VaHAb42hmulKEKkz_8ZdrQ) ⭐️ 7.0/10

ByteDance&\#x27;s Seed team released SeedWorld, an interactive AI world model, on December 29. The 1.0 Preview version claims leadership on five public benchmarks, with a physical prediction score of 61.00 exceeding the second-place result of 55.10. It generates controllable virtual environments from text prompts or images for real-time interaction, supporting control of perspective, object motion, and events via keyboard, mouse, or text commands, plus dragging objects to define trajectories with synchronized audio. The preview targets invited enterprises for applications including robotics training to raise real-task success rates, with others eligible for a waitlist.

telegram · zaihuapd · Dec 30, 03:04

**「Interactive AI World Models」** Interactive world models are generative AI systems that create and control dynamic virtual environments from user inputs such as text prompts or images. ByteDance&\#x27;s Seed team has developed SeedWorld as a real-time interactive world model, with the 1.0 Preview version now being integrated into ByteDance&\#x27;s Dreamina creative suite following its initial presentation at the Volcano Engine FORCE conference.

**「Robotics and AI Applications」** Invited enterprises can now integrate the SeedWorld 1.0 Preview into their workflows to develop interactive virtual environments and train robots, potentially improving simulation-based task performance through higher physical prediction accuracy.

<details><summary>References</summary>
<ul>
<li><a href="https://aicrier.com/post/m62tw0fwsezvzet2jnsb">Dreamina to add ByteDance SeedWorld model — AICrier</a></li>

</ul>
</details>

**Tags**: `#World Models`, `#AI`, `#ByteDance`, `#Robotics`, `#Benchmark`

---

<a id="item-tech-news-7"></a>
### [South Korea Pilots Youth AI Job Subsidy](https://www.korea.kr/news/policyNewsView.do?newsId=148978931) ⭐️ 7.0/10

South Korea&\#x27;s Ministry of Employment and Labor and the Korea Institute for Advancement of Technology announced on December 29 a pilot &quot;Youth AI First Job Experience Support Project&quot; starting next year. Companies hiring unemployed youth who completed government AI training or engaging in AI transformation projects will receive subsidies of up to 2.35 million KRW per youth per month, including 2.25 million KRW in wages and 100,000 KRW for mentoring. Eligible applicants are AI development or supply companies with five or more employees or AI transformation projects by companies with 10 to 999 employees. The application period is from January 6 to 21 next year.

telegram · zaihuapd · Dec 30, 04:21

**「Background on AI Training Support」** South Korea has advanced AI workforce development through government training programs for young people. The pilot subsidy program announced on December 29 supports companies hiring these trained youth or those undertaking AI transformation projects.

**「Impact on Companies and Youth」** Eligible companies will receive government subsidies to hire and mentor young people who completed government AI training, directly supporting AI job creation.

**Tags**: `#AI employment subsidy`, `#South Korea policy`, `#youth AI training`, `#company incentives`, `#tech workforce`

---

<a id="item-tech-news-8"></a>
### [HN thread recommends short information-dense books](https://news.ycombinator.com/item?id=51109767) ⭐️ 6.0/10

The Hacker News Ask HN post &\#x27;Ask HN: Best short but information dense books?&\#x27; received community recommendations for concise yet highly informative books on programming and logic. The original post highlights &\#x27;The Machinery of Life&\#x27; as an example that explains protein synthesis and cellular processes in about 150 pages with visualizations. Users pointed to texts like &\#x27;The C Programming Language&\#x27; by Kernighan and Ritchie and &\#x27;The Little Schemer&\#x27; for delivering high &\#x27;eurekas per second&\#x27; in learning.

hackernews · ex-aws-dude · Dec 29, 20:50

**「Background on information-dense learning」** The request for short books with high information density aligns with efficient learning approaches that prioritize rapid insight, as referenced in the post. The Oxford A Very Short Introductions series offers a broad collection of accessible explanations on diverse topics, making complex subjects understandable in brief formats.

**「Community suggestions」** Comments suggest several titles including &\#x27;All I Really Need to Know I Learned in Kindergarten&\#x27; by Robert Fulghum, &\#x27;Gödel&\#x27;s Proof&\#x27; by Ernest Nagel and James R. Newman, &\#x27;A Million Random Digits&\#x27; from the RAND Corporation, and &\#x27;Symbolic Logic&\#x27; by Lewis Carroll. The C Programming Language is specifically praised for its 160-page concise coverage of the language and lower-level details, while the Oxford A Very Short Introductions series is recommended as a non-book resource for any topic.

**Tags**: `#books`, `#programming`, `#computer science`, `#hacker news`, `#learning`

---

<a id="item-tech-news-9"></a>
### [Software innovation from removing layers](https://serce.me/posts/2026-12-29-the-next-wave-of-software-innovation-will-come-from-removing-layers) ⭐️ 6.0/10

A Hacker News post argues that the next wave of software innovation will come from removing abstraction layers rather than adding more. The author advocates for simpler direct implementations over complex layered architectures in software systems. This opinion targets software developers and architects seeking to simplify their designs.

hackernews · theanonymousone · Dec 29, 15:33 · [Discussion](https://news.ycombinator.com/item?id=51105149)

**「History of Software Abstraction Layers」** Since the earliest days of programming, we&\#x27;ve faced the challenge of creating larger and larger software systems, and the only way we&\#x27;ve managed to get this far is by adding layer upon layer of abstraction. This approach has enabled the development of complex software but often introduces unnecessary indirection that can limit innovation.

**「Community Discussion」** Community members debate the necessity of abstractions, with one commenter favoring nature-inspired simplicity while another argues that AI agents will require and benefit from more layers. A user shared replacing CI/CD tools with a basic deploy.sh script, illustrating the elimination of specialized services that simplify tasks for developers.

<details><summary>References</summary>
<ul>
<li><a href="https://serce.me/posts/2026-12-29-the-next-wave-of-software-innovation-will-come-from-removing-layers">The next wave of software innovation will come from removing ...</a></li>

</ul>
</details>

**Tags**: `#software architecture`, `#abstraction layers`, `#minimalism`, `#software philosophy`, `#AI agents`

---

<a id="item-tech-news-10"></a>
### [Sony PlayStation Privacy Policy Update for AI Data Use](https://therecord.media/playstation-privacy-policy-ai) ⭐️ 6.0/10

Sony updated its PlayStation privacy policy effective September 29 to allow personal data to be used for developing and training AI and machine learning models. The change was communicated to users via email after Christmas. No opt-out option exists for this data usage, though users may limit data collection, disable targeted advertising, and disable voice transcription collection. Sony stated the update makes the policy more consistent and easier to understand, but did not specify which data would be used or confirm if it has been deployed.

telegram · zaihuapd · Dec 30, 01:24

**「Sony PlayStation Privacy Policy Update for AI Training」** Sony updated its PlayStation privacy policy to explicitly allow personal data to be used for artificial intelligence and machine learning model training. This revision in Version 10 of the policy took effect on September 29 and was communicated to users via email after the Christmas holiday. Reports suggest the practice of using such data for AI training has been ongoing for months.

**「PlayStation Data May Train AI Models Without Opt-Out」** Sony&\#x27;s updated PlayStation privacy policy permits personal data to be used for AI and machine learning model development with no opt-out option, affecting millions of users who can only restrict data collection, disable targeted advertising, or stop voice transcription collection.

<details><summary>References</summary>
<ul>
<li>Sony updates PlayStation privacy policy with AI rules users can&#x27;t opt out of - Notebookcheck News</li>
<li>PlayStation Quietly Changes Privacy Policy, and Your Data Can Now Train AI</li>
<li>PlayStation has been training AI on your personal data for months | The Verge</li>
<li>PlayStation Quietly Changes Privacy Policy, and Your Data Can Now Train AI</li>
<li>Sony’s PlayStation Privacy Policy uses your personal data for AI training, with no way to opt out</li>
<li>Sony updates PlayStation privacy policy with AI rules users can&#x27;t opt out of - Notebookcheck News</li>

</ul>
</details>

**Tags**: `#AI Privacy`, `#Sony PlayStation`, `#Data Usage`, `#Machine Learning`, `#Tech Industry`

---

<a id="item-tech-news-11"></a>
### [Building a 10M-Parameter LLM Chatbot Botchen](https://media.ccc.de/v/40c3-3594-small-quirky-needy-building-language-models-from-scratch) ⭐️ 5.0/10

Aurelie Herbelot presented a 38-minute talk at the 40th Chaos Communication Congress demonstrating the construction of a 10M-parameter language model chatbot named Botchen. The model was trained on approximately 300,000 words using a Flask-based conversational application and is themed around small animals and environmentalism. This serves as an art project to highlight limitations of large language models and make LLM development more accessible.

hackernews · freelaptops · Dec 29, 16:30 · [Discussion](https://news.ycombinator.com/item?id=51106023)

**「Background」** The talk illustrates the feasibility of training small-scale language models from scratch on limited data using open-source tools and frameworks such as Flask. Earlier work in the field has established that models with millions of parameters can be trained and deployed locally, enabling personalized chatbots without relying on massive cloud infrastructure.

**「Impact」** The project allows hobbyists and educators to experiment with custom language model training on modest hardware, fostering awareness of model limitations while raising questions about privacy in decentralized setups.

**「Community Discussion」** Users noted the talk&\#x27;s slides on linguistic omissions such as negation and quantification that models fail to express well, and questioned whether similar models could run on consumer hardware with 8GB of VRAM.

**Tags**: `#machine learning`, `#artificial intelligence`, `#llm`, `#open source`, `#education`

---

<a id="item-tech-news-12"></a>
### [QR Code Inspired by Go Game with Father](https://mainichi.jp/english/articles/20261228/p2a/00m/0na/011000c) ⭐️ 5.0/10

Japanese engineer Masahiro Hara drew inspiration for the QR code from playing the board game Go with his father while researching barcode patterns. The article details how Hara and colleagues examined printed materials to identify a black-white-black-white-black width ratio of 1:1:3:1:1 after three months of checking about 6,000 pages. This historical detail offers insight into the innovative thinking that led to the development of the QR code.

hackernews · giuliomagnifico · Dec 29, 17:06 · [Discussion](https://news.ycombinator.com/item?id=51106581)

**「History of Barcode Evolution」** Japanese automaker Denso used one-dimensional UPC barcodes for tracking parts in factories and warehouses before the advent of two-dimensional codes. To address limitations in data capacity and scanning speed, engineer Masahiro Hara developed the QR code in 1994. This innovation built on earlier barcode technologies by incorporating more complex patterns for greater information density.

**「Community Links and Analogies」** The HN discussion includes a recommendation for a Veritasium video covering the QR code&\#x27;s history and an interview with Hara. Commenters also suggested Go game tutorials and noted a similar robot identification concept in Isaac Asimov&\#x27;s 1957 book &quot;The Naked Sun.&quot;

<details><summary>References</summary>
<ul>
<li><a href="https://www.theguardian.com/technology/2020/dec/11/qr-code-inventor-relish-its-role-in-tackling-covid">&#x27;I&#x27;m pleased it is being used for people&#x27;s safety&#x27;: QR code ...</a></li>
<li><a href="https://spectrum.ieee.org/how-a-board-game-and-skyscrapers-inspired-the-development-of-the-qr-code">How a Board Game and Skyscrapers Inspired the... - IEEE Spectrum</a></li>

</ul>
</details>

**Tags**: `#QR code`, `#technology history`, `#Go board game`, `#barcode scanning`, `#Japanese innovation`

---

<a id="item-tech-news-13"></a>
### [Privacy as Means Not Goal: CCC Talk](https://media.ccc.de/v/40c3-3134-we-have-forgotten-that-privacy-is-a-means-not-a-goal) ⭐️ 5.0/10

At the Chaos Communication Congress, a talk titled &\#x27;We have forgotten that privacy is a means, not a goal&\#x27; argues that privacy-enhancing technologies \(PETs\) should serve as tools for pursuing broader objectives such as addressing malicious intent, rather than functioning as the end goal of privacy itself. The presentation critiques the limitations of PETs in tackling systemic issues like surveillance and data logging. Delivered at the 40c3 event, it targets security researchers and privacy advocates.

hackernews · layer8 · Dec 29, 19:14 · [Discussion](https://news.ycombinator.com/item?id=51108394)

**「Chaos Communication Congress」** The Chaos Communication Congress is an annual hacker conference organized by the Chaos Computer Club, featuring lectures on technical and political issues related to security, cryptography, privacy, and online freedom of speech. The video &\#x27;We have forgotten that privacy is a means, not a goal&\#x27; was presented at the 40th Chaos Communication Congress \(40c3\) in December 2026.

**「Community Discussion」** Community comments reveal disagreement on whether privacy remains the goal or if PETs are sufficient. One user emphasizes that privacy is being actively destroyed in practice through mandatory ID requirements and proposals to ban VPNs, while another commenter notes that the talk confuses PETs with privacy and argues privacy is still the objective, distinguishing it from activism against big tech.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Chaos_Communication_Congress">Chaos Communication Congress - Wikipedia</a></li>
<li><a href="https://www.youtube.com/watch?v=ZA_HnAP8NSQ">Chaos Communication Congress : Hacker&#x27;s Guide to 37 C 3 - YouTube</a></li>
<li><a href="https://meta.discourse.org/t/chaos-computer-club-congress-in-hamburg-40c3-december-2026-call-for-participation/412300">Chaos Computer Club Congress in Hamburg - 40 C 3 - December 2026...</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#PETs`, `#cryptography`, `#computer security`, `#digital rights`

---

<a id="item-tech-news-14"></a>
### [Amos Wenger on AI Expanding Programming Agency](https://simonwillison.net/2026/Dec/30/amos-wenger/) ⭐️ 5.0/10

Amos Wenger has reflected on how AI tools have expanded his agency in programming after years of artisanal coding. He describes enjoying hand-coding in his twenties but now feeling he has graduated to a new level of agency, no longer wanting to be a software engineer or artisanal coder but an inventor. The quote, shared by Simon Willison, highlights the shift to AI-assisted development as a personal transition from manual to higher creative control.

rss · Simon Willison · Dec 30, 01:19

**「Amos Wenger&\#x27;s AI Development Projects」** Amos Wenger maintains the fasterthanli.me blog and has shared a reflective post on his career. His current projects include improving dictation technology at avette.eu and building an AI workspace at kobl.fr.

<details><summary>References</summary>
<ul>
<li>fasterthanlime (Amos Wenger) · GitHub</li>
<li>fasterthanli.me</li>

</ul>
</details>

**Tags**: `#ai-assisted-programming`, `#llms`, `#generative-ai`, `#ai`, `#software-engineering`

---

<a id="item-tech-news-15"></a>
### [RTX 5090 Smuggled from South Korea to China](https://www.tomshardware.com/pc-components/gpus/south-korea-emerges-as-a-new-route-for-rtx-5090-smuggling-into-china-gpus-reportedly-surface-with-korean-market-warranty-stickers) ⭐️ 5.0/10

South Korean media outlet ETNews reports that NVIDIA&\#x27;s RTX 5090 GPUs are being smuggled into China through South Korea. The cards, bearing Korean warranty stickers, have appeared in Shenzhen&\#x27;s Huaqiangbei market. US export controls have cut off official NVIDIA sales channels to China, causing Korean prices to rise from an average of around $4,000 to as high as $12,000 in the first half of 2026.

telegram · zaihuapd · Dec 29, 14:20

**「US Export Controls on NVIDIA GPUs」** The US Bureau of Industry and Security enforces export controls on advanced semiconductors, including NVIDIA&\#x27;s high-end GPUs such as the RTX 5090, to limit their availability to Chinese military and AI development. These restrictions have cut off official channels for sales to China, prompting increased demand and the use of alternative supply routes. South Korea has been identified as a potential diversion point, leading to reports of GPUs being smuggled into China with Korean market warranty stickers.

**「Impact on Chinese Market」** Chinese buyers face higher prices and potential supply shortages for the RTX 5090. If smuggling evidence increases, the US may view South Korea as a high-risk evasion channel and reduce GPU export quotas to Korea.

<details><summary>References</summary>
<ul>
<li><a href="https://www.tomshardware.com/pc-components/gpus/south-korea-emerges-as-a-new-route-for-rtx-5090-smuggling-into-china-gpus-reportedly-surface-with-korean-market-warranty-stickers">South Korea emerges as a new route for RTX 5090 smuggling ...</a></li>
<li><a href="https://en.etnews.com/20261229200005">Nvidia RTX 5090 graphics cards bound for South Korea diverted ...</a></li>
<li><a href="https://pro-gamer.gg/rtx-5090-south-korea-china-smuggling/">RTX 5090 Hits $12,000 in South Korea Amid China Smuggling</a></li>

</ul>
</details>

**Tags**: `#RTX 5090`, `#GPU Smuggling`, `#Export Controls`, `#China Market`, `#NVIDIA Hardware`

---

<a id="item-tech-news-16"></a>
### [Google Tests On-Device Offline Gemini with Gemma 4](https://www.androidauthority.com/google-gemini-offline-chat-apk-teardown-3750608/) ⭐️ 5.0/10

Google is testing on-device offline dialogue in Gemini for Android, letting users download the Gemma 4 model \(approximately 2.6 GB\) to generate replies locally. The APK teardown shows the model listed for download with background download, checksum verification, and retry logic. Users can switch between cloud and on-device models within the same conversation, though the feature remains in internal testing with no confirmed release date or verified offline reply performance.

telegram · zaihuapd · Dec 29, 15:26

**「Prior Offline Chat Testing in Gemini」** The news builds on Google&\#x27;s earlier investigations into offline features for the Gemini app. Reports from December 2026 described work on offline chat and voice prompts, with subsequent teardowns highlighting the use of downloadable models such as Gemma 4 to enable on-device replies.

<details><summary>References</summary>
<ul>
<li><a href="https://www.androidauthority.com/google-gemini-offline-chat-apk-teardown-3750608/">Google could bring offline chats to Gemini on Android</a></li>
<li><a href="https://www.androidauthority.com/gemini-offline-chats-voice-prompts-apk-teardown-3741996/">Google is working on offline chat and voice prompts for ...</a></li>
<li><a href="https://nerdschalk.com/gemini-is-preparing-a-gemma-4-switch-for-offline-chats-apk-teardown/">Gemini Is Preparing a Gemma 4 Switch for Offline Chats [APK ...</a></li>

</ul>
</details>

**Tags**: `#Gemini`, `#on-device AI`, `#Gemma`, `#Google AI`, `#offline chat`

---
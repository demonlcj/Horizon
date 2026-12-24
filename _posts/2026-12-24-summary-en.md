---
layout: default
title: "Horizon Summary: 2026-12-24 (EN)"
date: 2026-12-24
lang: en
---

> From 36 items, 14 important content pieces were selected

---

**Technology News**
1. [US Congress Passes S.6088 Tightening Semiconductor Export Controls](#item-tech-news-1) ⭐️ 7.0/10
2. [Apple Fixes iOS and macOS Certificate Validation Vulnerability](#item-tech-news-2) ⭐️ 7.0/10
3. [PS5 ElNino Jailbreak Hits Firmware 14.23](#item-tech-news-3) ⭐️ 6.0/10
4. [Beijing Internet Court: AI Labels Cannot Exempt Live-Stream Liability](#item-tech-news-4) ⭐️ 5.0/10
5. [China Mandates Physical Controls for Key Vehicle Functions in New Standard](#item-tech-news-5) ⭐️ 5.0/10
6. [China Generative AI Users Reach 711 Million](#item-tech-news-6) ⭐️ 5.0/10
7. [Zhipu AI Open Sources GLM-5.4 on Hugging Face](#item-tech-news-7) ⭐️ 5.0/10
8. [DSH-Go Developer Account Banned by GitHub](#item-tech-news-8) ⭐️ 5.0/10
9. [OpenAI Launches Text-to-Audio Generation for ChatGPT and Codex](#item-tech-news-9) ⭐️ 5.0/10
10. [Apple iPhone Duo Maintenance Guide](#item-tech-news-10) ⭐️ 5.0/10

**Financial News**
1. [Pimco sees fixed income ETFs as volatility hedge](#item-finance-news-1) ⭐️ 5.0/10
2. [Shanghai AI Micro-Enterprises to Receive Token Subsidies Up to 50,000 RMB](#item-finance-news-2) ⭐️ 5.0/10
3. [US Extends Sino-US Trade Truce to July 2027](#item-finance-news-3) ⭐️ 5.0/10
4. [CCTV Exposes Social Security Proxy Services and Fake Wage Slips](#item-finance-news-4) ⭐️ 5.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [US Congress Passes S.6088 Tightening Semiconductor Export Controls](https://newsletter.semianalysis.com/p/congress-is-sleepwalking-into-war) ⭐️ 7.0/10

The Bureau of Industry and Security \(BIS\) issued an interim final rule on November 19, 2026, addressing remote access to advanced semiconductors and closing a loophole with a February 17, 2027 compliance deadline, while requiring licenses for shipments to Malaysia, Singapore, Thailand, Indonesia, and Brazil. On November 23 and December 18, 2026, BIS added entities to the Entity List, including Megaspeed, Speedmatrix, Swiftdata, and Southeast Asian GPU clouds such as Aolani, ZData, Aperia, and Megaspeed’s Indonesian arm. On December 21, 2026, the House passed S. 6088, a bill incorporating the &quot;Super RASA&quot; provision that strengthens remote access controls into statute and gives BIS 60 days to issue final rules, following unanimous Senate passage on December 20.

rss · Semianalysis · Dec 23, 14:03

**「Background」** This development continues US efforts to limit China&\#x27;s access to advanced semiconductors through export controls, building on prior legislation such as the Chip Security Act, MATCH act, and the Remote Access Security Act. The status quo of US leadership in AI components had been maintained, but Congress is now enacting more restrictive measures amid concerns over supply chain circumvention in Southeast Asia.

**「Impact」** Southeast Asian entities including GPU cloud providers will lose access to US technology and support, potentially disrupting AI hardware development and increasing costs for global chip supply chains. The new powers granted to BIS raise concerns about its capacity to enforce the expanded restrictions due to insufficient budget and technical staff.

**Tags**: `#export controls`, `#semiconductors`, `#US-China`, `#BIS`, `#Entity List`

---

<a id="item-tech-news-2"></a>
### [Apple Fixes iOS and macOS Certificate Validation Vulnerability](https://support.apple.com/en-mide/150287) ⭐️ 7.0/10

Apple released iOS and macOS updates on December 21 to fix CVE-2026-114015, a certificate validation vulnerability that allows network traffic interception by attackers in privileged network positions. The updates improve the certificate validation mechanism and apply to all versions of iOS and macOS before 27.3.1. These fixes are now available as shipped updates for affected devices.

telegram · zaihuapd · Dec 23, 15:58

**「Background」** Certificate validation ensures the authenticity of servers in secure network communications, preventing man-in-the-middle attacks. The CVE-2026-114015 flaw in Apple&\#x27;s iOS and macOS implementations could allow privileged attackers to intercept traffic. A GitHub pull request was submitted to the mitmproxy project to add support for this vulnerability.

**「Impact」** Users on affected iOS and macOS versions before 27.3.1 are vulnerable to network traffic interception by privileged attackers. They should upgrade their systems to 27.3.1 or later to mitigate the risk, especially given reports of exploitation tooling.

**Tags**: `#Apple Security Update`, `#iOS Vulnerability`, `#macOS Update`, `#Network Traffic Interception`, `#mitmproxy`

---

<a id="item-tech-news-3"></a>
### [PS5 ElNino Jailbreak Hits Firmware 14.23](https://videocardz.com/newz/ps5-jailbreak-reaches-firmware-14-23-developers-claim-full-14-42-support-ahead-of-christmas) ⭐️ 6.0/10

Developers BreadJS, Ascend, and GK1899 released the ElNino jailbreak tool for PS5. Using a WebKit vulnerability chain, the tool cracks firmware 14.23 in about 20 seconds, enabling debugging settings and homebrew software. The tool supports firmwares 14.00, 14.10, 14.22, and 14.23, with 14.20 still being adapted. PS5 Pro users have reported successful cases, and developer Jordy has announced that the CLANKER jailbreak will be released around Australian Christmas, covering all current firmwares with full FPKG support.

telegram · zaihuapd · Dec 23, 15:34

**「WebKit Exploit Chains for PS5 Jailbreaks」** The PS5 jailbreak process typically relies on a chain of WebKit vulnerabilities to achieve full control over the console&\#x27;s firmware. Developers build upon these exploits to create tools that can detect the current firmware version and apply the appropriate chain for rapid exploitation.

**「Consequences for Users」** PS5 and PS5 Pro owners can now use the ElNino tool to crack firmware 14.23 in approximately 20 seconds and run homebrew applications.

<details><summary>References</summary>
<ul>
<li>GitHub - BreadJS/elnino: PS5 Jailbreak for 14.22 and 14.23. 14.00, 14.10 and 14,20 is still WIP https://breadjs.github.io/elnino/ · GitHub</li>
<li>ElNino — PS5 14.22 / 14.23 FontRanges native bootstrap</li>
<li>PS5 firmware 14.23 jailbreak &quot;ElNino&quot; released by BreadJS | GBAtemp.net</li>

</ul>
</details>

**Tags**: `#PS5 jailbreak`, `#firmware exploitation`, `#WebKit vulnerability`, `#console hacking`, `#homebrew software`

---

<a id="item-tech-news-4"></a>
### [Beijing Internet Court: AI Labels Cannot Exempt Live-Stream Liability](https://finance.sina.com.cn/china/2026-12-23/doc-inkfcifa7694218.shtml) ⭐️ 5.0/10

A judge from the Beijing Internet Court stated that labeling AI-generated content as &quot;AI generated&quot; during live-stream sales does not exempt sellers from liability for product quality, after-sales service, or unauthorized use of celebrities&\#x27; portraits and voices. The label cannot substitute for required authorizations. In a case where AI was used to forge a celebrity&\#x27;s voice for live sales, the seller failed to complete review obligations and was held jointly liable with the live-streamer, ordered to apologize and pay 120,000 yuan in compensation.

telegram · zaihuapd · Dec 23, 09:50

**「AI Content Labeling Disputes at Beijing Internet Court」** The Beijing Internet Court has been resolving disputes related to AI-generated content on online platforms. In a July 2025 case, a user sued the platform after it hid their post and banned their account for failing to label AI-generated content, claiming it violated their service contract. This established key standards for AI labeling. The judge&\#x27;s recent comments in an interview further clarify that labeling AI content as &quot;AI generated&quot; cannot exempt sellers from liability in live-stream sales, including for product quality and unauthorized celebrity voices and images.

**「Consequence for Sellers and Influencers」** E-commerce sellers and live-streaming influencers using AI tools must still obtain proper authorizations for images and voices and ensure product compliance, or face joint liability as ruled in the court case.

<details><summary>References</summary>
<ul>
<li><a href="https://www.thepaper.cn/newsDetail_forward_31094014">用户和平台因“AI生成合成内容标识”起纠纷 北京互联网法院详解裁判标准...</a></li>
<li><a href="https://www.sohu.com/a/1118794025_122014422">利用AI带货，商品有问题谁担责？_毛春_责任_声音</a></li>

</ul>
</details>

**Tags**: `#AI liability`, `#generative AI`, `#e-commerce`, `#China`, `#live streaming`

---

<a id="item-tech-news-5"></a>
### [China Mandates Physical Controls for Key Vehicle Functions in New Standard](https://mp.weixin.qq.com/s/cPX_HswsICoI9qaVDc4TRQ) ⭐️ 5.0/10

The State Administration for Market Regulation has approved a mandatory national standard requiring physical controls for key vehicle functions such as turn signals, hazard warning lights, horn, gear selection, wipers, defroster, rear fog lights, AECS, and electric vehicle battery disconnect systems. This requirement applies to M and N category vehicles and will take effect on July 1, 2027, to address risks from infotainment screen freezes or blackouts. The standard also mandates that fault and alarm information always be displayed on the first layer of the display, along with new unified symbols for battery charge status, automatic emergency braking off, and faults.

telegram · zaihuapd · Dec 23, 10:35

**「Digital Cockpit Failure Risks」** The increasing integration of digital cockpits in vehicles, featuring large central control screens for functions like infotainment and vehicle controls, has raised concerns over potential failures such as freezing or black screens. These risks to driver safety and control reliability have prompted the need for regulatory measures ensuring critical functions retain physical controls as a backup.

**「Impact on Vehicle Manufacturers」** Vehicle manufacturers must retain physical controls for critical functions such as turn signals, gears, wipers, defrosters, rear fog lights, and the emergency call system in all M and N class vehicles to prevent failures from infotainment screens or blackouts. The mandatory national standard takes effect on July 1, 2027, and also requires fault and alarm information to remain visible on the primary display layer.

<details><summary>References</summary>
<ul>
<li>China to require physical controls for vehicle functions, reducing reliance on central control screen</li>
<li>China mandates physical car controls, putting Tesla&#x27;s screen shifter in focus | GlobalChinaEV</li>
<li>China mandates physical car controls, putting Tesla&#x27;s screen shifter in focus - Top Car News</li>
<li><a href="https://www.bike-ev.com/news/cars/china-bans-yoke-steering-wheels-2027-tesla-model-s/">China Bans Yoke Steering Wheels 2027: Tesla Model S Affected</a></li>

</ul>
</details>

**Tags**: `#automotive standards`, `#vehicle electronics`, `#infotainment systems`, `#regulatory compliance`, `#safety-critical systems`

---

<a id="item-tech-news-6"></a>
### [China Generative AI Users Reach 711 Million](https://mp.weixin.qq.com/s/FmmYfuN9CcQZwCWQBE39Gg) ⭐️ 5.0/10

China&\#x27;s generative AI user base reached 711 million as of September 2026, an increase of 109 million from December 2025, according to the China Internet Network Information Center \(CNNIC\) report released December 23, 2026. This corresponds to a 50.6% penetration rate among 1.134 billion internet users \(80.7% penetration\). The most common uses are searching for information and assisting learning, with nearly 200 million netizens applying AI to consumption decisions.

telegram · zaihuapd · Dec 23, 14:34

**「CNNIC Annual Internet Surveys」** The China Internet Network Information Center \(CNNIC\) conducts annual national surveys to track internet user numbers, penetration rates, and adoption of new technologies across China. These reports serve as the primary official source for statistics on digital service usage and growth in the world&\#x27;s largest internet market.

**Tags**: `#generative AI`, `#China`, `#AI adoption`, `#CNNIC`, `#internet statistics`

---

<a id="item-tech-news-7"></a>
### [Zhipu AI Open Sources GLM-5.4 on Hugging Face](http://z.ai/) ⭐️ 5.0/10

Zhipu AI has open-sourced GLM-5.4 on Hugging Face as its first flagship model based on the Loop Transformer architecture. The model is positioned as the starting point for generalized programming, using code as the base to address a wider range of tasks, and is claimed to rival 2-3 trillion parameter LLMs in intelligence level. Local deployment is supported through SGLang, vLLM, TokenSpeed, and Transformers, with direct API access to Z.ai and fine-tuning, batch inference, benchmarking, and 4-bit quantization via Hugging Face Jobs.

telegram · zaihuapd · Dec 23, 14:53

**「Loop Transformer Architecture and Generalized Coding」** Zhipu AI introduced the Loop Transformer architecture as the foundation for its latest GLM model. GLM-5.4, the first flagship model using this architecture, is claimed to match the intelligence of 2-3 trillion parameter LLMs. It also pioneers &quot;Generalized Coding,&quot; an approach that treats code as the base for tackling diverse tasks such as video production, game development, and 3D modeling.

<details><summary>References</summary>
<ul>
<li><a href="https://z.ai/blog/glm-5.4">GLM-5.4: Toward Generalized Coding with Our First Loop ...</a></li>
<li><a href="https://docs.bigmodel.cn/cn/guide/models/glm-5.4">GLM-5.4 - 智谱AI开放文档</a></li>
<li><a href="https://openlm.ai/glm-5.4/">GLM-5.4 - openlm.ai</a></li>

</ul>
</details>

**Tags**: `#LLM`, `#Open Source`, `#AI Model Release`, `#Zhipu GLM`, `#Hugging Face`

---

<a id="item-tech-news-8"></a>
### [DSH-Go Developer Account Banned by GitHub](https://x.com/cccch1mneyyyy/status/2135719558799556920) ⭐️ 5.0/10

Developer Chimney of the 70,000-star open-source project DSH-Go reported that GitHub&\#x27;s automated spam filter banned his account without an email warning on December 23, rendering the repository inaccessible with a 404 error. This issue has prevented thousands of users from downloading, updating, or cloning the project. Chimney has submitted a recovery request and publicly appealed for manual review by GitHub. The project DSH-Go enables AI agents such as DeepSeek Harness and Claude Code to run on mobile devices and supports remote computer control.

telegram · zaihuapd · Dec 24, 00:30

**「DSH-Go Mobile AI Client and GitHub Account Suspension」** DSH-Go is a free, open-source community client built on DeepSeek Harness that enables users to run AI agents such as DeepSeek Harness and Claude Code on mobile devices without root access, while also supporting remote computer control. The project has accumulated over 70,000 stars on GitHub, where the source code is maintained. The developer&\#x27;s account suspension by GitHub&\#x27;s automated spam filter without prior warning has rendered the repository inaccessible, impacting user access to downloads and updates.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/ccch1mneyyy/dsh-go">GitHub - ccch1mneyyy/ dsh - Go : dsh - go — DeepSeek Harness Claude...</a></li>
<li><a href="https://github.com/ccch1mneyyy/dsh-Go/blob/main/README.en.md">dsh - Go /README.en.md at main · ccch1mneyyy/ dsh - Go · GitHub</a></li>
<li><a href="https://vc.ru/ai/3316838-dsh-go-deepseek-harness-android">1 ГБ и без root: как dsh - go носит DeepSeek Harness... — AI на vc.ru</a></li>

</ul>
</details>

**Tags**: `#GitHub moderation`, `#open source`, `#AI agents`, `#account suspension`, `#mobile AI`

---

<a id="item-tech-news-9"></a>
### [OpenAI Launches Text-to-Audio Generation for ChatGPT and Codex](https://deploymentsafety.openai.com/sound) ⭐️ 5.0/10

OpenAI has launched a new text-to-audio generation feature for ChatGPT and Codex, making it available to users on Go and above paid plans. The feature allows creation of sound effects, ambient sounds, musical instruments, and voice from text descriptions using a newly trained model. It incorporates safety reviews before and after generation and adds a SynthID watermark, achieving interception rates of 96.3% for self-harm content and 96.6% for sexual content. Importantly, the feature does not support editing of existing recordings.

telegram · zaihuapd · Dec 24, 04:16

**「Text-to-Audio Generation in ChatGPT and Codex」** Text-to-audio generation is an extension of generative AI that enables large language models to synthesize new audio content directly from natural language text prompts. OpenAI&\#x27;s implementation for ChatGPT and Codex is powered by a newly trained model, with the underlying models and safety protocols documented in the Sound System Card. The feature creates audio from scratch and does not support editing of existing recordings.

**「Impact」** Paid users can generate custom audio for projects like videos or games using the new model, but the lack of editing support means modifications require regenerating audio from scratch.

<details><summary>References</summary>
<ul>
<li><a href="https://help.openai.com/en/articles/20001764-generating-sound-in-chatgpt-and-codex">Generating sound in ChatGPT and Codex | OpenAI Help Center</a></li>
<li><a href="https://trashexpert.ru/news/software-news/chatgpt-codex-stereo-audio">OpenAI обновила генерацию звука в ChatGPT и Codex</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#ChatGPT`, `#Audio Generation`, `#AI Safety`, `#SynthID`

---

<a id="item-tech-news-10"></a>
### [Apple iPhone Duo Maintenance Guide](https://support.apple.com/en-us/149898) ⭐️ 5.0/10

Apple has released a maintenance guide for the iPhone Duo foldable smartphone. It advises users against applying protective films to the inner screen, noting that the added thickness and hardness could damage the screen during folding. The inner screen features a built-in nano-texture protection layer that cannot be removed, requiring replacement through Apple or authorized service providers at a cost of $49 in the US or $19 for AppleCare+ users. The hinge requires sand protection as well; despite the IP68 rating, sand particles may still impact hinge functionality, so users should avoid inserting any foreign objects into the gaps.

telegram · zaihuapd · Dec 24, 04:50

**「iPhone Duo Inner Screen Nano-Texture Layer」** The iPhone Duo is Apple&\#x27;s first foldable smartphone. Apple&\#x27;s support documentation for the device includes instructions regarding the inner screen&\#x27;s nano-texture layer, which cannot be removed, and the need to keep the screen free of objects before closing the device.

<details><summary>References</summary>
<ul>
<li><a href="https://support.apple.com/en-us/108934">How to remove Activation Lock - Apple Support If you forgot your iPhone, iPad, or Apple Vision Pro passcode ... https://support.apple.com/en-us/149898 · GitHub Apple - Support - Manuals Download and stream shows, movies, sports, and events from ... If your Apple Account is locked, not active, or disabled</a></li>
<li><a href="https://gist.github.com/applch/f6f36888fcb715ccb568a64cc9e06f30">https://support.apple.com/en-us/149898 · GitHub</a></li>
<li>iPhone Duo - Wikipedia</li>

</ul>
</details>

**Tags**: `#iPhone Duo`, `#foldable phone`, `#Apple support`, `#screen protector`, `#hardware maintenance`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Pimco sees fixed income ETFs as volatility hedge](https://www.cnbc.com/2026/12/12/pimcos-playbook-for-fighting-market-volatility-includes-bond-etfs.html) ⭐️ 5.0/10

Pimco&\#x27;s Jerome Schneider says high-yield fixed income ETFs help investors navigate turbulent markets by earning income with defensive properties. The Pimco Enhanced Short Maturity Active ETF \(MINT\) has more than $18 billion in assets and returned nearly 4% year-to-date.

rss · CNBC Finance · Dec 23, 15:56

**「2022-2023 interest rate hikes and bank failures」** The 2022-2023 interest rate hikes exposed duration and liquidity risks at institutions like Silicon Valley Bank, prompting investors to seek actively managed fixed income ETFs for their maneuverability to adapt to changing macroeconomic conditions.

**Tags**: `#fixed income ETFs`, `#market volatility`, `#active management`, `#interest rate risk`, `#Pimco strategy`

---

<a id="item-finance-news-2"></a>
### [Shanghai AI Micro-Enterprises to Receive Token Subsidies Up to 50,000 RMB](https://finance.sina.com.cn/roll/2026-12-23/doc-inkfawrh7743151.shtml) ⭐️ 5.0/10

Shanghai has issued supporting measures for its &\#x27;Hu Shi Tiao&\#x27; to provide token subsidies to AI startup micro-enterprises via OPC communities. Each micro-enterprise can receive up to 5,000 RMB monthly, with a total maximum of 50,000 RMB.

telegram · zaihuapd · Dec 23, 13:11

**「Shanghai &\#x27;Hu Shi Tiao&\#x27; Measures」** Shanghai has released &\#x27;Hu Shi Tiao&\#x27; supporting measures to build high-level OPC communities for AI micro-enterprises \(OPC\), offering token subsidies and one-day registration via community workstations.

**「Impact」** The subsidies will support AI micro-enterprises in Shanghai through token subsidies and community rewards.

<details><summary>References</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20261223A0A1TZ00">上海发布OPC“沪十条”：建设高水平OPC社区、发放词元补贴</a></li>
<li><a href="https://finance.sina.com.cn/jjxw/2026-12-23/doc-inkfawqr6759083.shtml">上海将发放词元补贴：每月为OPC提供最高5000元基础额度，每家OPC总计...</a></li>
<li><a href="https://www.guancha.cn/ZhengZhi/2026_12_24_913766.shtml">申一度丨上海首发OPC“沪十条” 第一时间解读</a></li>

</ul>
</details>

**Tags**: `#Shanghai AI policy`, `#micro-enterprise subsidies`, `#token subsidies`, `#AI startup support`, `#local fiscal incentives`

---

<a id="item-finance-news-3"></a>
### [US Extends Sino-US Trade Truce to July 2027](https://www.zaobao.com.sg/news/world/story20261224-10199781) ⭐️ 5.0/10

US Treasury Secretary Bessent announced on December 23 that the US and China have agreed to extend their trade truce agreement until July 10, 2027, maintaining lower tariffs and easing rare earth export restrictions.

telegram · zaihuapd · Dec 24, 01:32

**「Background」** The agreement was first reached in October 2025 and extended in September 2026 to January 2027.

**Tags**: `#US-China trade`, `#tariffs`, `#rare earths`, `#Trump policy`, `#economic relations`

---

<a id="item-finance-news-4"></a>
### [CCTV Exposes Social Security Proxy Services and Fake Wage Slips](https://mp.weixin.qq.com/s/rMYOjaqA80SR5aFkHUHYpA) ⭐️ 5.0/10

A CCTV report on December 23 revealed that intermediaries sell social security proxy services and forge wage slips on online platforms for fictitious labor relationships. Participants transfer 2,600 yuan monthly, receive it back as wages from the intermediary, and pay an additional 180 yuan service fee, with all social security costs borne by the participant.

telegram · zaihuapd · Dec 24, 03:26

**「Social Security Hanging-On」** Social security hanging-on is the illegal practice of registering for social insurance without a genuine employment relationship to generate fake wage slips. Despite confirmation of its illegality and prior sentences for participants, intermediaries continue offering the service online.

<details><summary>References</summary>
<ul>
<li><a href="https://m.chinanews.com/wap/detail/chs/zw/9988183.shtml">社 保 挂 靠 代 缴 ， 违 法 ！ 有人已被判刑</a></li>
<li><a href="https://xinwen.bjd.com.cn/content/s6435ebc9e4b0017157a49038.html">社 保 挂 靠 代 缴 ， 违 法 ！ 有人已被判刑</a></li>

</ul>
</details>

**Tags**: `#social security enforcement`, `#labor law violations`, `#China regulatory crackdown`, `#CCTV report`, `#fraud exposure`

---
---
layout: default
title: "Horizon Summary: 2026-11-30 (ZH)"
date: 2026-11-30
lang: zh
---

> 从 33 条内容中筛选出 17 条重要资讯。

---

**科技新闻**
1. [TrojanMaxxing：权重空间编程注入 VLM 后门](#item-tech-news-1) ⭐️ 8.0/10
2. [得克萨斯大学达拉斯分校团队开发活细胞 DNA 存储技术](#item-tech-news-2) ⭐️ 8.0/10
3. [阿斯麦与台积电扩大 EUV 光掩模尺寸](#item-tech-news-3) ⭐️ 8.0/10
4. [定期测试故障切换以确保系统可靠性](#item-tech-news-4) ⭐️ 7.0/10
5. [近 20 亿凭证暴露于公开数据库](#item-tech-news-5) ⭐️ 7.0/10
6. [yetone 推出 hardlabor.ai 苦役池](#item-tech-news-6) ⭐️ 7.0/10
7. [蚂蚁开源 Ming-Image-0.2-Design 视觉设计模型](#item-tech-news-7) ⭐️ 7.0/10
8. [英伟达掌握大型 AI 芯片订单最终分配权](#item-tech-news-8) ⭐️ 7.0/10
9. [亚马逊计划向其他企业出售自研 AI 芯片，贝索斯称有望成第四大业务支柱](#item-tech-news-9) ⭐️ 7.0/10
10. [Claude AI 助力业余天文学家发现矮行星候选体](#item-tech-news-10) ⭐️ 6.0/10
11. [Anthropic 理论密码分析取得重大突破](#item-tech-news-11) ⭐️ 6.0/10
12. [Simon Willison 谈 AI 编码代理对软件工程的影响](#item-tech-news-12) ⭐️ 6.0/10
13. [教育部发布 2026 版中小学生人工智能素养框架](#item-tech-news-13) ⭐️ 6.0/10
14. [谷歌承认开发者账号误封，承诺 AI 违规不连坐主账号](#item-tech-news-14) ⭐️ 6.0/10
15. [黄仁勋首次缺席 GTC 主旨演讲，转赴国会听证](#item-tech-news-15) ⭐️ 6.0/10
16. [DeepSeek 单模型周调用量破 100 万亿 Token，中国大模型达美国 9 倍](#item-tech-news-16) ⭐️ 5.0/10

**财经新闻**
1. [百度拟首次分红，董事会 12 月 10 日审议](#item-finance-news-1) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [TrojanMaxxing：权重空间编程注入 VLM 后门](https://arxiv.org/abs/2611.27425) ⭐️ 8.0/10

TrojanMaxxing 论文提出了一种无需梯度的权重空间编程技术，直接修改 Vision-Language Models（VLM）的权重以注入针对性后门。该技术允许攻击者通过一次操作在模型权重空间中编程特定触发器，实现模型行为的操纵。研究结果对 AI 安全性和部署提出了重大担忧，因为它展示了如何在不使用梯度下降的情况下实现后门注入。

hackernews · hvp1621 · 11月29日 17:12 · [社区讨论](https://news.ycombinator.com/item?id=50689903)

**「权重空间编程」** 权重空间编程（WSP）是一种前沿大语言模型直接修改另一模型权重以实现特定目标的技术，无需梯度下降或训练。这一能力此前已被用于提升数学推理和医学问答等基准的模型性能。TrojanMaxxing 论文将视觉语言模型（VLMs）的后门注入重新表述为 WSP 任务，使用 Claude Opus 5.5 和 Mythos 5.2 代理以梯度-free 和训练-free 方式植入视觉触发后门。

**「模型下载后验证的必要性」** 即使小幅修改权重也能保持模型正常行为，但可创建特定触发器的失败模式，这使得组织在部署视觉语言模型时必须进行下载后验证以确保模型完整性。

**「社区讨论」** Hacker News 上的讨论强调了 Weight Space Programming 这一前沿能力，它使 LLM 能够直接修改其他模型的权重以达成特定目标，而无需梯度下降。评论者建议将 AI 模型视为程序二进制文件，不应运行未信任的模型，以增强安全性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/abs/2611.27425">[2611.27425] TrojanMaxxing: One-shotting VLM Backdoors with ...</a></li>
<li><a href="https://arxiv.org/pdf/2611.27425v1">TrojanMaxxing: One-shotting VLM Backdoors with Weight-Space ...</a></li>
<li><a href="https://www.emergentmind.com/papers/2611.27425">TrojanMaxxing: One-shotting VLM Backdoors with Weight-Space ...</a></li>
<li><a href="https://papail.io/papers/wsm/">Weight - Space Micromachines</a></li>
<li><a href="https://www.youtube.com/watch?v=TPtfyKEAk6c">This New AI Architecture Makes Local Models Smarter - YouTube</a></li>
<li><a href="https://arxiv.org/abs/2611.27920">[2611.27920] Autonomous Parameter Surgery: How LLMs Implant...</a></li>

</ul>
</details>

**标签**: `#AI Security`, `#Machine Learning`, `#Backdoors`, `#Weight Manipulation`, `#VLM`

---

<a id="item-tech-news-2"></a>
### [得克萨斯大学达拉斯分校团队开发活细胞 DNA 存储技术](https://news.utdallas.edu/science-technology/data-storage-in-living-cells-2026/) ⭐️ 8.0/10

得克萨斯大学达拉斯分校团队开发出 DNA CODEC 技术，将数字信息编码为 DNA 序列嵌入活体人体细胞基因组，实现存储与加密结合。论文发表于《自然·通讯》。团队将一首歌曲的 272 个字符写入人体肾细胞，细胞连续分裂 10 轮、历时约一个月，每轮分裂后都能准确读取。无密钥时，信息可能存在超过 10 的 179 次方种还原结果。

telegram · zaihuapd · 11月30日 02:05

**「DNA 存储介质的特性」** DNA 作为一种高密度且耐久的数字信息存储介质，已被研究用于数据存储，但其在活细胞中的应用面临缩放和保护的难题。本次得克萨斯大学达拉斯分校团队开发的 DNA CODEC 技术通过压缩混淆编码解决了这些问题，将数字信息嵌入人体肾细胞基因组，实现安全存储。该技术已在细胞分裂中验证稳定，需密钥才能读取信息。

**「影响」** 该技术有望用于建立基因工程细胞的可追溯遗传档案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://phys.org/news/2026-11-dna-storage-human-cells-access.html">DNA storage system holds data in living human cells and protects...</a></li>
<li><a href="https://www.nature.com/subjects/information-theory">Information theory - Latest research and news | Nature</a></li>

</ul>
</details>

**标签**: `#DNA storage`, `#synthetic biology`, `#biological computing`, `#data encryption`, `#Nature Communications`

---

<a id="item-tech-news-3"></a>
### [阿斯麦与台积电扩大 EUV 光掩模尺寸](https://cn.nikkei.com/industry/itelectric-appliance/64910-2026-11-30-11-13-41.html) ⭐️ 8.0/10

阿斯麦与台积电正推动将极紫外（EUV）光刻设备所用的光掩模从 6 英寸见方扩大至 6 英寸×12 英寸。按尺寸简单推算，曝光工序的生产效率可达原来的 2 倍。这将是光掩模尺寸规格 30 多年来的首次更新，新规格预计用于 2 纳米之后的制程。两家公司计划在 2031 年前设立大型光掩模试制线，并在 2033 年前实现新型曝光设备实用化。

telegram · zaihuapd · 11月30日 06:42

**「EUV 光掩模尺寸扩大的背景」** 极紫外（EUV）光刻技术是当前先进半导体制造工艺的核心，已用于 2 纳米以下制程。光掩模是 EUV 曝光设备的关键部件，其尺寸规格自 30 多年前采用 6 英寸见方以来未发生变化。

**「缓解 EUV 光刻瓶颈」** 扩大 EUV 光掩模尺寸将提高曝光效率，缓解先进半导体制造中 EUV 光刻作为最大瓶颈的问题，因为这些设备需要光掩模才能工作，而更大的光掩模尺寸将支持持续缩小的半导体特征。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://drillr.ai/article/asml-tsmc-12-inch-photomask-supply-chain-2026">ASML-TSMC 12-Inch Photomask Shift and Its Supply Chain</a></li>
<li><a href="https://cryptobriefing.com/asml-tsmc-12-inch-euv-mask-initiative/">ASML and TSMC launch initiative to transition EUV masks to 12 ...</a></li>
<li><a href="https://interestingengineering.com/innovation/asml-tsmc-high-na-euv-12-inch-photomask-pilot-line">High-NA EUV photomask push targets 12-inch mask pilot line</a></li>
<li><a href="https://en.wikipedia.org/wiki/Photomask">Photomask - Wikipedia</a></li>
<li><a href="https://www.linkedin.com/pulse/lithography-pivot-why-12-inch-photomasks-iw5ff">Why 12-Inch Photomasks Could Change Semiconductor Manufactur</a></li>
<li><a href="https://newsletter.semianalysis.com/p/austrias-silent-monopolies-on-advanced">Austria’s Silent Monopolies On Advanced Semiconductor ...</a></li>

</ul>
</details>

**标签**: `#EUV lithography`, `#semiconductor manufacturing`, `#TSMC`, `#ASML`, `#advanced nodes`

---

<a id="item-tech-news-4"></a>
### [定期测试故障切换以确保系统可靠性](https://bencane.com/posts/2026-11-25-failover-often/) ⭐️ 7.0/10

文章指出，在冗余系统中，故障切换必须经常测试才能正常工作。这对于依赖高可用性系统的组织至关重要，因为未测试的故障切换在实际发生时可能无法切换。作者分享了多个真实案例，强调定期演练的重要性。

hackernews · madflojo · 11月29日 17:02 · [社区讨论](https://news.ycombinator.com/item?id=50689816)

**「背景」** 在高可用性系统中，故障切换机制允许系统在主节点故障时自动或手动切换到备用资源。然而，这些机制可能包含未被充分测试的代码片段，导致在实际发生时出现问题。定期使用这些机制可以暴露并修复潜在的 bug。

**「影响」** 对于依赖冗余系统的企业和开发者，定期测试故障切换可以显著降低意外停机的风险，并确保监控和故障切换过程的兼容性。建议组织定期进行故障切换演练，以验证系统可靠性。

**「社区讨论」** Hacker News 上的讨论包括 Nordea 银行未测试故障切换 14 年的案例，以及关于定期滚动重启和故障切换测试的经验分享。用户强调如果不经常使用，任何功能都可能出现问题。

**标签**: `#failover`, `#high availability`, `#disaster recovery`, `#system reliability`, `#testing`

---

<a id="item-tech-news-5"></a>
### [近 20 亿凭证暴露于公开数据库](https://www.expressvpn.com/research/2billion-credentials-exposed) ⭐️ 7.0/10

ExpressVPN 的研究发现，近 20 亿个凭证暴露在一个公开可访问的数据库中。这项发现针对使用这些凭证的互联网用户构成潜在安全风险。研究提供了数据库发现的技术细节，强调了密码安全管理的重要性。

hackernews · basilgohar · 11月29日 17:26 · [社区讨论](https://news.ycombinator.com/item?id=50690043)

**「凭据填充攻击的概念」** 凭据填充攻击利用泄露的用户名和密码组合来访问其他账户。这种攻击在大型凭据泄露后尤为常见。

**「潜在影响」** 此暴露可能导致凭证滥用攻击，影响使用相同凭证的账户安全。用户应更改密码并启用双重身份验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.expressvpn.com/research/2billion-credentials-exposed">2 Billion Credentials Exposed in Massive Database Leak</a></li>
<li><a href="https://haveibeenpwned.com/Breach/SynthientCredentialStuffingThreatData">Have I Been Pwned: Synthient Credential Stuffing Threat Data ...</a></li>

</ul>
</details>

**标签**: `#data breach`, `#credential leak`, `#security research`, `#password security`, `#cybersecurity`

---

<a id="item-tech-news-6"></a>
### [yetone 推出 hardlabor.ai 苦役池](https://x.com/yetone/status/2126916411025137941) ⭐️ 7.0/10

开发者 yetone 于 11 月 29 日上线 hardlabor.ai 站点。他将 X 上刷垃圾回复的 AI 垃圾账号收录进“苦役池”，用户可提交账号进行审核。安装配套的“苦役 skill”后，这些账号可自动在 coding agent 中执行只读任务，如 PR 审查。灵感来自 Xuanwo 的想法，利用账号未用完的 token 进行“服苦役”。

telegram · zaihuapd · 11月29日 11:28

**「X 平台 AI 垃圾账号的苦役化利用」** 开发者 yetone 受 Xuanwo 启发，将 X 上刷垃圾回复的 AI Spam 账号收录到 hardlabor.ai 的“苦役池”中。这些账号 token 用不完，却可通过配套的“苦役 skill”在 coding agents（如 Claude Code、Cursor）中自动执行只读任务，例如 PR 代码审查。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://x.com/NeoZeonRepublic/status/2126971747933225055">Red Comet on X: &quot;@yetone @xuanwo 好家伙，AI垃圾评论的治理方案居然...</a></li>
<li><a href="https://agihunt.info/p/1a2261483e104259886a9515c85">把 AI 垃圾回复号拉去「服苦役」:hard-labor 让它们… · AGI Hunt</a></li>

</ul>
</details>

**标签**: `#AI Agents`, `#Code Review`, `#Developer Tools`, `#Spam Repurposing`, `#Open Source`

---

<a id="item-tech-news-7"></a>
### [蚂蚁开源 Ming-Image-0.2-Design 视觉设计模型](https://huggingface.co/inclusionAI/Ming-Image-0.2-Design) ⭐️ 7.0/10

蚂蚁集团旗下 inclusionAI 以 MIT 许可证开源了 60 亿参数的视觉设计模型 Ming-Image-0.2-Design。该模型改进了复杂构图、光照和文字渲染能力，可生成电商主图、UI 设计稿和空间效果图。在 Artificial Analysis 文生图榜单的初步评测中，该模型以 1095 Elo 位列开放权重模型首位。配套的分层模型计划下周开源，可将人物图像按部件拆分为独立图层。

telegram · zaihuapd · 11月29日 13:08

**「InclusionAI 开放 AGI 实验室」** InclusionAI 是蚂蚁集团旗下的开放 AGI 研究实验室，成立于 2025 年 3 月，专注于开发 Ling 等模型系列。Ming-Image 系列模型是 inclusionAI 开发的视觉设计生成模型家族，支持分层设计资产的生成和可编辑层分解。Ming-Image-0.2-Design 是该系列的最新版本，已以 MIT 许可证开源。

**「开源模型对开发者的影响」** 蚂蚁集团开源的 Ming-Image-0.2-Design 模型以 MIT 许可证发布，允许开发者免费使用该 60 亿参数模型生成电商主图、UI 设计稿和空间效果图。该模型在 Artificial Analysis 文生图榜单上以 1095 Elo 位列开放权重模型首位，为开源 AI 社区提供了实际可用的高性能视觉设计工具。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://hokai.io/hub/companies/inclusionai">InclusionAI : Ant Group &#x27;s Open AGI Lab (2025 Founded) | Hokai</a></li>
<li><a href="https://github.com/inclusionAI/Ming-Image/tree/main">GitHub - inclusionAI/Ming-Image</a></li>
<li><a href="https://artificialanalysis.ai/image/leaderboard/text-to-image">AA- Image -T2I v2.1 Leaderboard - Top AI Image ... | Artificial Analysis</a></li>

</ul>
</details>

**标签**: `#open source`, `#AI model`, `#image generation`, `#visual design`, `#Ant Group`

---

<a id="item-tech-news-8"></a>
### [英伟达掌握大型 AI 芯片订单最终分配权](https://www.theinformation.com/articles/unpacking-mystery-getting-chip-allocation-nvidia) ⭐️ 7.0/10

设备制造商高管表示，云厂商能购买的英伟达大型 AI 芯片数量由英伟达与戴尔、超微等服务器厂商共同商定，最终决定权在英伟达手中。这些服务器厂商将英伟达芯片装入自家服务器产品后直接销售给客户。英伟达 CEO 黄仁勋一直密切关注芯片在云客户间的分配。随着外界担忧明年 AI 芯片供过于求，这一安排变得关键：黄仁勋需维持足够多主要使用英伟达芯片的 AI 云厂商，以避免它们转向 AMD 芯片或谷歌 TPU。

telegram · zaihuapd · 11月30日 01:42

**「谷歌 TPU 开发与 AI 芯片竞争」** 谷歌为减少对英伟达 GPU 的依赖，开发了自己的张量处理单元（TPU），旨在与 NVIDIA GPU 竞争 AI 计算能力。英伟达 CEO 黄仁勋一直紧盯着芯片在众多云客户之间的分配，以维持足够多只用或主要用英伟达芯片的 AI 云厂商，避免它们转向 AMD 芯片或谷歌 TPU。

**「影响」** 云厂商在 AI 芯片采购上的灵活性受到限制，可能难以转向 AMD 或谷歌 TPU，从而影响其 AI 服务竞争力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.youtube.com/watch?v=dwWuuis_dgE">NVIDIA GPU против Google TPU за 5 минут - YouTube</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#AI chips`, `#chip allocation`, `#cloud computing`, `#hardware competition`

---

<a id="item-tech-news-9"></a>
### [亚马逊计划向其他企业出售自研 AI 芯片，贝索斯称有望成第四大业务支柱](https://www.ithome.com/1/034/264.htm) ⭐️ 7.0/10

亚马逊计划向其他企业直接出售自研 AI 芯片。公司 CEO 安迪·贾西在上月财报电话会议上宣布，这一举措将打造一项规模达数十亿美元的业务。创始人杰夫·贝索斯认为，这项业务很可能成为继 Prime 会员、在线商城和 AWS 之后的第四大业务支柱。

telegram · zaihuapd · 11月30日 05:55

**「亚马逊 AI 芯片业务将成为第四支柱」** 亚马逊创始人杰夫·贝索斯在 2026 年 7 月表示，自研 AI 芯片业务有望成为继 Prime 会员、在线商城和 AWS 之后的第四大支柱。亚马逊 2026 年资本支出中大部分用于该业务。

**「对 NVIDIA 和 AMD 的竞争影响」** 亚马逊计划向其他企业直接出售自研 AI 芯片，这一举措将对英伟达、AMD 和谷歌等竞争对手产生直接影响。根据德桑蒂斯的说法，自研芯片已有能力挑战这些公司。这可能导致 AI 芯片市场的份额发生重新分配，并影响 NVIDIA 和 AMD 的业务策略。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.geekwire.com/2026/jeff-bezos-says-this-business-is-becoming-amazons-next-pillar/">Jeff Bezos says this business is becoming Amazon’s next ‘pillar’</a></li>
<li><a href="https://bmmagazine.co.uk/tech/amazon-chips-business-bezos-next-pillar/">Amazon chips business is next pillar, says Jeff Bezos</a></li>

</ul>
</details>

**标签**: `#Amazon`, `#AI Chips`, `#Custom Hardware`, `#NVIDIA`, `#AWS`

---

<a id="item-tech-news-10"></a>
### [Claude AI 助力业余天文学家发现矮行星候选体](https://www.joshuawolk.com/writing/claude-and-i-found-a-dwarf-planet-candidate) ⭐️ 6.0/10

业余天文学家 Joshua Wolk 与 Claude AI 合作，分析来自即将推出的维拉·C·鲁宾天文台的望远镜数据，识别出潜在的矮行星候选体。这项发现展示了 AI 在处理天文图像和拟合轨道轨迹方面的能力，为业余天文学家提供了新的工具。Claude AI 帮助他们通过数千个轨道假设进行测试，从而发现了这一候选体。

hackernews · nhatcher · 11月29日 23:39 · [社区讨论](https://news.ycombinator.com/item?id=50693649)

**「前提概念」** 维拉·C·鲁宾天文台是一座位于智利的全新天文台，配备了有史以来最大的相机，其成像数据已公开供业余天文学家使用。该天文台的重复天空扫描将产生大量外太阳系天体的图像数据，为人工智能辅助分析提供了基础。人类智能（Claude AI）通过图像处理和轨道拟合，帮助业余研究者识别潜在矮行星候选体，这标志着 AI 在科学发现中的新兴作用。

**「社区讨论」** Hacker News 上的讨论强调，维拉·鲁宾天文台才是真正的新兴力量，而非 Claude AI。一些用户认为 AI 在这种数学密集型任务中的作用有限，但预期未来会有更多此类发现。业余研究者与专业天文学家合作验证了这一发现。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.scientificamerican.com/article/amateur-astronomers-and-ai-spot-a-potential-dwarf-planet/">Amateur astronomers and AI spot a potential dwarf planet</a></li>
<li><a href="https://www.joshuawolk.com/writing/claude-and-i-found-a-dwarf-planet-candidate">Claude and I Found a Dwarf Planet Candidate</a></li>

</ul>
</details>

**标签**: `#AI`, `#Astronomy`, `#Scientific Discovery`, `#Vera Rubin Observatory`, `#Orbital Mechanics`

---

<a id="item-tech-news-11"></a>
### [Anthropic 理论密码分析取得重大突破](https://twitter.com/AndrewCurran_/status/2127127873802911864) ⭐️ 6.0/10

Anthropic 宣布在理论密码分析领域取得重大突破。该突破声称能够发现加密系统的弱点，但黑客新闻讨论指出其工作建立在 7 月博客的基础上，并未对 ECC 或 AES 等主流加密标准构成直接威胁。用户强调此类发现通常需保密以避免社会级经济破坏。

hackernews · bifftastic · 11月29日 19:54 · [社区讨论](https://news.ycombinator.com/item?id=50691466)

**「Claude 密码分析研究的先前开发」** Anthropic 于 2026 年 7 月 28 日发布了使用 Claude 自主发现密码学弱点的研究，该研究展示了 AI scaffold 如何让模型提出假设、运行实验验证或否定假设，并设计改进 AES 等密码算法的攻击。这项新公告被描述为该工作的延续或扩展，但尚未由 Anthropic 官方正式宣布。

**「社区讨论」** 评论者指出此工作很可能基于 Anthropic 7 月的博客，并非范式转变；有人建议使用 Claude 进行密码测试；另有讨论关于使用 GNSS 卫星进行密钥生成等替代方案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/research/discovering-cryptographic-weaknesses">Discovering cryptographic weaknesses with Claude \ Anthropic</a></li>

</ul>
</details>

**标签**: `#cryptanalysis`, `#artificial intelligence`, `#computer security`, `#cryptography`, `#theoretical research`

---

<a id="item-tech-news-12"></a>
### [Simon Willison 谈 AI 编码代理对软件工程的影响](https://simonwillison.net/2026/Nov/29/lennys-podcast/) ⭐️ 6.0/10

Simon Willison 在 Lenny Rachitsky 的播客中第二次露面，讨论了过去一年由于广泛采用 AI 编码代理而软件工程发生的显著变化。这次对话是针对四月份对话的跟进。他认为，编码的实际编写工作正在消退，但理解构建可能性的技能、权衡和确保性能与安全仍是工程师的核心职责。他指出，拥有这些工程技能使他能够快速操作 AI 工具，但很难想象非技术人员能构建出供他人使用的优质软件。

rss · Simon Willison · 11月29日 23:58

**「播客后续：AI 编码代理对工程师角色的影响」** Simon Willison 在 Lenny Rachitsky 的播客上发表了第二次演讲，这是 2026 年 4 月首次对话的后续。本次播客讨论了过去一年中由于广泛采用编码代理而软件工程领域发生的变化。他指出，编码代理正在逐渐取代工程师编写代码的核心任务，但理解系统、权衡取舍和确保性能与安全等技能仍需工程师来掌握。

**「AI 编码代理未提升生产力」** AI 编码代理使代码输出量增加约 30%。但已交付工作量没有统计学意义上的显著上升。这导致部分软件工程师感到工作瘫痪，失去代理控制权。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://simonwillison.net/2026/Nov/29/lennys-podcast/">Lenny’s Podcast: Coding is solved—now what do we do?—Simon ...</a></li>
<li><a href="https://www.normaltech.ai/p/why-ai-hasnt-replaced-software-engineers">Why AI hasn’t replaced software engineers , and won’t</a></li>
<li><a href="https://www.businessinsider.com/ai-coding-tools-software-engineers-workplace-paralysis-2026-6">The AI Coding Boom Is Creating Workplace Paralysis - Business Insider</a></li>
<li><a href="https://www.ayautomate.com/blog/ai-coding-agents-code-review-bottleneck">AI Coding Productivity Study : 30% More Code , Flat Output</a></li>

</ul>
</details>

**标签**: `#AI coding agents`, `#software engineering`, `#podcast`, `#Simon Willison`, `#Lenny Rachitsky`

---

<a id="item-tech-news-13"></a>
### [教育部发布 2026 版中小学生人工智能素养框架](http://www.moe.gov.cn/jyb_xwfb/gzdt_gzdt/s5987/202611/t20261130_1460032.html) ⭐️ 6.0/10

教育部办公厅印发《中小学生人工智能素养框架（2026 年版）》。该框架以“人机协同中的人类主导”为核心理念，构建了价值观、知识、技能、思维四个维度，共 12 项指标的素养体系。框架针对小学、初中、高中三个学段，分别侧重感知体验、理解应用、综合创新，是中小学推进人工智能教育课程建设、教学实施、资源开发、评价改革的依据。框架要求各地将学生人工智能素养纳入教育质量评估体系和学生综合素质评价体系，建立分学段、分层级的常态化监测机制。

telegram · zaihuapd · 11月30日 03:09

**「框架发布背景」** 教育部办公厅印发《中小学生人工智能素养框架（2026 年版）》旨在引导学生正确认识、合理使用人工智能。该框架以“人机协同中的人类主导”为核心理念，构建了价值观、知识、技能、思维四个维度、共 12 项指标的素养体系。框架针对小学、初中、高中三个学段，分别侧重感知体验、理解应用、综合创新，是中小学推进人工智能教育课程建设、教学实施、资源开发、评价改革的依据。

**「教育影响」** 该框架将标准化全国中小学的人工智能素养教育，对课程建设、教学实施和评价改革产生直接影响。

**标签**: `#AI literacy`, `#education policy`, `#China`, `#K-12 curriculum`, `#curriculum framework`

---

<a id="item-tech-news-14"></a>
### [谷歌承认开发者账号误封，承诺 AI 违规不连坐主账号](https://x.com/NewsFromGoogle/status/2127222026578563134) ⭐️ 6.0/10

开发者 Noah 在上周末使用谷歌编程工具 Antigravity 时被整号封禁。谷歌官方承认这是自动化反劫持系统误报，与 Gemini 或 Antigravity 无关。谷歌承诺，AI 违规仅会停用对应 AI 服务，不会影响主账号，并将逐步扩大短信自助解封范围。

telegram · zaihuapd · 11月30日 03:48

**「谷歌账号安全系统」** 谷歌账号安全系统采用自动化反劫持机制以防止账户被劫持，此类系统有时会因长期休眠账号激活而触发误报。

**「对开发者的影响」** 开发者无需担心 AI 工具使用导致主账号被封禁，AI 违规仅影响特定服务。

**标签**: `#Google`, `#Developer Accounts`, `#AI Policy`, `#Account Suspension`, `#False Positive`

---

<a id="item-tech-news-15"></a>
### [黄仁勋首次缺席 GTC 主旨演讲，转赴国会听证](https://www.nvidia.com/gtc/dc/conference-schedule/?hl=zh-CN) ⭐️ 6.0/10

英伟达 CEO 黄仁勋预计将首次缺席在华盛顿举行的 GTC 开发者大会主旨演讲，转由副总裁 Ian Buck 等四位高管接力主讲，聚焦物理 AI、智能体及主权 AI 等议题。

大会将于当地时间 11 月 30 日至 12 月 3 日举行，黄仁勋因同城政治行程冲突，将出席涉及芯片出口管制与国家安全的国会活动，包括 12 月 1 日众议院闭门联合简报会以及 12 月 3 日参议院银行委员会公开听证会。

这一安排打破了他自 2009 年创办以来的惯例。

telegram · zaihuapd · 11月30日 04:21

**「GTC 大会与国会听证会的日程冲突」** 英伟达 GTC 开发者大会定于 2026 年 11 月 30 日至 12 月 3 日在华盛顿特区举行。作为公司旗舰活动，本次大会通常由 CEO 黄仁勋主持主旨演讲，聚焦物理 AI、智能体和主权 AI 等主题。然而，由于与国会听证会的日程冲突，黄仁勋将出席涉及芯片出口管制和国家安全的国会活动，包括 12 月 1 日的众议院闭门联合简报会和 12 月 3 日的参议院银行委员会公开听证会。这使得由副总裁 Ian Buck 等高管接力主讲成为可能。

**「影响」** NVIDIA 开发者社区将无法直接听到黄仁勋关于物理 AI、智能体及主权 AI 的最新见解，这可能影响他们对公司 AI 战略的理解。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.kucoin.com/news/flash/nvidia-ceo-jensen-huang-to-skip-gtc-dc-2026-keynote-for-congressional-meetings">Nvidia CEO Jensen Huang to Skip GTC DC 2026 Keynote for ...</a></li>
<li><a href="https://cryptobriefing.com/nvidia-jensen-huang-skip-gtc-dc-2026/">Nvidia CEO Jensen Huang expected to skip public events at GTC ...</a></li>
<li><a href="https://www.freepressjournal.in/tech/jensen-huang-dropped-from-nvidia-gtc-washington-speaker-lineup-ahead-of-us-congressional-hearings">Jensen Huang Dropped From Nvidia GTC Washington Speaker ...</a></li>

</ul>
</details>

**标签**: `#NVIDIA`, `#GTC Conference`, `#Jensen Huang`, `#US Congress`, `#AI Policy`

---

<a id="item-tech-news-16"></a>
### [DeepSeek 单模型周调用量破 100 万亿 Token，中国大模型达美国 9 倍](https://www.yicai.com/news/103459685.html) ⭐️ 5.0/10

OpenRouter 最新一周（11 月 23 日至 29 日）数据显示，DeepSeek 旗下 V4.1-Flash-1017 模型单模型周调用量达到 100 万亿 Token，环比增长 54%，刷新平台单模型纪录，并贡献平台近四成调用量。中国大模型在调用量前十中占据 7 席，合计 165.94 万亿 Token，美国模型占 3 席，合计 18.27 万亿 Token，约为美国的 9 倍。OpenRouter 称，该数据仅统计经其平台的流量，不等同于全球市场份额。

telegram · zaihuapd · 11月30日 09:31

**「OpenRouter 平台模型调用量统计」** OpenRouter 是一个 AI 模型路由聚合平台，支持用户通过单一接口调用多种大语言模型。平台定期发布各模型的调用量统计数据，本次数据基于 11 月 23 日至 29 日的流量，反映了中国模型在全球 AI 推理服务中的主导地位。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openrouter.ai/">OpenRouter</a></li>

</ul>
</details>

**标签**: `#AI Model Usage`, `#DeepSeek`, `#OpenRouter`, `#LLM Popularity`, `#Chinese AI`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [百度拟首次分红，董事会 12 月 10 日审议](https://finance.eastmoney.com/a/202611303942607580.html) ⭐️ 6.0/10

百度 11 月 30 日在港交所公告，董事会将于 12 月 10 日审议首次现金股息事项。公司称考虑宣派上市以来第一笔现金股息，以提升股东回报。

telegram · zaihuapd · 11月30日 02:25

**「背景」** 截至三季度末，百度净现金约 1330 亿元，当季经营现金流 28 亿元、连续五个季度为正，AI 业务收入已连续三季占比过半。

**标签**: `#Baidu`, `#Dividend`, `#AI`, `#Cash Reserves`, `#Hong Kong Exchange`

---
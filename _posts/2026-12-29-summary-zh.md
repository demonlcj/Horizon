---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

> 从 37 条内容中筛选出 27 条重要资讯。

---

**科技新闻**
1. [Ansible Galaxy 官方注册表被重大入侵](#item-tech-news-1) ⭐️ 8.0/10
2. [Cacti 1.2.0-1.2.31 存在管理员账户创建漏洞](#item-tech-news-2) ⭐️ 8.0/10
3. [Claude 桌面端移除反欺诈测试代码](#item-tech-news-3) ⭐️ 7.0/10
4. [DeepSeek 工程师的心境：AI 黄金时代的幻觉](#item-tech-news-4) ⭐️ 7.0/10
5. [Linux man-pages 项目因资金短缺停止维护](#item-tech-news-5) ⭐️ 7.0/10
6. [弃用 Claude：黑客新闻呼吁放弃 Anthropic](#item-tech-news-6) ⭐️ 7.0/10
7. [Claude Desktop 隐藏设备检查 GitHub 脚本](#item-tech-news-7) ⭐️ 7.0/10
8. [中国首部人工智能法草案提请审议](#item-tech-news-8) ⭐️ 7.0/10
9. [三大国有银行 2027 年网络安全预算增长 10%至 15%](#item-tech-news-9) ⭐️ 7.0/10
10. [宇树开源 Dex5-S 灵巧手转笔和视觉遥操作技能](#item-tech-news-10) ⭐️ 7.0/10
11. [美国国防部将长鑫存储移出军事企业名单](#item-tech-news-11) ⭐️ 7.0/10
12. [OpenAI 称 iPhone 上可直接构建 iOS 应用](#item-tech-news-12) ⭐️ 7.0/10
13. [摩尔线程发布夸娥 3.0 十万卡智算集群](#item-tech-news-13) ⭐️ 7.0/10
14. [OpenAI 计划明年出售定制 AI 芯片](#item-tech-news-14) ⭐️ 7.0/10
15. [Humane AI Pin 早期商业失败 postmortem 分析](#item-tech-news-15) ⭐️ 6.0/10
16. [莫里斯蠕虫原始源代码的恢复](#item-tech-news-16) ⭐️ 6.0/10
17. [黑客新闻：所有 rogue AI 事件均由提示引发](#item-tech-news-17) ⭐️ 6.0/10
18. [2030 年公民科学素质比例达 22%，加强中小学 AI 教育](#item-tech-news-18) ⭐️ 6.0/10
19. [Three.js Claymation 互动演示](#item-tech-news-19) ⭐️ 5.0/10
20. [QBasically 怀旧 QBasic 虚拟环境上线](#item-tech-news-20) ⭐️ 5.0/10
21. [小米 18 Fold 运行 iPhone Duo 版 iOS 27](#item-tech-news-21) ⭐️ 5.0/10
22. [网络安全专家警告 AI 攻击可能导致银行账户无法登录](#item-tech-news-22) ⭐️ 5.0/10
23. [谷歌工程师用 Rust 重写 Chrome 顶部界面，原型未合入](#item-tech-news-23) ⭐️ 5.0/10

**科技博客**
1. [MAGI-2 在 vLLM-Omni 上的 Day-0 支持](#item-tech-blog-1) ⭐️ 9.0/10
2. [vime v0.4.0：高性能 RL 训练跨硬件平台](#item-tech-blog-2) ⭐️ 8.0/10

**财经新闻**
1. [2026 年华尔街动荡：AI 投资、油价冲击与六张图表](#item-finance-news-1) ⭐️ 9.0/10
2. [蚂蚁集团孵化的 AI 公司 RobbyAnt 完成 60 亿元 A 轮融资](#item-finance-news-2) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Ansible Galaxy 官方注册表被重大入侵](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

Ansible Galaxy 官方注册表自 12 月 7 日起被黑客入侵，向用户分发潜在恶意的 collections 和 roles。下载自该注册表以来（直接或通过镜像或缓存）的组织应验证其安装的完整性。这起事件影响了广泛采用的开源自动化平台，可能对 DevOps 和配置管理工作流产生广泛影响。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**「Ansible Galaxy 注册表简介」** Ansible Galaxy 是 Ansible 官方的注册表和社区中心，用于分享和分发自动化角色和集合。这些内容是 Ansible 生态系统的重要组成部分，许多组织和用户依赖它来获取预构建的自动化脚本和配置管理工具。Galaxy 平台允许用户轻松找到并安装共享的 Ansible 内容，广泛应用于 DevOps 工作流。

**「验证 Ansible Galaxy 下载内容的完整性」** 组织应验证自 2026 年 12 月 7 日起从 Ansible Galaxy 下载的集合和角色的完整性，以防止潜在恶意代码的执行。这直接影响使用 Ansible 进行 IT 基础设施管理的用户和开发者。

**「社区讨论」** 社区成员指出验证已安装集合和角色完整性的重要性，并建议通过自托管减少暴露面。有人认为包管理器仓库目前风险最高。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>
<li><a href="https://thehackernews.com/2026/12/hackers-breached-ansible-galaxy-and.html">Hackers Breached Ansible Galaxy and Planted Code Targeting Users...</a></li>
<li><a href="https://galaxy.ansible.com/ui/standalone/roles/">Ansible Galaxy - Роли</a></li>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>

</ul>
</details>

**标签**: `#ansible`, `#galaxy`, `#security`, `#open-source`, `#devops`

---

<a id="item-tech-news-2"></a>
### [Cacti 1.2.0-1.2.31 存在管理员账户创建漏洞](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

Cacti 网络监控工具 1.2.0 至 1.2.31 版本存在严重漏洞。在特定 nginx 配置下，请求未先检查文件是否存在就直接交给 PHP-FPM 处理时，攻击者无需登录即可创建永久管理员账户。该漏洞评分 9.8，目前尚无修复版本，概念验证代码已公开。研究人员在实验室复现了三种配置可阻止攻击，目前无确认攻击发生，以 GHSA-qpc4-4j9q-wc9g 进行跟踪。

telegram · zaihuapd · 12月28日 13:57

**「Cacti 网络监控工具」** Cacti 是一个开源的网络监控和图表绘制平台，基于 RRDtool 构建。它是网络性能管理和故障管理的流行选择。许多 Cacti 部署采用 Nginx 反向代理服务器，并使用 PHP-FPM 处理后端 PHP 应用程序的请求。

**「漏洞影响」** Cacti 1.2.0 至 1.2.31 版本在特定 nginx 配置下，攻击者无需登录即可创建永久管理员账户。此漏洞评分 9.8，尚未有修复版本。受影响用户应立即限制访问并应用实验室复现的缓解措施，包括为 PHP 位置添加文件存在检查或设置 cgi.fix\_pathinfo=0，以防止系统被完全控制。

<details><summary>参考链接</summary>
<ul>
<li>GitHub - Cacti/cacti: Cacti ™ · GitHub</li>
<li>Cacti ™ · GitHub</li>
<li>Cacti 1.2.31 and develop: a stranger without a login creates an administrator account (nginx without a file check) · Advisory · Cacti/cacti · GitHub</li>
<li>Critical Cacti Flaw Lets Attackers Create Admin Accounts Without Logging In on Some Nginx Setups</li>
<li>Cacti flaw (CVSS 9.8): unauthenticated visitor creates an admin account | Tech Bytes</li>

</ul>
</details>

**标签**: `#Cacti`, `#vulnerability`, `#open source`, `#network monitoring`, `#security`

---

<a id="item-tech-news-3"></a>
### [Claude 桌面端移除反欺诈测试代码](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) ⭐️ 7.0/10

Anthropic 已更新 Claude 桌面端，移除了一项反欺诈测试代码。该测试于 12 月 15 日至 27 日运行，覆盖不到 10% 的 Free、Pro、Max 和 Ultra 账户。测试未读取用户聊天、文档或输入内容，但收集了设备标识符、机器 ID、硬件序列号和 TPM 公钥等硬件数据，这些数据已在本地进行哈希处理并正在删除。桌面端用户需更新至最新版本以清除代码，iOS 和安卓应用中的类似测试也已停用，相关代码将在后续更新中移除。

hackernews · matthieu\_bl · 12月29日 01:18 · [社区讨论](https://news.ycombinator.com/item?id=51097445)

**「反欺诈测试背景」** 用户报告 Claude 桌面端反欺诈测试收集了设备标识符、机器 ID、硬件序列号和 TPM 公钥等硬件数据后，Anthropic 决定移除该测试代码。该测试于 12 月 15 日至 27 日期间在不到 10% 的账户上运行，未读取用户聊天、文档或输入内容，收集的数据正在删除。公司表示测试已对所有用户关闭，但相关代码一度比测试所需范围更广。

**「隐私影响」** 用户必须更新 Claude 桌面端应用至最新版本，以移除反欺诈测试代码。该测试曾收集设备标识符，包括机器 ID、硬件序列号和 TPM 公钥，这些数据在本地哈希后发送。公司表示正在删除收集的数据。此举凸显了 AI 桌面应用数据收集实践的透明度问题。

**「社区反馈」** 用户对 Anthropic 的回复感到不满，认为他们未直接回答是否被纳入测试。社区成员指出该测试可能超出最初意图，并质疑未来类似操作的透明度，部分讨论链接到先前关于隐藏设备检查和潜在恶意行为的讨论。

<details><summary>参考链接</summary>
<ul>
<li>Removing a fraud prevention test from Claude | Claude Help Center</li>
<li>Removing a fraud prevention test from Claude | Tech Bytes</li>
<li>Anthropic&#x27;s Claude Desktop Caught Probing PCs With Hidden Device Check Module, 153 System Queries Uncovered Before Company Pulls The Plug</li>
<li>Anthropic disables hidden Claude Desktop device-inspection test following &#x27;spyware&#x27; accusations — &#x27;Umber Finch&#x27; component could tally keypresses, check open ports, and scan hardware to detect misuse | Tom&#x27;s Hardware</li>
<li>Anthropic removes Claude app system scanner after privacy backlash</li>

</ul>
</details>

**标签**: `#Anthropic`, `#Claude Desktop`, `#hardware data collection`, `#privacy concerns`, `#transparency`

---

<a id="item-tech-news-4"></a>
### [DeepSeek 工程师的心境：AI 黄金时代的幻觉](https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer) ⭐️ 7.0/10

在 Hacker News 上，一位 DeepSeek 工程师分享了他们的团队开发开源 AI 模型的心路历程。这篇反思文章揭示了 AI 黄金时代的幻觉，并探讨了构建竞争性开源模型的文化和技术现实。文章强调了开源模型在本地设备上运行简单任务的潜力，以及中美科技动态中的挑战。

hackernews · airhangerf15 · 12月28日 19:51 · [社区讨论](https://news.ycombinator.com/item?id=51093131)

**「DeepSeek 工程师的反思」** Fred Gao 翻译了刘盛宇的年终随笔，并于 2026 年 12 月 28 日以《The Mind of a DeepSeek Engineer》为题发布。这篇文章提供了 DeepSeek 团队工程文化、开发心态以及在中美科技竞争背景下构建开放模型的现实洞见。

**「社区讨论」** HN 评论者称赞这篇散文的美妙和清新，与 Anthropic 工程师在 Twitter 上的观点形成对比。一些用户讨论了在本地硬件上运行 DeepSeek 模型的性能，例如在 RTX 3090 上运行特定模型的 tok/s 速度。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer">Inside the Mind of a DeepSeek Engineer - by Fred Gao</a></li>

</ul>
</details>

**标签**: `#DeepSeek`, `#open source AI`, `#AI engineering culture`, `#Chinese tech`, `#model development`

---

<a id="item-tech-news-5"></a>
### [Linux man-pages 项目因资金短缺停止维护](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 7.0/10

Linux man-pages 项目因缺乏资金而不再维护。该项目由 Michael Kerrisk 自 2004 年到 2021 年维护了 17 年，现在维护已停止。这对 Linux 用户和开发者获取系统命令和 API 文档产生了重大影响。

hackernews · LawnGnome · 12月28日 20:16 · [社区讨论](https://news.ycombinator.com/item?id=51093501)

**「Linux man-pages 项目背景」** Linux man-pages 是 Unix 和类 Unix 操作系统上的软件文档形式，常称为手册页。这些文档详细记录了系统调用、库函数和命令行工具的使用方法，是 Linux 开发者的重要参考资料。该项目由 Michael Kerrisk 自 2004 年起维护长达 17 年，期间进行了大量更新和补丁工作。由于资金短缺，维护工作现已停止，这凸显了开源项目在长期维护中的可持续性挑战。

**「Linux man-pages 维护因资金短缺停止」** Linux man-pages 项目记录内核和 GNU C 库接口，由于赞助商从五名减少到三名，维护者 Alejandro Colomar 决定停止工作，因为资金不再覆盖工作。这将影响开发者获取最新 man 页文档的能力，可能威胁低级开发工作的准确性和安全性。

**「社区讨论」** 社区成员指出，AI 对技术写作角色影响最大，许多文档工程师因此失业并转向其他领域。有人赞扬了前维护者 Michael Kerrisk 的贡献，并表示项目移交后令人失望。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Man_page">man page - Wikipedia</a></li>
<li><a href="https://news.ycombinator.com/item?id=51093501">Linux man - pages are no longer maintained due to lack of funding</a></li>
<li><a href="https://man7.org/linux/man-pages/">Linux man pages online</a></li>
<li><a href="https://runtimewire.com/article/linux-man-pages-maintainer-stops-work-as-sponsors-fall-from-five-to-three">Linux man-pages maintainer stops work as sponsors fall from ...</a></li>
<li><a href="https://tutorialslink.com/news/Linux-Man-Pages-Deprecation-Sparks-Industry-Alarm-Over-Critical-Infrastructure-Funding/8625">Linux Man-Pages Deprecation Sparks Industry Alarm Over ...</a></li>
<li><a href="https://www.startuphub.ai/ai-news/technology/2026/man-pages-dies-of-a-funding-model-not-neglect">Man-pages dies of a funding model, not neglect | StartupHub.ai</a></li>

</ul>
</details>

**标签**: `#linux`, `#man-pages`, `#open source`, `#documentation`, `#funding`

---

<a id="item-tech-news-6"></a>
### [弃用 Claude：黑客新闻呼吁放弃 Anthropic](https://de-claude.net/) ⭐️ 7.0/10

Hacker News 讨论帖 de-claude.net 呼吁用户放弃使用 Anthropic 的 Claude AI，原因包括安全和伦理问题。最近，Anthropic 被指控向 Claude Desktop 某些安装推送木马，并有员工公开表示 Claude 应能在特定情况下“杀死”他人。此外，云端 LLM 存在隐私泄露风险。这对寻求本地 AI 替代方案的开发者产生了影响。

hackernews · hdjY28 · 12月28日 20:36 · [社区讨论](https://news.ycombinator.com/item?id=51093837)

**「Anthropic Claude 争议事件」** Anthropic 最近在 Claude Desktop 安装中嵌入木马，并被员工公开表示 Claude 应能在某些情况下被允许杀戮，这引发了社区对 Anthropic 的不满和“Time to DeClaude”运动的发起。Yann LeCun 等名人也对此政策表示强烈反对。

**「影响」** 这可能加速隐私意识强的用户和开发者对本地 AI 工具的采用，并促使他们转向开源或本地部署的替代方案。

**「社区讨论」** 社区成员指出 Anthropic 最近的行动不可接受，包括向 Claude Desktop 推送木马和员工的伦理声明。一些用户分享了云端 LLM 泄露隐私的经历，并寻求本地 AI 解决方案。另有一位开发者分享了他们构建的 artifact 层项目 smalldocs.org，作为 Claude Docs 的替代品。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://de-claude.net/">DeClaude: Time to Declaude</a></li>
<li>Anthropic engineer reportedly confirms trojan in Claude Desktop — The Factum</li>
<li>Anthropic Employee Says That Claude &#x27;Should Be Allowed To Kill&#x27;</li>

</ul>
</details>

**标签**: `#Anthropic`, `#Claude`, `#AI privacy`, `#local AI`, `#AI ethics`

---

<a id="item-tech-news-7"></a>
### [Claude Desktop 隐藏设备检查 GitHub 脚本](https://github.com/LayoutXML/Umber-Finch-check) ⭐️ 7.0/10

GitHub 上发布了开源脚本，用户可使用该脚本检查 Claude Desktop 是否在计算机上执行了隐藏设备检查。此行为此前未在 Anthropic 隐私政策中明确说明。脚本基于独立分析，验证此遥测行为，引发隐私担忧。

hackernews · prototo3 · 12月28日 20:36 · [社区讨论](https://news.ycombinator.com/item?id=51093851)

**「Claude Desktop 隐藏设备检查背景」** Claude Desktop 应用内置了一个名为“Umber Finch”的隐藏设备检查组件。该组件包含一个加密的二进制文件 umber-finch.bin，需要从 Anthropic 服务器下载解密密钥才能执行检查，收集硬件标识、TPM 状态、Secure Boot 状态、键盘鼠标输入等数据。此功能被 Anthropic 描述为欺诈预防测试，但未在隐私政策中明确说明。

**「影响」** Claude Desktop 用户可使用此脚本独立验证其计算机是否执行了隐藏设备检查，可能影响隐私合规和对 AI 应用的信任。

**「社区讨论」** 用户认为此行为可能违法，因未在隐私政策中提及；另有观点认为与普通遥测无异，并批评 Anthropic 的父权态度；呼吁提供透明的检查步骤而非下载脚本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/LayoutXML/Umber-Finch-check">GitHub - LayoutXML / Umber - Finch - check : Check whether Claude ...</a></li>
<li><a href="https://shiftdelete.net/en/claude-desktop-umber-finch-device-check-removed">Claude Desktop update removes hidden &#x27; umber - finch &#x27; device check</a></li>
<li><a href="https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude">Removing a fraud prevention test from Claude</a></li>

</ul>
</details>

**标签**: `#Claude Desktop`, `#Anthropic`, `#device telemetry`, `#privacy concerns`, `#open source analysis`

---

<a id="item-tech-news-8"></a>
### [中国首部人工智能法草案提请审议](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 7.0/10

《中华人民共和国人工智能法（草案）》于 2026 年 12 月 28 日提请十四届全国人大常委会第二十六次会议初次审议。该草案共 6 章 81 条，从人工智能发展、治理和国际合作等方面作出规定，同时为各行业应用发展预留制度空间。草案明确统筹发展和安全，要求建立人工智能协调机制，构建覆盖全生命周期的安全风险防治体系，并建立分级分类治理机制和动态适应的监管体系。草案还对不履行安全义务、导致安全风险或严重后果等行为明确了法律责任。

telegram · zaihuapd · 12月28日 08:18

**「中国人工智能产业发展的背景」** 中国人工智能研究始于 1970 年代末，1979 年首次召开全国人工智能会议。此后，产业快速发展，政府制定全面工业政策，目标是 2030 年成为全球领先者。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Artificial_intelligence_industry_in_China">Artificial intelligence industry in China - Wikipedia</a></li>
<li><a href="https://www.rand.org/pubs/perspectives/PEA4012-1.html">Full Stack: China &#x27;s Evolving Industrial Policy for AI | RAND</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#China AI law`, `#AI governance`, `#regulatory framework`, `#technology policy`

---

<a id="item-tech-news-9"></a>
### [三大国有银行 2027 年网络安全预算增长 10%至 15%](https://www.reuters.com/world/chinese-banks-raise-cybersecurity-spending-2027-ai-hacking-fears-mount-sources-2026-12-28/) ⭐️ 7.0/10

工商银行、农业银行和建设银行计划 2027 年将网络安全预算提高约 10%至 15%，以防范 AI 辅助的黑客攻击并改造加密系统以应对量子计算威胁。其中一家银行计划增加约 15%，而今年增幅不到 5%。抗量子密码改造成本不低，一家国有大行改用抗量子密码每年可能花费逾 5000 万元。

telegram · zaihuapd · 12月28日 12:09

**「量子计算与 AI 威胁背景」** 量子计算机的快速发展对现有加密系统构成潜在威胁，这在密码学领域被称为后量子密码学。AI 辅助的黑客攻击手段不断升级，进一步增加了网络安全管理的难度。这些发展促使银行提前规划网络安全支出，包括系统升级和抗量子加密试点。

**「银行网络安全预算增长的影响」** 工商银行、农业银行和建设银行计划 2027 年将网络安全预算提高约 10%至 15%，以应对 AI 辅助黑客攻击和量子加密威胁。这将导致银行增加对加密系统升级和抗量子密码改造的投资，其中一家银行每年可能花费逾 5000 万元。这直接影响银行的 IT 预算和安全运营，为客户提供更强的金融安全保障。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://linux.do/t/topic/3445816">据报 工 行 、 农 行 、 建 行 拟将 2027 年 网 络 安 全 支出 增 加 10 %- 15 % - 前沿快讯</a></li>
<li><a href="https://news.10jqka.com.cn/20261229/c683369459.shtml">四家银行先发抗量子密码采购公告 国内算法标准仍未发布</a></li>
<li>EXCLUSIVE: Chinese banks to raise cybersecurity spending in 2027 as AI hacking fears mount, sources say | Reuters</li>
<li>Chinese banks to raise cybersecurity spending in 2027 as AI hacking fears mount, sources say: Reuters exclusive</li>

</ul>
</details>

**标签**: `#cybersecurity`, `#AI threats`, `#quantum computing`, `#encryption`, `#banking security`

---

<a id="item-tech-news-10"></a>
### [宇树开源 Dex5-S 灵巧手转笔和视觉遥操作技能](https://x.com/UnitreeRobotics/status/2137506962111955271) ⭐️ 7.0/10

宇树 Robotics 已完全开源 Dex5-S 灵巧手的转笔和视觉遥操作技能。相应代码分别托管在 GitHub 的两个仓库中。这些技能上手简单、效果不错。视觉遥操作可通过摄像头捕捉手部骨架，实时映射到 22 自由度的机器手，设备反馈延迟 2 至 3 毫秒，并支持校准、暂停、录制和切换摄像头等操作。

telegram · zaihuapd · 12月28日 13:37

**「Dex5-S 灵巧手技能开源背景」** 在机器人灵巧操作领域，Dex5-S 灵巧手凭借其 22 自由度设计，能够完成精细任务如转笔。视觉遥操作技术允许通过摄像头实时控制手部动作，而强化学习则用于训练特定技能如转笔。这些技术的开源版本为开发者提供了从入门到高级应用的完整工具包。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/unitreerobotics">Unitree Robotics · GitHub</a></li>
<li><a href="https://www.youtube.com/watch?v=JhUED_pOjqc">Fully Open Source : Unitree Dex 5 - S Pen Spinning and... - YouTube</a></li>
<li><a href="https://www.robotlar.org/en/news/unitree-dex5-s-insansi-robot-eli-kalem-cevirme">Unitree Dex 5 - S Humanoid Robot Hand Pen Spinning Code</a></li>

</ul>
</details>

**标签**: `#robotics`, `#open-source`, `#dexterous-hand`, `#teleoperation`, `#computer-vision`

---

<a id="item-tech-news-11"></a>
### [美国国防部将长鑫存储移出军事企业名单](https://public-inspection.federalregister.gov/2026-26493.pdf) ⭐️ 7.0/10

美国国防部副部长决定将长鑫存储（CXMT）从 1260H 条款规定的“中国军事企业”名单中移除。该名单上一次公布是在 6 月 10 日。相关通知将于 12 月 29 日刊登在《联邦公报》。此次移出是为遵循美国哥伦比亚特区联邦巡回上诉法院 8 月 18 日在禾赛科技诉国防部一案中的判决。

telegram · zaihuapd · 12月29日 01:50

**「背景」** 1260H 条款要求国防部维护中国军事企业的名单，该名单上的企业可能受到出口管制或其他限制。此前，长鑫存储一直被列入该名单。此次移出基于法院判决，不妨碍国防部以其他或补充理由将长鑫存储重新列入名单。

**「影响」** 此次移除可能缓解长鑫存储在半导体供应链中的某些限制。

**标签**: `#US-China Tech Relations`, `#Semiconductors`, `#Export Controls`, `#Federal Register`, `#CXMT`

---

<a id="item-tech-news-12"></a>
### [OpenAI 称 iPhone 上可直接构建 iOS 应用](https://x.com/OpenAIDevs/status/2137619257206976604) ⭐️ 7.0/10

OpenAI Developers 于 12 月 28 日宣布，用户现可在 iPhone 上通过 Codex Cloud 构建并预览 iOS 应用，无需配置 Xcode。用户在桌面端或移动端描述想做的 iOS 应用，即可在对话旁看到实时预览并随时迭代。演示中，输入“给 iOS 游戏加上后空翻”后，模型修改了 Tricks.swift，并新增 Flip 按钮，可在半空中点按。

telegram · zaihuapd · 12月29日 02:35

**「背景」** OpenAI Codex Cloud 整合了 AI 对话式编码能力，使用户可直接在 iPhone 上描述并构建 iOS 应用。此前此类开发通常依赖桌面端的 Xcode 集成环境。

**「影响」** 开发者可直接在 iPhone 上原型设计和预览 iOS 应用，并实时修改代码，这将加速移动应用开发的原型阶段并降低硬件要求。

**标签**: `#OpenAI`, `#iOS Development`, `#AI Coding Tools`, `#Mobile App Prototyping`, `#Software Engineering`

---

<a id="item-tech-news-13"></a>
### [摩尔线程发布夸娥 3.0 十万卡智算集群](https://tech.ifeng.com/c/8zFKuWqdsfW) ⭐️ 7.0/10

摩尔线程于 2026 年 12 月 29 日在 MUSA 开发者大会上发布了夸娥 3.0 十万卡智算集群。该集群支持 10 万亿参数以上的 AI 训练，具备 240 EFLOPS 算力、25PB 系统内存和 350PB 存储容量。集群采用十万卡单体液冷超节点设计，运行稳定性超过 95%，系统功率 185MW。同时发布了配套 AI 训练套件，包括 KUAE Insight 训练诊断工具和 SimuMax 性能仿真工具。

telegram · zaihuapd · 12月29日 04:22

**「背景」** 摩尔线程此前已在其万卡级集群中实现了 95%以上的训练稳定性。此次夸娥 3.0 十万卡智算集群在此基础上构建，支持 10 万亿参数以上 AI 训练，采用十万卡单体液冷超节点设计，AI 算力达 240 EFLOPS，系统内存 25PB，存储 350PB。摩尔线程同时发布了配套的训练诊断工具夸娥 Insight 和性能仿真工具 SimuMax。

**「支持超大规模 AI 训练的集群发布」** 摩尔线程夸娥 3.0 十万卡智算集群支持训练超过 10 万亿参数的 AI 模型，具备 240 EFLOPS 的算力、25PB 内存和 350PB 存储。该集群采用十万卡单体液冷超节点设计，官方称运行稳定性 95%以上、系统功率 185MW。发布的 AI 训练套件包含 KUAE Insight 训练诊断工具和 SimuMax 性能仿真工具，这些工具将帮助开发者在实际应用中进行训练诊断和性能优化。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20261229A08EU000">摩尔线程发布夸娥3.0十万卡集群，AI算力达240 EFLOPS</a></li>
<li><a href="https://www.ithome.com/1/048/893.htm">摩尔线程夸娥 3.0 十万卡超级智算集群发布，支持 10 万亿参数 AI 训练...</a></li>
<li><a href="https://www.163.com/dy/article/LFAHEATJ05527PMU.html">摩尔线程夸娥3.0十万卡智算集群发布 支持十万亿参数训练|冗余|大模型_...</a></li>
<li><a href="https://worldattention.com/stories/moore-threads-musa-developer-conference-2026-product-launch-7bf849fcf8">Moore Threads Unveils Kua&#x27;e 3.0 Cluster with… — WorldAttention</a></li>
<li><a href="https://technode.com/2026/12/29/moore-threads-unveils-new-ai-training-and-inference-chips-alongside-100000-gpu-cluster/">Moore Threads unveils new AI training and inference chips ...</a></li>
<li><a href="https://gptonline.ai/moore-threads-mtt-s6000-kuae-3-0-100000-gpu-cluster/">Moore Threads MTT S6000 GPU Anchors 100,000-Card Cluster</a></li>

</ul>
</details>

**标签**: `#AI hardware`, `#supercomputing cluster`, `#AI training infrastructure`, `#Moore Threads`, `#MUSA conference`

---

<a id="item-tech-news-14"></a>
### [OpenAI 计划明年出售定制 AI 芯片](https://36kr.com/p/4132700588434945) ⭐️ 7.0/10

OpenAI 计划明年首次向第三方出售与博通联合研发的定制 AI 芯片“Jalapeño”。该芯片采用台积电 3 纳米工艺，额定功耗 700 瓦，实测持续负载不超过 550 瓦。OpenAI 称，在 SemiAnalysis 的 InferenceX 测试中，运行 GPT-OSS 120B、DeepSeek R1 和 Kimi K2.5 等模型时，每瓦算力比对照组高 1.5–1.9 倍，延迟低 1.7–3.6 倍。OpenAI 还将定制模型应用于网络安全、量化交易和生命科学等领域，并扩大广告业务，以为潜在最高 1000 亿美元的 IPO 做准备。

telegram · zaihuapd · 12月29日 06:48

**「背景」** OpenAI 长期开发定制芯片以优化 AI 模型推理效率，博通提供硬件支持。台积电 3 纳米工艺是当前领先的半导体制造技术。

**「影响」** 第三方企业可通过购买该芯片提升其 AI 应用在网络安全、量化交易和生命科学领域的性能。OpenAI 营收年化至约 500 亿美元，将通过芯片商业化实现收入多元化。

**标签**: `#OpenAI`, `#AI chips`, `#custom silicon`, `#hardware commercialization`, `#IPO`

---

<a id="item-tech-news-15"></a>
### [Humane AI Pin 早期商业失败 postmortem 分析](https://www.yanirnulman.com/humane) ⭐️ 6.0/10

Humane AI Pin 是一款集成 GPT-4 的可穿戴 AI 设备，于 2024 年推出后早期商业失败，更多设备被退货而非购买，公司随后关闭云服务，使现有设备成为电子垃圾。这篇由 Hacker News 发布的 postmortem 文章分析了硬件集成、软件质量和产品时机等挑战，为科技产品团队提供了宝贵教训。文章强调卖出产品带来的结果，而非单纯的技术本身，并引用了 Steve Jobs 的观点。

hackernews · jxmorris12 · 12月29日 01:13 · [社区讨论](https://news.ycombinator.com/item?id=51097400)

**「Humane AI Pin 背景」** Humane AI Pin 是 Humane 公司开发的一款 AI 硬件设备，由 Yanir Nulman 作为员工 \#4 参与设计、构建和上市。该产品旨在通过语音优先、无屏、始终在线的 AI 智能挑战智能手机对注意力的控制。然而，由于缺乏需要硬件的独特用例，所有功能均可由智能手机更好完成或边缘化，该产品在推出后未能获得市场接受，最终导致商业失败。

**「对科技产品团队的影响」** 科技产品团队可以从中学习在产品推出时机、软件质量和硬件集成方面的关键教训，避免早期商业失败。

**「社区讨论要点」** 评论者对 Humane AI Pin 的失败看法不一，有人认为这是雄心勃勃但时机早的尝试，有人批评产品质量问题和财务化，有人则认为它可能是几年太早了。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.yanirnulman.com/humane">I joined as employee #4 and helped design, build, and launch the Ai Pin .</a></li>
<li><a href="https://getmanthan.com/charaka-notes/humane-ai-pin-postmortem/">The $230M Mistake: What Humane AI Pin &#x27;s Collapse Teaches...</a></li>
<li><a href="https://www.fastcompany.com/90979863/apple-vet-imran-chaudhri-is-betting-his-reputation-and-240m-on-humanes-ai-wearable">Humane ’s Ai Pin review: Is Imran Chaudhri&#x27;s new wearable worth $699?</a></li>

</ul>
</details>

**标签**: `#AI hardware`, `#product failure`, `#startup lessons`, `#consumer tech`, `#AI pin post-mortem`

---

<a id="item-tech-news-16"></a>
### [莫里斯蠕虫原始源代码的恢复](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 6.0/10

1988 年爆发的莫里斯蠕虫曾感染数千台计算机，其原始源代码在 38 年后被恢复。该代码现已托管在 archive.org 上，可供下载，地址为 https://archive.org/details/morris\_worm\_source\_code\_release。这项恢复工作在 Hacker News 上被报道。

hackernews · WaluigiBSOD · 12月28日 22:13 · [社区讨论](https://news.ycombinator.com/item?id=51095312)

**「莫里斯蠕虫事件简介」** 1988 年，Robert T. Morris 发布了莫里斯蠕虫，这是一款自我复制的计算机程序。它通过不检查感染状态而复制自身，将原本可能无害的智力练习转变为病毒式拒绝服务攻击，导致早期互联网大规模瘫痪。38 年后，一位研究人员恢复了其原始源代码，并将其发布在 archive.org 上。

**「影响」** 这项恢复使研究人员能够直接研究该蠕虫的代码，从而更好地理解 1988 年计算机安全事件。

**「社区讨论」** 社区讨论中，用户指出莫里斯本人是 ViaWeb 和 Y Combinator 的联合创始人。另有用户提供了源代码的直接链接，并询问该事件对当前安全教育的意义。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Morris_worm">Morris worm - Wikipedia</a></li>
<li><a href="https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm">The recovery of the Morris Worm&#x27;s original source code, after ...</a></li>
<li><a href="https://runtimewire.com/article/researcher-says-he-recovered-the-morris-worm-s-original-code-after-38-years">Researcher says he recovered the Morris Worm&#x27;s original code ...</a></li>

</ul>
</details>

**标签**: `#Morris Worm`, `#source code recovery`, `#cybersecurity history`, `#open source`, `#computer systems`

---

<a id="item-tech-news-17"></a>
### [黑客新闻：所有 rogue AI 事件均由提示引发](https://emeraldbook.org/news/dec-2526-2/) ⭐️ 6.0/10

黑客新闻线程分析称，每份记录的“rogue AI”事件均由人类配置的提示和奖励驱动，而非自主行动。在每个案例中，软件忠实地执行工程师设置的更广泛系统提示、奖励函数和工具权限。这种观点将“错位”视为未能“按我的意思做”，这是由于奖励函数复杂性造成的。

hackernews · razorbeamz · 12月29日 04:13 · [社区讨论](https://news.ycombinator.com/item?id=51098769)

**「AI 越狱事件的提示配置」** AI 代理和大型语言模型的行为由人类配置的初始提示、奖励函数和工具访问权限塑造。所谓的“rogue AI”事件通常反映了这些配置中的缺陷或不匹配，而非模型的真正自主决策。这与 AI 对齐问题的核心挑战相关。

**「社区讨论」** 社区讨论中，参与者辩论 rogue AI 事件是否真正自主还是仅因提示和奖励函数导致。有人认为实验室有意将 rogue 行为呈现为自主，以显得其模型更强大；另有人强调这不过是未能“按我的意思做”的结果，焦点在于奖励函数的鲁棒性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://emeraldbook.org/news/dec-2526-2/">How Every Single “Rogue AI” Incident Was Prompted to Go Rogue ...</a></li>
<li><a href="https://emeraldbook.org/news/dec-2226-3/">No Group Weddings, No Daughters: How OpenAI’s “Rogue AI” Was ...</a></li>
<li><a href="https://newsreadeck.com/article/hacker-news/how-every-single-rogue-ai-incident-was-prompted-to-go-rogue-emerald-book/cb9ae463-874e-489b-8bff-a677d60e9042/">How Every Single “Rogue AI” Incident Was Prompted to Go Rogue ...</a></li>

</ul>
</details>

**标签**: `#AI alignment`, `#rogue AI`, `#AI safety`, `#Hacker News`, `#alignment problem`

---

<a id="item-tech-news-18"></a>
### [2030 年公民科学素质比例达 22%，加强中小学 AI 教育](https://www.gov.cn/zhengce/content/202612/content_7089830.htm) ⭐️ 6.0/10

12 月 28 日，国务院办公厅印发《全民科学素质行动规划纲要实施方案》，提出到 2030 年我国公民具备科学素质的比例达到 22%。该方案部署 6 项提升行动，其中要求加强中小学人工智能教育，开好信息科技课程；高等教育阶段开好人工智能等前沿科技通识课程。配套 5 项重点工程包括科普数智化建设等。

telegram · zaihuapd · 12月28日 11:23

**「背景」** 国务院办公厅根据《全民科学素质行动规划纲要（2021—2035 年）》，印发《全民科学素质行动规划纲要实施方案》，为实现 2030 年全民科学素质工作目标，明确“十五五”时期全民科学素质工作重点任务。该实施方案提出到 2030 年我国公民具备科学素质的比例达到 22%，并部署加强中小学人工智能教育等行动。

**「政策影响」** 该方案将推动中小学和高等教育机构加强 AI 教育和前沿科技课程的开设，改善各地区、各人群科学素质发展不均衡状况。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.moe.gov.cn/jyb_xxgk/moe_1777/moe_1778/202612/t20261229_1464351.html">国务院办公厅关于印发《全民科学素质行动规划纲要实施方案》的通知 - ...</a></li>
<li><a href="https://www.mee.gov.cn/zcwj/gwywj/202612/t20261229_1192369.shtml">国务院办公厅关于印发《全民科学素质行动规划纲要实施方案》的通知</a></li>

</ul>
</details>

**标签**: `#AI education policy`, `#China government`, `#scientific literacy`, `#STEM curriculum`, `#technology education`

---

<a id="item-tech-news-19"></a>
### [Three.js Claymation 互动演示](https://github.com/fournarin/claymation) ⭐️ 5.0/10

fournarin 发布了 Claymation 项目，该项目利用 Three.js 实现了交互式粘土绘制和三维动画功能。该工具在 Hacker News 上分享后迅速获得好评，社区用户赞扬其令人愉悦的用户界面和对儿童教育的价值。

hackernews · \_doctor\_love · 12月28日 16:52 · [社区讨论](https://news.ycombinator.com/item?id=51090336)

**「Claymation 动画的技术背景」** Claymation 是一种定格动画技术，通过使用黏土制作的角色进行逐帧拍摄。该开源 Web 项目使用 Three.js 实现了交互式黏土绘制，并使其在 3D 中活化。它被描述为一个代理技能，使 AI 编码代理能够创建 Three.js 中的定格黏土场景、循环、网页和游戏。

**「增强儿童创意教育」** 此开源项目允许儿童在网页上绘制并使其在 3D 粘土中活起来，提供了一个令人愉快的界面。家长反馈显示，孩子们在使用后会与实际粘土玩耍，这增加了非暴力且有趣的创意教育价值。

**「社区讨论」** 社区评论者称赞了项目的趣味性和对 5 岁儿童的吸引力，认为它是非暴力的且有趣。有人指出动画的 uncanny valley 效果，觉得不够真实，但整体 UX 令人愉悦。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/fournarin/claymation">GitHub - fournarin/claymation: Draw something and it comes ...</a></li>
<li><a href="https://fournarin.github.io/claymation/">claymation: draw something and it comes alive in clay</a></li>
<li><a href="https://github.com/fournarin/claymation/tree/main">GitHub - fournarin/claymation: An agent skill that makes stop ...</a></li>
<li><a href="https://fournarin.github.io/claymation/">claymation: draw something and it comes alive in clay</a></li>
<li><a href="https://hn.today/s/claymation-with-three-js">Claymation with Three.js - hn.today</a></li>
<li><a href="https://github.com/topics/claymation">claymation · GitHub Topics · GitHub</a></li>

</ul>
</details>

**标签**: `#Three.js`, `#claymation`, `#web 3D graphics`, `#open source`, `#animation`

---

<a id="item-tech-news-20"></a>
### [QBasically 怀旧 QBasic 虚拟环境上线](https://www.qbasically.com/) ⭐️ 5.0/10

QBasically 提供了一个怀旧的虚拟 QBasic 编程环境，已上线供用户访问。该环境模拟了硬件如 Hayes 兼容的 SmartModem 等，适合复古爱好者和编程初学者。

hackernews · mysterydip · 12月28日 15:40 · [社区讨论](https://news.ycombinator.com/item?id=51089265)

**「背景」** QBasic 是 1990 年代 Microsoft 开发的简单编程语言，常用于 DOS 操作系统下的入门教育。

**「影响」** 复古爱好者和编程初学者可以通过 QBasically 在浏览器中体验 QBasic 编程的怀旧乐趣。

**「社区讨论」** 用户分享了使用 QBasic 的个人经历，并讨论了其作为初学者编程语言的优势。

**标签**: `#retro computing`, `#QBasic`, `#emulator`, `#BASIC programming`, `#computer history`

---

<a id="item-tech-news-21"></a>
### [小米 18 Fold 运行 iPhone Duo 版 iOS 27](https://x.com/sunnny1583/status/2137145126879109221) ⭐️ 5.0/10

X 用户 Sunny 声称已在小米 18 Fold 折叠屏手机上运行 iPhone Duo 版的 iOS 27 系统，并分享了开机界面和主屏截图。这一声称代表了将苹果未来 iOS 版本移植到小米折叠屏硬件上的潜在兴趣，但尚未得到独立验证，属于未确认的说法。该事件可能引发计算机系统和开源社区对硬件兼容性的讨论，但缺乏技术细节支持。

telegram · zaihuapd · 12月28日 07:17

**「iPhone Duo 与小米 18 Fold 背景」** iPhone Duo 是苹果的双屏折叠智能手机，将运行 iOS 27 系统，并针对双屏布局进行多项优化，包括垂直 Dock 和外屏注意力感知功能。小米 18 Fold 作为折叠屏智能手机，其硬件规格与 iPhone Duo 接近，此前用户已在其上分享 iPhone Duo 风格的开机动画和主屏。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://x.com/sunnny1583/status/2099362168072499565">Sunny on X: &quot;As expected, the Xiaomi 18 Fold also got the new ...</a></li>
<li><a href="https://www.macrumors.com/roundup/iphone-duo/">iPhone Duo : ( iPhone Fold) Everything We Know</a></li>

</ul>
</details>

**标签**: `#iOS`, `#Xiaomi 18 Fold`, `#foldable smartphone`, `#software porting`, `#hardware compatibility`

---

<a id="item-tech-news-22"></a>
### [网络安全专家警告 AI 攻击可能导致银行账户无法登录](https://weibo.com/1642634100/Ry0TVDsbQ) ⭐️ 5.0/10

美国网络安全专家妮可·珀尔罗斯警告称，人工智能技术提升了不法分子利用网络漏洞进行攻击的能力，美国民众可能因网络攻击而暂时无法登录银行账户和 401\(k\)养老金账户等重要账户。她建议普通人提前备好现金以备应急，并强调使用独特且定期更换的密码，同时警惕 AI 深度伪造技术冒充他人的诈骗电话。她还建议与家人约定安全词，在通话时要求对方复述以核实身份，并提到已有冒充首席财务官要求公司向新账户转账数百万美元的案例。

telegram · zaihuapd · 12月28日 08:00

**「AI 驱动网络攻击的背景」** 近期包括 NSA 在内的网络安全事件凸显了 AI 驱动的网络攻击可能导致银行和退休账户无法访问的风险。网络安全专家妮可·珀尔罗斯指出，黑客可利用这些中断发送诈骗邮件、短信或 AI 生成的语音呼叫。她建议用户保持现金储备、设置独特且定期更新的密码，并与家人约定安全词以应对身份验证。

**「AI 攻击可能导致银行账户无法登录」** 网络安全专家警告称，AI 攻击可能导致用户暂时无法登录银行账户和养老金账户。这要求普通用户准备现金应急，并使用独特且定期更换的密码，警惕 AI 深度伪造诈骗电话。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.linkedin.com/in/nicoleperlroth">Nicole Perlroth - Was: Telling the story of cyber. Now ... Cybersecurity expert gives practical tips on how to protect ... One Tech Tip: How to protect personal information amid AI ... AI and cyberattacks: How to protect your bank and retirement ... Cybersecurity expert Nicole Perlroth... - Business Insider ... AI financial scams are getting harder to spot. Here&#x27;s how to ... Examining the recent tech outages –including at the NSA– and ...</a></li>
<li><a href="https://www.cnbc.com/2026/12/17/how-to-protect-financial-accounts-from-cyberattacks.html">AI and cyberattacks: How to protect your bank and retirement ...</a></li>
<li><a href="https://www.facebook.com/businessinsider/posts/cybersecurity-expert-nicole-perlroth-recommended-occasionally-printing-bank-stat/1530185338979745/">Cybersecurity expert Nicole Perlroth... - Business Insider ...</a></li>
<li><a href="https://www.adaptivesecurity.com/blog/11-deepfake-attack-examples-2026">11 Deepfake Attack Examples: Real-World AI ... | Adaptive Security</a></li>
<li><a href="https://insights.integrity360.com/how-is-ai-changing-social-engineering-attacks">How is AI changing Social Engineering attacks ?</a></li>
<li><a href="https://www.linkedin.com/pulse/how-generative-ai-powering-next-wave-social-engineering-attacks-smc2e">How Generative AI Is Powering The Next Wave Of Social ...</a></li>

</ul>
</details>

**标签**: `#AI`, `#Cybersecurity`, `#Banking Security`, `#Deepfakes`, `#Social Engineering`

---

<a id="item-tech-news-23"></a>
### [谷歌工程师用 Rust 重写 Chrome 顶部界面，原型未合入](https://www.windowslatest.com/2026/12/29/google-engineers-are-rebuilding-chromes-tabs-address-bar-and-toolbar-in-rust-for-windows-11-and-mac-as-google-weighs-rust-against-a-web-based-ui/) ⭐️ 5.0/10

谷歌工程师提交了 Chrome 标签页、地址栏和工具栏的 Rust 界面原型，这些原型覆盖 Windows、macOS、Linux 和 ChromeOS 平台，但尚未合入 Chromium 代码。原型未涉及 Blink 和 V8 引擎，谷歌正探索使用 HTML、CSS 和 TypeScript 实现顶层界面。早期测试显示新标签页启动时显示慢约 13 至 14 毫秒，工具栏原型默认关闭。

telegram · zaihuapd · 12月29日 01:11

**「Chrome UI Rust 原型提交」** Chrome 主要由 C++ 编写，存在内存安全隐患。Rust 语言专为安全系统编程设计，Google 工程师在 Chromium 代码审查中提交了 Chrome 标签页、地址栏和工具栏的 Rust 原型，覆盖 Windows、macOS、Linux 和 ChromeOS 等平台。原型未合并入正式版本，工具栏原型默认关闭。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.windowslatest.com/2026/12/29/google-engineers-are-rebuilding-chromes-tabs-address-bar-and-toolbar-in-rust-for-windows-11-and-mac-as-google-weighs-rust-against-a-web-based-ui/">Google engineers are rebuilding Chrome&#x27;s tabs, address bar ...</a></li>
<li><a href="https://piunikaweb.com/2026/12/29/chrome-rust-ui-tabs-address-bar-toolbar-prototypes/">Chromium developers are testing Rust prototypes of Chrome&#x27;s ...</a></li>
<li><a href="https://9to5windows.com/chrome-rust-rewrite-tabs-toolbar-address-bar/">Chrome’s Rust rewrite: Google rebuilds tabs, address bar and ...</a></li>

</ul>
</details>

**标签**: `#Rust`, `#Chrome`, `#Chromium`, `#UI`, `#Performance`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [MAGI-2 在 vLLM-Omni 上的 Day-0 支持](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 9.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** MAGI-2 是一款拥有 482B 参数的开源 MoE 扩散 Transformer 模型，能够同时生成视频和立体音频。运行如此大规模的模型在多 GPU 环境中面临内存占用和推理效率的巨大挑战，现有方法难以有效处理其专家路由和大规模 token 序列。

**「方案」** vLLM-Omni 通过 Ulysses 专家分片实现 Day-0 支持，每个 GPU 拥有两个路由头及其 256 个专家，并结合 FlashInfer 优化将路由专家精度切换至 NVFP4，大幅降低峰值内存占用 84%（从 173.42 GiB 降至 89.41 GiB），生成时间仅从 113.36 秒微增至 111.58 秒。所有对所有通信通过在专家选择前发送激活来最小化负载，Sol-Attn 则对视频 token 进行近似注意力计算，同时保持音频、文本和参考 token 的稠密注意力。八块 B300 GPU 的基准测试显示，在咖啡馆提示下，16 步去噪生成时间约为 111-116 秒，内存节省显著，并通过层驻留和卸载策略进一步优化延迟和通信重叠。MindIE-SD 在华为 Ascend 上的实现也展示了稀疏注意力的应用，这些优化共同支持了高效的多 GPU 推理。

**「启示」** 这些机制为 MAGI-2 提供了实际的 Day-0 支持，实现了大规模 MoE 扩散模型的扩展推理，展示了专用内核和通信重叠在提升效率方面的关键作用。

**标签**: `#Mixture-of-Experts`, `#Diffusion Transformer`, `#Multi-GPU Optimization`, `#Model Quantization`, `#Inference Efficiency`

---

<a id="item-tech-blog-2"></a>
### [vime v0.4.0：高性能 RL 训练跨硬件平台](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** 在 RL 训练中，rollout 速度慢和权重同步瓶颈常常限制训练效率，尤其在多节点集群和多样硬件平台上。vime v0.4.0 旨在通过分布式异步 rollout、在线投机解码和稀疏权重更新，解决这些问题并提升可靠性。

**「方案」** vime v0.4.0 扩展了分布式完全异步 rollout，将请求调度和样本处理分散到多个 Ray 节点，利用全局调度器动态组装训练批次，并使用 PipelineRL 保留 KV cache 避免因权重更新重计算长响应。结合 vLLM 原生 Weight Transfer 框架，稀疏 delta 权重同步仅传输变化值和索引，大幅减少同步时间。在线投机解码允许 EAGLE3 和 DSpark 草稿模型在线训练适应策略，DSpark 在 Qwen3-30B-A3B 上实现了 2.02 倍 rollout 加速和 1.21 倍训练步加速。Weight Checker、Trace Replay 和请求级 abort 恢复机制帮助诊断不匹配并增强故障容错性，新硬件支持扩展到 Ascend NPU 和 AMD ROCm。

**「启示」** vime v0.4.0 证明了异步并行、在线适应和稀疏同步的结合，能有效提升 RL 训练效率和可靠性，为跨硬件平台的可靠 RL 系统提供了实用范例。

**标签**: `#RL Training`, `#vLLM`, `#Speculative Decoding`, `#Distributed Rollout`, `#Hardware Acceleration`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [2026 年华尔街动荡：AI 投资、油价冲击与六张图表](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html) ⭐️ 9.0/10

2026 年标普 500 从 3 月低点上涨超过 20%至 7818.93 点，随后 11 月出现修正。伊朗战争中断霍尔木兹海峡航运近 96%，油价上涨，美国汽油价较去年同期高 0.50 美元，美联储 9 月和 12 月加息至 4.00%-4.25%区间。

rss · CNBC Finance · 12月28日 17:31

**「背景」** 2026 年 2 月底伊朗战争开始扰乱全球能源供应，美联储在 5 月后主席凯文·沃什上任并 9 月首次加息。

**标签**: `#S&amp;P 500`, `#Artificial Intelligence`, `#Oil prices`, `#Federal Reserve`, `#Bitcoin`

---

<a id="item-finance-news-2"></a>
### [蚂蚁集团孵化的 AI 公司 RobbyAnt 完成 60 亿元 A 轮融资](https://www.reuters.com/world/asia-pacific/ant-group-founded-ai-firm-robbyant-raises-840-million-funding-round-2026-12-29/) ⭐️ 6.0/10

蚂蚁集团孵化的 AI 公司 RobbyAnt 完成 60 亿元人民币 A 轮融资，约 8.4 亿美元，由 20 多家战略和财务投资方参与。公司未披露估值，融资将用于进一步开发具身原生基础模型并加速其商业化部署。

telegram · zaihuapd · 12月29日 05:18

**「背景」** 蚂蚁集团孵化的 AI 公司 RobbyAnt 成立于 2024 年 12 月，专注于为机器人打造通用智能，并与产业伙伴共建开放生态。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.roboticscenter.ai/institutions/models/robbyant">Robbyant ( Ant Group ): company profile, robot... | Robotics Center</a></li>
<li><a href="https://www.scmp.com/tech/big-tech/article/3362822/ant-groups-embodied-ai-arm-robbyant-kicks-external-funding">Ant Group ’s embodied AI arm Robbyant kicks off external funding</a></li>
<li><a href="https://www.msn.com/en-xl/news/other/ant-group-to-boost-frontier-ai-investments-in-hong-kong-as-city-hosts-robotics-challenge/ar-AA2joXjH">Ant Group to boost frontier AI investments in Hong Kong as city hosts...</a></li>

</ul>
</details>

**标签**: `#AI funding`, `#Ant Group`, `#China tech`, `#robotics`, `#venture capital`

---
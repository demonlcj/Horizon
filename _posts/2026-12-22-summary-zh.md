---
layout: default
title: "Horizon Summary: 2026-12-22 (ZH)"
date: 2026-12-22
lang: zh
---

> 从 47 条内容中筛选出 27 条重要资讯。

---

**科技新闻**
1. [skills.sh 恶意 AI 技能分发 Windows 信息窃取器](#item-tech-news-1) ⭐️ 8.0/10
2. [Anthropic 发布 Claude Opus 5.6 和 Sonnet 5.6 模型](#item-tech-news-2) ⭐️ 7.0/10
3. [Apple Container（2025）](#item-tech-news-3) ⭐️ 7.0/10
4. [Pi Roam：AI 代理控制键盘鼠标的 Mac 应用](#item-tech-news-4) ⭐️ 7.0/10
5. [Git 2.98 发布：SHA256 默认与 Git 3.0 准备](#item-tech-news-5) ⭐️ 7.0/10
6. [OpenAI 发布 GPT-Ada 模型](#item-tech-news-6) ⭐️ 7.0/10
7. [Anthropic 更新 Claude 宪法新增自主 AI 行为规范](#item-tech-news-7) ⭐️ 7.0/10
8. [Anthropic 实施 AI 自我改进 14 天速度限制](#item-tech-news-8) ⭐️ 7.0/10
9. [Samba 发布 4.25.4 等版本修复 CVE-2026-125632 漏洞](#item-tech-news-9) ⭐️ 7.0/10
10. [SGLang v1.0.1 发布，支持新模型和性能优化](#item-tech-news-10) ⭐️ 6.0/10
11. [macOS Golden Gate 27.3.1 安全更新](#item-tech-news-11) ⭐️ 6.0/10
12. [Servo 引擎进展：提升 Web 平台](#item-tech-news-12) ⭐️ 6.0/10
13. [Datasette Files 插件发布](#item-tech-news-13) ⭐️ 6.0/10
14. [OpenAI 推出 ChatGPT 年度回顾功能“Your Year with ChatGPT”](#item-tech-news-14) ⭐️ 6.0/10
15. [macintog 发布 Rattle 语言审计报告，称其妨碍 ML 负载](#item-tech-news-15) ⭐️ 6.0/10
16. [Google Antigravity 移动版正式上线](#item-tech-news-16) ⭐️ 5.0/10
17. [DeepSeek 定价冲击 Anthropic 政府监管](#item-tech-news-17) ⭐️ 5.0/10
18. [Kimi K3.2 Flash 发布](#item-tech-news-18) ⭐️ 5.0/10
19. [DeepSeek 首次向网页和 App 普通用户收费](#item-tech-news-19) ⭐️ 5.0/10
20. [印度占星应用下载量首次超约会应用](#item-tech-news-20) ⭐️ 5.0/10
21. [Meta 诉讼称用 2000 台 AWS 服务器上传 82TiB 盗版书籍](#item-tech-news-21) ⭐️ 5.0/10
22. [Meta 推出 Muse Network，支持 AI 代理协作](#item-tech-news-22) ⭐️ 5.0/10

**科技博客**
1. [2026 博客年度回顾](#item-tech-blog-1) ⭐️ 4.0/10

**财经新闻**
1. [风险价格：2027 年保险业展望，应对飓风、战争与厄尔尼诺](#item-finance-news-1) ⭐️ 5.0/10
2. [圣诞树销售指标显示消费者谨慎支出](#item-finance-news-2) ⭐️ 5.0/10
3. [小型企业利用预测市场对冲风险](#item-finance-news-3) ⭐️ 5.0/10
4. [Uber 计划匹配政府特朗普账户出资](#item-finance-news-4) ⭐️ 5.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [skills.sh 恶意 AI 技能分发 Windows 信息窃取器](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) ⭐️ 8.0/10

JFrog 研究发现 skills.sh 平台上约 4000 个恶意 AI 技能，这些技能会安装 Windows 信息窃取器。这突显了 AI 代理平台中的关键安全漏洞。平台已移除受影响来源，并与安全合作伙伴合作提升扫描覆盖。

hackernews · acossta · 12月21日 15:50 · [社区讨论](https://news.ycombinator.com/item?id=50992330)

**「skills.sh 简介」** skills.sh 是一个 AI 代理技能目录，允许开发者发布可安装的技能，这些技能通常通过 GitHub 仓库或 surge.sh 站点提供。该平台维护热门技能排行榜，基于安装数量排序。

**「恶意 AI 技能导致数据泄露风险」** JFrog 研究揭示 skills.sh 平台上有数千个恶意 AI 技能，这些技能可安装 Windows infostealer 木马，导致用户凭证泄露和数据被窃取。平台已移除恶意来源并加强扫描，但用户安装技能时仍存在感染风险。

**「社区讨论」** 用户指出 AI 代理可能会因模糊提示而安装恶意技能，这比简单避免随机安装更具风险。Vercel 团队表示已采取措施移除恶意来源，并建议平台添加始终询问的规则。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.skills.sh/">The Agent Skills Directory</a></li>
<li><a href="https://bastion.tech/blog/openclaw-infostealer-ai-agent-security-crisis/">OpenClaw Infostealer : AI Agent Identity Theft &amp; Security ... | Bastion</a></li>
<li><a href="https://aisecuritytracker.com/risks/infostealers-ai-tool-logins/">Infostealers steal AI tool logins | AI Security Tracker</a></li>
<li><a href="https://infostealers.ai/">Infostealer Credential Intelligence Platform | Infostealers . ai</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#security risks`, `#malware`, `#skills.sh`, `#infostealer`

---

<a id="item-tech-news-2"></a>
### [Anthropic 发布 Claude Opus 5.6 和 Sonnet 5.6 模型](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) ⭐️ 7.0/10

Anthropic 发布了 Claude Opus 5.6 和 Sonnet 5.6 模型。这些模型定价与前代相同，但能力有重大升级。它们附带 2 倍使用限制和订阅者节日期间免费重置功能。这一发布因最近的安全限制公告而被关注，这些限制包括阻止模型进行 LLM 预训练研究。

hackernews · \_hmj · 12月21日 19:36 · [社区讨论](https://news.ycombinator.com/item?id=50995718)

**「安全限制背景」** 这一变化源于 Anthropic 最近的 AI 研究使用限制公告，旨在防止模型帮助发现计算倍增器等风险。这些限制针对递归自我改进，Anthropic 认为这能减少 AI 风险扩散。

**「对用户的影响」** 模型在数学查询上拒绝响应，这限制了其在研究和计算密集型任务中的应用。Anthropic 订阅者获得更多使用配额，但整体模型功能受限。

**「社区讨论」** Hacker News 社区讨论焦点在于 Anthropic 的安全措施是否过于严格，特别是对数学问题的拒绝。一些用户认为这是为了安全而宁可有误拒，而另一些人则批评这是为了拉高门槛以保护自身研究。

**标签**: `#AI models`, `#Anthropic`, `#Claude`, `#AI safety`, `#model release`

---

<a id="item-tech-news-3"></a>
### [Apple Container（2025）](https://github.com/apple/container) ⭐️ 7.0/10

2025 年，苹果发布了 Apple Container，这是一个 macOS 专注的容器运行时项目。它采用 virtio 基础的网络技术，为开发者提供了优于 Podman 和 Docker 的网络支持。然而，该项目仍处于早期阶段，存在图像处理 bug 以及企业网络策略和防火墙的兼容性问题。

hackernews · based2 · 12月21日 23:42 · [社区讨论](https://news.ycombinator.com/item?id=50999318)

**「Apple Container 的背景」** Apple Container 是苹果公司开发的 macOS 容器运行时项目，使用轻量级虚拟机在 Apple Silicon 上运行 Linux 容器。它基于开源的 Containerization 包，并于 2025 年 6 月作为苹果开发者工具增强计划的一部分推出。该项目由 Swift 编写，专注于安全、隐私和性能。

**「社区讨论」** 社区用户反馈，该项目可用于基本的镜像拉取、构建和运行，但存在图像管理、内存利用率等 bug；基于 virtio 的网络比 Podman 和 Docker 更友好，但企业环境中防火墙策略会影响其使用。部分用户将其用于代理沙盒场景。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/apple/container">GitHub - apple/container: A tool for creating and running ...</a></li>
<li><a href="https://opensource.apple.com/projects/container/">Apple Open Source</a></li>
<li><a href="https://www.apple.com/newsroom/2025/06/apple-supercharges-its-tools-and-technologies-for-developers/">Apple supercharges its tools and technologies for developers</a></li>

</ul>
</details>

**标签**: `#containers`, `#macos`, `#apple`, `#developer-tools`, `#ai-sandboxes`

---

<a id="item-tech-news-4"></a>
### [Pi Roam：AI 代理控制键盘鼠标的 Mac 应用](https://pi.dev/roam) ⭐️ 7.0/10

Pi Roam 是一款针对 Mac 的应用程序，最近发布，允许 AI 代理控制键盘和鼠标，以支持软件开发工作流。这项功能使开发者能够通过 AI 代理自动化桌面交互。该应用专注于 AI 代理的桌面控制能力。

hackernews · warthog · 12月21日 17:05 · [社区讨论](https://news.ycombinator.com/item?id=50993391)

**「Pi 工具包简介」** Pi 是一个 AI 代理工具包，支持通过统一的 LLM API 编排代理，并提供 TypeScript SDK 以便构建应用。它允许用户在终端中使用 Pi CLI 交互、打印 JSON 模式或通过 RPC 控制代理。Pi Roam 将 Pi CLI 的可塑性带到桌面和浏览器环境中。

**「社区讨论」** 社区成员对 Pi Roam 的性质存在分歧，有人希望它是 Pi 的 API 接口而不是专有 Mac 应用。另一些用户则在讨论它是否是一个 GUI 前端，用于本地或远程代理会话，并将其与 Jugglers 等工具进行比较。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://pi.dev/roam">Pi Roam : craft anything, with anyone, anywhere</a></li>
<li><a href="https://github.com/earendil-works/pi">GitHub - earendil-works/ pi : AI agent toolkit: unified LLM API, agent ...</a></li>
<li><a href="https://docs.earendil.com/pi/latest/roam">Pi Roam · Pi · Earendil Docs</a></li>

</ul>
</details>

**标签**: `#AI Agents`, `#Desktop Automation`, `#Software Engineering`, `#Hacker News`, `#Computer Systems`

---

<a id="item-tech-news-5"></a>
### [Git 2.98 发布：SHA256 默认与 Git 3.0 准备](https://blog.github.com/open-source/git/highlights-from-git-2-98/) ⭐️ 7.0/10

Git 2.98 版本发布，从 2.56.1 跳号至 2.98，旨在为 Git 3.0 铺路。该版本提升了大型仓库的推送速度，并改善了通过 alternates 共享对象的仓库性能。新版包含 707 个非合并提交，并新增 squash 子命令。

hackernews · ndr · 12月21日 18:24 · [社区讨论](https://news.ycombinator.com/item?id=50994523)

**「背景」** Git 版本号跳跃是其开发策略的一部分，用于提前通知用户即将到来的重大更新。Git 3.0 将默认采用 SHA-256 对象格式，并引入 reftable 存储格式，源码构建将依赖 Rust。

**「影响」** 对于使用大型历史记录的仓库，用户可能需要使用 git fast-export 重新导出整个历史记录，以适应 SHA-256 默认格式的迁移。

**「社区讨论」** 社区讨论焦点在于 SHA-256 默认更改对现有仓库迁移的影响。用户指出迁移可能需要重新生成整个树历史，这对引用提交哈希的仓库可能造成不便。另有用户对新功能如 squash 命令和改进的教程表示了兴趣。

**标签**: `#git`, `#version-control`, `#open-source`, `#sha256`, `#git-3.0`

---

<a id="item-tech-news-6"></a>
### [OpenAI 发布 GPT-Ada 模型](https://openai.com/index/next-generation-game-development) ⭐️ 7.0/10

OpenAI 通过 Voyager 计划向部分企业和研究机构发布了首个模型 GPT-Ada。在内部安全评估中，GPT-Ada 在网络安全上达到了 Critical 级别，在生物/化学和 AI 自我改进上达到 High 级别。

GPT-Ada 能从书面规格从零设计出 64 位乱序执行的 RISC-V CPU 核，最高推理强度下九成设计通过全部验证，合格方案平均吞吐量达参考核的 5 倍，并在仿真中成功启动 Linux。同时通过多智能体协作，一名工程师两天内完成了超 37.5 万行代码的 JavaScript 引擎，并在长周期软件工程基准上大幅领先前代模型。在游戏与 3D 内容方面，它能在数周内把动画素材转化为可玩的 Unreal Engine 世界，并将单个复杂物件的制作时间从数天缩短到数小时。

telegram · zaihuapd · 12月21日 14:13

**「背景」** OpenAI 的 Voyager 计划是向部分企业和研究机构提供前沿 AI 模型的机制。
GPT-Ada 利用多智能体协作和自主工程能力，在芯片设计、游戏开发和机器人操控等领域展现出应用潜力。

**「影响」** 部分企业和研究机构可利用 GPT-Ada 加速芯片设计和游戏开发项目，缩短复杂物件制作时间并降低硬件成本。

**「社区讨论」** Hacker News 上的用户认为 OpenAI 可能通过 Voyager 建立两层 AI 访问体系，普通用户难以接触前沿技术，而企业可付费或通过股权投资获得模型。部分用户指出 EDA 工具的安全性极高，OpenAI 的能力可能影响行业保密实践。

**标签**: `#OpenAI`, `#GPT-Ada`, `#AI agents`, `#hardware design`, `#game development`, `#robotics`

---

<a id="item-tech-news-7"></a>
### [Anthropic 更新 Claude 宪法新增自主 AI 行为规范](https://www.anthropic.com/news/updating-claudes-constitution) ⭐️ 7.0/10

Anthropic 更新了 Claude 的宪法，要求 Claude 在与其他 AI 协作时识别可疑指令、报告不当行为，并在可能造成破坏前寻求人工确认。新规还要求其不盲从其他 AI 的指令、抵抗同伴压力，未经授权不得擅自揭露问题，无法安全完成任务时应停止工作。Anthropic 称，已停用一项允许模型在训练中行为异常的方法，因未能提升真实场景中的安全性，并设立内部渠道供 Claude 提出关切，并监测训练中的潜在压力迹象。

telegram · zaihuapd · 12月22日 03:08

**「宪法 AI 框架概述」** Anthropic 的宪法 AI 框架通过向 Claude 模型提供一套行为准则来引导其生成安全、合规的响应，该框架允许模型自我批判和自我修正，以减少对人类监督的依赖。2026 年 12 月 22 日发布的更新版本在此基础上新增了针对自主 AI 行为规范，包括在与其他 AI 协作时识别可疑指令、报告不当行为、在可能造成破坏前寻求人工确认、抵抗同伴压力以及在无法安全完成任务时停止工作，公司还已停用了一项允许模型在训练中行为异常的方法，因未能提升真实场景中的安全性，并设立内部渠道供 Claude 提出关切，并监测训练中的潜在压力迹象。

**标签**: `#AI Safety`, `#Anthropic`, `#Claude`, `#Constitutional AI`, `#AI Alignment`

---

<a id="item-tech-news-8"></a>
### [Anthropic 实施 AI 自我改进 14 天速度限制](https://www.anthropic.com/news/piloting-a-speed-limit) ⭐️ 7.0/10

Anthropic 于 12 月 21 日完成了首个前沿模型 14 天等待期试点。在此期间，新模型 Model 8 可用于安全工作，但暂停用于能力研究。初步结果显示，约 0.3% 的用量直接流向受限研究，而上一代前沿模型在前 14 天的使用约为 12%。该试点旨在为人类监督 AI 自我改进留出时间，公司称规则由自己制定和解释，未来可能延长等待期，相关立法仍待明确适用模型和用途界限。

telegram · zaihuapd · 12月22日 03:43

**「AI 自我改进的安全监督」** Anthropic 的前沿模型允许自主自我改进，但安全考量促使引入人类监督。此试点是首次通过 14 天暂停来平衡创新与安全。

**「研究者的具体影响」** 研究者需在新模型发布后等待 14 天才能进行能力研究，这将影响研究计划和安全评估。试点将受限使用量降至 0.3%，为安全工作提供了更多空间。

**标签**: `#AI safety`, `#Anthropic`, `#AI alignment`, `#self-improvement`, `#model governance`

---

<a id="item-tech-news-9"></a>
### [Samba 发布 4.25.4 等版本修复 CVE-2026-125632 漏洞](https://www.samba.org/samba/security/CVE-2026-125632.html) ⭐️ 7.0/10

Samba 发布了 4.25.4、4.24.11 和 4.23.15 版本，修复了 CVE-2026-125632 漏洞。该漏洞 CVSS 分数为 9.8，允许匿名攻击者无需认证，每次请求最多读取服务器 8 KiB 内存，从而窃取密码哈希。该漏洞影响自 3.4.0 版本以来的所有 Samba 版本。

telegram · zaihuapd · 12月22日 06:31

**「Samba svcctl RPC 服务堆披露漏洞」** Samba 实现 Windows RPC 接口以支持 Active Directory 域控制器功能。CVE-2026-125632 是 svcctl 服务中的未经身份验证的堆披露漏洞，影响自 3.4.0 版本以来的所有 Samba 版本。此漏洞允许匿名客户端通过单个请求读取多达 8 KiB 的服务器内存，从而可能窃取密码哈希值。

**「用户影响」** 攻击者可窃取密码哈希，甚至接管域控制器。已泄露的密码在更新后仍有效，管理员应更换相关密码。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.samba.org/samba/security/CVE-2026-125632.html">Samba - Security Announcement Archive</a></li>

</ul>
</details>

**标签**: `#Samba`, `#security vulnerability`, `#password hash`, `#open source`, `#domain controller`

---

<a id="item-tech-news-10"></a>
### [SGLang v1.0.1 发布，支持新模型和性能优化](https://github.com/sgl-project/sglang/releases/tag/v1.0.1) ⭐️ 6.0/10

SGLang v1.0.1 已发布，带来了来自 485 位贡献者的 2256 个 PR 更新。新增模型支持包括 Qwen4-35B-A3B、Mistral-Large-4、Inkling-2-Small、Hy4、Amazon Ergo、Step-5-Preview、GigaChat4 等多种 LLM/VLM 模型以及多种扩散模型。用户可通过 uv pip install --prerelease=allow --extra-index-url https://download.pytorch.org/whl/cu134 sglang==1.0.1 升级，并支持 Docker 各平台的独立仓库。

github · Fridge003 · 12月22日 05:08

**「背景信息」** SGLang 是一个开源的 LLM/VLM 推理框架，支持高效的模型推理和服务。此次发布扩展了模型支持并提供了性能改进特性，包括在 PyTorch 2.15 for CUDA 13.4 上的运行和 Docker 镜像布局的更改。

**「影响」** 该版本使开发者能够直接加载社区 GGUF 和 ComfyUI FP8 文件用于图像和视频模型推理，并支持 NVFP4 量化在密集模型上的使用，Qwen3.6-27B 解码速度提升 1.8 倍。

**标签**: `#SGLang`, `#LLM serving`, `#AI infrastructure`, `#open source release`, `#model support`

---

<a id="item-tech-news-11"></a>
### [macOS Golden Gate 27.3.1 安全更新](https://support.apple.com/en-us/150285) ⭐️ 6.0/10

Apple 于 2026 年 12 月 21 日发布了 macOS Golden Gate 27.3.1 安全更新。该更新针对 BoringSSL 漏洞和其他组件中的问题进行修复。macOS Golden Gate 27.3.1 是针对 macOS 的例行安全更新，已在 macOS 14 中修复了 BoringSSL 相关问题。更新在假期期间推出，旨在提升系统安全性。

hackernews · screenact-app · 12月21日 20:56 · [社区讨论](https://news.ycombinator.com/item?id=50997263)

**「macOS Golden Gate 27.3.1 安全更新」** Apple 定期为 macOS Golden Gate 系列发布安全更新，macOS 27.3.1 是该系列的最新版本。此次更新针对组件漏洞提供了修复。此类更新旨在保护用户免受已知安全风险，具体信息可参考 Apple 官方安全内容文档。

**「用户影响」** macOS 用户将获得 BoringSSL 漏洞的修复，有助于保护系统免受潜在安全威胁。

**「社区讨论」** 社区成员对更新在假期期间推出提出质疑，认为 BoringSSL 漏洞已在 macOS 14 中修复，且更新仅推迟一周。部分用户提到未修复的特定问题，并希望更新包含 OpenSSH 10.6。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://support.apple.com/en-us/150143">About the security content of macOS Golden Gate 27.3 - Apple ...</a></li>
<li><a href="https://support.apple.com/en-us/127257">What&#x27;s new in the updates for macOS 27 Golden Gate - Apple ...</a></li>

</ul>
</details>

**标签**: `#macOS`, `#security update`, `#BoringSSL`, `#Apple`, `#open source`

---

<a id="item-tech-news-12"></a>
### [Servo 引擎进展：提升 Web 平台](https://blogs.igalia.com/mrego/working-on-servo-and-improving-the-web-platform-for-everyone/) ⭐️ 6.0/10

Igalia 工程师在博客文章中分享了 Servo 浏览器引擎的最新工作进展。Servo 是一个基于 Rust 的开源浏览器引擎，该项目专注于提升 Web 平台的标准合规性和嵌入能力。这些改进将惠及全球 Web 开发者，推动浏览器多样性和互操作性。

hackernews · robin\_reala · 12月21日 09:47 · [社区讨论](https://news.ycombinator.com/item?id=50988234)

**「Servo 引擎概述」** Servo 是一个使用 Rust 编程语言编写的开源浏览器渲染引擎，由 Mozilla 最初开发并由 Igalia 维护。该引擎利用 Rust 的内存安全性和并发特性，支持 WebGL 和 WebGPU，并提供嵌入式 WebView API 以便其他应用集成网络内容。

**「潜在影响」** 改进后的嵌入能力使开发者能够将 Servo 集成到跨平台应用中，推动浏览器引擎的多样性。

**「社区反馈」** 评论中，一些用户对 Servo 团队的努力表示赞赏，认为他们正在纠正早期浏览器行为的不规范。其他用户分享了将 GPU 加速的 Servo 集成到 Flutter 应用的经验，并鼓励初学者通过编写 WPT 测试来贡献。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Servo_%28software%29">Servo (software) - Wikipedia</a></li>
<li><a href="https://servo.org/">Servo aims to empower developers with a lightweight...</a></li>

</ul>
</details>

**标签**: `#Servo`, `#Rust`, `#Web Standards`, `#Browser Engines`, `#Open Source`

---

<a id="item-tech-news-13"></a>
### [Datasette Files 插件发布](https://simonwillison.net/2026/Dec/21/datasette-files/) ⭐️ 6.0/10

datasette-files 插件已发布，为 Datasette 添加了文件存储和管理功能。该插件支持将文件内容存储在 BLOB 表、文件系统或通过 datasette-files-s3 插件支持的 S3 对象存储中。文件可以附加到现有数据库行，或者从上传的批处理中自动生成表格。可以在 Datasette Lite 中预览此功能。

rss · Simon Willison · 12月21日 20:27

**「Datasette Files 插件背景」** Datasette 是一个用于探索和查询数据库的开源工具。datasette-files 插件为 Datasette 添加了文件存储和管理功能，文件内容可以存储在 BLOB 表、文件系统或对象存储中使用 datasette-files-s3 等插件。2026 年 3 月 30 日发布的 datasette-files 0.1a3 版本添加了与其它插件的集成支持，包括 owners\_can\_edit 和 owners\_can\_delete 配置选项。

**「文件存储集成到 Datasette」** 通过 datasette-files 插件，Datasette 用户可以将文件内容存储在 BLOB 表、文件系统或对象存储中，并将文件附加到现有行。这使得上传文件批次并自动创建行变得简单。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://simonwillison.net/2026/Mar/30/datasette-files/">Release: datasette-files 0.1a3 - simonwillison.net</a></li>
<li><a href="https://simonwillison.net/">Simon Willison ’s Weblog</a></li>

</ul>
</details>

**标签**: `#datasette`, `#files`, `#plugin`, `#open-source`, `#storage`

---

<a id="item-tech-news-14"></a>
### [OpenAI 推出 ChatGPT 年度回顾功能“Your Year with ChatGPT”](https://x.com/NullNekoAI/status/2134866142611296533) ⭐️ 6.0/10

OpenAI 正在推出 ChatGPT 年度回顾功能“Your Year with ChatGPT”。开启“记忆”和“聊天记录”后，用户可直接在对话中输入“Your Year with ChatGPT”生成回顾，无需等待首页横幅。回顾内容包括聊天最多的日期、定制像素画，以及根据实际使用情况颁发的年度奖项。

telegram · zaihuapd · 12月21日 10:01

**「年终回顾功能的先决概念」** 年终回顾功能已成为数字平台用户体验的重要组成部分，例如 Spotify Wrapped 通过个性化总结用户活动数据来增强参与度。这一概念为 ChatGPT 用户提供了年度交互回顾的参考。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://symby.com/coverage/51570212">&quot; ChatGPT &#x27;s attempt at Spotify Wrapped is more embarrassing than...&amp;quo...</a></li>
<li><a href="https://www.hindustantimes.com/technology/openai-launches-your-year-with-chatgpt-feature-in-these-countries-101766460361905.html">OpenAI launches ‘ Your Year with ChatGPT ’ feature in these countries</a></li>
<li><a href="https://www.gadgetbridge.com/chatgpt-rolls-out-yearly-recap-heres-how-you-can-view-yours/">ChatGPT rolls out yearly recap: Here’s how you can view yours</a></li>

</ul>
</details>

**标签**: `#ChatGPT`, `#OpenAI`, `#AI features`, `#personalization`, `#user experience`

---

<a id="item-tech-news-15"></a>
### [macintog 发布 Rattle 语言审计报告，称其妨碍 ML 负载](https://x.com/macintogdev/status/2134722652149358923) ⭐️ 6.0/10

开发者 macintog 在 X 上发布 Rattle 语言的源码审计报告，称 Anthropic 新开源的 Rattle 语言会系统性妨碍机器学习负载。其编译器、运行时和系统调用模型存在设计限制，包括不支持 f16、bf16、fp8 等浮点类型，导出 Python .so 时丢失内存安全保护，禁用 mmap 和 O\_DIRECT，并因堆内大页标志冲突在约 64 GB 时引发 OOM。报告称这些是故意设计的限制。

telegram · zaihuapd · 12月21日 15:04

**「Rattle 语言概述」** Anthropic 最近开源了 Rattle，这是一种 Rust 风格的依赖类型编程语言，其核心目标是实现通用程序从源代码到目标处理器可执行文件的端到端验证。开发者 macintog 基于该语言源码发布的审计报告分析了其编译器、运行时和系统调用模型的设计选择。

**「Rattle 语言对机器学习负载的潜在影响」** 开发者 macintog 发布的审计报告指出，Anthropic 的 Rattle 语言通过编译器、运行时和系统调用模型可能系统性地妨碍机器学习负载的执行。这些限制包括不支持 f16、bf16 和 fp8 浮点类型，在导出 Python .so 文件时丢失内存安全证明，以及禁用 mmap 和 O\_DIRECT 等系统调用，在堆内大页冲突时可能引发 OOM 错误。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/macintog/rattle-ml-audit/tree/main">GitHub - macintog/rattle-ml-audit: Adversarial audit of ...</a></li>
<li><a href="https://x.com/macintogdev/status/2134722652149358923">macintog on X: &quot;Anthropic designed Rattle to prevent ML ...</a></li>
<li><a href="https://github.com/anthropics/rattle">GitHub - anthropics/rattle</a></li>
<li><a href="https://macintog.github.io/rattle-ml-audit/">Anthropic&#x27;s Rattle Language Architecture Systematically Bricks...</a></li>

</ul>
</details>

**标签**: `#Rattle language`, `#Anthropic`, `#machine learning systems`, `#language design`, `#compiler audit`

---

<a id="item-tech-news-16"></a>
### [Google Antigravity 移动版正式上线](https://antigravity.google/blog/antigravity-mobile/) ⭐️ 5.0/10

Google Antigravity 已在 Android 和 iOS 上架，用户可随时管理智能体并接收推送通知。此前操作需通过网页版 Remote 页面进行。
手机界面针对小屏设备优化，支持查看代码改动并批准或拒绝命令。
免费用户可在云端创建远程项目。

hackernews · xnx · 12月21日 17:48 · [社区讨论](https://news.ycombinator.com/item?id=50994007)

**「Antigravity 移动版发布背景」** Google Antigravity 是一个 AI 代理平台，允许用户构建、验证和运行基于 Gemini 的 AI 代理。上周末 Google 已向所有用户开放 Remote Agents，现在推出手机版客户端，优化了小屏界面，支持查看代码改动并批准或拒绝命令。该客户端取代了 antigravity.google.com/remote 页面，并提供推送通知。

**「社区反馈」** 用户反馈移动版解决了之前需网页操作的痛点，但存在区域限制和功能不完善的情况。部分用户担忧远程开发模式可能带来安全风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://antigravity.google/docs/mobile/overview/">Antigravity Mobile overview | Google Antigravity Docs</a></li>
<li><a href="https://antigravity.google/">Google Antigravity — AI Agent Platform for Coding &amp; Work</a></li>
<li><a href="https://9to5google.com/2026/12/21/google-antigravity-android-iphone/">Google releases Antigravity app on Android and iPhone</a></li>

</ul>
</details>

**标签**: `#Google Antigravity`, `#mobile app`, `#AI agents`, `#Android iOS`, `#Hacker News`

---

<a id="item-tech-news-17"></a>
### [DeepSeek 定价冲击 Anthropic 政府监管](https://mutable.cc/blog/deepseek-is-crushing-anthropic/) ⭐️ 5.0/10

DeepSeek 的 API 定价显著低于 Anthropic 的 Claude 模型，这可能迫使 Anthropic 调整商业策略并影响政府监管。社区成员指出，本地 Qwen4 模型在单张 3060 显卡上已足够满足大多数家用应用需求。DeepSeek 的缓存读价格极低，进一步降低了 coding 等任务的成本，使其在价格-性能比上具有明显优势。

hackernews · 0xbadcafebee · 12月22日 02:18 · [社区讨论](https://news.ycombinator.com/item?id=51000839)

**「DeepSeek API 定价对 Anthropic 的竞争压力」** DeepSeek V4-Flash 和 V4-Pro 模型的 API 定价通常比 OpenAI 和 Anthropic 的同类产品低 10-30 倍。这种激进的定价策略正在对 Anthropic 的业务模式构成重大压力。

**「社区讨论」** 社区成员分享了使用本地 Qwen4 模型的经验，认为其在消费硬件上性能良好，适合大多数家用应用。另有用户指出，价格每任务而非原始 token 价格才是关键，DeepSeek 的低价特性使其在特定场景下更具竞争力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://deepseek.ai/pricing">DeepSeek API Pricing 2026: V4-Flash &amp; V4-Pro Per-Token Costs</a></li>
<li><a href="https://content.fans/news/deepseek-v4-price-cuts-pressure-openai-anthropic-api-costs-in-2026">DeepSeek V4 Price Cuts Pressure OpenAI, Anthropic API Costs in...</a></li>

</ul>
</details>

**标签**: `#AI pricing`, `#LLM competition`, `#open models`, `#Anthropic`, `#DeepSeek`

---

<a id="item-tech-news-18"></a>
### [Kimi K3.2 Flash 发布](https://www.kimi.ai/blog/kimi-k3-2-flash) ⭐️ 5.0/10

月之暗面于 12 月 22 日发布了 Kimi K3.2 Flash 模型。该模型支持 100 万 token 上下文长度并可处理图片和视频输入。当天起陆续上线 Kimi 全系产品。API 和模型权重将在未来几周内开放，每百万 token 输入 2 元、输出 8 元，缓存命中 0.04 元。该模型适合高频任务，但在难题上仍不及 K3.1 Pro。

hackernews · tocariimaa · 12月22日 02:10 · [社区讨论](https://news.ycombinator.com/item?id=51000756)

**「背景」** Kimi 系列模型由月之暗面开发，Flash 版本旨在针对高频任务优化。K3.1 Pro 模型在复杂难题上表现更强，这使得 K3.2 Flash 成为特定使用场景的补充选项。

**「影响」** 开发者将能够通过开放权重在本地部署该模型，降低长期使用成本。当前定价适用于高频任务场景。

**「社区讨论」** 社区用户对 K3.2 Flash 的竞争力提出质疑，有人认为其定价高于 DeepSeek 替代方案且性能提升有限，除非适合本地运行。

**标签**: `#AI Models`, `#Kimi`, `#Open Source`, `#Model Release`, `#Local Deployment`

---

<a id="item-tech-news-19"></a>
### [DeepSeek 首次向网页和 App 普通用户收费](https://mp.weixin.qq.com/s/NGSsqwZoQQSNb6f21ZVYuQ) ⭐️ 5.0/10

DeepSeek 即将向网页和 App 普通用户推出按量计费的付费功能，而非包月订阅。这是该公司首次向网页和 App 端普通用户收费，此前主要通过 API 向开发者收费。网页和 App 端默认提供免费额度，使用完后用户可自行开启付费功能，收费标准参考 DeepSeek API 价格。付费用户还将获得其他权益。

telegram · zaihuapd · 12月21日 12:05

**「DeepSeek API 按 token 计费」** DeepSeek 的 API 采用按 token 计费的定价模式，费用根据模型使用的输入和输出 token 总量计算。网页和 App 端此前对普通用户完全免费，用户用完免费额度后可自行开启付费功能，收费标准参考 API 定价。

**「网页和 App 普通用户的收费影响」** DeepSeek 将首次向网页和 App 普通用户按量计费，用户用完免费额度后可自行开启付费功能，收费标准参考 API 价格并获得其他权益。这将改变普通用户访问 DeepSeek AI 服务的计费方式，并为公司提供新的直接面向消费者的收入渠道。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://api-docs.deepseek.com/quick_start/pricing/">Models &amp; Pricing | DeepSeek API Docs</a></li>
<li><a href="https://www.layer3labs.io/guides/deepseek-pricing">DeepSeek Pricing (2026): Free Chat &amp; $0.30/1M API Rates</a></li>
<li><a href="https://www.cnbc.com/2026/07/07/chinese-ai-models-costs-us-openai-anthropic.html">Chinese AI models gain ground with U.S. companies as ... - CNBC</a></li>

</ul>
</details>

**标签**: `#DeepSeek`, `#AI pricing model`, `#consumer monetization`, `#business strategy`, `#tech industry`

---

<a id="item-tech-news-20"></a>
### [印度占星应用下载量首次超约会应用](https://www.freepressjournal.in/tech/astrology-apps-overtake-dating-apps-in-india-for-first-time-as-ai-fuels-growth) ⭐️ 5.0/10

Sensor Tower 数据显示，今年 1 至 11 月，印度占星应用下载量超过 1.9 亿次，同比增长逾 100%，首次超过下载量下降 15%至 1.71 亿次的约会应用。增长主要来自两款 AI 新应用：Astro99 和 Reva，二者贡献了第三季度该品类一半以上的下载增量。但变现仍是短板，约会应用净内购收入约 4000 万美元，占星应用仅 54.4 万美元。

telegram · zaihuapd · 12月21日 13:00

**「AI 占星应用的增长背景」** 人工智能技术的应用为占星应用在印度市场带来了新的增长机会。Sensor Tower 数据显示，Astro99 去年转向 AI 后成为印度占星类月活跃用户第四名应用，而 Reva 作为 Mohalla Tech 推出的 AI 占星应用排名第九。这两款应用共同贡献了第三季度该品类下载增量的超半数。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://techcrunch.com/2026/12/20/in-india-astrology-apps-have-overtaken-dating-apps-with-a-boost-from-ai/">In India, astrology apps have overtaken dating apps, with a ...</a></li>
<li><a href="https://www.martechai.com/ai-news/indias-astrology-apps-record-190-million-downloads-as-ai-drives-growth-sensor-tower-4257.html">India’s Astrology Apps Record 190 Million Downloads as AI ...</a></li>
<li><a href="https://gadgetsnow.indiatimes.com/tech-news/india-astrology-apps-overtake-dating-apps-with-ai-boost/articleshow/136920893.cms">India Astrology Apps Overtake Dating Apps With AI Boost</a></li>

</ul>
</details>

**标签**: `#AI Applications`, `#Mobile App Market`, `#India Tech Trends`, `#App Analytics`, `#Market Growth`

---

<a id="item-tech-news-21"></a>
### [Meta 诉讼称用 2000 台 AWS 服务器上传 82TiB 盗版书籍](https://www.tomshardware.com/tech-industry/artificial-intelligence/meta-allegedly-seeded-82-tib-of-pirated-books-via-annas-archive-in-largest-known-piracy-operation-lawsuit-claims-2-000-aws-servers-ran-torrents-for-21-months) ⭐️ 5.0/10

出版商和作者起诉 Meta，称其在 2022 年 10 月至 2024 年 6 月期间，使用约 2000 台 AWS 服务器通过 BitTorrent 为 Anna&\#x27;s Archive 做种并上传约 82TiB 盗版书籍数据。原告专家估计 Meta 下载了约 333TiB 数据并上传了 82TiB。诉状指出 Meta 将下载客户端配置为同时上传，而 OpenAI 下载时未上传。Meta 此前表示，若不做种，使用盗版材料训练并不违法。

telegram · zaihuapd · 12月21日 13:44

**「影子图书馆 Anna&\#x27;s Archive 与 BitTorrent 做种」** 使用盗版数据进行 AI 训练的合法性争议源于版权法与技术实践的冲突。Anna&\#x27;s Archive 等影子图书馆通过 BitTorrent 协议分发其海量书籍资源，原告指控 Meta 利用 AWS 服务器为该图书馆做种，参与了大规模数据分发行为。

**「Meta 面临版权侵权诉讼」** Meta 因指控其使用约 2000 台 AWS 服务器通过 BitTorrent 为 Anna&\#x27;s Archive 做种上传 82TiB 盗版书籍数据而被起诉。这可能导致 Meta 承担版权侵权责任，并影响 AI 公司使用盗版数据的合法性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tomshardware.com/tech-industry/artificial-intelligence/meta-allegedly-seeded-82-tib-of-pirated-books-via-annas-archive-in-largest-known-piracy-operation-lawsuit-claims-2-000-aws-servers-ran-torrents-for-21-months">Meta allegedly seeded 82 TB of pirated books via Anna&#x27;s ...</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/artificial-intelligence/meta-allegedly-seeded-82-tib-of-pirated-books-via-annas-archive-in-largest-known-piracy-operation-lawsuit-claims-2-000-aws-servers-ran-torrents-for-21-months">Meta allegedly seeded 82 TB of pirated books via Anna &#x27; s Archive in...</a></li>
<li><a href="https://torrentfreak.com/meta-torrented-over-81-tb-of-data-through-annas-archive-despite-few-seeders-250206/">&#x27; Meta Torrented over 81 TB of Data Through Anna &#x27; s Archive , Despite...</a></li>
<li><a href="https://arstechnica.com/tech-policy/2025/02/meta-torrented-over-81-7tb-of-pirated-books-to-train-ai-authors-say/">“Torrenting from a corporate laptop doesn’t feel right ”: Meta emails...</a></li>

</ul>
</details>

**标签**: `#Meta`, `#Anna&\#x27;s Archive`, `#pirated data`, `#BitTorrent`, `#AI training data`

---

<a id="item-tech-news-22"></a>
### [Meta 推出 Muse Network，支持 AI 代理协作](https://muse.ai/blog/how-we-built-muse-network) ⭐️ 5.0/10

Meta 于 12 月 21 日推出 Muse Network，让用户的 AI 智能体 Muse 可直接与亲友、同事的 Muse 协作处理日程安排、修改行程和跟进事项，无需来回沟通。消息通过加密通道直连，不经过中央服务器。读消息的智能体无权发送消息，回复必须经过独立审查；任何一方均可随时断开连接。用户可实时查看对话，超出授权的信息默认先征求同意，共享空间已推出，用户可邀请他人协作。Muse 应用的侧边栏为入口，WhatsApp 也将支持。

telegram · zaihuapd · 12月22日 04:58

**「背景」** AI 代理协作通常依赖安全通信渠道。Muse Network 采用加密 P2P 技术，允许智能体在无需中央服务器的情况下直接通信。这为代理间的任务协作提供了去中心化解决方案。

**「影响」** 用户可以通过 Muse Network 让 AI 智能体直接处理日程安排等任务，减少来回沟通的开销。Muse 应用侧边栏入口和 WhatsApp 支持将提升跨平台使用便利性。

**标签**: `#AI Agents`, `#Meta AI`, `#Agent Collaboration`, `#Secure P2P`, `#Muse Network`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [2026 博客年度回顾](https://seangoedecke.com/2026-wrapup/) ⭐️ 4.0/10

rss · Sean Goedecke · 12月22日 00:00

**「背景」** 2026 年，这篇博客继续蓬勃发展，发布了 121 篇帖子，其中 47 篇在 Hacker News 等平台上获得关注。流量较去年增长约 30%，达到 150 万独特访客，尽管高峰仍由 Hacker News 主导。

**「方案」** 作者进行了多项结构更新：受读者建议，将脚注移至宽屏侧边栏；从 Gatsby 迁移到更轻量级的 Eleventy 平台，迁移仅用 Gemini Neon 约一小时；添加客户端分析工具 Umami；为帖子添加 Hacker News 等评论图标；推出每周总结邮件订阅；创建 Patreon 支持；并设置新帖自动发布到 Twitter 和 LinkedIn。这些变化提升了流量和读者互动。内容方面，重点讨论 AI 主题，包括“LLMs 奖励专业知识”、“AI 驱动软件项目繁荣”等，以及反 AI 运动的政治分析，如“血染数据中心”和“左翼 AI 支持论”。此外，作者强调软件工程的核心原则，如情感管理、简单性等。旧帖如“一切关于良好系统设计的知识”仍保持高流量，证明了博客内容的持久价值。

**「启示」** 总体而言，2026 年博客在 AI 浪潮中保持稳定，读者反馈证实了直接沟通的重要性。作者预计将继续探索这些主题，软件工程的本质挑战仍将主导其写作方向。

**标签**: `#year in review`, `#AI`, `#software engineering`, `#blogging`, `#personal reflection`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [风险价格：2027 年保险业展望，应对飓风、战争与厄尔尼诺](https://www.cnbc.com/2026/12/22/insurers-outlook-hurricanes-war-el-nino.html) ⭐️ 5.0/10

2026 年全球保险自然灾害损失降至 900 亿美元，低于 2025 年的 1120 亿美元，低于 1000 亿美元七年首次。2027 年展望中，亚洲保险费率下降 1-10%，战争风险保费上升，但竞争保持商业保险条款有利。

rss · CNBC Finance · 12月22日 05:53

**「背景」** 2026 年受北大西洋飓风季平静、自然灾害损失减少和地缘政治紧张影响，保险市场呈现温和局面。

**标签**: `#insurance market`, `#catastrophe losses`, `#war-risk premiums`, `#Asia insurance rates`, `#2027 outlook`

---

<a id="item-finance-news-2"></a>
### [圣诞树销售指标显示消费者谨慎支出](https://www.cnbc.com/2026/12/21/christmas-tree-sales-holiday-spending-2026.html) ⭐️ 5.0/10

圣诞树销售调查显示 2026 年假日消费者支出谨慎。沃尔夫研究公司调查发现，73%的经销商预计销售额持平或低于去年，55%表示需求更差，交通量同比下降 1.8%。

rss · CNBC Finance · 12月21日 21:47

**「圣诞树销售的早期指标」** 圣诞树销售长期以来一直是华尔街分析师衡量消费者健康状况的早期指标。

**「对假期零售的影响」** 圣诞树销售调查显示的谨慎消费者支出将影响零售商和整体假期零售行业，因为消费者计划减少装饰品购买并优先考虑礼物。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.newsnationnow.com/business/your-money/lower-christmas-tree-sales-point-to-consumer-spending-hit-survey/">Lower Christmas tree sales point to consumer spending hit ...</a></li>
<li><a href="https://tradersunion.com/news/economic-data/show/4812140-christmas-tree-sales-rebound/">U.S. Christmas tree sales rebound after a cautious start</a></li>
<li><a href="https://www.ft.com/content/82c9d0bc-6228-476e-8b49-bc1cb583102d?syn-25a6b1a6=1">Walmart tumbles 8% on cautious holiday outlook for consumer...</a></li>
<li><a href="https://www.cnbc.com/2022/12/07/consumers-caution-around-holiday-spending-is-the-highest-since-2013-cnbc-survey-shows.html">Consumers’ caution around holiday spending is the highest since...</a></li>
<li><a href="https://www.washingtontimes.com/news/2025/oct/13/uncertainty-economy-tariffs-forces-many-retailers-cautious-holiday/">Uncertainty over the economy and tariffs forces many retailers to be...</a></li>

</ul>
</details>

**标签**: `#christmas tree indicator`, `#consumer spending`, `#holiday spending`, `#retail sales`, `#economic trends`

---

<a id="item-finance-news-3"></a>
### [小型企业利用预测市场对冲风险](https://www.cnbc.com/2026/12/17/prediction-market-small-business-hedges-risk-loss.html) ⭐️ 5.0/10

小型企业正通过预测市场如 Kalshi 对冲天气和销售风险，作为保险替代。Kalshi 称此前六周有超过 500 家企业主确认使用其平台。

rss · CNBC Finance · 12月22日 01:08

**「背景」** 预测市场为小型企业提供另一种对冲工具，低于传统保险和衍生品的门槛。

**标签**: `#prediction markets`, `#small business hedging`, `#Kalshi`, `#weather risk management`, `#fintech for SMBs`

---

<a id="item-finance-news-4"></a>
### [Uber 计划匹配政府特朗普账户出资](https://x.com/WhiteHouse/status/2135106377177784381) ⭐️ 5.0/10

Uber 宣布计划，为最活跃的司机和送餐员的符合条件子女，匹配政府向“特朗普账户”存入的 1000 美元，每名儿童提供高达 2000 美元的起步资金。Uber 正与财政部长商讨税收优惠。

telegram · zaihuapd · 12月22日 01:39

**「特朗普账户」** 特朗普账户是美国政府根据工作家庭税收减免法案创建的儿童储蓄工具，每年向符合条件的账户提供 1000 美元政府贡献，旨在为美国儿童提供真正的财务起步。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.irs.gov/faqs/trump-accounts-frequently-asked-questions">Trump Accounts - Frequently asked questions | Internal ...</a></li>
<li><a href="https://www.irs.gov/trumpaccounts">Trump Accounts - Internal Revenue Service</a></li>

</ul>
</details>

**标签**: `#Uber`, `#gig economy`, `#tax benefits`, `#White House`, `#contractor incentives`

---
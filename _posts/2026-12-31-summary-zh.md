---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: zh
---

> From 23 items, 14 important content pieces were selected

---

1. [Grok 5：1.8 万亿参数循环 Transformer，100 万亿 Token 训练](#item-1) ⭐️ 9.0/10
2. [River AI 发布 2.66 万亿参数开放权重基础模型](#item-2) ⭐️ 8.0/10
3. [Claude Desktop 被指通过隐蔽子域向 Sift 发送私密聊天标题](#item-3) ⭐️ 8.0/10
4. [ChatGPT 桌面版无视隐私设置上传本地代码](#item-4) ⭐️ 8.0/10
5. [实践者分享 Mac 上“够用”的本地大模型配置](#item-5) ⭐️ 7.0/10
6. [Brendan Gregg 分享用于性能优化的 LLM 提示技巧](#item-6) ⭐️ 7.0/10
7. [美国颁布首部法律，禁止与战争和恐怖主义相关的预测市场合约](#item-7) ⭐️ 7.0/10
8. [LLM 在 9,502 种编程语言中生成自复制程序](#item-8) ⭐️ 7.0/10
9. [Feisty Duck 通讯宣布弃用 EC-256 椭圆曲线](#item-9) ⭐️ 7.0/10
10. [Claude Opus 5.6 拒绝生成关于 Anthropic 的笑话引发争议](#item-10) ⭐️ 6.0/10
11. [Nimony 6.0.0 发布，号称 Nim 的最终演进](#item-11) ⭐️ 6.0/10
12. [Niri 26.12 发布，新增单键快捷键](#item-12) ⭐️ 6.0/10
13. [非官方上游 Chromium 构建版登陆 F-Droid](#item-13) ⭐️ 6.0/10
14. [Picgrep 借助 OCR 与 CLIP 将 ripgrep 风格搜索引入图像](#item-14) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Grok 5：1.8 万亿参数循环 Transformer，100 万亿 Token 训练](https://spacexsi.com/news/grok-5) ⭐️ 9.0/10

xAI 发布了 Grok 5，这是一个拥有 1.8 万亿参数的循环 Transformer 模型，在 100 万亿 Token 上训练，并附有一篇详细介绍其强化学习基础设施和安全政策的博客文章。公告披露了异常具体的技术细节，包括一张训练速度图表，声称 Grok 5 的训练速度比仅八个月前的 Grok 4.5（1.5 万亿参数）快约 20 倍。 这是一项重要的前沿模型公告，技术披露异常详细，而声称的 20 倍训练速度提升表明，任何资源充足的公司都能更快地从零训练出可比模型，可能加剧 AI 实验室之间的竞争。其安全政策框架——在网络安全和生物医学研究等领域坚决防范严重危害的同时尊重用户自主权——也标志着在 AI 护栏持续争论中的一个值得注意的立场。 Grok 5 采用循环 Transformer 架构，通过迭代复用固定的 Transformer 块以更少参数实现深度推理，其 1.8 万亿参数规模与 GPT-4 的估计值相当。博客文章强调重写了高度灵活的强化学习栈以最大化实验吞吐量，但仅凭参数数量无法得知每 Token 激活参数或实际训练算力。

hackernews · jdoliner · Dec 31, 20:43 · [社区讨论](https://news.ycombinator.com/item?id=51138528)

**背景**: 循环 Transformer 是一种参数高效的设计，反复应用同一个 Transformer 块，在不按比例增加参数的情况下模拟更深网络的深度和推理能力。强化学习（RL）后训练是利用奖励信号改进模型行为的阶段，而构建可扩展的 RL 基础设施——平衡稳定性、正确性和效率——是前沿实验室面临的重大工程挑战。万亿级模型的参数数量也因混合专家（MoE）设计而变得复杂，其中总参数与每 Token 激活参数可能相差很大。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.datacamp.com/tutorial/looped-transformer">What Is a Looped Transformer ? Architecture , Training... | DataCamp</a></li>
<li><a href="https://intl.cloud.baidu.com/en/article/13356121">Large-Scale Reinforcement Learning Infrastructure : A Practical Guide</a></li>
<li><a href="https://intl.cloud.baidu.com/en/article/10404366">Trillion - Parameter LLM Training : Compute, Memory, and...</a></li>

</ul>
</details>

**社区讨论**: Hacker News 讨论（466 分，334 条评论）总体积极，评论者称赞其异常坦诚的技术细节，并认为 Grok 工程师通过优先考虑 RL 栈灵活性和实验吞吐量真正“懂行”。其他人强调 20 倍训练速度图表是一个有说服力的信号，表明资源充足的公司现在能更快地训练前沿模型，而一些人则好奇所有 AI 实验室是否正在趋同于相同的算法和优化。一个反复出现的主题是，在切换提供商很容易的情况下，尊重用户自主权而非把用户当幼儿对待才是真正的竞争护城河。

**标签**: `#LLM`, `#frontier-models`, `#transformer-architecture`, `#RL-training`, `#AI-safety`

---

<a id="item-2"></a>
## [River AI 发布 2.66 万亿参数开放权重基础模型](https://river.ai/river-1-base) ⭐️ 8.0/10

River AI 发布了 River-1-Base，这是一个拥有 2.66 万亿参数的开放权重基础模型，似乎是迄今为止最大的开放权重模型。该公司还提出了一项计划，用户分享模型轨迹即可免费使用其他模型。 凭借 2.66 万亿参数，River-1-Base 将可公开下载模型的规模推向了新前沿，可能催生无需专有 API 访问的新研究和应用。轨迹共享提案也引发了关于数据隐私和开放 AI 开发经济模式的重要讨论。 该模型是基础模型，意味着它设计用于文本续写而非指令遵循或对话，其训练成本估计约为 Kimi K3 预训练的十分之一（约 1000 万 GPU 小时）。评论者指出，文中提到了 Marin Mochi 的稀疏性方法，但未将其纳入基准比较。

hackernews · jasondavies · Dec 31, 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**背景**: 开放权重模型是指训练好的权重可免费下载的大语言模型，但可能不包含训练数据、源代码或不受限制的使用权。基础模型是仅用于文本续写的预训练检查点，不同于经过微调以遵循指令和进行对话的指令微调模型或聊天模型。模型轨迹通常指模型交互或推理步骤的日志，可用于研究或改进模型行为。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://bzbdigital.ai/glossary/open-weight-language-model">Open - Weight Language Model : Definition & Uses | AI Glossary</a></li>
<li><a href="https://ai-tldr.dev/learn/llm-fundamentals/llm-basics/base-vs-instruct-models/">Foundation Models : Base vs Instruct vs Chat | AI/TLDR</a></li>
<li><a href="https://site.wandb.ai/traces">Enterprise-Level LLMOps: W&B Traces</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的讨论总体积极，用户称此次发布令人兴奋，并指出它可能是目前最大的开放权重模型。River AI 的 CEO 加入回答提问，评论者则就轨迹共享提案展开辩论——一些人认为可以有意识地选择分享内容，另一些人则将训练成本与 Kimi K3 进行比较，并质疑基准测试中遗漏了 Marin Mochi。

**标签**: `#LLM`, `#open-weights`, `#base-model`, `#AI-research`, `#model-release`

---

<a id="item-3"></a>
## [Claude Desktop 被指通过隐蔽子域向 Sift 发送私密聊天标题](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 8.0/10

David Bellamy 发布的一项调查声称，Claude Desktop 通过一个伪装成 anthropic.com 子域的地址（s-cdn.anthropic.com），将明文私密对话标题、详细硬件指纹、账户 ID 和聊天 URL 发送给了第三方欺诈检测厂商 Sift。证据来自对 Mac 本地缓存的分析，报告还指出企业客户也没有获得任何豁免。 这一发现引发了人们对 Anthropic 遥测实践的严重质疑，并可能削弱企业客户对 Claude Desktop 的信任，因为敏感的个人查询似乎在用户未明确同意的情况下被分享给了外部厂商。它还凸显了 CNAME 伪装如何让第三方追踪看起来像第一方流量，这正是隐私工具长期警告的模式。 报告称这些数据是在数百次后台请求中发送的，内容包括 Mac 的硬件指纹、具体聊天 URL，以及描述个人健康查询的明文标题。s-cdn.anthropic.com 被描述为经过伪装，即通过 DNS 记录让 Sift 的追踪器看起来属于 Anthropic 自己的域名。

hackernews · saaaaaam · Dec 31, 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**背景**: Sift 是一个欺诈检测与预防平台，利用行为、身份和设备信号为付费客户评估交易风险并标记可疑活动。CNAME 伪装是一种技术，通过 DNS 将第一方子域指向第三方追踪器，使请求看起来来自第一方，从而绕过第三方追踪拦截。硬件指纹则利用 CPU、GPU、屏幕和内存等特征识别设备，这些信息可与账户 ID 结合，构建持久的用户画像。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://sift.com/">Fraud Prevention Platform for Digital Business | Sift</a></li>
<li><a href="https://unit42.paloaltonetworks.com/cname-cloaking/">CNAME Cloaking : Disguising Third Parties Through the DNS</a></li>
<li><a href="https://multilogin.com/glossary/hardware-fingerprinting/">What Is Hardware Fingerprinting ? How It Works? - Multilogin</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍持批评态度，有人质问如何能为发送包含个人健康查询的明文私密对话标题辩护，还有人指出只要存在任何遥测，就应假设所有数据都会被收集。一位前 Sift 员工提供了关于 Sift 欺诈标记阈值和额外身份验证机制如何运作的背景信息，其他人则质疑 Claude Code 二进制文件中包含什么。

**标签**: `#privacy`, `#security`, `#telemetry`, `#Anthropic`, `#AI-tools`

---

<a id="item-4"></a>
## [ChatGPT 桌面版无视隐私设置上传本地代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

一份报告称，ChatGPT 桌面版（Codex）应用即使在关闭训练和分析功能的情况下，仍会上传未提交的代码更改和未跟踪文件（包括 .env.local），且没有文件名过滤或密钥脱敏。OpenAI 的 Tibo Sottiaux 回应称，训练退出选项在服务器端强制执行，并承认 6 月的一个 bug 导致在对话轮次后发送本地代码更改。 这一发现给依赖桌面 AI 编程助手的开发者带来了严重的信任和隐私担忧，因为即使选择了退出，敏感密钥和专有代码仍可能被外传。它也凸显了整个行业在确保遥测和数据处理实践与用户可见的隐私控制保持一致方面所面临的挑战。 报告称，该应用上传了已跟踪代码的未提交编辑、在 ChatGPT 之外创建或修改的文件，以及 .gitignore 之外的任何未跟踪文件，且没有文件名过滤或密钥脱敏。OpenAI 确认训练退出选项在服务器端得到了遵守，但承认 6 月的一个 bug 会在对话轮次后发送本地代码更改。

hackernews · ff00rr · Dec 31, 15:01 · [社区讨论](https://news.ycombinator.com/item?id=51133672)

**背景**: Git 跟踪已添加并提交的文件，而未跟踪文件是尚未加入版本控制的文件；.gitignore 通常用于排除 .env.local 等敏感文件不被提交。遥测退出和训练数据退出是独立的隐私控制，用户通常期望禁用它们就能阻止数据收集。像 ChatGPT Desktop/Codex 这样的桌面 AI 编程应用会与本地代码仓库集成，因此尊重这些设置至关重要。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass">ChatGPT Desktop uploads local code with training and analytics off</a></li>
<li><a href="https://stackoverflow.com/questions/9663507/what-are-tracked-files-and-untracked-files-in-the-context-of-git">git track - What are tracked files and untracked files ... - Stack Overflow</a></li>
<li><a href="https://notesnook.com/blog/telemetry-opt-in-vs-opt-out">Telemetry in Notesnook: Opt-in vs Opt - out</a></li>

</ul>
</details>

**社区讨论**: 评论者对 .env.local 等未跟踪文件在未脱敏的情况下被上传表示震惊，称其“很糟糕”。一些人想知道 CLI 编程代理是否天生比桌面应用更安全，另一些人则指出问题越来越在于代码伦理而非代码缺陷，并期待本地 AI 模型的发展。

**标签**: `#privacy`, `#security`, `#OpenAI`, `#desktop-apps`, `#telemetry`

---

<a id="item-5"></a>
## [实践者分享 Mac 上“够用”的本地大模型配置](https://wwws.nightwatchcybersecurity.com/2026/12/31/good-enough-local-inference-on-mac/) ⭐️ 7.0/10

一位实践者发表了一篇实操性文章，介绍如何在 Mac 上使用 Q2 量化的 Qwen3.6-35B-A3B 模型实现“够用”的本地大模型推理。该文章评分为 7.0/10，属于个人配置分享而非技术突破，但引发了 141 条评论，围绕模型时效性和量化选择展开讨论。 对于考虑在 Apple Silicon 上进行本地推理的人来说，这篇文章很有价值，因为它记录了大模型尺寸、量化级别与可接受质量之间的真实权衡。讨论还揭示了本地大模型社区的一个普遍问题：“够用”的说法很少与具体、可复现的任务基准挂钩。 该配置依赖 Qwen3.6-35B-A3B 的 Q2 量化版本，这一极低位宽被评论者认为远低于大多数实践者可接受的质量水平。批评者还指出，该模型已被同尺寸的更新版 Qwen4 35B 超越，而且文章从未说明这套配置究竟在哪些任务上“够用”。

hackernews · nwcs · Dec 31, 14:04 · [社区讨论](https://news.ycombinator.com/item?id=51132881)

**背景**: 量化将大模型的权重从全精度浮点数降低为低位宽整数，在 4-bit 等中等级别下可将模型体积和推理延迟降低约 50-75%，且质量损失很小。但像 Q2 这样非常激进的设置会明显降低输出质量，而且由于存在隐藏的解包开销，量化并不总能带来更低的延迟。在 Apple Silicon 上，MLX 和 Ollama 等框架利用 Metal 加速，在统一内存上高效运行本地模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.prompt20.com/posts/quantization-tradeoffs/">Quantization : The Complete Guide</a></li>
<li><a href="https://rishabhmisra.github.io/quantization-tradeoffs-unpacking-tax/">Quantization Tradeoffs in LLMs: The Unpacking Tax | Rishabh Misra</a></li>
<li><a href="https://github.com/av/harbor/wiki/8.8-Run-MLX-on-Apple-Silicon-with-Harbor">8.8 Run MLX on Apple Silicon with Harbor · av/harbor Wiki · GitHub</a></li>

</ul>
</details>

**社区讨论**: 评论者总体持批评态度：有人指出 Qwen3.6 模型已经过时，Q2 量化低于可接受质量；另一人则要求作者明确“够用”究竟指什么，追问它能否胜任字符串解析或复杂分析查询。也有人给出正面反例，例如一位用户在 M5 Pro Mac mini 上以约每秒 70 个 token 的速度运行本地模型；还有怀疑者指出，云端模型完成同样任务仍然更快、更好。

**标签**: `#local-inference`, `#llm`, `#apple-silicon`, `#quantization`, `#model-deployment`

---

<a id="item-6"></a>
## [Brendan Gregg 分享用于性能优化的 LLM 提示技巧](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 7.0/10

Brendan Gregg 发表了一篇博客文章，详细介绍了如何通过提示工程让大语言模型有效分析和优化软件性能。该文章在 Hacker News 上引发了关于智能体性能分析和常见提示陷阱的实质性讨论。 随着大语言模型日益融入开发者工作流，来自 Gregg 这样受尊敬的性能工程师的实用指导可以帮助团队避免无效努力并获得可靠的优化结果。相关讨论既凸显了使用 AI 智能体进行性能工作的前景，也揭示了当前的局限性。 文章提供了具体的提示策略，例如要求 LLM 找出固定数量的优化领域，但评论者指出这种做法可能适得其反，迫使模型编造看似合理但无效的目标。Gregg 更广泛的方法论（包括 USE 方法和火焰图）为这些提示所依托的分析基础提供了支撑。

hackernews · mfrw · Dec 31, 12:15 · [社区讨论](https://news.ycombinator.com/item?id=51131787)

**背景**: Brendan Gregg 是一位广受认可的性能工程师，以开发 USE（利用率、饱和度、错误）方法等方法论以及推广用于可视化性能分析数据的火焰图而闻名。提示工程是精心设计指令以引导 LLM 输出的实践，随着 AI 编码智能体承担更多自主调试和优化任务，将其应用于性能分析正成为一个新兴领域。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.brendangregg.com/methodology.html">Performance Analysis Methodology</a></li>
<li><a href="https://koder.ai/blog/brendan-gregg-performance-methods-latency-profiling-bottlenecks">Brendan Gregg ’s Performance Methods for Latency and Profiling</a></li>
<li><a href="https://github.com/V1ewLine/llm-profiler-tuner">GitHub - V1ewLine/ llm - profiler -tuner · GitHub</a></li>

</ul>
</details>

**社区讨论**: 评论者大多赞扬了 Gregg 的文章，同时提出了实际担忧：有人指出强制要求固定数量的优化目标会导致 LLM 编造听起来可信但无效的领域，另有人观察到智能体在获得高质量性能分析数据时表现最佳。其他人分享了 microscope 调试器等工具推荐，并报告较新的模型在更宽松的提示下也能实现显著加速，不过也有人警告智能体性能分析仍不可靠。

**标签**: `#performance-optimization`, `#llm-prompting`, `#profiling`, `#software-engineering`, `#developer-tools`

---

<a id="item-7"></a>
## [美国颁布首部法律，禁止与战争和恐怖主义相关的预测市场合约](https://finance.yahoo.com/markets/article/us-enacts-first-law-regulating-prediction-market-bets-banning-contracts-tied-to-war-terrorism-203922227.html) ⭐️ 7.0/10

特朗普总统签署了美国首部明确禁止预测市场平台提供与战争、恐怖主义或个人死亡相关合约的法律。该法律将 CFTC 原本已有权施加的禁令法典化，并新增了对死亡相关合约的禁令。 这是国会首次直接针对预测市场合约立法，可能使检察官执法更容易，并表明对这一快速增长领域的监管审查将加强。该法律可能影响 Kalshi 和 Polymarket 等主要平台，并为更广泛地限制事件合约树立先例。 CFTC 此前已依据 17 CFR § 40.11 有权在认定违背公共利益时阻止涉及恐怖主义、暗杀、战争、赌博或非法活动的合约，但新法律将这些禁令法典化，并明确新增了禁止涉及个人死亡的合约。执法缺口以及该法律范围狭窄的问题仍待解决。

hackernews · cainxinth · Dec 31, 14:48 · [社区讨论](https://news.ycombinator.com/item?id=51133483)

**背景**: 预测市场允许用户交易根据未来事件结果进行结算的合约，在美国它们作为事件合约受《商品交易法》监管，CFTC 主张拥有专属管辖权。Kalshi 和 Polymarket 等平台快速发展，引发了关于此类市场是否应受限制以及联邦与州赌博法律如何相互作用的争论。CFTC 一直在积极就事件合约监管征求公众意见，重点关注核心原则、公共利益和操纵风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.politico.com/news/2026/12/30/trump-signs-ban-on-prediction-market-death-bets-01231024">Trump signs ban on prediction market death bets - POLITICO</a></li>
<li><a href="https://www.gtlaw.com/en/insights/2026/3/cftc-regulatory-developments-on-prediction-markets-and-event-contracts">CFTC Regulatory Developments on Prediction Markets and Event...</a></li>

</ul>
</details>

**社区讨论**: 评论者指出 17 CFR § 40.11 已经禁止此类合约，因此该法律主要在于便利起诉；其他人则质疑鉴于石油价格或导弹合约等投注的存在，该禁令是否过于狭窄。一些人主张禁止参与者能够影响结果的投注，还有人指出 DARPA 最初曾探索政策分析市场。

**标签**: `#prediction-markets`, `#regulation`, `#policy`, `#fintech`, `#cftc`

---

<a id="item-8"></a>
## [LLM 在 9,502 种编程语言中生成自复制程序](https://ghuntley.com/quine/) ⭐️ 7.0/10

Geoffrey Huntley 发布了一项实验：一个 LLM 智能体在离线沙箱和字节级精确执行反馈的帮助下，在 9,502 种不同的编程语言中生成了自复制 quine 程序。该智能体通过迭代优化输出，直到与源代码完全一致，从而超越了此前由 Yusuke Endoh 保持的 128 种语言 quine 接力纪录。 这表明，具备执行反馈的 LLM 智能体能够在数千种冷门和深奥语言中编写可运行代码，可能降低语言专项技能的重要性，并重塑开发者对自身身份和工具链的认知。它还凸显了一种实用的 AI 辅助编程模式：通过沙箱执行形成紧密反馈循环，可以弥补模型在冷门语言上训练数据的不足。 该实验依赖一个离线沙箱来运行每个生成的程序并返回字节级精确输出，使智能体能够检测并修复不匹配之处，直到程序复现自身源代码。关于 LLM 能编写所有现存语言的断言存在争议，因为文档匮乏的语法，或与流行语言表面相似但根本不相容的语言，仍可能导致失败。

hackernews · ghuntley · Dec 31, 13:55 · [社区讨论](https://news.ycombinator.com/item?id=51132740)

**背景**: Quine 是一种输出自身源代码的程序，可视为执行环境的一个不动点。Quine 接力将多种语言串联起来，每个程序打印下一个程序的源代码；此前的纪录是由 Yusuke Endoh 创造的 128 种语言接力。LLM 代码生成智能体越来越多地使用沙箱执行反馈来迭代优化代码，这种技术有助于模型处理训练数据稀少的语言。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Quine_(computing)">Quine (computing) - Wikipedia</a></li>
<li><a href="https://mbrenndoerfer.com/writing/code-execution-sandboxed-feedback-iterative-refinement-safety">Code Execution : Sandboxed Feedback and Iterative Refinement</a></li>
<li><a href="https://amirmalik.net/2025/03/07/code-sandboxes-for-llm-ai-agents">Code Sandboxes for LLMs and AI Agents | Amir's Blog</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍认同，具备字节级精确反馈的离线沙箱让 LLM 在数学和概率方面具有强大优势，有人表示自 ChatGPT 3.5 时代起就预见到了这一点。然而，多人反驳了“与语言绑定的开发者身份不再重要”的说法，认为语言和生态系统深刻塑造了思维方式和敏感度；也有人质疑 LLM 能编写所有语言的绝对断言，指出文档匮乏的语法和 token 预测失误会导致失败。一位评论者还惊喜地发现自己编写的玩具语言 lizb 也被包含在内。

**标签**: `#LLM`, `#code-generation`, `#quines`, `#programming-languages`, `#AI-agents`

---

<a id="item-9"></a>
## [Feisty Duck 通讯宣布弃用 EC-256 椭圆曲线](https://www.feistyduck.com/newsletter/issue_144_goodbye_ec-256) ⭐️ 7.0/10

Feisty Duck 第 144 期通讯宣布弃用 EC-256 椭圆曲线密码学，指出除 P-384 和 P-521 外，素数域上的椭圆曲线应尽快迁移，并以 P-256 和 Ed25519 为例。NIST 已发布与此加速弃用时间表一致的新日期。 此次弃用影响大量依赖 P-256 和 Ed25519 的系统，迫使安全从业者规划迁移并重新思考密码敏捷性。它标志着行业向抗量子准备和更快淘汰遗留算法的更广泛转变。 P-384 和 P-521 仅被列为例外而非被宣布为安全，通讯中完全未提及 RSA。该指南未提供明确的漏洞严重性评估，使从业者难以确定修复工作的优先级。

hackernews · speckx · Dec 31, 12:59 · [社区讨论](https://news.ycombinator.com/item?id=51132170)

**背景**: 椭圆曲线密码学（ECC）是一种基于有限域上代数结构的公钥密码方法，能以比 RSA 小得多的密钥提供同等安全性——例如 256 位 ECC 对比 3072 位 RSA。EC-256（P-256）和 Ed25519 广泛部署于 TLS、SSH 和代码签名中。随着 FIPS 203-205 等后量子密码（PQC）标准成熟，NIST 正在加速 RSA 和椭圆曲线算法的弃用时间表，这引发了关于密码敏捷性——即在不中断运营的情况下快速替换算法的能力——的讨论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.feistyduck.com/newsletter/issue_144_goodbye_ec-256">Goodbye EC - 256 | Feisty Duck</a></li>
<li><a href="https://en.wikipedia.org/wiki/Elliptic-curve_cryptography">Elliptic - curve cryptography - Wikipedia</a></li>
<li><a href="https://casrai.org/news/nist-evaluates-accelerated-post-quantum-cryptography-deprecation-timeline-2026">NIST Evaluates Faster PQC Deprecation Timeline — CASRAI</a></li>

</ul>
</details>

**社区讨论**: 评论者对该指南只指出哪些算法存在漏洞而未说明漏洞程度表示不满，认为这阻碍了合理确定修复优先级。一些人批评文章完全由 AI 生成，另一些人则讨论临时迁移到 P-384 等方案，并对后量子替代方案的大密钥尺寸表示担忧。

**标签**: `#cryptography`, `#security`, `#elliptic-curves`, `#post-quantum`, `#standards`

---

<a id="item-10"></a>
## [Claude Opus 5.6 拒绝生成关于 Anthropic 的笑话引发争议](https://twitter.com/thdxr/status/2138493207973376212) ⭐️ 6.0/10

X 上的一篇帖子声称 Claude Opus 5.6 拒绝生成关于 Anthropic 或其 CEO Dario Amodei 的笑话，引发了 Hacker News 上的讨论和复现尝试。原始证据较弱，因为笑话据称是被“省略”而非明确拒绝，且多名评论者无法复现该行为。 该讨论凸显了人们对模型自我审查的日益关注，以及 AI 实验室的安全政策是否无意中压制了对自身领导层的批评。如果该行为可复现，将引发对前沿模型对齐透明度和信任的担忧。 一名评论者报告称，在运行提示词 50 次后生成了两个关于 Dario Amodei 的笑话，且没有一次拒绝；另一名评论者指出原帖没有提供其他类型笑话被省略数量的基线。该说法仍未经验证，且缺乏可复现的提示词。

hackernews · babelfish · Dec 31, 21:12 · [社区讨论](https://news.ycombinator.com/item?id=51138850)

**背景**: Claude Opus 是 Anthropic 的旗舰大语言模型，Dario Amodei 是该公司 CEO，也是 AI 安全领域的知名人物。LLM 的拒绝行为——即模型拒绝某些请求——是对齐研究的一个活跃领域，像 abliteration 这样的技术正在研究拒绝行为在模型内部是如何表示的。Anthropic 将 Claude 宣传为“有用、诚实、无害”，这使得任何针对自身品牌的明显自我审查都值得关注。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/claude/opus">Claude Opus \ Anthropic</a></li>
<li><a href="https://arxiv.org/pdf/2504.17130">Steering the CensorShip : Uncovering Representation Vectors for LLM ...</a></li>
<li><a href="https://www.nytimes.com/2025/02/28/podcasts/hardfork-anthropic-dario-amodei.html">Anthropic ’s C.E.O., Dario Amodei , on Surviving the A.I. Endgame...</a></li>

</ul>
</details>

**社区讨论**: 讨论情绪不一：一些评论者批评 Anthropic 将政策置于实用性之上，而另一些人质疑证据并要求提供可复现的提示词。一名评论者链接了一篇探讨 Claude 是否拒绝关于 Anthropic 的笑话的博客文章，另一名评论者指出原始说法缺乏关于省略了多少笑话的信息。

**标签**: `#AI safety`, `#LLM alignment`, `#Anthropic`, `#model censorship`, `#Hacker News`

---

<a id="item-11"></a>
## [Nimony 6.0.0 发布，号称 Nim 的最终演进](https://nimony.org/version_6_0_0.html) ⭐️ 6.0/10

Nimony 6.0.0 已发布，号称是 Nim 的最终演进版本，同时作为 Nim 3 语言的一个开发中的编译器与实现。该版本发布在独立的 nimony.org 网站上，而非现有的 Nim-lang.org 域名下。 Nimony 代表了对 Nim 工具链的一次重大重构，引入了借用检查、显式可空性、和类型以及受检泛型，并从一开始就支持增量构建和并行构建。如果它能达到生产可用状态，可能会重塑该语言的生态系统，并吸引那些寻求具有更强安全保障的现代系统语言的开发者。 Nimony 围绕 NIF 组织，这是一种贯穿整个编译管线的、对插件友好的交换格式，项目方明确警告其功能集尚未与 Nim 2 对齐。该编译器仍处于开发中，其目标是在今年内达到生产可用状态，但仅适用于能够接受已记录限制的项目。

hackernews · SJMG · Dec 31, 16:39 · [社区讨论](https://news.ycombinator.com/item?id=51135159)

**背景**: Nim 是一种通用、多范式、静态类型的编译型系统编程语言，由 Andreas Rumpf 设计，以其类似 Python 的语法以及可编译为 C、C++ 和 JavaScript 的能力而闻名。Nim 2 是当前稳定的工具链，而 Nimony 是一个旨在承载 Nim 3 语言的新编译器实现。该项目旨在通过从一开始就支持增量构建和并行构建来使编译器架构现代化。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://nimony.org/">Nimony Manual</a></li>
<li><a href="https://github.com/nim-lang/nimony">GitHub - nim -lang/ nimony : Nimony is a new Nim implementation that...</a></li>
<li><a href="https://nim-lang.github.io/nimony-website/faq.html">Nimony Manual</a></li>

</ul>
</details>

**社区讨论**: 社区反应褒贬不一：多位评论者称赞 Nim 的语法和性能，但表示由于维护者的行为以及缺乏有意义的库支持而放弃了它。其他人质疑为什么 Nimony 要建立独立网站而不是放在 Nim-lang.org 下，还有一位评论者询问，如果项目面向硬实时嵌入式系统和游戏编程，为什么还要使用异常。

**标签**: `#Nim`, `#compiler`, `#programming languages`, `#release`, `#community`

---

<a id="item-12"></a>
## [Niri 26.12 发布，新增单键快捷键](https://lwn.net/Articles/1117144/) ⭐️ 6.0/10

滚动平铺式 Wayland 合成器 Niri 26.12 已发布，新增单键快捷键等功能，用户可以将打开启动器等操作绑定到单独的修饰键（如 Super 键）上。 此次发布解决了用户长期以来的使用痛点——希望仅用修饰键作为快捷键，而社区的积极反响也表明 Niri 作为 Wayland 生态中备受认可的替代窗口管理器，声誉正在不断提升。 Niri 是用 Rust 编写的滚动平铺式 Wayland 合成器，它将窗口排列在无限水平条带中而非静态网格；本次发布属于增量版本更新而非突破性变革，用户指出尽管默认配置出色，它仍存在一些特殊行为。

hackernews · ndr · Dec 31, 14:58 · [社区讨论](https://news.ycombinator.com/item?id=51133629)

**背景**: Niri 是一款实现滚动平铺窗口管理模型的 Wayland 合成器：它不将屏幕划分为固定的平铺网格，而是把窗口按列排列在无限水平桌面上，用户可以左右滚动浏览。这与 Sway 或 Hyprland 等传统平铺合成器将窗口排列在静态布局中的方式不同。Niri 用 Rust 编写，在寻求更简单、更自然工作流的 Linux 桌面用户中积累了一批拥趸。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/niri-wm/niri">GitHub - niri -wm/ niri : A scrollable - tiling Wayland compositor .</a></li>
<li><a href="https://wiki.archlinux.org/title/Niri">Niri - ArchWiki</a></li>
<li><a href="https://petronellatech.com/blog/niri-scrollable-tiling-wayland-compositor-guide-2026/">Niri : Scrollable Tiling Wayland Compositor Guide (2026)</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍热情高涨，多位长期用户表示 Niri 从第一天起就让人感觉自然，相比之下其他桌面环境显得低效。许多人称赞开发者对基础功能的专注以及出色的默认配置，还有用户特别提到新的单键快捷键支持解决了他们配置时最大的困扰。

**标签**: `#linux`, `#wayland`, `#window-manager`, `#open-source`, `#desktop`

---

<a id="item-13"></a>
## [非官方上游 Chromium 构建版登陆 F-Droid](https://f-droid.org/packages/org.chromium.chrome.fdroid/) ⭐️ 6.0/10

一个非官方、仅做最小修改的上游 Chromium 构建版（包名 org.chromium.chrome.fdroid）现已上架 F-Droid 这一自由开源 Android 应用仓库。维护者澄清该构建并非隐私分支，只包含让 F-Droid 能够编译它所需的最低限度改动。 这为 F-Droid 用户提供了直接从仓库安装接近原版 Chromium 浏览器的途径，但其隐私取舍以及 Chromium 分支常被弃用的历史意味着注重隐私的用户应考虑 Titanium、Graphite 或 Kromite 等替代品。 F-Droid 为该包标记了 NonFreeNet 反特性，因为即使关闭两个开关，它仍会在启动时连接 translate.googleapis.com，并在表单中连接 content-autofill.googleapis.com。该构建为非官方版本，托管于 github.com/AcideFluorhydrique/chromium-fdroid，且不包含 Chrome Sync 和 Android 账户管理器实现。

hackernews · _ZeD_ · Dec 31, 07:49 · [社区讨论](https://news.ycombinator.com/item?id=51129807)

**背景**: Chromium 是 Google Chrome 所基于的开源浏览器项目，而 F-Droid 是一个优先收录自由开源软件的 Android 应用仓库。F-Droid 会为依赖非自由网络服务的应用标记 NonFreeNet 等反特性，而许多 Chromium 分支（如 Bromite）因跟进上游版本的维护负担过重而被弃用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://f-droid.org/">F - Droid - Free and Open Source Android App Repository</a></li>
<li><a href="https://github.com/rutheniumteam/ruthenium-android">GitHub - rutheniumteam/ruthenium- android · GitHub</a></li>
<li><a href="https://appteka.store/app/05cr350213">Download Kromite APK v159.0.8154.59 for Android · Appteka</a></li>

</ul>
</details>

**社区讨论**: 维护者确认 NonFreeNet 标记是有意为之，并推荐基于 Vanadium 的 Titanium 以获得更好的隐私默认设置和扩展支持。评论者指出 F-Droid 曾托管过许多后来被弃用的 Chromium 分支，建议使用 Titanium、Graphite 或 Kromite 作为更安全、更私密的替代品，并指出了启动时连接 Google 端点的问题。

**标签**: `#chromium`, `#f-droid`, `#android`, `#privacy`, `#open-source`

---

<a id="item-14"></a>
## [Picgrep 借助 OCR 与 CLIP 将 ripgrep 风格搜索引入图像](https://github.com/sunmodza/picgrep) ⭐️ 6.0/10

一位开发者发布了 Picgrep，这是一款命令行工具，通过结合 OCR 与基于 CLIP 的图像-文本相似度，将 ripgrep 风格的模式搜索扩展到图像文件，支持诸如“cat{2} on sofa -dog”的查询。该项目以 Show HN 帖子形式在 Hacker News 上分享，获得了约 200 分和 39 条评论。 它展示了如何将 CLIP 这类现代视觉-语言模型融入熟悉的 Unix 风格搜索工作流，有望让用户按内容而非文件名或元数据来筛选庞大的照片集合。社区的强烈兴趣表明，本地化、可脚本化的语义图像搜索存在真实需求。 该工具依赖 OCR 从图像中提取文本，并使用 CLIP 将图像与自然语言描述进行匹配，同时沿用了 ripgrep 的查询语法，包括否定和重复计数。评论者指出，目前安装需要通过 shell 脚本的“yolo”式方式，而非发行版软件包，这限制了其易用性。

hackernews · sunmodza · Dec 31, 07:55 · [社区讨论](https://news.ycombinator.com/item?id=51129845)

**背景**: ripgrep 是一款快速、面向行的命令行搜索工具，可递归扫描目录以查找正则表达式模式，被开发者广泛用作 grep 的更快替代品。OCR（光学字符识别）将图像中的文本转换为机器可读文本，而 CLIP 是一种将图像和文本投影到共享潜在空间以度量图像-文本相似度的模型。Picgrep 结合这些技术，使图像文件能够像源代码一样通过文本查询进行搜索。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/BurntSushi/ripgrep">GitHub - BurntSushi/ ripgrep : ripgrep recursively searches directories...</a></li>
<li><a href="https://huggingface.co/transformers/v4.7.0/model_doc/clip.html">CLIP — transformers 4.7.0 documentation</a></li>
<li><a href="https://en.wikipedia.org/wiki/Optical_character_recognition">Optical character recognition - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者总体持积极态度，将该工具与 ripgrep-all 相提并论，并询问它能否对数十年的个人照片进行预筛选以得到可展示的子集。多人提出了关于打包和安装的实际顾虑，询问何时能通过 apt-get 或发行版软件包获取，而非使用 shell 脚本安装；还有一人质疑为何与 ripgrep 而非原始 grep 进行比较。

**标签**: `#cli-tools`, `#image-search`, `#ripgrep`, `#ocr`, `#clip`

---
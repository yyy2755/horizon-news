---
layout: default
title: "Horizon Summary: 2026-12-27 (ZH)"
date: 2026-12-27
lang: zh
---

> From 22 items, 19 important content pieces were selected

---

1. [Asahi Linux 7.4 进展报告详解触控板触觉反馈与音频工作](#item-1) ⭐️ 8.0/10
2. [评论：限制 AI 访问或将锁死未来](#item-2) ⭐️ 7.0/10
3. [JSON Huang：一种在 GPU 上解析 JSON 的算法](#item-3) ⭐️ 7.0/10
4. [英伟达 AI 芯片已占用全球 6%至 9%的 EUV 产能](#item-4) ⭐️ 7.0/10
5. [SHA-512 碰撞攻击推进至 38 步](#item-5) ⭐️ 7.0/10
6. [AI 债务保险成本飙升至历史新高](#item-6) ⭐️ 7.0/10
7. [dav1d 1.6.0“协和”版发布，优化多线程性能](#item-7) ⭐️ 7.0/10
8. [Ask HN：你最喜欢的深刻、优雅或优美的解释是什么？](#item-8) ⭐️ 7.0/10
9. [史上最大规模元综述揭示哪些措施能有效减少犯罪与暴力](#item-9) ⭐️ 7.0/10
10. [谷歌 DeepMind 为 Gemini 增加密码分析防护措施](#item-10) ⭐️ 7.0/10
11. [Armin Ronacher 年终反思智能体工程](#item-11) ⭐️ 7.0/10
12. [OpenAI 为 ChatGPT 和 Codex 新增原生声音生成功能](#item-12) ⭐️ 7.0/10
13. [Tinyapps.org 收录 Windows 和 Mac 上小于 1.44MB 的软件](#item-13) ⭐️ 6.0/10
14. [新型粪便检测可检出 90%的结直肠癌病例](#item-14) ⭐️ 6.0/10
15. [Windows 3.1 源代码泄露到网上](#item-15) ⭐️ 6.0/10
16. [日本年度词汇“ギュラれる”：被 AI 抢走工作](#item-16) ⭐️ 6.0/10
17. [Dither：面向创意编程的新语言](#item-17) ⭐️ 6.0/10
18. [Alex Chan 用静态站点生成器自托管 Git 仓库](#item-18) ⭐️ 6.0/10
19. [编程代理降低了偿还技术债的成本](#item-19) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Asahi Linux 7.4 进展报告详解触控板触觉反馈与音频工作](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 8.0/10

Asahi Linux 于 2026 年 12 月 27 日发布了 7.4 进展报告，详细介绍了对 Apple 硬件的持续逆向工程工作，包括改进的触控板手掌误触过滤、对 Taptic Engine 的更深入分析以及音频采样率处理方面的工作。报告还提到 Michael Reeves 已提交针对 Apple M3 设备硬件加速虚拟机的上游补丁。 这些改进解决了 Apple Silicon Mac 上 Linux 用户的日常使用痛点，例如触控板误触和音频故障，而 M3 KVM 补丁则可能为在较新的 Apple 芯片上运行虚拟机打开大门。该报告还巩固了 Asahi Linux 以透明、高质量技术沟通著称的声誉，值得其他开源项目借鉴。 触控板方面的工作包括向 libinput 报告手掌接触，并过滤掉不属于刻意点击状态的事件以减少噪声；Taptic Engine 被描述为一个由电磁感应驱动的小型弹簧负载重物，能够产生精确计时的振动。音频部分涉及采样率处理的挑战，而 M3 KVM 支持目前仍处于上游补丁阶段，尚未合并。

hackernews · hjun1052 · Dec 27, 10:13 · [社区讨论](https://news.ycombinator.com/item?id=51072336)

**背景**: Asahi Linux 是一个将 Linux 内核及相关软件移植到 Apple Silicon Mac 的项目，由 Hector Martin 发起；由于 Apple 不提供官方公开文档，该项目依赖对 SoC 的逆向工程。Taptic Engine 是 Apple 用于 MacBook 触控板的触觉反馈执行器，要在 Linux 中复现其行为需要在底层理解相关硬件。此类进展报告是定期更新，用于记录项目已取得的成果以及仍需完成的工作。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Asahi_Linux">Asahi Linux - Wikipedia</a></li>
<li><a href="https://www.phoronix.com/news/Asahi-Linux-EOY2026">Asahi Linux Ending Out 2026 With Trackpad Improvements, KVM ...</a></li>
<li><a href="https://shattered.io/asahi-linux-7-4-palm-rejection-kvm-apple-m3-trackpad-dec-27/">Asahi Linux 7.4 Fixes Palm Rejection, Adds M3 KVM</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍赞扬该报告的技术深度和透明度，多人表示 Asahi 的更新是信息宝库，其他开源项目应学习其沟通方式。一些用户表示在 Touch ID 获得支持之前会暂缓安装，另一些人则希望 M1 Pro 及未来硬件能持续取得进展。

**标签**: `#Asahi Linux`, `#Apple Silicon`, `#Linux`, `#reverse engineering`, `#open source`

---

<a id="item-2"></a>
## [评论：限制 AI 访问或将锁死未来](https://joshstrange.com/2026/12/27/pulling-up-the-ladder-locking-down-the-future/) ⭐️ 7.0/10

Josh Strange 于 2026 年 12 月 27 日发表了一篇评论文章，认为限制 AI 模型的访问可能会锁死未来，并将权力集中于少数几家公司手中。该文章在 Hacker News 上引发了热烈讨论，围绕平等与独立性之争，以及在企业卡特尔与失控 AI 之间是否存在中间道路展开辩论。 这篇文章为围绕开放权重模型与闭源模型的政策辩论增添了评论性声音，业界观察人士认为这一分歧可能决定人们能使用哪些模型、在何处部署以及成本高低。文章还涉及研究访问权的担忧，评论者警告称，普通人若没有企业隶属关系，可能将失去开展严肃研究的能力。 作者表示，他在文章中删去了若干深入探讨和细致解释，其中包括一节论证前沿模型应属于公共领域的论述，并表示可能会就此另写一篇文章。该讨论属于观点驱动而非技术突破，评论者提出了关于以独立性而非平等为目标以及转换成本的反驳论点。

hackernews · joshstrange · Dec 27, 15:02 · [社区讨论](https://news.ycombinator.com/item?id=51074546)

**背景**: 开放权重模型与闭源模型之争的核心在于，AI 的未来应建立在严格管控的闭源系统之上，还是建立在用户可修改和定制的开放模型之上。相关政策讨论还包括算力治理和出口管制，政府借此限制对先进硬件和大规模算力的获取。业界观察人士指出，监管可能会对 Meta 的 LLaMA、Mistral 和 DeepSeek 等开源模型与 OpenAI 的 GPT、Anthropic 的 Claude 等闭源系统区别对待，而围绕这一区分的游说涉及数十亿美元的利益。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnn.com/2026/08/06/tech/open-closed-ai-models">Open vs. closed: The debate shaping the future of AI - CNN</a></li>
<li><a href="https://www.theailobby.com/analysis/open-source-vs-closed-regulatory-divide">Open Source vs Closed: The Regulatory Divide - The AI Lobby</a></li>
<li><a href="https://aisecurityandsafety.org/en/guides/compute-governance/">Compute Governance: Controlling AI Through Hardware & Compute ...</a></li>

</ul>
</details>

**社区讨论**: 评论者意见分歧：一位评论者对看到陶哲轩向开放模型提问数学问题感到沮丧，警告称未来开展研究可能需要在少数美国公司任职；另一位则赞赏作者关于打破不公正法律推动社会进步的论点。一个突出的反驳观点认为，平等是不现实的目标，而独立性——即随时准备摆脱任何 AI 实验室规则的束缚——更为可行；还有评论者拒绝接受企业卡特尔或失控 AI 是仅有的两种选择的说法。

**标签**: `#AI policy`, `#AI access`, `#power concentration`, `#open models`, `#technology ethics`

---

<a id="item-3"></a>
## [JSON Huang：一种在 GPU 上解析 JSON 的算法](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 7.0/10

一篇题为《JSON Huang：一种在 GPU 上解析 JSON 的算法（第一部分）》的博客文章提出了一种新的基于 GPU 的 JSON 解析算法，并附带了作者在 GitHub 上的 `pleasant` 解析器项目。作者表示正在本地努力使该解析器在原始吞吐量和能效上均超越 simdjson，并使用 `graph.profile()` 来指导 GPU 时间优化。 GPU 加速的 JSON 解析对于数据密集型流水线（例如为 OLAP 工作负载暂存行式 JSON 文档的分析引擎）可能很重要，有望将解析工作从 CPU 卸载。然而，实际收益在很大程度上取决于数据传输开销和文档大小，因此这项工作对评估 GPU 卸载阈值的系统和性能工程师最为相关。 该文章定位为通用 GPU 上 JSON 解析的算法概述，作者承认针对 simdjson 的基准测试尚未完成，优化仍在本地进行。社区评论者指出，对于小文档，GPU 开销很可能会抵消任何收益，而且测量必须考虑数据传输才有意义。

hackernews · matthewmatthew · Dec 27, 16:51 · [社区讨论](https://news.ycombinator.com/item?id=51075712)

**背景**: JSON 是一种无处不在的基于文本的数据交换格式，而 simdjson 等 CPU 解析器利用 SIMD 指令每秒解析数 GB 的 JSON。GPU 提供大规模并行性，但需要跨 PCIe 总线传输数据，对于小输入而言这可能主导运行时间。此前的工作（如 cuJSON）也探索了针对 GPU 架构、分支最少的高度并行 JSON 解析算法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/simdjson/simdjson">GitHub - simdjson / simdjson : Parsing gigabytes of JSON per second...</a></li>
<li><a href="https://github.com/AutomataLab/cuJSON">cuJSON: A Highly Parallel JSON Parser for GPUs - GitHub</a></li>
<li><a href="https://chunkofcoal.com/posts/gpu-json/">JSON Huang: an algorithm for parsing JSON on GPUs Part 1 ...</a></li>

</ul>
</details>

**社区讨论**: 评论者总体上对算法演示和命名表示赞赏，但对缺少基准测试和数据传输开销提出了担忧。一位评论者分享说，StringZilla v6 已经为 NVIDIA、AMD 和 Apple 提供了 SIMD CPU 和 GPU 后端，并在一个数据库引擎中用于桥接 OLTP 和 OLAP；另一位评论者报告称，基于 Metal 的 ripgrep 实现在选择性工作负载上快了 3.4–3.8 倍。

**标签**: `#GPU computing`, `#JSON parsing`, `#performance optimization`, `#SIMD`, `#systems engineering`

---

<a id="item-4"></a>
## [英伟达 AI 芯片已占用全球 6%至 9%的 EUV 产能](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 7.0/10

Epoch AI 估算，英伟达的 AI 芯片目前消耗全球 6%至 9%的 EUV 光刻产能，而 2023 年这一比例约为 1%。这表明用于 AI 加速器的先进芯片制造产能份额正在快速上升。 这一数据量化了 AI 热潮的实体制造足迹，并显示 AI 需求正日益争夺稀缺的 EUV 产能。由于 EUV 设备仅由 ASML 供应，这种集中可能影响半导体供应链瓶颈和地缘政治筹码。 EUV 光刻使用波长仅 13.5 纳米的光来制造最先进的芯片，而 ASML 是唯一生产此类设备的公司。6%至 9%的估计是一个近似值，ASML 已表示将在两年内每年将 EUV 产量扩大 30%，以满足激增的 AI 芯片需求。

hackernews · acossta · Dec 27, 13:29 · [社区讨论](https://news.ycombinator.com/item?id=51073598)

**背景**: EUV（极紫外）光刻是用于大规模生产高精度处理器的工艺，被视为延续摩尔定律和推动新晶体管设计的关键。荷兰公司 ASML 是 EUV 系统的唯一供应商，使其成为全球芯片供应链中的关键瓶颈。随着 AI 芯片在半导体收入中占比不断上升，对有限 EUV 设备产能的争夺日益激烈。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/ASML">ASML - Wikipedia</a></li>
<li><a href="https://www.asml.com/en/products/euv-lithography-systems">EUV lithography systems – Products | ASML</a></li>
<li><a href="https://www.msn.com/en-us/money/other/asml-boosts-euv-capacity-as-ai-chip-bottlenecks-ease/ss-AA280APt">ASML boosts EUV capacity as AI chip bottlenecks ease</a></li>

</ul>
</details>

**社区讨论**: 评论者表示这一比例低于预期，并强调依赖单一荷兰供应商的脆弱性，有人指出击垮一家公司就可能拖慢 AI 发展。还有人设想未来硅成本趋近于零、计算主要受能源和散热限制，并讨论中国最终掌握 EUV 技术的可能性。

**标签**: `#AI hardware`, `#semiconductors`, `#EUV lithography`, `#Nvidia`, `#supply chain`

---

<a id="item-5"></a>
## [SHA-512 碰撞攻击推进至 38 步](https://eprint.iacr.org/2026/3595) ⭐️ 7.0/10

一篇新论文报告了对缩减轮数 SHA-512 的实际碰撞攻击，达到 38 步，代价为 2^53.58（约 1,479 个 V100 小时），相比 2024 年的 28 步有显著提升，且该方法同样适用于 38–39 步的 SHA-256。完整的 80 步 SHA-512 仍未被攻破。 这是一项重要的密码分析进展，表明 SHA-2 的安全裕度正在被逐步侵蚀，而曾攻破 MD5 和 SHA-1 的研究者参与其中更增加了该结果的分量。它会影响密码学家对广泛部署的哈希函数长期安全裕度的评估。 该攻击仅针对缩减轮数的变体：SHA-512 共有 80 步，SHA-256 共有 64 步，因此 38 步的结果尚不足 SHA-512 完整压缩函数的一半。过去一年内，寻找 38 步 SHA-512 碰撞的代价从 2^99 降至 2^53.58，论文结论认为该方法可扩展至 38–39 步的 SHA-256。

hackernews · quantumauditlab · Dec 27, 11:10 · [社区讨论](https://news.ycombinator.com/item?id=51072633)

**背景**: SHA-512 和 SHA-256 属于 SHA-2 家族，由 NIST 于 2001 年标准化，至今仍是 TLS 证书、代码签名和区块链系统的基石。它们的压缩函数迭代固定步数（SHA-512 为 80 步，SHA-256 为 64 步），密码分析者通过研究缩减轮数版本来衡量距离完全攻破还剩多少安全裕度。碰撞攻击是找到两个不同输入却产生相同哈希值，这会破坏抗碰撞性，但不一定破坏原像抗性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://link.springer.com/chapter/10.1007/978-3-032-01901-1_7">New Collision Attacks on Round-Reduced SHA-512 - Springer</a></li>
<li><a href="https://en.wikipedia.org/wiki/SHA-2">SHA-2 - Wikipedia</a></li>
<li><a href="https://eprint.iacr.org/2026/1120">Pushing Collision Attacks on SHA-2 to 39 Steps</a></li>

</ul>
</details>

**社区讨论**: 评论者强调标题具有误导性，因为完整的 80 步 SHA-512 远未被攻破，并指出已有针对 57 轮的攻击，且 SHA-256/SHA-512 已安全存在 25 年，而 MD5 和 SHA-1 在十年内即被攻破。也有人主张采用更大的安全裕度和更大的内部状态，认为 AI 正在加速密码分析的进展；还有评论者询问为何论文使用“steps”而非更常见的“rounds”。

**标签**: `#cryptography`, `#SHA-512`, `#collision-attacks`, `#hash-functions`, `#security`

---

<a id="item-6"></a>
## [AI 债务保险成本飙升至历史新高](https://www.ft.com/content/919bc3ef-13a5-41d0-8871-afe4666240de) ⭐️ 7.0/10

据《金融时报》报道，与 AI 相关债务的信用违约互换（CDS）保险成本已飙升至历史最高水平。这一飙升促使市场观察人士将其与 2008 年金融危机相提并论，并讨论保险市场对 AI 和网络风险的普遍谨慎态度。 创纪录的 CDS 成本表明，投资者正日益将 AI 基础设施大规模债务融资背后的违约风险计入定价，这可能影响超大规模云厂商和数据中心开发商的借贷成本。这也凸显了保险市场对 AI 和网络责任风险的日益不安，可能重塑 AI 相关风险的承保与对冲方式。 社区成员指出，2008 年金融危机期间银行 CDS 利差最高略高于 400 个基点，可作为比较基准，而一位评论者提到了核心编织（core weave）达到 1400 的数字。讨论还涉及网络事件的保险除外条款，一位用户报告其伞形保单的附加条款不再承保网络事件造成的损失。

hackernews · cs702 · Dec 27, 19:28 · [社区讨论](https://news.ycombinator.com/item?id=51077249)

**背景**: 信用违约互换是一种金融衍生品，类似于针对借款人债务违约的保险：买方定期支付保费，卖方在发生信用事件时进行补偿。据高盛数据，截至 2026 年 8 月初，AI 相关债务发行量已接近 5000 亿美元，超大规模云厂商正以创纪录的速度为数据中心建设融资，美国数据中心及相关基础设施背负至少 1.3 万亿美元债务。与此同时，全球网络风险保险市场 2023 年规模约为 130 亿美元，预计到 2025 年将增长至至少 225 亿美元，但承保范围仍不成熟且不够理想。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Credit_default_swap">Credit default swap - Wikipedia</a></li>
<li><a href="https://hypothesiswire.com/articles/ai-data-center-buildout-runs-on-debt-nearly-500-billion-issued-c36d5733">AI Data Center Debt Hits $500B: What It Means... — Hypothesis Wire</a></li>
<li><a href="https://www.bermudareinsurancemagazine.com/insurance-industry-profound-tech-transformation">Insurance industry is going through a ‘profound’ tech transformation</a></li>

</ul>
</details>

**社区讨论**: 评论者将这一飙升解读为市场参与者正在对冲甚至直接做空 AI 的证据，其中一人表示原本预期的是针对 AI 造成责任的保险成本而非债务保险。其他人则对网络保险除外条款表示担忧，一位用户报告其伞形保单附加条款不再承保网络事件损失，另一位则好奇到 2027 年网络威胁保险定价会是什么样子。

**标签**: `#AI`, `#finance`, `#risk`, `#insurance`, `#credit-default-swaps`

---

<a id="item-7"></a>
## [dav1d 1.6.0“协和”版发布，优化多线程性能](https://jbkempf.com/blog/2026/dav1d-1.6.0/) ⭐️ 7.0/10

dav1d 项目发布了代号为“协和”的 1.6.0 版本，这是其快速 AV1 解码器的新版本，包含多线程和性能优化。一项关键修复解决了线程唤醒问题：在 1.5.5 版本中，每个线程领取任务时都会唤醒另一个线程，而后者常常发现无任务可做又回去休眠。 dav1d 是所有平台上最快的 AV1 解码器，并被 FFmpeg 用于 AV1 解码，因此这些多线程改进可以降低 CPU 占用并提升众多应用的播放效率。此次发布还引发了社区关于理论解码极限和潜在 AV2 支持的讨论。 该版本侧重于多线程和性能优化，唤醒修复消除了不必要的上下文切换和锁竞争。社区还讨论了该解码器是否接近理论最大解码速度，以及项目是否计划扩展支持 AV2。

hackernews · ksec · Dec 27, 06:48 · [社区讨论](https://news.ycombinator.com/item?id=51071146)

**背景**: AV1 是由开放媒体联盟（Alliance for Open Media）开发的开源、免版税视频编解码器，该联盟由浏览器厂商、芯片厂商和流媒体服务商于 2015 年成立，规范于 2018 年发布。根据内容不同，它比广泛部署的编解码器编码效率提高 30% 或更多。dav1d 是由 VideoLAN 和 FFmpeg 社区开发的开源跨平台 AV1 解码器，专注于速度、体积和正确性，现已经过实战检验并可用于生产环境。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.videolan.org/projects/dav1d.html">dav1d - dav1d is an AV1 decoder - VideoLAN</a></li>
<li><a href="https://github.com/videolan/dav1d">GitHub - videolan/dav1d: A read-only mirror of dav1d source ...</a></li>
<li><a href="https://img.ly/glossary/av1/">AV 1 Codec : How It Compresses and Where It Plays - CE.SDK Glossary</a></li>

</ul>
</details>

**社区讨论**: 评论者将此次线程唤醒修复与 PostgreSQL 的 LISTEN/NOTIFY 中类似的问题和解决方案进行了比较，后者也曾花费不必要的上下文切换工作去唤醒无事可做的线程。其他人表达了对更好编解码器的热情，并询问 dav1d 是否计划支持 AV2，还有一位评论者建议转向 100% 汇编实现以达到最大速度。

**标签**: `#AV1`, `#video-codecs`, `#dav1d`, `#performance-optimization`, `#multithreading`

---

<a id="item-8"></a>
## [Ask HN：你最喜欢的深刻、优雅或优美的解释是什么？](https://news.ycombinator.com/item?id=51073273) ⭐️ 7.0/10

Hacker News 上发布了一个新的 Ask HN 帖子，作为模仿 Brockman/Edge.org 风格的每日提问系列的一部分，邀请社区分享那些从根本上改变了他们看待事物方式的解释。该帖子已获得 297 分和 320 条评论，涵盖物理、经济、计算机科学和哲学等领域。 该帖子充当了一个由社区精选的优雅解释合集，可以帮助读者跨学科建立更好的心智模型。它也展示了技术论坛上开放式讨论话题在激发实质性、跨领域洞见方面的价值。 该提问模仿 Edge.org 的年度问题系列，是 Hacker News 自 2026 年 12 月 13 日开始的每日系列的最新一期，后续问题已排期至 2027 年 1 月 1 日。它是一个讨论话题而非技术突破，其价值在于回答的多样性和深度。

hackernews · joddystreet · Dec 27, 12:48

**背景**: Edge.org 由文学经纪人和编辑 John Brockman 创立，自 20 世纪 90 年代末以来每年向顶尖科学家和思想家提出一个年度问题，回答被汇编成《This Explains Everything》等书籍。这个 Ask HN 帖子将这一形式移植到 Hacker News 社区，请参与者描述一个让复杂现象突然变得清晰的解释，并说明它为何优美。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.edge.org/news/john-brockman-the-edge-annual-question-0">John Brockman : The Edge Annual Question | Edge . org</a></li>
<li><a href="https://www.librarything.com/nseries/10282">The Edge Foundation Annual Question | Series | LibraryThing</a></li>
<li><a href="https://www.edge.org/">Edge .org</a></li>

</ul>
</details>

**社区讨论**: 评论者分享了各种各样的最爱，包括磁性是狭义相对论的推论、史蒂夫·乔布斯 1983 年关于计算机为何“神奇”的解释、科斯关于企业为何存在的理论、作为心智模型的“自私的基因”，以及在有限元求解器中将三维偏微分方程化为线性代数。整体氛围热烈，参与者指出即使这些解释背后的概念对他们来说并不新鲜，它们也重塑了自己的思维方式。

**标签**: `#Ask HN`, `#science communication`, `#physics`, `#economics`, `#community discussion`

---

<a id="item-9"></a>
## [史上最大规模元综述揭示哪些措施能有效减少犯罪与暴力](https://bsos.umd.edu/featured-content/largest-ever-meta-review-identifies-what-works-and-what-doesnt-reduce-crime-and) ⭐️ 7.0/10

马里兰大学的研究人员发表了迄今为止规模最大的犯罪与暴力减少措施元综述，综合了 169 项系统综述。该综述发现 11 类干预措施具有强有力的证据支持，包括认知行为干预、分流项目、家庭治疗、早期预防项目和热点警务。 这项综合研究为政策制定者和实践者提供了一份整合的、基于证据的指南，帮助他们将有限的公共安全资源分配到真正有效的干预措施上。它可能通过引导资金远离无效方法、转向经过验证的项目，从而重塑犯罪预防政策。 该综述明确排除了连续谱一端的欺凌、家庭和亲密伴侣暴力，以及另一端的组织犯罪暴力、恐怖主义、民族和宗教暴力及国家层面暴力，转而聚焦于社区和帮派暴力。其侧重于个体再犯的取向被批评为忽视了社会传染效应，尤其是在青少年群体中。

hackernews · gmays · Dec 27, 03:47 · [社区讨论](https://news.ycombinator.com/item?id=51070087)

**背景**: 元综述是对多项现有系统综述的系统性综合，能够从整体上呈现某一领域的证据全貌。热点警务将有限的警力资源集中到犯罪最可能发生的小范围地理区域，其理论基础是威慑理论。社会传染理论认为，暴力可以像传染病一样通过同伴网络传播，因此切断有影响力犯罪者的社会联系可能带来二阶的犯罪减少效应。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://phys.org/news/2026-12-largest-meta-doesnt-crime-violence.html">Largest-ever meta - review identifies what works and what doesn't to...</a></li>
<li><a href="https://crimesolutions.ojp.gov/ratedpractices/hot-spots-policing">Practice Profile: Hot Spots Policing | CrimeSolutions, National...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Mass_shooting_contagion">Mass shooting contagion - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者对该综述聚焦个体层面的做法展开辩论，认为青少年中的社会传染以及暴力犯罪高度集中于极少数人群（一项研究指出 1%的人口对应 63%的暴力犯罪定罪）值得更多关注。其他人则指出其范围局限，认为萨尔瓦多大规模关押帮派成员等强力措施落在该综述的定义边界之外，并分享了以参军等分流项目替代监禁的轶事。

**标签**: `#meta-analysis`, `#criminology`, `#public-policy`, `#social-science`, `#evidence-based-practice`

---

<a id="item-10"></a>
## [谷歌 DeepMind 为 Gemini 增加密码分析防护措施](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/) ⭐️ 7.0/10

谷歌 DeepMind 宣布为其 Gemini 模型 Carbon 和 Neon 推出专门的密码分析防护措施，禁止使用这些模型降低广泛使用的密码学的安全性。该政策更新明确指出，禁止利用 Gemini 削弱密码方案，并包含一项关于缩小影响密码学的复杂度类差距的宽泛条款。 这是一项值得关注的行业政策发展，可能为前沿 AI 实验室如何限制两用安全研究树立先例，影响密码学家、安全研究人员和 AI 安全治理。宽泛的措辞引发了担忧，认为它可能抑制合法的算法研究并强化“通过隐匿实现安全”的做法。 这些防护措施正在 Gemini Carbon 和 Neon 上推出，政策明确针对降低广泛使用的密码方案的安全性。其中一项特别宽泛的条款禁止以影响密码学的方式缩小计算复杂度类之间的差距，批评者认为这可能实际上等同于禁止使用 AI 为困难问题寻找更快的算法。

hackernews · rbinv · Dec 27, 15:01 · [社区讨论](https://news.ycombinator.com/item?id=51074534)

**背景**: 现代密码学是互联网安全的基础，保护着私人通信、金融系统、软件更新和云基础设施。随着 AI 模型在数学推理和代码生成方面能力增强，实验室面临压力，需要防止其被用于可能破解广泛部署加密的密码分析。谷歌 DeepMind 的更新是 AI 提供商围绕安全敏感能力收紧禁止使用政策的更广泛趋势的一部分。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/">Dedicated cryptanalysis safeguards for Gemini - deepmind.google</a></li>
<li><a href="https://www.reuters.com/legal/litigation/google-rolls-out-gemini-safeguards-curb-cryptography-risks-2026-12-27/">Google rolls out Gemini safeguards to curb cryptography risks</a></li>
<li><a href="https://www.testingcatalog.com/google-deepmind-adds-cryptanalysis-safeguards-to-gemini/">Google DeepMind adds cryptanalysis safeguards to Gemini</a></li>

</ul>
</details>

**社区讨论**: 评论者就政策的模糊性展开辩论，有人指出缩小复杂度类差距可能实际上等同于禁止 AI 为困难问题寻找更快算法。其他人提出了“通过隐匿实现安全”的担忧，质疑美国政府参与下的影响力，还有人指出在网络安全相关拦截方面，Gemini 在前沿实验室中误报率最低。

**标签**: `#AI safety`, `#cryptography`, `#policy`, `#Google DeepMind`, `#security`

---

<a id="item-11"></a>
## [Armin Ronacher 年终反思智能体工程](https://simonwillison.net/2026/Dec/27/endings-and-beginnings/) ⭐️ 7.0/10

Armin Ronacher 于 2026 年 12 月 27 日发表了题为《Endings and Beginnings》的年终回顾，审视了智能体工程的现状以及下一步的发展方向。Simon Willison 推荐了这篇文章，并认同 Ronacher 的担忧：那些选择退出这场 AI 讨论的人，恰恰是最需要参与进来、帮助引导技术方向的声音。 这篇文章提出了一个重要担忧：AI 驱动的智能体工程将冲击 Python、Rust 和 JavaScript 等开源社区，并指出那些退出讨论的人恰恰拥有最需要的经验，能够负责任地引导这一转型。它将历史上为自由和开源软件而战的努力，与一个大型语言模型在开放信息上训练、而企业却在身后关上门的新环境联系起来。 Ronacher 指出，他的许多前同事认为他“已经跑偏了”，但他仍然坚持写作，因为这项技术即将对他视为家园的社区产生痛苦的影响。他承认许多社区将这一变化视为生存威胁，并且对风险的判断并没有错，但他认为正在发生的很多事情也与这些社区最初为之奋斗的价值观相一致。

rss · Simon Willison · Dec 27, 11:54

**背景**: 智能体工程是指运用工程专业知识在整个软件开发过程中编排和监督 AI 智能体的实践，将智能体编程视为一种工具，而不是端到端构建整个代码库的力量。Armin Ronacher 是知名的开源开发者、Flask Web 框架的创造者，Simon Willison 则是生成式 AI 和大语言模型领域的知名评论者。开源社区一直在讨论 AI 生成的贡献以及在开放代码上训练大语言模型如何给维护者带来不对称压力，并威胁由志愿者驱动的项目的可持续性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ibm.com/think/topics/agentic-engineering">What is agentic engineering? - IBM</a></li>
<li><a href="https://dri.es/ai-creates-asymmetric-pressure-on-open-source">AI creates asymmetric pressure on Open Source | Dries Buytaert</a></li>

</ul>
</details>

**标签**: `#agentic-engineering`, `#open-source`, `#AI`, `#software-engineering`, `#commentary`

---

<a id="item-12"></a>
## [OpenAI 为 ChatGPT 和 Codex 新增原生声音生成功能](https://help.openai.com/en/articles/20001764-generating-sound-in-chatgpt-and-codex) ⭐️ 7.0/10

OpenAI 训练了一个专用模型，使 ChatGPT 和 Codex 能够根据文本生成音效、环境音、器乐和语音，并支持将这些元素以高保真立体声进行叠加。该功能已在网页端和桌面端向 Go 及以上订阅计划的用户开放，但尚未通过 API 提供。 这标志着 OpenAI 正式进入原生文本生成音频领域，直接与专业音频初创公司竞争，并扩展了 ChatGPT 在游戏、视频和动画创作流程中的工具集。这也表明音频生成正成为标准的多模态能力，而非小众附加功能。 该模型根据文本生成新音频，不支持编辑已有录音或克隆声音；在 ChatGPT 中用户需要开启 Work 模式并提高推理等级才能使用。该功能从 Go 订阅层级及以上开始提供，目前尚未宣布 API 访问。

telegram · ai_newz · Dec 26, 22:36

**背景**: ChatGPT Go 是 OpenAI 的低价订阅层级，最初于 2025 年 8 月在印度推出，并于 2026 年 1 月扩展至全球。Codex 是 OpenAI 的编程智能体产品，为其加入声音生成功能使开发者能够在编写代码的同时生成音频素材。OpenAI 还发布了专门的 Sound System Card，说明该模型的能力、风险和安全措施。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://help.openai.com/en/articles/20001764-generating-sound-in-chatgpt-and-codex">Generating sound in ChatGPT and Codex - OpenAI Help Center</a></li>
<li><a href="https://deploymentsafety.openai.com/sound">Sound System Card - OpenAI Deployment Safety Hub</a></li>
<li><a href="https://openai.com/index/introducing-chatgpt-go/">Introducing ChatGPT Go, now available worldwide - OpenAI</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#ChatGPT`, `#Codex`, `#audio-generation`, `#AI-tools`

---

<a id="item-13"></a>
## [Tinyapps.org 收录 Windows 和 Mac 上小于 1.44MB 的软件](https://tinyapps.org/) ⭐️ 6.0/10

Tinyapps.org 作为一个收录 Windows 和 Mac 上小于 1.44MB 软件的精选目录，在 Hacker News 上引发关注，展示了大量超轻量级应用。 该目录为软件极简主义和资源效率提供了宝贵视角，提醒开发者和用户强大的工具可以在严格的体积限制内构建。它也是软件必须装入单张软盘时代的历史档案。 1.44MB 的门槛对应高密度 3.5 英寸软盘的容量，这是 1990 年代常见的分发介质。该目录聚焦于 Windows 和 Mac 软件，社区成员指出早期 Blender 等经典应用曾符合这一限制。

hackernews · _mpn_ · Dec 27, 13:45 · [社区讨论](https://news.ycombinator.com/item?id=51073734)

**背景**: 在 1990 年代，软件通常通过容量为 1.44MB 的 3.5 英寸软盘分发，迫使开发者编写高度高效的代码。计算中的极简主义指的是设计使用尽可能少硬件和软件资源的系统，这在资源昂贵且有限的时期很常见。如今，轻量级软件因启动快和资源占用低而受到重视，Tinyapps.org 等项目延续了这一理念。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Floppy_disk">Floppy disk - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Minimalism_(computing)">Minimalism (computing) - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lightweight_software">Lightweight software - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者分享了怀旧轶事，包括在 1996-97 年运营一份通过 28.8Kbps 调制解调器下载小于 2MB 应用的共享软件通讯，以及回忆 Blender 3D 曾能装入 1.44MB 软盘。其他人还提到了相关资源，如 Arch Linux 维基的应用列表和九年前关于同一网站的 Hacker News 讨论。

**标签**: `#software-catalog`, `#lightweight-software`, `#retro-computing`, `#minimalism`, `#hacker-news`

---

<a id="item-14"></a>
## [新型粪便检测可检出 90%的结直肠癌病例](https://www.sciencedaily.com/releases/2026/12/261220230524.htm) ⭐️ 6.0/10

据 ScienceDaily 报道，一种新报告的粪便筛查检测可检出 90%的结直肠癌病例。这一结果引发了关于它与 Cologuard 等现有粪便检测以及筛查性结肠镜检查相比如何的讨论。 粪便检测降低了结直肠癌筛查的门槛，因为无需肠道准备即可在家完成，这对于早期发现后高度可治疗的疾病十分重要。然而，90%的检出率并未明显优于现有的多靶点粪便 DNA 检测，因此其实际影响取决于特异性和假阳性率。 该报道强调了 90%的敏感性数据，但并未明确证明其优于已广泛使用、敏感性约为 94%的 Cologuard。正如评论者所指出的，仅有检出敏感性并不完整，还需要特异性、阳性预测值或假阳性数据，而且粪便检测无法像结肠镜检查那样切除癌前息肉。

hackernews · brandonb · Dec 27, 18:46 · [社区讨论](https://news.ycombinator.com/item?id=51076855)

**背景**: 结直肠癌筛查手段包括结肠镜检查，它既能发现也能切除癌前息肉，以及 FIT 和 Cologuard 等多靶点粪便 DNA 检测等粪便检测。Cologuard 通过分析粪便中 KRAS、APC 等基因的 DNA 甲基化和基因突变来工作，而 FIT 则使用抗体测量粪便中的血红蛋白。粪便检测通常建议 45 岁及以上的平均风险成年人使用，模拟模型显示在依从性高的情况下结肠镜检查对降低癌症发病率和死亡率的效果最大。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.exactsciences.com/cancer-testing/cologuard-stool-test">Cologuard ® test | Exact Sciences</a></li>
<li><a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC10386850/">Stool-based screening tests for colorectal cancer - PMC</a></li>
<li><a href="https://www.gastroenterologyandhepatology.net/archives/september-2026/colonoscopy-vs-stool-based-testing-for-colorectal-cancer-detection/">Colonoscopy vs Stool-Based Testing for Colorectal Cancer ...</a></li>

</ul>
</details>

**社区讨论**: 评论者对 90%这一数字持怀疑态度，指出 Cologuard 的敏感性已在 94%左右，而且没有假阳性数据时检出率毫无意义。一些人认为结肠镜检查仍然更可取，因为它能在息肉癌变前将其切除，另一些人则称赞政府邮寄粪便检测盒是廉价且低门槛的政策。

**标签**: `#health-tech`, `#medical-diagnostics`, `#colorectal-cancer`, `#screening`, `#hacker-news`

---

<a id="item-15"></a>
## [Windows 3.1 源代码泄露到网上](https://www.osnews.com/story/147188/windows-3-1-source-code-leaked/) ⭐️ 6.0/10

据报道，1992 年 3 月发布的 Windows 3.1 原始 RTM 版本的源代码已泄露到网上，出现在 Internet Archive 上的一份旧 IBM OS/2 光盘镜像中。此次泄露包含核心操作系统文件和捆绑应用程序，至少已有两位程序员分享了构建和启动指南。 此次泄露为了解 20 世纪 90 年代初微软的工程实践以及帮助 Windows 成为主流平台的代码库提供了罕见而真实的视角，对复古计算爱好者、历史学家和研究操作系统设计的开发者来说是一份有价值的资料。它同时也再次引发了关于专有源代码泄露的安全和法律影响的常见讨论。 泄露的代码被描述为基本未经改动的 Build 103 代码树，据称还包含关于比尔·盖茨、加布·纽维尔和唐纳德·特朗普等人物的玩笑和八卦。由于这是微软的专有代码，尽管具有历史价值，其传播和使用在法律上仍存在争议。

hackernews · todsacerdoti · Dec 27, 16:58 · [社区讨论](https://news.ycombinator.com/item?id=51075782)

**背景**: Windows 3.1 于 1992 年 4 月 6 日发布，是 Windows 3.0 的继任者，和之前的版本一样运行在 MS-DOS 之上作为外壳程序。它引入了更好的系统稳定性、扩展的多媒体支持、TrueType 字体和工作组网络功能，并成为 Windows 95 之前使用最广泛的 Windows 版本之一。该系列在 1995 年被 Windows 95 取代。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Windows_3.1">Windows 3.1 - Wikipedia</a></li>
<li><a href="https://www.notebookcheck.net/Windows-3-1-source-code-leaks-on-the-Internet-Archive-via-an-old-IBM-OS-2-disc.1488345.0.html">Windows 3.1 source code leaks on the Internet Archive via an ...</a></li>
<li><a href="https://www.tomshardware.com/software/windows/34-year-old-windows-3-1-source-code-leaks-includes-jokes-about-donald-trumps-old-sex-scandals-bill-gates-and-gabe-newell-at-least-two-coders-have-already-shared-os-build-and-booting-guides">34-year-old Windows 3.1 source code leaks, includes jokes ...</a></li>

</ul>
</details>

**社区讨论**: 评论者更多是出于怀旧和好奇而非深入分析，有人指出大约 25 年前 Windows XP 和 Server 2003 的源代码也曾泄露，并已存档在 Internet Archive 上。还有人开玩笑说要把代码移植到 ESP32 微控制器上，并分享了相关讨论的链接。

**标签**: `#Windows 3.1`, `#source code leak`, `#retrocomputing`, `#operating systems`, `#history`

---

<a id="item-16"></a>
## [日本年度词汇“ギュラれる”：被 AI 抢走工作](https://www.nippon.com/en/articles/-/58275) ⭐️ 6.0/10

三省堂的编辑将“ギュラれる”选为年度词汇，该词由“奇点”（singularity）加上日语被动词尾构成，大意是“被奇点化”，即工作被 AI 取代。这一选择引发了关于 AI 导致劳动力 displaced 以及该词是否反映真实公众情绪的讨论。 这一选择凸显了 AI 导致的劳动力替代如何进入日本日常文化词汇，而日本正面临严重的劳动力短缺和人口下降。它也揭示了编辑评论与真实公众使用之间的差距，引发人们对媒体如何构建 AI 焦虑的思考。 该词是三省堂编辑的评选结果，而非真正流行的词汇，评论者指出他们在工作或社交场合从未听过这个词。小学馆的“新词流行语大奖”被提及为更能反映日本实际流行词汇的指标。

hackernews · DeepLogin · Dec 27, 09:16 · [社区讨论](https://news.ycombinator.com/item?id=51072023)

**背景**: 技术奇点指的是 AI 超越人类智能、导致文明发生快速且不可预测变化的理论场景。在日本，劳动力短缺与反移民情绪并存，AI 和机器人常被视为填补劳动力缺口的方案。“ギュラれる”这一新词反映了劳动者自身可能被此类系统取代的日益增长的焦虑。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Technological_singularity">Technological singularity - Wikipedia</a></li>
<li><a href="https://www.ibm.com/think/topics/technological-singularity">What is the technological singularity? - IBM</a></li>

</ul>
</details>

**社区讨论**: 评论者澄清“ギュラれる”是编辑偏爱的词而非流行词，有人表示在现实生活中从未听过。其他人对比了日本因劳动力短缺和低移民而拥抱 AI 替代劳动力的做法与印度截然不同的自动化动态，并对该词的含义表示难过。

**标签**: `#AI`, `#labor-market`, `#Japan`, `#linguistics`, `#automation`

---

<a id="item-17"></a>
## [Dither：面向创意编程的新语言](https://dither-lang.netlify.app/) ⭐️ 6.0/10

Dither 是一种专为创意编程设计的新编程语言，其主页提供了可直接在浏览器中编辑和运行的示例。它支持在 Windows、macOS、Linux 和 Web 上原生运行，具备自动变量类型推断功能，并可将代码直接编译为着色器。 专为创意编程打造的语言为艺术家和设计师提供了比通用语言更具表现力、更贴合需求的工具，有望降低计算艺术的入门门槛。其浏览器优先、可编译为着色器的设计，使其成为 Processing 和 p5.js 等成熟框架的现代替代方案。 Dither 可在 Windows、macOS、Linux 和 Web 上原生运行，其标准库在所有平台上均可使用。该语言可直接编译为着色器并自动推断变量类型，但根据现有信息，它与 Processing 和 p5.js 的具体差异尚不明确。

hackernews · droidjj · Dec 27, 03:57 · [社区讨论](https://news.ycombinator.com/item?id=51070142)

**背景**: 创意编程是指艺术家和设计师通过编写代码来生成视觉艺术、动画和交互体验的实践。Processing（基于 Java 的语言和环境）及其面向 Web 的 JavaScript 对应物 p5.js 是该领域最广泛使用的工具，二者共享相似的理念和语法。Dither 作为一门从零开始为创意工作构建的新语言进入这一生态，具备原生跨平台支持和着色器编译能力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://dither-lang.netlify.app/">dither -lang.netlify.app</a></li>
<li><a href="https://trcc.timrodenbroeker.de/p5-comparison/">Processing and p5.js compared - tim rodenbröker creative coding</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的评论者将其与 Processing 和 p5.js 进行比较，询问 Dither 有何独特之处，同时有人指出仓库中的文件似乎是手动编写的而非生成的。其他人则称赞了可在浏览器中编辑的示例，一位用户轻松地让树木示例“随风摇摆”，更广泛的讨论还涉及 LLM 是否会将编程商品化、使人类编程变成一种艺术形式。

**标签**: `#creative-coding`, `#programming-languages`, `#web-development`, `#processing`, `#hacker-news`

---

<a id="item-18"></a>
## [Alex Chan 用静态站点生成器自托管 Git 仓库](https://simonwillison.net/2026/Dec/27/git-repos-static/) ⭐️ 6.0/10

Alex Chan 将自己的公开 Git 项目从 GitHub 迁移出去，利用 Git 的哑 HTTP 协议在自有静态托管上提供只读仓库，并撰文介绍了这一做法，该文章被 Simon Willison 推荐。 这表明提供完整的 Git 远程仓库并不需要支持 Git 的服务器，为自托管者和开源维护者提供了一种廉价、低维护成本的方式来发布代码，而无需依赖 GitHub 之类的平台。 哑协议将仓库视为通过普通 HTTP 提供的一组静态文件，因此只支持只读访问，效率也不如需要 Git 感知的 CGI 或服务器模块的智能协议。

rss · Simon Willison · Dec 27, 12:25

**背景**: Git 可以通过两种基于 HTTP 的协议在仓库之间传输数据：较旧的“哑”协议只需要标准 HTTP 服务器，而“智能”协议需要支持 Git 的服务器组件。当通过 HTTP 以只读方式提供仓库时，哑协议通常是首选，因为客户端只是像获取其他静态内容一样抓取仓库文件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://git-scm.com/docs/http-protocol">Git - http-protocol Documentation</a></li>
<li><a href="https://git-scm.com/book/en/v2/Git-Internals-Transfer-Protocols">Git - Transfer Protocols</a></li>

</ul>
</details>

**标签**: `#git`, `#static-site-generator`, `#self-hosting`, `#open-source`, `#web-hosting`

---

<a id="item-19"></a>
## [编程代理降低了偿还技术债的成本](https://simonwillison.net/2026/Dec/27/hn-51072289/) ⭐️ 6.0/10

Simon Willison 在 Hacker News 上评论 Colin Percival 的访谈时表示，自从大量使用编程代理以来，他对技术债的容忍度大幅下降。他指出，诸如把某个方法重构为新类并同步更新测试、文档和所有调用点这类工作，现在只需一句提示词就能作为“支线任务”快速完成。 这一观察把技术债从“不得不做的时间权衡”重新定义为可以低成本外包的任务，可能改变团队在何时承担或偿还技术债上的决策方式。如果重构变成几分钟就能完成的支线任务，开发者或许能让代码库保持更整洁，从而降低长期维护成本。 Willison 的核心论点是：技术债的传统理由——以短期速度优势换取日后的偿还——在代理能够用一句提示词完成重构并同步更新测试、文档和所有受影响调用点、人类几分钟后审查结果的情况下，已经不再那么成立。这一观点只是一条简短评论而非深入分析，且未包含所链接访谈的上下文。

rss · Simon Willison · Dec 27, 10:05

**背景**: 技术债指在软件开发过程中因走捷径或做出次优设计决策而产生的未来成本，通常是为快速交付而有意做出的权衡。编程代理是能在软件开发生命周期各环节工作的 AI 代理，可完成代码生成、修改、测试、调试、文档编写和准备拉取请求等任务。AI 辅助开发能提升交付速度，但也带来质量风险，因此由谁审查和验证代理产出的重构结果就成为一个重要问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Technical_debt">Technical debt - Wikipedia</a></li>
<li><a href="https://www.snowflake.com/en/artificial-intelligence/agents/coding-agents/">Coding Agents: What They Are and How They Work | Snowflake</a></li>
<li><a href="https://en.wikipedia.org/wiki/AI-assisted_software_development">AI-assisted software development - Wikipedia</a></li>

</ul>
</details>

**标签**: `#technical-debt`, `#coding-agents`, `#AI-assisted-development`, `#software-engineering`, `#hacker-news`

---
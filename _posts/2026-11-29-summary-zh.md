---
layout: default
title: "Horizon Summary: 2026-11-29 (ZH)"
date: 2026-11-29
lang: zh
---

> From 19 items, 17 important content pieces were selected

---

1. [为何在欧盟法规下无法提供 1 欧元的电子邮箱](#item-1) ⭐️ 8.0/10
2. [论文利用中国剩余定理将 FP64 矩阵乘法分解为低精度运算](#item-2) ⭐️ 8.0/10
3. [MIT 密码学研讨会举办“理解 Anthropic 成果”专题讨论](#item-3) ⭐️ 7.0/10
4. [定期演练故障转移以确保可靠性](#item-4) ⭐️ 7.0/10
5. [TrojanMaxxing：通过权重空间编程一次性植入 VLM 后门](#item-5) ⭐️ 7.0/10
6. [近 20 亿凭证在未受保护的数据库中泄露](#item-6) ⭐️ 7.0/10
7. [Google Antigravity ACP 自定义代理每 token 消耗 4 倍配额](#item-7) ⭐️ 7.0/10
8. [研究发现家庭灰尘中含微塑料，新闻稿存在 1000 倍错误](#item-8) ⭐️ 7.0/10
9. [Borland DOS 编译器从其自身二进制文件重建](#item-9) ⭐️ 7.0/10
10. [四起联邦案件追踪到价值 9.74 亿美元的英伟达芯片走私至中国](#item-10) ⭐️ 7.0/10
11. [作者指控英伟达传播盗版书籍并与 Adobe 共享](#item-11) ⭐️ 7.0/10
12. [文章探讨构建主流形式化可验证语言的挑战](#item-12) ⭐️ 7.0/10
13. [超过一半的 WordPress 网站运行已终止支持的 PHP 版本，引发热议](#item-13) ⭐️ 7.0/10
14. [Unitree 展示人形机器人遥操作，延迟低至 80 毫秒](#item-14) ⭐️ 7.0/10
15. [Dynomight 第六篇“被低估的感恩理由”文章引发 HN 轻松讨论](#item-15) ⭐️ 6.0/10
16. [Kmart 顾客请注意：网站存档店内广播音乐](#item-16) ⭐️ 6.0/10
17. [1999 年案例：男子因改装电缆调制解调器入狱](#item-17) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [为何在欧盟法规下无法提供 1 欧元的电子邮箱](https://www.jannis.io/why-i-cant-sell-you-a-eur1-email-inbox/) ⭐️ 8.0/10

Jannis Fedoruk-Betschki 解释说他为小型出版商构建了一个 1 欧元的全欧洲电子邮箱，但无法出售，因为 NIS2 和各国电信法要求在 25 个欧盟国家注册。文章详细说明了 NIS2 如何将电子邮件服务视为电话网络，从而带来沉重的合规负担。 这突显了 NIS2 等欧盟法规如何为小企业和独立开发者制造重大障碍，可能抑制数字服务的创新。它影响到任何在欧盟提供电子通信服务的人，迫使他们应对复杂的跨境合规问题。 根据 NIS2，公共电子通信服务提供商必须在每个成员国注册，而德国的 TKÜV 要求在达到 1 万个账户时使用 SINA Box 进行合法拦截。由于电子废物法规，销售硬件也面临类似负担，需要在每个欧盟国家注册。

hackernews · amaccuish · Nov 29, 18:35 · [社区讨论](https://news.ycombinator.com/item?id=50690685)

**背景**: NIS2 是一项欧盟指令，旨在通过对 18 个行业的基本和重要实体施加网络安全要求来保护关键基础设施。它将范围扩大到包括电子邮件服务等数字提供商，要求它们满足严格的安全和报告义务。国家电信法，如德国的 TKÜV，增加了对合法拦截和数据保留的进一步要求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/NIS2_Directive">NIS2 Directive - Wikipedia</a></li>
<li><a href="https://digital-strategy.ec.europa.eu/en/policies/nis2-directive">NIS2 Directive: securing network and information systems</a></li>
<li><a href="https://www.jannis.io/why-i-cant-sell-you-a-eur1-email-inbox/">Why I can't sell you a €1 email inbox | Jannis Fedoruk-Betschki</a></li>

</ul>
</details>

**社区讨论**: 评论者讨论了对“公共电子通信服务”的法律解释，并指出电子邮件可能是博客的辅助功能，需要法律专业知识。他们还分享了类似合规负担的经验，例如德国的 TKÜV 要求在 1 万个账户时使用 SINA Box，以及电子废物法规迫使硬件销售在每个欧盟国家注册。

**标签**: `#email`, `#regulation`, `#EU`, `#NIS2`, `#compliance`

---

<a id="item-2"></a>
## [论文利用中国剩余定理将 FP64 矩阵乘法分解为低精度运算](https://arxiv.org/abs/2609.37693) ⭐️ 8.0/10

一篇新的 arXiv 论文提出了一种组合优化方法，利用模运算和中国剩余定理将 FP64 矩阵乘法分解为大量低精度运算（FP4、FP6、FP8、INT8），然后重新组装出精确结果。该工作直接针对现代 AI 专用 GPU 在高精度计算上吞吐量低的问题，这些 GPU 为低精度 AI 数学进行了优化。 如果得到验证，这种方法可以让科学计算工作负载在 FP64 硬件吞吐量严重受限的 AI GPU 上高效运行，从而可能减少对专用高精度硬件的依赖。这也与一个更广泛的讨论相关：低精度分解能否成为 AI 和科学计算共同的通用计算原语。 该方法将分解问题建模为组合优化问题，社区讨论指出论文似乎优化的是 GEMM 数量最少，而不是在所需精度下运行最快的方案。该方法依赖模运算和中国剩余定理，从低精度乘积中重建精确的 FP64 结果。

hackernews · peter_d_sherman · Nov 29, 06:58 · [社区讨论](https://news.ycombinator.com/item?id=50685643)

**背景**: 现代 AI GPU（如 NVIDIA 的 Blackwell 系列）专为 FP4、FP6、FP8 和 INT8 等低精度格式设计，这些格式足以用于神经网络推理和训练。相比之下，科学计算需要 FP64（双精度），但在这些 GPU 上其吞吐量仅为 FP32 的极小部分——据报道 NVIDIA 硬件上 FP64:FP32 的吞吐量比为 1:64。中国剩余定理是模算术中的一个经典结果，允许将计算拆分为若干较小模数的计算，然后唯一地重新组合。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Modular_arithmetic">Modular arithmetic - Wikipedia</a></li>
<li><a href="https://www.supercomputing.news/hpc/do-we-still-need-gpus-dongarra-hoefler-matsuoka">FP 64 Debate Ends in a Joint Paper: Do We Still Need GPUs ?</a></li>
<li><a href="https://www.researchgate.net/publication/361090990_Recovering_single_precision_accuracy_from_Tensor_Cores_while_surpassing_the_FP32_theoretical_peak_performance">(PDF) Recovering single precision accuracy from Tensor Cores while...</a></li>

</ul>
</details>

**社区讨论**: 评论者进行了实质性讨论：有人指出在现代 NVIDIA GPU 上，使用 FP32 的软件 FP64 实现可比硬件 FP64 快最多 4 倍，使用张量单元则更快。另一人质疑论文为何优化 GEMM 数量而非速度，还有一人推测基于神经元的数学可能并非最优，AI 可以搜索更好的函数集。

**标签**: `#numerical-precision`, `#GPU-computing`, `#scientific-computing`, `#matrix-multiplication`, `#AI-hardware`

---

<a id="item-3"></a>
## [MIT 密码学研讨会举办“理解 Anthropic 成果”专题讨论](https://github.com/zkpstandard/latticefrontier/commit/fc671dd0f4bb6ebe8156477cb852e426be9b2fe3) ⭐️ 7.0/10

MIT 密码学研讨会举办了一场题为“理解 Anthropic 成果”的专题讨论，在 Hacker News 上引发了 193 分、102 条评论的热议。该讨论时段是临时添加的，此前日程上标注为“待定”。 该讨论表明，密码学界正在认真对待近期 AI 辅助的数学成果——据称涉及一个未发布的 Anthropic 模型证明了 Aaronson–Ambainis 猜想。这反映出人们越来越关注 AI 如何加速理论突破，并对量子计算和密码分析产生影响。 从片段来看，“Anthropic 成果”的确切性质尚不清楚，但据报道，Scott Aaronson 等专家表示“除非你对密码系统感兴趣，否则这不是什么大事”。讨论表明，该成果可能是一种理论上的澄清，而非对现代密码学的实际破解。

hackernews · nettlin · Nov 29, 21:46 · [社区讨论](https://news.ycombinator.com/item?id=50692564)

**背景**: “Anthropic 成果”很可能指的是近期 AI 生成的数学证明，包括一个由未发布的 Anthropic 模型驱动的系统声称证明了 Aaronson–Ambainis 猜想。该猜想涉及量子计算与经典计算之间的关系，特别是量子查询算法能否被经典高效模拟。这类成果之所以引起密码学家的兴趣，是因为它们可能影响 RSA 等密码系统的安全假设。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.businessinsider.com/anthropic-quantum-computing-breakthrough-aaronson-ambainis-math-physics-psi-2026-11">Unreleased Anthropic Model Helps Solve Major... - Business Insider</a></li>
<li><a href="https://beincrypto.com/openai-anthropic-rsa-speculation-encryption-bitcoin/">Did OpenAI and Anthropic Just Break Encryption? What It Could...</a></li>

</ul>
</details>

**社区讨论**: 评论者大多对其实际意义持怀疑态度，一些人引用 Scott Aaronson 的话称“除非你对密码系统感兴趣，否则这不是什么大事”。其他人则争论该成果是否通过证明假设而巩固了现代密码学，还有少数人猜测 AI 辅助的量子计算威胁。

**标签**: `#cryptography`, `#quantum-computing`, `#theoretical-computer-science`, `#hacker-news`, `#research`

---

<a id="item-4"></a>
## [定期演练故障转移以确保可靠性](https://bencane.com/posts/2026-11-25-failover-often/) ⭐️ 7.0/10

一篇博客文章指出，故障转移机制只有经常演练才能可靠工作，并将这一实践与补丁纪律、摒弃将正常运行时间作为虚荣指标以及采用混沌工程联系起来。 这一建议具有现实意义，因为近期 AI 发现的 CVE 迫使许多团队面对一个问题：当他们需要打补丁和重启系统时，他们的高可用架构是否真的有效。将正常运行时间视为虚荣指标的组织可能无法进行必要的维护，而定期测试故障转移的组织则可以自信地打补丁，并在真实故障中快速恢复。 文章和社区讨论强调了实用技术，如滚动重启、将故障转移注入发布流程，以及混沌工程演练（如“失败星期五”），通过引入受控故障（延迟、连接断开、可用区中断）来验证可靠性。一个关键注意事项是管理层必须接受计划内停机进行维护，团队还应测试最坏情况（如拔掉电源线），以确保备份和恢复计划有效。

hackernews · madflojo · Nov 29, 17:02 · [社区讨论](https://news.ycombinator.com/item?id=50689816)

**背景**: 故障转移是一种高可用技术，当主组件发生故障时，备用组件自动接管，通常使用集群和健康检查。混沌工程是一门学科，通过受控方式故意引入故障，在弱点导致停机之前发现它们。正常运行时间（系统可操作的时间百分比）越来越被批评为虚荣指标，因为它可能掩盖糟糕的补丁和维护实践；而可用性（考虑计划内停机）通常是更好的衡量标准。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.geeksforgeeks.org/system-design/what-is-chaos-engineering/">What is Chaos Engineering ? - GeeksforGeeks</a></li>
<li><a href="https://aerospike.com/blog/understanding-failover-mechanisms/">Understanding Failover Mechanisms for High Availability ... | Aerospike</a></li>
<li><a href="https://www.logicmonitor.com/blog/uptime-vs-availability">What Is Uptime? Uptime vs. Availability Explained - LogicMonitor Key Availability and Uptime Metrics, Stats, and KPIs You ... AI Agent SLA Metrics: Why Uptime is Now a Vanity Metric Uptime vs. Availability: What’s the Difference and Why It Matters Availability Metrics Explained and How to Measure Uptime</a></li>

</ul>
</details>

**社区讨论**: 评论者强烈赞同，分享了关于滚动重启、定期启动新服务器以测试备份计划以及混沌工程实践（如 PagerDuty 的“失败星期五”）的轶事。多人强调正常运行时间是虚荣指标，害怕让系统离线表明演练不足，其中一人指出，如果你害怕做这件事，说明你做得不够频繁。

**标签**: `#reliability`, `#high-availability`, `#chaos-engineering`, `#operations`, `#incident-response`

---

<a id="item-5"></a>
## [TrojanMaxxing：通过权重空间编程一次性植入 VLM 后门](https://arxiv.org/abs/2611.27425) ⭐️ 7.0/10

一篇新的 arXiv 论文介绍了 TrojanMaxxing，该方法利用权重空间编程，无需传统训练循环或梯度下降，即可一次性向视觉语言模型（VLM）植入后门。该技术在 Hacker News 上引发了关于后门定义以及模型权重可信度的辩论。 这项工作凸显了一个日益严重的安全隐患：如果通用大语言模型能够直接编辑其他神经网络的权重来注入后门，那么开放模型的供应链将成为一个关键攻击面。这会影响所有部署 VLM 的用户，尤其是在安全敏感的应用中，并强调了对稳健的模型验证和信任框架的需求。 该方法利用 LLM 直接读写目标 VLM 的权重，绕过了基于梯度的训练。尽管论文声称实现了一次性后门植入，但评论者质疑这是否真正构成传统意义上的后门，因为它可能只是操纵模型对特定输入的响应，而非创建隐藏的触发-响应模式。

hackernews · hvp1621 · Nov 29, 17:12 · [社区讨论](https://news.ycombinator.com/item?id=50689903)

**背景**: 权重空间编程是一种新兴方法，通用大语言模型无需使用梯度下降或训练循环，即可解释并直接修改另一个神经网络的权重。视觉语言模型（VLM）将计算机视觉与大语言模型相结合，以处理图像和文本，先前的研究如 TrojVLM 已表明它们容易受到后门攻击。机器学习中的后门通常指一种隐藏行为，使模型在特定触发输入上表现异常，而在其他情况下表现正常。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Weight-space_programming">Weight-space programming - Wikipedia</a></li>
<li><a href="https://arxiv.org/abs/2611.17395">[2611.17395] Can LLMs Write Backdoors? An Empirical Security ...</a></li>
<li><a href="https://arxiv.org/abs/2409.19232">TrojVLM: Backdoor Attack Against Vision Language Models [2511.12149] AttackVLA: Benchmarking Adversarial and Backdoor ... TrojVLM: Backdoor Attack Against Vision Language Models GitHub - bin015/BackdoorVLM: BackdoorVLM: A Benchmark for ... TrojVLM: Backdoor Attack Against Vision Language Models TrojVLM: Backdoor Attack Against Vision Language Models GitHub - megaknight114/DropVLA: Backdoor training and ...</a></li>

</ul>
</details>

**社区讨论**: 评论者对该技术是否构成真正的后门表示怀疑，一些人认为无论如何都不应信任 VLM 处理攻击者控制的输入。其他人将 AI 模型比作程序二进制文件，指出不应运行不受信任的模型，并质疑这项工作的新颖性，指出改变数据就会改变处理方式。

**标签**: `#AI security`, `#backdoor attacks`, `#vision-language models`, `#weight-space programming`, `#adversarial ML`

---

<a id="item-6"></a>
## [近 20 亿凭证在未受保护的数据库中泄露](https://www.expressvpn.com/research/2billion-credentials-exposed) ⭐️ 7.0/10

安全研究员 Jeremiah Fowler 发现了一个可公开访问的数据库，其中包含近 20 亿条凭证，包括密码、会话令牌、Cookie 和电子邮件登录信息，这些数据被整理在 8,471 个文件夹中，账户信息以明文形式存储。ExpressVPN 的研究报告指出，该数据集可能是非法市场的聚合数据，也可能是一个被暴露的合法研究数据库，并且包含数千个.Tor 洋葱地址。 这一大规模凭证泄露显著增加了撞库攻击的风险，攻击者利用窃取的用户名-密码对来入侵其他服务上的账户，影响任何重复使用密码的人。它还凸显了数据库保护不当的危险，以及需要更好的泄露通知和缓解措施。 该数据库不包含有关其所有者或管理者的信息，而.Tor 洋葱地址的存在表明可能与犯罪活动有关。ExpressVPN 指出，这些数据可能来自多个先前泄露事件的聚合，目前尚不清楚受影响用户是否已收到通知。

hackernews · basilgohar · Nov 29, 17:26 · [社区讨论](https://news.ycombinator.com/item?id=50690043)

**背景**: 撞库是一种网络攻击，攻击者利用从数据泄露中窃取的用户名-密码对，通过大规模自动化登录请求，未经授权访问其他系统上的用户账户。这种攻击利用了密码重用，因为许多人在多个服务上使用相同的凭证。密码管理器可以通过为每个账户生成和存储唯一且复杂的密码来帮助降低风险，而像 Have I Been Pwned 这样的泄露通知服务允许用户检查其凭证是否已被暴露。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.expressvpn.com/research/2billion-credentials-exposed">2 Billion Credentials Exposed in Massive Database Leak</a></li>
<li><a href="https://cybernews.com/security/supersized-dataset-2-billion-records-exposed/">2 Billion Records Exposed in Massive Credential Leak | Cybernews</a></li>
<li><a href="https://en.wikipedia.org/wiki/Credential_stuffing">Credential stuffing - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者讨论了该数据集是否可以索引到 Have I Been Pwned (HIBP)中，以帮助用户检查其凭证是否被暴露。一些人分享了个人设置，如 Syncthing + KeePass 用于自托管密码管理，而其他人则询问如何将数据添加到自己的数据库中，并提到了 Wired 和 UpGuard 报道的相关泄露事件。

**标签**: `#security`, `#data-breach`, `#credentials`, `#privacy`, `#password-managers`

---

<a id="item-7"></a>
## [Google Antigravity ACP 自定义代理每 token 消耗 4 倍配额](https://github.com/google-antigravity/antigravity-cli/issues/1890) ⭐️ 7.0/10

一份 GitHub issue（google-antigravity/antigravity-cli#1890）报告称，通过 `agy acp --agent` 命令使用自定义代理时，每 token 消耗的 Gemini 配额是默认代理的四倍，该现象在 Antigravity CLI 1.5.16 和 1.5.17 版本的消费者 OAuth 计划中被观察到。 该问题在 Hacker News 上引发了更广泛的讨论（579 分，291 条评论），涉及 Google 不透明的配额限制、静默账户封禁和产品频繁变动，引发了对平台信任和开发者体验的担忧，尤其是那些依赖 Google AI 服务的用户。 该错误报告指出，4 倍配额消耗适用于任何命名的自定义代理，甚至是 Neon 或 Hydrogen 等简单子代理，社区成员还指出，当系统提示包含某些触发词时，Antigravity 会返回 HTTP 429 错误，表明可能存在有意限制。

hackernews · bloopernova · Nov 29, 10:46 · [社区讨论](https://news.ycombinator.com/item?id=50686688)

**背景**: Google Antigravity 是一个编码代理平台，支持 Agent Client Protocol (ACP)，这是一种开放标准，允许 AI 代理与 Zed、JetBrains IDE 和 Xcode 等代码编辑器通信。Antigravity 中的自定义代理允许开发者定义专门的子代理，但平台实行带有冷却和上限的每周配额，可能导致意外锁定。ACP 集成旨在实现灵活的代理使用，但用户报告称配额政策削弱了其实用性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/google-antigravity/antigravity-cli/issues/1890">[Bug]: agy acp --agent consumes 4x Gemini quota ...</a></li>
<li><a href="https://antigravity.google/docs/cli/acp/">Agent Client Protocol (ACP) - Antigravity CLI | Google ...</a></li>
<li><a href="https://agentpedia.codes/blog/antigravity-weekly-quota-cooldown-explained">Antigravity Weekly Quotas Explained: Cooldowns & Resets (2026)</a></li>

</ul>
</details>

**社区讨论**: 评论者对 Google 不透明的限流和账户封禁风险表示不满，一些人报告称特定系统提示词会触发 HTTP 429 错误，另一些人则因担心失去 Google 账户而完全避免使用 Gemini。普遍观点是，Google 的产品频繁变动和缺乏客户支持使其成为不可靠的平台，不适合进行探索性开发，从而将用户推向 Anthropic、OpenRouter 和 Cerebras 等替代方案。

**标签**: `#Google Antigravity`, `#API quotas`, `#developer experience`, `#platform trust`, `#AI services`

---

<a id="item-8"></a>
## [研究发现家庭灰尘中含微塑料，新闻稿存在 1000 倍错误](https://idw-online.de/en/news881452) ⭐️ 7.0/10

一项新研究报告称家庭灰尘中存在微塑料，但随附的新闻稿在暴露量估算上存在 1000 倍的错误。评论者指出，35 微克/平方米/天大约相当于每年 13 毫克，而非新闻稿中所说的 13 克。 这一新闻既凸显了人们对日常环境中微塑料暴露的日益担忧，也强调了准确科学传播的重要性。此类错误可能扭曲公众对风险的认知，并削弱对环境健康研究的信任。 新闻稿中的错误——混淆毫克与克——对于任何解读该研究暴露量估算的人来说都是一个重要警示。此外，正如评论者所指出的，关于微塑料造成广泛危害的证据仍然有限且存在争议。

hackernews · randycupertino · Nov 29, 17:48 · [社区讨论](https://news.ycombinator.com/item?id=50690267)

**背景**: 微塑料是尺寸小于 5 毫米的微小塑料颗粒，来源于较大塑料物品的分解或作为微珠被制造出来。它们在环境中无处不在，包括家庭灰尘中，人类主要通过摄入和吸入暴露。虽然关于健康影响的研究仍在进行中，但一些研究提示其可能与生殖、消化和呼吸系统危害有关。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://med.stanford.edu/news/insights/2025/01/microplastics-in-body-polluted-tiny-plastic-fragments.html">Microplastics and our health: What the science says</a></li>
<li><a href="https://en.wikipedia.org/wiki/Microplastics_and_human_health">Microplastics and human health - Wikipedia</a></li>
<li><a href="https://www.britannica.com/technology/microplastic">Microplastics | Definition, Properties, & Plastic Pollution | Britannica</a></li>

</ul>
</details>

**社区讨论**: 评论者对危害证据表示怀疑，其中一人指出缺乏广泛证据证明一般性危害或确认的作用机制。其他人则强调了在消费者层面减少塑料暴露的困难，指出水和空气污染等系统性问题，并感叹 100%棉质衣物的稀缺。

**标签**: `#microplastics`, `#environmental health`, `#science communication`, `#consumer products`, `#hackernews`

---

<a id="item-9"></a>
## [Borland DOS 编译器从其自身二进制文件重建](https://github.com/abedegno/borland-reborn) ⭐️ 7.0/10

一个名为 borland-reborn 的 GitHub 项目从已发布的 Borland DOS 编译器可执行文件中恢复了源代码，使得恢复出的 C 和汇编代码能用原始 Borland 工具链逐字节重建每个可执行文件。 这种逐字节精确的重建为针对这些编译器生成的二进制文件进行逆向工程和反编译提供了宝贵参考，并保存了一段原本不透明的计算历史。 该项目使用原始 Borland 工具链实现了逐字节可重现性，这比通常的反编译器输出提供了更强的保证，后者往往会丢失变量名、注释和类型信息。

hackernews · frostbyte7 · Nov 29, 12:51 · [社区讨论](https://news.ycombinator.com/item?id=50687448)

**背景**: Borland 是一家重要的软件公司，以其面向 MS-DOS 和 Windows 的 Turbo Pascal、Turbo C 和 Borland C++ 编译器和 IDE 而闻名。反编译是将可执行文件转换回高级源代码的过程，但由于编译过程会丢弃变量名和注释等信息，通常无法精确恢复。该项目更进一步，重建出的源代码可以编译回完全相同的二进制文件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/abedegno/borland-reborn">GitHub - abedegno/borland-reborn: Borland's DOS compilers ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Borland_C++">Borland C++ - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Decompilation">Decompilation</a></li>

</ul>
</details>

**社区讨论**: 评论者分享了相关的 Turbo Pascal 反汇编项目和一个类似的针对 MSVC 的反编译工具，同时有人质疑源代码重建的实际效用，因为它与原始反编译器输出相似。其他人回忆了使用 Borland 编译器的怀旧经历，一位评论者还链接了一个受 Turbo Pascal/Basic 启发的基于 Web 的编辑器。

**标签**: `#reverse-engineering`, `#compilers`, `#retrocomputing`, `#Borland`, `#decompilation`

---

<a id="item-10"></a>
## [四起联邦案件追踪到价值 9.74 亿美元的英伟达芯片走私至中国](https://ailately.com/articles/chip-smuggling-route-to-china) ⭐️ 7.0/10

根据调查报道，四起联邦案件追踪到价值近 9.74 亿美元的英伟达芯片和服务器被非法走私到中国。这些案件凸显了美国出口管制执法中的漏洞，并引发了关于美中科技政策和供应链风险的辩论。 这些案件揭示了尽管美国实施了严格的出口管制，先进半导体仍继续流入中国，引发了对执法有效性以及走私技术可能被用于军事或战略目的的担忧。它们还凸显了全球半导体行业中更广泛的地缘政治紧张局势和供应链脆弱性。 9.74 亿美元这一数字跨越多年，相对于英伟达 1150 亿美元的季度收入来说较小，表明走私仅占总销售额的一小部分。案件涉及英伟达芯片和服务器，但现有内容未披露具体型号和目的地。

hackernews · ryanedennis · Nov 29, 18:28 · [社区讨论](https://news.ycombinator.com/item?id=50690625)

**背景**: 美国出口管制限制向中国销售先进 AI 芯片（如英伟达的高性能 GPU），以防止其用于军事应用并保持技术优势。工业与安全局（BIS）负责执行这些法规，但走私网络经常利用转运路线规避限制。英伟达的芯片对 AI 发展至关重要，因此尽管有法律禁止，仍备受追捧。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bis.gov/OEE">Office of Export Enforcement (OEE) - Bureau of Industry and ...</a></li>
<li><a href="https://www.imd.org/ibyimd/geopolitics/the-long-way-to-china-what-chip-smuggling-reveals-about-trade-today/">Semiconductor export controls: What chip smuggling reveals ...</a></li>
<li><a href="https://www.csis.org/analysis/mapping-chip-smuggling-pipeline-and-improving-export-control-compliance">Mapping the Chip Smuggling Pipeline and Improving Export ...</a></li>

</ul>
</details>

**社区讨论**: 评论者提供了多种视角：一些人指出 10 亿美元相对于英伟达 1150 亿美元的季度收入来说很小，另一些人质疑禁止向中国出售芯片的理由，还有一些人强调了中国可能通过稀土矿物或台湾相关风险进行报复。少数人认为中国出于安全考虑可能并不想要英伟达芯片，而其他人则争论美国是否在科技竞争中获胜。

**标签**: `#export-controls`, `#nvidia`, `#semiconductors`, `#us-china-relations`, `#supply-chain`

---

<a id="item-11"></a>
## [作者指控英伟达传播盗版书籍并与 Adobe 共享](https://torrentfreak.com/nvidia-seeded-pirated-books-and-shared-them-with-adobe-authors-allege/) ⭐️ 7.0/10

作者们提交了一份修订后的起诉书，指控英伟达使用 aria2c 和 put.io 等工具从 Anna's Archive 和 LibGen 等影子图书馆下载盗版书籍，并通过 BitTorrent 做种传播这些文件，还与 Adobe 共享。 这起诉讼是继 Anthropic 15 亿美元和解之后日益增多的 AI 版权诉讼浪潮的一部分，并提出了关于数据来源以及像 Adobe 这样可能接收了盗版数据的下游用户责任的新问题。 起诉书具体指控英伟达在下载过程中向第三方上传了盗版书籍文件的片段，并对完整文件做种，尽管英伟达采取了一些措施限制做种；该案凸显了在构建训练数据集时使用 BitTorrent 和云存储服务的情况。

hackernews · DeepLogin · Nov 29, 16:24 · [社区讨论](https://news.ycombinator.com/item?id=50689389)

**背景**: Anna's Archive、Library Genesis 和 Z-Library 等影子图书馆是在线存储库，通常未经授权便免费提供受版权保护的书籍和学术论文。AI 公司因使用此类数据训练大型语言模型而面临众多诉讼，而最近 Anthropic 同意向作者支付 15 亿美元的和解协议鼓励了更多索赔。本案审查英伟达下载和共享盗版书籍是否构成版权侵权，以及像 Adobe 这样的公司是否应对使用来源可疑的数据承担责任。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Shadow_libraries">Shadow libraries</a></li>
<li><a href="https://apnews.com/article/ai-anthropic-copyright-settlement-claude-books-bartz-74b140444023898aeba8579b6e9f0d63">Judge approves a $1.5B Anthropic settlement over pirated ...</a></li>
<li><a href="https://ailawsuittracker.com/issues/training-data-copyright/">AI Training Data & Copyright (2026): The Rulings</a></li>

</ul>
</details>

**社区讨论**: 评论者指出，在 Anthropic 和解之后，许多使用 LibGen 的 AI 公司现在正被起诉，一些人质疑 Adobe 的“合法 LLM”数据来源，暗示可能存在“数据洗白”问题。其他人则争论为何拥有书籍扫描能力的谷歌没有最好的模型，暗示数据访问优势。

**标签**: `#ai-copyright`, `#legal`, `#training-data`, `#nvidia`, `#piracy`

---

<a id="item-12"></a>
## [文章探讨构建主流形式化可验证语言的挑战](https://danilafe.com/blog/verifiable_language/) ⭐️ 7.0/10

Danila Fedorin 的一篇新博客文章分析了创建具有形式化验证能力的主流编程语言的设计和采用挑战，并在 Hacker News 上引发了 59 条评论的讨论。 形式化验证可以显著提高软件可靠性，但将其集成到主流语言中仍然困难；这篇文章和社区辩论突出了权衡以及 Lean 和 SPARK 等现有替代方案。 文章讨论了数学与编程之间的概念鸿沟，对可复用引理和库的需求，并提到 Lean、SPARK 和依赖类型系统等现有工具作为潜在基础。

hackernews · mpweiher · Nov 29, 11:37 · [社区讨论](https://news.ycombinator.com/item?id=50687017)

**背景**: 形式化验证是使用数学方法证明系统满足规范的过程。依赖类型允许类型依赖于值，从而实现更具表现力的规范，而 Lean 和 SPARK 等语言已经提供了验证能力，但并非主流。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Formal_verification">Formal verification - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Dependent_type">Dependent type - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Formal_methods">Formal methods - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者争论是否需要新的可验证语言，一些人认为 Lean 的网络效应和现有引理使其成为强有力的候选，而另一些人则指出编程与数学之间的概念差异，并提到 SPARK 是一个被忽视的替代方案。

**标签**: `#formal-verification`, `#programming-languages`, `#type-systems`, `#language-design`, `#hacker-news`

---

<a id="item-13"></a>
## [超过一半的 WordPress 网站运行已终止支持的 PHP 版本，引发热议](https://adamgreenough.net/blog/wordpress-php-versions/) ⭐️ 7.0/10

一篇博客文章和 Hacker News 上的讨论揭示，超过 50%的 WordPress 网站运行的 PHP 版本已在 1 月份达到生命周期终止（EOL），这意味着它们不再从 PHP 项目获得安全更新。 这种对不受支持 PHP 的广泛使用给网络的大部分带来了重大安全风险，因为 EOL PHP 版本中的新漏洞将不会得到修补，可能使数百万网站面临攻击。 虽然 PHP 项目在两年活跃支持和一年安全修复后正式终止支持，但像 RHEL 和 Ubuntu 这样的 Linux 发行版通常会回溯安全补丁五到十年，而且 WordPress 的向后兼容性和自动更新可以减轻一些风险，但插件和主题的兼容性问题常常阻碍 PHP 升级。

hackernews · xadz · Nov 29, 01:14 · [社区讨论](https://news.ycombinator.com/item?id=50683972)

**背景**: PHP 是一种广泛使用的服务器端脚本语言，为 WordPress 提供动力，而 WordPress 运行在超过 40%的网站上。PHP 项目每年发布一个新的主要版本，并提供两年的活跃支持和额外一年的安全支持，之后版本被视为生命周期终止，不再接收更新，包括安全修复。许多 WordPress 网站由于插件和主题的兼容性问题，在共享主机上运行较旧的 PHP 版本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.php.net/supported-versions.php">Supported Versions - PHP</a></li>
<li><a href="https://alskyline.com/blogs/php-support-timeline-2026-2029">PHP support timeline 2026-2029 - alskyline.com</a></li>
<li><a href="https://access.redhat.com/solutions/3321431">Information about PHP support and security patches for end-of ...</a></li>

</ul>
</details>

**社区讨论**: 评论者讨论了真实风险，指出 Linux 发行版会回溯安全修复多年，因此 PHP 项目的 EOL 不一定意味着立即的危险。其他人强调，WordPress 关于无需技术专长的承诺正因插件/主题兼容性问题而崩溃，而且特定的 PHP 弃用（如 PHP 8.2 中的动态属性）造成了升级障碍，迫使开发者向客户收取升级费用。

**标签**: `#WordPress`, `#PHP`, `#security`, `#web hosting`, `#end-of-life`

---

<a id="item-14"></a>
## [Unitree 展示人形机器人遥操作，延迟低至 80 毫秒](https://x.com/UnitreeRobotics/status/2126265784045584442) ⭐️ 7.0/10

Unitree 发布了 Embodied Avatar V3.0 Guardian 全身遥操作系统，操作员可实时控制其 G1 人形机器人，端到端延迟低至 80 毫秒，动作同步率最高达 99.8%。演示中，机器人实时模仿了穿戴体感传感器和手指追踪手套的操作员做出的拳击动作甚至空翻。 这一里程碑表明实时具身替身控制正变得实用，有望加速模仿学习的数据收集，并为远程作业、娱乐和危险环境等新应用铺平道路。这也使 Unitree 在竞争激烈的人形机器人遥操作领域占据一席之地，与其他低延迟方案同台竞技。 该系统提供运动模式（延迟 80 毫秒，同步率 99.5%）和标准模式（延迟 100 毫秒，同步率 99.8%）。该演示是宣传视频而非同行评审研究，延迟数据为公司声称，未经独立验证。

telegram · ai_newz · Nov 29, 18:38

**背景**: 遥操作允许人类操作员远程控制机器人，而低延迟对于需要精确时序的任务（如拳击或操作）至关重要。动捕服和手指追踪手套捕捉操作员的动作，然后映射到人形机器人上。Unitree 的 G1 是一款面向研发的全尺寸人形机器人，Guardian 系统是其 Embodied Avatar 遥操作平台的第三代产品。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.robotlar.org/en/guide/unitree-embodied-avatar-v3-guardian-rehberi">Unitree Embodied Avatar V3.0 Guardian: Full-Body Teleoperation</a></li>
<li><a href="https://therobotdaily.com/unitree-guardian-v3-teleoperation">Unitree's Guardian V3.0 Copies a Human Operator in 80 ...</a></li>
<li><a href="https://www.youtube.com/watch?v=QfGNLCojRvM">Unitree Embodied Avatar V3.0 Guardian - YouTube Unitree's Guardian V3.0 Copies a Human Operator in 80 ... Unitree's Guardian V3.0 Hits 80ms Humanoid Teleoperation Unitree G1 Teleoperation Hits 80ms Latency with V3.0 Guardian Unitree Embodied Avatar V3.0 Guardian Lets an Operator… Unitree Guardian V3 0 Humanoid Robot Control at 80ms</a></li>

</ul>
</details>

**标签**: `#robotics`, `#humanoid-robots`, `#teleoperation`, `#low-latency`, `#Unitree`

---

<a id="item-15"></a>
## [Dynomight 第六篇“被低估的感恩理由”文章引发 HN 轻松讨论](https://dynomight.net/thanks-6/) ⭐️ 6.0/10

Dynomight 发布了“被低估的感恩理由”系列第六篇，这篇反思性文章列举了诸如历史二氧化碳水平和人体比例等被忽视的积极事物。该文章登上了 Hacker News 首页，获得 104 分和 36 条评论。 该系列文章因对日常现象提供深思熟虑且新颖的视角而深受读者喜爱，鼓励人们欣赏那些常被视作理所当然的事物。它在 Hacker News 上的受欢迎程度表明，在快节奏的科技新闻中，人们对反思性、非紧急内容仍有需求。 文章讨论了大气二氧化碳浓度从工业化前的 200–280 ppm 上升到今天的 432 ppm，并思考这是否影响认知，尽管仔细测试显示效果不明确。文章还指出人类的身高和宽度大于长度，这是关于身体比例的一个奇特观察。

hackernews · Curiositry · Nov 29, 18:03 · [社区讨论](https://news.ycombinator.com/item?id=50690404)

**背景**: Dynomight 是一位匿名博主，以撰写关于科学、统计学和理性主义相关主题的文章而闻名。“被低估的感恩理由”系列是一个年度传统，他会列出看似平凡或被忽视但值得欣赏的事实。二氧化碳水平指大气中的二氧化碳浓度，是气候变化的关键驱动因素，而身体比例是进化生物学中的常见话题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bbc.com/news/articles/c9w15nggj58o">What is climate change ? A really simple guide</a></li>
<li><a href="https://www.britannica.com/science/climate-change">Climate change | Definition, Causes, Effects, & Facts | Britannica</a></li>

</ul>
</details>

**社区讨论**: 评论者很喜欢这篇文章，有人称这是他们每年最爱读的内容，还有人分享了相关的历史歌曲。一些人提到了幽默的误解，比如最初以为“VI”指的是 vi 文本编辑器，还有一位评论者通过指出与其他哺乳动物的相似性，质疑人体比例观察的新颖性。

**标签**: `#essay`, `#science`, `#reflection`, `#hackernews`, `#misc`

---

<a id="item-16"></a>
## [Kmart 顾客请注意：网站存档店内广播音乐](https://www.attentionshoppers.net/) ⭐️ 6.0/10

一个名为 Attention Shoppers 的网站上线，收集了 Kmart 在 1973 年至 1992 年间播放的 33 盘店内广播磁带，并从 Internet Archive 流媒体播放。该项目在 Hacker News 上出现，引发了 151 条评论的讨论，涉及 Muzak、零售声音设计和怀旧情绪。 该档案保存了一段很大程度上未被记录的零售和音乐历史，展示了在数据驱动的播放列表成为标准之前，店内音频是如何被策划的。它还凸显了人们对氛围音乐和功能性音乐作为文化产物的日益增长的兴趣，吸引了音乐人、历史学家和怀旧消费者。 这些磁带最初从 Tape-Athon 和 Tower Sound 租赁，包含轻音乐和“蓝灯特价”等公告，由一位 1989 年至 1999 年在 Kmart 工作的前员工数字化。该合集从 Internet Archive 流媒体播放，使原始磁带录音对公众开放。

hackernews · ChrisArchitect · Nov 29, 02:24 · [社区讨论](https://news.ycombinator.com/item?id=50684400)

**背景**: Muzak 是一个品牌名称，已成为电梯、商店和其他公共场所播放的背景音乐的代名词，通常以流行歌曲的轻音乐编曲为特色。在前数字时代，像 Kmart 这样的零售商使用租赁的磁带或开盘带系统来提供连续的音乐和促销公告，这种做法在很大程度上已被集中式数字音频系统和数据驱动的播放列表所取代。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.attentionshoppers.net/">Attention Kmart shoppers — in-store tapes, 1973–1992</a></li>
<li><a href="https://archive.org/details/KmartOctober1989">Kmart October 1989 : Tape-A-Thon - Archive.org</a></li>
<li><a href="https://en.wikipedia.org/wiki/Elevator_music">Elevator music - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者对这些老广告相比现代广播广告的平静、放松品质表示赞赏，有人建议将此类流媒体用于个人通知。其他人讨论了店内音乐从品味驱动到数据驱动的转变，一位 Z 世代评论者赞扬了 Muzak 的音乐性，尽管缺乏署名的编曲者。一位音乐人还指出，自 2016 年以来存在一个采样这些磁带的“微型场景”。

**标签**: `#music`, `#archives`, `#retail`, `#culture`, `#hacker-news`

---

<a id="item-17"></a>
## [1999 年案例：男子因改装电缆调制解调器入狱](http://telecom.csail.mit.edu/judy-sammel.html) ⭐️ 6.0/10

一篇 1999 年的报道描述了一名男子因改装电缆调制解调器而被判入狱，凸显了早期有线电视安全及法律手段。该故事在最近的讨论中重新浮出水面，社区成员分享了技术和法律方面的见解。 此案说明了早期有线电视系统黑客行为面临的严厉法律后果，并揭示了有线电视公司为保护收入而采取的激进策略。它为当今关于数字权利和安全研究的辩论提供了历史教训。 改装可能涉及绕过信号滤波器或解码器，以免费获取付费频道。此案强调了回应法律通知的重要性，因为忽视它们可能导致缺席判决或逮捕令。

hackernews · romania1 · Nov 29, 08:37 · [社区讨论](https://news.ycombinator.com/item?id=50686078)

**背景**: 在 20 世纪 90 年代末，有线电视和早期电缆调制解调器系统使用模拟滤波器和加扰技术来控制对付费服务的访问。用户有时会改装设备以绕过这些限制，导致与运营商的猫鼠游戏。像《数字千年版权法》（DMCA）这样的法律框架开始塑造执法格局。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cisco.com/c/en/us/support/docs/broadband-cable/data-over-cable-service-interface-specifications-docsis/12198-docsis-bpi.html">DOCSIS 1.0 Baseline Privacy on the Cisco CMTS - Cisco</a></li>
<li><a href="https://web.archive.org/web/20060414083422/http://www.securityfocus.com/news/7977">Cable modem hackers conquer the co-ax</a></li>

</ul>
</details>

**社区讨论**: 评论者分享了用于阻断回传信号的高通滤波器的技术细节，并批评了有线电视公司的激进策略，例如未经同意更换滤波器。他们还强调了忽视法庭通知的法律风险，并回忆了早期电缆调制解调器的经历。

**标签**: `#cable modems`, `#hacking`, `#legal`, `#history`, `#networking`

---
---
layout: default
title: "Horizon Summary: 2026-11-29 (EN)"
date: 2026-11-29
lang: en
---

> From 19 items, 17 important content pieces were selected

---

1. [Why a €1 email inbox is impossible under EU regulations](#item-1) ⭐️ 8.0/10
2. [Paper Uses Chinese Remainder Theorem to Decompose FP64 Matmuls into Low-Precision Ops](#item-2) ⭐️ 8.0/10
3. [MIT cryptography workshop hosts panel on 'Understanding the Anthropic results'](#item-3) ⭐️ 7.0/10
4. [Regularly Exercise Failover to Ensure Reliability](#item-4) ⭐️ 7.0/10
5. [TrojanMaxxing: One-shot VLM backdoors via weight-space programming](#item-5) ⭐️ 7.0/10
6. [Nearly 2 billion credentials exposed in unsecured database](#item-6) ⭐️ 7.0/10
7. [Google Antigravity ACP custom-agent consumes 4x quota per token](#item-7) ⭐️ 7.0/10
8. [Study finds microplastics in household dust, press release contains 1000x error](#item-8) ⭐️ 7.0/10
9. [Borland's DOS compilers rebuilt from their own binaries](#item-9) ⭐️ 7.0/10
10. [Four federal cases trace $974M in Nvidia chips smuggled to China](#item-10) ⭐️ 7.0/10
11. [Authors Accuse Nvidia of Seeding Pirated Books and Sharing with Adobe](#item-11) ⭐️ 7.0/10
12. [Essay explores challenges of building a mainstream formally verifiable language](#item-12) ⭐️ 7.0/10
13. [Over Half of WordPress Sites Run End-of-Life PHP, Sparking Debate](#item-13) ⭐️ 7.0/10
14. [Unitree demonstrates humanoid teleoperation with 80ms latency](#item-14) ⭐️ 7.0/10
15. [Dynomight's Sixth 'Underrated Reasons to Be Thankful' Essay Sparks Lighthearted HN Chat](#item-15) ⭐️ 6.0/10
16. [Attention Kmart Shoppers: Website Archives In-Store PA Music](#item-16) ⭐️ 6.0/10
17. [1999 Case: Man Jailed for Modifying Cable Modem](#item-17) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Why a €1 email inbox is impossible under EU regulations](https://www.jannis.io/why-i-cant-sell-you-a-eur1-email-inbox/) ⭐️ 8.0/10

Jannis Fedoruk-Betschki explains that he built a €1 fully European email inbox for small publishers but cannot sell it because NIS2 and national telecom laws would require registering in 25 EU countries. The article details how NIS2 treats email services like phone networks, imposing heavy compliance burdens. This highlights how EU regulations like NIS2 create significant barriers for small businesses and indie developers, potentially stifling innovation in digital services. It affects anyone offering electronic communications services in the EU, forcing them to navigate complex cross-border compliance. Under NIS2, providers of publicly available electronic communications services must register in each member state, and Germany's TKÜV requires a SINA Box for lawful interception once reaching 10,000 accounts. Similar burdens apply to selling hardware due to e-waste laws, requiring registration in every EU country.

hackernews · amaccuish · Nov 29, 18:35 · [Discussion](https://news.ycombinator.com/item?id=50690685)

**Background**: NIS2 is an EU directive aimed at protecting critical infrastructure by imposing cybersecurity requirements on essential and important entities across 18 sectors. It expands the scope to include digital providers like email services, requiring them to meet strict security and reporting obligations. National telecom laws, such as Germany's TKÜV, add further requirements for lawful interception and data retention.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/NIS2_Directive">NIS2 Directive - Wikipedia</a></li>
<li><a href="https://digital-strategy.ec.europa.eu/en/policies/nis2-directive">NIS2 Directive: securing network and information systems</a></li>
<li><a href="https://www.jannis.io/why-i-cant-sell-you-a-eur1-email-inbox/">Why I can't sell you a €1 email inbox | Jannis Fedoruk-Betschki</a></li>

</ul>
</details>

**Discussion**: Commenters debate the legal interpretation of 'publicly available electronic communications services' and note that email may be ancillary to a blog, requiring legal expertise. They also share experiences with similar compliance burdens, such as Germany's TKÜV requiring a SINA Box at 10,000 accounts and e-waste laws forcing registration in every EU country for hardware sales.

**Tags**: `#email`, `#regulation`, `#EU`, `#NIS2`, `#compliance`

---

<a id="item-2"></a>
## [Paper Uses Chinese Remainder Theorem to Decompose FP64 Matmuls into Low-Precision Ops](https://arxiv.org/abs/2609.37693) ⭐️ 8.0/10

A new arXiv paper proposes a combinatorial optimization method that decomposes FP64 matrix multiplications into many low-precision operations (FP4, FP6, FP8, INT8) using modular arithmetic and the Chinese Remainder Theorem, then reassembles the exact result. The work directly targets the poor FP64 throughput of modern AI-focused GPUs, which are optimized for low-precision AI math. If validated, this approach could let scientific computing workloads run efficiently on AI GPUs that otherwise have severely limited FP64 hardware throughput, potentially reducing reliance on specialized high-precision hardware. It also connects to a broader debate about whether low-precision decomposition can serve as a common computational primitive across AI and scientific computing. The method frames the decomposition as a combinatorial optimization problem, and community discussion notes that the paper appears to optimize for the fewest number of GEMMs rather than for the fastest-running ones at the required precision. The approach relies on modular arithmetic and the Chinese Remainder Theorem to reconstruct exact FP64 results from low-precision products.

hackernews · peter_d_sherman · Nov 29, 06:58 · [Discussion](https://news.ycombinator.com/item?id=50685643)

**Background**: Modern AI GPUs such as NVIDIA's Blackwell series are designed for low-precision formats like FP4, FP6, FP8, and INT8, which are sufficient for neural network inference and training. In contrast, FP64 (double precision) is needed for scientific computing but runs at a tiny fraction of FP32 throughput on these GPUs—reportedly a 1:64 FP64:FP32 ratio on NVIDIA hardware. The Chinese Remainder Theorem is a classical result in modular arithmetic that allows a computation to be split into several smaller-modulus computations and then uniquely recombined.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Modular_arithmetic">Modular arithmetic - Wikipedia</a></li>
<li><a href="https://www.supercomputing.news/hpc/do-we-still-need-gpus-dongarra-hoefler-matsuoka">FP 64 Debate Ends in a Joint Paper: Do We Still Need GPUs ?</a></li>
<li><a href="https://www.researchgate.net/publication/361090990_Recovering_single_precision_accuracy_from_Tensor_Cores_while_surpassing_the_FP32_theoretical_peak_performance">(PDF) Recovering single precision accuracy from Tensor Cores while...</a></li>

</ul>
</details>

**Discussion**: Commenters engaged substantively: one noted that on modern NVIDIA GPUs a software FP64 implementation using FP32 can be up to 4x faster than hardware FP64, and even faster using tensor units. Another questioned why the paper optimizes for fewer GEMMs rather than faster ones, while a third speculated that neuron-based math may not be optimal and that AI could search for better function sets.

**Tags**: `#numerical-precision`, `#GPU-computing`, `#scientific-computing`, `#matrix-multiplication`, `#AI-hardware`

---

<a id="item-3"></a>
## [MIT cryptography workshop hosts panel on 'Understanding the Anthropic results'](https://github.com/zkpstandard/latticefrontier/commit/fc671dd0f4bb6ebe8156477cb852e426be9b2fe3) ⭐️ 7.0/10

An MIT cryptography workshop featured a panel titled 'Understanding the Anthropic results', which sparked a Hacker News discussion with 193 points and 102 comments. The panel was added to the schedule at the last minute, as the slot was previously listed as 'To Be Announced'. The panel signals that recent AI-assisted mathematical results—reportedly involving an unreleased Anthropic model proving the Aaronson–Ambainis conjecture—are being taken seriously by the cryptography community. It reflects growing interest in how AI might accelerate theoretical breakthroughs with implications for quantum computing and cryptanalysis. The exact nature of the 'Anthropic results' remains unclear from the snippet, but experts like Scott Aaronson have reportedly said it is 'not a big deal unless you're interested in cryptosystems'. The discussion suggests the result may be a theoretical clarification rather than a practical break of modern cryptography.

hackernews · nettlin · Nov 29, 21:46 · [Discussion](https://news.ycombinator.com/item?id=50692564)

**Background**: The 'Anthropic results' likely refer to recent AI-generated mathematical proofs, including a claimed proof of the Aaronson–Ambainis conjecture by a system powered by an unreleased Anthropic model. This conjecture concerns the relationship between quantum and classical computation, specifically whether quantum query algorithms can be efficiently simulated classically. Such results are of interest to cryptographers because they could impact the security assumptions underlying RSA and other cryptosystems.

<details><summary>References</summary>
<ul>
<li><a href="https://www.businessinsider.com/anthropic-quantum-computing-breakthrough-aaronson-ambainis-math-physics-psi-2026-11">Unreleased Anthropic Model Helps Solve Major... - Business Insider</a></li>
<li><a href="https://beincrypto.com/openai-anthropic-rsa-speculation-encryption-bitcoin/">Did OpenAI and Anthropic Just Break Encryption? What It Could...</a></li>

</ul>
</details>

**Discussion**: Commenters are largely skeptical of the practical significance, with some quoting Scott Aaronson that it's 'not a big deal unless you're interested in cryptosystems'. Others debate whether the result strengthens modern cryptography by proving assumptions, while a few speculate about AI-assisted quantum computing threats.

**Tags**: `#cryptography`, `#quantum-computing`, `#theoretical-computer-science`, `#hacker-news`, `#research`

---

<a id="item-4"></a>
## [Regularly Exercise Failover to Ensure Reliability](https://bencane.com/posts/2026-11-25-failover-often/) ⭐️ 7.0/10

A blog post argues that failover mechanisms only work reliably if they are exercised frequently, tying this practice to patching discipline, rejecting uptime as a vanity metric, and adopting chaos engineering. This advice is timely because recent AI-discovered CVEs have forced many teams to confront whether their high-availability setups actually work when they need to patch and reboot systems. Organizations that treat uptime as a vanity metric risk being unable to perform necessary maintenance, while those that regularly test failover can patch confidently and recover quickly from real incidents. The post and community discussion highlight practical techniques such as rolling reboots, injecting failover into the release process, and chaos engineering exercises like Failure Fridays that introduce controlled failures (latency, dropped connections, AZ outages) to validate reliability. A key caveat is that management must accept planned downtime for maintenance, and teams should also test worst-case scenarios like pulling the power cord to ensure backups and recovery plans work.

hackernews · madflojo · Nov 29, 17:02 · [Discussion](https://news.ycombinator.com/item?id=50689816)

**Background**: Failover is a high-availability technique where a standby component automatically takes over when the primary fails, often using clustering and health checks. Chaos engineering is the discipline of intentionally introducing failures in a controlled manner to uncover weaknesses before they cause outages. Uptime, the percentage of time a system is operational, is increasingly criticized as a vanity metric because it can hide poor patching and maintenance practices; availability, which accounts for planned downtime, is often a better measure.

<details><summary>References</summary>
<ul>
<li><a href="https://www.geeksforgeeks.org/system-design/what-is-chaos-engineering/">What is Chaos Engineering ? - GeeksforGeeks</a></li>
<li><a href="https://aerospike.com/blog/understanding-failover-mechanisms/">Understanding Failover Mechanisms for High Availability ... | Aerospike</a></li>
<li><a href="https://www.logicmonitor.com/blog/uptime-vs-availability">What Is Uptime? Uptime vs. Availability Explained - LogicMonitor Key Availability and Uptime Metrics, Stats, and KPIs You ... AI Agent SLA Metrics: Why Uptime is Now a Vanity Metric Uptime vs. Availability: What’s the Difference and Why It Matters Availability Metrics Explained and How to Measure Uptime</a></li>

</ul>
</details>

**Discussion**: Commenters strongly agreed, sharing anecdotes about rolling reboots, regularly spinning up new servers to test backup plans, and chaos engineering practices like PagerDuty's Failure Fridays. Several emphasized that uptime is a vanity metric and that fear of taking systems offline indicates insufficient practice, with one noting that if you're afraid to do it, you're not doing it often enough.

**Tags**: `#reliability`, `#high-availability`, `#chaos-engineering`, `#operations`, `#incident-response`

---

<a id="item-5"></a>
## [TrojanMaxxing: One-shot VLM backdoors via weight-space programming](https://arxiv.org/abs/2611.27425) ⭐️ 7.0/10

A new arXiv paper introduces TrojanMaxxing, a method that uses weight-space programming to implant backdoors into vision-language models (VLMs) with a single shot, without traditional training loops or gradient descent. The technique has sparked debate on Hacker News about what constitutes a backdoor and how much trust should be placed in model weights. This work highlights a growing security concern: if general-purpose LLMs can directly edit the weights of other neural networks to inject backdoors, the supply chain for open models becomes a critical attack surface. It affects anyone deploying VLMs, especially in security-sensitive applications, and underscores the need for robust model verification and trust frameworks. The method leverages an LLM to read and write the weights of a target VLM directly, bypassing gradient-based training. While the paper claims one-shot backdooring, commenters question whether this truly constitutes a backdoor in the traditional sense, as it may simply manipulate the model's response to specific inputs rather than creating a hidden trigger-response pattern.

hackernews · hvp1621 · Nov 29, 17:12 · [Discussion](https://news.ycombinator.com/item?id=50689903)

**Background**: Weight-space programming is an emerging approach where a general-purpose LLM interprets and directly modifies the weights of another neural network without using gradient descent or a training loop. Vision-language models (VLMs) integrate computer vision with large language models to process both images and text, and prior research like TrojVLM has shown they are vulnerable to backdoor attacks. A backdoor in machine learning typically refers to a hidden behavior that causes the model to misbehave on specific trigger inputs while performing normally otherwise.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Weight-space_programming">Weight-space programming - Wikipedia</a></li>
<li><a href="https://arxiv.org/abs/2611.17395">[2611.17395] Can LLMs Write Backdoors? An Empirical Security ...</a></li>
<li><a href="https://arxiv.org/abs/2409.19232">TrojVLM: Backdoor Attack Against Vision Language Models [2511.12149] AttackVLA: Benchmarking Adversarial and Backdoor ... TrojVLM: Backdoor Attack Against Vision Language Models GitHub - bin015/BackdoorVLM: BackdoorVLM: A Benchmark for ... TrojVLM: Backdoor Attack Against Vision Language Models TrojVLM: Backdoor Attack Against Vision Language Models GitHub - megaknight114/DropVLA: Backdoor training and ...</a></li>

</ul>
</details>

**Discussion**: Commenters expressed skepticism about whether the technique constitutes a true backdoor, with some arguing that VLMs should never be trusted with attacker-controlled input anyway. Others compared AI models to program binaries, stating that untrusted models should not be run, and questioned the novelty of the work, noting that changing data changes processing.

**Tags**: `#AI security`, `#backdoor attacks`, `#vision-language models`, `#weight-space programming`, `#adversarial ML`

---

<a id="item-6"></a>
## [Nearly 2 billion credentials exposed in unsecured database](https://www.expressvpn.com/research/2billion-credentials-exposed) ⭐️ 7.0/10

Security researcher Jeremiah Fowler discovered a publicly accessible database containing nearly 2 billion credentials, including passwords, session tokens, cookies, and email logins, organized into 8,471 folders with plaintext account information. ExpressVPN's research report suggests the dataset may have been an illicit marketplace aggregation or a legitimate research database left exposed, and it included thousands of .Tor onion addresses. This massive credential leak significantly raises the risk of credential stuffing attacks, where attackers use stolen username-password pairs to breach accounts on other services, affecting anyone who reuses passwords. It also highlights the dangers of improperly secured databases and the need for better breach notification and mitigation practices. The database contained no information about its owner or manager, and the presence of .Tor onion addresses suggests links to criminal activity. ExpressVPN notes that the data may have been aggregated from multiple previous breaches, and it is unclear whether affected users have been notified.

hackernews · basilgohar · Nov 29, 17:26 · [Discussion](https://news.ycombinator.com/item?id=50690043)

**Background**: Credential stuffing is a type of cyberattack where attackers use stolen username-password pairs from data breaches to gain unauthorized access to user accounts on other systems through large-scale automated login requests. This attack exploits password reuse, as many people use the same credentials across multiple services. Password managers can help mitigate the risk by generating and storing unique, complex passwords for each account, and breach notification services like Have I Been Pwned allow users to check if their credentials have been exposed.

<details><summary>References</summary>
<ul>
<li><a href="https://www.expressvpn.com/research/2billion-credentials-exposed">2 Billion Credentials Exposed in Massive Database Leak</a></li>
<li><a href="https://cybernews.com/security/supersized-dataset-2-billion-records-exposed/">2 Billion Records Exposed in Massive Credential Leak | Cybernews</a></li>
<li><a href="https://en.wikipedia.org/wiki/Credential_stuffing">Credential stuffing - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters discussed whether the dataset could be indexed in Have I Been Pwned (HIBP) to help users check if their credentials were exposed. Some shared personal setups like Syncthing + KeePass for self-hosted password management, while others asked how to add the data to their own databases and pointed to related leaks reported by Wired and UpGuard.

**Tags**: `#security`, `#data-breach`, `#credentials`, `#privacy`, `#password-managers`

---

<a id="item-7"></a>
## [Google Antigravity ACP custom-agent consumes 4x quota per token](https://github.com/google-antigravity/antigravity-cli/issues/1890) ⭐️ 7.0/10

A GitHub issue (google-antigravity/antigravity-cli#1890) reports that using a custom agent via the `agy acp --agent` command consumes four times the Gemini quota per token compared to the default agent, with the behavior observed in Antigravity CLI versions 1.5.16 and 1.5.17 on a consumer OAuth plan. This issue has sparked a broader Hacker News discussion (579 points, 291 comments) about Google's opaque quota throttling, silent account bans, and product churn, raising concerns about platform trust and developer experience for those relying on Google's AI services. The bug report specifies that the 4x quota consumption occurs with any named custom agent, even simple sub-agents like Neon or Hydrogen, and community members note that Antigravity also returns HTTP 429 errors when system prompts contain certain trigger words, suggesting intentional throttling.

hackernews · bloopernova · Nov 29, 10:46 · [Discussion](https://news.ycombinator.com/item?id=50686688)

**Background**: Google Antigravity is a coding agent platform that supports the Agent Client Protocol (ACP), an open standard allowing AI agents to communicate with code editors like Zed, JetBrains IDEs, and Xcode. Custom agents in Antigravity let developers define specialized sub-agents, but the platform enforces weekly quotas with cooldowns and caps, which can lead to unexpected lockouts. The ACP integration is meant to enable flexible agent use, but users report that quota policies undermine its practicality.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/google-antigravity/antigravity-cli/issues/1890">[Bug]: agy acp --agent consumes 4x Gemini quota ...</a></li>
<li><a href="https://antigravity.google/docs/cli/acp/">Agent Client Protocol (ACP) - Antigravity CLI | Google ...</a></li>
<li><a href="https://agentpedia.codes/blog/antigravity-weekly-quota-cooldown-explained">Antigravity Weekly Quotas Explained: Cooldowns & Resets (2026)</a></li>

</ul>
</details>

**Discussion**: Commenters express frustration with Google's opaque throttling and account-ban risks, with some reporting HTTP 429 errors triggered by specific system prompt words and others avoiding Gemini entirely due to fear of losing their Google accounts. A common sentiment is that Google's product churn and lack of customer support make it an unreliable platform for adventurous development, pushing users toward alternatives like Anthropic, OpenRouter, and Cerebras.

**Tags**: `#Google Antigravity`, `#API quotas`, `#developer experience`, `#platform trust`, `#AI services`

---

<a id="item-8"></a>
## [Study finds microplastics in household dust, press release contains 1000x error](https://idw-online.de/en/news881452) ⭐️ 7.0/10

A new study reports the presence of microplastics in household dust, but the accompanying press release contains a factor-of-1000 error in its exposure estimate. Commenters noted that 35 mcg/m²/day is roughly 13 mg per year, not 13 g as stated. This news highlights both the growing concern about microplastic exposure in everyday environments and the importance of accurate science communication. Such errors can distort public perception of risk and undermine trust in environmental health research. The error in the press release—confusing milligrams with grams—is a significant caveat for anyone interpreting the study's exposure estimates. Additionally, the evidence for broad harm from microplastics remains limited and debated, as commenters pointed out.

hackernews · randycupertino · Nov 29, 17:48 · [Discussion](https://news.ycombinator.com/item?id=50690267)

**Background**: Microplastics are tiny plastic particles less than 5 mm in size that come from the breakdown of larger plastic items or are manufactured as microbeads. They are ubiquitous in the environment, including in household dust, and human exposure occurs primarily through ingestion and inhalation. While research into health effects is ongoing, some studies suggest potential links to reproductive, digestive, and respiratory harm.

<details><summary>References</summary>
<ul>
<li><a href="https://med.stanford.edu/news/insights/2025/01/microplastics-in-body-polluted-tiny-plastic-fragments.html">Microplastics and our health: What the science says</a></li>
<li><a href="https://en.wikipedia.org/wiki/Microplastics_and_human_health">Microplastics and human health - Wikipedia</a></li>
<li><a href="https://www.britannica.com/technology/microplastic">Microplastics | Definition, Properties, & Plastic Pollution | Britannica</a></li>

</ul>
</details>

**Discussion**: Commenters expressed skepticism about the evidence for harm, with one noting a lack of broad evidence for general harm or confirmed mechanisms. Others highlighted the difficulty of reducing plastic exposure at the consumer level, pointing to systemic issues like contaminated water and air, and lamented the scarcity of 100% cotton clothing.

**Tags**: `#microplastics`, `#environmental health`, `#science communication`, `#consumer products`, `#hackernews`

---

<a id="item-9"></a>
## [Borland's DOS compilers rebuilt from their own binaries](https://github.com/abedegno/borland-reborn) ⭐️ 7.0/10

A GitHub project called borland-reborn has recovered the source code of classic Borland DOS compilers from their published executables, such that the recovered C and assembly rebuild each executable byte-for-byte with the original Borland toolchain. This byte-exact reconstruction provides a valuable reference for reverse-engineering and decompilation efforts targeting binaries produced by these compilers, and it preserves a piece of computing history that would otherwise remain opaque. The project achieves byte-for-byte reproducibility using the original Borland toolchain, which is a stronger guarantee than typical decompiler output that often loses variable names, comments, and type information.

hackernews · frostbyte7 · Nov 29, 12:51 · [Discussion](https://news.ycombinator.com/item?id=50687448)

**Background**: Borland was a major software company known for its Turbo Pascal, Turbo C, and Borland C++ compilers and IDEs for MS-DOS and Windows. Decompilation is the process of translating an executable back into high-level source code, but because compilation discards information like variable names and comments, exact recovery is usually impossible. This project goes further by reconstructing source that compiles back to the identical binary.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/abedegno/borland-reborn">GitHub - abedegno/borland-reborn: Borland's DOS compilers ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Borland_C++">Borland C++ - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Decompilation">Decompilation</a></li>

</ul>
</details>

**Discussion**: Commenters shared related disassembly projects for Turbo Pascal and a similar MSVC-focused decompilation tool, while some questioned the practical utility of source reconstruction given its similarity to raw decompiler output. Others recalled nostalgic experiences with Borland compilers, and one commenter linked a web-based editor inspired by Turbo Pascal/Basic.

**Tags**: `#reverse-engineering`, `#compilers`, `#retrocomputing`, `#Borland`, `#decompilation`

---

<a id="item-10"></a>
## [Four federal cases trace $974M in Nvidia chips smuggled to China](https://ailately.com/articles/chip-smuggling-route-to-china) ⭐️ 7.0/10

Four federal cases have traced nearly $974 million worth of Nvidia chips and servers that were illegally smuggled to China, according to investigative reporting. The cases highlight gaps in U.S. export control enforcement and have sparked debate over U.S.-China tech policy and supply chain risks. The cases reveal how advanced semiconductors continue to reach China despite strict U.S. export controls, raising concerns about the effectiveness of enforcement and the potential military or strategic use of the smuggled technology. They also underscore broader geopolitical tensions and supply chain vulnerabilities in the global semiconductor industry. The $974 million figure spans multiple years and is small relative to Nvidia's quarterly revenue of $115 billion, suggesting the smuggling represents a fraction of total sales. The cases involve Nvidia chips and servers, but specific models and destinations were not disclosed in the available content.

hackernews · ryanedennis · Nov 29, 18:28 · [Discussion](https://news.ycombinator.com/item?id=50690625)

**Background**: U.S. export controls restrict the sale of advanced AI chips, such as Nvidia's high-performance GPUs, to China to prevent their use in military applications and maintain technological advantage. The Bureau of Industry and Security (BIS) enforces these regulations, but smuggling networks often exploit transshipment routes to evade restrictions. Nvidia's chips are critical for AI development, making them highly sought after despite legal prohibitions.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bis.gov/OEE">Office of Export Enforcement (OEE) - Bureau of Industry and ...</a></li>
<li><a href="https://www.imd.org/ibyimd/geopolitics/the-long-way-to-china-what-chip-smuggling-reveals-about-trade-today/">Semiconductor export controls: What chip smuggling reveals ...</a></li>
<li><a href="https://www.csis.org/analysis/mapping-chip-smuggling-pipeline-and-improving-export-control-compliance">Mapping the Chip Smuggling Pipeline and Improving Export ...</a></li>

</ul>
</details>

**Discussion**: Commenters offered diverse perspectives: some noted the $1B is small compared to Nvidia's $115B quarterly revenue, others questioned the rationale behind banning chip sales to China, and some highlighted potential retaliation through rare earth minerals or Taiwan-related risks. A few suggested that China itself may not want Nvidia chips due to security concerns, while others debated whether the U.S. is winning the tech competition.

**Tags**: `#export-controls`, `#nvidia`, `#semiconductors`, `#us-china-relations`, `#supply-chain`

---

<a id="item-11"></a>
## [Authors Accuse Nvidia of Seeding Pirated Books and Sharing with Adobe](https://torrentfreak.com/nvidia-seeded-pirated-books-and-shared-them-with-adobe-authors-allege/) ⭐️ 7.0/10

Authors have filed an amended complaint alleging that Nvidia downloaded pirated books from shadow libraries like Anna's Archive and LibGen using tools such as aria2c and put.io, and that Nvidia seeded these files via BitTorrent and shared them with Adobe. This lawsuit is part of a growing wave of AI copyright litigation following the $1.5 billion Anthropic settlement, and it raises novel questions about data provenance and liability for downstream users like Adobe who may have received pirated data. The complaint specifically alleges that Nvidia uploaded pieces of pirated book files to third parties during the download process and also seeded complete files, though Nvidia took some steps to limit seeding; the case highlights the use of BitTorrent and cloud storage services in assembling training datasets.

hackernews · DeepLogin · Nov 29, 16:24 · [Discussion](https://news.ycombinator.com/item?id=50689389)

**Background**: Shadow libraries such as Anna's Archive, Library Genesis, and Z-Library are online repositories that provide free access to copyrighted books and academic papers, often without authorization. AI companies have faced numerous lawsuits over using such data to train large language models, and the recent Anthropic settlement, in which the company agreed to pay $1.5 billion to authors, has encouraged further claims. This case examines whether Nvidia's downloading and sharing of pirated books constitutes copyright infringement and whether companies like Adobe can be held liable for using data obtained from questionable sources.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Shadow_libraries">Shadow libraries</a></li>
<li><a href="https://apnews.com/article/ai-anthropic-copyright-settlement-claude-books-bartz-74b140444023898aeba8579b6e9f0d63">Judge approves a $1.5B Anthropic settlement over pirated ...</a></li>
<li><a href="https://ailawsuittracker.com/issues/training-data-copyright/">AI Training Data & Copyright (2026): The Rulings</a></li>

</ul>
</details>

**Discussion**: Commenters noted that after the Anthropic settlement, many AI companies that used LibGen are now being sued, and some questioned where Adobe's 'legal LLM' obtained its data, suggesting potential 'data whitewashing' issues. Others debated why Google, with its book-scanning capability, doesn't have the best model, implying data access advantages.

**Tags**: `#ai-copyright`, `#legal`, `#training-data`, `#nvidia`, `#piracy`

---

<a id="item-12"></a>
## [Essay explores challenges of building a mainstream formally verifiable language](https://danilafe.com/blog/verifiable_language/) ⭐️ 7.0/10

A new blog post by Danila Fedorin analyzes the design and adoption challenges of creating a mainstream programming language with formal verification capabilities, sparking a 59-comment Hacker News discussion. Formal verification could dramatically improve software reliability, but integrating it into mainstream languages remains difficult; this essay and the community debate highlight the tradeoffs and existing alternatives like Lean and SPARK. The essay discusses the conceptual gap between math and programming, the need for reusable lemmas and libraries, and mentions existing tools such as Lean, SPARK, and dependent type systems as potential foundations.

hackernews · mpweiher · Nov 29, 11:37 · [Discussion](https://news.ycombinator.com/item?id=50687017)

**Background**: Formal verification is the process of using mathematical methods to prove that a system satisfies a specification. Dependent types allow types to depend on values, enabling more expressive specifications, and languages like Lean and SPARK already provide verification capabilities but are not mainstream.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Formal_verification">Formal verification - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Dependent_type">Dependent type - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Formal_methods">Formal methods - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters debated whether new verifiable languages are needed, with some arguing Lean's network effects and existing lemmas make it a strong candidate, while others noted the conceptual difference between programming and math and mentioned SPARK as an overlooked alternative.

**Tags**: `#formal-verification`, `#programming-languages`, `#type-systems`, `#language-design`, `#hacker-news`

---

<a id="item-13"></a>
## [Over Half of WordPress Sites Run End-of-Life PHP, Sparking Debate](https://adamgreenough.net/blog/wordpress-php-versions/) ⭐️ 7.0/10

A blog post and Hacker News discussion reveal that more than 50% of WordPress sites are running PHP versions that reached end-of-life (EOL) by January, meaning they no longer receive security updates from the PHP project. This widespread use of unsupported PHP poses significant security risks for a large portion of the web, as new vulnerabilities in EOL PHP versions will not be patched, potentially exposing millions of sites to attacks. While the PHP project officially ends support after two years of active support and one year of security fixes, Linux distributions like RHEL and Ubuntu often backport security patches for five to ten years, and WordPress's backward compatibility and auto-updates can mitigate some risks but plugin and theme compatibility issues often hinder PHP upgrades.

hackernews · xadz · Nov 29, 01:14 · [Discussion](https://news.ycombinator.com/item?id=50683972)

**Background**: PHP is a widely-used server-side scripting language that powers WordPress, which runs over 40% of all websites. The PHP project releases a new major version annually and provides active support for two years and security support for one additional year, after which versions are considered end-of-life and no longer receive updates, including security fixes. Many WordPress sites run on shared hosting with older PHP versions due to compatibility concerns with plugins and themes.

<details><summary>References</summary>
<ul>
<li><a href="https://www.php.net/supported-versions.php">Supported Versions - PHP</a></li>
<li><a href="https://alskyline.com/blogs/php-support-timeline-2026-2029">PHP support timeline 2026-2029 - alskyline.com</a></li>
<li><a href="https://access.redhat.com/solutions/3321431">Information about PHP support and security patches for end-of ...</a></li>

</ul>
</details>

**Discussion**: Commenters debated the real risks, noting that Linux distributions backport security fixes for years, so the PHP project's EOL doesn't necessarily mean immediate danger. Others highlighted that WordPress's promise of no technical expertise needed is crumbling due to plugin/theme compatibility issues, and specific PHP deprecations (like dynamic properties in PHP 8.2) create upgrade hurdles, forcing developers to charge clients for upgrades.

**Tags**: `#WordPress`, `#PHP`, `#security`, `#web hosting`, `#end-of-life`

---

<a id="item-14"></a>
## [Unitree demonstrates humanoid teleoperation with 80ms latency](https://x.com/UnitreeRobotics/status/2126265784045584442) ⭐️ 7.0/10

Unitree unveiled Embodied Avatar V3.0 Guardian, a full-body teleoperation system that lets an operator control its G1 humanoid robot in real time, achieving as low as 80ms end-to-end latency and up to 99.8% motion synchronization. The demo shows the robot mirroring boxing moves and even a flip performed by a human operator wearing body sensors and finger-tracking gloves. This milestone shows that real-time embodied avatar control is becoming practical, which could accelerate data collection for imitation learning and enable new applications in remote work, entertainment, and hazardous environments. It also positions Unitree in the competitive humanoid teleoperation space alongside other low-latency solutions. The system offers a Motion Mode with 80ms latency and 99.5% synchronization, and a standard mode with 100ms latency and 99.8% synchronization. The demo is a promotional video rather than a peer-reviewed study, and the latency figures are company claims without independent verification.

telegram · ai_newz · Nov 29, 18:38

**Background**: Teleoperation allows a human operator to control a robot remotely, and low latency is critical for tasks requiring precise timing, such as boxing or manipulation. Motion capture suits and finger-tracking gloves capture the operator's movements, which are then mapped to the humanoid robot. Unitree's G1 is a full-size humanoid robot designed for research and development, and the Guardian system is the third generation of its Embodied Avatar teleoperation platform.

<details><summary>References</summary>
<ul>
<li><a href="https://www.robotlar.org/en/guide/unitree-embodied-avatar-v3-guardian-rehberi">Unitree Embodied Avatar V3.0 Guardian: Full-Body Teleoperation</a></li>
<li><a href="https://therobotdaily.com/unitree-guardian-v3-teleoperation">Unitree's Guardian V3.0 Copies a Human Operator in 80 ...</a></li>
<li><a href="https://www.youtube.com/watch?v=QfGNLCojRvM">Unitree Embodied Avatar V3.0 Guardian - YouTube Unitree's Guardian V3.0 Copies a Human Operator in 80 ... Unitree's Guardian V3.0 Hits 80ms Humanoid Teleoperation Unitree G1 Teleoperation Hits 80ms Latency with V3.0 Guardian Unitree Embodied Avatar V3.0 Guardian Lets an Operator… Unitree Guardian V3 0 Humanoid Robot Control at 80ms</a></li>

</ul>
</details>

**Tags**: `#robotics`, `#humanoid-robots`, `#teleoperation`, `#low-latency`, `#Unitree`

---

<a id="item-15"></a>
## [Dynomight's Sixth 'Underrated Reasons to Be Thankful' Essay Sparks Lighthearted HN Chat](https://dynomight.net/thanks-6/) ⭐️ 6.0/10

Dynomight published the sixth installment of his 'Underrated Reasons to Be Thankful' series, a reflective essay that highlights overlooked positives such as historical CO₂ levels and human body proportions. The post reached the front page of Hacker News, earning 104 points and 36 comments. The essay series is beloved by readers for offering thoughtful, novel perspectives on everyday phenomena, encouraging appreciation for things often taken for granted. Its popularity on Hacker News shows a demand for reflective, non-urgent content amid fast-paced tech news. The post discusses how atmospheric CO₂ has risen from pre-industrial levels of 200–280 ppm to 432 ppm today, and muses on whether this affects cognition, though careful tests show unclear effects. It also notes that humans are wider and taller than they are long, a quirky observation about body proportions.

hackernews · Curiositry · Nov 29, 18:03 · [Discussion](https://news.ycombinator.com/item?id=50690404)

**Background**: Dynomight is a pseudonymous blogger known for essays on science, statistics, and rationalist-adjacent topics. The 'Underrated Reasons to Be Thankful' series is an annual tradition where he lists seemingly mundane or overlooked facts that deserve appreciation. CO₂ levels refer to atmospheric carbon dioxide concentration, a key driver of climate change, while body proportions are a common topic in evolutionary biology.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bbc.com/news/articles/c9w15nggj58o">What is climate change ? A really simple guide</a></li>
<li><a href="https://www.britannica.com/science/climate-change">Climate change | Definition, Causes, Effects, & Facts | Britannica</a></li>

</ul>
</details>

**Discussion**: Commenters enjoyed the post, with one calling it their favorite annual read and another sharing a historical song reference. A few noted humorous misunderstandings, such as initially thinking 'VI' referred to the vi text editor, and one commenter questioned the novelty of the human body proportion observation by pointing out similarities with other mammals.

**Tags**: `#essay`, `#science`, `#reflection`, `#hackernews`, `#misc`

---

<a id="item-16"></a>
## [Attention Kmart Shoppers: Website Archives In-Store PA Music](https://www.attentionshoppers.net/) ⭐️ 6.0/10

A website called Attention Shoppers has launched, collecting 33 in-store PA tapes that Kmart played between 1973 and 1992, streamed from the Internet Archive. The project surfaced on Hacker News, where it sparked a 151-comment discussion about Muzak, retail sound design, and nostalgia. The archive preserves a largely undocumented slice of retail and music history, showing how in-store audio was curated before data-driven playlists became standard. It also highlights a growing interest in ambient and functional music as cultural artifacts, appealing to musicians, historians, and nostalgia-minded consumers. The tapes, originally leased from Tape-Athon and Tower Sound, include easy-listening music and announcements such as the 'Blue Light Special,' and were digitized by a former Kmart employee who worked there from 1989 to 1999. The collection is streamed from the Internet Archive, making the original cassette recordings accessible to the public.

hackernews · ChrisArchitect · Nov 29, 02:24 · [Discussion](https://news.ycombinator.com/item?id=50684400)

**Background**: Muzak is a brand name that became synonymous with background music played in elevators, stores, and other public spaces, often characterized by easy-listening arrangements of popular songs. In the pre-digital era, retailers like Kmart used leased cassette tapes or reel-to-reel systems to provide continuous music and promotional announcements, a practice that has largely been replaced by centralized digital audio systems and data-driven playlists.

<details><summary>References</summary>
<ul>
<li><a href="https://www.attentionshoppers.net/">Attention Kmart shoppers — in-store tapes, 1973–1992</a></li>
<li><a href="https://archive.org/details/KmartOctober1989">Kmart October 1989 : Tape-A-Thon - Archive.org</a></li>
<li><a href="https://en.wikipedia.org/wiki/Elevator_music">Elevator music - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters expressed appreciation for the calm, relaxing quality of the old ads compared to modern radio ads, with one suggesting using such streams for personal notifications. Others discussed the shift from taste-driven to data-driven in-store music, and a Gen Z commenter praised the musicianship of Muzak despite its lack of credited arrangers. A musician also noted a 'microscene' of music sampling these tapes since 2016.

**Tags**: `#music`, `#archives`, `#retail`, `#culture`, `#hacker-news`

---

<a id="item-17"></a>
## [1999 Case: Man Jailed for Modifying Cable Modem](http://telecom.csail.mit.edu/judy-sammel.html) ⭐️ 6.0/10

A 1999 account describes how a man was jailed for modifying his cable modem, highlighting early cable TV security and legal tactics. The story resurfaced in a recent discussion, with community members sharing technical and legal insights. This case illustrates the severe legal consequences of hacking early cable systems and sheds light on the aggressive tactics used by cable companies to protect their revenue. It serves as a historical lesson for today's debates on digital rights and security research. The modification likely involved bypassing signal filters or descramblers to access premium channels without payment. The case underscores the importance of responding to legal notices, as ignoring them can lead to default judgments or arrest warrants.

hackernews · romania1 · Nov 29, 08:37 · [Discussion](https://news.ycombinator.com/item?id=50686078)

**Background**: In the late 1990s, cable TV and early cable modem systems used analog filters and scrambling to control access to premium services. Users sometimes modified their equipment to bypass these restrictions, leading to cat-and-mouse games with operators. Legal frameworks like the Digital Millennium Copyright Act (DMCA) were beginning to shape the enforcement landscape.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cisco.com/c/en/us/support/docs/broadband-cable/data-over-cable-service-interface-specifications-docsis/12198-docsis-bpi.html">DOCSIS 1.0 Baseline Privacy on the Cisco CMTS - Cisco</a></li>
<li><a href="https://web.archive.org/web/20060414083422/http://www.securityfocus.com/news/7977">Cable modem hackers conquer the co-ax</a></li>

</ul>
</details>

**Discussion**: Commenters shared technical details about high-pass filters used to block return signals and criticized cable companies' aggressive tactics, such as changing filters without consent. They also emphasized the legal risk of ignoring court notices and reminisced about early cable modem experiences.

**Tags**: `#cable modems`, `#hacking`, `#legal`, `#history`, `#networking`

---
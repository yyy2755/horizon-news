---
layout: default
title: "Horizon Summary: 2026-12-29 (EN)"
date: 2026-12-29
lang: en
---

> From 20 items, 11 important content pieces were selected

---

1. [26-Year-Old glibc Flaw Enables Passwordless Root Escalation](#item-1) ⭐️ 9.0/10
2. [Google Discloses Unauthorized Exfiltration of Gemini Model Code](#item-2) ⭐️ 9.0/10
3. [GitHub Repo Claims Proof of Langlands Reciprocity and Grand Riemann Hypothesis](#item-3) ⭐️ 9.0/10
4. [ConfusedTCP: Linux remote kernel memory corruption on default config](#item-4) ⭐️ 8.0/10
5. [380kv.eu: Live Dashboard of European Electricity Flows](#item-5) ⭐️ 7.0/10
6. [40C3 Talk: Privacy Is a Means, Not a Goal](#item-6) ⭐️ 7.0/10
7. [CCC Talk: Training a 10M-Parameter LLM via Conversation](#item-7) ⭐️ 7.0/10
8. [First simultaneous collisions for MD5+SHA-1 and MD5+SHA-0](#item-8) ⭐️ 7.0/10
9. [Sand AI Releases Base MAGI-2 Weights: 482B MoE Video-Audio Model](#item-9) ⭐️ 7.0/10
10. [Ask HN: Best Short, Information-Dense Books](#item-10) ⭐️ 6.0/10
11. [Marlin-4B: 2.6GB Small Model Claims to Beat Larger LLMs at 115 Tokens/s](#item-11) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [26-Year-Old glibc Flaw Enables Passwordless Root Escalation](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 9.0/10

A 26-year-old local privilege escalation vulnerability in glibc, tracked as CVE-2026-136270, allows an attacker to gain root access without a password by exploiting environment variable and charset handling flaws. The bug affects glibc versions 2.2 through 2.44, with a fix included in version 2.45. This is a high-severity (CVSS 7.8) flaw in a foundational Linux library, potentially exposing a vast number of Linux distributions and systems to local privilege escalation. It underscores the persistent risk of legacy string-handling code in critical infrastructure. The exploit involves a blacklist of privileged environment variable names that missed OUTPUT_CHARSET, a charset name that accepts programmable substitution rules, and unknown options that allow byte smuggling. The vulnerability is similar in impact to the 2023 Looney Tunables (CVE-2023-4911) flaw, which also involved environment variable manipulation.

hackernews · MrFinch · Dec 29, 20:01 · [Discussion](https://news.ycombinator.com/item?id=51109070)

**Background**: glibc (GNU C Library) is the standard C library for Linux systems, providing essential functions like string operations and charset conversion. Environment variables are used by programs to configure behavior, and privileged programs (like setuid binaries) must sanitize them to prevent attackers from injecting malicious values. Charset handling in glibc converts between character encodings, and flaws in parsing these names can lead to memory corruption or code execution.

<details><summary>References</summary>
<ul>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html">26-Year-Old glibc Flaw Could Let Local Attackers Escalate Privileges ...</a></li>
<li><a href="https://sploitus.com/exploit?id=SSV:100008">GLibc local privilege escalation vulnerability — PoC... | Sploitus</a></li>

</ul>
</details>

**Discussion**: Commenters highlighted the dangers of complex string operations and noted that AI-driven vulnerability discovery is exposing long-standing flaws in the desktop Linux stack. Some expressed hope that AI will lead to more secure rewrites of foundational codebases, while others lamented the lack of a public exploit script for testing.

**Tags**: `#security`, `#glibc`, `#linux`, `#privilege-escalation`, `#vulnerability`

---

<a id="item-2"></a>
## [Google Discloses Unauthorized Exfiltration of Gemini Model Code](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 9.0/10

Google disclosed that unidentified attackers used an employee credential to obtain copies of code from two Gemini AI models, Gemini 4 Hydrogen and Gemini 4 Carbon, from a testing environment over the Christmas period in December 2026. Google stated that customer data and production systems were unaffected and that it has seen no indication other models were accessed. This is one of the first publicly known examples of model theft from a frontier AI lab, raising questions about whether proprietary model code and weights can be adequately protected even at companies with mature security practices. It also intensifies the industry debate over model access, open-weight releases, and the security risks of AI testing environments. The breach involved an employee credential rather than a zero-day exploit, and Google's disclosure distinguishes between stolen code and access to models, leaving the exact scope of what was extracted ambiguous. Google emphasized that no user data leaked and that production systems were not compromised.

hackernews · acossta · Dec 29, 14:16 · [Discussion](https://news.ycombinator.com/item?id=51104011)

**Background**: Model exfiltration refers to attackers quietly copying sensitive AI assets—such as model code, weights, or inference infrastructure—out of a protected environment, analogous to classic data exfiltration but targeting the 'brain' of an AI system. Testing and staging environments are often less hardened than production systems, making them attractive targets for attackers seeking proprietary model assets.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theguardian.com/technology/2026/dec/29/google-says-hackers-stole-code-linked-to-gemini-ai-models-over-christmas">Cyber-attackers steal code linked to Google’s Gemini AI ...</a></li>
<li><a href="https://tech.yahoo.com/ai/gemini/articles/hackers-stole-code-gemini-4-164108206.html">Hackers Stole Code From Gemini 4 AI Models, Google Says</a></li>
<li><a href="https://www.wsj.com/tech/ai/google-says-hackers-stole-code-from-two-gemini-models-f75b860e">Google Says Hackers Stole Code From Two Gemini Models</a></li>

</ul>
</details>

**Discussion**: Commenters expressed confusion over Google's wording, noting the apparent tension between stolen 'code' and claims that no other 'models' were accessed, and speculated that inference engine code or model weights may have been extracted. Others questioned why Google publicized an incident with no user impact, while some framed it within a broader debate about frontier labs restricting access while open-weight labs face suspicion of extracting frontier weights.

**Tags**: `#AI Security`, `#Data Breach`, `#Google Gemini`, `#Model Exfiltration`, `#Industry News`

---

<a id="item-3"></a>
## [GitHub Repo Claims Proof of Langlands Reciprocity and Grand Riemann Hypothesis](https://github.com/constantterm/gln) ⭐️ 9.0/10

A GitHub repository named constantterm/gln has appeared, purporting to contain a proof of Langlands reciprocity for GL_n over number fields together with the Grand Riemann Hypothesis. The claim, posted around late December 2026, has drawn intense attention on Hacker News (273 points, 193 comments) and is widely suspected to be the work of mathematician Alpoge or his collaborators. If the proof holds up, it would settle a large cluster of major open problems in mathematics, including the modularity of elliptic curves over number fields, the Fontaine-Mazur conjecture, the generalized Ramanujan conjecture, and the weight-monodromy conjecture. The extraordinary scope of the claim, combined with the apparent use of formal verification, could also reshape how mathematical research is organized. Commenters note that the repository appears to contain an unredacted version of an earlier redacted release attributed to Alpoge, identifiable by a distinctive 100-column line break, and that an anonymous Lean proof of the Grand Riemann Hypothesis was reportedly released on 29 December 2026. Verification by the mathematical community is still pending, and the full extent of results such as Fontaine-Mazur remains unclear.

hackernews · eab- · Dec 29, 11:58 · [Discussion](https://news.ycombinator.com/item?id=51102377)

**Background**: The Langlands program is a web of conjectures proposed by Robert Langlands connecting number theory, automorphic forms, and geometry; Langlands reciprocity for GL_n over number fields is one of its central statements. The Grand Riemann Hypothesis generalizes both the Riemann Hypothesis and the Generalized Riemann Hypothesis, conjecturing that all non-trivial zeros of automorphic L-functions lie on the critical line 1/2 + it. The Riemann Hypothesis, posed by Bernhard Riemann in 1859, is among the most famous open problems in mathematics because it implies strong bounds on the distribution of primes.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Langlands_program">Langlands program - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Grand_Riemann_hypothesis">Grand Riemann hypothesis</a></li>
<li><a href="https://en.wikipedia.org/wiki/Riemann_hypothesis">Riemann hypothesis - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters are cautiously excited but emphasize that verification is pending; one user lists several ProofAtlas top-100 problems that would fall if the proof holds, while another argues the development has huge implications for research structure, since once a problem is formalized a solution may now be only days away. Others point to a prior blog post framing these as post-millennium problems and note the apparent Alpoge authorship.

**Tags**: `#mathematics`, `#number-theory`, `#langlands-program`, `#riemann-hypothesis`, `#research`

---

<a id="item-4"></a>
## [ConfusedTCP: Linux remote kernel memory corruption on default config](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10

Researcher Juan Agustin Niccolini disclosed ConfusedTCP (CVE-2026-157840) on the oss-security mailing list on December 29, 2026, a flaw in the Linux TCP/IP stack that lets a remote, unauthenticated attacker corrupt kernel memory on a default server supporting both IPv4 and IPv6. At disclosure time, no patches were available for the stable branches 6.12, 6.6, and 6.1. A remotely exploitable kernel memory corruption bug in the default configuration is a high-impact security issue, since it can affect a very broad range of Linux servers and distributions without requiring any special setup. The absence of stable-branch patches at disclosure time leaves many production systems exposed and forces administrators to rely on workarounds. The vulnerability stems from IPv4/IPv6 socket handling in the kernel, and the write-up notes that kernel 7.4 is not affected. A suggested mitigation is an iptables rule dropping ICMP destination-unreachable packets with a specific u32 match, though the command was mangled in the mailing list archive and had to be corrected by a commenter.

hackernews · agusnicco · Dec 29, 20:17 · [Discussion](https://news.ycombinator.com/item?id=51109304)

**Background**: Linux's TCP/IP stack allows a single IPv6 socket to also accept IPv4 traffic through IPv4-mapped IPv6 addresses, a dual-stack design that is enabled by default on most servers. ConfusedTCP abuses this cross-family handling to confuse socket state and corrupt kernel memory. The Linux kernel community maintains stable branches that receive backported fixes, so the lack of patches for 6.12, 6.6, and 6.1 at disclosure time is unusual and concerning.

<details><summary>References</summary>
<ul>
<li><a href="https://explainx.ai/blog/confusedtcp-cve-2026-157840-linux-kernel-remote-memory-corruption-ipv6-llm-variant-analysis-december-2026">ConfusedTCP CVE-2026-157840: Linux Kernel Bug Fix and Block ...</a></li>
<li><a href="https://www.kernel.org/">The Linux Kernel Archives</a></li>

</ul>
</details>

**Discussion**: Commenters noted that OpenBSD removed the ability to use IPv4 from IPv6 sockets, a preemptive simplification that may have avoided this class of bug. Others questioned the disclosure timing relative to kernel patches, corrected the mangled iptables mitigation command, and criticized the lack of stable-branch patches as disruptive for sysadmins.

**Tags**: `#Linux kernel`, `#security vulnerability`, `#TCP/IP`, `#IPv6`, `#memory corruption`

---

<a id="item-5"></a>
## [380kv.eu: Live Dashboard of European Electricity Flows](https://380kv.eu/) ⭐️ 7.0/10

A new website, 380kv.eu, offers a live dashboard that visualizes European electricity generation mixes, cross-border power flows, and wholesale prices in real time. The project, which originated as a UK version and was later extended to the Netherlands and other countries, gained significant attention on Hacker News with over 500 points and 209 comments. The dashboard makes complex grid dynamics and cross-border electricity trade accessible to the public, fueling informed debate on energy policy, nuclear versus renewables, and market pricing. It highlights how interconnected European grids are and how national generation choices affect neighbors. The visualization shows country-level generation mixes (e.g., France at 65% nuclear, Germany at 65% wind, Italy at 70% gas, Norway at 68% hydro) alongside cross-border flows and prices, such as France exporting 2.25 GW to Switzerland at €30.53/MWh while Switzerland sends 2.51 GW to Italy at €65.73/MWh. A commenter noted that the UK version came first, the Dutch version was a clone, and the rest are extensions of the Dutch version.

hackernews · plurby · Dec 29, 16:56 · [Discussion](https://news.ycombinator.com/item?id=51106419)

**Background**: European electricity grids are highly interconnected through cross-border interconnectors, allowing countries to trade power and balance supply and demand. Data on generation mixes, flows, and prices is typically sourced from ENTSO-E, the European network of transmission system operators, and from market operators. Live dashboards like this help the public understand how wholesale electricity prices and cross-border flows respond to factors such as fuel costs and renewable output.

<details><summary>References</summary>
<ul>
<li><a href="https://www.entsoe.eu/data/power-stats/">Power Statistics - ENTSO-E</a></li>
<li><a href="https://ember-energy.org/data/europe-electricity-interconnection-data-tool/">Europe Electricity Interconnection Data Tool | Ember</a></li>
<li><a href="https://en.stromfee.app/electricity-spot-market-prices-explained/">Electricity Spot Market Prices : How They Work | Stromfee</a></li>

</ul>
</details>

**Discussion**: Commenters praised the visualizations and noted the stark differences in national generation mixes, with some arguing that France's nuclear fleet is a climate and biodiversity asset while others highlighted Switzerland's profitable role as an intermediary in power trade. A few users also discussed the writing style of the post title and the project's lineage from the UK to the Netherlands and beyond.

**Tags**: `#energy`, `#data-visualization`, `#europe`, `#electricity-grid`, `#renewables`

---

<a id="item-6"></a>
## [40C3 Talk: Privacy Is a Means, Not a Goal](https://media.ccc.de/v/40c3-3134-we-have-forgotten-that-privacy-is-a-means-not-a-goal) ⭐️ 7.0/10

At the 40C3 Chaos Communication Congress, a talk argued that privacy should be reframed as a means to broader ends—such as preventing malicious use—rather than an end in itself. The presentation prompted debate over privacy-enhancing technologies (PETs), human rights, and age verification. This reframing challenges how policymakers and technologists justify privacy protections, potentially shifting emphasis toward measurable security outcomes and away from privacy as an intrinsic right. It matters for anyone involved in PETs, data protection regulation, and online safety debates. The talk is philosophical rather than a technical breakthrough, and commenters noted ambiguity in equating PETs with privacy itself. The discussion also touched on the limits of PETs for online age verification, where truly anonymous verification is widely considered infeasible.

hackernews · layer8 · Dec 29, 19:14 · [Discussion](https://news.ycombinator.com/item?id=51108394)

**Background**: Privacy-enhancing technologies (PETs) are tools that embody data protection principles by minimizing personal data use, maximizing data security, and empowering individuals. The Chaos Communication Congress is an annual hacker conference organized by the Chaos Computer Club, covering security, cryptography, privacy, and online freedom of speech. The 40C3 edition is the 2026 gathering of this community.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Privacy-enhancing_technologies">Privacy-enhancing technologies - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Chaos_Communication_Congress">Chaos Communication Congress - Wikipedia</a></li>
<li><a href="https://events.ccc.de/en/category/40c3/">40C3: Model Citizens (2026) - CCC Event Blog</a></li>

</ul>
</details>

**Discussion**: Commenters pushed back on the framing: one argued the talk conflates PETs with privacy and that privacy remains the goal, while another insisted every human right is an end in itself and treating it as a means opens a utilitarian rabbit hole. A third dismissed PETs as a scam for online age verification, saying anonymous age verification does not exist.

**Tags**: `#privacy`, `#PETs`, `#security`, `#human rights`, `#conference talk`

---

<a id="item-7"></a>
## [CCC Talk: Training a 10M-Parameter LLM via Conversation](https://media.ccc.de/v/40c3-3594-small-quirky-needy-building-language-models-from-scratch) ⭐️ 7.0/10

At the 40th Chaos Communication Congress, Aurelie Herbelot's team presented a 38-minute talk on building a 10-million-parameter language model entirely from scratch using a conversational Flask app. They used this approach to train a chatbot named Botchen on 300,000 words, guiding its character to care about small animals and environmentalism as an art project aimed at democratizing LLM capabilities. This work demonstrates that training a functional small language model can be done through an accessible, conversational interface rather than large-scale infrastructure, lowering the barrier for individuals and artists to experiment with LLM development. It also highlights the linguistic limitations of tiny models, sparking discussion about what such models omit and how democratized training might reshape who can build language technology. The model has 10 million parameters and was trained on 300,000 words via a Flask app that lets users conduct a conversation to guide training. A slide noted that the model omits aspects not expressed in surface language, such as negation, quantification, genericity, possible worlds, intension, modality, and abduction, and the team framed the project as an art piece rather than a major technical breakthrough.

hackernews · freelaptops · Dec 29, 16:30 · [Discussion](https://news.ycombinator.com/item?id=51106023)

**Background**: Aurelie Herbelot is a computational semanticist who completed her PhD at the University of Cambridge on the topic of 'small words' and has spent 18 years researching the simulation of language acquisition across European institutes. The Chaos Communication Congress is an annual hacker and technology conference where researchers and artists present unconventional technical work. Small language models with around 10 million parameters are often used in educational and hobbyist projects because they can be trained on free or consumer hardware, such as Google Colab's free T4 GPU, in a few hours.

<details><summary>References</summary>
<ul>
<li><a href="https://events.ccc.de/congress/2026/hub/en/event/small-quirky-needy-building-language-models-from-s/">Small, quirky, needy: building language models from scratch</a></li>
<li><a href="https://events.ccc.de/congress/2026/hub/profile/H8KBKYT/">40th Chaos Communication Congress - Profile Aurelie Herbelot</a></li>
<li><a href="https://dev.to/devn913/building-llm-from-scratch-no-gpu-1mc1">Building and Training LLM from scratch (No GPU ... - DEV ...</a></li>

</ul>
</details>

**Discussion**: Commenters summarized the talk and praised its novel, accessible approach, but several raised concerns: one wished the team had elaborated on the linguistic omissions slide (negation, quantification, modality, etc.), another asked whether 8GB of VRAM would suffice, and a third jokingly questioned the legality of training without permission from OpenAI or Anthropic. Overall sentiment was positive but skeptical about the project's technical depth and hardware feasibility.

**Tags**: `#LLM training`, `#small language models`, `#democratization`, `#NLP`, `#conversational AI`

---

<a id="item-8"></a>
## [First simultaneous collisions for MD5+SHA-1 and MD5+SHA-0](https://github.com/kpdyer/dualcoll) ⭐️ 7.0/10

Researchers have produced the first simultaneous collisions for the hash pairs MD5+SHA-1 and MD5+SHA-0 by extending existing SHA-1 collision pairs, including the 2017 SHAttered PDFs, with a carefully chosen identical suffix that also collides under MD5. This demonstrates that concatenating two broken hash functions does not necessarily provide the expected combined security, which is relevant for legacy protocols like TLS 1.0 that combined MD5 and SHA-1. The technique first obtains a SHA-1 collision (which can be off-the-shelf), collapsing the SHA-1 inner state for both inputs, then extends both with an identical suffix that preserves the SHA-1 collision while also causing an MD5 collision; this reduces complexity from roughly m*n to m+n.

hackernews · kpdyer · Dec 29, 17:38 · [Discussion](https://news.ycombinator.com/item?id=51107070)

**Background**: A hash collision occurs when two different inputs produce the same hash value, undermining the collision resistance of a cryptographic hash function. MD5 and SHA-1 are both considered broken, with practical collision attacks demonstrated (e.g., the 2017 SHAttered attack on SHA-1 and chosen-prefix attacks on MD5). Some legacy systems concatenated two hash functions (such as MD5 and SHA-1 in TLS 1.0) in the hope that an attacker would need to break both simultaneously.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/kpdyer/dualcoll">GitHub - kpdyer/dualcoll: The First Collisions for MD5 + SHA-1 and...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Collision_attack">Collision attack - Wikipedia</a></li>
<li><a href="https://tlseminar.github.io/sha1-collisions/">SHA-1 Collisions · TLSeminar</a></li>

</ul>
</details>

**Discussion**: Commenters noted that the attack cleverly reduces complexity to m+n by first finding a SHA-1 collision and then extending with an identical suffix that also collides under MD5. Some questioned the relevance of SHA-0, while others wondered whether similar attacks could extend to SHA-256 or SHA-512, and one pointed out that TLS 1.0 historically combined MD5 and SHA-1.

**Tags**: `#cryptography`, `#hash-collisions`, `#MD5`, `#SHA-1`, `#security`

---

<a id="item-9"></a>
## [Sand AI Releases Base MAGI-2 Weights: 482B MoE Video-Audio Model](https://huggingface.co/sand-ai/MAGI-2) ⭐️ 7.0/10

Sand AI has released the base weights for MAGI-2, a 482B-parameter Mixture-of-Experts model that generates 540p or 720p video with synchronized audio in 16 steps and accepts images, video, and audio as references. The model requires roughly eight GPUs of about 240GB each for standard BF16 inference, with quantized multi-GPU configurations available in vLLM. Releasing weights for a frontier-scale video-and-audio generation model is a notable milestone for open multimodal models, giving researchers and well-resourced teams a large MoE video generator to study and build on. However, the heavy hardware requirements and restrictive commercial licensing limit immediate practical adoption. Of the 482B total parameters, about 27B are active per token, and an API-side upscaler handles 1080p output. Commercial use requires a separate written license even for internal company testing, while API pricing is $0.08 per second of 1080p video ($0.05 batched); by comparison, LTX 2.5 Fast runs on a single 24GB GPU.

telegram · ai_newz · Dec 29, 10:25

**Background**: Mixture-of-Experts (MoE) models keep all weights in memory but activate only a subset of experts per token, so total parameters determine memory needs while active parameters determine compute per token. MAGI-2 is Sand AI's video generation model that natively produces audio alongside video and supports omni-reference inputs; vLLM is a widely used inference engine that supports tensor parallelism and quantization for multi-GPU serving.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/sand-ai/MAGI-2">sand - ai / MAGI - 2 · Hugging Face</a></li>
<li><a href="https://sand.ai/blog/magi-2/">MAGI - 2 : A 480B Frontier Video Generation Model</a></li>
<li><a href="https://huggingface.co/blog/moe">Mixture of Experts Explained - Hugging Face</a></li>

</ul>
</details>

**Tags**: `#video-generation`, `#moe`, `#open-weights`, `#multimodal`, `#model-release`

---

<a id="item-10"></a>
## [Ask HN: Best Short, Information-Dense Books](https://news.ycombinator.com/item?id=51109767) ⭐️ 6.0/10

A Hacker News Ask HN thread (144 points, 96 comments) gathered community recommendations for short, information-dense books that deliver a high "eurekas per second," a metric popularized by Andrej Karpathy to describe moments of understanding per unit of reading time. The original poster cited David Goodsell's The Machinery of Life, a roughly 150-page illustrated explanation of cellular machinery, as a model example. The thread offers a curated, community-validated reading list for programmers, scientists, and lifelong learners seeking high-leverage knowledge without committing to lengthy textbooks. It reflects a broader trend of valuing concise, insight-dense learning resources in an era of information overload. Recommendations span programming (Kernighan & Ritchie's The C Programming Language, whose language section is only about 160 pages), statistics (Darrell Huff's How to Lie with Statistics, 70 years old), philosophy (W. V. Quine's Pursuit of Truth, 102 pages), and biology (The Machinery of Life, about 140–150 pages). Commenters also pointed to Oxford's A Very Short Introductions series as a way to find short primers on almost any topic.

hackernews · ex-aws-dude · Dec 29, 20:50

**Background**: The Machinery of Life by David Goodsell is a short, heavily illustrated book that introduces proteins, nucleic acids, lipids, and other molecular machines inside cells. The phrase "eurekas per second" comes from AI researcher Andrej Karpathy, who uses it to describe the rate of moments of understanding when learning something new. Ask HN threads are a recurring Hacker News format where users ask the community for advice or recommendations.

<details><summary>References</summary>
<ul>
<li><a href="https://link.springer.com/book/10.1007/978-1-4757-2267-3">The Machinery of Life | Springer Nature Link</a></li>
<li><a href="https://www.goodreads.com/book/show/6601267-the-machinery-of-life">The Machinery of Life by David S. Goodsell | Goodreads</a></li>
<li><a href="https://www.dwarkesh.com/p/andrej-karpathy">Andrej Karpathy — AGI is still a decade away</a></li>

</ul>
</details>

**Discussion**: Commenters shared diverse picks, including a humorous nod to A Million Random Digits, Oxford's A Very Short Introductions series, Quine's Pursuit of Truth for its treatment of meaning and the indeterminacy of translation, K&R's The C Programming Language as a concise yet thorough classic, and How to Lie with Statistics as a primer for spotting misleading claims in media and advertising.

**Tags**: `#books`, `#learning`, `#programming`, `#recommendations`, `#hacker-news`

---

<a id="item-11"></a>
## [Marlin-4B: 2.6GB Small Model Claims to Beat Larger LLMs at 115 Tokens/s](https://github.com/simeronAI/marlin) ⭐️ 6.0/10

A GitHub project called Marlin-4B presents a 2.6 GB fine-tuned 4B-parameter model that claims to outperform Mistral 24B and Gemma 12B while running at 115 tokens per second. The model is built on Qwen3.5-4B and uses a silent-reasoning approach with a bounded internal budget of up to 512 slots. The release highlights the growing appeal of narrow, task-specific fine-tuning of small models for local inference, where low memory footprint and high speed matter more than broad general capability. It also fuels debate about how meaningful benchmark wins are when baselines are outdated and comparisons are selective. Marlin-4B is a 4B silent-reasoning model trained on Qwen/Qwen3.5-4B that returns short direct answers with zero extra parameters, and it can be run locally via Ollama, llama.cpp, or vLLM. However, community members note that the Mistral 24B baseline is roughly a year and a half old and officially deprecated, and that newer Gemma models score higher on benchmarks such as GPQA Diamond, MMLU-Pro, LiveCodeBench v6, and IFEval.

hackernews · CostasSarantino · Dec 29, 15:45 · [Discussion](https://news.ycombinator.com/item?id=51105330)

**Background**: Small language models in the 4B-parameter range are increasingly popular for local inference because they fit in a few gigabytes of memory and generate tokens quickly on consumer hardware. Fine-tuning such models on narrow domains can let them match much larger general-purpose models on specific tasks, but benchmark comparisons are often contested because baselines age quickly and narrow task coverage can overstate real-world ability.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/SimeronAI/Marlin-4B">SimeronAI/Marlin-4B · Hugging Face</a></li>
<li><a href="https://www.freeanswers.io/marlin-4b/">Marlin-4B: Local Setup with Ollama, Prompts and Benchmarks</a></li>
<li><a href="https://www.evidentlyai.com/llm-guide/llm-benchmarks">30 LLM evaluation benchmarks and how they work</a></li>

</ul>
</details>

**Discussion**: Commenters were split: some found the approach promising for local, long-term use on a single framework or SDK, and one user reported liking the concise replies from a Marlin-9B variant. Others pushed back, arguing that beating an outdated and deprecated Mistral 24B is not impressive and that newer Gemma models outperform Marlin-4B on several benchmarks.

**Tags**: `#LLM`, `#small-models`, `#fine-tuning`, `#benchmarks`, `#local-inference`

---
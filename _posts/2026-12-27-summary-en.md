---
layout: default
title: "Horizon Summary: 2026-12-27 (EN)"
date: 2026-12-27
lang: en
---

> From 22 items, 19 important content pieces were selected

---

1. [Asahi Linux 7.4 Progress Report Details Trackpad Haptics and Audio Work](#item-1) ⭐️ 8.0/10
2. [Opinion: Restricting AI Access Risks Locking Down the Future](#item-2) ⭐️ 7.0/10
3. [JSON Huang: A GPU Algorithm for Parsing JSON](#item-3) ⭐️ 7.0/10
4. [Nvidia AI Chips Now Use 6–9% of Global EUV Capacity](#item-4) ⭐️ 7.0/10
5. [New Collision Attacks Reach 38 Steps on SHA-512](#item-5) ⭐️ 7.0/10
6. [AI Debt Insurance Costs Hit Record Highs](#item-6) ⭐️ 7.0/10
7. [dav1d 1.6.0 'Concorde' Released with Threading Fixes](#item-7) ⭐️ 7.0/10
8. [Ask HN: Favorite Deep, Elegant, or Beautiful Explanations](#item-8) ⭐️ 7.0/10
9. [Largest-ever meta-review maps what reduces crime and violence](#item-9) ⭐️ 7.0/10
10. [Google DeepMind Adds Cryptanalysis Safeguards to Gemini](#item-10) ⭐️ 7.0/10
11. [Armin Ronacher's Year-End Reflection on Agentic Engineering](#item-11) ⭐️ 7.0/10
12. [OpenAI adds native sound generation to ChatGPT and Codex](#item-12) ⭐️ 7.0/10
13. [Tinyapps.org Catalogs Sub-1.44MB Software for Windows and Mac](#item-13) ⭐️ 6.0/10
14. [New Stool Test Detects 90% of Colorectal Cancer Cases](#item-14) ⭐️ 6.0/10
15. [Windows 3.1 Source Code Leaked Online](#item-15) ⭐️ 6.0/10
16. [Japan's Word of the Year: 'Gyurareru,' Losing Your Job to AI](#item-16) ⭐️ 6.0/10
17. [Dither: A New Programming Language for Creative Coding](#item-17) ⭐️ 6.0/10
18. [Alex Chan self-hosts Git repos via static site generator](#item-18) ⭐️ 6.0/10
19. [Coding Agents Lower the Cost of Paying Down Technical Debt](#item-19) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Asahi Linux 7.4 Progress Report Details Trackpad Haptics and Audio Work](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 8.0/10

Asahi Linux published its 7.4 progress report on December 27, 2026, detailing ongoing reverse-engineering of Apple hardware, including improved trackpad palm rejection, deeper analysis of the Taptic Engine, and work on audio sample rate handling. The report also notes that Michael Reeves submitted upstream patches for hardware-accelerated virtual machines on Apple M3 devices. These improvements address daily usability pain points for Linux users on Apple Silicon Macs, such as accidental trackpad clicks and audio glitches, while the M3 KVM patches could open the door to running virtual machines on newer Apple chips. The report also reinforces Asahi Linux's reputation for transparent, high-quality technical communication that other open source projects can emulate. The trackpad work includes reporting palm contact to libinput and filtering out events that are not in one of the deliberate click states to reduce noise, while the Taptic Engine is described as a tiny spring-loaded weight driven by electromagnetic induction that can produce precisely timed vibrations. The audio section covers sample rate handling challenges, and the M3 KVM support is still at the upstream patch stage rather than merged.

hackernews · hjun1052 · Dec 27, 10:13 · [Discussion](https://news.ycombinator.com/item?id=51072336)

**Background**: Asahi Linux is a project that ports the Linux kernel and related software to Apple Silicon-powered Macs, started by Hector Martin, and it relies on reverse-engineering the SoCs because Apple does not provide official public documentation. The Taptic Engine is Apple's haptic feedback actuator used in MacBook trackpads, and reproducing its behavior in Linux requires understanding the underlying hardware at a low level. Progress reports like this one are periodic updates that document what the project has achieved and what remains to be done.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Asahi_Linux">Asahi Linux - Wikipedia</a></li>
<li><a href="https://www.phoronix.com/news/Asahi-Linux-EOY2026">Asahi Linux Ending Out 2026 With Trackpad Improvements, KVM ...</a></li>
<li><a href="https://shattered.io/asahi-linux-7-4-palm-rejection-kvm-apple-m3-trackpad-dec-27/">Asahi Linux 7.4 Fixes Palm Rejection, Adds M3 KVM</a></li>

</ul>
</details>

**Discussion**: Commenters overwhelmingly praised the report's technical depth and transparency, with several saying Asahi's updates are a treasure trove of information and that other open source projects should take notes on its communication style. Some users noted they are holding off on installing until Touch ID is supported, while others expressed hope for continued progress on M1 Pro and future hardware.

**Tags**: `#Asahi Linux`, `#Apple Silicon`, `#Linux`, `#reverse engineering`, `#open source`

---

<a id="item-2"></a>
## [Opinion: Restricting AI Access Risks Locking Down the Future](https://joshstrange.com/2026/12/27/pulling-up-the-ladder-locking-down-the-future/) ⭐️ 7.0/10

Josh Strange published an opinion piece on December 27, 2026, arguing that restricting access to AI models risks locking down the future and concentrating power in a handful of corporations. The post sparked a lively Hacker News debate on equality versus independence and whether a middle path exists between corporate cartels and rogue AI. The piece adds an opinion-driven voice to the ongoing policy debate over open-weight versus closed AI models, a divide that industry observers say could shape which models people can use, where they can deploy them, and how much they cost. It also touches on concerns about research access, as commenters warn that ordinary people may lose the ability to do serious research without corporate affiliation. The author notes he cut several rabbit holes and nuanced explanations from the post, including a section arguing that frontier models deserve to be in the public domain, and says he may write a separate post on that topic. The discussion is opinion-driven rather than a technical breakthrough, and commenters raised counterarguments about independence and switching costs rather than equality as the goal.

hackernews · joshstrange · Dec 27, 15:02 · [Discussion](https://news.ycombinator.com/item?id=51074546)

**Background**: The debate over open-weight versus closed AI models centers on whether the AI future should be built on tightly controlled closed systems or on open models that users can modify and customize. Related policy discussions include compute governance and export controls, which governments use to restrict access to advanced hardware and large-scale compute. Industry observers note that regulation may treat open-source models such as Meta's LLaMA, Mistral, and DeepSeek very differently from closed systems like OpenAI's GPT and Anthropic's Claude, and that lobbying over that distinction is worth billions.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnn.com/2026/08/06/tech/open-closed-ai-models">Open vs. closed: The debate shaping the future of AI - CNN</a></li>
<li><a href="https://www.theailobby.com/analysis/open-source-vs-closed-regulatory-divide">Open Source vs Closed: The Regulatory Divide - The AI Lobby</a></li>
<li><a href="https://aisecurityandsafety.org/en/guides/compute-governance/">Compute Governance: Controlling AI Through Hardware & Compute ...</a></li>

</ul>
</details>

**Discussion**: Commenters were divided: one expressed depression at seeing Terence Tao querying an open model about math, warning that research access may soon require employment at a handful of American corporations, while another praised the author's argument that breaking unjust laws has driven social progress. A prominent counterpoint argued that equality is an unrealistic goal and that independence—being prepared to switch away from any AI lab's rules—is more feasible, and another commenter rejected the framing that a corporate cartel or rogue AI are the only two options.

**Tags**: `#AI policy`, `#AI access`, `#power concentration`, `#open models`, `#technology ethics`

---

<a id="item-3"></a>
## [JSON Huang: A GPU Algorithm for Parsing JSON](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 7.0/10

A blog post titled "JSON Huang: an algorithm for parsing JSON on GPUs Part 1" presents a novel GPU-based algorithm for parsing JSON, accompanied by the author's `pleasant` parser project on GitHub. The author states they are working locally to make the parser outperform simdjson in both raw throughput and energy efficiency, using `graph.profile()` to guide GPU-time optimizations. GPU-accelerated JSON parsing could matter for data-intensive pipelines such as analytics engines that stage row-like JSON documents for OLAP workloads, potentially offloading parsing from CPUs. However, the practical benefit depends heavily on data transfer overhead and document size, so the work is most relevant to systems and performance engineers evaluating GPU offload thresholds. The post is framed as an algorithmic overview of JSON parsing on a general-purpose GPU, and the author acknowledges that benchmarks against simdjson are still pending while optimization continues locally. Community commenters note that for small documents GPU overhead will likely erase any gains, and that measurements must account for data transfer to be meaningful.

hackernews · matthewmatthew · Dec 27, 16:51 · [Discussion](https://news.ycombinator.com/item?id=51075712)

**Background**: JSON is a ubiquitous text-based data interchange format, and CPU parsers like simdjson use SIMD instructions to parse gigabytes of JSON per second. GPUs offer massive parallelism but require moving data across the PCIe bus, which can dominate runtime for small inputs. Prior work such as cuJSON has also explored highly parallel JSON parsing algorithms tailored to GPU architectures with minimal branching.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/simdjson/simdjson">GitHub - simdjson / simdjson : Parsing gigabytes of JSON per second...</a></li>
<li><a href="https://github.com/AutomataLab/cuJSON">cuJSON: A Highly Parallel JSON Parser for GPUs - GitHub</a></li>
<li><a href="https://chunkofcoal.com/posts/gpu-json/">JSON Huang: an algorithm for parsing JSON on GPUs Part 1 ...</a></li>

</ul>
</details>

**Discussion**: Commenters were broadly positive about the algorithmic demonstration and the name, but raised concerns about missing benchmarks and data transfer overhead. One commenter shared that StringZilla v6 already has SIMD CPU and GPU backends for NVIDIA, AMD, and Apple, used in a DBMS engine to bridge OLTP and OLAP, while another reported a Metal-based ripgrep implementation running 3.4–3.8× faster on selective workloads.

**Tags**: `#GPU computing`, `#JSON parsing`, `#performance optimization`, `#SIMD`, `#systems engineering`

---

<a id="item-4"></a>
## [Nvidia AI Chips Now Use 6–9% of Global EUV Capacity](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 7.0/10

Epoch AI estimates that Nvidia's AI chips now consume 6–9% of the world's EUV lithography capacity, up from roughly 1% in 2023. This marks a rapid increase in the share of advanced chipmaking capacity dedicated to AI accelerators. The figure quantifies the physical manufacturing footprint of the AI boom and shows how AI demand is increasingly competing for scarce EUV capacity. Because EUV tools are supplied solely by ASML, this concentration could shape supply-chain bottlenecks and geopolitical leverage in the semiconductor industry. EUV lithography uses light with a wavelength of just 13.5 nm to print the most advanced chips, and ASML is the only company that manufactures these systems. The 6–9% estimate is an approximation, and ASML has said it will expand EUV output by 30% annually for two years to meet surging AI chip demand.

hackernews · acossta · Dec 27, 13:29 · [Discussion](https://news.ycombinator.com/item?id=51073598)

**Background**: EUV (extreme ultraviolet) lithography is the process used to mass-produce high-precision processors, and it is considered essential for advancing Moore's Law and new transistor designs. ASML, a Dutch company, is the sole supplier of EUV systems, making it a critical chokepoint in the global chip supply chain. As AI chips drive a growing share of semiconductor revenue, competition for limited EUV machine availability has intensified.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/ASML">ASML - Wikipedia</a></li>
<li><a href="https://www.asml.com/en/products/euv-lithography-systems">EUV lithography systems – Products | ASML</a></li>
<li><a href="https://www.msn.com/en-us/money/other/asml-boosts-euv-capacity-as-ai-chip-bottlenecks-ease/ss-AA280APt">ASML boosts EUV capacity as AI chip bottlenecks ease</a></li>

</ul>
</details>

**Discussion**: Commenters expressed surprise that the share is lower than expected and highlighted the vulnerability of relying on a single Dutch supplier, with one noting that taking out one company could slow AI. Others speculated about a future where silicon becomes nearly free and computation is limited mainly by energy and heat dissipation, and about China eventually developing its own EUV capability.

**Tags**: `#AI hardware`, `#semiconductors`, `#EUV lithography`, `#Nvidia`, `#supply chain`

---

<a id="item-5"></a>
## [New Collision Attacks Reach 38 Steps on SHA-512](https://eprint.iacr.org/2026/3595) ⭐️ 7.0/10

A new paper reports practical collision attacks on reduced-round SHA-512 reaching 38 steps at a cost of 2^53.58 (about 1,479 V100-hours), up from 28 steps in 2024, and the methods also apply to 38–39 step SHA-256. Full 80-step SHA-512 remains unbroken. This is a significant cryptanalytic advance that shows steady erosion of SHA-2's security margin, and the involvement of researchers who previously broke MD5 and SHA-1 adds weight to the result. It affects how cryptographers assess the long-term safety margins of widely deployed hash functions. The attack targets only reduced-round variants: SHA-512 has 80 steps and SHA-256 has 64, so the 38-step result covers less than half of SHA-512's full compression function. The cost of finding a 38-step SHA-512 collision dropped from 2^99 to 2^53.58 within the past year, and the paper concludes the methods extend to 38–39 step SHA-256.

hackernews · quantumauditlab · Dec 27, 11:10 · [Discussion](https://news.ycombinator.com/item?id=51072633)

**Background**: SHA-512 and SHA-256 are part of the SHA-2 family, standardized by NIST in 2001 and still the backbone of TLS certificates, code signing, and blockchain systems. Their compression functions iterate a fixed number of steps (80 for SHA-512, 64 for SHA-256), and cryptanalysts study reduced-round versions to measure how much margin remains before a full break. Collision attacks find two different inputs with the same hash, which undermines collision resistance but not necessarily preimage resistance.

<details><summary>References</summary>
<ul>
<li><a href="https://link.springer.com/chapter/10.1007/978-3-032-01901-1_7">New Collision Attacks on Round-Reduced SHA-512 - Springer</a></li>
<li><a href="https://en.wikipedia.org/wiki/SHA-2">SHA-2 - Wikipedia</a></li>
<li><a href="https://eprint.iacr.org/2026/1120">Pushing Collision Attacks on SHA-2 to 39 Steps</a></li>

</ul>
</details>

**Discussion**: Commenters emphasized that the title is misleading because full 80-step SHA-512 is far from broken, noting that attacks on 57 rounds already exist and that SHA-256/SHA-512 have survived 25 years while MD5 and SHA-1 fell within a decade. Others argued for larger security margins and bigger internal states, citing AI as accelerating cryptanalytic progress, and one commenter asked why the paper uses "steps" rather than the more common "rounds."

**Tags**: `#cryptography`, `#SHA-512`, `#collision-attacks`, `#hash-functions`, `#security`

---

<a id="item-6"></a>
## [AI Debt Insurance Costs Hit Record Highs](https://www.ft.com/content/919bc3ef-13a5-41d0-8871-afe4666240de) ⭐️ 7.0/10

Credit default swap (CDS) insurance costs for AI-related debt have surged to record levels, according to a Financial Times report. The spike has prompted market observers to draw comparisons with the 2008 financial crisis and to discuss broader insurance market caution around AI and cyber risks. The record CDS costs signal that investors are increasingly pricing in default risk for the massive debt financing behind the AI infrastructure buildout, which could affect borrowing costs for hyperscalers and data center developers. It also highlights growing unease in insurance markets about AI and cyber liabilities, potentially reshaping how AI-related risks are underwritten and hedged. Community members noted that bank CDS spreads topped out at a little over 400 basis points during the 2008 crisis, providing a benchmark for comparison, while one commenter cited a figure of 1400 for core weave. The discussion also touched on insurance exclusions for cyber incidents, with one user reporting an addendum to their umbrella policy removing coverage for losses due to cyber incidents.

hackernews · cs702 · Dec 27, 19:28 · [Discussion](https://news.ycombinator.com/item?id=51077249)

**Background**: Credit default swaps are financial derivatives that act like insurance against a borrower defaulting on its debt; buyers pay periodic premiums, and sellers compensate them if a credit event occurs. AI-related debt issuance has reached nearly $500 billion by early August 2026 according to Goldman Sachs, as hyperscalers finance data center construction at a record pace, with U.S. data centers and related infrastructure carrying at least $1.3 trillion of debt. Meanwhile, the global cyber risk insurance market was worth about $13 billion in 2023 and is forecast to grow to at least $22.5 billion in 2025, though coverage remains immature and less than ideal.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Credit_default_swap">Credit default swap - Wikipedia</a></li>
<li><a href="https://hypothesiswire.com/articles/ai-data-center-buildout-runs-on-debt-nearly-500-billion-issued-c36d5733">AI Data Center Debt Hits $500B: What It Means... — Hypothesis Wire</a></li>
<li><a href="https://www.bermudareinsurancemagazine.com/insurance-industry-profound-tech-transformation">Insurance industry is going through a ‘profound’ tech transformation</a></li>

</ul>
</details>

**Discussion**: Commenters interpreted the surge as evidence that market participants are hedging or outright betting against AI, with one noting they had expected insurance costs for AI-caused liabilities rather than debt. Others raised concerns about cyber insurance exclusions, with one user reporting their umbrella policy addendum no longer covers cyber incident losses, and another wondering how cyber threat insurance pricing might look by 2027.

**Tags**: `#AI`, `#finance`, `#risk`, `#insurance`, `#credit-default-swaps`

---

<a id="item-7"></a>
## [dav1d 1.6.0 'Concorde' Released with Threading Fixes](https://jbkempf.com/blog/2026/dav1d-1.6.0/) ⭐️ 7.0/10

The dav1d project released version 1.6.0, codenamed 'Concorde', a new version of its fast AV1 decoder that includes threading and performance optimizations. A key fix addresses a threading wakeup issue where, in version 1.5.5, each thread taking a task would wake another thread that often found no work and went back to sleep. dav1d is the fastest AV1 decoder on all platforms and is used by FFmpeg for AV1 decoding, so these threading improvements can reduce CPU usage and improve playback efficiency across many applications. The release also sparked community discussion about theoretical decoding limits and potential AV2 support. The release focuses on threading and performance optimizations, with the wakeup fix eliminating unnecessary context switches and lock contention. The community also debated whether the decoder is approaching a theoretical maximum decoding speed and whether the project plans to extend support to AV2.

hackernews · ksec · Dec 27, 06:48 · [Discussion](https://news.ycombinator.com/item?id=51071146)

**Background**: AV1 is an open, royalty-free video codec developed by the Alliance for Open Media, a group of browser makers, chip makers, and streaming services formed in 2015, with the specification released in 2018. It improves coding efficiency over widely deployed codecs by 30% or more depending on content. dav1d is an open-source, cross-platform AV1 decoder developed by the VideoLAN and FFmpeg communities, focused on speed, size, and correctness, and is now battle-tested and production-ready.

<details><summary>References</summary>
<ul>
<li><a href="https://www.videolan.org/projects/dav1d.html">dav1d - dav1d is an AV1 decoder - VideoLAN</a></li>
<li><a href="https://github.com/videolan/dav1d">GitHub - videolan/dav1d: A read-only mirror of dav1d source ...</a></li>
<li><a href="https://img.ly/glossary/av1/">AV 1 Codec : How It Compresses and Where It Plays - CE.SDK Glossary</a></li>

</ul>
</details>

**Discussion**: Commenters compared the threading wakeup fix to a similar problem and solution in PostgreSQL's LISTEN/NOTIFY, where unnecessary context-switching work was spent waking threads that found nothing to do. Others expressed enthusiasm for better codecs and asked whether dav1d plans to support AV2, while one commenter suggested moving to 100% assembly implementations for maximum speed.

**Tags**: `#AV1`, `#video-codecs`, `#dav1d`, `#performance-optimization`, `#multithreading`

---

<a id="item-8"></a>
## [Ask HN: Favorite Deep, Elegant, or Beautiful Explanations](https://news.ycombinator.com/item?id=51073273) ⭐️ 7.0/10

A new Ask HN thread, posted as part of a Brockman/Edge.org-style daily question series on Hacker News, invites the community to share explanations that fundamentally changed how they see something. The thread has drawn 297 points and 320 comments spanning physics, economics, computer science, and philosophy. The thread serves as a curated, community-sourced collection of elegant explanations that can help readers build better mental models across disciplines. It also demonstrates the value of open-ended discussion prompts on technical forums for surfacing substantive, cross-domain insight. The prompt is modeled on Edge.org's annual question series and is the latest entry in a daily HN series that began on December 13, 2026, with future questions scheduled through January 1, 2027. It is a discussion prompt rather than a technical breakthrough, and its value lies in the diversity and depth of the responses.

hackernews · joddystreet · Dec 27, 12:48

**Background**: Edge.org, founded by literary agent and editor John Brockman, has since the late 1990s posed an annual question to leading scientists and thinkers, with responses collected into books such as This Explains Everything. The Ask HN post adapts this format for the Hacker News community, asking participants to describe an explanation that made a complicated phenomenon suddenly make sense and to explain what makes it beautiful.

<details><summary>References</summary>
<ul>
<li><a href="https://www.edge.org/news/john-brockman-the-edge-annual-question-0">John Brockman : The Edge Annual Question | Edge . org</a></li>
<li><a href="https://www.librarything.com/nseries/10282">The Edge Foundation Annual Question | Series | LibraryThing</a></li>
<li><a href="https://www.edge.org/">Edge .org</a></li>

</ul>
</details>

**Discussion**: Commenters shared a wide range of favorites, including magnetism as a consequence of special relativity, Steve Jobs' 1983 explanation of why computers are 'magic,' Coase's theory of why firms exist, the selfish gene as a mental model, and reducing 3D partial differential equations to linear algebra in finite element solvers. The overall sentiment is enthusiastic, with participants noting how these explanations reshaped their thinking even when the underlying ideas were not new to them.

**Tags**: `#Ask HN`, `#science communication`, `#physics`, `#economics`, `#community discussion`

---

<a id="item-9"></a>
## [Largest-ever meta-review maps what reduces crime and violence](https://bsos.umd.edu/featured-content/largest-ever-meta-review-identifies-what-works-and-what-doesnt-reduce-crime-and) ⭐️ 7.0/10

Researchers at the University of Maryland have published the largest-ever meta-review of crime and violence reduction, synthesizing 169 systematic reviews. The review found strong evidence for 11 intervention categories, including cognitive behavioral interventions, diversion programs, family therapy, early prevention programs, and hot spots policing. This synthesis provides policymakers and practitioners with a consolidated, evidence-based guide to allocating limited public safety resources toward interventions that actually work. It could reshape crime prevention policy by steering funding away from ineffective approaches and toward proven programs. The review explicitly excludes bullying, family and intimate partner violence on one end of the continuum, and organized criminal violence, terrorism, ethnic and religious violence, and state-level violence on the other, focusing instead on community and gang violence. Its emphasis on individual recidivism has been criticized for overlooking social contagion effects, particularly among adolescents.

hackernews · gmays · Dec 27, 03:47 · [Discussion](https://news.ycombinator.com/item?id=51070087)

**Background**: A meta-review is a systematic synthesis of multiple existing systematic reviews, offering a high-level view of what the evidence says across a whole field. Hot spots policing concentrates limited police resources on small geographic areas where crime is most likely to occur, drawing on deterrence theory. Social contagion theory holds that violence can spread through peer networks much like a contagious disease, meaning that disrupting influential offenders' social ties may produce second-order reductions in crime.

<details><summary>References</summary>
<ul>
<li><a href="https://phys.org/news/2026-12-largest-meta-doesnt-crime-violence.html">Largest-ever meta - review identifies what works and what doesn't to...</a></li>
<li><a href="https://crimesolutions.ojp.gov/ratedpractices/hot-spots-policing">Practice Profile: Hot Spots Policing | CrimeSolutions, National...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Mass_shooting_contagion">Mass shooting contagion - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters debated the review's individual-level focus, arguing that social contagion among adolescents and the concentration of violent crime in a tiny fraction of the population (one study cited 1% of people accounting for 63% of violent crime convictions) deserve more attention. Others raised the scope limitations, noting that large-scale crackdowns such as El Salvador's mass incarceration of gang members fall outside the review's definitional boundaries, and shared anecdotes about diversion programs like military service as alternatives to jail.

**Tags**: `#meta-analysis`, `#criminology`, `#public-policy`, `#social-science`, `#evidence-based-practice`

---

<a id="item-10"></a>
## [Google DeepMind Adds Cryptanalysis Safeguards to Gemini](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/) ⭐️ 7.0/10

Google DeepMind announced dedicated cryptanalysis safeguards for its Gemini models, Carbon and Neon, prohibiting their use to reduce the security of widely used cryptography. The policy update makes explicit that using Gemini to weaken cryptographic schemes is prohibited, and includes a broad clause about reducing complexity-class gaps that impact cryptography. This is a notable industry policy development that could set a precedent for how frontier AI labs restrict dual-use security research, affecting cryptographers, security researchers, and AI safety governance. The broad wording raises concerns that it may chill legitimate algorithm research and reinforce security-through-obscurity practices. The safeguards are being rolled out on Gemini Carbon and Neon, and the policy explicitly targets reducing the security of widely used cryptographic schemes. A particularly broad clause prohibits reducing the gap between computational complexity classes in ways that impact cryptography, which critics say could amount to a de facto ban on using AI to find faster algorithms for hard problems.

hackernews · rbinv · Dec 27, 15:01 · [Discussion](https://news.ycombinator.com/item?id=51074534)

**Background**: Modern cryptography underpins internet security, protecting private communications, financial systems, software updates, and cloud infrastructure. As AI models become more capable at mathematical reasoning and code generation, labs face pressure to prevent their use for cryptanalysis that could break widely deployed encryption. Google DeepMind's update is part of a broader trend of AI providers tightening prohibited-use policies around security-sensitive capabilities.

<details><summary>References</summary>
<ul>
<li><a href="https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/">Dedicated cryptanalysis safeguards for Gemini - deepmind.google</a></li>
<li><a href="https://www.reuters.com/legal/litigation/google-rolls-out-gemini-safeguards-curb-cryptography-risks-2026-12-27/">Google rolls out Gemini safeguards to curb cryptography risks</a></li>
<li><a href="https://www.testingcatalog.com/google-deepmind-adds-cryptanalysis-safeguards-to-gemini/">Google DeepMind adds cryptanalysis safeguards to Gemini</a></li>

</ul>
</details>

**Discussion**: Commenters debated the policy's vagueness, with one noting that reducing complexity-class gaps could amount to a de facto ban on AI finding faster algorithms for hard problems. Others raised security-through-obscurity concerns, questioned government influence given US involvement, and one noted Gemini has had the fewest false positives among frontier labs for cyber-related blocks.

**Tags**: `#AI safety`, `#cryptography`, `#policy`, `#Google DeepMind`, `#security`

---

<a id="item-11"></a>
## [Armin Ronacher's Year-End Reflection on Agentic Engineering](https://simonwillison.net/2026/Dec/27/endings-and-beginnings/) ⭐️ 7.0/10

Armin Ronacher published an end-of-year review titled "Endings and Beginnings" on December 27, 2026, examining the current state of agentic engineering and what should come next. Simon Willison highlighted the piece, agreeing with Ronacher's concern that people who have opted out of the AI conversation are precisely whose voices are most needed to guide the technology's direction. The piece raises a significant concern that AI-driven agentic engineering will disrupt open source communities across Python, Rust, and JavaScript, and argues that the people who have opted out of the conversation are the ones whose experience is most needed to steer the transition responsibly. It connects the historical fight for free and open source software to a new environment where large language models are trained on open information while companies close the doors behind them. Ronacher notes that many of his former colleagues believe he has "lost the plot," yet he writes anyway because the technology is about to have a painful impact on the communities he calls home. He acknowledges that many communities see the change as an existential threat and are not wrong about the risks, but argues that much of what is happening is also aligned with the values those communities originally fought for.

rss · Simon Willison · Dec 27, 11:54

**Background**: Agentic engineering refers to the practice of using engineering expertise to orchestrate and oversee AI agents throughout the software development process, treating agentic programming as a tool rather than a force that builds entire codebases end-to-end. Armin Ronacher is a well-known open source developer and creator of the Flask web framework, and Simon Willison is a prominent commentator on generative AI and LLMs. The open source community has been debating how AI-generated contributions and LLM training on open code create asymmetric pressure on maintainers and threaten the sustainability of volunteer-driven projects.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ibm.com/think/topics/agentic-engineering">What is agentic engineering? - IBM</a></li>
<li><a href="https://dri.es/ai-creates-asymmetric-pressure-on-open-source">AI creates asymmetric pressure on Open Source | Dries Buytaert</a></li>

</ul>
</details>

**Tags**: `#agentic-engineering`, `#open-source`, `#AI`, `#software-engineering`, `#commentary`

---

<a id="item-12"></a>
## [OpenAI adds native sound generation to ChatGPT and Codex](https://help.openai.com/en/articles/20001764-generating-sound-in-chatgpt-and-codex) ⭐️ 7.0/10

OpenAI has trained a dedicated model that lets ChatGPT and Codex generate sound effects, ambience, instrumental music, and speech from text, with the ability to layer these elements in high-fidelity stereo. The feature is available on web and desktop for subscribers on the Go plan and above, but is not yet offered through the API. This marks OpenAI's entry into native text-to-audio generation, directly competing with specialized audio startups and expanding ChatGPT's creative toolkit for game, video, and animation workflows. It also signals that audio generation is becoming a standard multimodal capability rather than a niche add-on. The model generates new audio from text and does not support editing existing recordings or voice cloning, and in ChatGPT users must enable the Work mode with a higher reasoning level to access it. Availability starts with the Go subscription tier and above, with no API access announced yet.

telegram · ai_newz · Dec 26, 22:36

**Background**: ChatGPT Go is OpenAI's low-cost subscription tier, originally launched in India in August 2025 and expanded worldwide in January 2026. Codex is OpenAI's coding agent product, and adding sound generation to it lets developers produce audio assets alongside code. OpenAI published a dedicated Sound System Card describing the model's capabilities, risks, and safety measures.

<details><summary>References</summary>
<ul>
<li><a href="https://help.openai.com/en/articles/20001764-generating-sound-in-chatgpt-and-codex">Generating sound in ChatGPT and Codex - OpenAI Help Center</a></li>
<li><a href="https://deploymentsafety.openai.com/sound">Sound System Card - OpenAI Deployment Safety Hub</a></li>
<li><a href="https://openai.com/index/introducing-chatgpt-go/">Introducing ChatGPT Go, now available worldwide - OpenAI</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#ChatGPT`, `#Codex`, `#audio-generation`, `#AI-tools`

---

<a id="item-13"></a>
## [Tinyapps.org Catalogs Sub-1.44MB Software for Windows and Mac](https://tinyapps.org/) ⭐️ 6.0/10

Tinyapps.org has been highlighted as a curated catalog of software under 1.44MB for Windows and Mac, drawing attention on Hacker News for its collection of ultra-lightweight applications. The catalog offers a valuable perspective on software minimalism and resource efficiency, reminding developers and users that powerful tools can be built within tight size constraints. It also serves as a historical archive of an era when software had to fit on a single floppy disk. The 1.44MB threshold corresponds to the capacity of a high-density 3.5-inch floppy disk, a common distribution medium in the 1990s. The catalog focuses on Windows and Mac software, and community members note that some classic applications like early Blender versions fit within this limit.

hackernews · _mpn_ · Dec 27, 13:45 · [Discussion](https://news.ycombinator.com/item?id=51073734)

**Background**: In the 1990s, software was often distributed on 3.5-inch floppy disks with a 1.44MB capacity, forcing developers to write highly efficient code. Minimalism in computing refers to designing systems that use the least hardware and software resources possible, a practice that was common when resources were expensive and limited. Today, lightweight software is valued for fast startup and low resource usage, and projects like Tinyapps.org preserve this ethos.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Floppy_disk">Floppy disk - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Minimalism_(computing)">Minimalism (computing) - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lightweight_software">Lightweight software - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters shared nostalgic anecdotes, including running a 1996-97 shareware newsletter with sub-2MB apps downloaded over a 28.8Kbps modem, and recalling that Blender 3D once fit on a 1.44MB floppy. Others pointed to related resources like the Arch Linux wiki's list of applications and a nine-year-old Hacker News discussion of the same site.

**Tags**: `#software-catalog`, `#lightweight-software`, `#retro-computing`, `#minimalism`, `#hacker-news`

---

<a id="item-14"></a>
## [New Stool Test Detects 90% of Colorectal Cancer Cases](https://www.sciencedaily.com/releases/2026/12/261220230524.htm) ⭐️ 6.0/10

A newly reported stool-based screening test detects 90% of colorectal cancer cases, according to a ScienceDaily report. The result has prompted discussion about how it compares with existing stool tests such as Cologuard and with screening colonoscopy. Stool-based tests lower the barrier to colorectal cancer screening because they can be completed at home without bowel preparation, which matters for a disease that is highly treatable when caught early. However, a 90% detection rate is not clearly better than existing multitarget stool DNA tests, so the practical impact depends on specificity and false-positive rates. The report highlights a 90% sensitivity figure but does not clearly establish superiority over Cologuard, which is widely used and reported at roughly 94% sensitivity. As commenters noted, detection sensitivity alone is incomplete without specificity, positive predictive value, or false-positive data, and stool tests do not remove precancerous polyps the way colonoscopy does.

hackernews · brandonb · Dec 27, 18:46 · [Discussion](https://news.ycombinator.com/item?id=51076855)

**Background**: Colorectal cancer screening options include colonoscopy, which can both detect and remove precancerous polyps, and stool-based tests such as FIT and multitarget stool DNA tests like Cologuard. Cologuard works by analyzing stool for DNA methylation and genetic mutations in genes such as KRAS and APC, while FIT uses antibodies to measure hemoglobin in stool. Stool tests are generally recommended for average-risk adults starting at age 45, and simulation models suggest colonoscopy offers the greatest reduction in cancer incidence and mortality when adherence is high.

<details><summary>References</summary>
<ul>
<li><a href="https://www.exactsciences.com/cancer-testing/cologuard-stool-test">Cologuard ® test | Exact Sciences</a></li>
<li><a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC10386850/">Stool-based screening tests for colorectal cancer - PMC</a></li>
<li><a href="https://www.gastroenterologyandhepatology.net/archives/september-2026/colonoscopy-vs-stool-based-testing-for-colorectal-cancer-detection/">Colonoscopy vs Stool-Based Testing for Colorectal Cancer ...</a></li>

</ul>
</details>

**Discussion**: Commenters were skeptical of the 90% figure, noting that Cologuard is already around 94% sensitive and that detection rates are meaningless without false-positive data. Several argued that colonoscopy remains preferable because it removes polyps before they become cancerous, while others praised government-mailed stool kits as a cheap, low-barrier policy.

**Tags**: `#health-tech`, `#medical-diagnostics`, `#colorectal-cancer`, `#screening`, `#hacker-news`

---

<a id="item-15"></a>
## [Windows 3.1 Source Code Leaked Online](https://www.osnews.com/story/147188/windows-3-1-source-code-leaked/) ⭐️ 6.0/10

The source code for the original RTM build of Windows 3.1 from March 1992 has reportedly leaked online, surfacing on the Internet Archive inside an old IBM OS/2 CD dump. The leak includes the core operating system files and bundled applications, and at least two coders have already shared build and booting guides. The leak offers a rare, authentic look at early-1990s Microsoft engineering practices and the codebase that helped make Windows a mainstream platform, making it a valuable artifact for retrocomputing enthusiasts, historians, and developers studying operating system design. It also raises familiar questions about the security and legal implications of leaked proprietary source code. The leaked code is described as a largely untouched Build 103 tree and reportedly includes jokes and gossip about figures such as Bill Gates, Gabe Newell, and Donald Trump. Because it is proprietary Microsoft code, its distribution and use remain legally questionable despite its historical interest.

hackernews · todsacerdoti · Dec 27, 16:58 · [Discussion](https://news.ycombinator.com/item?id=51075782)

**Background**: Windows 3.1 was released to manufacturing on April 6, 1992, as the successor to Windows 3.0, and like its predecessors it ran as a shell on top of MS-DOS. It introduced improved system stability, expanded multimedia support, TrueType fonts, and workgroup networking, and it became one of the most widely used versions of Windows before Windows 95. The series was superseded by Windows 95 in 1995.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Windows_3.1">Windows 3.1 - Wikipedia</a></li>
<li><a href="https://www.notebookcheck.net/Windows-3-1-source-code-leaks-on-the-Internet-Archive-via-an-old-IBM-OS-2-disc.1488345.0.html">Windows 3.1 source code leaks on the Internet Archive via an ...</a></li>
<li><a href="https://www.tomshardware.com/software/windows/34-year-old-windows-3-1-source-code-leaks-includes-jokes-about-donald-trumps-old-sex-scandals-bill-gates-and-gabe-newell-at-least-two-coders-have-already-shared-os-build-and-booting-guides">34-year-old Windows 3.1 source code leaks, includes jokes ...</a></li>

</ul>
</details>

**Discussion**: Commenters reacted with nostalgia and curiosity rather than deep analysis, with one noting that Windows XP and Server 2003 source code leaked about 25 years ago and is archived on the Internet Archive. Others joked about porting the code to an ESP32 microcontroller and shared links to related discussions.

**Tags**: `#Windows 3.1`, `#source code leak`, `#retrocomputing`, `#operating systems`, `#history`

---

<a id="item-16"></a>
## [Japan's Word of the Year: 'Gyurareru,' Losing Your Job to AI](https://www.nippon.com/en/articles/-/58275) ⭐️ 6.0/10

Sanseido's editors selected 'gyurareru'—a coinage combining 'singularity' with the Japanese passive ending—as their word of the year, meaning roughly 'to be singularitied' or to lose one's job to AI. The pick has sparked discussion about AI-driven labor displacement and whether the term reflects genuine public sentiment. The selection highlights how AI labor displacement has entered everyday cultural vocabulary in Japan, a country facing severe labor shortages and demographic decline. It also illustrates the gap between editorial commentary and actual public usage, raising questions about how media frames AI anxiety. The term is an editorial pick by Sanseido rather than a genuinely trending word, and commenters noted they had never heard it used in work or social contexts. Shogakukan's Top New Words list was cited as a more indicative measure of actual trending vocabulary in Japan.

hackernews · DeepLogin · Dec 27, 09:16 · [Discussion](https://news.ycombinator.com/item?id=51072023)

**Background**: The technological singularity refers to a theoretical scenario in which AI surpasses human intelligence, causing rapid and unpredictable changes to civilization. In Japan, where labor shortages and anti-immigration sentiment coexist, AI and robotics are often framed as solutions to workforce gaps. The coinage 'gyurareru' reflects growing anxiety that workers themselves may be replaced by such systems.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Technological_singularity">Technological singularity - Wikipedia</a></li>
<li><a href="https://www.ibm.com/think/topics/technological-singularity">What is the technological singularity? - IBM</a></li>

</ul>
</details>

**Discussion**: Commenters clarified that 'gyurareru' is an editorial pet word rather than a trending term, with one noting they had never heard it in real life. Others contrasted Japan's embrace of AI labor replacement—driven by labor shortages and low immigration—with India's very different automation dynamics, and expressed sadness at the term's implications.

**Tags**: `#AI`, `#labor-market`, `#Japan`, `#linguistics`, `#automation`

---

<a id="item-17"></a>
## [Dither: A New Programming Language for Creative Coding](https://dither-lang.netlify.app/) ⭐️ 6.0/10

Dither is a newly introduced programming language designed specifically for creative coding, featuring editable and runnable examples directly in the browser. Its homepage showcases native support across Windows, macOS, Linux, and the web, with automatic variable type inference and the ability to compile code directly to shaders. A dedicated language for creative coding offers artists and designers a more expressive, purpose-built tool than general-purpose languages, potentially lowering the barrier to computational art. Its browser-first, shader-compiling design positions it as a modern alternative to established frameworks like Processing and p5.js. Dither runs natively on Windows, macOS, Linux, and the web, and its standard libraries are included across all platforms. The language can compile directly to shaders and automatically infers variable types, though its differentiation from Processing and p5.js remains unclear from the available information.

hackernews · droidjj · Dec 27, 03:57 · [Discussion](https://news.ycombinator.com/item?id=51070142)

**Background**: Creative coding is a practice where artists and designers write code to generate visual art, animations, and interactive experiences. Processing, a Java-based language and environment, and p5.js, its JavaScript counterpart for the web, are the most widely used tools in this space, sharing similar principles and syntax. Dither enters this ecosystem as a new language built from the ground up for creative work, with native cross-platform support and shader compilation.

<details><summary>References</summary>
<ul>
<li><a href="https://dither-lang.netlify.app/">dither -lang.netlify.app</a></li>
<li><a href="https://trcc.timrodenbroeker.de/p5-comparison/">Processing and p5.js compared - tim rodenbröker creative coding</a></li>

</ul>
</details>

**Discussion**: Commenters on Hacker News drew comparisons to Processing and p5.js, asking what makes Dither stand out, while one noted that the repository files appear to be hand-coded rather than generated. Others praised the editable in-browser examples, with one user easily getting a tree example to 'wave in the wind,' and a broader discussion touched on whether LLMs will commodify coding and turn human coding into an art form.

**Tags**: `#creative-coding`, `#programming-languages`, `#web-development`, `#processing`, `#hacker-news`

---

<a id="item-18"></a>
## [Alex Chan self-hosts Git repos via static site generator](https://simonwillison.net/2026/Dec/27/git-repos-static/) ⭐️ 6.0/10

Alex Chan migrated their public Git projects off GitHub by serving read-only repositories through Git's dumb HTTP protocol on their own static hosting, and wrote up the technique in a blog post highlighted by Simon Willison. It shows that a full Git remote does not require a Git-aware server, giving self-hosters and open-source maintainers a cheap, low-maintenance way to publish code without depending on a platform like GitHub. The dumb protocol treats a repository as a collection of static files served over plain HTTP, so it only supports read-only access and lacks the efficiency of the smart protocol, which requires a Git-aware CGI or server module.

rss · Simon Willison · Dec 27, 12:25

**Background**: Git can transfer data between repositories using two HTTP-based protocols: the older "dumb" protocol, which needs only a standard HTTP server, and the "smart" protocol, which requires a Git-aware server component. The dumb protocol is the usual choice when serving a repository read-only over HTTP, since clients simply fetch the repository's files like any other static content.

<details><summary>References</summary>
<ul>
<li><a href="https://git-scm.com/docs/http-protocol">Git - http-protocol Documentation</a></li>
<li><a href="https://git-scm.com/book/en/v2/Git-Internals-Transfer-Protocols">Git - Transfer Protocols</a></li>

</ul>
</details>

**Tags**: `#git`, `#static-site-generator`, `#self-hosting`, `#open-source`, `#web-hosting`

---

<a id="item-19"></a>
## [Coding Agents Lower the Cost of Paying Down Technical Debt](https://simonwillison.net/2026/Dec/27/hn-51072289/) ⭐️ 6.0/10

In a Hacker News comment on an interview with Colin Percival, Simon Willison observed that since he began leaning heavily on coding agents, his tolerance for technical debt has dropped dramatically. He notes that refactoring work such as restructuring a method into a new class and updating tests, docs, and call sites can now be issued as a prompt and run as a quick side quest. This reframes technical debt from an unavoidable time trade-off into a task that can be cheaply delegated, which could change how teams decide when to take on or pay down debt. If refactoring becomes a few-minute side quest, practitioners may keep codebases cleaner and reduce long-term maintenance costs. Willison's point is that the traditional rationale for accumulating technical debt — a short-term speed advantage in exchange for paying it down later — weakens when an agent can perform the restructuring and update tests, docs, and all affected call sites in one prompt, with the human reviewing the result minutes later. The observation is a short comment rather than a deep analysis, and it does not include the linked interview context.

rss · Simon Willison · Dec 27, 10:05

**Background**: Technical debt refers to the future costs incurred by taking shortcuts or making suboptimal design decisions during software development, often as a deliberate trade-off to ship quickly. Coding agents are AI agents that operate across the software development lifecycle, handling code generation, modification, testing, debugging, documentation, and pull request preparation. AI-assisted development can increase delivery velocity but also carries quality risks, which makes the question of who reviews and validates agent-produced refactoring important.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Technical_debt">Technical debt - Wikipedia</a></li>
<li><a href="https://www.snowflake.com/en/artificial-intelligence/agents/coding-agents/">Coding Agents: What They Are and How They Work | Snowflake</a></li>
<li><a href="https://en.wikipedia.org/wiki/AI-assisted_software_development">AI-assisted software development - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#technical-debt`, `#coding-agents`, `#AI-assisted-development`, `#software-engineering`, `#hacker-news`

---
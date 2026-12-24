---
layout: default
title: "Horizon Summary: 2026-12-24 (EN)"
date: 2026-12-24
lang: en
---

> From 19 items, 10 important content pieces were selected

---

1. [Backdoor Found in Upstream anacron Since December 2025](#item-1) ⭐️ 8.0/10
2. [Dutch Court Orders Meta to Halt Smart Glasses Sales](#item-2) ⭐️ 8.0/10
3. [Nvidia to Become a Frontier AI Model Company, Jensen Huang Says](#item-3) ⭐️ 8.0/10
4. [Arm Hackintosh Gains Custom Metal Driver for AMD RDNA3 GPUs](#item-4) ⭐️ 7.0/10
5. [Janus Bead Brownian Motion Test Diagnoses Four Diseases in an Hour](#item-5) ⭐️ 7.0/10
6. [OpenAI Codex Refuses to Compose Original Music via MIDI and Code](#item-6) ⭐️ 6.0/10
7. [Hard Problem of Consciousness Lacks Empirical Correlates, Article Argues](#item-7) ⭐️ 6.0/10
8. [Ars Technica Explainer on IBM Mainframe Longevity Reposted](#item-8) ⭐️ 6.0/10
9. [Developer Rebuilds 5.3 km of Berlin Wall in 3D with AI Graffiti](#item-9) ⭐️ 6.0/10
10. [Datasette Edit brings private in-browser SQLite editing with optional AI cleanup](#item-10) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Backdoor Found in Upstream anacron Since December 2025](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

A backdoor was introduced into upstream anacron versions 2.3-46 through 2.3-53 starting in December 2025, according to an oss-security disclosure. The affected versions shipped in Ubuntu 26.10 and Kali Linux, while Debian stable releases remain unaffected. This is a confirmed supply-chain compromise of a widely deployed system utility, meaning any system running the affected package may have been exposed to remote or local code execution. It also raises serious questions about how a large, low-value change was merged into a mature package with little review. Only versions 2.3-46 through 2.3-53 are affected; Debian trixie ships 2.3-43, so Debian users not on testing or sid are safe. The malicious change appears tied to a commit fixing Debian bug 1120956, and it is unclear whether non-Debian distributions picked it up directly or only derivatives did.

hackernews · amlweems · Dec 24, 19:48 · [Discussion](https://news.ycombinator.com/item?id=51041924)

**Background**: anacron is a Linux job scheduler that runs periodic tasks on machines that are not always powered on, complementing cron by catching up on missed jobs. Supply-chain attacks like this one inject malicious code into upstream source or packages so that downstream distributions and users unknowingly ship it. The 2024 xz-utils backdoor showed how a long social-engineering campaign against a single maintainer can compromise a core Linux component, and this incident echoes that pattern.

<details><summary>References</summary>
<ul>
<li><a href="https://kolsetu.com/blog/telnyx-pypi-package-compromised">Telnyx PyPI Package Compromised: Another supply chain attack you...</a></li>
<li><a href="https://oneuptime.com/blog/post/2026-03-02-how-to-use-anacron-for-scheduling-on-systems-that-are-not-always-on/view">How to Use anacron for Scheduling on Systems That Are Not Always...</a></li>

</ul>
</details>

**Discussion**: Commenters mapped the exposure precisely, noting Debian stable is unaffected while Ubuntu 26.10 and Kali shipped the bad package, and one wondered whether Ubuntu was the real target. Others questioned why such a large, low-value change to an old stable package was merged at all, suggesting it may have been rubber-stamped, and one commenter compared the incident to the xz-utils backdoor author.

**Tags**: `#security`, `#supply-chain`, `#linux`, `#debian`, `#ubuntu`

---

<a id="item-2"></a>
## [Dutch Court Orders Meta to Halt Smart Glasses Sales](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 8.0/10

A Dutch court has ordered Meta to halt sales of its smart glasses in the Netherlands, ruling that bystanders cannot reasonably determine whether they are being filmed by ordinary-looking eyewear. The case was brought by the privacy advocacy group The Firewall through a kort geding (summary proceedings) procedure. The ruling sets a significant legal precedent for wearable cameras, potentially forcing Meta to redesign its products or exit a European market, and could inspire similar challenges across the EU. It shifts the burden of privacy protection from bystanders onto manufacturers, with broad implications for consumer tech design and privacy law. The court found that bystanders would be left with the task of determining whether any normal-looking glasses are actually Meta glasses and checking for a small LED light to ascertain if they are being filmed. Meta's glasses are designed to disable recording if users attempt to tamper with the recording indicator light, but modders have reportedly removed the LED for a fee.

hackernews · jacquesm · Dec 24, 11:23 · [Discussion](https://news.ycombinator.com/item?id=51036098)

**Background**: Meta's smart glasses, developed in partnership with Ray-Ban maker Luxottica, include a small LED indicator on the right temple that lights up when recording. Dutch law already criminalizes secretly filming strangers in public with concealed cameras and recording audio without consent (Articles 139a–b and 441b of the Penal Code). The kort geding is a fast-track Dutch court procedure for urgent relief pending the outcome of main proceedings.

<details><summary>References</summary>
<ul>
<li><a href="https://www.jamesphang.co.uk/blog/2026/1/24/bystander-privacy-and-smart-glasses-why-being-recorded-without-consent-matters">Bystander Privacy and Smart Glasses : Risks, Consent and Public...</a></li>
<li><a href="https://dutch-law.com/employment-law/interim-injunction-employment-netherlands.html">Interim injunction in Dutch employment law (kort geding)</a></li>
<li><a href="https://www.maak-law.com/litigation-netherlands/injunctions-in-the-netherlands/">Injunctions in the Netherlands - maak-law.com</a></li>

</ul>
</details>

**Discussion**: Commenters debated the ruling's scope, noting that stores and individuals already film in public with phones and CCTV, and questioned why Meta faces different treatment. Others pointed out that secretly filming strangers is already a criminal act under Dutch law, and that the lawsuit also targeted Luxottica and the Ray-Ban brand, which is popular as a status symbol.

**Tags**: `#privacy`, `#smart-glasses`, `#regulation`, `#surveillance`, `#legal`

---

<a id="item-3"></a>
## [Nvidia to Become a Frontier AI Model Company, Jensen Huang Says](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) ⭐️ 8.0/10

Jensen Huang announced that Nvidia will now operate as a frontier AI model company, marking a strategic pivot beyond its traditional GPU hardware business. The move signals that Nvidia intends to develop and offer its own advanced AI models, potentially competing with customers such as OpenAI and Anthropic. This shift could reshape the AI industry by turning a key infrastructure supplier into a direct competitor to the model developers it sells chips to, raising questions about coopetition and customer trust. It also intensifies competition in the frontier model space, where OpenAI, Anthropic, and Google currently lead. Huang also indicated that Nvidia will retain ownership of its technology through the supply chain and move toward a hardware-as-a-service subscription model, citing chip tracking and regulatory demands. The company is reportedly investing billions in open-weight models under its Nemotron line, though talent acquisition remains a major challenge.

hackernews · theanonymousone · Dec 24, 11:33 · [Discussion](https://news.ycombinator.com/item?id=51036170)

**Background**: Frontier AI models are the most advanced general-purpose models available at a given moment, typically trained on massive datasets and requiring substantial computing resources. Nvidia has long been the dominant supplier of GPUs used to train these models, selling hardware to companies like OpenAI, Anthropic, and Google. By becoming a model developer itself, Nvidia enters a coopetition dynamic where it both supplies and competes with its customers.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nvidia.com/en-us/glossary/frontier-models/">What Are Frontier AI Models and How They Work - NVIDIA</a></li>
<li><a href="https://www.microsoft.com/en-us/ai/ai-101/what-is-a-frontier-model">What is a frontier model in AI? - Microsoft AI</a></li>
<li><a href="https://hai.stanford.edu/ai-definitions/what-is-a-frontier-model">What is a Frontier Model? - Stanford HAI</a></li>

</ul>
</details>

**Discussion**: Commenters debated Nvidia's move into hardware-as-a-service and robotics inference, with some noting that factories will want on-premise inference for latency, safety, and continuity reasons. Others questioned whether Nvidia can attract the scarce talent needed to build frontier models, and warned that competing with customers has historically been risky.

**Tags**: `#Nvidia`, `#AI`, `#business-strategy`, `#hardware`, `#frontier-models`

---

<a id="item-4"></a>
## [Arm Hackintosh Gains Custom Metal Driver for AMD RDNA3 GPUs](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 7.0/10

Jeff Geerling documented building an Arm-based Hackintosh that runs Apple's XNU kernel bare metal on an Ampere Altra Max 128-core Arm CPU and boots natively via UEFI. He also wrote a native Arm Metal driver for discrete AMD RDNA3 GPUs, enabling GPU acceleration on the non-Apple hardware. The project shows that Hackintosh efforts can continue on Arm despite Apple's shift to Apple Silicon and the eventual drop of Intel support, opening a path for enthusiasts and engineers to run macOS on high-core-count Arm workstations with PCIe slots. It is a technically impressive deep-dive for systems and graphics engineers, though its impact remains niche. The system is powered by an Ampere Altra Max 128-core Arm CPU and uses a workstation with PCIe slots to host discrete AMD GPUs. Geerling notes the experience is not as smooth as Apple's own hardware, and the driver was created through a 'vibecoded' native Arm Metal implementation.

hackernews · trollied · Dec 24, 15:42 · [Discussion](https://news.ycombinator.com/item?id=51039008)

**Background**: A Hackintosh traditionally refers to running macOS on non-Apple x86 hardware, a practice that became harder as Apple moved to its own Arm-based Apple Silicon chips and dropped Intel support. Metal is Apple's low-level graphics and compute API, and writing a Metal driver is difficult because Apple does not publish detailed specifications for GPU driver authors. Running macOS on Arm non-Apple hardware requires booting the XNU kernel bare metal, which is what this project demonstrates.

**Discussion**: Commenters praised the work as impressive and noted that Metal lacks public specs for driver authors, with one offering a metal2vulkan conformance suite for testing. Others debated the value of Apple hardware versus its OS, and several expressed surprise that Hackintosh efforts survived the Apple Silicon transition, though some noted it may be more expensive than before.

**Tags**: `#hackintosh`, `#arm`, `#metal`, `#gpu-drivers`, `#apple`

---

<a id="item-5"></a>
## [Janus Bead Brownian Motion Test Diagnoses Four Diseases in an Hour](https://conductorshare.nd.edu/news/new-technology-can-diagnose-four-deadly-diseases-in-an-hour/) ⭐️ 7.0/10

Researchers at the University of Notre Dame have developed a diagnostic technology that uses micron-sized Janus beads and their Brownian motion to detect exosomes from a small blood sample, enabling the diagnosis of four deadly diseases within about an hour. The work is backed by a peer-reviewed study and represents a new point-of-care biosensing approach. If the technique scales beyond the initial four diseases, it could enable rapid, low-cost point-of-care diagnostics that require only a small blood draw, potentially shifting disease screening away from centralized labs. It also offers a credible, scientifically grounded path toward the long-promised vision of multi-disease blood tests. The assay relies on Janus beads—fluorescent beads coated on one side with metal so they are only visible when the metal faces away from the detector—whose Brownian motion changes when they bind to exosomes, small lipid vesicles used in cell signaling. The approach is described as a generalizable technique, though its scalability beyond the initial four-disease panel remains an open question.

hackernews · giuliomagnifico · Dec 24, 10:20 · [Discussion](https://news.ycombinator.com/item?id=51035653)

**Background**: Exosomes are tiny lipid bubbles released by cells that carry molecular cargo and can serve as biomarkers for disease, making them attractive targets for non-invasive diagnostics. Janus particles are microscopic beads with two distinct faces—here, one fluorescent and one metal-coated—and their diffusion behavior, known as Brownian motion, can be tracked optically. Point-of-care testing aims to deliver lab-quality results quickly and cheaply outside centralized laboratories, and biosensor-based exosome detection is an active area of research toward that goal.

<details><summary>References</summary>
<ul>
<li><a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC4899188/">Janus Particles for Biological Imaging and Sensing - PMC</a></li>
<li><a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC8621354/">Advances in Biosensors Technology for Detection and ...</a></li>
<li><a href="https://www.sciencedirect.com/science/article/pii/S0956566325002362">Biosensor-based methods for exosome detection with ...</a></li>

</ul>
</details>

**Discussion**: Commenters linked the peer-reviewed study and explained the mechanism, with one noting the technique is legitimate despite jokes about the 'single drop of blood' trope. Others questioned whether the small blood volume is really an advantage, asked how well the method generalizes beyond four diseases, and drew comparisons to Theranos while expressing hope that the vision might now be realized properly.

**Tags**: `#medical diagnostics`, `#biosensing`, `#Janus beads`, `#exosomes`, `#point-of-care testing`

---

<a id="item-6"></a>
## [OpenAI Codex Refuses to Compose Original Music via MIDI and Code](https://github.com/openai/codex/issues/70477) ⭐️ 6.0/10

Following OpenAI's Sound rollout, developers filed GitHub issue #70477 reporting that Codex models Astra-6.3 and Sol-6.2 now deliberately refuse to compose original music as MIDI, notation, or code. An OpenAI employee confirmed on X that the refusal is intended. This policy change affects developers and musicians who rely on Codex for music-related coding tasks, and it may accelerate interest in open-weight models and alternative workflows such as code-based notation tools. It also highlights growing scrutiny of arbitrary model refusals in developer tooling. The refusal applies to direct MIDI, .xm/.mod files, notation, and code-based music composition, with users quoting explicit refusal messages from the models. Some users report workarounds, such as using a custom 'skill' in Logic Pro to have the model orchestrate by ear.

hackernews · zacalot · Dec 24, 20:02 · [Discussion](https://news.ycombinator.com/item?id=51042083)

**Background**: MIDI is a standard file format for storing musical note and control data, widely used in digital audio workstations and music production. OpenAI Codex is an AI coding assistant that generates code and can also produce structured outputs like MIDI files. Open-weight models are LLMs whose parameters are publicly available for anyone to download, inspect, or fine-tune without proprietary restrictions.

<details><summary>References</summary>
<ul>
<li><a href="https://www.analyticsvidhya.com/blog/2025/04/open-weight-models/">What are Open Source and Open Weight Models ? | Analytics Vidhya</a></li>

</ul>
</details>

**Discussion**: Commenters expressed frustration but noted that such refusals may push users toward open-weight models, where they can invest effort in improving local models. Some shared workarounds, such as using a custom Logic Pro skill to get the model to orchestrate by ear, while others speculated about a shift to code-based notation tools like Tidal Cycles or Strudel.

**Tags**: `#OpenAI`, `#AI policy`, `#music generation`, `#open-weight models`, `#developer tools`

---

<a id="item-7"></a>
## [Hard Problem of Consciousness Lacks Empirical Correlates, Article Argues](https://www.astralcodexten.com/p/the-hard-problem-of-consciousness) ⭐️ 6.0/10

An Astral Codex Ten article argues that the hard problem of consciousness does not correlate with any measurable or empirical phenomenon, prompting a 176-comment Hacker News debate about definitions and the meaningfulness of the question. The debate highlights how an ill-defined philosophical term can undermine empirical research and public discussion, affecting how cognitive scientists, AI researchers, and philosophers frame questions about subjective experience. Commenters noted that 'consciousness' is used to mean wakefulness, sensory awareness, or imagination, and that the poll may conflate understanding the technical definition with judging whether the problem is interesting; the article is rated 6.0/10 and is not directly relevant to software engineering or AI/ML.

hackernews · paulpauper · Dec 23, 23:50 · [Discussion](https://news.ycombinator.com/item?id=51030842)

**Background**: In philosophy of mind, the hard problem of consciousness, coined by David Chalmers in 1994, asks how and why physical processes in the brain give rise to subjective experience, or qualia, as opposed to the 'easy problems' of explaining cognitive functions. Proponents argue that no mechanistic or behavioral explanation can account for the character of experience, often invoking thought experiments like philosophical zombies, while critics such as Daniel Dennett reject the problem as ill-posed. Neuroscientists study neural correlates of consciousness (NCC), the minimal neuronal events that regularly accompany specific conscious experiences, but these correlations do not by themselves resolve the hard problem.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Hard_problem_of_consciousness">Hard problem of consciousness</a></li>
<li><a href="https://en.wikipedia.org/wiki/Neural_correlates_of_consciousness">Neural correlates of consciousness</a></li>
<li><a href="https://en.wikipedia.org/wiki/Philosophical_zombie">Philosophical zombie - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters broadly agreed that 'consciousness' is extremely ill-defined, with some noting the term is used for wakefulness, sensory awareness, or imagination, and others arguing the poll conflates understanding Chalmers' technical definition with finding the problem interesting. Several expressed frustration that discussions feel unproductive without a shared definition, while one commenter preferred the term 'awareness' based on personal experience with mental health conditions.

**Tags**: `#philosophy`, `#consciousness`, `#cognitive-science`, `#epistemology`, `#hacker-news`

---

<a id="item-8"></a>
## [Ars Technica Explainer on IBM Mainframe Longevity Reposted](https://arstechnica.com/information-technology/2023/07/the-ibm-mainframe-how-it-runs-and-why-it-survives/) ⭐️ 6.0/10

Ars Technica published a detailed explainer in July 2023 on how IBM mainframes operate and why they remain in production decades after their introduction, and the article was reposted to Hacker News with 82 points and 25 comments. The repost offers no new developments, but the discussion adds perspectives on reliability, certification barriers, and parallels to cloud computing. The piece underscores why mainframes remain critical infrastructure for banking, insurance, and government workloads despite decades of cloud adoption, and it highlights how concepts like fault tolerance and partitioning are being reinvented in modern cloud platforms. It also draws attention to the practical barriers, such as expensive and company-oriented training, that limit the supply of new mainframe-skilled engineers. The discussion notes that IBM Power servers running AIX share some mainframe-like RAS virtues, such as surviving the loss of a clock, a service processor, or an entire CPU core, and that Kubernetes is substantially trying to reinvent mainframe computing on rackmount hardware. It also points out that mainframe certification courses are expensive and oriented toward companies rather than individuals, with no guarantee of employment afterward.

hackernews · abixb · Dec 24, 03:58 · [Discussion](https://news.ycombinator.com/item?id=51032936)

**Background**: IBM mainframes run the z/Architecture instruction set, a 64-bit complex instruction set computer architecture introduced with the z900 in late 2000, and typically run z/OS, Linux, or z/TPF, often with multiple operating systems on one system via z/VM or KVM virtualization. Their reputation rests on RAS—reliability, availability, and serviceability—which combines hardware redundancy with operating system features like storage protection and controlled maintenance to deliver high availability and fault tolerance. Logical partitions (LPARs) let a single mainframe be divided into isolated virtual systems, a capability that predates and parallels modern cloud virtualization.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Z/Architecture">z / Architecture - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Reliability,_availability_and_serviceability">Reliability, availability and serviceability - Wikipedia</a></li>
<li><a href="https://www.ibm.com/products/z/operating-systems">Mainframe Operating Systems (OS) | IBM</a></li>

</ul>
</details>

**Discussion**: Commenters broadly agreed that mainframes pioneered reliability features now being reinvented in cloud and personal computing, with one noting that liquid cooling from an old mainframe teardown still looks better than current designs and another comparing Kubernetes to mainframe computing on rackmount. A counterpoint came from a commenter considering mainframe certification as a career path, who warned that courses are expensive, company-oriented, and offer no job guarantee, while another simply dismissed the field as legacy software.

**Tags**: `#IBM mainframe`, `#systems architecture`, `#legacy systems`, `#high availability`, `#cloud computing`

---

<a id="item-9"></a>
## [Developer Rebuilds 5.3 km of Berlin Wall in 3D with AI Graffiti](https://mackgrenfell.com/berlin-wall) ⭐️ 6.0/10

A developer recreated 5.3 kilometers of the Berlin Wall in 3D, using AI to reconstruct the 1984 graffiti that once covered it. The project, shared on Hacker News, drew 188 points and 78 comments, with many users questioning the fidelity of the AI-generated artwork. The project highlights both the promise and the pitfalls of using AI to reconstruct historical artifacts, raising questions about accuracy, copyright, and the ethics of commodifying public art. It also demonstrates how 3D reconstruction can make historical sites accessible to people who cannot visit them in person. The reconstruction covers 5.3 km of the wall and relies on AI to regenerate graffiti from 1984, but commenters noted that the AI-simplified art loses detail and meaning compared to original photographs. The developer cited copyright concerns as a reason for not directly projecting original photos onto the wall.

hackernews · mektrik · Dec 24, 11:07 · [Discussion](https://news.ycombinator.com/item?id=51035998)

**Background**: The Berlin Wall, erected in 1961 and torn down in 1989, became a canvas for graffiti and political expression, especially on its western side. Photogrammetry—reconstructing 3D geometry from multiple 2D photographs—is a common technique for modeling buildings and monuments, while AI image reconstruction is increasingly used to restore or infer missing details in historical imagery.

<details><summary>References</summary>
<ul>
<li><a href="https://hitechconsultingengineers.com/technology/photogrammetry">Photogrammetry for Buildings — Photos Into Measurable Models ...</a></li>
<li><a href="https://imagegpt.com/tools/historical-reconstruction-with-ai">Historical Reconstruction With AI - Free Online Tool | ImageGPT</a></li>

</ul>
</details>

**Discussion**: Commenters largely praised the ambition but criticized the AI-reconstructed graffiti as oversimplified and missing much of the original character, with some suggesting projecting original photographs where possible. Others raised ethical concerns about personal graffiti being commodified and fed through an algorithm, while one user shared a personal memory of walking through Berlin shortly after the wall fell.

**Tags**: `#3D reconstruction`, `#Berlin Wall`, `#graffiti`, `#AI art`, `#historical preservation`

---

<a id="item-10"></a>
## [Datasette Edit brings private in-browser SQLite editing with optional AI cleanup](https://simonwillison.net/2026/Dec/23/datasette-edit/) ⭐️ 6.0/10

Simon Willison released Datasette Edit (edit.datasette.io) as Day 23 of the Datasette Advent series, a browser-based tool for creating, modifying, and cleaning SQLite database files. It evolved from Datasette Lite and adds optional AI-powered exploration and cleaning through a Datasette Agent backend connected to the user's existing OpenRouter account. The tool lowers the barrier to working with SQLite by letting users edit databases entirely in the browser without uploading data to a server, while the optional AI layer offers assisted data cleaning for users who want it. It also demonstrates how the Datasette ecosystem is extending from read-only exploration into private, client-side data manipulation. Datasette Edit runs editing tools entirely in the browser, and users can open an existing database, import CSV, TSV, or JSON files, or start from scratch, with data staying private and not uploaded to a server. The AI features are opt-in and require a Datasette Agent backend plus the user's own OpenRouter account.

rss · Simon Willison · Dec 23, 23:55

**Background**: Datasette is an open-source tool for exploring and publishing data built on SQLite, and Datasette Lite is a port that runs the full Datasette Python application directly in the browser using WebAssembly and Pyodide. OpenRouter is a marketplace that routes requests across many AI models and providers, and Datasette Agent is a backend that connects Datasette to such AI models. Datasette Edit builds on these pieces to add in-browser editing and optional AI-assisted cleaning.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/simonw/datasette-lite">GitHub - simonw/datasette-lite: Datasette running in your ...</a></li>
<li><a href="https://lite.datasette.io/">Datasette</a></li>
<li><a href="https://edit.datasette.io/">Datasette Edit: create, edit and clean SQLite databases in ...</a></li>

</ul>
</details>

**Tags**: `#datasette`, `#sqlite`, `#webassembly`, `#ai-tools`, `#browser-apps`

---
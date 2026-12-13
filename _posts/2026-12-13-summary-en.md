---
layout: default
title: "Horizon Summary: 2026-12-13 (EN)"
date: 2026-12-13
lang: en
---

> From 13 items, 11 important content pieces were selected

---

1. [OpenAI Releases Preprint and Lean Formalization Claiming Proof of abc Conjecture](#item-1) ⭐️ 10.0/10
2. [OpenAI's Extended Riemann Hypothesis proof passes Lean checks](#item-2) ⭐️ 9.0/10
3. [MediaTek Wi-Fi driver flaws enable WPA2/WPA3 bypass and SAE key recovery](#item-3) ⭐️ 9.0/10
4. [Casey Handmer uses GPU image matching to find re-used images in Alzheimer's papers](#item-4) ⭐️ 8.0/10
5. [Home Assistant 2026.12.2 fixes critical orjson vulnerabilities](#item-5) ⭐️ 8.0/10
6. [TableTop-Beamer adds atmospheric projection mapping to board games](#item-6) ⭐️ 7.0/10
7. [Zinc: An OCaml Bytecode CPU Implemented on FPGA](#item-7) ⭐️ 7.0/10
8. [Seagate sells out next year's HDD supply, raises prices to test demand](#item-8) ⭐️ 7.0/10
9. [Microsoft Edge simplifies PWA discovery and installation](#item-9) ⭐️ 6.0/10
10. [Ask HN: Favorite Niche Books Spark Diverse Recommendations](#item-10) ⭐️ 6.0/10
11. [Datasette adds 'Sign in with Bluesky' via new AT Protocol plugin](#item-11) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [OpenAI Releases Preprint and Lean Formalization Claiming Proof of abc Conjecture](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 10.0/10

OpenAI has published a preprint and a large Lean formalization claiming a proof of the abc conjecture, along with related results including the Extended Riemann Hypothesis. The formalization totals roughly 100,000 lines of Lean code, with about 27,000 lines for the abc conjecture and 70,000 lines for transcendence results, excluding mathlib. If verified, this would resolve one of the most important open problems in Diophantine analysis and mark a major milestone for AI-assisted theorem proving. The release also reportedly provides a second independent proof of the Riemann Hypothesis within weeks, intensifying competition among AI labs in mathematics. The Lean formalization has been successfully compiled by Andrew Sutherland, but as of December 2026 it has not yet been verified by the mathematical community. The preprint also notes a connection between number theory and the Euclidean geometry of tensors, and references a prior announcement by Levent Alpöge of Claude-assisted results on related problems.

hackernews · asdfologist · Dec 12, 18:11 · [Discussion](https://news.ycombinator.com/item?id=50867875)

**Background**: The abc conjecture, formulated by Oesterlé and Masser in the 1980s, states that for coprime positive integers a, b, c with a+b=c, the product of their distinct prime factors cannot often be much smaller than c. It is considered one of the most important unsolved problems in number theory and implies many famous results, including Fermat's Last Theorem for sufficiently large exponents. A claimed proof by Shinichi Mochizuki in 2012 is regarded as incomplete by the mainstream community. Lean is an interactive theorem prover used to formally verify mathematical proofs, and the Extended Riemann Hypothesis generalizes the Riemann Hypothesis to Dedekind zeta functions of number fields.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Abc_conjecture">Abc conjecture</a></li>
<li><a href="https://en.wikipedia.org/wiki/Extended_Riemann_hypothesis">Extended Riemann hypothesis</a></li>
<li><a href="https://en.wikipedia.org/wiki/Proof_assistant">Proof assistant - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters highlighted that Euclidean geometry of tensors underlies many recent breakthroughs, including the abc conjecture, Vojta's conjecture, Schanuel's conjecture, and the Extended Riemann Hypothesis. Some noted the remarkable coincidence of two distinct proofs of the Riemann Hypothesis within three weeks, while others questioned why Levent Alpöge pre-announced results without releasing them, speculating about competitive pressure among labs.

**Tags**: `#mathematics`, `#abc-conjecture`, `#Lean`, `#formal-verification`, `#AI-for-math`

---

<a id="item-2"></a>
## [OpenAI's Extended Riemann Hypothesis proof passes Lean checks](https://math.mit.edu/~drew/erh/) ⭐️ 9.0/10

OpenAI's claimed proof of the Extended Riemann Hypothesis has reportedly passed verification in the Lean theorem prover, according to a page hosted at MIT. The result, if confirmed, would mark a significant milestone for AI-generated mathematics. A machine-verified proof of a long-standing open problem in number theory would demonstrate that AI can contribute to cutting-edge mathematical research, potentially transforming how theorems are proved and verified. It also raises questions about the role of AI in mathematics and the reliability of formal verification. The proof reportedly contains five 'sorry' placeholders, which are typically used to admit unproven steps in Lean, raising concerns about the completeness of the verification. Community members also note that the proof has yet to be checked across multiple independent Lean kernels.

hackernews · pelican0 · Dec 12, 22:48 · [Discussion](https://news.ycombinator.com/item?id=50870672)

**Background**: The Extended Riemann Hypothesis (ERH) is a generalization of the Riemann Hypothesis to Dedekind zeta-functions of number fields, and proving it would have deep implications for number theory. Lean is an open-source proof assistant and functional programming language used to formally verify mathematical proofs, ensuring every step follows from axioms. AI systems have recently begun generating proofs that can be checked by such tools, but the validity and significance of these proofs remain debated.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Extended_Riemann_hypothesis">Extended Riemann hypothesis</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lean_theorem_prover">Lean theorem prover</a></li>
<li><a href="https://phys.org/news/2026-12-ai-generated-math-proof.html">How computers can check an AI-generated math proof</a></li>

</ul>
</details>

**Discussion**: Commenters expressed both excitement and skepticism: some compared AI-generated proofs to 'vibe coding,' suggesting they may become more polished over time, while others questioned the value of proofs that may not provide human insight. Concerns were raised about the use of 'sorry' placeholders and the need for verification across multiple kernels to achieve near-certainty.

**Tags**: `#AI`, `#mathematics`, `#Lean`, `#theorem-proving`, `#OpenAI`

---

<a id="item-3"></a>
## [MediaTek Wi-Fi driver flaws enable WPA2/WPA3 bypass and SAE key recovery](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 9.0/10

Security researchers disclosed multiple vulnerabilities in MediaTek's proprietary mt_wifi access-point driver, including a WPA2/WPA3 authentication bypass (CVE-2025-20674), passive recovery of WPA3 session keys via a weak 32-bit LFSR, and a pre-authentication denial-of-service. The flaws affect numerous routers and access points using MediaTek chips, and some remain unpatched in examined firmware images. MediaTek is one of the most widely used suppliers of Wi-Fi SoCs for consumer routers and access points, so these pre-auth remote flaws could expose a vast number of networks to authentication bypass and key recovery attacks. The lack of complete patches in some firmware means many devices may remain vulnerable in the wild. The WPA2 bypass is tracked as CVE-2025-20674, and the fix in MediaTek's 7.6.7.3 source was reportedly absent from all 7.6.x firmware images examined. The SAE key recovery exploits a 32-bit LFSR seeded once from jiffies, allowing passive recovery of WPA3 session keys, and the pre-auth DoS can crash or flood access points without valid credentials.

hackernews · throwaway887228 · Dec 12, 17:42 · [Discussion](https://news.ycombinator.com/item?id=50867581)

**Background**: WPA2 and WPA3 are Wi-Fi security protocols; WPA3 uses SAE (Simultaneous Authentication of Equals) to resist offline dictionary attacks. The mt_wifi driver is MediaTek's closed-source access-point driver used in many routers and favored by OpenWrt. A pre-authentication vulnerability can be exploited before a device completes the login or association process, making it remotely reachable without credentials.

**Discussion**: Commenters highlighted the severity given MediaTek's ubiquity in routers and OpenWrt devices, and noted a similar Broadcom Wi-Fi stack flaw that allowed unauthenticated remote code execution but has no CVE because Broadcom deemed it unnecessary. Others shared real-world exposure anecdotes, such as a GL.iNet router with SSH exposed and default firewall ACCEPT, and pointed to a detailed write-up by the author.

**Tags**: `#security`, `#wifi`, `#mediatek`, `#vulnerability`, `#networking`

---

<a id="item-4"></a>
## [Casey Handmer uses GPU image matching to find re-used images in Alzheimer's papers](https://science.caseyhandmer.com/alzheimers/) ⭐️ 8.0/10

Casey Handmer published an analysis using GPU-based image matching to detect re-used images across Alzheimer's research papers, matching every image region from the same researcher against every other region while allowing for cropping, rescaling, rotation, mirroring, recolouring, and contrast inversion. This work demonstrates a scalable, automated approach to image forensics that could be applied to entire scientific literature, potentially exposing widespread image manipulation and strengthening research integrity across fields. The method uses GPU acceleration to perform exhaustive pairwise comparisons of image regions, accounting for common transformations like cropping and rotation; however, retracted papers often lose their figure files, and many NIH author manuscripts never had them, which limits the scope of such analyses.

hackernews · momentmaker · Dec 12, 21:44 · [Discussion](https://news.ycombinator.com/item?id=50870018)

**Background**: Image manipulation in scientific papers, such as duplicating or altering figures, is a known form of research misconduct that is difficult to detect manually. GPU-accelerated image matching and AI-based tools are emerging to automate the detection of such anomalies across large volumes of literature.

<details><summary>References</summary>
<ul>
<li><a href="https://science.caseyhandmer.com/alzheimers/">I found dozens of re-used images in Alzheimer ' s papers</a></li>
<li><a href="https://www.the-scientist.com/detecting-research-misconduct-in-the-age-of-artificial-intelligence-72300">Detecting Research Misconduct in the Age of Artificial ...</a></li>
<li><a href="https://www.frontiersin.org/journals/artificial-intelligence/articles/10.3389/frai.2025.1644098/full">Frontiers | AI for scientific integrity: detecting ethical ...</a></li>

</ul>
</details>

**Discussion**: Commenters largely praised the work, with one Alzheimer's researcher correcting the misconception that a few falsified papers derailed the amyloid hypothesis, while others predicted AI will systematically expose low-integrity research and debated extending the method to all images regardless of authorship; some criticized the article's AI-generated writing style.

**Tags**: `#research-integrity`, `#image-forensics`, `#alzheimers`, `#gpu-computing`, `#scientific-misconduct`

---

<a id="item-5"></a>
## [Home Assistant 2026.12.2 fixes critical orjson vulnerabilities](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/) ⭐️ 8.0/10

Home Assistant released version 2026.12.2 on December 11, 2026, as a critical security patch addressing vulnerabilities in the orjson Python library used by the platform. The update follows Trail of Bits' December 10 disclosure of unpatched flaws in orjson that allow arbitrary code execution and JSON cache poisoning. Because Home Assistant is widely deployed for home automation and often exposed to untrusted data, these vulnerabilities could let attackers execute code or forge admin tokens on affected installations. The patch underscores the supply-chain risk that popular Python libraries pose to downstream open-source platforms. Trail of Bits and OpenAI independently discovered the orjson flaws and demonstrated code execution; no upstream patch exists, so Trail of Bits is offering a fork called meteorjson through May 31, 2027. Home Assistant users are urged to update to 2026.12.2 or later as soon as possible.

hackernews · coryalthoff · Dec 12, 17:04 · [Discussion](https://news.ycombinator.com/item?id=50867211)

**Background**: orjson is a fast, correct JSON library for Python that supports dataclasses, datetimes, and numpy, and it is used by Home Assistant to serialize and parse JSON data. JSON (JavaScript Object Notation) is a common data format for exchanging information between applications, and flaws in parsers can be exploited when handling untrusted input. Home Assistant is an open-source home automation platform that integrates many devices and services, making its dependencies part of a broad attack surface.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/">Unpatched critical vulnerabilities in orjson - The Trail of ...</a></li>
<li><a href="https://www.home-assistant.io/blog/2026/12/02/release-202612/">2026 . 12 : Under cover 🪟 - Home Assistant</a></li>
<li><a href="https://cybersecuritynews.com/python-json-library-orjson-flaws/">Critical Python JSON Library orjson Flaws Let Hackers Execute ...</a></li>

</ul>
</details>

**Discussion**: Commenters praised Home Assistant's upgrade process as simple and reliable, with one noting it takes a backup and links to release notes. Others highlighted related discussions on the orjson bug and remote-access security, while one user questioned whether a monolithic platform like Home Assistant still makes sense in the AI era, suggesting custom modules might be easier to assemble.

**Tags**: `#security`, `#home-assistant`, `#orjson`, `#vulnerability`, `#open-source`

---

<a id="item-6"></a>
## [TableTop-Beamer adds atmospheric projection mapping to board games](https://github.com/McFredward/TableTop-Beamer) ⭐️ 7.0/10

TableTop-Beamer is an open-source project that uses a projector and camera to overlay dynamic visuals onto physical tabletop board games, creating atmospheric projection mapping. It was shared on GitHub and discussed on Hacker News, where it received 326 points and 62 comments. This project demonstrates a practical, low-cost approach to spatial augmented reality for tabletop gaming, potentially enhancing immersion and aiding learning for complex games. It also sparks debate about the role of technology in board games and the burden on game masters. The system combines a projector and camera to interpret the game state and project appropriate visuals, similar to setups like Dynamicland/Realtalk. Community members noted that modern projectors are brighter and cheaper, making such DIY projects more feasible.

hackernews · coconutrandom · Dec 12, 17:02 · [Discussion](https://news.ycombinator.com/item?id=50867196)

**Background**: Projection mapping is a technique that turns irregularly shaped objects into display surfaces for video projection, often used in art and advertising. In the context of board games, it can overlay digital information onto physical components, enhancing the gaming experience. Similar concepts include spatial augmented reality and tabletop displays.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Projection_mapping">Projection mapping</a></li>
<li><a href="https://www.researchgate.net/publication/317049986_A_Projector-Camera_System_for_Augmented_Card_Playing_and_a_Case_Study_with_the_Pelmanism_Game">(PDF) A Projector - Camera System for Augmented Card Playing and...</a></li>

</ul>
</details>

**Discussion**: Commenters compared the project to Dynamicland/Realtalk and Tilt Five, noting its potential for gaming. Some expressed concern that such technology burdens game masters with extra prep work, while others saw value in using it to help new players learn complex games.

**Tags**: `#projection-mapping`, `#board-games`, `#computer-vision`, `#DIY-hardware`, `#interactive-media`

---

<a id="item-7"></a>
## [Zinc: An OCaml Bytecode CPU Implemented on FPGA](https://www.tunbury.org/2026/12/02/zinc-fpga/) ⭐️ 7.0/10

A project called Zinc implements a CPU whose instruction set is OCaml bytecode directly on a Nexys A7 FPGA board, as described in a blog post from December 2026. The name references Xavier Leroy's 1990 ZINC abstract machine, which still underpins the ocamlrun bytecode interpreter. This work pushes language runtime support down to the hardware level, suggesting a path toward a hardware-rooted trust chain for software bootstrapping. It is relevant to compiler and systems researchers interested in reducing the trusted computing base and to the OCaml community exploring unconventional execution targets. The design targets the Nexys A7 FPGA board and uses OCaml bytecode as the native instruction set, meaning programs compiled by ocamlc could in principle run directly on the hardware. The project is a niche systems experiment rather than a production platform, and details such as clock speed, resource utilization, and supported bytecode subset are not covered in the available summary.

hackernews · UncleOxidant · Dec 12, 21:13 · [Discussion](https://news.ycombinator.com/item?id=50869674)

**Background**: OCaml is a general-purpose, high-level, multi-paradigm programming language created in 1996 by Xavier Leroy and others. Its bytecode compiler targets a stack-based virtual machine derived from the ZINC abstract machine, which Leroy introduced in 1990 for Caml Light and which ocamlrun still implements today. An FPGA is a field-programmable gate array, a chip whose logic can be configured after manufacturing using hardware description languages such as VHDL or Verilog. Implementing a bytecode machine directly in FPGA logic turns the language runtime into a hardware component rather than software running on a conventional CPU.

<details><summary>References</summary>
<ul>
<li><a href="https://www.tunbury.org/2026/12/02/zinc-fpga/">ZINC: an OCaml bytecode CPU on a Nexys A7 | Tunbury.ORG</a></li>
<li><a href="https://en.wikipedia.org/wiki/OCaml">OCaml - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Field-programmable_gate_array">Field - programmable gate array - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters connected the project to broader bootstrapping and trust-root ideas: one described using a minimal Haskell or OCaml/ZINC as a GCC bootstrap and imagined starting that process at the hardware level. Another shared a similar past project implementing the Warren Abstract Machine for Prolog on an FPGA, while others noted the idea's resemblance to .NET IL execution and the JavaStation.

**Tags**: `#FPGA`, `#OCaml`, `#bytecode`, `#hardware`, `#compilers`

---

<a id="item-8"></a>
## [Seagate sells out next year's HDD supply, raises prices to test demand](https://www.tomshardware.com/pc-components/hdds/seagate-has-sold-out-all-of-next-years-hdd-supply-keeps-raising-prices-to-test-demand-and-still-hasnt-hit-a-price-ceiling-margins-surge-from-20-percent-to-60-percent-amid-14-quarter-shortage) ⭐️ 7.0/10

Seagate has sold out its entire HDD supply for the next year and continues to raise prices to test demand, with gross margins surging from 20% to 60% over a 14-quarter shortage period. This signals a severe supply-demand imbalance in the storage market, leading to higher prices for consumers and businesses, and potentially affecting data center expansion and PC upgrade plans. Seagate has not yet hit a price ceiling despite successive increases, and HAMR technology is expected to represent about 50% of data-center exabyte shipments this quarter, with 50TB Gen 3 qualification targeted for late 2025.

hackernews · haunter · Dec 13, 01:05 · [Discussion](https://news.ycombinator.com/item?id=50871734)

**Background**: A global memory supply shortage that began in 2025, driven by AI demand and supply constraints, has affected both DRAM and NAND flash, and now extends to HDDs. HAMR (Heat-Assisted Magnetic Recording) is a next-generation technology that increases storage density by heating the disk during writes.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/2025–present_global_memory_supply_shortage">2025–present global memory supply shortage - Wikipedia</a></li>
<li><a href="https://www.tomshardware.com/pc-components/hdds/seagate-has-sold-out-all-of-next-years-hdd-supply-keeps-raising-prices-to-test-demand-and-still-hasnt-hit-a-price-ceiling-margins-surge-from-20-percent-to-60-percent-amid-14-quarter-shortage">Seagate has sold out all of next year's HDD supply, keeps ...</a></li>
<li><a href="https://gazewire.com/technology-innovation/semiconductors/seagate-sells-out-2025-hdd-output-as-margins-triple-on-persistent-shortage">Seagate Sells Out 2025 HDD Supply, Margins Hit 60% — GazeWire</a></li>

</ul>
</details>

**Discussion**: Commenters expressed frustration over high prices, with some questioning whether the shortage is driven by resellers stocking up versus genuine enterprise demand. Others shared strategies like buying refurbished enterprise drives, and some lamented the lack of competition in the HDD market.

**Tags**: `#hardware`, `#storage`, `#supply-chain`, `#pricing`, `#market-dynamics`

---

<a id="item-9"></a>
## [Microsoft Edge simplifies PWA discovery and installation](https://blogs.windows.com/msedgedev/2026/12/10/making-the-web-a-better-place-to-discover-and-install-apps/) ⭐️ 6.0/10

Microsoft Edge announced improvements to make Progressive Web App (PWA) discovery and installation easier for users. The blog post highlights a more streamlined process for finding and installing PWAs directly from the browser. This update could increase PWA adoption by reducing friction in the installation process, benefiting both users and developers who rely on web apps. It also signals Microsoft's continued investment in the PWA ecosystem as a bridge between web and native experiences. The announcement is part of Edge's broader effort to improve web app discoverability, but the linked demo app (yap.town) does not actually implement the new functionality, and its HTML contains a commented-out origin trial for an HTML <install> element that expired in October 2026. WebKit has expressed opposition to the proposed <install> element, indicating cross-browser support may be limited.

hackernews · sandromaglione · Dec 13, 00:21 · [Discussion](https://news.ycombinator.com/item?id=50871407)

**Background**: Progressive Web Apps (PWAs) are web applications that can be installed on a device and run as standalone apps, offering offline capabilities and a more app-like experience. Microsoft Edge has been a strong supporter of PWAs, integrating them with Windows and providing tools for developers. The proposed HTML <install> element would allow websites to trigger installation prompts directly, but browser vendors like WebKit (Safari) have raised concerns about user experience and potential abuse.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Progressive_web_app">Progressive web app - Wikipedia</a></li>
<li><a href="https://learn.microsoft.com/en-us/microsoft-edge/progressive-web-apps/">Overview of Progressive Web Apps (PWAs) - Microsoft Edge ...</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters questioned the authenticity of the demo, noting that the linked app doesn't implement the feature and may have removed it. Some expressed excitement about PWA improvements but worried that letting sites control installation could enable scams, while others highlighted privacy benefits of web apps on platforms like GrapheneOS.

**Tags**: `#PWA`, `#Microsoft Edge`, `#web platform`, `#browser technology`, `#app installation`

---

<a id="item-10"></a>
## [Ask HN: Favorite Niche Books Spark Diverse Recommendations](https://news.ycombinator.com/item?id=50865757) ⭐️ 6.0/10

An Ask HN thread titled "What are your favorite niche books?" gathered 352 points and 414 comments, where users shared overlooked but fascinating books across many domains, often with personal anecdotes about how these books shaped their thinking or careers. This discussion highlights the value of interdisciplinary and non-mainstream reading for hackers and technologists, offering a curated list of books that can provide fresh perspectives and deep insights beyond typical technical literature. The thread includes recommendations such as Harold McGee's "On Food and Cooking" for applying science to culinary arts, Humberto Maturana and Francisco Varela's "The Tree of Knowledge" for biological cognition, Christopher Alexander's "A Pattern Language" for design and architecture, and the Oxford Handbook series for academic overviews.

hackernews · Rocka24 · Dec 12, 14:19

**Background**: Ask HN is a recurring Hacker News feature where the community poses open-ended questions, often eliciting rich discussions. Niche books are those that are relatively unknown to the general public but highly valued by specialists for their unique insights. Such threads are popular because they aggregate diverse, community-validated recommendations that go beyond bestseller lists.

**Discussion**: Commenters shared personal stories: a chef described how "On Food and Cooking" helped him understand protein denaturation and improve his soufflés; another credited "The Tree of Knowledge" with opening up a 15-year exploration of related studies; others praised "A Pattern Language" for its human-centered design principles and the Oxford Handbook series for accessible academic summaries.

**Tags**: `#books`, `#hacker-news`, `#recommendations`, `#learning`, `#community-discussion`

---

<a id="item-11"></a>
## [Datasette adds 'Sign in with Bluesky' via new AT Protocol plugin](https://simonwillison.net/2026/Dec/12/sign-in-with-bluesky/) ⭐️ 6.0/10

Simon Willison released datasette-auth-atproto 0.1 on December 12, 2026, a new Datasette plugin that enables 'Sign in with Bluesky' or any other AT Protocol identity. The plugin is the subject of Advent Day 12 video, which also introduces Datasette's permissions system. This plugin simplifies authentication by eliminating the need to configure OAuth providers with third-party services, making it easier to add decentralized identity to Datasette instances. It reflects a growing trend toward using AT Protocol for portable, self-sovereign identity beyond social networking. Unlike datasette-auth-github, the plugin requires no setup—install it and it works immediately. Users enter their Bluesky handle (e.g., alice.bsky.social) or DID, and are redirected to their own account's authorization server to approve sign-in, supporting any AT Protocol PDS including self-hosted ones.

rss · Simon Willison · Dec 12, 23:54

**Background**: Datasette is an open-source tool for exploring and publishing data, built by Simon Willison. The AT Protocol is an open, decentralized protocol for social networking that underpins Bluesky, using server-agnostic identities to enable portability. Datasette's permissions system controls access to data and actions, and plugins like this one integrate with it to provide authentication.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/AT_Protocol">AT Protocol</a></li>
<li><a href="https://docs.datasette.io/en/stable/authentication.html">Authentication and permissions - Datasette documentation</a></li>
<li><a href="https://github.com/datasette/datasette-auth-atproto">GitHub - datasette/datasette-auth-atproto: Sign into ...</a></li>

</ul>
</details>

**Tags**: `#datasette`, `#authentication`, `#bluesky`, `#at-protocol`, `#permissions`

---
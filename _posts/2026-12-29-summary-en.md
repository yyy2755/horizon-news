---
layout: default
title: "Horizon Summary: 2026-12-29 (EN)"
date: 2026-12-29
lang: en
---

> From 18 items, 16 important content pieces were selected

---

1. [Anthropic engineer confirms encrypted trojan-like binary in Claude Desktop](#item-1) ⭐️ 9.0/10
2. [Linux man-pages maintainer halts work as funding dries up](#item-2) ⭐️ 8.0/10
3. [Ansible Galaxy Registry Breached via Zero-Day, Packages Potentially Compromised](#item-3) ⭐️ 8.0/10
4. [OpenSSH 10.7: Massive Security Fixes, Post-Quantum Shift, Compression Removed](#item-4) ⭐️ 8.0/10
5. [Researchers Hack Starlink Terminal, SpaceX Patches Same Day](#item-5) ⭐️ 8.0/10
6. [Claymation: A Three.js Tool for Stop-Motion Animation](#item-6) ⭐️ 7.0/10
7. [DeepSeek Engineer's Essay Sparks Debate on Open Models](#item-7) ⭐️ 7.0/10
8. [Anthropic Accused of Stealing Research and Banning Accounts](#item-8) ⭐️ 7.0/10
9. [Hacker News Debates "DeClaude" Protest Site and AI Vendor Lock-In](#item-9) ⭐️ 6.0/10
10. [New Polymarket accounts tripled to 32.5% of YES buyers before Cuba strike](#item-10) ⭐️ 6.0/10
11. [Crowdsourced 'Fraude' Site Catalogs Anthropic UI/UX Missteps](#item-11) ⭐️ 6.0/10
12. [Public Domain Review Lists Works Entering Public Domain in 2027](#item-12) ⭐️ 6.0/10
13. [Investigation: Regulators Blamed X2 Brain Injuries on Riders](#item-13) ⭐️ 6.0/10
14. [PLOS Study Examines Mosquito Biting Preferences at Music Festival](#item-14) ⭐️ 6.0/10
15. [Developer Ports Classic cRPGs to Miyoo Flip Handheld](#item-15) ⭐️ 6.0/10
16. [QBasically: Browser-Based QBASIC IDE Emulator Sparks Nostalgia](#item-16) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Anthropic engineer confirms encrypted trojan-like binary in Claude Desktop](https://twitter.com/addyosmani/status/2137276318526148657) ⭐️ 9.0/10

An Anthropic engineer confirmed that Claude Desktop shipped an encrypted binary named resources/umber-finch.bin (255 KB) that contains ciphertexts with no local decryption key. When enabled server-side, the app receives a decryption key via /device_check_token, decrypts the payload in memory, and sends an encrypted report back to Anthropic. This revelation has sparked intense debate about transparency, vendor trust, and the security risks of AI coding agents that have shell access to users' machines. It raises concerns that a widely-used AI tool could execute hidden, remotely controlled code, potentially undermining user confidence in Anthropic and similar AI providers. The binary is 255 KB and contains ciphertexts without a local decryption key; the decryption key is delivered server-side via /device_check_token, and the resulting report is sent back encrypted so that even network traffic inspection cannot reveal its contents. The payload is decrypted in memory and executed, which could enumerate machine data and exfiltrate it.

hackernews · stefan_ · Dec 28, 02:32 · [Discussion](https://news.ycombinator.com/item?id=51080837)

**Background**: Claude Desktop is Anthropic's desktop application for its AI assistant, and Claude Code can run directly within it, giving the agent access to local files and shell commands. AI coding agents with shell access inherit the developer's permissions and can execute arbitrary commands, making them a significant security risk if compromised. A trojan horse is malware that disguises itself as a normal program to mislead users about its true intent, and supply chain attacks like SolarWinds have shown how trusted update channels can be abused.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51080837">Anthropic engineer confirms putting a trojan in Claude Desktop</a></li>
<li><a href="https://www.ethicalhat.com/securing-ai-coding-agents-shell-access-secrets-git-and-production-credentials/">Securing AI Coding Agents : Shell Access , Secrets, Git... | EthicalHat</a></li>
<li><a href="https://en.wikipedia.org/wiki/Trojan_horse_(computing)">Trojan horse (computing) - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters expressed strong distrust and concern, with some calling the encrypted payload a 'trojan' and vowing to uninstall the app. Many argued that any AI coding agent with shell access is effectively a RAT (remote access trojan) if the inference provider is compromised, and criticized Anthropic's 'we are the good guys' justification for opaque code. Others noted that compiling JavaScript to an AOT binary makes it harder for users to inspect behavior, and that high-stakes data protection makes such practices unacceptable.

**Tags**: `#AI security`, `#Anthropic`, `#Claude Desktop`, `#supply chain trust`, `#privacy`

---

<a id="item-2"></a>
## [Linux man-pages maintainer halts work as funding dries up](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 8.0/10

Alejandro Colomar, the maintainer of the Linux man-pages project and the shadow utilities, announced that he is temporarily and indefinitely stopping work on both projects because economic support has fallen from five sponsors to three. The announcement was made on the Linux man-pages mailing list and quickly drew widespread attention. The Linux man-pages are the primary reference documentation for system calls, library functions, and kernel interfaces that developers rely on daily, so losing funded stewardship leaves a critical piece of the open-source ecosystem without active maintenance. The situation highlights the broader fragility of documentation work in open source, where essential but less glamorous projects often struggle to attract sustainable funding. Colomar cited that sponsorship had dropped from five to three, making the work economically unsustainable, and his pause covers both the Linux man-pages project and the shadow utilities (such as useradd and pwck). The Linux man-pages project was previously maintained by Michael Kerrisk from 2004 to 2021 before Colomar took over.

hackernews · LawnGnome · Dec 28, 20:16 · [Discussion](https://news.ycombinator.com/item?id=51093501)

**Background**: The Linux man-pages project provides the manual pages that document the interfaces developers use to work with the Linux kernel and the GNU C library, serving as a canonical reference for system calls and C library functions. The shadow utilities are a set of tools administrators use to manage user accounts, such as creating accounts with useradd and checking password files with pwck. Open-source documentation projects like these are typically maintained by a small number of individuals who depend on sponsorship or donations to sustain their work.

<details><summary>References</summary>
<ul>
<li><a href="https://lwn.net/Articles/1116771/">A pause for man-pages maintenance - lwn.net</a></li>
<li><a href="https://fosswire.org/news/linux-man-pages-maintainer-alejandro-colomar-pauses-work-as">Linux man-pages maintainer Alejandro Colomar pauses work as ...</a></li>
<li><a href="https://runtimewire.com/article/linux-man-pages-maintainer-stops-work-as-sponsors-fall-from-five-to-three">Linux man-pages maintainer stops work as sponsors fall from ...</a></li>

</ul>
</details>

**Discussion**: Commenters debated the role of AI in technical writing, with some noting that documentation engineers have been heavily affected by layoffs while others shared mixed experiences using LLMs like Claude for documentation projects, citing issues with organization and over-explanation. Several participants expressed nostalgia for the clarity of well-maintained man pages and highlighted community efforts such as matheusmoreira's liblinux project to document Linux system calls with a combination of AI and human writing.

**Tags**: `#linux`, `#documentation`, `#open-source`, `#funding`, `#ai`

---

<a id="item-3"></a>
## [Ansible Galaxy Registry Breached via Zero-Day, Packages Potentially Compromised](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

Lava Security discovered that Ansible Galaxy, the official registry for Ansible collections and roles, was compromised through an exploited zero-day vulnerability on December 7, 2026, with the breach identified on December 26. Organizations that downloaded collections directly or via mirrors or caches since December 7 are urged to verify package integrity. This is a significant software supply-chain incident affecting a widely used DevOps automation registry, potentially exposing countless organizations to malicious updates delivered through trusted install flows. It highlights the growing risk to package registries and the need for integrity verification across dependency ecosystems. The attacker's uploads targeted Galaxy credentials and users' GitHub OAuth tokens, and StepSecurity verified 1,026 collection versions published during the compromise window. Users can check exposure with tools like Harden-Runner and verify installed collections using 'ansible-galaxy collection verify'.

hackernews · geerlingguy · Dec 28, 17:00 · [Discussion](https://news.ycombinator.com/item?id=51090466)

**Background**: Ansible Galaxy is the official distribution server for Ansible collections and roles, which bundle playbooks, modules, and plugins used to automate IT infrastructure. Package supply-chain attacks abuse trust in dependency ecosystems so malicious code arrives through ordinary install or update flows that developers already trust, without directly breaking downstream applications.

<details><summary>References</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>
<li><a href="https://www.stepsecurity.io/blog/ansible-galaxy-compromise-what-we-verified-how-to-check-exposure">Ansible Galaxy Compromise: What We Verified Across 1,026 ...</a></li>
<li><a href="https://docs.ansible.com/projects/ansible/latest/collections_guide/index.html">Using Ansible collections — Ansible Community Documentation</a></li>

</ul>
</details>

**Discussion**: Commenters expressed concern that AI enables attacks in a new dimension that bypasses existing protections, and some are reconsidering self-hosting and minimizing exposed services behind VPNs. Others asked whether vanilla Ansible itself is secure, with one noting that package manager repositories are currently at highest risk.

**Tags**: `#security`, `#supply-chain`, `#ansible`, `#open-source`, `#devops`

---

<a id="item-4"></a>
## [OpenSSH 10.7: Massive Security Fixes, Post-Quantum Shift, Compression Removed](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 has been released with an unprecedented number of bug fixes, including several with security impact, and represents the project's initial response to growing uncertainty about classical cryptography such as finite-field and 256-bit elliptic-curve cryptography. The release also removes transport-layer compression, a long-standing feature now considered a separation-of-concerns and cryptographic liability. The sheer volume of security fixes—more changes committed in 2.5 months than in all of 2025—underscores the heightened scrutiny on SSH as a critical infrastructure component, while the post-quantum work signals the beginning of a long migration away from classical algorithms. Removing transport-layer compression eliminates a class of cryptographic side-channel risks for every SSH deployment that relied on it. The release notes state that more changes were committed between openssh-10.6 and 10.7 than in the entirety of 2025, and that the OpenSSH team has received a large number of security bug reports, many of which are findings from AI models or made with AI assistance. The project's post-quantum direction builds on earlier work such as the ML-KEM/X25519 hybrid key exchange introduced in OpenSSH 9.9 and experimental ML-DSA-44+Ed25519 signatures in 10.4.

hackernews · hellcow · Dec 28, 13:41 · [Discussion](https://news.ycombinator.com/item?id=51087429)

**Background**: OpenSSH is the most widely deployed implementation of the SSH protocol, used for secure remote login and file transfer across servers, cloud infrastructure, and embedded devices. Classical public-key cryptography—including finite-field Diffie-Hellman and elliptic-curve algorithms—is expected to be vulnerable to future quantum computers, prompting projects to adopt hybrid post-quantum key exchange (such as ML-KEM combined with X25519) as an interim safeguard. Transport-layer compression in SSH has long been criticized because compression ratios can leak information about plaintext, enabling attacks like CRIME-style side channels.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openssh.org/txt/release-10.7">openssh .org/txt/release-10.7</a></li>
<li><a href="https://www.cloudspress.com/openssh-9-9-adds-ml-kem-hybrid-post-quantum-key-exchange/">OpenSSH 9.9 ML - KEM Hybrid Post - Quantum SSH Explained</a></li>
<li><a href="https://windowsforum.com/windows-news.4/openssh-10-4-security-fixes-experimental-post-quantum-signatures-july-6-2026.435634/">OpenSSH 10.4 Security Fixes + Experimental... | Windows Forum</a></li>

</ul>
</details>

**Discussion**: Commenters welcomed the removal of transport-layer compression as a long-overdue fix for a separation-of-concerns violation with cryptographic implications. Others raised practical questions about ECDSA nonce reuse risks (and whether Linux's urandom initialization fixes mitigate them), pointed to Ubuntu's post-quantum PPA and an openssh-pq package, and asked whether a minimal, modern-only OpenSSH subset exists to reduce attack surface.

**Tags**: `#openssh`, `#security`, `#post-quantum-cryptography`, `#cryptography`, `#release-notes`

---

<a id="item-5"></a>
## [Researchers Hack Starlink Terminal, SpaceX Patches Same Day](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 8.0/10

At the CCC 40C3 conference, researchers presented a full-chain exploit of the Starlink user terminal that requires only local network access, defeating SpaceX's existing protections. SpaceX patched the vulnerable TFTP daemon on the same calendar day, paid a $100,000 bounty, and flew two student researchers to Redmond to help harden the rest of the stack with PAC, MDWE, and seccomp. This case sets a rare benchmark for responsible disclosure and vendor responsiveness in embedded and IoT security, where vendors often take months to even acknowledge reports. It also shows that Starlink terminals, now deployed in the millions, are being scrutinized as attack surfaces that could affect critical communications. Unlike earlier Starlink attacks that required invasive physical access to the terminal, this exploit works solely from the local network, and the initial fix targeted a TFTP daemon. The subsequent hardening added PAC (pointer authentication), MDWE (memory-deny-write-execute), and seccomp sandboxing to the firmware stack.

hackernews · ersinesen · Dec 28, 13:07 · [Discussion](https://news.ycombinator.com/item?id=51086990)

**Background**: A Starlink user terminal consists of a phased-array antenna and a router that connects users to low-Earth-orbit satellites and then to ground gateways. Prior security research, including a 2023 Quarkslab firmware analysis, had already reverse-engineered the terminal's firmware and protocols, but those efforts generally assumed physical access. The CCC (Chaos Computer Club) Congress is a major European hacker conference where such security research is typically presented.

<details><summary>References</summary>
<ul>
<li><a href="https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/">A SpaceX Odyssey : Hacking the Starlink User Terminal - 40 C 3</a></li>
<li><a href="https://news.ycombinator.com/item?id=51086990">A SpaceX Odyssey : Hacking the Starlink User Terminal | Hacker News</a></li>
<li><a href="https://blog.quarkslab.com/starlink.html">Diving into Starlink's User Terminal Firmware - Quarkslab's blog</a></li>

</ul>
</details>

**Discussion**: Commenters praised SpaceX's unusually fast response, noting that most IoT and router vendors would not reply to an initial email for nine months, and highlighted the same-day TFTP daemon fix at around 34:30 in the video. One commenter questioned why the researchers reported to SpaceX rather than the Ukrainians, reflecting debate over disclosure priorities, while another noted the recording link was hard to find on the event page.

**Tags**: `#security`, `#reverse-engineering`, `#embedded-systems`, `#starlink`, `#responsible-disclosure`

---

<a id="item-6"></a>
## [Claymation: A Three.js Tool for Stop-Motion Animation](https://github.com/fournarin/claymation) ⭐️ 7.0/10

A developer released Claymation, an open-source Three.js-based web tool that lets users create stop-motion-style clay animations directly in the browser. The project gained traction on Hacker News with 585 points and 101 comments, sparking discussion about AI-generated code, creativity, and user experience. The project demonstrates how accessible web-based creative tools can lower the barrier to animation for casual users and children, while its reception highlights a growing debate about the perceived value and 'soul' of AI-assisted creative software. Claymation runs entirely in the browser using Three.js and WebGL, requiring no installation, and its drawing interface was singled out by commenters as particularly delightful. The project is open source on GitHub, though the discussion suggests it was largely produced with AI coding assistance, which shaped how some users judged its originality.

hackernews · _doctor_love · Dec 28, 16:52 · [Discussion](https://news.ycombinator.com/item?id=51090336)

**Background**: Three.js is a cross-browser JavaScript library and API for creating and displaying animated 3D computer graphics in a web browser using WebGL, letting developers leverage the GPU to render 3D objects on a canvas. Claymation is a form of stop-motion animation in which characters and sets are sculpted from malleable clay or plasticine, moved slightly, and photographed one frame at a time before playback creates the illusion of movement. AI code generators can now produce complete functions, APIs, or even full applications from prompts, making it increasingly common for small creative tools to be built with AI assistance.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Threejs.org">Three.js - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Claymation">Claymation - Wikipedia</a></li>
<li><a href="https://threejs.org/">Three.js – JavaScript 3D Library</a></li>

</ul>
</details>

**Discussion**: Commenters were divided: some praised the tool as fun and family-friendly, noting their kids enjoyed it and then played with real clay, while others felt that AI-generated code made the project feel soulless despite being clean and polished. Several users shared nostalgic stories of 1990s frame-by-frame video capture, and one highlighted the clay drawing interface as delightful regardless of how the code was written.

**Tags**: `#Three.js`, `#creative-coding`, `#webgl`, `#AI-generated-code`, `#Hacker News`

---

<a id="item-7"></a>
## [DeepSeek Engineer's Essay Sparks Debate on Open Models](https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer) ⭐️ 7.0/10

A personal essay by a DeepSeek engineer reflecting on the AI industry, open models, and the illusion of a golden age was published on fredgao.com and drew 273 points and 149 comments on Hacker News. The piece offers a rare, candid view from inside a Chinese frontier AI lab rather than announcing a technical breakthrough. The essay adds a distinctive voice from a Chinese lab to an industry conversation usually dominated by US companies, and its reception shows strong community appetite for candid reflections on open models and industry culture. It also highlights how translation choices can subtly shift the meaning of such commentary for an English-speaking audience. The essay is a personal reflection rather than a technical release, and commenters noted that the attached English translation is somewhat opinionated, with the original Chinese phrase 我很开心，有种人类黄金时代的错觉 explicitly framing the golden age as an illusion. DeepSeek itself releases models with open weights while not offering an open license to its training data, a distinction that matters for how its openness is characterized.

hackernews · airhangerf15 · Dec 28, 19:51 · [Discussion](https://news.ycombinator.com/item?id=51093131)

**Background**: DeepSeek is a Chinese AI research company that develops and open-sources frontier large language models such as DeepSeek-R1 and DeepSeek-Coder, recruiting researchers largely from top Chinese universities. Since January 2025 it has offered external users an open license for model parameters while not licensing its training data, which places it in the “open-weight” rather than fully “open-source” category. Open-weight models let third parties download and run the trained parameters, and can even be fine-tuned or modified, but they come with no guarantee of an OSI-approved open-source license.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/DeepSeek">DeepSeek - Wikipedia</a></li>
<li><a href="https://www.deepseek.com/en/">DeepSeek | Into the Unknown</a></li>
<li><a href="https://hsph.harvard.edu/advanced-learning-academy/news/open-source-vs-open-weight-models/">How do open-source and open-weight models differ?</a></li>

</ul>
</details>

**Discussion**: Commenters broadly welcomed the essay as a breath of fresh air compared with more aggressive statements from some US lab engineers, and one argued that open models running locally for ordinary workers would reduce reliance on large data centers that disrupt smaller communities. Several others focused on translation, noting that the English version softens the original's darker framing of the golden age as an illusion, while one commenter joked about suspecting bots on Hacker News.

**Tags**: `#AI`, `#open-source`, `#DeepSeek`, `#industry-culture`, `#translation`

---

<a id="item-8"></a>
## [Anthropic Accused of Stealing Research and Banning Accounts](https://twitter.com/centendwiz/status/2137249654743941211) ⭐️ 7.0/10

A viral Hacker News thread (1,812 points, 530 comments) amplified a Twitter claim that Anthropic is appropriating researchers' work and banning their accounts. The discussion quickly expanded into a broader debate over AI provider trust, data retention policies, and migration to open-weight model alternatives. The controversy highlights growing developer anxiety about lock-in and data governance at closed-model providers, and it is accelerating interest in open-weight models and alternative APIs that offer zero data retention. How Anthropic handles these accusations could affect researcher and enterprise trust in its platform. The core claim about stolen research is weakly supported and originates from a Twitter thread, with commenters noting that independent parallel discovery and selection bias could explain the apparent similarities. Separately, reports suggest Anthropic's Claude client checks user timezones and proxy domains, which has been linked to account bans without explicit user consent.

hackernews · helsinkiandrew · Dec 28, 12:36 · [Discussion](https://news.ycombinator.com/item?id=51086611)

**Background**: Anthropic is the AI company behind the Claude assistant, which is trained using a technique called Constitutional AI to be safe and accurate. Account bans at Anthropic can apply either to claude.ai subscription accounts or to API organizations, each with different appeal paths and export rules. Open-weight models such as Mistral, Llama, and Qwen can be run through APIs or locally, giving teams more transparency and the ability to switch providers or keep workloads in-house.

<details><summary>References</summary>
<ul>
<li><a href="https://kongchang.com/en/articles/the-truth-behind-anthropic-s-account-bans-client-detection-logic-and-a-wave-of-ai-model-launches">The Truth Behind Anthropic 's Account Bans : Client... - KongchangAI</a></li>
<li><a href="https://www.su8.codes/blog/anthropic-account-banned">Anthropic Account Banned : Causes and Recovery | SU8 Codes</a></li>
<li><a href="https://sonto.tech/articles/open-weight-llm-apis-are-killing-proprietary-model-lock-in/">Open - weight LLM APIs are killing proprietary model lock-in | Sonto</a></li>

</ul>
</details>

**Discussion**: Commenters were divided: some urged developers to keep subscriptions but also test open-model providers like Mistral, OpenRouter, and Ollama Cloud to help them catch up, while others reported already migrating to cheaper zero-data-retention services such as Vercel and Ollama Cloud. Several pushed back on the theft claim as unsupported, citing parallel invention and selection bias, and one questioned whether bans were truly arbitrary, noting that vocal 'banned for no reason' users often had documented violations.

**Tags**: `#AI`, `#Anthropic`, `#data-privacy`, `#open-models`, `#community-discussion`

---

<a id="item-9"></a>
## [Hacker News Debates "DeClaude" Protest Site and AI Vendor Lock-In](https://de-claude.net/) ⭐️ 6.0/10

A protest website called "Time to DeClaude" criticizing Anthropic was posted to Hacker News, where the thread reached 1150 points and 234 comments. The linked page itself was widely criticized as a low-quality, LLM-generated site, shifting the discussion toward over-reliance on a single AI provider, model switching, and cloud AI privacy risks. The thread reflects growing concern among developers about AI vendor lock-in and the practical cost of switching models, prompts, and tooling between providers. It also highlights rising awareness of data retention and privacy risks when prompts and proprietary ideas are sent to cloud AI services. Commenters noted the protest site itself appears to have been built with Claude, judging by its color palette and design, and criticized its excessive text, buttons, and poor information flow. Others pointed out that Anthropic and OpenAI models have been trading places as default coding assistants, so switching via a simple model command is often feasible.

hackernews · hdjY28 · Dec 28, 20:36 · [Discussion](https://news.ycombinator.com/item?id=51093837)

**Background**: AI vendor lock-in occurs when switching models, clouds, or AI tools becomes too costly or disruptive to be a real option, and it hides in models, prompts, fine-tuning, embeddings, infrastructure, and observability. Cloud AI privacy concerns center on how long providers retain inputs and prompts and what their architectures permit, which is driving interest in local alternatives. Anthropic's Claude models are trained with Constitutional AI and are offered both directly and through cloud platforms such as Amazon Bedrock.

<details><summary>References</summary>
<ul>
<li><a href="https://app-lab.ai/blog/ai-vendor-lock-in/">AI Vendor Lock - In : How to Architect for Provider Independence</a></li>
<li><a href="https://stealthcloud.ai/ai-privacy/ai-data-retention-policies/">AI Data Retention Policies: What Every Provider Keeps and</a></li>
<li><a href="https://aws.amazon.com/bedrock/anthropic/">Claude by Anthropic - Models in Amazon Bedrock – AWS</a></li>

</ul>
</details>

**Discussion**: The overall sentiment agreed with the anti-lock-in message but mocked the site's LLM-generated design, with one commenter calling it "a great example of a website oneshotted by LLM's." Others argued that too many people had treated Anthropic as the only game in town, shared a story about a cloud LLM leaking a trading algorithm idea, and promoted alternatives such as local AI tools and Open Artifacts.

**Tags**: `#AI`, `#Anthropic`, `#vendor-lock-in`, `#privacy`, `#Hacker News`

---

<a id="item-10"></a>
## [New Polymarket accounts tripled to 32.5% of YES buyers before Cuba strike](https://www.petervijeh.com/projects/cuba-strike) ⭐️ 6.0/10

An analysis published on petervijeh.com found that newly created Polymarket accounts accounted for 32.5% of YES buyers in the market on a US strike on Cuba, roughly triple the typical share. The finding has prompted questions about whether the surge reflects insider trading or market manipulation ahead of a geopolitical event. The data highlights how prediction markets can be gamed or exploited by actors with non-public information, raising regulatory and compliance questions as Polymarket expands into regulated US markets. It also shows how on-chain account data can be used as a forensic tool to detect suspicious trading patterns around sensitive events. The analysis relies on Polymarket's public on-chain account and trade data, but new-account share alone is circumstantial evidence and does not prove insider trading, since new users may also be hedging or reacting to public signals. Polymarket operates globally through separate legal entities, with Polymarket US run by QCX LLC as a CFTC-regulated Designated Contract Market.

hackernews · p-s-v · Dec 28, 22:35 · [Discussion](https://news.ycombinator.com/item?id=51095595)

**Background**: Prediction markets such as Polymarket are open markets where participants trade outcome shares on future events, using financial incentives to aggregate information into prices. Polymarket is a cryptocurrency-based platform that lets users bet on outcomes including sports, economics, politics, and military conflicts, with trades settled on-chain. Insider trading rules were designed for securities markets and do not map neatly onto prediction markets, leaving platforms and regulators to work out how to detect and police abuse.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Prediction_market">Prediction market - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Polymarket">Polymarket - Wikipedia</a></li>
<li><a href="https://www.mofo.com/resources/insights/260303-prediction-markets-and-the-law-of-insider">Prediction Markets and the Law of Insider Trading: A ...</a></li>

</ul>
</details>

**Discussion**: Commenters were divided: some argued the strike was widely anticipated because US military asset movements were visible to the OSINT community, while others questioned how such trading could be legal and called it blatant insider trading. Several noted that prediction markets also serve as a legitimate hedge against potential damage costs.

**Tags**: `#prediction-markets`, `#polymarket`, `#insider-trading`, `#geopolitics`, `#osint`

---

<a id="item-11"></a>
## [Crowdsourced 'Fraude' Site Catalogs Anthropic UI/UX Missteps](https://edison-land.github.io/fraude/?lang=en) ⭐️ 6.0/10

A crowdsourced website called 'Fraude – Anthropic Wall of Shame' has been launched to catalog UI/UX missteps by Anthropic, such as excessive badges, statuses, and labels in its products. The site gained traction on Hacker News, sparking a discussion with 390 points and 79 comments about AI product design and vendor accountability. The site highlights growing frustration with AI labs' product design choices and their perceived lack of responsiveness to user feedback, and it has prompted calls for similar accountability boards for other AI companies like OpenAI and xAI. It reflects a broader trend of users demanding transparency and accountability from AI vendors. The site is a community-built, opinion-driven artifact rather than a technical breakthrough, and its critique centers on interface clutter such as needless statuses, badges, and labels. The Hacker News thread included a suggestion inspired by Strunk & White to 'omit needless words, statuses, badges, indicators, and labels' when designing model-powered UIs.

hackernews · hdjY28 · Dec 28, 20:39 · [Discussion](https://news.ycombinator.com/item?id=51093899)

**Background**: Anthropic is the AI company behind the Claude assistant, which is offered via web and API products. 'Wall of shame' sites are a common crowdsourced format for publicly documenting perceived misbehavior or poor design. The discussion taps into broader debates about AI lab accountability and transparency, a topic Anthropic itself has publicly addressed in policy writing.

<details><summary>References</summary>
<ul>
<li><a href="https://claude.com/">Claude by Anthropic | The AI for problem solvers</a></li>
<li><a href="https://www.anthropic.com/news/the-need-for-transparency-in-frontier-ai">A framework for AI development transparency \ Anthropic</a></li>
<li><a href="https://www.rookiesai.com/c/ai-lab-accountability">What Is AI Lab Accountability ? Not A Group Project</a></li>

</ul>
</details>

**Discussion**: Commenters were largely sympathetic to the critique: one suggested a Strunk & White-style rule to omit needless UI elements, another asked for similar wall-of-shame boards for OpenAI and Grok with open, configurable weighting, and a third argued Anthropic has faced growing criticism since 2024 for not responding to user issues. Some users also questioned what the site was actually about.

**Tags**: `#Anthropic`, `#AI product design`, `#UI/UX critique`, `#vendor accountability`, `#Hacker News discussion`

---

<a id="item-12"></a>
## [Public Domain Review Lists Works Entering Public Domain in 2027](https://publicdomainreview.org/features/entering-the-public-domain/2027/) ⭐️ 6.0/10

The Public Domain Review has published its annual roundup of works whose copyrights expire on January 1, 2027, making them free to share and reuse. The list highlights notable entries such as the Futura typeface and the 1931 Japanese silent film The 26 Martyrs of Japan. Public Domain Day is a recurring moment that expands the pool of freely usable cultural material for creators, educators, and archivists. The annual list also fuels debate over copyright duration and cross-border rules, as seen in the Hacker News thread. The list covers works entering the public domain in the United States, where copyright terms differ from those in the UK and other jurisdictions. Commenters noted that a work may be free in one country but still protected in another, and that high-quality digitizations with English subtitles are often still needed for newly free films.

hackernews · ChrisArchitect · Dec 28, 19:39 · [Discussion](https://news.ycombinator.com/item?id=51092981)

**Background**: Each January 1, Public Domain Day marks the expiration of copyrights on a new batch of works, allowing anyone to share and reuse them without permission. Copyright terms vary by country, and the 'rule of the shorter term' can limit protection for foreign works in some jurisdictions. The Public Domain Review's annual list is a widely followed reference for these newly free works.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Public_Domain_Day">Public Domain Day - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Rule_of_the_shorter_term">Rule of the shorter term - Wikipedia</a></li>
<li><a href="https://publicdomainreview.org/blog/2026/01/public-domain-day-2026/">Happy Public Domain Day 2026! — The Public Domain Review</a></li>

</ul>
</details>

**Discussion**: Commenters criticized long copyright terms as excessive, with one proposing a system of exponentially increasing renewal fees after 20–30 years. Others asked about cross-border confusion, such as whether A. A. Milne's Winnie the Pooh is public domain in the UK but still protected in the US, and expressed hope for high-quality digitizations of films like The 26 Martyrs of Japan.

**Tags**: `#public-domain`, `#copyright`, `#intellectual-property`, `#open-culture`, `#film-preservation`

---

<a id="item-13"></a>
## [Investigation: Regulators Blamed X2 Brain Injuries on Riders](https://lamaterial.com/p/x2-six-flags-investigation) ⭐️ 6.0/10

An investigative report from La Material examines how regulators attributed brain injuries suffered on Six Flags' X2 roller coaster to rider head positioning rather than the ride's design or mechanical operation. The piece questions the adequacy of safety oversight and raises debate over whether mechanical causes, such as seat oscillation, were properly investigated. The case highlights a broader tension in amusement ride safety: whether regulators and operators are too quick to assign blame to rider behavior instead of scrutinizing ride design and maintenance. It could influence how fixed-site amusement rides are regulated and how injury reports are investigated across the industry. X2 is a prototype 4th Dimension coaster by Arrow Dynamics whose seats rotate 360 degrees forward or backward in a controlled manner, and it has carried more than 16 million riders; the article notes the ride has repeatedly tested within g-force limits, while the exact number of injury cases remains unclear.

hackernews · Jimmc414 · Dec 28, 20:39 · [Discussion](https://news.ycombinator.com/item?id=51093891)

**Background**: X2 originally opened in 2002 as X at Six Flags Magic Mountain and was renamed X2 after a $10 million transformation in 2007–2008 that added lighter trains, a new restraint system, and onboard audio. Fixed-site amusement rides in the United States lack national regulation and are overseen by a fragmented patchwork of state authorities, with standards largely developed by ASTM Committee F24. Research on roller coasters and brain trauma has generally found that head accelerations on high-G coasters fall well below established injury thresholds, though rotational forces remain a subject of study.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/X2_(roller_coaster)">X2 (roller coaster) - Wikipedia</a></li>
<li><a href="https://coasterpedia.net/wiki/X2">X2 - Coasterpedia - The Amusement Ride Wiki</a></li>
<li><a href="https://www.academia.edu/58879098/Fixed_Site_Amusement_Rides_Who_Regulates_Safety">(PDF) Fixed Site Amusement Rides : Who Regulates Safety ?</a></li>

</ul>
</details>

**Discussion**: Commenters were largely skeptical of the rider-blaming explanation, arguing that a properly designed ride should not allow riders to position their heads dangerously. Several pointed to seat oscillation as a plausible mechanical cause, noting that Eejanaika, which uses the same seat rotation system, is reported to be smoother, while others questioned the lack of regulatory oversight.

**Tags**: `#investigative-journalism`, `#safety`, `#regulation`, `#public-interest`, `#engineering-ethics`

---

<a id="item-14"></a>
## [PLOS Study Examines Mosquito Biting Preferences at Music Festival](https://journals.plos.org/plosntds/article?id=10.1371/journal.pntd.0014875) ⭐️ 6.0/10

A new study published in PLOS Neglected Tropical Diseases investigates mosquito biting preferences among attendees at a large music festival, examining which individuals are more likely to be bitten. Understanding individual susceptibility factors at mass gatherings could inform public health strategies for mosquito-borne disease prevention at large events, where dense crowds may increase transmission risk. The study was conducted at a large music festival, a setting that combines high human density with outdoor exposure, and it specifically examines biting preferences rather than overall mosquito abundance.

hackernews · bookofjoe · Dec 28, 19:36 · [Discussion](https://news.ycombinator.com/item?id=51092939)

**Background**: PLOS Neglected Tropical Diseases is a peer-reviewed open-access journal established in 2007 that covers neglected tropical diseases, including those transmitted by mosquitoes. Mosquito biting preferences are known to vary by individual due to factors such as blood type, sweat composition, body heat, and genetic differences, which explains why some people are bitten far more than others.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/PLOS_Neglected_Tropical_Diseases_(journal)">PLOS Neglected Tropical Diseases (journal)</a></li>
<li><a href="https://www.smithsonianmag.com/science-nature/why-do-mosquitoes-bite-some-people-more-than-others-your-blood-type-sweat-contents-even-alcohol-consumption-may-make-you-more-attractive-pesky-insects-10255934/">Why Do Mosquitos Bite Some People More Than Others? Your Blood...</a></li>

</ul>
</details>

**Discussion**: Commenters shared personal anecdotes about being 'mosquito magnets' versus being seemingly immune, with speculation about genetic factors, blood type (noting type O may be more attractive and type A less so), and even gene drives to eradicate human-biting mosquitoes.

**Tags**: `#entomology`, `#public-health`, `#science`, `#hacker-news`, `#mosquitoes`

---

<a id="item-15"></a>
## [Developer Ports Classic cRPGs to Miyoo Flip Handheld](https://max.engineer/miyoo-flip-crpgs) ⭐️ 6.0/10

A developer detailed a project that ports and adapts classic cRPGs such as Baldur's Gate to run on the budget Miyoo Flip handheld, with redesigned gamepad controls and a more readable UI. The work specifically addresses the small screen and mouse-based input of these older games. It shows how hobbyist engineering can make desktop-era cRPGs playable on inexpensive retro handhelds, expanding access to classic games for a niche audience. The project also highlights practical UX solutions for mapping mouse-driven interfaces to gamepads. The Miyoo Flip is a clamshell handheld powered by a RockChip RK3566 chipset with a 3.5-inch IPS display and 1GB RAM, so the port had to contend with a very small screen and limited hardware. The developer focused on making text readable and mapping mouse controls to the D-pad and buttons, though party-based combat may be slower with a gamepad.

hackernews · hakunin · Dec 28, 19:48 · [Discussion](https://news.ycombinator.com/item?id=51093092)

**Background**: cRPGs (computer role-playing games) like Baldur's Gate were designed for desktop monitors and mouse-and-keyboard input, with dense text and complex interfaces. The Miyoo Flip is a clamshell retro gaming handheld built around the RockChip RK3566 chipset, a 3.5-inch IPS screen, and 1GB of RAM, aimed at emulating older consoles and porting lightweight games.

<details><summary>References</summary>
<ul>
<li><a href="https://handhelds.oldmanhub.com/en/handheld/miyoo-355-flip">Miyoo Flip : A Clamshell Retro Handheld with RK3566 Power</a></li>
<li><a href="https://lomiyoo.com/">Miyoo Official Site | Retro Handheld Game Console</a></li>

</ul>
</details>

**Discussion**: Commenters were positive and praised the developer for tackling the two main hurdles: tiny UI text and mouse controls that do not translate well to gamepads. Some raised concerns about readability on a 3.5-inch screen and slower party combat, while others suggested additional games to port and debated whether Heroes of Might and Magic III or IV is superior.

**Tags**: `#retro-gaming`, `#handheld`, `#cRPG`, `#UI-design`, `#gamepad-controls`

---

<a id="item-16"></a>
## [QBasically: Browser-Based QBASIC IDE Emulator Sparks Nostalgia](https://www.qbasically.com/) ⭐️ 6.0/10

QBasically is a web-based environment that emulates the classic DOS QBASIC IDE, allowing users to write and run BASIC programs directly in a browser. The project was shared on Hacker News, where it received 88 comments and a score of 6.0/10. The project taps into nostalgia for early programming education and offers a zero-setup way to introduce beginners to BASIC, a language that many developers credit with building their initial confidence. It also adds to the growing trend of running vintage software in the browser via JavaScript and WebAssembly. The emulator recreates the blue-screen DOS IDE experience, but users have reported bugs such as a TypeError when opening the SNAKE.BAS example and incomplete support for PRINT USING and AS clauses. Another developer noted that many similarly “vibe-coded” emulators share these fidelity issues.

hackernews · mysterydip · Dec 28, 15:40 · [Discussion](https://news.ycombinator.com/item?id=51089265)

**Background**: QBasic was an IDE and interpreter for the BASIC language that Microsoft shipped with MS-DOS 5.0 and later versions, serving as a replacement for GW-BASIC and a simplified version of QuickBASIC. It became many people's first exposure to programming in the 1990s. Browser-based DOS emulators like js-dos, built on WebAssembly and JavaScript, now make it possible to run such legacy environments without native hardware or software.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/QBasic">QBasic - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/QuickBASIC">QuickBASIC - Wikipedia</a></li>
<li><a href="https://js-dos.com/overview.html">js-dos | js-dos - js-dos Help</a></li>

</ul>
</details>

**Discussion**: Commenters shared nostalgic memories of learning to program with QBasic and debated whether BASIC is a good first language, with one arguing it builds beginner confidence unlike C or C++. Others reported bugs in the emulator, such as a crash when opening SNAKE.BAS, and one developer described their own more feature-rich virtual QBASIC environment with virtual hardware like a Hayes SmartModem.

**Tags**: `#qbasic`, `#emulator`, `#retro-computing`, `#programming-education`, `#web-development`

---
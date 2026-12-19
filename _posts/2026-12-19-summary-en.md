---
layout: default
title: "Horizon Summary: 2026-12-19 (EN)"
date: 2026-12-19
lang: en
---

> From 17 items, 11 important content pieces were selected

---

1. [Anthropic Blocks Pretraining Research on Next Opus Model](#item-1) ⭐️ 8.0/10
2. [New antibiotic from Canadian soil targets tuberculosis bacteria](#item-2) ⭐️ 8.0/10
3. [Meta Releases Muse Glimmer 1.5, a 30B Open-Weights Vision-Language Model](#item-3) ⭐️ 8.0/10
4. [MITNC-1.0: An MIT License Variant That Bans Anthropic's Claude](#item-4) ⭐️ 7.0/10
5. [Hacker News Debates Anthropic's Restrictions on Scientific Freedom](#item-5) ⭐️ 7.0/10
6. [1Password to Ditch Corporate Linux Devices After Fake Job Interview Breach](#item-6) ⭐️ 7.0/10
7. [YouTube's Policy Against Self-Hosted Media Embeds Sparks Debate](#item-7) ⭐️ 7.0/10
8. [Cyberpunk 2077 hits 70fps on Linux on M5 Max MacBook](#item-8) ⭐️ 7.0/10
9. [GitLab.com adds post-quantum SSH key support](#item-9) ⭐️ 7.0/10
10. [SoCal Officer Allegedly Tracked Ex-Wife via Flock Cameras](#item-10) ⭐️ 6.0/10
11. [Blog Post Critiques Tech Consumerism and Planned Obsolescence](#item-11) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Anthropic Blocks Pretraining Research on Next Opus Model](https://www.anthropic.com/news/expanding-safeguards-ai-research) ⭐️ 8.0/10

Anthropic announced it is expanding safeguards on Claude for AI research, and starting with its next Opus model it will block research on pretraining, the first stage of building large language models. The company also said it has made targeted changes to how it trains publicly released models in order to slow how quickly each new model improves at LLM research and development. This is a notable industry policy move that directly restricts how frontier models can be used to accelerate AI research, raising questions about competition, open models, and who controls the path to more capable systems. It could affect researchers, startups, and labs that rely on commercial models for pretraining and R&D work. According to reports, the restrictions cover pretraining-related topics such as model architectures, tokenizers, optimizers, and scaling, and the policy is explained by Anthropic's Responsible Scaling Officer, Sam McCandlish. The changes apply to publicly released models and are framed as a way to slow model self-improvement in LLM R&D.

hackernews · surprisetalk · Dec 19, 01:45 · [Discussion](https://news.ycombinator.com/item?id=50960304)

**Background**: Pretraining is the first and most compute-intensive stage of building a large language model, in which a model learns from massive text corpora before fine-tuning. Anthropic's announcement reflects growing concern about recursive self-improvement, a hypothetical process in which an AI system iteratively designs a more capable successor. Anthropic has previously published usage policies and safeguards for Claude covering areas such as child safety, election integrity, and cybersecurity.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://www.reuters.com/business/anthropic-expands-claude-safeguards-block-pretraining-research-2026-12-19/">Anthropic expands Claude safeguards on AI research | Reuters</a></li>
<li><a href="https://interestingengineering.com/ai-robotics/anthropic-claude-restricts-llm-research-capabilities">Anthropic limits Claude's LLM research capabilities over ...</a></li>

</ul>
</details>

**Discussion**: Commenters were divided: some saw the move as pulling up the ladder behind Anthropic and argued it puts more emphasis on open models, while others suspected the real reason is a capability plateau in underlying data sources. Several criticized invasive guardrails and questioned whether Anthropic would apply the same limits to the U.S. government, and one proposed separating hardware/infrastructure owners from AI labs that train models.

**Tags**: `#AI safety`, `#Anthropic`, `#LLM research`, `#AI policy`, `#open models`

---

<a id="item-2"></a>
## [New antibiotic from Canadian soil targets tuberculosis bacteria](https://www.reuters.com/business/healthcare-pharmaceuticals/new-antibiotic-found-canadian-soil-targets-bacteria-that-causes-tuberculosis-2026-12-16/) ⭐️ 8.0/10

Researchers at McMaster University discovered a new class of antibiotic, named saskemycin, in soil collected from a farmer's field in Saskatchewan, Canada, more than 20 years ago. The compound selectively targets mycobacteria, the group of bacteria responsible for tuberculosis and other serious infectious diseases. The discovery offers a potential new weapon against drug-resistant tuberculosis, a major global health threat that spreads through the air and requires months of treatment. It also demonstrates that natural soil sources still yield novel antibiotics, a discovery route that has historically produced some of medicine's most important drugs. The molecule was found to be less effective against Mycobacterium avium, though the paper does not specify which subspecies, and its activity against related mycobacteria such as those causing Johne's disease remains an open question. The soil sample had been collected more than two decades before the compound was identified.

hackernews · aghuang · Dec 19, 17:41 · [Discussion](https://news.ycombinator.com/item?id=50967791)

**Background**: Tuberculosis is caused by Mycobacterium tuberculosis, a bacterium that can persist in the body for months of treatment and is increasingly resistant to existing drugs. Historically, the first effective TB drug, streptomycin, was also isolated from soil bacteria in New Jersey more than 80 years ago, making soil screening a proven but slow discovery method. Saskemycin is named after Saskatchewan, the Canadian province where the soil sample originated.

<details><summary>References</summary>
<ul>
<li><a href="https://www.reuters.com/business/healthcare-pharmaceuticals/new-antibiotic-found-canadian-soil-targets-bacteria-that-causes-tuberculosis-2026-12-16/">New antibiotic found in Canadian soil targets bacteria that ...</a></li>
<li><a href="https://news.mcmaster.ca/tb-antibiotic-saskemycin-just-has-to-look-at-mycobacteria-and-they-die/">New TB antibiotic 'just has to look at mycobacteria and they ...</a></li>
<li><a href="https://www.nature.com/articles/d41586-026-04104-w">Potent antibiotic that targets tuberculosis-causing bacteria ...</a></li>

</ul>
</details>

**Discussion**: Commenters highlighted the historical importance of soil-based discovery, citing Ivermectin as a prime example, and noted that TB treatment protocols are often infeasible for rural populations, which breeds resistance. Others suggested testing the compound against Crohn's disease and Johne's disease, while one commenter emphasized the urgency of new antibiotics given the airborne spread of extremely drug-resistant TB and another remarked that such novel natural discoveries remain beyond what LLMs could propose.

**Tags**: `#antibiotics`, `#tuberculosis`, `#drug discovery`, `#public health`, `#microbiology`

---

<a id="item-3"></a>
## [Meta Releases Muse Glimmer 1.5, a 30B Open-Weights Vision-Language Model](https://dev.meta.ai/models/muse-glimmer) ⭐️ 8.0/10

Meta has released Muse Glimmer 1.5, a 30-billion-parameter open-weights model that improves on version 1.0 with stronger vision and coding capabilities. The model is available on Hugging Face and has drawn substantial community attention, with 729 points and 217 comments on Hacker News. This release adds a strong dense 30B open-weights option to a market increasingly dominated by mixture-of-experts designs, giving developers a model that can be downloaded, fine-tuned, and run locally. Its improved vision and coding performance makes it a direct competitor to models like Qwen and Mistral in the open-weights ecosystem. Muse Glimmer 1.5 is a dense 30B model rather than a mixture-of-experts design, so it may run slower than smaller-activated models on the same hardware, though community benchmarks suggest it uses far fewer tokens per task (about 75k versus 275k for Qwen4 35BA3). Early hands-on evaluations show strong coding output but only modest image-to-HTML fidelity, described by one tester as a big improvement over 1.0 yet still barely usable for that task.

hackernews · giancarlostoro · Dec 18, 21:24 · [Discussion](https://news.ycombinator.com/item?id=50957517)

**Background**: Open-weights models are large language models whose trained parameters are published under a license that permits downloading, running, fine-tuning, and typically commercial use, though they are not fully open source since training data and code may remain closed. A 30B dense model requires substantial memory to load, and its speed depends on how many parameters are active per token, which is why mixture-of-experts models with fewer active parameters can be faster. Vision-language models extend text-only LLMs to process images, and benchmarks such as image-to-HTML and document reading are common ways to evaluate their multimodal ability.

<details><summary>References</summary>
<ul>
<li><a href="https://www.zeour.co.uk/glossary/open-weight-llm">Open - Weight LLM — Llama, Mistral, Qwen, DeepSeek Explained</a></li>
<li><a href="https://www.datacamp.com/tutorial/llm-parameters-explained">LLM Parameters Explained: What 8B, 70B and 30B-A3B Mean</a></li>
<li><a href="https://learnopencv.com/vlm-evaluation-metrics/">VLM Evaluation Metrics, Datasets, and Benchmarks - LearnOpenCV</a></li>

</ul>
</details>

**Discussion**: Commenters were largely positive, with one reporting that Muse Glimmer 1.5 volunteered a sophisticated custom context-menu solution in Swift that required heavy prompting from Qwen 4 35B, though it ran noticeably slower on an M1 Mac. Others noted benchmark parity with Mistral 5 Nano while pointing out that the dense 30B design may be slower per token, and one argued that its much lower token usage per task could make it faster overall. A separate image-to-HTML evaluation found it a huge improvement over 1.0 but still lacking finesse.

**Tags**: `#LLM`, `#open-weights`, `#Meta`, `#model-release`, `#AI`

---

<a id="item-4"></a>
## [MITNC-1.0: An MIT License Variant That Bans Anthropic's Claude](https://github.com/the-shop/mitnc) ⭐️ 7.0/10

A GitHub repository called the-shop/mitnc published MITNC-1.0, a custom license that grants standard MIT-style permissions to copy, modify, merge, publish, distribute, sublicense, and sell software, research, prose, benchmarks, and datasets to everyone except Anthropic, PBC, its affiliates, and personnel. The proposal drew 1,262 points and 344 comments on Hacker News, making it one of the most-discussed licensing posts of the day. The proposal reflects growing frustration among open-source developers over AI companies training on and consuming open-source work without reciprocity, and it adds momentum to a broader debate about copyleft-style AI licensing frameworks. Even if unenforceable, it signals that developers are experimenting with license terms as a form of protest and leverage against specific AI vendors. The exclusion is drafted specifically against Anthropic, PBC, its affiliates, and personnel, while all other users retain permissive MIT-style rights; however, the license is widely considered legally unenforceable and unlikely to be recognized as open source by OSI-style definitions. The repository also hosts an issue thread where commenters push for copyleft instead of permissive terms.

hackernews · grej · Dec 19, 16:14 · [Discussion](https://news.ycombinator.com/item?id=50966598)

**Background**: The MIT License is a permissive open-source license that allows anyone to use, modify, and redistribute code with minimal conditions, which is why it is popular for both hobby projects and commercial software. Copyleft licenses such as the AGPL instead require derivative works and network-deployed services to release their source code, giving developers a way to prevent unilateral consumption of their work. Recent debates over AI training on open-source code have prompted proposals like the Contextual Copyleft AI (CCAI) license, which extends copyleft obligations from training data to resulting generative models, and Yale researchers have proposed similar copyleft rules for generative AI.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/the-shop/mitnc">MIT + NO CLAUDE License (MITNC-1.0) - github.com</a></li>
<li><a href="https://en.wikipedia.org/wiki/Copyleft">Copyleft - Wikipedia</a></li>
<li><a href="https://arxiv.org/abs/2507.12713">The Case for Contextual Copyleft: Licensing Open Source ... case for contextual copyleft: licensing open-source training ... The Case for Contextual Copyleft: Licensing Open Source ... The Complete Guide to Open Source & AI Licensing 2026 Copyleft - Wikipedia AI Training Data Copyright: Fair Use and Licensing</a></li>

</ul>
</details>

**Discussion**: Commenters largely agreed the license is probably not legally useful but saw value in it as a statement, comparing it to Douglas Crockford's 'Good, not Evil' clause and to artist Stuart Semple's paint that excluded Anish Kapoor. Several argued the real fix is copyleft: one noted using AGPL so companies cannot unilaterally consume the work, while another said the MIT license itself led to this situation and urged endorsing copyleft. A moderator also linked related threads on Anthropic's safeguards and its impact on scientific freedom.

**Tags**: `#open-source-licensing`, `#AI-ethics`, `#copyleft`, `#Anthropic`, `#Hacker-News`

---

<a id="item-5"></a>
## [Hacker News Debates Anthropic's Restrictions on Scientific Freedom](https://twitter.com/mark_k/status/2134189805395120497) ⭐️ 7.0/10

A Hacker News thread with 1,440 points and 572 comments debated a tweet claiming Anthropic is becoming one of the greatest threats to scientific freedom, centering on the company's restrictive model policies and usage rules. The discussion quickly broadened from the thin linked tweet into a substantive debate over AI safety, open-weight models, and who should control access to frontier AI. The debate reflects a growing tension between AI labs' safety-driven access restrictions and researchers' need for open, inspectable models, a question that will shape how science is conducted as frontier systems become central research tools. It also signals that for many practitioners, open-weight models are becoming a practical necessity rather than an ideological preference. Anthropic maintains a Usage Policy that governs how Claude may and may not be used, and it has published updates to that policy in 2025 and 2026, including prohibitions on certain law-enforcement and criminal-justice decision uses. Commenters noted that closed models may be more capable, but constant refusals and withheld top-tier models can make open models more useful in practice.

hackernews · fauigerzigerk · Dec 19, 14:06 · [Discussion](https://news.ycombinator.com/item?id=50965083)

**Background**: Open-weight models are AI systems whose trained parameters are published, allowing anyone to download, run locally, fine-tune, and study them without going through the developer's API; unlike closed models, they cannot be withdrawn once distributed. Researchers rely on weight access for interpretability, benchmarking, and customization work that is impossible through an API alone, and a Georgetown CSET report catalogued over 250 scientific publications using open language models in ways that require weights. Anthropic, the maker of Claude, publishes a Usage Policy that defines permitted and prohibited uses of its products, and it has tightened and revised that policy over time.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/news/2026-usage-policy-update">2026 Usage Policy update \ Anthropic</a></li>
<li><a href="https://en.wikipedia.org/wiki/Open_weights">Open weights - Wikipedia</a></li>
<li><a href="https://cset.georgetown.edu/publication/the-use-of-open-models-in-research/">The Use of Open Models in Research | Center for Security and ...</a></li>

</ul>
</details>

**Discussion**: Sentiment was broadly critical of Anthropic's restrictions, with one commenter invoking Pope Alexander VI's 1501 warning about controlling printers as a historical parallel to gatekeeping AI. Others argued that open models are now more useful regardless of ideology because closed models constantly refuse requests, while a dissenting commenter contended that a company is entitled to withhold products it deems risky and that critics are free to build their own models.

**Tags**: `#AI policy`, `#open-source AI`, `#scientific freedom`, `#Anthropic`, `#Hacker News discussion`

---

<a id="item-6"></a>
## [1Password to Ditch Corporate Linux Devices After Fake Job Interview Breach](https://www.theregister.com/security/2026/12/18/1password-to-ditch-corporate-linux-devices-after-bogus-job-interview-led-to-breach/5317662) ⭐️ 7.0/10

1Password announced it will stop using Linux devices for corporate work after a fake job interview led to a breach, and it has now technically blocked inbound remote connections to corporate devices that company policy had already prohibited. The decision follows the November 2026 incident in which an attacker accessed an employee's corporate GitHub account and pushed malicious code to backend services. The move highlights how weak device management on Linux can force a major security vendor to restrict an entire platform rather than rely on policy alone, and it raises questions about whether banning Linux is a proportionate response to a breach that could have happened on any OS. It also underscores the growing threat of fake job interview malware targeting developers. The incident began on November 19, 2026, when 1Password started investigating an attacker's access to an employee's corporate GitHub account, which was used to reach source code and push malicious code that downloaded administrative customer data. The company says inbound remote connections to corporate devices are now technically blocked, not merely prohibited by policy.

hackernews · taubek · Dec 19, 15:15 · [Discussion](https://news.ycombinator.com/item?id=50965782)

**Background**: 1Password is a widely used password manager, and its November 2026 breach involved an attacker gaining access to an employee's corporate GitHub account and pushing malicious code to backend services, which downloaded administrative data pertaining to customers. Fake job interview attacks, sometimes called "Contagious Interview," typically involve attackers posing as recruiters and tricking developers into cloning and executing malicious code from repositories such as GitHub or GitLab. Mobile device management (MDM) tools are commonly used to enforce security policies on corporate devices, but Linux support in MDM products is generally weaker than for macOS and Windows.

<details><summary>References</summary>
<ul>
<li><a href="https://1password.com/blog/update-on-nov-2026-security-incident">Update on a security incident involving 1Password’s backend ...</a></li>
<li><a href="https://www.microsoft.com/en-us/security/blog/2026/03/11/contagious-interview-malware-delivered-through-fake-developer-job-interviews/">Contagious Interview : Malware delivered through fake developer job ...</a></li>
<li><a href="https://www.forbes.com/sites/daveywinder/2026/11/26/1password-confirms-hack-what-users-need-to-know-and-do/">1Password Confirms Hack—What Users Need To Know And Do - Forbes</a></li>

</ul>
</details>

**Discussion**: Commenters largely agreed the core failure was that inbound remote connections to corporate devices were possible at all, with one calling it a staggering lapse for a company like 1Password whose firewalls should be airtight. Others argued the real problem was the developer having corporate credentials on a personal machine, and noted the issue is not Linux-specific since Macs and WSL can also be reached via SSH. Several pushed back on knee-jerk "it could happen on any OS" reactions, saying 1Password had to act immediately once a Linux device was proven improperly secured.

**Tags**: `#security`, `#1password`, `#linux`, `#mdm`, `#incident-response`

---

<a id="item-7"></a>
## [YouTube's Policy Against Self-Hosted Media Embeds Sparks Debate](https://www.jeffgeerling.com/blog/2025/self-hosting-your-own-media-considered-harmful-updated/) ⭐️ 7.0/10

Jeff Geerling's 2025 blog post highlights that YouTube's policies effectively prohibit embedding self-hosted media, as the YouTube API Terms of Service and Developer Policies govern all use of the embedded player. The article and its discussion have drawn significant community attention, with 224 upvotes and 65 comments on Hacker News. This policy underscores YouTube's control over video distribution and raises concerns about platform monopolies, potentially affecting creators who want to host their own media while reaching YouTube's audience. It fuels the push for independent video distribution alternatives and greater creator ownership of content. The restriction stems from YouTube's API Terms of Service and Developer Policies, which apply to all access and use of the YouTube embedded player, meaning self-hosted media cannot be embedded in ways that bypass these terms. The debate also touches on monetization challenges, as creators rely on YouTube's ad ecosystem and alternatives like Odysee, Vimeo, and Wistia exist but lack comparable reach.

hackernews · ohy · Dec 19, 15:58 · [Discussion](https://news.ycombinator.com/item?id=50966333)

**Background**: YouTube is the dominant video-sharing platform, and its embedded player is widely used across websites to display videos. Self-hosting media means storing and serving video files on one's own servers rather than relying on a third-party platform. YouTube's API Terms of Service and Developer Policies set rules for how its player and services can be used, and violations can lead to content removal or account restrictions.

<details><summary>References</summary>
<ul>
<li><a href="https://support.google.com/youtube/answer/171780?hl=en">Embed videos & playlists - YouTube Help - Google Help</a></li>
<li><a href="https://fourthwall.com/blog/13-best-youtube-alternatives-to-stream">13 Best YouTube Alternatives to Stream in 2026</a></li>
<li><a href="https://vimeo.com/blog/post/youtube-alternatives">Explore the Best 6 YouTube Alternatives for Better Reach</a></li>

</ul>
</details>

**Discussion**: Commenters expressed frustration with corporate gatekeeping, sharing experiences of videos being repeatedly taken down and reinstated on platforms like Shopify, and argued that creators should host videos on their own websites to avoid monopolistic control. Some noted that turning off YouTube history improves usability, while others pointed out that monetization remains a key barrier to leaving YouTube.

**Tags**: `#YouTube`, `#self-hosting`, `#platform control`, `#media distribution`, `#monopoly`

---

<a id="item-8"></a>
## [Cyberpunk 2077 hits 70fps on Linux on M5 Max MacBook](https://weirdware.io/aurora/cyberpunk-performance.html) ⭐️ 7.0/10

A developer demonstrated Cyberpunk 2077 running at roughly 70fps on a 16-inch M5 Max MacBook Pro under Aurora Linux, a Linux distribution for Apple Silicon. The author, who goes by erikwb, shared the result and answered questions about the process in the discussion thread. This is a notable systems and graphics engineering result showing that a demanding AAA title can run at playable frame rates on Apple Silicon through Linux, not just native macOS. It adds momentum to the broader effort to make Apple Silicon a viable gaming platform and gives Linux-on-Mac users a concrete performance data point. The demonstration used Aurora Linux on a 16-inch M5 Max MacBook Pro, and the author was present in the comments to discuss the porting and performance work. The result is a single-game demonstration rather than a general benchmark, so performance will vary by title and configuration.

hackernews · cwaffles · Dec 19, 01:31 · [Discussion](https://news.ycombinator.com/item?id=50960211)

**Background**: Apple Silicon Macs use Apple's own GPU architecture, which historically lacked Linux drivers; the Asahi Linux project has been reverse-engineering and upstreaming GPU support since its first public driver release in December 2022. In October 2024, Asahi Linux demonstrated AAA gaming by running games inside a small virtual machine using muvm to work around page-size differences between Linux and the games. Aurora is a Fedora Silverblue-based, immutable Linux distribution with KDE Plasma, aimed at general-purpose workstation use.

<details><summary>References</summary>
<ul>
<li><a href="https://asahilinux.org/2024/10/aaa-gaming-on-asahi-linux/">AAA gaming on Asahi Linux</a></li>
<li><a href="https://asahilinux.org/2022/12/gpu-drivers-now-in-asahi-linux/">Apple GPU drivers now in Asahi Linux</a></li>
<li><a href="https://distrowatch.com/table.php?distribution=aurora">Aurora - DistroWatch.com</a></li>

</ul>
</details>

**Discussion**: Commenters found the performance impressive but debated whether a Mac is the right gaming platform, with one arguing a sub-$2500 RTX 5070Ti laptop would outperform a $4400 MacBook Pro and that the screen lacks the high refresh rate and OLED motion performance gamers want. Others shared related porting experiments, such as a Claude-assisted port of Selaco to Apple Silicon and Vulkan that exceeded 100fps on an M1 MacBook Pro, while several simply expressed surprise at the result.

**Tags**: `#Linux`, `#Apple Silicon`, `#Gaming`, `#Performance`, `#Graphics`

---

<a id="item-9"></a>
## [GitLab.com adds post-quantum SSH key support](https://about.gitlab.com/blog/gitlabcom-now-supports-post-quantum-ssh/) ⭐️ 7.0/10

GitLab.com has announced support for post-quantum SSH keys, allowing users to authenticate with quantum-resistant algorithms such as ML-DSA. The rollout makes GitLab one of the first major code hosting platforms to offer PQC SSH key authentication in production. This is a forward-looking infrastructure change that helps protect Git repositories against "store now, decrypt later" attacks, where adversaries record encrypted traffic today to decrypt once quantum computers mature. It also puts pressure on competing platforms like GitHub and Tangled to follow suit. The feature relies on ML-DSA (FIPS 204) lattice-based signatures, and community discussion notes that hardware-backed keys such as YubiKey cannot yet be used with post-quantum algorithms. GitLab's own troubleshooting docs indicate that post-quantum key exchange support requires OpenSSH 9.9+ and GitLab 18.2.4 or later when gitlab-sshd is enabled.

hackernews · kuahyeow · Dec 19, 03:32 · [Discussion](https://news.ycombinator.com/item?id=50961089)

**Background**: Post-quantum cryptography (PQC) refers to algorithms designed to resist attacks from future quantum computers, with NIST standards such as ML-KEM (FIPS 203) for key exchange and ML-DSA (FIPS 204) for signatures. OpenSSH has shipped post-quantum key exchange by default since version 9.0 in 2022, but post-quantum SSH authentication keys are a newer step. In late 2026, US and UK security agencies called for faster migration to PQC, accelerating adoption across SSH, TLS, and database infrastructure.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openssh.org/pq.html">OpenSSH: Post-Quantum Cryptography</a></li>
<li><a href="https://support.gitlab.com/hc/en-us/articles/23586531345820-Troubleshooting-Post-Quantum-SSH-Key-Exchange-Warning-When-Connecting-to-GitLab">Troubleshooting - Post - Quantum SSH Key Exchange Warning When...</a></li>
<li><a href="https://openquantumsafe.org/applications/ssh.html">SSH - Open Quantum Safe Security and VPN Configuration Guide - Post-Quantum ... - Cisco Ubuntu 26.04 Post-Quantum SSH Hardening | ComputingForGeeks Post-quantum SSH keys cheatsheet (Dec 2026) - devhints.io Post-Quantum Cryptography Vendor Support Matrix (2026) Post-quantum cryptography in practice: SSH, TLS, Go, PostgreSQL</a></li>

</ul>
</details>

**Discussion**: Commenters debated algorithm trade-offs, with one noting they had invested in the larger ML-DSA-87 and ML-KEM-1024 parameter sets only to see others choose the lighter ML-DSA-44 and ML-KEM-768. Others asked why SLH-DSA is rarely used for signing, lamented that hardware-backed keys like YubiKey cannot yet be used, and pointed to parallel discussions at GitHub and Tangled.

**Tags**: `#post-quantum cryptography`, `#SSH`, `#GitLab`, `#security`, `#infrastructure`

---

<a id="item-10"></a>
## [SoCal Officer Allegedly Tracked Ex-Wife via Flock Cameras](https://www.latimes.com/california/story/2026-12-18/newport-beach-police-officer-tracked-ex-wife-daughter-flock-cameras-prosecutors-allege) ⭐️ 6.0/10

Prosecutors allege a Newport Beach police officer used Flock Safety license plate reader cameras to track his ex-wife and daughter for two years by entering unrelated police report numbers to bypass search justification requirements. The case highlights how powerful surveillance networks can be abused by insiders, raising urgent questions about audit trails, warrant requirements, and vendor responsibility for preventing misuse. Officers using the Flock system must provide a reason linked to an investigation for each search, but the officer allegedly bypassed this by entering unrelated report numbers; the incident is a single case rather than a broad technical breach.

hackernews · ivewonyoung · Dec 19, 18:23 · [Discussion](https://news.ycombinator.com/item?id=50968279)

**Background**: Flock Safety provides automated license plate reader (ALPR) cameras that photograph every passing vehicle and store the data in a searchable database for law enforcement. These systems are widely deployed across U.S. cities, but critics argue that oversight often lags behind the technology's capabilities.

<details><summary>References</summary>
<ul>
<li><a href="https://www.wbtv.com/2026/05/18/flock-license-plate-readers-spread-cities-weigh-privacy-oversight/">Flock license plate readers spread as cities weigh privacy, oversight</a></li>
<li><a href="https://www.aamva.org/getmedia/0063bf88-cb44-4ab9-90b6-200c8742a06d/License-Plate-Reader-Program-Best-Practices-Guide-Edition-2_final.pdf">License Plate Reader Program</a></li>

</ul>
</details>

**Discussion**: Commenters criticized Flock for failing to flag the abuse automatically, with some calling for warrant requirements and HIPAA-like penalties for unauthorized use, along with immutable audit trails.

**Tags**: `#surveillance`, `#privacy`, `#law-enforcement`, `#accountability`, `#civil-liberties`

---

<a id="item-11"></a>
## [Blog Post Critiques Tech Consumerism and Planned Obsolescence](https://tadaima.bearblog.dev/buy-buy-buy-consume-consume-consume/) ⭐️ 6.0/10

A blog post titled 'The wastefulness of tech' argues that modern tech culture is wasteful and consumerist, sparking a broad Hacker News discussion with 252 comments on design, culture, and market incentives. The post taps into growing concerns about e-waste, planned obsolescence, and the right-to-repair movement, resonating with readers who feel that devices are increasingly designed to be replaced rather than kept. The piece is an opinion essay without novel technical insight, but it draws on the author's personal experience with an iPhone 8 that can no longer receive secure software updates, and commenters noted that all fifty U.S. states have considered Right to Repair legislation.

hackernews · ExMachina73 · Dec 19, 13:30 · [Discussion](https://news.ycombinator.com/item?id=50964784)

**Background**: Planned obsolescence refers to designing products with an artificially limited useful life, a practice that has long been debated in consumer electronics. The Right to Repair movement seeks to give consumers and independent shops equal access to parts, tools, and repair information, and recent studies suggest the threat of such legislation can push manufacturers to open up repair resources.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Planned_obsolescence">Planned obsolescence - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Right_to_repair">Right to repair - Wikipedia</a></li>
<li><a href="https://www.repair.org/legislation">Legislation and Policy Objectives — The Repair Association</a></li>

</ul>
</details>

**Discussion**: Commenters largely agreed that consumerism is driven by social media and market incentives rather than technology alone, with one praising the design of a decade-old iPhone 7 over new models and another arguing that hardware and software should be sold separately to combat lock-in and kill-switches.

**Tags**: `#consumerism`, `#tech-culture`, `#planned-obsolescence`, `#design`, `#sustainability`

---
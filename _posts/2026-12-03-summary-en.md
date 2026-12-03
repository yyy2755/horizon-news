---
layout: default
title: "Horizon Summary: 2026-12-03 (EN)"
date: 2026-12-03
lang: en
---

> From 35 items, 20 important content pieces were selected

---

1. [Prelude 9B: Fully Open European Base LLM Released Under Apache 2.0](#item-1) ⭐️ 8.0/10
2. [Sebastian Raschka Analyzes the Gap Between Open-Weight and Closed AI Models](#item-2) ⭐️ 8.0/10
3. [MiniMax M4: Open-Weight LLM Outperforms Kimi K3.1 Pro at 30% Price](#item-3) ⭐️ 8.0/10
4. [Cloudflare moves full post-quantum deadline to 2027](#item-4) ⭐️ 8.0/10
5. [Airwars and AI Now Map the Anatomy of an AI Kill Chain](#item-5) ⭐️ 8.0/10
6. [Allen AI's Molmo 3 adds 3D understanding to open vision-language models](#item-6) ⭐️ 8.0/10
7. [Colin Percival Launches S3 Wormhole to Exploit Free AWS Data Transfer](#item-7) ⭐️ 7.0/10
8. [Nixorium: NixOS fleet management tool used in school labs](#item-8) ⭐️ 7.0/10
9. [Blog post argues grand cancer cure promises are misleading](#item-9) ⭐️ 7.0/10
10. [Bayer's 'Feed a Bee' campaign allegedly used to fight bee protections](#item-10) ⭐️ 7.0/10
11. [fMRI Thought Transfer into Qwen Language Model Demonstrated](#item-11) ⭐️ 7.0/10
12. [misa77 claims up to 3x faster decompression than zstd with better ratios](#item-12) ⭐️ 7.0/10
13. [Adobe Deactivates Perpetual Licenses for Acrobat Pro 2020](#item-13) ⭐️ 7.0/10
14. [Agent Harnesses Need eBPF-Style Instrumentation and Constraints](#item-14) ⭐️ 7.0/10
15. [VisionPsy2: Sub-1B Vision-Language Models for On-Device AI](#item-15) ⭐️ 7.0/10
16. [Gemini API adds mid-conversation instructions and tool changes](#item-16) ⭐️ 7.0/10
17. [OpenAI Outlines Three-Pronged Approach to Measuring AI Alignment](#item-17) ⭐️ 7.0/10
18. [Laravel for COBOL: A Humorous Bridge Between Modern PHP and Legacy Code](#item-18) ⭐️ 6.0/10
19. [Superlogical launches Rex terminal with mobile connectivity and agent features](#item-19) ⭐️ 6.0/10
20. [Simon Willison launches Datasette Charts plugin for automatic visualization suggestions](#item-20) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Prelude 9B: Fully Open European Base LLM Released Under Apache 2.0](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 8.0/10

Prelude 9B is a new 9-billion-parameter European base language model released under the Apache 2.0 license, with the full training stack including the base model, pre-anneal and post-anneal checkpoints, intermediate checkpoints, training data, training configuration and code, W&B training logs, and evaluation results. This release is significant because it provides a fully reproducible and transparent LLM training pipeline, which is rare even among open-weight models, and it signals Europe's effort to catch up in the AI race while enabling researchers to study and fine-tune the model from its base form. The model was trained on 1024 GPUs, and while this is modest compared to frontier labs, the full release of data, code, and logs allows the community to verify and build upon the work; the instruct version is still pending, and the base model is intended for fine-tuning.

hackernews · magru · Dec 3, 17:32 · [Discussion](https://news.ycombinator.com/item?id=50749376)

**Background**: A base language model is a model trained on raw text to predict the next token, without instruction tuning or alignment. Fully open releases include not just the model weights but also the training data, code, and logs, which are essential for reproducibility and research. Apache 2.0 is a permissive open-source license that allows commercial use and modification.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/marianna13/prelude-9b-sft-v2">marianna13/ prelude - 9 b -sft-v2 · Hugging Face</a></li>
<li><a href="https://huggingface.co/datasets/marianna13/prelude-9b-posttrain-recipe">marianna13/ prelude - 9 b -posttrain-recipe · Datasets at Hugging Face</a></li>
<li><a href="https://ai-tldr.dev/models/mistral-small-3/">Mistral Small 3 — 24B Apache 2 . 0 LLM Specs | AI/TLDR</a></li>

</ul>
</details>

**Discussion**: The community reacted positively, with commenters excited about the fully open training data and the potential for fine-tuning a base model. Some discussed the compute scale of 1024 GPUs, wondering how it compares to big labs, while others saw the release as an important signal of Europe's growing presence in AI.

**Tags**: `#LLM`, `#open-source`, `#AI`, `#Europe`, `#model-release`

---

<a id="item-2"></a>
## [Sebastian Raschka Analyzes the Gap Between Open-Weight and Closed AI Models](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 8.0/10

Sebastian Raschka published a blog post analyzing how far open-weight AI models lag behind frontier closed models, sparking a Hacker News discussion with 226 points and 169 comments. This analysis is timely as open-weight models like Kimi and DeepSeek are increasingly used in production, and understanding the performance gap helps developers and enterprises make informed decisions about model selection and deployment strategies. The discussion included concrete cost comparisons, such as running Kimi K3.1 Pro locally requiring 8x B300 GPUs at ~$70-85/hr, and claims that DeepSeek Flash 1017 can achieve 100M tokens per dollar with cache hits.

hackernews · ModelForge · Dec 3, 16:22 · [Discussion](https://news.ycombinator.com/item?id=50748168)

**Background**: Open-weight models are AI models whose trained parameters (weights) are publicly released, allowing anyone to download, run, and modify them, unlike closed models such as GPT-4 which are only accessible via APIs. Benchmarks are standardized tests used to compare model capabilities, but they may not reflect real-world performance. Local deployment involves running models on private hardware, which can be costly but offers control and privacy.

<details><summary>References</summary>
<ul>
<li><a href="https://www.analyticsvidhya.com/blog/2025/04/open-weight-models/">What are Open Source and Open Weight Models ? | Analytics Vidhya</a></li>
<li><a href="https://llm-stats.com/benchmarks">AI & LLM Benchmarks 2026: Rankings, Scores & Results</a></li>
<li><a href="https://www.ibm.com/think/topics/llm-benchmarks">What are LLM benchmarks? - IBM</a></li>

</ul>
</details>

**Discussion**: Commenters debated the relevance of benchmark races, with some arguing that older models are adequate for many tasks and that cost and guardrails matter more. Others shared cost estimates for local deployment and noted that open models are catching up quickly, with one estimating a 6-7 month gap.

**Tags**: `#open-weight-models`, `#LLM`, `#AI-benchmarks`, `#model-deployment`, `#AI-costs`

---

<a id="item-3"></a>
## [MiniMax M4: Open-Weight LLM Outperforms Kimi K3.1 Pro at 30% Price](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax released M4, an open-weight multimodal Mixture-of-Experts model with 2.74T total parameters, 66B active parameters, and a 1M-token context window, claiming broad improvements over Kimi K3.1 Pro at roughly 30% of the price. The release includes a detailed technical report and demonstrates notable serving efficiency on Huawei hardware. This release intensifies competition in the open-weight LLM space, offering a cheaper alternative to Kimi K3.1 Pro with strong benchmark claims. The efficiency on Huawei chips could signal broader hardware diversification and cost reductions for AI inference. M4 is a natively multimodal MoE model with 66B active parameters per token and a 1M-token context window, available via API with thinking effort levels from low to max. The weights are not yet released, and pricing is $0.80/$3.10/$0.05 per million tokens for input/output/cache, compared to Kimi K3.1 Pro's $2.00/$10.0/$0.20.

hackernews · cmrdporcupine · Dec 3, 15:52 · [Discussion](https://news.ycombinator.com/item?id=50747624)

**Background**: MiniMax M4 is a large language model using a Mixture-of-Experts (MoE) architecture, which routes each token through a small subset of parameters to reduce compute per token. Open-weight models allow users to download and run them locally, unlike proprietary models. Kimi K3.1 Pro is a competing open-weight model from Moonshot AI with 3T total parameters and 104B active parameters.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/MiniMax-AI/MiniMax-M4/">GitHub - MiniMax-AI/MiniMax-M4 · GitHub</a></li>
<li><a href="https://openrouter.ai/minimax/minimax-m4">MiniMax M4 - API Pricing & Providers | OpenRouter</a></li>
<li><a href="https://benchlm.ai/models/minimax-m4">MiniMax M4 Benchmarks & Pricing (December 2026) | BenchLM.ai</a></li>

</ul>
</details>

**Discussion**: Community reactions are mixed: some praise the detailed technical report and cost efficiency on Huawei chips, with one user noting it could challenge Nvidia's dominance. However, others express skepticism based on past versions (M2 and M3) being overfit to benchmarks and underperforming in real-world use, while Simon Willison's hands-on test shows promising results across reasoning levels.

**Tags**: `#LLM`, `#open-weight-models`, `#AI`, `#benchmarks`, `#inference-cost`

---

<a id="item-4"></a>
## [Cloudflare moves full post-quantum deadline to 2027](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare announced it will be fully post-quantum by 2027, moving its previous 2029 deadline forward by two years under a new initiative called Project Quantum Leap. The company cited AI-accelerated cryptanalysis research as making the migration more urgent. As one of the largest internet infrastructure providers, Cloudflare's accelerated timeline could pressure other CDNs, cloud providers, and enterprises to speed up their own post-quantum migrations. It also signals that the threat model for widely used RSA and elliptic-curve cryptography is being reassessed industry-wide. Cloudflare says 73% of its traffic is already post-quantum protected, and it plans to address origin-side protection starting in Q1 2027. The announcement follows a joint statement from major tech companies calling for an immediate switch to post-quantum cryptography after an undisclosed AI breakthrough.

hackernews · jupenur · Dec 3, 12:26 · [Discussion](https://news.ycombinator.com/item?id=50744609)

**Background**: Post-quantum cryptography refers to algorithms designed to resist attacks from both classical and quantum computers, since widely used public-key schemes like RSA and elliptic-curve cryptography could be broken by a sufficiently powerful quantum computer running Shor's algorithm. Even though such quantum computers do not yet exist, migration takes years, and 'harvest now, decrypt later' attacks mean data encrypted today could be compromised in the future. NIST released its first post-quantum standards in 2024, and Cloudflare has spent nearly a decade pushing the industry toward adoption.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post-quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post-quantum cryptography</a></li>

</ul>
</details>

**Discussion**: Commenters expressed healthy skepticism, questioning whether post-quantum algorithms address the real threat if AI cryptanalysis is the concern, and citing concerns about weakened standardization and the need for decentralization. Others noted that Cloudflare's move shouldn't breed complacency and asked for clearer framing of why post-quantum is the operative qualifier.

**Tags**: `#post-quantum cryptography`, `#Cloudflare`, `#security`, `#quantum computing`, `#standards`

---

<a id="item-5"></a>
## [Airwars and AI Now Map the Anatomy of an AI Kill Chain](https://ai-killchain.airwars.org/) ⭐️ 8.0/10

Airwars and AI Now published an interactive investigation that walks through a fictional AI-enabled military strike across six stages of a kill chain, illustrating how errors can compound at each step. The project aims to demystify military AI by constructing an abstract targeting cycle based on the F2T2EA framework. The investigation provides a concrete, stage-by-stage view of how AI is integrated into lethal targeting, fueling debate on accountability and the adequacy of human oversight. It matters because autonomous and AI-assisted weapons are spreading, and understanding failure modes is essential for policy, ethics, and international humanitarian law. The interactive uses a fictional and simplified scenario to illustrate a six-stage kill chain, showing how small errors at each stage can cascade into civilian harm. It highlights that human operators may approve machine recommendations at very high rates and in very short times, raising questions about the meaningfulness of human control.

hackernews · tastyface · Dec 3, 08:18 · [Discussion](https://news.ycombinator.com/item?id=50742477)

**Background**: A kill chain is the sequence of steps needed to detect, identify, decide, and engage a target; the U.S. military's F2T2EA model (Find, Fix, Track, Target, Engage, Assess) is a common framework. AI is increasingly used at each stage to process sensor data, generate targeting options, and speed up decisions. Just war theory and international humanitarian law require distinction between combatants and civilians and proportionality in attacks, and these principles are tested when AI compresses decision timelines.

<details><summary>References</summary>
<ul>
<li><a href="https://ai-killchain.airwars.org/">Anatomy Of An AI Kill Chain</a></li>
<li><a href="https://explainx.ai/blog/airwars-ai-now-anatomy-of-an-ai-kill-chain-interactive-six-stages-december-2026">AI Kill Chain Explained: 6 Stages Where Errors Compound ...</a></li>
<li><a href="https://artificialweapons.com/kill-chain/">The AI Kill Chain — F2T2EA Explained | Artificial Weapons</a></li>

</ul>
</details>

**Discussion**: Commenters debated whether AI errors are worse than human errors, with some arguing the key question is comparative accuracy and others invoking the 1983 Stanislav Petrov incident as a case where human judgment averted catastrophe. Others challenged the moral hierarchy that treats civilian deaths as more tragic than combatant deaths, and discussed just war theory's allowance of collateral damage under certain conditions.

**Tags**: `#AI ethics`, `#autonomous weapons`, `#military AI`, `#just war theory`, `#AI safety`

---

<a id="item-6"></a>
## [Allen AI's Molmo 3 adds 3D understanding to open vision-language models](https://huggingface.co/blog/allenai/molmo3) ⭐️ 8.0/10

Allen AI has released Molmo 3, an open vision-language model family that combines 3D perception, visual grounding, and spatial and embodied reasoning with general image and video understanding. The release includes 4B and 8B parameter weights, training data, and code. Molmo 3 is notable because 3D understanding and grounding are novel capabilities for open vision-language models, which have traditionally focused on 2D tasks. This could accelerate research in robotics, embodied AI, and spatial reasoning by providing a fully open, reproducible foundation. The model comes in two sizes (4B and 8B) and is released with training data and code, continuing Allen AI's commitment to full openness. It integrates 3D perception with visual grounding, enabling tasks like localizing objects in 3D space based on natural language descriptions.

rss · Hugging Face Blog · Dec 3, 15:55

**Background**: Vision-language models (VLMs) are AI systems that process both images and text, enabling tasks like image captioning and visual question answering. Visual grounding refers to the ability to locate specific objects or regions in an image based on natural language descriptions. Molmo, first released by Allen AI in September 2024, is a family of open-source VLMs that aimed to close the gap between open and proprietary systems. Molmo 3 extends this line by adding 3D understanding, which is crucial for applications like robotics and augmented reality.

<details><summary>References</summary>
<ul>
<li><a href="https://allenai.org/blog/molmo3">Molmo 3: Bringing 3D understanding and grounding to an open ...</a></li>
<li><a href="https://allenai.org/molmo">Molmo | Ai2</a></li>
<li><a href="https://github.com/allenai/molmo">GitHub - allenai/molmo: Code for the Molmo Vision-Language ...</a></li>

</ul>
</details>

**Tags**: `#vision-language models`, `#3D understanding`, `#open-source AI`, `#multimodal learning`, `#Hugging Face`

---

<a id="item-7"></a>
## [Colin Percival Launches S3 Wormhole to Exploit Free AWS Data Transfer](https://www.daemonology.net/blog/2026-12-02-Launching-S3-Wormhole.html) ⭐️ 7.0/10

Colin Percival released S3 Wormhole, a tool that leverages the free intra-region data transfer from S3 to EC2 to move large datasets at minimal cost. The tool was announced on his blog and quickly gained attention on Hacker News for its clever exploitation of AWS pricing. This matters because data transfer costs are a major pain point in cloud computing, and S3 Wormhole demonstrates a novel way to bypass egress fees for certain workloads. It could inspire similar cost-optimization hacks and spark debate about the ethics of exploiting free tiers. S3 Wormhole uses standard S3 (not S3 Express One Zone) and relies on the fact that data transfer from S3 to EC2 within the same region is free, regardless of availability zone. The tool is designed for large datasets and may not be cost-effective for small transfers due to setup overhead.

hackernews · lewww · Dec 2, 21:15 · [Discussion](https://news.ycombinator.com/item?id=50736311)

**Background**: AWS charges for data transfer out of its cloud (egress fees), but data transfer from S3 to EC2 within the same region is free. This pricing quirk has been used by other projects, such as WarpStream, which writes to S3 Express One Zone to reduce latency and cost for Kafka workloads. Colin Percival is a well-known computer scientist and security researcher, founder of FreeBSD-based projects like Tarsnap.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Colin_Percival">Colin Percival - Wikipedia</a></li>
<li><a href="https://docs.aws.amazon.com/AmazonS3/latest/userguide/cost-optimization.html">Cost optimization - Amazon Simple Storage Service</a></li>

</ul>
</details>

**Discussion**: Commenters praised the cleverness of exploiting free intra-region transfer, with some comparing it to WarpStream's approach and noting that S3 Wormhole uses standard S3 rather than Express One Zone. Others questioned the practicality for small projects and raised ethical concerns about doing this without Amazon's knowledge, though many saw it as a badge of honor for 'weird' builders.

**Tags**: `#aws-s3`, `#data-transfer`, `#cloud-cost-optimization`, `#hacker-news`, `#networking`

---

<a id="item-8"></a>
## [Nixorium: NixOS fleet management tool used in school labs](https://github.com/giovantenne/nixorium) ⭐️ 7.0/10

Nixorium is a NixOS fleet management tool that is in daily use in a school's computer labs, as shared in a Show HN post. It aims to simplify the management of multiple NixOS machines through declarative configuration. This tool demonstrates a practical, real-world application of NixOS in an educational setting, which could encourage broader adoption of declarative infrastructure management. It also contributes to the growing ecosystem of NixOS fleet management solutions, offering an alternative to existing tools like Colmena and NixFleet. The tool is designed for managing fleets of NixOS machines, likely leveraging Nix flakes for reproducible configurations. Specific features and limitations are not detailed in the provided content, but community comments suggest interest in golden image generation and scaling.

hackernews · zener79 · Dec 3, 14:15 · [Discussion](https://news.ycombinator.com/item?id=50746009)

**Background**: NixOS is a Linux distribution built on the Nix package manager, known for its declarative configuration model where the entire system state is defined in configuration files. This allows for reproducible builds and atomic rollbacks. Fleet management tools like Nixorium help administrators deploy and maintain consistent configurations across many machines, which is especially useful in environments like school labs.

<details><summary>References</summary>
<ul>
<li><a href="https://wiki.nixos.org/wiki/NixOS_system_configuration">NixOS system configuration - Official NixOS Wiki</a></li>
<li><a href="https://github.com/sygint/nixos-fleet">GitHub - sygint/ nixos - fleet : NixOS fleet management CLI — deploy...</a></li>
<li><a href="https://discourse.nixos.org/t/nixfleet-declarative-nixos-fleet-management-with-signed-gitops/77195">NixFleet: Declarative NixOS fleet management ... - NixOS Discourse</a></li>

</ul>
</details>

**Discussion**: Commenters appreciate the tool but note that similar ideas have been rebuilt many times, citing MAAS and Satellite as older examples. Some users express interest in scaling NixOS in production and mention alternative tools like DAWO-Sextant. There is also nostalgia about older lab management software like Altiris Vision.

**Tags**: `#NixOS`, `#fleet management`, `#infrastructure as code`, `#declarative configuration`, `#Show HN`

---

<a id="item-9"></a>
## [Blog post argues grand cancer cure promises are misleading](https://www.science.org/content/blog-post/stop-it-just-stop-it) ⭐️ 7.0/10

A Science magazine blog post argues that repeated grand promises to 'cure cancer' in a set number of years are misleading and distract from practical, incremental improvements in treatment and prevention. The post criticizes the hype cycle around such declarations and calls for focusing on realistic progress. This critique matters because hype around curing cancer can distort public expectations, influence funding priorities, and undermine trust in science when promises are not met. It resonates with broader concerns about AI hype in medicine and the need for sustainable, evidence-based research funding. The post specifically calls out promises like 'cure cancer in X years' (or 'Real Soon Now') as unhelpful, and the discussion references historical optimism around the 2003 completion of the Human Genome Project as an example of premature expectations. It also notes that producing novel treatments is only a small link in the overall process of eliminating a disease.

hackernews · surprisetalk · Dec 3, 12:40 · [Discussion](https://news.ycombinator.com/item?id=50744748)

**Background**: Cancer is a complex group of diseases with many subtypes, each requiring different treatment approaches. While significant progress has been made in early detection and targeted therapies, cancer remains a leading cause of death globally. Grand promises to 'cure cancer' often oversimplify the challenge and can lead to public disappointment when timelines slip.

<details><summary>References</summary>
<ul>
<li><a href="https://sciencebasedmedicine.org/ibm-watson-versus-cancer-hype-meets-reality/">IBM’s Watson versus cancer : Hype meets... | Science-Based Medicine</a></li>
<li><a href="https://www.nytimes.com/2021/09/27/health/breast-cancer-chemotherapy-lung.html">Cancer Without Chemotherapy: ‘A Totally Different World’ - The New...</a></li>

</ul>
</details>

**Discussion**: Commenters largely agree with the critique, with some arguing that 'cure in X years' claims are funding grabs and that real bottlenecks lie in testing and feedback loops rather than generating candidates. Others point to tuberculosis as an example where cost-effective treatments exist but implementation and funding gaps persist, and suggest that AI alone cannot solve these systemic issues.

**Tags**: `#cancer research`, `#science policy`, `#AI hype`, `#healthcare`, `#funding`

---

<a id="item-10"></a>
## [Bayer's 'Feed a Bee' campaign allegedly used to fight bee protections](https://www.grilled.media/feed-a-bee/) ⭐️ 7.0/10

An investigative report by grilled.media alleges that Bayer's 'Feed a Bee' public relations campaign was used as a front to oppose bee protections and influence environmental policy. The campaign, which asked the public to pledge to plant flowers, reportedly helped Bayer 'court and neutralize' skeptical audiences, according to newly revealed documents. This case highlights how corporate greenwashing and astroturfing can shape environmental regulation, potentially delaying or weakening protections for pollinators. It raises concerns about the integrity of corporate-funded environmental initiatives and the need for greater transparency in marketing. The article notes that the campaign included awards for researchers and beekeepers, as well as events for children and parent bloggers, to build public support. However, some readers reported broken links in the article, which may hinder access to the evidence and citations.

hackernews · randycupertino · Dec 3, 14:43 · [Discussion](https://news.ycombinator.com/item?id=50746447)

**Background**: Greenwashing refers to PR campaigns that deceive the public into thinking an organization is environmentally friendly, while astroturfing is the practice of creating fake grassroots support for a corporate agenda. Bayer, a major pesticide manufacturer, launched 'Feed a Bee' in 2015 to promote pollinator forage, but critics argue such campaigns distract from the harm caused by pesticides like neonicotinoids to native bee populations.

<details><summary>References</summary>
<ul>
<li><a href="https://www.grilled.media/feed-a-bee/">Bayer's 'Feed a Bee' campaign was used to fight bee protections</a></li>
<li><a href="https://www.desmog.com/2026/12/03/revealed-inside-bayer-bee-care-campaign-that-helped-kill-us-environmental-laws/">Revealed: Inside the Bayer ‘Bee Care’ Campaign That Helped ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Greenwashing">Greenwashing</a></li>

</ul>
</details>

**Discussion**: Commenters expressed outrage, with some calling for stricter regulation of the marketing industry and others emphasizing that focusing on honey bees (which are livestock) distracts from the decline of native bees. Some suggested naming and shaming the PR firms involved and considering fraud charges, while one commenter noted the rise of one-person investigative publications.

**Tags**: `#corporate influence`, `#environmental policy`, `#greenwashing`, `#investigative journalism`, `#bees`

---

<a id="item-11"></a>
## [fMRI Thought Transfer into Qwen Language Model Demonstrated](https://ruxytrace.com/research/thought-transfer/) ⭐️ 7.0/10

A research project called RuxyTrace demonstrates transferring human thoughts into the Qwen language model by decoding fMRI brain data and feeding it through an adapter network. The project claims to use around 1,000 recordings per person for calibration and aligns brain signals to the latent space of Qwen. This work sits at the intersection of brain-computer interfaces and large language models, suggesting a potential path toward direct thought-to-text communication. If validated, it could impact assistive technologies for paralyzed individuals and raise significant privacy concerns about decoding thoughts without consent. The approach requires extensive per-person calibration (about 1,000 fMRI recordings) and relies on an adapter network to map brain signals to Qwen's internal representations, likely at a specific layer. The project's novelty is debated, as similar fMRI-to-text decoding methods have been explored in prior research.

hackernews · pioborgelt · Dec 3, 13:20 · [Discussion](https://news.ycombinator.com/item?id=50745210)

**Background**: fMRI (functional magnetic resonance imaging) measures brain activity by detecting changes in blood flow, and recent research has used it to reconstruct language from brain signals. Qwen is a family of open-source large language models developed by Alibaba Cloud, and adapter networks are small trainable modules that adapt a pre-trained model to new tasks without full retraining.

<details><summary>References</summary>
<ul>
<li><a href="https://grokipedia.com/page/Qwen_language_model">Qwen (language model)</a></li>
<li><a href="https://www.nature.com/articles/s41593-023-01304-9">Semantic reconstruction of continuous language from non ... Language Reconstruction with Brain Predictive Coding from ... Brain-Based Translation: fMRI Decoding of Spoken Words in ... BrainDEC: A Multimodal LLM for the Non-Invasive Decoding of ... From Brainwaves to Language and Vision: A Comprehensive Study ... Brain-Inspired fMRI-to-Text Decoding via Incremental and Wrap ... Towards decoding individual words from non-invasive brain ...</a></li>
<li><a href="https://arxiv.org/abs/2511.21760">[2511.21760] fMRI-LM: Towards a Universal Foundation Model ... Adapting Large Language Model for Cross-Subject Semantic ... yuxiangwei0808/fMRI-LM: Code repo for - GitHub CVPR 2026 Open Access Repository An fMRI visual neural encoding method with multimodal large ... fMRI-LM: Towards a Universal Foundation Model for Language ... BLEG: LLM Functions as Powerful fMRI Graph-Enhancer for Brain ...</a></li>

</ul>
</details>

**Discussion**: Commenters expressed skepticism about the novelty, noting that the adapter network may simply be trained to produce expected latents, and raised privacy concerns about future sensors that could read micro-tells. Others discussed the need for per-person calibration, comparing it to satellite signal locking, and questioned language dependence of thought decoding.

**Tags**: `#brain-computer-interface`, `#fMRI`, `#LLM`, `#privacy`, `#neuroscience`

---

<a id="item-12"></a>
## [misa77 claims up to 3x faster decompression than zstd with better ratios](https://github.com/welcome-to-the-sunny-side/misa77/tree/main) ⭐️ 7.0/10

A new LZ-based compression algorithm called misa77 has been released on GitHub, claiming decompression speeds up to 3x faster than zstd while achieving better compression ratios. It targets write-once, read-many workloads and is implemented in Rust. Faster decompression can significantly reduce CPU costs and latency in read-heavy systems such as databases, data analytics pipelines, and AI data loading. If the claims hold up, misa77 could offer a compelling alternative to zstd in scenarios where decompression is the bottleneck. The trade-off is compression speed: misa77 compresses at only about 10 MB/s, far slower than zstd's 350 MB/s at level 2, making it unsuitable for write-heavy or real-time compression. The algorithm is still experimental and has been tested on real datasets via a ClickHouse pull request and independent benchmarks like TurboBench.

hackernews · nonadhocproblem · Dec 3, 08:07 · [Discussion](https://news.ycombinator.com/item?id=50742379)

**Background**: Zstandard (zstd) is a popular lossless compression algorithm developed by Facebook, known for its excellent balance of compression ratio and speed. In many applications, decompression speed is critical because data is compressed once but decompressed many times, so a codec that trades slow compression for fast decompression can be valuable. misa77 is an LZ-based codec that specifically targets this write-once, read-many niche.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/welcome-to-the-sunny-side/misa77/tree/main">GitHub - welcome-to-the-sunny-side/misa77: Much faster ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Zstd">zstd - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters provided mixed but substantive feedback: orlp, who is developing a competing algorithm, noted that misa77's compression speed (~10 MB/s) is a major drawback compared to zstd's 350 MB/s. Others shared real-world testing on ClickHouse and independent benchmarks, and one user asked about handling billions of small messages with a dictionary.

**Tags**: `#compression`, `#zstd`, `#benchmarking`, `#rust`, `#systems`

---

<a id="item-13"></a>
## [Adobe Deactivates Perpetual Licenses for Acrobat Pro 2020](https://community.adobe.com/questions-9/adobe-acrobat-pro-2020-perpetual-license-won-t-active-since-today-1658778) ⭐️ 7.0/10

Adobe has stopped supporting and deactivated perpetual licenses for Acrobat Pro 2020, preventing users from reactivating their legally purchased software. Users report that Adobe Support offers no remedy, stating only that these perpetual licenses are no longer supported. This move raises significant concerns about software ownership and the reliability of perpetual licenses, as customers who paid a one-time fee for indefinite use find their licenses rendered useless. It could accelerate the shift toward subscription models and push users to seek alternative PDF tools. Adobe had scheduled end of support for Acrobat Pro 2020 on November 30, 2025, but that notice did not mention deactivating valid perpetual licenses. The deactivation appears to affect activation servers, leaving existing installations disrupted.

hackernews · JamesHist · Dec 3, 15:40 · [Discussion](https://news.ycombinator.com/item?id=50747415)

**Background**: A perpetual software license is a one-time payment model that grants the right to use a program indefinitely, as opposed to a subscription. Adobe has been transitioning its products to subscription-based licensing, and Acrobat Pro 2020 was one of the last perpetual-license versions of its PDF editor. The deactivation of these licenses means that even users who legally purchased the software can no longer activate it.

<details><summary>References</summary>
<ul>
<li><a href="https://cpl.thalesgroup.com/software-monetization/perpetual-license">What is a Perpetual Software License | Thales Cloud Security Products</a></li>
<li><a href="https://blog.techsoup.org/en-us/posts/adobe-acrobat-pro-cutoff-2024">April 2025 Cutoff for New Adobe Acrobat Pro 2020 Licenses</a></li>

</ul>
</details>

**Discussion**: Community reactions are strongly negative, with users expressing frustration over Adobe's handling of valid licenses and suggesting alternatives like open-source PDF tools or even piracy. Some question the need for Acrobat given the availability of free tools, while others share negative experiences with Adobe's subscription software.

**Tags**: `#software licensing`, `#Adobe`, `#perpetual licenses`, `#digital rights`, `#PDF tools`

---

<a id="item-14"></a>
## [Agent Harnesses Need eBPF-Style Instrumentation and Constraints](https://ut-infraai.github.io/2026/12/01/agent-harnesses-need-their-ebpf/) ⭐️ 7.0/10

A new blog post argues that AI agent harnesses should adopt eBPF-like instrumentation and strong typing/constraints to improve auditability and control, sparking a Hacker News discussion with 267 upvotes and 75 comments. As AI agents become more autonomous and widely deployed, the lack of transparency and enforceable constraints in agent harnesses poses security and reliability risks; this proposal could influence how future agent tooling is designed for auditability and safety. The article is conceptual and draws an analogy to eBPF, which allows sandboxed programs to run in the Linux kernel for observability and enforcement; commenters note that classical planning and SMT constraints have long addressed similar problems, and some criticize the eBPF naming as misleading.

hackernews · ronyw7 · Dec 3, 03:55 · [Discussion](https://news.ycombinator.com/item?id=50740535)

**Background**: eBPF (extended Berkeley Packet Filter) is a Linux kernel technology that lets developers run sandboxed programs to observe and control system events without changing kernel source code. An agent harness is the software around a large language model that provides tools, memory, permissions, and control loops to turn model outputs into actions. SMT (Satisfiability Modulo Theories) solvers determine whether logical formulas are satisfiable under certain theories, and are used for constraint checking and planning.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Berkeley_Packet_Filter">Berkeley Packet Filter - Wikipedia</a></li>
<li><a href="https://www.sentinelone.com/cybersecurity-101/cybersecurity/what-is-extended-berkeley-packet-filter-ebpf/">What is eBPF ( Extended Berkeley Packet Filter )?</a></li>
<li><a href="https://en.wikipedia.org/wiki/Satisfiability_modulo_theories">Satisfiability modulo theories - Wikipedia</a></li>
<li><a href="https://gonimbus.ai/blog/what-is-an-agent-harness/">What is an Agent Harness | Nimbus</a></li>

</ul>
</details>

**Discussion**: Commenters highlighted that classical planning and SMT constraints have been used in production for years, and that configs should be strongly typed and enforced. Others criticized the eBPF name as misleading, questioned the use of closed-source tools like Claude Code for research, and asked for practical sandboxing and policy enforcement solutions.

**Tags**: `#eBPF`, `#AI agents`, `#observability`, `#agent harnesses`, `#systems security`

---

<a id="item-15"></a>
## [VisionPsy2: Sub-1B Vision-Language Models for On-Device AI](https://huggingface.co/blog/qvac/visionpsy2-blog) ⭐️ 7.0/10

Tether AI Research's QVAC team released VisionPsy2 on December 3, 2026, comprising two open vision-language models: VisionPsy2-850M and VisionPsy2-490M, designed to run entirely on-device. The 850M model averages 69.30 across 26 multimodal benchmarks, reportedly the best among sub-4B VLMs tested, and answers in under 4 seconds on a Galaxy S26+. This demonstrates that compact vision-language models under 1B parameters can rival larger 2B+ models while running locally on phones, enabling private, offline, and low-latency multimodal AI without cloud dependency. It signals a shift toward efficient edge deployment, potentially broadening access to visual AI in privacy-sensitive and connectivity-constrained scenarios. The 490M variant answered in 2.9 seconds and used only 0.8 GB of memory on a Galaxy S26+, and the models run offline via GGUF and llama.cpp without sending images to any API. However, these results come from a company blog post and have not undergone peer review, so independent verification is still needed.

rss · Hugging Face Blog · Dec 3, 05:01

**Background**: Vision-language models (VLMs) combine image understanding with text generation, typically requiring billions of parameters and server-grade GPUs. On-device inference aims to run such models directly on smartphones or edge devices, but faces constraints in memory, latency, and power. Model compression techniques like quantization and knowledge distillation help shrink models while preserving performance, and formats like GGUF with llama.cpp enable efficient local execution.

<details><summary>References</summary>
<ul>
<li><a href="https://explainx.ai/blog/visionpsy2-tether-on-device-vlm-sub-1b-december-2026">VisionPsy2: 850M Vision Model Beats 2B Rivals on Phones ...</a></li>
<li><a href="https://tether.io/news/tethers-850m-vision-ai-model-outscored-larger-google-and-liquid-ai-models-in-tests/">Tether’s 850M Vision AI Model Outscored Larger Google and ...</a></li>
<li><a href="https://www.stuffinsider.com/posts/hugging-face-visionpsy2-sub-1b-on-device-vlm-41564e">Hugging Face VisionPsy2: Sub-1B On-Device VLM Model</a></li>

</ul>
</details>

**Tags**: `#vision-language models`, `#on-device AI`, `#model compression`, `#efficient inference`, `#multimodal learning`

---

<a id="item-16"></a>
## [Gemini API adds mid-conversation instructions and tool changes](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/) ⭐️ 7.0/10

Google has introduced mid-conversation system instruction and tool changes in the Gemini API, available in preview through the Interactions API. Developers can now update system instructions or tools in the middle of a conversation while keeping the prompt cache intact. This enhancement allows developers to dynamically adapt model behavior during a conversation without losing cached context, improving flexibility and efficiency for building conversational AI agents. It addresses a real limitation in API design and is likely to be widely adopted by Gemini API users. The feature carries no separate fee and works across all Gemini 4 models. Developers send a system_input step before user_input to change rules or tools mid-session, and earlier turns stay cached.

rss · Google AI Blog · Dec 3, 18:00

**Background**: The Gemini API is Google's interface for developers to integrate Gemini models into applications. System instructions define the model's behavior and tools allow it to call external functions. Previously, changing these mid-conversation would invalidate the prompt cache, forcing the model to reprocess the entire conversation and increasing costs and latency.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/">Mid-conversation system instructions in the Gemini API</a></li>
<li><a href="https://www.unite.ai/google-adds-mid-conversation-instructions-to-gemini-api-preserving-cache/">Google Adds Mid-Conversation Instructions to Gemini API ...</a></li>
<li><a href="https://letsdatascience.com/news/gemini-api-adds-mid-conversation-system-instructions-that-pr-53a1ebbf">Gemini API adds mid-conversation system instructions that ...</a></li>

</ul>
</details>

**Tags**: `#Gemini API`, `#conversational AI`, `#API design`, `#developer tools`, `#Google`

---

<a id="item-17"></a>
## [OpenAI Outlines Three-Pronged Approach to Measuring AI Alignment](https://openai.com/index/how-we-measure-alignment) ⭐️ 7.0/10

OpenAI published a blog post detailing its methodology for measuring AI alignment, which consists of static evaluations, monitoring during training and deployment, and adversarial auditing. The post explains what each approach can reveal and where it falls short. This structured overview provides AI safety practitioners with a framework for assessing alignment, highlighting the strengths and limitations of each measurement approach. It reflects OpenAI's ongoing efforts to transparently communicate its safety practices as AI systems become more capable and widespread. The three approaches are complementary: static evaluations test model behavior on predefined benchmarks, monitoring tracks behavior during training and deployment in real-time, and adversarial auditing involves deliberately probing for weaknesses. The post acknowledges that no single method is sufficient and that each has blind spots.

rss · OpenAI Blog · Dec 3, 12:00

**Background**: AI alignment refers to the challenge of ensuring that AI systems pursue intended goals and behave in accordance with human values. As AI models grow more powerful, measuring alignment—verifying that they are not pursuing unintended objectives—becomes critical for safe deployment. OpenAI, a leading AI research lab, has been developing evaluation methods to assess and mitigate risks.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/how-we-measure-alignment/">How we measure alignment - OpenAI</a></li>
<li><a href="https://en.wikipedia.org/wiki/AI_alignment">AI alignment - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#AI alignment`, `#AI safety`, `#evaluation`, `#monitoring`, `#OpenAI`

---

<a id="item-18"></a>
## [Laravel for COBOL: A Humorous Bridge Between Modern PHP and Legacy Code](https://github.com/pihedy/laravel-cobol) ⭐️ 6.0/10

A GitHub project called 'laravel-cobol' has been created that integrates the Laravel PHP framework with COBOL, allowing Laravel applications to interact with legacy COBOL systems. The project gained attention on Hacker News, sparking discussion about legacy modernization and AI-assisted coding. This project highlights the ongoing challenge of integrating modern web frameworks with legacy systems, particularly COBOL, which still powers many critical financial and governmental applications. It also reflects broader trends in legacy modernization and the potential role of AI coding agents in maintaining and transforming old codebases. The project is hosted on GitHub under the username 'pihedy' and appears to be a novel integration rather than a production-ready tool. The Hacker News discussion included references to a study on coding agents developing COBOL systems and Taylor Otwell's tweet about languages becoming an implementation detail.

hackernews · choult · Dec 3, 16:37 · [Discussion](https://news.ycombinator.com/item?id=50748433)

**Background**: Laravel is a popular open-source PHP web framework known for its elegant syntax and tools for building modern web applications. COBOL is a compiled English-like programming language designed in 1959 for business use, and it remains widely used in mainframe systems for large-scale transaction processing, especially in finance and government. Legacy modernization involves updating or integrating these older systems with modern technologies, a common challenge in the IT industry.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Laravel">Laravel - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/COBOL_programming_language">COBOL programming language</a></li>

</ul>
</details>

**Discussion**: Commenters found the project both humorous and thought-provoking, with one sharing a traumatic experience of maintaining a legacy COBOL system. Another referenced a study on coding agents developing COBOL systems, and some discussed the idea that programming languages are becoming an implementation detail, with integrated platforms like Laravel Cloud potentially winning in the AI coding era.

**Tags**: `#Laravel`, `#COBOL`, `#legacy modernization`, `#AI coding agents`, `#PHP`

---

<a id="item-19"></a>
## [Superlogical launches Rex terminal with mobile connectivity and agent features](https://www.superlogical.com/updates/rex-available-to-everyone) ⭐️ 6.0/10

Superlogical, co-founded by Mitchell Hashimoto, has released Rex, a cross-platform terminal and multiplexer that keeps sessions on a server so users can connect from desktop, mobile, and other devices. The launch includes agent features that let AI agents create and manage terminal windows. Rex targets developers who want persistent, multi-device terminal sessions and integrates with the growing trend of AI coding agents operating in the terminal. Its launch sparks debate about trust and open-source expectations for tools that handle sensitive developer input. Rex is a commercial product; the mobile apps are clients that connect to a Rex server, and the Windows and Linux clients are noted as being in development. The agent skills allow agents to create, name, and arrange windows, as highlighted by a beta user.

hackernews · kylebarron · Dec 3, 17:20 · [Discussion](https://news.ycombinator.com/item?id=50749139)

**Background**: A terminal multiplexer like tmux or screen lets users run multiple terminal sessions in one window and detach/reattach them. Rex extends this by storing sessions on a server, enabling access from any device, and adds agent-oriented features. Mitchell Hashimoto is known for creating Vagrant, Terraform, and the Ghostty terminal.

<details><summary>References</summary>
<ul>
<li><a href="https://www.superlogical.com/">Superlogical</a></li>
<li><a href="https://terminaltrove.com/terminals/rex-terminal/">Rex by Superlogical - Terminal and Multiplexer</a></li>
<li><a href="https://www.bitdoze.com/superlogical-rex/">Superlogical Rex: Ghostty Creator's Terminal Multiplexer</a></li>

</ul>
</details>

**Discussion**: Commenters expressed concern about running a closed-source terminal that handles all typed input, with one calling it a significant risk. Others recommended the Apache 2.0 licensed Herdr as a more capable alternative, while a beta user praised Rex's mobile connectivity and agent features. Some still found the product's core value unclear.

**Tags**: `#terminal`, `#developer-tools`, `#open-source`, `#product-launch`, `#hacker-news`

---

<a id="item-20"></a>
## [Simon Willison launches Datasette Charts plugin for automatic visualization suggestions](https://simonwillison.net/2026/Dec/2/datasette-charts/) ⭐️ 6.0/10

Simon Willison announced Datasette Charts, a brand new plugin for Datasette that automatically suggests charts such as maps, line charts, bar charts, calendar heatmaps, and box charts based on the shape of the data. He demonstrated the plugin in a video exploring iNaturalist brown pelican sightings, released as part of Datasette Advent Day 2. This plugin lowers the barrier to exploratory data analysis in Datasette by letting users see relevant visualizations without writing chart configuration themselves. It strengthens the Datasette ecosystem for journalists, researchers, and data-curious users who want quick visual insight from tabular data. According to the release notes, the plugin works against any table or arbitrary SQL query in Datasette and defines several chart types using vendored D3, Observable Plot, and topojson-client. The initial release was version 0.1a0, indicating it is still an early alpha.

rss · Simon Willison · Dec 2, 23:59

**Background**: Datasette is an open-source tool by Simon Willison for exploring and publishing data, typically backed by SQLite databases and accessed through a web interface. iNaturalist is a citizen-science platform where users record and identify observations of plants, animals, and fungi, amassing hundreds of millions of open biodiversity records. Datasette Charts builds on this by inspecting query results and recommending suitable chart types automatically.

<details><summary>References</summary>
<ul>
<li><a href="https://simonwillison.net/2026/Nov/23/datasette-charts/">Release: datasette - charts 0.1a0 | Simon Willison’s Weblog</a></li>
<li><a href="https://en.wikipedia.org/wiki/INaturalist">INaturalist</a></li>

</ul>
</details>

**Tags**: `#datasette`, `#visualization`, `#data-exploration`, `#open-source`, `#simon-willison`

---
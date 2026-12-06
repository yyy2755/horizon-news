---
layout: default
title: "Horizon Summary: 2026-12-06 (EN)"
date: 2026-12-06
lang: en
---

> From 14 items, 14 important content pieces were selected

---

1. [Tencent's Hy4 model solves 65 of 140 open math problems with Lean](#item-1) ⭐️ 8.0/10
2. [The Bitter Lesson for Agent Memory](#item-2) ⭐️ 8.0/10
3. [Intel Confirms Unfixable Hyper-Threading Flaw in Multiple CPU Generations](#item-3) ⭐️ 8.0/10
4. [Blogger deciphers Zürich law firm's window cryptogram, sparking HN debate on AI and puzzles](#item-4) ⭐️ 7.0/10
5. [Nick Sullivan's site visualizes the cost of breaking elliptic curves](#item-5) ⭐️ 7.0/10
6. [Lutnick Accused of Interfering in Nvidia Probes, Deputies Went to FBI](#item-6) ⭐️ 7.0/10
7. [Gist Cataloging LLM UI Smells Sparks Debate on AI Design Homogenization](#item-7) ⭐️ 7.0/10
8. [Blog Post Argues Local Open-Weight LLMs Like Qwen 3.8 27B Are Now 'Good Enough'](#item-8) ⭐️ 7.0/10
9. [Gemini API adds mid-conversation system instructions](#item-9) ⭐️ 7.0/10
10. [Datasette Apps lets you build sandboxed HTML+JS dashboards inside Datasette](#item-10) ⭐️ 7.0/10
11. [Mt. Gox still hasn't finished paying creditors, 12 years on](#item-11) ⭐️ 6.0/10
12. [Blogger keeps 2012 Kindle Paperwhite alive in 2026, sparking HN discussion](#item-12) ⭐️ 6.0/10
13. [Trump Waives Pollution Rules at Texas Plant Emitting Carcinogens](#item-13) ⭐️ 6.0/10
14. [Datasette Agent: AI assistant for SQLite data analysis](#item-14) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Tencent's Hy4 model solves 65 of 140 open math problems with Lean](https://hy.tencent.ai/research/hymath?langVersion=en) ⭐️ 8.0/10

Tencent's open-source Hy4 model, a 770B-parameter Mixture-of-Experts with 49B active parameters, solved 65 out of 140 open mathematical problems when paired with the Lean theorem prover and a multi-agent prover called HyProver. Of these, 52 were solved directly by the standalone Hy4 model, and 13 additional problems were solved when Hy4 was combined with HyProver. This result demonstrates that relatively small open-source models can tackle frontier mathematical research when paired with formal verification tools, potentially democratizing access to AI-assisted theorem proving. It also fuels the debate on whether the key to solving hard math problems lies in the model's intelligence or in the feedback loop provided by Lean. The Hy4 model has 770B total parameters with 49B active, and the system solved 52 problems standalone and 13 more with HyProver. Community members noted that the approach relies on Lean as a trial-and-error feedback loop, and that Hy4-Flash performs well on Lean formalization benchmarks but still trails specialized models like Astra 6.2.

hackernews · iamjs · Dec 6, 16:04 · [Discussion](https://news.ycombinator.com/item?id=50784883)

**Background**: Lean is an interactive theorem prover and functional programming language used for formal verification in mathematics and software engineering. It allows mathematicians to write proofs that are mechanically checked for correctness. Large language models can be combined with Lean to iteratively generate and verify proof steps, creating a feedback loop that helps solve complex problems. Tencent's Hy4 is a Mixture-of-Experts model that activates only a fraction of its parameters per token, making it efficient for large-scale reasoning tasks.

<details><summary>References</summary>
<ul>
<li><a href="https://hy.tencent.ai/research/hy4">Tencent Hy</a></li>
<li><a href="https://www.tencent.com/tencent-releases-and-open-sources-tencent-hy4-preview/">Tencent Releases and Open-Sources Tencent Hy4 preview</a></li>
<li><a href="https://lean-lang.org/">Lean Programming Language</a></li>

</ul>
</details>

**Discussion**: Commenters debated whether Lean or the model is the real star, with some arguing that the approach is essentially a trial-and-error loop limited by time and tokens. Others were impressed that a 35B-active model achieved these results, and noted that Hy4-Flash performs well on Lean formalization benchmarks but still lags behind specialized models like Astra 6.2. There was also confusion about the number 65, which was clarified as the total number of problems solved.

**Tags**: `#LLM`, `#mathematics`, `#Lean`, `#open-source`, `#theorem-proving`

---

<a id="item-2"></a>
## [The Bitter Lesson for Agent Memory](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory) ⭐️ 8.0/10

An essay applies Richard Sutton's 'bitter lesson' to AI agent memory design, arguing that complex memory architectures may be unnecessary as models scale, and it sparked a rich discussion with 550 upvotes and 172 comments. This matters because it challenges the prevailing trend of building elaborate memory systems for AI agents, suggesting that simpler approaches leveraging model scaling could be more effective and could reshape how developers design agent memory. The author frames memory as information that reduces future uncertainty by updating a model's frozen representation of the world with waking experience, while commenters add principles like 'don't throw away information until you absolutely have to' and caution against overgeneralizing experimental results.

hackernews · tosh · Dec 6, 00:06 · [Discussion](https://news.ycombinator.com/item?id=50779419)

**Background**: The 'bitter lesson' is an observation by AI researcher Richard Sutton that general methods leveraging computation and data scaling consistently outperform methods relying on human-crafted modeling assumptions. Agent memory refers to systems that allow AI agents to retain context and learn from past interactions, often involving complex architectures for storing and retrieving information.

<details><summary>References</summary>
<ul>
<li><a href="https://cognitivemedium.com/bitter-lesson">Reflections on 'The Bitter Lesson '</a></li>
<li><a href="https://redis.io/blog/ai-agent-memory-stateful-systems/">AI agent memory: types, architecture & implementation - Redis</a></li>
<li><a href="https://www.jetbrains.com/pages/ai-agents/architecture/ai-agent-memory/">Memory in AI Agents: Types and Implementation - JetBrains</a></li>

</ul>
</details>

**Discussion**: The discussion was largely positive, with the author engaging directly and commenters offering nuanced counterpoints. Key viewpoints included a general principle of not discarding information prematurely, skepticism about overgeneralizing experimental results, and concerns that naive memory systems often fail due to lack of temporality and scope specification.

**Tags**: `#agent-memory`, `#bitter-lesson`, `#machine-learning`, `#AI-agents`, `#scaling`

---

<a id="item-3"></a>
## [Intel Confirms Unfixable Hyper-Threading Flaw in Multiple CPU Generations](https://tldrdailynews.com/news/technology/technology/intel-confirms-unfixable-hyper-threading-flaw-in-alder-raptor-and-meteor-lake-cpus-blwieqih1m) ⭐️ 8.0/10

Intel has officially documented a Hyper-Threading flaw affecting Alder Lake, Raptor Lake, and Meteor Lake processors, as well as some Core Ultra 200U chips, with no fix planned. The issue, listed in November 2026 specification updates under errata ADL095, RPL081, and MTL085, causes one logical thread to delay instruction execution on the same core under certain microarchitectural conditions. This is a significant hardware reliability and security issue spanning multiple CPU generations, potentially affecting a vast installed base of Intel systems. It raises questions about Intel's disclosure practices and the trust users place in Hyper-Threading for performance and isolation guarantees. The flaw is documented as an erratum with no planned microcode fix, meaning affected CPUs will remain susceptible. The real-world performance impact is unclear, but the delay occurs when one thread executes long-latency instructions while the other thread is active on the same core.

hackernews · lucamark · Dec 6, 07:53 · [Discussion](https://news.ycombinator.com/item?id=50781892)

**Background**: Hyper-Threading is Intel's simultaneous multithreading technology that allows a single physical CPU core to present two logical threads to the operating system, improving utilization by overlapping work. CPU errata are documented hardware bugs that may be fixed via microcode updates or worked around in software; an unfixable erratum means the behavior is inherent to the silicon. Intel typically publishes errata in specification updates for each processor family.

<details><summary>References</summary>
<ul>
<li><a href="https://tldrdailynews.com/news/technology/technology/intel-confirms-unfixable-hyper-threading-flaw-in-alder-raptor-and-meteor-lake-cpus-blwieqih1m">Intel Confirms Unfixable Hyper - Threading Flaw in Alder , Raptor</a></li>
<li><a href="https://www.techpowerup.com/355512/intel-confirms-hyper-threading-flaw-across-multiple-cpu-generations-no-fix-planned">Intel Confirms Hyper-Threading Flaw Across Multiple CPU Generations...</a></li>
<li><a href="https://www.notebookcheck.net/Intel-finds-Hyper-Threading-bug-affecting-multiple-Core-CPU-generations-but-has-no-fix-for-it.1468434.0.html">Intel finds Hyper - Threading bug affecting... - Notebookcheck News</a></li>

</ul>
</details>

**Discussion**: Commenters linked to official Intel errata and the original TechPowerUp article, while debating whether the bug contradicts the intended semantics of Hyper-Threading. Some criticized Intel's communication, citing past commitments to candor, and others referenced related research on long instruction runtimes and SMM attacks.

**Tags**: `#intel`, `#cpu`, `#hyper-threading`, `#hardware-security`, `#errata`

---

<a id="item-4"></a>
## [Blogger deciphers Zürich law firm's window cryptogram, sparking HN debate on AI and puzzles](https://www.dogatekin.com/blog/zurich-cryptogram/) ⭐️ 7.0/10

A blog post by Dogatekin describes how the author deciphered a cryptogram displayed in a Zürich law firm's window, detailing the manual puzzle-solving process. The post gained attention on Hacker News, generating 67 comments about substitution ciphers, AI's ability to solve them, and the value of human puzzle-solving. The story highlights the enduring appeal of classical cryptography puzzles and raises timely questions about AI's growing capability to solve them instantly, potentially diminishing the satisfaction of manual problem-solving. It also connects to broader discussions about the role of human skill versus automation in puzzle-solving and cryptography education. The cryptogram is a simple substitution cipher, where each letter is replaced by another letter or symbol consistently, and can often be solved by hand using frequency analysis and pattern recognition. The blog post includes an interactive SVG of the symbols, which commenters praised as a nice touch.

hackernews · thetrustworthy · Dec 6, 16:20 · [Discussion](https://news.ycombinator.com/item?id=50785014)

**Background**: A substitution cipher is a classical encryption method that replaces units of plaintext with ciphertext according to a fixed system, and simple monoalphabetic versions can be cracked using frequency analysis, a technique first described by Al-Kindi around 850 AD. Cryptograms are puzzles based on such ciphers, often solved by hand using letter frequencies, common word patterns, and short words. Modern AI models like ChatGPT can now solve these puzzles quickly, as demonstrated in the discussion.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Substitution_cipher">Substitution cipher</a></li>
<li><a href="https://www.wikihow.com/Solve-a-Cryptogram">How to Solve a Cryptogram: A Beginner's Guide - wikiHow How to Solve a Cryptogram - Puzzle Baron How To Solve Cryptograms in 7 Steps - Word Finder How to Solve Cryptograms: Frequency, Patterns and Examples How to Solve Cryptograms: A Beginner's Guide How to Solve Cryptograms: Tips & Strategies | Puzzone How to Solve Cryptogram Puzzles - The Puzzle Doctor</a></li>
<li><a href="https://wordfinder.yourdictionary.com/blog/how-to-solve-cryptograms-in-7-steps/">How To Solve Cryptograms in 7 Steps - Word Finder How to Solve Cryptograms: Frequency, Patterns and Examples How to Solve Cryptograms: A Beginner's Guide How to Solve Cryptograms: Tips & Strategies | Puzzone How to Solve Cryptogram Puzzles - The Puzzle Doctor</a></li>

</ul>
</details>

**Discussion**: Commenters shared nostalgic reflections on treasuring handmade imperfections and classic puzzles, with one recommending Edgar Allan Poe's 'The Gold Bug' as an introduction to substitution ciphers. Others expressed sadness that AI like ChatGPT can now solve such puzzles in one shot, while some praised the interactive SVG and the fun of manual decryption in games.

**Tags**: `#cryptography`, `#puzzle-solving`, `#AI`, `#Hacker News`, `#substitution cipher`

---

<a id="item-5"></a>
## [Nick Sullivan's site visualizes the cost of breaking elliptic curves](https://ecdlp.live/) ⭐️ 7.0/10

Nick Sullivan (Cloudflare) launched ecdlp.live, a leaderboard-style website that demonstrates the escalating computational cost of breaking elliptic curves, from toy models to production curves like P-256 and BN254. The site makes abstract security margins tangible, sparking discussion about attack economics and whether curves like BN254 with a work factor of 2^100 are still safe for production use. The site illustrates that breaking P-256 at roughly 80 bits of security would still cost an eight-figure sum (or seven figures with AI assistance), while BN254's 2^100 work factor is now questioned by the Ethereum Foundation.

hackernews · grittygrease · Dec 6, 17:44 · [Discussion](https://news.ycombinator.com/item?id=50785772)

**Background**: Elliptic-curve cryptography (ECC) relies on the difficulty of the elliptic curve discrete logarithm problem (ECDLP), where the best known generic attack is Pollard's rho algorithm, requiring about the square root of the group order. Security levels are expressed in bits, so an 80-bit security level means an attacker needs roughly 2^80 operations, and ECC key sizes are typically twice the security level. BN254 is a pairing-friendly curve used in Ethereum's zero-knowledge proofs, and its security margin has been debated.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Elliptic-curve_cryptography">Elliptic-curve cryptography - Wikipedia</a></li>
<li><a href="http://koclab.cs.ucsb.edu/teaching/ecc/project/2015Projects/Blumenfeld-Paper.pdf">Pollard ’ s rho algorithm for elliptic curves</a></li>
<li><a href="https://en.wikipedia.org/wiki/Elliptic_Curve_Digital_Signature_Algorithm">Elliptic Curve Digital Signature Algorithm - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters found the site thought-provoking, with tptacek speculating that Sullivan anticipates a future where new attacks can break toy curves and be demonstrated with a leaderboard. Others noted the poor kerning that makes 2^126 look like 2^1 26, and NelsonMinar highlighted that BN254 is in production at a 2^100 work factor while the Ethereum Foundation now warns it may not be safe.

**Tags**: `#elliptic-curves`, `#cryptography`, `#security`, `#computational-complexity`, `#hackernews`

---

<a id="item-6"></a>
## [Lutnick Accused of Interfering in Nvidia Probes, Deputies Went to FBI](https://newrepublic.com/post/218584/lutnick-intefered-nvidia-probes-deputies-fbi) ⭐️ 7.0/10

A report alleges that Commerce Secretary Howard Lutnick improperly interfered in investigations involving Nvidia, prompting his own deputies to report their concerns to the FBI. The alleged interference comes amid a broader scandal involving Nvidia, export controls, and the Commerce Department's handling of chip sales to China. The allegations raise serious questions about political interference in antitrust and export-control enforcement at the Commerce Department, which oversees critical AI chip export policies. If substantiated, they could undermine public trust in U.S. tech policy and affect how Nvidia and other chipmakers navigate U.S.-China tensions. The report claims that Lutnick's interference was significant enough that his deputies felt compelled to contact the FBI, though specific details of the alleged interference have not been fully disclosed. The controversy is linked to the Commerce Department's scrutiny of Megaspeed, a company accused of diverting advanced Nvidia chips to China in violation of export controls.

hackernews · cdrnsf · Dec 6, 20:21 · [Discussion](https://news.ycombinator.com/item?id=50787332)

**Background**: The Commerce Department is responsible for enforcing U.S. export controls, including restrictions on advanced AI chips like those made by Nvidia. Nvidia has faced antitrust scrutiny and investigations into whether its chips were illegally diverted to China. Howard Lutnick, a businessman and Trump appointee, has been a controversial figure in these policy debates.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theguardian.com/business/live/2026/nov/09/nvidia-jensen-huang-scandal-investigation-ai-industry-tech-stocks-recovery-slump-latest-news-updates">Nvidia ’s value tumbles after ‘honeytrap’ investigation ... | The Guardian</a></li>
<li><a href="https://www.independent.co.uk/news/world/americas/us-politics/todd-blanche-trump-jensen-huang-nvidia-investigations-b3090873.html">Todd Blanche erupts over questions about investigations into Jensen...</a></li>
<li><a href="https://www.cnbc.com/2026/11/13/howard-lutnick-nvidia-jensen-huang-china-cantor-fitzgerald.html">Howard Lutnick 's sons' Nvidia ties amid Jensen Huang China spy...</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters expressed outrage over the alleged corruption, with some arguing that the government is compromised and that officials are profiting from Nvidia stock. Others criticized the administration's AI policy, noting that Nvidia CEO Jensen Huang's push to sell chips to China may have conflicted with congressional China hawks.

**Tags**: `#tech-policy`, `#nvidia`, `#government-corruption`, `#antitrust`, `#ai-export-controls`

---

<a id="item-7"></a>
## [Gist Cataloging LLM UI Smells Sparks Debate on AI Design Homogenization](https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb) ⭐️ 7.0/10

A GitHub gist by Taylor Finley catalogs common UI 'smells' in LLM-generated interfaces, listing patterns like excessive visual flourish and poor state communication. The gist, which the author says was intended only as a quick reference to point an agent at, reached the front page of Hacker News and generated over 600 points and 270 comments. As LLMs increasingly generate user interfaces, these recurring design flaws risk becoming standardized, leading to a homogenized aesthetic that prioritizes superficial polish over usability. The discussion highlights the need for human creativity to push AI outputs beyond the 'average' and for better UX principles in AI-assisted design. The gist identifies specific UI smells such as gratuitous animations, poor contrast, and layouts that fail to orient the user, and it argues that visual flourish should exist solely to reduce cognitive friction. The author notes the list was originally an all-caps rant inspired by a film school professor and was not intended for broad sharing.

hackernews · supermatt · Dec 6, 13:36 · [Discussion](https://news.ycombinator.com/item?id=50783703)

**Background**: LLMs are now frequently used to generate code for user interfaces, from simple web pages to complex dashboards. This has led to a recognizable style of AI-generated design, often characterized by generic layouts and overuse of visual effects. Critics worry this trend could stifle innovation and lead to a monoculture in digital design, as AI models tend to reproduce the most common patterns in their training data.

<details><summary>References</summary>
<ul>
<li><a href="https://www.wwwatch.dev/journal/2026-05-29/ai-writing-and-ui-patterns-you-can-now-smell">The Homogenization Problem: When AI Output Becomes a Tell</a></li>
<li><a href="https://arxiv.org/abs/2510.22954">[2510.22954] Artificial Hivemind: The Open-Ended Homogeneity of...</a></li>

</ul>
</details>

**Discussion**: Commenters engaged in a substantive debate about the causes of UI homogenization, with some pointing to Apple's influence and others arguing that AI merely exacerbates a pre-existing trend. One commenter used the metaphor of an embedding vector in the middle of a cluster to describe how LLMs produce the 'most average' design, urging humans to push toward uniqueness. Another challenged the author's film analogy, noting that camera pans without following an object can serve valid expository or dramatic purposes.

**Tags**: `#LLM`, `#UI/UX`, `#AI-generated code`, `#design patterns`, `#software engineering`

---

<a id="item-8"></a>
## [Blog Post Argues Local Open-Weight LLMs Like Qwen 3.8 27B Are Now 'Good Enough'](https://www.potluria.com/blog/local-models-are-good-enough-now) ⭐️ 7.0/10

A blog post titled 'Local models are good enough now' argues that open-weight local LLMs such as Qwen 3.8 27B are now viable for many everyday tasks, prompting a large Hacker News discussion with 490 points and 401 comments. The debate matters for practitioners deciding between local and hosted models, because it highlights that 'good enough' depends on context-specific benchmarks, privacy needs, cost, and control rather than raw model size alone. Commenters noted that Qwen 3.8 27B is impressive for its size but only roughly comparable to Claude Haiku on average, and that the economics of local deployment remain unfavorable while GPU and RAM prices are overheated, making payback require years of sustained daily usage.

hackernews · potluri · Dec 6, 12:32 · [Discussion](https://news.ycombinator.com/item?id=50783316)

**Background**: Open-weight LLMs are models whose trained parameters are published under a license allowing users to download, run, fine-tune, and often commercialize them on their own hardware. Qwen 3.8 27B is a 28-billion-parameter image-text-to-text model from Alibaba's Qwen family, available on Hugging Face and Ollama, and is often cited as a strong local option for coding and agentic tasks.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/Qwen/Qwen3.8-27B">Qwen/Qwen3.8-27B · Hugging Face</a></li>
<li><a href="https://ollama.com/library/qwen3.8:27b">qwen3.8:27b - ollama.com</a></li>
<li><a href="https://www.zeour.co.uk/glossary/open-weight-llm">Open - Weight LLM — Llama, Mistral, Qwen, DeepSeek Explained</a></li>

</ul>
</details>

**Discussion**: Commenters pushed back on the hype: one said Qwen 3.8 27B only trades blows with Haiku and that the author's experience is 'not normal,' while another noted a similar 'local models are good now' post six months earlier about Gemma 4 26B. Others emphasized building custom evals to define 'good enough' and argued local models are mainly justified for privacy or control, since hardware costs still outweigh cloud savings for most users.

**Tags**: `#local-llms`, `#open-weight-models`, `#ai-infrastructure`, `#benchmarking`, `#hackernews-discussion`

---

<a id="item-9"></a>
## [Gemini API adds mid-conversation system instructions](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/) ⭐️ 7.0/10

Google's Gemini API now supports mid-conversation system instructions, allowing developers to dynamically update system prompts during a session without resetting the conversation. This enables real-time adjustments to model behavior based on evolving context or user input. This feature gives developers more control over agent workflows, enabling dynamic tool authentication, cache preservation, and personalized interactions. It aligns Gemini with similar capabilities in other LLM APIs like Claude, potentially improving efficiency and security in multi-turn applications. The implementation appends special system_input messages to the conversation rather than modifying the top-level system prompt, preserving the prefix cache. This approach is similar to Claude's API, which has allowed mid-conversation system prompts since May and inline tool definitions since September.

hackernews · gmays · Dec 6, 17:08 · [Discussion](https://news.ycombinator.com/item?id=50785466)

**Background**: System instructions are initial prompts that guide an LLM's behavior, setting its role and constraints. Traditionally, they are fixed at the start of a conversation, and changing them mid-session would reset the model's context and invalidate cached computations. Mid-conversation system instructions allow dynamic updates without losing conversational history or cache benefits.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50785466">Mid - conversation system instructions in the Gemini API | Hacker News</a></li>
<li><a href="https://ai.google.dev/gemini-api/docs/text-generation">Text generation | Gemini API | Google AI for Developers</a></li>

</ul>
</details>

**Discussion**: Commenters raised concerns about potential ad injection, where system instructions could be used to bias recommendations toward paying advertisers. Others discussed practical benefits like tool authentication and cache invalidation cost savings, and questioned why system prompts carry more weight than user messages.

**Tags**: `#Gemini API`, `#LLM`, `#system prompts`, `#API design`, `#AI agents`

---

<a id="item-10"></a>
## [Datasette Apps lets you build sandboxed HTML+JS dashboards inside Datasette](https://simonwillison.net/2026/Dec/6/datasette-apps/) ⭐️ 7.0/10

Simon Willison released Datasette Apps, a new plugin that lets users create self-contained HTML+JavaScript applications that run in a sandbox inside Datasette and can execute read-only SQL queries against attached databases. In a demo video for Datasette Advent Day 6, he built a custom dashboard app using iNaturalist pelican sightings data. This plugin extends Datasette from a data exploration and publishing tool into a platform where users can build and host custom interactive dashboards without leaving the Datasette environment. It lowers the barrier for data journalists, researchers, and developers to create tailored visualizations and share them securely alongside their data. Datasette Apps run in a tightly constrained sandbox that limits them to approved Datasette data access and blocks communication with external sites unless those hosts are explicitly allowed. By default they can only run read-only SQL queries, but write queries are possible if configured with stored queries.

rss · Simon Willison · Dec 6, 21:40

**Background**: Datasette is an open-source tool for exploring and publishing data, built on SQLite, that turns databases into interactive websites and APIs. It is widely used by data journalists, archivists, and local governments to share datasets. Plugins extend its functionality, and Datasette Apps is one such plugin that adds sandboxed application hosting.

<details><summary>References</summary>
<ul>
<li><a href="https://simonwillison.net/2026/Jun/18/datasette-apps/">Datasette Apps: Host custom HTML applications inside Datasette</a></li>
<li><a href="https://github.com/datasette/datasette-apps">GitHub - datasette/datasette-apps: Apps that live inside ...</a></li>
<li><a href="https://datasette.io/">Datasette: An open source multi-tool for exploring and ...</a></li>

</ul>
</details>

**Tags**: `#datasette`, `#data-tools`, `#javascript`, `#sandboxing`, `#data-visualization`

---

<a id="item-11"></a>
## [Mt. Gox still hasn't finished paying creditors, 12 years on](https://blog.everstrike.io/mt-gox-repayment-timeline/) ⭐️ 6.0/10

A blog post revisits the 12-year Mt. Gox creditor repayment process, noting that the rehabilitation trustee has extended the repayment deadline to October 31, 2027. The post is accompanied by Hacker News comments sharing personal experiences and correcting details about claim trading. The prolonged Mt. Gox repayment saga highlights the complexities and delays in bankruptcy proceedings for cryptocurrency exchanges, affecting thousands of creditors who have waited over a decade for compensation. It also underscores the risks of centralized exchanges and the importance of claim trading mechanisms. The repayment deadline has been pushed to October 31, 2027, and creditors have faced hurdles such as unreadable document submissions and broken English communications. Some creditors sold their claims to Fortress Investment Group for about 10% of the total value years ago, which turned out to be close to the actual payout.

hackernews · martin_hansen · Dec 6, 14:28 · [Discussion](https://news.ycombinator.com/item?id=50784058)

**Background**: Mt. Gox was a Tokyo-based bitcoin exchange that handled over 70% of all bitcoin transactions before collapsing in 2014 after losing hundreds of thousands of bitcoins to theft. The exchange entered bankruptcy proceedings, and creditors have been waiting for repayment ever since. In 2021, a rehabilitation plan was approved, allowing for repayments in bitcoin and bitcoin cash, but the process has been repeatedly delayed due to legal and logistical challenges.

<details><summary>References</summary>
<ul>
<li><a href="https://www.mtgox.com/">Mt. Gox</a></li>
<li><a href="https://trustwallet.com/blog/academy/mt-gox-explained">The Story of Mt . Gox : Explained | Trust Wallet</a></li>
<li><a href="https://blockonomi.com/mt-gox-hack/">The History of the Mt Gox Hack: Bitcoin's Biggest Heist</a></li>

</ul>
</details>

**Discussion**: Commenters shared personal anecdotes, such as one user who turned a few hundred dollars into $100k after 11 years, and another who gave up due to document verification issues. A key correction was made that claims were tradable via Fortress Investment Group years ago, contradicting the blog post's claim that they were illiquid. Overall sentiment is a mix of frustration with the slow process and surprise that repayments are still ongoing.

**Tags**: `#bitcoin`, `#mt-gox`, `#cryptocurrency`, `#bankruptcy`, `#hacker-news`

---

<a id="item-12"></a>
## [Blogger keeps 2012 Kindle Paperwhite alive in 2026, sparking HN discussion](https://issei.space/blog/kindle-paperwhite-5th-gen-2026/) ⭐️ 6.0/10

A blog post details the experience of using a first-generation Kindle Paperwhite (5th gen, released 2012) in 2026, and the accompanying Hacker News thread (84 points, 66 comments) discusses jailbreaking, KOReader, Calibre, and e-reader longevity. This highlights the durability and repairability of older e-readers, and how community-driven software like KOReader and Calibre can extend the useful life of hardware, reducing e-waste and offering an alternative to planned obsolescence. The discussion mentions using KOReader with a Filebrowser plugin for wireless book uploads, Calibre for format conversion, and the possibility of jailbreaking to remove ads; some users find the default UI adequate and see little utility in jailbreaking.

hackernews · issei · Dec 6, 16:38 · [Discussion](https://news.ycombinator.com/item?id=50785178)

**Background**: The Kindle Paperwhite (5th generation) was released in 2012 with a front-lit E Ink display. KOReader is an open-source document viewer for E Ink devices that supports many formats and offers extensive customization, while Calibre is a free, open-source e-book management suite for organizing, converting, and syncing e-books. Jailbreaking allows users to install third-party software and bypass Amazon's restrictions.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/koreader/koreader">GitHub - koreader/koreader: An ebook reader application ...</a></li>
<li><a href="https://koreader.rocks/">KOReader</a></li>
<li><a href="https://calibre-ebook.com/">calibre - E - book management</a></li>

</ul>
</details>

**Discussion**: Commenters share positive long-term experiences with old Kindles, with some recommending KOReader and its Filebrowser plugin for convenience, while others find jailbreaking unnecessary and prefer the stock UI with Calibre for book management. A few note the difficulty of finding modern replacements without unwanted features like color screens or built-in stores.

**Tags**: `#e-readers`, `#hardware longevity`, `#jailbreaking`, `#KOReader`, `#retro-computing`

---

<a id="item-13"></a>
## [Trump Waives Pollution Rules at Texas Plant Emitting Carcinogens](https://www.nytimes.com/2026/12/06/climate/port-neches-chemical-trump-waiver-tests.html) ⭐️ 6.0/10

The New York Times reported that the Trump administration granted a waiver exempting a Texas chemical plant from pollution regulations, and the facility is now releasing carcinogenic substances. The waiver is part of a broader push by the chemical industry to exempt scores of polluters from new environmental rules. This waiver could increase public exposure to harmful chemicals and sets a precedent for weakening environmental enforcement, affecting communities near industrial sites and the broader regulatory landscape. It reflects a significant rollback of environmental protections that may have long-term public health consequences. The plant is emitting carcinogens, though specific chemicals and emission levels are not detailed in the summary. The waiver process under the Clean Air Act typically involves public notice and comment, but the article suggests the administration is expediting exemptions for industry.

hackernews · vinni2 · Dec 6, 20:48 · [Discussion](https://news.ycombinator.com/item?id=50787563)

**Background**: The Clean Air Act, signed in 1970, allows the EPA to regulate air pollutants and includes provisions for waivers in certain cases. PFAS, known as 'forever chemicals,' are synthetic substances that persist in the environment and have been linked to cancer and other health issues. The Trump administration has historically sought to reduce regulatory burdens on industry, including environmental rules.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nytimes.com/2026/12/06/climate/port-neches-chemical-trump-waiver-tests.html">Trump Waived the Pollution Rules at a Texas Plant . It’s Spewing...</a></li>
<li><a href="https://health.clevelandclinic.org/what-are-forever-chemicals-pfas">Forever Chemicals ( PFAS ) and Your Health</a></li>
<li><a href="https://www.epa.gov/regulations-emissions-vehicles-and-engines/vehicle-emissions-california-waivers-and-authorizations">Vehicle Emissions California Waivers and Authorizations</a></li>

</ul>
</details>

**Discussion**: Commenters expressed frustration over government and industry prioritizing greed over public health, with one noting the bipartisan support for the Clean Air Act and EPA in 1970. Others suggested extreme accountability measures like requiring CEOs to live near the plant, and shared personal observations on PFAS regulation across countries.

**Tags**: `#environmental-policy`, `#public-health`, `#regulation`, `#PFAS`, `#current-events`

---

<a id="item-14"></a>
## [Datasette Agent: AI assistant for SQLite data analysis](https://simonwillison.net/2026/Dec/5/datasette-agent/) ⭐️ 6.0/10

Simon Willison introduced Datasette Agent, an AI assistant that helps analyze and explore data in SQLite databases within Datasette, in a video for Datasette Advent Day 5. The demo also showcased its integration with Datasette Charts, including asking the agent to annotate a chart to explain a data gap. This tool lowers the barrier to data analysis by letting users interact with SQLite data conversationally, potentially making Datasette more accessible to non-technical users. It also demonstrates how LLM-powered assistants can be integrated into existing data exploration workflows. The demo was recorded using the agent.datasette.io preview instance, which requires GitHub authentication to discourage abuse. The integration with Datasette Charts allows the agent to add annotations to charts, such as explaining gaps in visualized data.

rss · Simon Willison · Dec 5, 23:57

**Background**: Datasette is an open-source tool for exploring and publishing data, often used with SQLite databases. Datasette Charts is a plugin that automatically suggests charts based on data shape, and Datasette Advent is a series of daily video demos throughout December 2026 showcasing new features.

<details><summary>References</summary>
<ul>
<li><a href="https://simonwillison.net/2026/Dec/5/datasette-agent/">Datasette Agent - an AI assistant for analyzing data in SQLite ...</a></li>
<li><a href="https://datasette.io/advent">Datasette Advent</a></li>
<li><a href="https://simonwillison.net/2026/Dec/2/datasette-charts/">Datasette Charts: Datasette Advent Day 2 - simonwillison.net</a></li>

</ul>
</details>

**Tags**: `#datasette`, `#sqlite`, `#ai-assistant`, `#data-analysis`, `#llm-tools`

---
---
layout: default
title: "Horizon Summary: 2026-12-20 (EN)"
date: 2026-12-20
lang: en
---

> From 14 items, 10 important content pieces were selected

---

1. [OpenAI-Affiliated Preprint Claims BSD Rank Conjecture Proof](#item-1) ⭐️ 9.0/10
2. [TypeScript 7.1 Content Mapper API Enables Type-Safe Non-TS Files](#item-2) ⭐️ 8.0/10
3. [Cloudflare Blocks Users Employing Anti-Fingerprinting Techniques](#item-3) ⭐️ 8.0/10
4. [DeepSeek's 3FS: 6.3 TiB/s Distributed Filesystem for LLM Serving](#item-4) ⭐️ 7.0/10
5. [A 17-Year-Old macOS Bug in install(1) and HFS Compression](#item-5) ⭐️ 7.0/10
6. [GitHub Project Blocks Anthropic Crawler, Sparks Debate](#item-6) ⭐️ 7.0/10
7. [Hacker News 2027 Predictions: AI Jobs, Scams, Splinternet](#item-7) ⭐️ 6.0/10
8. [Open-Source List of 51 Subscription Cancellation Links and Refund Scripts](#item-8) ⭐️ 6.0/10
9. [Datasette.io and Advent Calendar Built on Datasette's Baked Data Pattern](#item-9) ⭐️ 6.0/10
10. [Maciej Cegłowski on the AI Summit's code/text divide](#item-10) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [OpenAI-Affiliated Preprint Claims BSD Rank Conjecture Proof](https://www.alphaxiv.org/abs/2612.birch-and-swinnerton-dyer-rank-conjecture) ⭐️ 9.0/10

An OpenAI-affiliated preprint, dated December 19, 2026 and hosted in an OpenAI math GitHub repository, claims to resolve the rank conjecture of Birch and Swinnerton-Dyer for elliptic curves over Q. The claim has drawn intense discussion, with the Hacker News thread reaching 368 points and 274 comments. The Birch and Swinnerton-Dyer conjecture is one of the Clay Millennium Problems, so a valid proof of even its rank form would be a landmark result in number theory. The episode also intensifies debate about the role of AI in producing and verifying advanced mathematical research. Commenters clarified that the preprint addresses only the original rank conjecture—that the rank of an elliptic curve equals the order of the zero of its L-function at s = 1—not the full BSD conjecture, which also predicts the leading Taylor coefficient. The work is a preprint and has not been formally verified or peer-reviewed.

hackernews · aghuang · Dec 20, 00:59 · [Discussion](https://news.ycombinator.com/item?id=50972208)

**Background**: An elliptic curve over Q is an equation of the form y² = x³ + ax + b whose rational points form a finitely generated abelian group; its rank is the number of independent generators of infinite order. The Birch and Swinnerton-Dyer conjecture links this rank to the behavior of the curve's L-function at s = 1, and it remains one of the most challenging open problems in number theory. The full conjecture additionally specifies the leading coefficient of the Taylor expansion of L(E, s) at s = 1.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Birch_and_Swinnerton-Dyer_conjecture">Birch and Swinnerton-Dyer conjecture - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Rank_of_an_elliptic_curve">Rank of an elliptic curve - Wikipedia</a></li>
<li><a href="https://www.alphaxiv.org/abs/2612.birch-and-swinnerton-dyer-rank-conjecture">On the Birch and Swinnerton-Dyer Conjecture for elliptic curves over Q</a></li>

</ul>
</details>

**Discussion**: Sentiment was mixed: some users urged the thread to focus on the mathematics rather than AI chatter, and one commenter usefully distinguished the rank conjecture from the full BSD conjecture. Others expressed astonishment at the pace of progress, with one noting that only Yang-Mills, Hodge, and P vs NP would remain among the Millennium Problems.

**Tags**: `#mathematics`, `#number-theory`, `#elliptic-curves`, `#AI-for-math`, `#research`

---

<a id="item-2"></a>
## [TypeScript 7.1 Content Mapper API Enables Type-Safe Non-TS Files](https://colinhacks.com/essays/typescript-content-mappers) ⭐️ 8.0/10

TypeScript 7.1 introduces the Content Mapper API, a first-party plugin system built directly into tsc that allows type-safe mapping of non-TypeScript files such as SQL, CSS Modules, Vue, and GraphQL. Content mappers generate virtual TypeScript files that the compiler analyzes, providing diagnostics and full editor features like go-to-definition, hover, and rename. This feature could significantly simplify ORMs and query builders by enabling native type-safe SQL and GraphQL inline, reducing the need for external type generation tools. It also strengthens TypeScript's ecosystem by bridging the gap to non-TS formats, potentially making TypeScript a more compelling choice for AI-era development where strict types provide a verification loop. Content mappers require installation as a companion extension and can customize language server features beyond what the core API allows. The API is designed to work with inferred projects and supports a schema for content mapper options, though it still primarily targets JavaScript with its associated baggage.

hackernews · colinmcd · Dec 20, 07:48 · [Discussion](https://news.ycombinator.com/item?id=50974454)

**Background**: TypeScript is a typed superset of JavaScript that compiles to plain JavaScript, and its type system traditionally only analyzes TypeScript and JavaScript files. ORMs (Object-Relational Mapping) libraries like Prisma and Drizzle sit between TypeScript code and databases, but their type definitions are promises about what the database accepts and returns, often requiring separate schema generation. The Content Mapper API extends TypeScript's compiler to treat other file formats as virtual TypeScript files, allowing the type checker to validate queries and templates directly.

<details><summary>References</summary>
<ul>
<li><a href="https://www.typescriptlang.org/docs/handbook/content-mappers/introduction.html">TypeScript: Documentation - Content mappers</a></li>
<li><a href="https://www.typescriptlang.org/docs/handbook/content-mappers/implementation.html">TypeScript: Documentation - Implementing content mappers</a></li>
<li><a href="https://colinhacks.com/essays/typescript-content-mappers">TypeScript's new Content Mapper API is a big deal</a></li>

</ul>
</details>

**Discussion**: Commenters compared the API to Java's Manifold tool, which offers similar type-safe SQL, GraphQL, JSON, and XML support out of the box. Some argued that with SQL mappers, many ORMs become unnecessary and ORMs themselves will be greatly simplified, while others expressed enthusiasm for TypeScript's potential as a 'winning language' in the AI era due to its strict types providing a verification loop. A more skeptical view noted that global shared typing can be an anti-pattern when contexts don't match exactly, and one commenter reflected on how AI may change the craft of programming.

**Tags**: `#TypeScript`, `#API`, `#type-safety`, `#ORM`, `#developer-tools`

---

<a id="item-3"></a>
## [Cloudflare Blocks Users Employing Anti-Fingerprinting Techniques](https://lemmy.ml/pictrs/image/62b066e7-d3b4-43c0-b8a2-b4b4f6d5fe2f.jpeg) ⭐️ 8.0/10

Cloudflare is reportedly blocking users who employ anti-fingerprinting techniques, including standard Firefox with private browsing and uBlock Origin, according to a Hacker News discussion with 553 upvotes and 291 comments. Users report being completely locked out of many websites simply for not using a Google product, while the same setup on Chromium does not trigger blocks. This raises significant concerns about Cloudflare's role as an internet gatekeeper, as its bot-detection systems may inadvertently block privacy-conscious users and alternative browsers. The incident highlights the tension between security measures and user privacy, potentially affecting millions who rely on anti-fingerprinting tools. Cloudflare's bot detection combines IP addresses, browser fingerprints, JavaScript execution, and user interaction patterns, and its Turnstile challenge can detect canvas randomization. Users note that only Tor Browser offers effective anti-fingerprinting, while manual browser hardening often makes users look like bots rather than less identifiable.

hackernews · ferfumarma · Dec 20, 11:13 · [Discussion](https://news.ycombinator.com/item?id=50975635)

**Background**: Browser fingerprinting is a tracking technique that collects attributes like canvas rendering, fonts, and user agent to identify users across sites. Anti-fingerprinting tools randomize or spoof these attributes, but Cloudflare's bot-detection layers—including TLS, HTTP/2, and canvas analysis—may flag such modifications as suspicious. Cloudflare is a major content delivery network and DDoS protection service that sits in front of a large portion of the web, so its blocking decisions have widespread impact.

<details><summary>References</summary>
<ul>
<li><a href="https://hidemyacc.com/cloudflare-bot-detection">Cloudflare bot detection : why you get verified</a></li>
<li><a href="https://screenshotneo.com/blog/how-cloudflare-detects-bots/">How Cloudflare Detects Bots : TLS, HTTP/2, Canvas, and Turnstile...</a></li>

</ul>
</details>

**Discussion**: Commenters report being blocked with standard Firefox private browsing and uBlock Origin, while Tor Browser users say they have no problems with Cloudflare but face issues with ReCaptcha. Some argue that only browser makers can implement effective anti-fingerprinting, and others discuss the need for alternative internet protocols to avoid gatekeeping.

**Tags**: `#Cloudflare`, `#privacy`, `#fingerprinting`, `#browser`, `#web-security`

---

<a id="item-4"></a>
## [DeepSeek's 3FS: 6.3 TiB/s Distributed Filesystem for LLM Serving](https://github.com/deepseek-ai/3fs) ⭐️ 7.0/10

DeepSeek's open-source 3FS (Fire-Flyer File System) is a high-performance distributed filesystem built for AI training and inference, and its production deployment reportedly stores about 100 PiB of KV cache across a 300-node cluster while sustaining an average aggregate read bandwidth of 6.3 TiB/s (peaking at 10.8 TiB/s) and an average write bandwidth of 530 GiB/s (peaking at 858 GiB/s). The numbers show that KV cache storage at frontier-LLM scale has become a petabyte-class infrastructure problem, and 3FS offers a concrete, open reference design for systems engineers building low-latency, high-throughput storage for inference. It also highlights how Chinese AI labs are open-sourcing production-grade infrastructure components alongside their models. 3FS relies on SSDs and RDMA networks to deliver low-latency, high-throughput storage, and the production figures include a 14.7 ms median read latency per request; the repository also documents a separate benchmark where aggregate read bandwidth averages 0.96 TiB/s and peaks at 4.67 TiB/s, with periodic ~3 TiB/s write bursts during checkpoint writes. The project was originally published about two years ago and its commit history has been cleared, which limits visibility into its development.

hackernews · anigbrowl · Dec 20, 18:22 · [Discussion](https://news.ycombinator.com/item?id=50979897)

**Background**: 3FS (Fire-Flyer File System) was built by DeepSeek together with the Chinese quantitative fund High-Flyer for AI training and inference workloads. In LLM serving, the KV cache stores the attention keys and values of previously processed tokens so the model does not recompute them for every new token, which makes cache management a central concern for inference performance. Distributing that cache across many machines requires a filesystem that can serve huge volumes with low latency, which is the role 3FS is designed to fill.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/deepseek-ai/3FS">GitHub - deepseek-ai/3FS: A high-performance distributed file ...</a></li>
<li><a href="https://aiwiki.ai/wiki/dsec">DeepSeek Elastic Compute (DSec) | AI Wiki</a></li>
<li><a href="https://prachub.com/interview-questions/explain-the-kv-cache-and-prefill-decode-disaggregation-in-llm-serving">Tower: Explain the KV Cache and Prefill-Decode Disaggregation in...</a></li>

</ul>
</details>

**Discussion**: Commenters noted the project was published two years ago and questioned why the commit history was cleared, while others asked how the throughput compares with the theoretical total storage bandwidth and worried about SSD wear-out. Several were struck by the scale of a 100 PiB KV cache, and one commenter argued that operating such distributed filesystems at scale is complex and expensive, often requiring a dedicated team of experts.

**Tags**: `#distributed-filesystems`, `#storage`, `#LLM-infrastructure`, `#performance`, `#systems`

---

<a id="item-5"></a>
## [A 17-Year-Old macOS Bug in install(1) and HFS Compression](https://blog.yossarian.net/2026/12/20/a-17-year-old-macos-bug) ⭐️ 7.0/10

A blog post investigates a 17-year-old macOS bug in which the install(1) utility interacts incorrectly with the filesystem's compressed flag, exposing deeper issues in how HFS compression and resource forks are handled. The analysis shows that the bug stems from the filesystem allowing the compressed flag to be cleared without decompressing the file or refusing the operation. This long-standing bug highlights design flaws in macOS filesystem handling that persist even after the transition to APFS, affecting how compressed files and resource forks are managed. It matters to developers and system administrators who rely on install(1) and filesystem compression, and it raises questions about Apple's implementation choices. Despite its name, HFS compression works on both HFS+ and APFS but appears never to have worked on the older HFS. The bug involves install(1) attempting to set the flag on an unmodified file, while the filesystem permits clearing the compressed flag without decompressing the file.

hackernews · todsacerdoti · Dec 20, 18:11 · [Discussion](https://news.ycombinator.com/item?id=50979750)

**Background**: HFS+ (Mac OS Extended) was Apple's primary filesystem from 1998 until APFS was introduced in macOS Sierra (10.12.4) and later deployed across iOS, tvOS, and watchOS. Resource forks are a classic Mac OS feature natively supported in MFS, HFS, HFS Plus, and APFS, though they are rarely used in modern macOS except for compressed files. HFS compression is a transparent compression mechanism that stores file data in resource forks, and the install(1) utility is a standard Unix command for copying files and setting attributes.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Apple_File_System">Apple File System - Wikipedia</a></li>
<li><a href="https://apple.stackexchange.com/questions/360120/apfs-how-do-i-enable-transparent-compression">macos - APFS - how do I enable transparent compression - Ask ...</a></li>
<li><a href="https://apple.stackexchange.com/questions/193893/how-do-i-transparently-compress-a-directory">hfs+ - How do I transparently compress a directory? - Ask ...</a></li>

</ul>
</details>

**Discussion**: Commenters generally found the deep-dive interesting and argued the bug lies more in the filesystem allowing the compressed flag to be cleared without decompression than in install(1) itself. Some expressed surprise that resource forks still exist in modern macOS, and others criticized Apple for leaving the resource-fork-based HFS compression method intact during the APFS transition instead of making it fully transparent.

**Tags**: `#macOS`, `#filesystem`, `#HFS`, `#APFS`, `#bug-analysis`

---

<a id="item-6"></a>
## [GitHub Project Blocks Anthropic Crawler, Sparks Debate](https://github.com/LEXUGE/robotic) ⭐️ 7.0/10

A GitHub project called 'robotic' by LEXUGE provides a way to block Anthropic's crawler traffic from websites, and it reached the front page of Hacker News with 1267 points and 537 comments. The discussion highlights a growing tension between website owners protecting their content from AI training and businesses that fear being ignored by AI systems, reflecting broader industry debates over content ownership and opt-out mechanisms. Anthropic's ClaudeBot respects robots.txt disallow rules and supports the non-standard Crawl-delay extension, and the project author also recommends the GPL-licensed AI-drop tool for blocking misbehaving crawlers.

hackernews · ashbreaker · Dec 20, 12:37 · [Discussion](https://news.ycombinator.com/item?id=50976255)

**Background**: AI companies like Anthropic use web crawlers such as ClaudeBot to collect data for training large language models. Website owners can traditionally opt out via robots.txt, but many argue this is insufficient, leading to technical countermeasures like honeypot links and fail2ban rules.

<details><summary>References</summary>
<ul>
<li><a href="https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler">Does Anthropic crawl data from the web, and how can site owners...</a></li>
<li><a href="https://robotstxtstudio.com/claudebot-robots-txt">How to Block ClaudeBot in robots . txt ( Anthropic Crawler )</a></li>
<li><a href="https://www.ranken.io/ai-crawlers/claudebot">ClaudeBot User Agent: What It Is and How to Block It</a></li>

</ul>
</details>

**Discussion**: Commenters expressed mixed views: some argued businesses cannot afford to be ignored by AI, while others shared anti-scraping techniques like honeypot links and fail2ban rules, and one author described plans to put content behind a 'I'm human' button due to frustration over content theft.

**Tags**: `#ai-scraping`, `#web-crawlers`, `#content-protection`, `#privacy`, `#hacker-news`

---

<a id="item-7"></a>
## [Hacker News 2027 Predictions: AI Jobs, Scams, Splinternet](https://news.ycombinator.com/item?id=50977627) ⭐️ 6.0/10

A recurring Ask HN thread on Hacker News invited the community to post predictions for 2027, drawing 188 points and 418 comments. Contributors focused on AI's effect on software engineering jobs, increasingly convincing scams, internet fragmentation along national borders, and the rise of open-weight models. These threads serve as a crowd-sourced barometer of what technically literate practitioners expect, and the 2027 responses point to converging concerns about labor displacement, security, and a balkanized internet. The debates are useful signal for anyone planning products, hiring, or policy in the coming year. The thread links to prior prediction posts going back to 2010, with gaps noted for 2013 and 2017. Predictions ranged from Big Tech reassigning software engineers into model-training and RLHF data work, to open-weight models reaching a "Mythos 5.1" level by the end of 2027 alongside more frequent cyberattacks, and to OpenAI's post-IPO valuation falling at least 40% below Anthropic's.

hackernews · csomar · Dec 20, 15:06

**Background**: Open-weight models are AI models whose trained parameters are publicly released so anyone can download and run them locally, in contrast to closed API-only models. The "splinternet" describes the erosion of a single interoperable global internet into separate, nationally fenced-off networks as governments restrict foreign influence. RLHF, or reinforcement learning from human feedback, is a training technique that relies on large amounts of human-labeled examples to align models.

**Discussion**: Commenters were broadly pessimistic: one described Big Tech engineers being reassigned to build training apps rather than real products, while another warned of mass scam waves convincing enough that victims won't realize they lost money. Others predicted continued internet isolation by national borders and growing pressure to tie real identity to online activity, partly to counter AI fakes.

**Tags**: `#predictions`, `#AI`, `#employment`, `#internet`, `#security`

---

<a id="item-8"></a>
## [Open-Source List of 51 Subscription Cancellation Links and Refund Scripts](https://github.com/hitxueliang/cancel-without-pain) ⭐️ 6.0/10

A developer released an MIT-licensed GitHub repository called cancel-without-pain containing 51+ direct subscription cancellation portal links, retention-escalation scripts, and refund dispute templates. The collection is designed to bypass hidden cancellation flows that typically require multiple friction screens or live bank credentials. This addresses a widespread consumer pain point where companies deliberately make cancellation difficult, and it offers a free, transparent alternative to cancellation apps that demand bank credentials or monthly fees. It also raises awareness of dark patterns and empowers users to reclaim control over their subscriptions. The repository documents specific retention escalation triggers such as Adobe's 14-day plan-switch ETF reset, Apple's reportaproblem tool, telecom 14-day scheduled disconnection scripts, Visa Reason Code 13.5 and Reg E revocation wording, and YouTube TV's $89.99/mo genre-bundle downgrade step. It is a curated markdown reference rather than a technical breakthrough, and its effectiveness depends on the accuracy of the links and scripts over time.

hackernews · JiachengMiao25 · Dec 20, 14:40 · [Discussion](https://news.ycombinator.com/item?id=50977377)

**Background**: Dark patterns are intentional UX design tricks—such as hidden cancel buttons or forced continuity—that manipulate users into staying subscribed. Subscription cancellation often involves retention scripts and multiple friction screens, while chargebacks and refund disputes are separate processes governed by card network rules like Visa Reason Code 13.5. This repository compiles practical workarounds for consumers navigating these obstacles.

<details><summary>References</summary>
<ul>
<li><a href="https://dev.to/pratap_h/i-scored-62-saas-tools-on-billing-dark-patterns-heres-what-the-complaint-data-reveals-5p5">I Scored 62 SaaS Tools on Billing Dark Patterns ... - DEV Community</a></li>
<li><a href="https://www.pageauditors.com/blog/dark-patterns-ftc-enforcement-guide">FTC Dark Pattern Fines and Penalties (2026) | PageAuditors</a></li>
<li><a href="https://www.moneysavingexpert.com/reclaim/visa-mastercard-chargeback/">Debit & credit card chargeback : protection... - MoneySavingExpert.com</a></li>

</ul>
</details>

**Discussion**: Commenters found the resource genuinely useful, with one user reporting saving $18/month after using the YouTube TV section, while another asked for a similar playbook for EU flight delay compensation. A humorous comment suggested telling retention agents to invert a binary search tree to get a cancellation, and another noted it is absurd that such a list needs to exist.

**Tags**: `#consumer-tech`, `#open-source`, `#privacy`, `#subscriptions`, `#how-to`

---

<a id="item-9"></a>
## [Datasette.io and Advent Calendar Built on Datasette's Baked Data Pattern](https://simonwillison.net/2026/Dec/19/datasette-io/) ⭐️ 6.0/10

Simon Willison published a behind-the-scenes walkthrough (Advent Day 19) explaining how datasette.io and its new Advent calendar are served from Datasette using the baked data pattern, and how video transcript pages are generated with MacWhisper and Claude Code. The post offers a concrete, real-world demonstration of the baked data pattern, showing how a site can combine static-site-generation benefits with dynamic querying, and it illustrates a practical AI-assisted workflow for turning video content into searchable transcript pages. The walkthrough references the original 2021 baked data architectural pattern essay and the simonw/datasette.io GitHub repository, and it describes using MacWhisper for local transcription and Claude Code for generating the transcript pages.

rss · Simon Willison · Dec 19, 23:56

**Background**: The baked data pattern, coined by Simon Willison with credit to Kevin Marks, means baking the data directly into the application so that everything is immutable, much like static site generation, while still allowing the site to be queried dynamically. Datasette is a tool for exploring and publishing data, and datasette.io is its own website, which is itself served by Datasette. MacWhisper is a Mac app that transcribes audio and video locally using Whisper and other AI models, and Claude Code is Anthropic's agentic coding tool that can edit files and run commands from natural-language instructions.

<details><summary>References</summary>
<ul>
<li><a href="https://simonwillison.net/2021/Jul/28/baked-data/">The Baked Data architectural pattern - Simon Willison</a></li>
<li><a href="https://code.claude.com/">Claude Code by Anthropic | AI coding agent and assistant</a></li>
<li><a href="https://github.com/anthropics/claude-code">GitHub - anthropics/claude-code: Claude Code is an agentic ...</a></li>

</ul>
</details>

**Tags**: `#datasette`, `#baked-data`, `#static-site-generation`, `#ai-assisted-development`, `#web-architecture`

---

<a id="item-10"></a>
## [Maciej Cegłowski on the AI Summit's code/text divide](https://simonwillison.net/2026/Dec/19/maciej-ceglowski/) ⭐️ 6.0/10

In his essay "Notes From Atop the AI Summit," Maciej Cegłowski observes a sharp divide at an AI summit between participants who use AI coding assistants in their work and those who have only encountered AI as text generators. He notes that arguing across this "code/text divide" is difficult without sounding condescending or like a cult member. The observation captures a real cultural split in AI discourse: practitioners who use AI coding tools report transformative productivity gains, while many humanities and social science participants see AI mainly as overhyped copyright infringement and poor student writing. This divide shapes how the industry, academia, and the public debate AI policy and adoption. Cegłowski's quote is a brief link-blog excerpt rather than a deep analysis, and it offers no data or methodology; its value lies in naming a discourse problem that practitioners on both sides recognize. The post is tagged with topics including coding-agents, ai-discourse, developer-tools, and culture.

rss · Simon Willison · Dec 19, 21:53

**Background**: AI coding assistants are software tools built around large language models (LLMs) that help with tasks such as code generation, code review, refactoring, debugging, and documentation, often integrated into IDEs and Git workflows. Tools like Claude Code and Cursor are widely used for multi-file edits and repository automation, and practitioners report substantial velocity gains, though with quality risks. People outside software development typically encounter the same underlying LLMs through chatbots and text generation, which can lead to very different impressions of the technology's value.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/AI_coding_assistant">AI coding assistant</a></li>
<li><a href="https://www.ibm.com/think/topics/ai-coding-assistant">What are AI coding assistants? - IBM</a></li>
<li><a href="https://www.producthunt.com/categories/ai-coding-agents">The best AI coding agents in 2026 - Product Hunt</a></li>

</ul>
</details>

**Tags**: `#ai`, `#coding-agents`, `#ai-discourse`, `#developer-tools`, `#culture`

---
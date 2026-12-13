---
layout: default
title: "Horizon Summary: 2026-12-13 (ZH)"
date: 2026-12-13
lang: zh
---

> From 13 items, 11 important content pieces were selected

---

1. [OpenAI 发布预印本及 Lean 形式化，声称证明 abc 猜想](#item-1) ⭐️ 10.0/10
2. [OpenAI 的扩展黎曼猜想证明通过 Lean 检查](#item-2) ⭐️ 9.0/10
3. [联发科 Wi-Fi 驱动漏洞导致 WPA2/WPA3 绕过和 SAE 密钥恢复](#item-3) ⭐️ 9.0/10
4. [Casey Handmer 利用 GPU 图像匹配在阿尔茨海默病论文中发现重复使用图像](#item-4) ⭐️ 8.0/10
5. [Home Assistant 2026.12.2 修复 orjson 关键漏洞](#item-5) ⭐️ 8.0/10
6. [TableTop-Beamer 为桌游添加氛围投影映射](#item-6) ⭐️ 7.0/10
7. [Zinc：在 FPGA 上实现的 OCaml 字节码 CPU](#item-7) ⭐️ 7.0/10
8. [希捷明年硬盘供应售罄，提价测试需求](#item-8) ⭐️ 7.0/10
9. [微软 Edge 简化 PWA 发现与安装流程](#item-9) ⭐️ 6.0/10
10. [Ask HN：最爱的冷门书籍引发多元推荐](#item-10) ⭐️ 6.0/10
11. [Datasette 通过新 AT Protocol 插件支持“用 Bluesky 登录”](#item-11) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [OpenAI 发布预印本及 Lean 形式化，声称证明 abc 猜想](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 10.0/10

OpenAI 发布了一份预印本和大型 Lean 形式化，声称证明了 abc 猜想，以及包括扩展黎曼猜想在内的相关结果。该形式化总计约 10 万行 Lean 代码，其中 abc 猜想部分约 2.7 万行，超越数部分约 7 万行，不包括 mathlib。 如果得到验证，这将解决丢番图分析中最重要的未解决问题之一，并标志着 AI 辅助定理证明的重大里程碑。据报道，该发布还在数周内提供了黎曼猜想的第二个独立证明，加剧了 AI 实验室在数学领域的竞争。 该 Lean 形式化已由 Andrew Sutherland 成功编译，但截至 2026 年 12 月尚未得到数学界的验证。预印本还指出了数论与张量欧几里得几何之间的联系，并提到 Levent Alpöge 此前宣布使用 Claude 在相关问题上取得结果。

hackernews · asdfologist · Dec 12, 18:11 · [社区讨论](https://news.ycombinator.com/item?id=50867875)

**背景**: abc 猜想由 Oesterlé和 Masser 于 20 世纪 80 年代提出，它断言对于满足 a+b=c 的互素正整数 a、b、c，它们不同素因子之积不能经常远小于 c。它被认为是数论中最重要的未解决问题之一，并蕴含许多著名结果，包括充分大指数下的费马大定理。望月新一在 2012 年声称的证明被主流学界认为不完整。Lean 是一个用于形式验证数学证明的交互式定理证明器，而扩展黎曼猜想将黎曼猜想推广到数域的 Dedekind zeta 函数。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Abc_conjecture">Abc conjecture</a></li>
<li><a href="https://en.wikipedia.org/wiki/Extended_Riemann_hypothesis">Extended Riemann hypothesis</a></li>
<li><a href="https://en.wikipedia.org/wiki/Proof_assistant">Proof assistant - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者指出，张量的欧几里得几何是许多近期突破的基础，包括 abc 猜想、Vojta 猜想、Schanuel 猜想和扩展黎曼猜想。一些人注意到三周内出现两个不同的黎曼猜想证明这一惊人巧合，另一些人则质疑 Levent Alpöge 为何预宣布结果却不发布，猜测实验室之间的竞争压力。

**标签**: `#mathematics`, `#abc-conjecture`, `#Lean`, `#formal-verification`, `#AI-for-math`

---

<a id="item-2"></a>
## [OpenAI 的扩展黎曼猜想证明通过 Lean 检查](https://math.mit.edu/~drew/erh/) ⭐️ 9.0/10

据报道，OpenAI 声称的扩展黎曼猜想证明已在 Lean 定理证明器中通过验证，相关信息发布在 MIT 的一个页面上。如果得到确认，这一结果将标志着 AI 生成数学的一个重要里程碑。 一个经过机器验证的、关于数论中长期未解问题的证明，将表明 AI 能够为前沿数学研究做出贡献，可能改变定理证明和验证的方式。这也引发了关于 AI 在数学中的作用以及形式化验证可靠性的问题。 据报道，该证明包含五个“sorry”占位符，这些占位符通常用于在 Lean 中承认未证明的步骤，引发了对验证完整性的担忧。社区成员还指出，该证明尚未在多个独立的 Lean 内核中进行检查。

hackernews · pelican0 · Dec 12, 22:48 · [社区讨论](https://news.ycombinator.com/item?id=50870672)

**背景**: 扩展黎曼猜想（ERH）是黎曼猜想在数域戴德金 zeta 函数上的推广，证明它将对数论产生深远影响。Lean 是一个开源的证明助手和函数式编程语言，用于形式化验证数学证明，确保每一步都从公理出发。AI 系统最近开始生成可由此类工具检查的证明，但这些证明的有效性和意义仍存在争议。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Extended_Riemann_hypothesis">Extended Riemann hypothesis</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lean_theorem_prover">Lean theorem prover</a></li>
<li><a href="https://phys.org/news/2026-12-ai-generated-math-proof.html">How computers can check an AI-generated math proof</a></li>

</ul>
</details>

**社区讨论**: 评论者既兴奋又怀疑：一些人将 AI 生成的证明比作“氛围编程”，认为它们可能会随着时间的推移变得更加精炼，而另一些人则质疑那些可能无法提供人类洞察力的证明的价值。有人对使用“sorry”占位符表示担忧，并指出需要在多个内核中进行验证才能达到接近确定的程度。

**标签**: `#AI`, `#mathematics`, `#Lean`, `#theorem-proving`, `#OpenAI`

---

<a id="item-3"></a>
## [联发科 Wi-Fi 驱动漏洞导致 WPA2/WPA3 绕过和 SAE 密钥恢复](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 9.0/10

安全研究人员披露了联发科专有 mt_wifi 接入点驱动中的多个漏洞，包括 WPA2/WPA3 认证绕过（CVE-2025-20674）、通过弱 32 位 LFSR 被动恢复 WPA3 会话密钥，以及预认证拒绝服务。这些漏洞影响大量使用联发科芯片的路由器和接入点，且在所检查的固件镜像中部分漏洞仍未修复。 联发科是消费级路由器和接入点 Wi-Fi 系统芯片最广泛使用的供应商之一，因此这些预认证远程漏洞可能使大量网络面临认证绕过和密钥恢复攻击的风险。部分固件缺乏完整补丁意味着许多设备可能在现实中仍然易受攻击。 WPA2 绕过漏洞编号为 CVE-2025-20674，据称联发科 7.6.7.3 源码中的修复在所有检查的 7.6.x 固件镜像中均不存在。SAE 密钥恢复利用仅从 jiffies 播种一次的 32 位 LFSR，可被动恢复 WPA3 会话密钥，而预认证 DoS 无需有效凭证即可使接入点崩溃或泛洪。

hackernews · throwaway887228 · Dec 12, 17:42 · [社区讨论](https://news.ycombinator.com/item?id=50867581)

**背景**: WPA2 和 WPA3 是 Wi-Fi 安全协议；WPA3 使用 SAE（对等实体同时认证）来抵御离线字典攻击。mt_wifi 驱动是联发科的闭源接入点驱动，用于许多路由器并受 OpenWrt 青睐。预认证漏洞可在设备完成登录或关联过程之前被利用，使其无需凭证即可远程触达。

**社区讨论**: 评论者强调了联发科在路由器和 OpenWrt 设备中无处不在所带来的严重性，并指出博通 Wi-Fi 协议栈存在类似漏洞，允许未认证远程代码执行，但因博通认为不必要而没有 CVE 编号。其他人分享了现实暴露的轶事，例如一台 GL.iNet 路由器的 SSH 暴露且防火墙默认 ACCEPT，并指向作者的详细文章。

**标签**: `#security`, `#wifi`, `#mediatek`, `#vulnerability`, `#networking`

---

<a id="item-4"></a>
## [Casey Handmer 利用 GPU 图像匹配在阿尔茨海默病论文中发现重复使用图像](https://science.caseyhandmer.com/alzheimers/) ⭐️ 8.0/10

Casey Handmer 发表了一项分析，利用基于 GPU 的图像匹配技术检测阿尔茨海默病研究论文中重复使用的图像，将同一研究者的每个图像区域与其他所有区域进行匹配，并允许裁剪、缩放、旋转、镜像、重新着色和对比度反转。 这项工作展示了一种可扩展的自动化图像取证方法，可应用于整个科学文献，可能揭露广泛的图像操纵行为并加强各领域的研究诚信。 该方法利用 GPU 加速对图像区域进行穷举式两两比较，并考虑裁剪和旋转等常见变换；然而，被撤稿的论文往往丢失图片文件，许多 NIH 作者手稿也从未包含这些文件，这限制了此类分析的范围。

hackernews · momentmaker · Dec 12, 21:44 · [社区讨论](https://news.ycombinator.com/item?id=50870018)

**背景**: 科学论文中的图像操纵（如复制或篡改图片）是一种已知的研究不端行为，手动检测十分困难。GPU 加速的图像匹配和基于 AI 的工具正被用于自动化检测大量文献中的此类异常。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://science.caseyhandmer.com/alzheimers/">I found dozens of re-used images in Alzheimer ' s papers</a></li>
<li><a href="https://www.the-scientist.com/detecting-research-misconduct-in-the-age-of-artificial-intelligence-72300">Detecting Research Misconduct in the Age of Artificial ...</a></li>
<li><a href="https://www.frontiersin.org/journals/artificial-intelligence/articles/10.3389/frai.2025.1644098/full">Frontiers | AI for scientific integrity: detecting ethical ...</a></li>

</ul>
</details>

**社区讨论**: 评论者大多赞扬这项工作，一位阿尔茨海默病研究者纠正了少数造假论文导致淀粉样蛋白假说误入歧途的误解，其他人则预测 AI 将系统性地揭露低诚信研究，并讨论将该方法扩展到所有图像而不论作者；也有人批评文章由 AI 生成的写作风格。

**标签**: `#research-integrity`, `#image-forensics`, `#alzheimers`, `#gpu-computing`, `#scientific-misconduct`

---

<a id="item-5"></a>
## [Home Assistant 2026.12.2 修复 orjson 关键漏洞](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/) ⭐️ 8.0/10

Home Assistant 于 2026 年 12 月 11 日发布 2026.12.2 版本，作为关键安全补丁，修复平台所使用的 orjson Python 库中的漏洞。此前，Trail of Bits 于 12 月 10 日披露了 orjson 中未修补的缺陷，可导致任意代码执行和 JSON 缓存投毒。 由于 Home Assistant 广泛用于家庭自动化且经常处理不受信任的数据，这些漏洞可能让攻击者在受影响设备上执行代码或伪造管理员令牌。该补丁凸显了流行 Python 库对下游开源平台构成的供应链风险。 Trail of Bits 和 OpenAI 独立发现了 orjson 的缺陷并演示了代码执行；由于上游没有补丁，Trail of Bits 提供了一个名为 meteorjson 的分支，支持至 2027 年 5 月 31 日。Home Assistant 用户应尽快升级到 2026.12.2 或更高版本。

hackernews · coryalthoff · Dec 12, 17:04 · [社区讨论](https://news.ycombinator.com/item?id=50867211)

**背景**: orjson 是一个快速、正确的 Python JSON 库，支持 dataclasses、datetimes 和 numpy，Home Assistant 用它来序列化和解析 JSON 数据。JSON（JavaScript 对象表示法）是应用程序之间交换信息的常用数据格式，解析器中的缺陷在处理不受信任的输入时可能被利用。Home Assistant 是一个开源家庭自动化平台，集成了许多设备和服务，使其依赖项成为广泛攻击面的一部分。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/">Unpatched critical vulnerabilities in orjson - The Trail of ...</a></li>
<li><a href="https://www.home-assistant.io/blog/2026/12/02/release-202612/">2026 . 12 : Under cover 🪟 - Home Assistant</a></li>
<li><a href="https://cybersecuritynews.com/python-json-library-orjson-flaws/">Critical Python JSON Library orjson Flaws Let Hackers Execute ...</a></li>

</ul>
</details>

**社区讨论**: 评论者称赞 Home Assistant 的升级过程简单可靠，有人指出它会自动备份并链接到发布说明。其他人提到了关于 orjson 漏洞和远程访问安全的相关讨论，还有一位用户质疑在 AI 时代像 Home Assistant 这样的单体平台是否仍有意义，认为自定义模块可能更容易组装。

**标签**: `#security`, `#home-assistant`, `#orjson`, `#vulnerability`, `#open-source`

---

<a id="item-6"></a>
## [TableTop-Beamer 为桌游添加氛围投影映射](https://github.com/McFredward/TableTop-Beamer) ⭐️ 7.0/10

TableTop-Beamer 是一个开源项目，利用投影仪和摄像头将动态视觉效果叠加到实体桌游上，实现氛围投影映射。该项目在 GitHub 上发布并在 Hacker News 上引发讨论，获得 326 分和 62 条评论。 该项目展示了一种实用且低成本的空间增强现实方法，用于桌面游戏，可能增强沉浸感并帮助学习复杂游戏。它还引发了关于技术在桌游中的角色以及游戏主持人负担的讨论。 该系统结合投影仪和摄像头来解读游戏状态并投射相应的视觉效果，类似于 Dynamicland/Realtalk 等设置。社区成员指出，现代投影仪更亮且更便宜，使得此类 DIY 项目更加可行。

hackernews · coconutrandom · Dec 12, 17:02 · [社区讨论](https://news.ycombinator.com/item?id=50867196)

**背景**: 投影映射是一种将不规则形状物体变为视频投影显示表面的技术，常用于艺术和广告领域。在桌游场景中，它可以将数字信息叠加到实体组件上，增强游戏体验。类似概念包括空间增强现实和桌面显示。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Projection_mapping">Projection mapping</a></li>
<li><a href="https://www.researchgate.net/publication/317049986_A_Projector-Camera_System_for_Augmented_Card_Playing_and_a_Case_Study_with_the_Pelmanism_Game">(PDF) A Projector - Camera System for Augmented Card Playing and...</a></li>

</ul>
</details>

**社区讨论**: 评论者将该项目的与 Dynamicland/Realtalk 和 Tilt Five 进行比较，指出其在游戏方面的潜力。一些人担心此类技术会增加游戏主持人的准备工作负担，而另一些人则认为它有助于新玩家学习复杂游戏。

**标签**: `#projection-mapping`, `#board-games`, `#computer-vision`, `#DIY-hardware`, `#interactive-media`

---

<a id="item-7"></a>
## [Zinc：在 FPGA 上实现的 OCaml 字节码 CPU](https://www.tunbury.org/2026/12/02/zinc-fpga/) ⭐️ 7.0/10

一个名为 Zinc 的项目在 Nexys A7 FPGA 开发板上直接实现了指令集为 OCaml 字节码的 CPU，相关博客文章于 2026 年 12 月发布。该名称源自 Xavier Leroy 于 1990 年提出的 ZINC 抽象机，该抽象机至今仍是 ocamlrun 字节码解释器的基础。 这项工作将语言运行时支持下沉到硬件层面，为构建以硬件为根的软件引导信任链提供了可能路径。它对关注缩减可信计算基的编译器和系统研究者，以及探索非常规执行目标的 OCaml 社区都具有意义。 该设计面向 Nexys A7 FPGA 开发板，并以 OCaml 字节码作为原生指令集，这意味着由 ocamlc 编译的程序原则上可以直接在硬件上运行。该项目属于小众的系统实验而非生产平台，可用摘要中未涉及时钟频率、资源占用以及支持的字节码子集等细节。

hackernews · UncleOxidant · Dec 12, 21:13 · [社区讨论](https://news.ycombinator.com/item?id=50869674)

**背景**: OCaml 是一种通用的高级多范式编程语言，由 Xavier Leroy 等人于 1996 年创建。其字节码编译器面向一个基于栈的虚拟机，该虚拟机源自 Leroy 于 1990 年为 Caml Light 提出的 ZINC 抽象机，至今仍由 ocamlrun 实现。FPGA 即现场可编程门阵列，是一种可在制造后使用 VHDL 或 Verilog 等硬件描述语言配置其逻辑的芯片。直接在 FPGA 逻辑中实现字节码机，意味着将语言运行时变成硬件组件，而非运行在传统 CPU 上的软件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tunbury.org/2026/12/02/zinc-fpga/">ZINC: an OCaml bytecode CPU on a Nexys A7 | Tunbury.ORG</a></li>
<li><a href="https://en.wikipedia.org/wiki/OCaml">OCaml - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Field-programmable_gate_array">Field - programmable gate array - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者将该项目与更广泛的引导和信任根理念联系起来：有人描述了使用最小化 Haskell 或 OCaml/ZINC 作为 GCC 引导，并设想将这一过程从硬件层面开始。另一位评论者分享了约十年前在 FPGA 上为 Prolog 实现沃伦抽象机的类似项目，还有人指出这一想法与 .NET IL 执行以及 JavaStation 的相似之处。

**标签**: `#FPGA`, `#OCaml`, `#bytecode`, `#hardware`, `#compilers`

---

<a id="item-8"></a>
## [希捷明年硬盘供应售罄，提价测试需求](https://www.tomshardware.com/pc-components/hdds/seagate-has-sold-out-all-of-next-years-hdd-supply-keeps-raising-prices-to-test-demand-and-still-hasnt-hit-a-price-ceiling-margins-surge-from-20-percent-to-60-percent-amid-14-quarter-shortage) ⭐️ 7.0/10

希捷已售罄明年全部硬盘供应，并继续提价以测试需求，在持续 14 个季度的短缺期间，毛利率从 20%飙升至 60%。 这标志着存储市场供需严重失衡，导致消费者和企业面临更高价格，并可能影响数据中心扩张和 PC 升级计划。 尽管连续提价，希捷仍未触及价格上限，HAMR 技术预计本季度将占数据中心艾字节出货量的约 50%，50TB 第三代产品认证目标在 2025 年底。

hackernews · haunter · Dec 13, 01:05 · [社区讨论](https://news.ycombinator.com/item?id=50871734)

**背景**: 2025 年开始的全球内存供应短缺由 AI 需求和供应限制驱动，影响了 DRAM 和 NAND 闪存，现在蔓延到硬盘。HAMR（热辅助磁记录）是一种下一代技术，通过在写入时加热磁盘来提高存储密度。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/2025–present_global_memory_supply_shortage">2025–present global memory supply shortage - Wikipedia</a></li>
<li><a href="https://www.tomshardware.com/pc-components/hdds/seagate-has-sold-out-all-of-next-years-hdd-supply-keeps-raising-prices-to-test-demand-and-still-hasnt-hit-a-price-ceiling-margins-surge-from-20-percent-to-60-percent-amid-14-quarter-shortage">Seagate has sold out all of next year's HDD supply, keeps ...</a></li>
<li><a href="https://gazewire.com/technology-innovation/semiconductors/seagate-sells-out-2025-hdd-output-as-margins-triple-on-persistent-shortage">Seagate Sells Out 2025 HDD Supply, Margins Hit 60% — GazeWire</a></li>

</ul>
</details>

**社区讨论**: 评论者对高价表示不满，一些人质疑短缺是由经销商囤货还是真实的企业需求驱动。其他人分享了购买翻新企业级硬盘等策略，还有一些人感叹硬盘市场缺乏竞争。

**标签**: `#hardware`, `#storage`, `#supply-chain`, `#pricing`, `#market-dynamics`

---

<a id="item-9"></a>
## [微软 Edge 简化 PWA 发现与安装流程](https://blogs.windows.com/msedgedev/2026/12/10/making-the-web-a-better-place-to-discover-and-install-apps/) ⭐️ 6.0/10

微软 Edge 宣布改进渐进式 Web 应用（PWA）的发现与安装流程，使用户能更轻松地找到并安装 PWA。博客文章强调，浏览器将提供更简化的方式直接发现和安装 PWA。 这一更新有望通过降低安装门槛来提升 PWA 的采用率，使依赖 Web 应用的用户和开发者受益。这也表明微软持续投入 PWA 生态，将其作为 Web 与原生体验之间的桥梁。 该公告是 Edge 改善 Web 应用可发现性整体努力的一部分，但文中链接的演示应用（yap.town）实际上并未实现新功能，其 HTML 中包含一段被注释掉的 HTML <install> 元素源试用代码，该试用已于 2026 年 10 月到期。WebKit 已对拟议的 <install> 元素表示反对，表明跨浏览器支持可能有限。

hackernews · sandromaglione · Dec 13, 00:21 · [社区讨论](https://news.ycombinator.com/item?id=50871407)

**背景**: 渐进式 Web 应用（PWA）是一种可安装在设备上并作为独立应用运行的 Web 应用，具备离线能力和更接近原生应用的体验。微软 Edge 一直是 PWA 的坚定支持者，将其与 Windows 集成并为开发者提供工具。拟议的 HTML <install> 元素允许网站直接触发安装提示，但 WebKit（Safari）等浏览器厂商对用户体验和潜在滥用表示担忧。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Progressive_web_app">Progressive web app - Wikipedia</a></li>
<li><a href="https://learn.microsoft.com/en-us/microsoft-edge/progressive-web-apps/">Overview of Progressive Web Apps (PWAs) - Microsoft Edge ...</a></li>

</ul>
</details>

**社区讨论**: Hacker News 评论者质疑演示的真实性，指出链接的应用并未实现该功能，可能已将其移除。一些人对 PWA 改进感到兴奋，但担心让网站控制安装可能助长诈骗，另一些人则强调了 Web 应用在 GrapheneOS 等平台上的隐私优势。

**标签**: `#PWA`, `#Microsoft Edge`, `#web platform`, `#browser technology`, `#app installation`

---

<a id="item-10"></a>
## [Ask HN：最爱的冷门书籍引发多元推荐](https://news.ycombinator.com/item?id=50865757) ⭐️ 6.0/10

一个题为“你最喜欢的冷门书籍是什么？”的 Ask HN 帖子获得了 352 分和 414 条评论，用户们分享了各个领域中冷门但引人入胜的书籍，并常常附上个人轶事，讲述这些书如何塑造了他们的思维或职业生涯。 这场讨论凸显了跨学科和非主流阅读对黑客和技术人员的价值，提供了一份精心整理的书籍清单，这些书能带来超越典型技术文献的新视角和深刻见解。 帖子中的推荐包括哈罗德·麦吉的《食物与厨艺》将科学应用于烹饪艺术，温贝托·马图拉纳和弗朗西斯科·瓦雷拉的《知识之树》探讨生物认知，克里斯托弗·亚历山大的《建筑模式语言》涉及设计与建筑，以及牛津手册系列提供学术概述。

hackernews · Rocka24 · Dec 12, 14:19

**背景**: Ask HN 是 Hacker News 的一个固定栏目，社区成员在此提出开放式问题，常常引发丰富的讨论。冷门书籍是指那些公众相对陌生但因其独特见解而备受专家珍视的书籍。这类帖子之所以受欢迎，是因为它们汇集了多元的、经社区验证的推荐，超越了畅销书榜单。

**社区讨论**: 评论者分享了个人故事：一位厨师描述了《食物与厨艺》如何帮助他理解蛋白质变性并改进蛋奶酥；另一位将《知识之树》归功于开启了长达 15 年的相关研究探索；还有人赞扬《建筑模式语言》以人为本的设计原则以及牛津手册系列易于理解的学术摘要。

**标签**: `#books`, `#hacker-news`, `#recommendations`, `#learning`, `#community-discussion`

---

<a id="item-11"></a>
## [Datasette 通过新 AT Protocol 插件支持“用 Bluesky 登录”](https://simonwillison.net/2026/Dec/12/sign-in-with-bluesky/) ⭐️ 6.0/10

Simon Willison 于 2026 年 12 月 12 日发布了 datasette-auth-atproto 0.1，这是一个新的 Datasette 插件，支持使用 Bluesky 或任何其他 AT Protocol 身份登录。该插件是 Advent 第 12 天视频的主题，视频还介绍了 Datasette 的权限系统。 该插件简化了身份验证，无需在第三方服务中配置 OAuth 提供方，从而更容易为 Datasette 实例添加去中心化身份。它反映了在社交网络之外使用 AT Protocol 实现可移植、自主主权身份的增长趋势。 与 datasette-auth-github 不同，该插件无需任何设置——安装后即可使用。用户输入其 Bluesky 句柄（如 alice.bsky.social）或 DID，然后被重定向到其账户自己的授权服务器以批准登录，支持任何 AT Protocol PDS，包括自托管的 PDS。

rss · Simon Willison · Dec 12, 23:54

**背景**: Datasette 是由 Simon Willison 构建的开源数据探索和发布工具。AT Protocol 是一个开放、去中心化的社交网络协议，是 Bluesky 的基础，它使用与服务器无关的身份来实现可移植性。Datasette 的权限系统控制对数据和操作的访问，而此类插件与其集成以提供身份验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/AT_Protocol">AT Protocol</a></li>
<li><a href="https://docs.datasette.io/en/stable/authentication.html">Authentication and permissions - Datasette documentation</a></li>
<li><a href="https://github.com/datasette/datasette-auth-atproto">GitHub - datasette/datasette-auth-atproto: Sign into ...</a></li>

</ul>
</details>

**标签**: `#datasette`, `#authentication`, `#bluesky`, `#at-protocol`, `#permissions`

---
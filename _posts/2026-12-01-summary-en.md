---
layout: default
title: "Horizon Summary: 2026-12-01 (EN)"
date: 2026-12-01
lang: en
---

> From 28 items, 7 important content pieces were selected

---

**Technology News**
1. [Anthropic formally verifies quasi-polynomial quantum lattice algorithms](#item-tech-news-1) ⭐️ 8.0/10
2. [USB2Shell: Linux Kernel SCSI Use-After-Free Allows Root via Malicious USB Device](#item-tech-news-2) ⭐️ 8.0/10
3. [Cloudflare Opens Clairic System One Document Extraction Models Under Apache License](#item-tech-news-3) ⭐️ 8.0/10
4. [Anthropic CEO Advocates Slower Frontier AI Development in Follow-Up Post](#item-tech-news-4) ⭐️ 8.0/10
5. [LLMs Undermine Paper Writing as Competence Signal](#item-tech-news-5) ⭐️ 8.0/10
6. [Nscale Signs $3B Compute Deals with Tencent, ByteDance for Nvidia GB300](#item-tech-news-6) ⭐️ 8.0/10

**Technology Blog**
1. [You have to be disagreeable to use AI well](#item-tech-blog-1) ⭐️ 6.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Anthropic formally verifies quasi-polynomial quantum lattice algorithms](https://github.com/anthropics/formal-math/blob/main/lattices/papers/01-quasi-polynomial-quantum-algorithms.pdf) ⭐️ 8.0/10

Anthropic has published a 283-page formally verified proof in Lean 4 of quasi-polynomial quantum algorithms for integral and module lattices. The algorithms are described as &quot;galactic&quot; — asymptotic bounds that are not practical for current ML-KEM and ML-DSA parameter sets. The work represents a theoretical advance in quantum algorithms for lattice problems, a core area of post-quantum cryptography, with the formal verification adding mathematical rigor.

hackernews · Skrillor · Nov 30, 23:00 · [Discussion](https://news.ycombinator.com/item?id=50707904)

**「Background」** Lattice-based cryptography underpins the NIST-standardized ML-KEM and ML-DSA schemes. Prior quantum algorithms for lattice problems such as the Shortest Vector Problem \(SVP\) ran in exponential time; quasi-polynomial algorithms would represent an asymptotic speedup. Formal verification in Lean 4 ensures each proof step is mechanically checked, reducing the risk of subtle errors in long mathematical arguments.

**「Impact」** The result does not threaten deployed post-quantum cryptography because the algorithms are not practical at current parameter sizes. However, it narrows the theoretical gap between classical and quantum complexity for lattice problems and may guide future parameter selection or algorithmic improvements. The formalized proof artifacts are available for researchers to inspect, extend, or adapt.

**「Community discussion」** Commenters noted the striking contrast with 2015-era RNNs that could barely produce valid LaTeX, while current models output a 283-page novel proof. Some expressed a preference for Anthropic to focus on AI research rather than cryptography. Related Hacker News threads include an initial assessment by CIRG and a prior leak of the paper title, together attracting nearly 1,000 comments.

**Tags**: `#quantum-algorithms`, `#lattice-cryptography`, `#post-quantum-cryptography`, `#formal-verification`, `#theoretical-computer-science`

---

<a id="item-tech-news-2"></a>
### [USB2Shell: Linux Kernel SCSI Use-After-Free Allows Root via Malicious USB Device](https://usb2shell.com/) ⭐️ 8.0/10

A physical USB exploit dubbed USB2Shell leverages a use-after-free vulnerability \(CVE-2024-53104\) in the Linux kernel SCSI mid-layer to achieve unauthenticated root access when a crafted USB device is plugged in. The flaw occurs during processing of malicious INQUIRY responses and works even on locked systems or before any user logs in. The vulnerability was patched in kernel 7.2.8 released September 2024 and backported to stable branches, but unpatched or delayed-update fleets remain exposed.

hackernews · matanyall · Nov 30, 21:26 · [Discussion](https://news.ycombinator.com/item?id=50706614)

**「Background」** The Linux kernel SCSI subsystem handles communication with SCSI and USB mass storage devices. A use-after-free in the mid-layer&\#x27;s INQUIRY command processing allows a malicious USB device to corrupt kernel memory and escalate privileges. This class of physical-access attack bypasses traditional authentication because the kernel processes USB device descriptors before user login. The fix was included in the 7.2.8 stable release and subsequently backported.

**「Impact」** Systems running kernels prior to 7.2.8 \(or without the backported patch\) are vulnerable to immediate root compromise by anyone with brief physical access to a USB port. Administrators should verify their kernel version and apply updates; distributions with regular update cycles likely already include the fix. Architectural mitigations such as QubesOS USB VM isolation can limit blast radius by confining USB handling to disposable, unprivileged VMs.

**「Community Discussion」** Commenters note the exploit is more severe than typical &\#x27;rubber ducky&\#x27; HID attacks because it targets a kernel driver bug rather than emulating input devices. Some observe that maintained distributions updating every few months are already patched. Others highlight QubesOS&\#x27;s USB VM isolation as an effective architectural defense, while a separate concern is raised about filesystem parsing vulnerabilities when mounting untrusted USB storage.

**Tags**: `#linux-kernel`, `#usb-security`, `#privilege-escalation`, `#cve-2024-53104`, `#physical-access`

---

<a id="item-tech-news-3"></a>
### [Cloudflare Opens Clairic System One Document Extraction Models Under Apache License](https://blog.cloudflare.com/open-clairic/) ⭐️ 8.0/10

Cloudflare has released its Clairic System One document extraction models as open-weight under the Apache 2.0 license, providing layout detection, table extraction, and text recognition capabilities for document AI workflows. The models are available in three sizes—Flash, Base, and Full—with the Flash variant designed for real-time use and the Full model targeting maximum accuracy. Cloudflare also offers a hosted API with per-page pricing that community members note is 2x to 5x higher than competitor Scaledown. The release enables local deployment and customization for document processing pipelines.

hackernews · reddmachine · Dec 1, 03:08 · [Discussion](https://news.ycombinator.com/item?id=50710269)

**「Background」** Document extraction pipelines typically combine layout analysis, table structure recognition, and text recognition \(OCR\) to convert PDFs and images into structured data. Prior to this release, Cloudflare offered a preview of Clairic through its Workers AI platform, and developers often assembled custom pipelines using tools like PaddleOCR for layout detection, Docling&\#x27;s Heron model, and specialized table extraction models. The Apache 2.0 license permits commercial use, modification, and distribution without requiring derivative works to be open-sourced.

**「Impact」** Developers can now self-host Clairic models for document extraction without per-page API costs, enabling offline processing and data privacy for sensitive documents. However, the models currently output structured JSON rather than arbitrary object lists, which limits extraction of variable-length line items such as receipt entries. Teams evaluating Clairic against alternatives like Scaledown should benchmark accuracy on their specific document types given reported parity in basic tests but significant pricing differences for hosted use.

**「Community Discussion」** Hacker News commenters welcomed the Apache license but questioned the hosted API pricing, noting it is more than double Scaledown&\#x27;s rates. Several practitioners shared custom local OCR pipelines combining PaddleOCR layout detection, Docling Heron, and specialized table models, suggesting Clairic may not yet replace tuned multi-model workflows. One user reported the original preview was meaningfully worse than Scaledown but that the current release is comparable in basic tests, while another requested smaller Qwen-based variants for easier local deployment.

**Tags**: `#document-extraction`, `#OCR`, `#open-weight-models`, `#Cloudflare`, `#AI/ML`

---

<a id="item-tech-news-4"></a>
### [Anthropic CEO Advocates Slower Frontier AI Development in Follow-Up Post](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) ⭐️ 8.0/10

Anthropic CEO Dario Amodei published &quot;We Must Pace the Frontier, Part 2&quot; on November 30, 2026, arguing for deliberately slower development of frontier AI models. CNN reported that Anthropic is pausing a model release as part of this stance. The post follows Amodei&\#x27;s earlier writing on AI safety governance and has drawn over 1,000 comments on Hacker News debating the feasibility and competitive dynamics of voluntary pacing.

hackernews · denysvitali · Nov 30, 13:35 · [Discussion](https://news.ycombinator.com/item?id=50699609)

**「Background」** Amodei&\#x27;s original &quot;We Must Pace the Frontier&quot; post established his position that leading AI labs should coordinate to slow capability advances until safety measures catch up. Anthropic, founded by former OpenAI researchers, has positioned itself as a safety-focused frontier lab alongside OpenAI and Google DeepMind. The current post arrives amid intensifying competition among U.S. and Chinese labs to release increasingly capable models.

**「Impact」** If Anthropic follows through on a model pause, it would mark a rare instance of a frontier lab voluntarily delaying a release for safety reasons, potentially pressuring peers to adopt similar restraints or exposing competitive disadvantages if others do not reciprocate.

**「Community Discussion」** Hacker News commenters expressed skepticism about both the existential risk framing and the practicality of voluntary pauses, with some arguing that competitive pressures make unilateral slowing unsustainable and others questioning why international scientific cooperation models cannot apply to AI development.

**Tags**: `#AI safety`, `#AI policy`, `#Anthropic`, `#frontier models`, `#AI governance`

---

<a id="item-tech-news-5"></a>
### [LLMs Undermine Paper Writing as Competence Signal](https://lemire.me/blog/2026/11/30/writing-a-paper-is-no-longer-a-signal/) ⭐️ 8.0/10

Daniel Lemire&\#x27;s November 30, 2026 blog post argues that well-written academic papers no longer reliably signal author competence because large language models can generate fluent but substantively hollow submissions. Conference reviewers report a surge in grammatically perfect yet incomprehensible papers, while industry observers note a parallel decline in the signaling value of design documents. The Hacker News discussion attracted 254 points and 217 comments, reflecting broad concern across academia and tech.

hackernews · zdw · Nov 30, 21:27 · [Discussion](https://news.ycombinator.com/item?id=50706635)

**「Background」** The signaling function of academic writing has long been a proxy for research rigor, but the widespread availability of LLMs capable of producing polished text has decoupled surface quality from substantive contribution.

**「Impact」** Reviewers and hiring managers are shifting evaluation toward deeper scrutiny—such as demanding reproducibility artifacts, code, or oral defense—because polished prose no longer distinguishes genuine contribution.

**「Community Discussion」** Commenters confirm the trend: a veteran reviewer reports that typos have vanished but many submissions are now incomprehensible, while an industry engineer notes design documents similarly generated without understanding. Some argue the threshold has simply shifted, but others warn that writing&\#x27;s role in learning is being lost.

**Tags**: `#academic-publishing`, `#LLMs`, `#peer-review`, `#AI-impact`, `#research-evaluation`

---

<a id="item-tech-news-6"></a>
### [Nscale Signs $3B Compute Deals with Tencent, ByteDance for Nvidia GB300](https://www.ft.com/content/29cbb76b-4482-4515-913b-3f0fb090f20f) ⭐️ 8.0/10

UK compute rental provider Nscale has signed undisclosed leases with Tencent and ByteDance for Nvidia GB300 GPU capacity valued at approximately $3 billion, according to the Financial Times. Tencent will receive 6,000 GB300 GPUs at its Indonesia site, covering half of the initial 24 MW capacity, with delivery slated for early 2027. ByteDance is the customer for Nscale&\#x27;s sites in Iceland and Norway. The deals are now under US export license review following new rules effective November 19 that require licenses for renting advanced chip compute to Chinese customers.

telegram · zaihuapd · Dec 1, 09:18

**「Background」** The US government tightened export controls on advanced AI chips to China in November 2024, extending licensing requirements to cloud-based compute rentals that provide Chinese entities access to controlled hardware. Nscale operates data centers in multiple countries, including Indonesia, Iceland, and Norway, offering GPU capacity to global customers. The GB300 is Nvidia&\#x27;s latest Blackwell-architecture GPU, succeeding the GB200, and is subject to these export restrictions.

**「Impact」** The US license review introduces significant uncertainty for both Nscale and its Chinese customers, as approval is not guaranteed and could delay or prevent the deployment of the contracted GB300 capacity. Tencent and ByteDance may need to secure alternative compute sources or adjust their AI infrastructure timelines if licenses are denied or delayed.

**Tags**: `#AI infrastructure`, `#compute rental`, `#Nvidia GB300`, `#US export controls`, `#Chinese tech`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [You have to be disagreeable to use AI well](https://seangoedecke.com/you-have-to-be-disagreeable-to-use-AI-well/) ⭐️ 6.0/10

rss · Sean Goedecke · Dec 1, 00:00

**「Background」** The author argues that large language models, despite their vast knowledge and authoritative tone, cannot be trusted to guide work without constant human oversight, likening them to the palantir from The Lord of the Rings—a powerful seeing-stone that misleads those who lack the will to resist its influence.

**「Solution」** Drawing on an anecdote about philosopher Graham Priest&\#x27;s willingness to interrupt seminars when confused, Goedecke contends that effective LLM use demands a similar &quot;unreasonable confidence&quot;: the ability to reject suggestions that look smart but don&\#x27;t align with one&\#x27;s own judgment, even when the model floods the user with plausible alternatives. He describes a workflow of aggressive delegation paired with ruthless filtering—accepting at most half of an agent&\#x27;s coding suggestions and perhaps only one in twenty writing edits—because blind trust leads to bloated, unmergeable code or writing that loses its original thrust. The user must retain final authority, since only they bear accountability for the result.

**「Takeaway」** The core skill of working with LLMs is not prompt engineering but the discipline to say &quot;go figure this out&quot; and then refuse most of what comes back, treating the model as a force multiplier only under tight, ego-driven supervision.

**Tags**: `#LLM workflows`, `#human-AI collaboration`, `#critical thinking`, `#software engineering`, `#writing with AI`

---
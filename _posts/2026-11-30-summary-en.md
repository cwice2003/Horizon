---
layout: default
title: "Horizon Summary: 2026-11-30 (EN)"
date: 2026-11-30
lang: en
---

> From 21 items, 3 important content pieces were selected

---

**Technology News**
1. [Nearly 2 Billion Credentials Exposed in Public Database](#item-tech-news-1) ⭐️ 8.0/10
2. [TrojanMaxxing: One-Shot VLM Backdoors via Weight-Space Programming](#item-tech-news-2) ⭐️ 8.0/10
3. [UT Dallas Demonstrates Encrypted DNA Storage in Living Human Cells](#item-tech-news-3) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Nearly 2 Billion Credentials Exposed in Public Database](https://www.expressvpn.com/research/2billion-credentials-exposed) ⭐️ 8.0/10

ExpressVPN research discovered nearly 2 billion credentials in a publicly accessible database, with independent coverage from Wired and UpGuard confirming the exposure. The dataset&\#x27;s composition remains unclear—whether it represents a new breach or a compilation of previous leaks—and it has not yet been confirmed as indexed in Have I Been Pwned \(HIBP\). The finding was published on November 29, 2026, and has drawn significant attention from security practitioners due to credential-stuffing risks.

hackernews · basilgohar · Nov 29, 17:26 · [Discussion](https://news.ycombinator.com/item?id=50690043)

**「Background」** Credential-stuffing attacks rely on large collections of username-password pairs, often aggregated from multiple breaches, to automate login attempts across services. Publicly accessible databases—typically misconfigured cloud storage or database instances—are a recurring vector for such mass exposures. Prior large-scale compilations, such as the &quot;Collection \#1&quot; dataset, have similarly blurred the line between new breaches and re-aggregated data.

**「Impact」** Organizations and individuals should assume any reused credentials in the dataset are compromised and rotate passwords, enable multi-factor authentication, and monitor for credential-stuffing activity. Security teams should verify whether their user credentials appear in the exposure once the dataset is indexed or made searchable.

**「Community Discussion」** Hacker News commenters questioned whether the dataset will be added to Have I Been Pwned and debated whether it constitutes a new breach or a re-aggregation of prior leaks. One user shared a Wired article referencing a separate 3-billion-credential leak and an UpGuard report on another exposed database, suggesting multiple large exposures are being discussed concurrently.

**Tags**: `#security`, `#data-breach`, `#credentials`, `#privacy`, `#incident-response`

---

<a id="item-tech-news-2"></a>
### [TrojanMaxxing: One-Shot VLM Backdoors via Weight-Space Programming](https://arxiv.org/abs/2611.27425) ⭐️ 8.0/10

An arXiv preprint introduces TrojanMaxxing, a one-shot weight-space programming technique that injects backdoors into Vision-Language Models by directly manipulating model weights rather than using traditional data poisoning. The method demonstrates that an attacker with access to model weights can embed targeted misbehavior triggered by specific inputs, raising concerns for AI model supply chain security. The paper was posted on arXiv on 2026-11-29 and has attracted significant discussion on Hacker News with 203 points and 69 comments.

hackernews · hvp1621 · Nov 29, 17:12 · [Discussion](https://news.ycombinator.com/item?id=50689903)

**「Background」** Traditional backdoor attacks on machine learning models rely on data poisoning during training, where malicious samples are inserted into the training set. Weight-space programming instead modifies the parameters of an already-trained model directly, bypassing the need for retraining or data access. Vision-Language Models combine visual and textual processing and are increasingly deployed in production systems, making their supply chain integrity a growing security concern.

**「Impact」** Organizations deploying VLMs must treat model weights as untrusted artifacts unless provenance can be cryptographically verified, since weight-space backdoors can be injected post-training without leaving traces in training data. This reinforces the need for model signing, reproducible builds, and runtime monitoring for anomalous behavior triggered by specific inputs.

**「Community Discussion」** Commenters debated the practical threat model: jameshart argued the attack assumes deployment contexts where VLM outputs are trusted without verification, which is already unsafe practice. meindnoch compared models to untrusted binaries, advocating identical caution. SCHiM raised nation-state scenarios where actors release compromised open models to infiltrate downstream users. tripdout and chrismarlow9 questioned the technical novelty, noting weight manipulation effects are expected in overparameterized models.

**Tags**: `#AI security`, `#VLM`, `#backdoor attack`, `#weight-space programming`, `#model supply chain`

---

<a id="item-tech-news-3"></a>
### [UT Dallas Demonstrates Encrypted DNA Storage in Living Human Cells](https://news.utdallas.edu/science-technology/data-storage-in-living-cells-2026/) ⭐️ 8.0/10

Researchers at the University of Texas at Dallas have demonstrated a technique called DNA CODEC that encodes digital data into DNA sequences embedded in the genomes of living human kidney cells. In experiments published in Nature Communications, 272 characters of a song were written into cells that underwent 10 divisions over approximately one month, with accurate retrieval after each division. Retrieval requires a separate masking sequence as a cryptographic key; without it, the data has over 10^179 possible reconstructions. The team estimates that a cell population smaller than a raindrop could store hundreds of megabytes, with multi-locus writing potentially reaching gigabytes.

telegram · zaihuapd · Nov 30, 02:05

**「Background」** DNA data storage has been explored for years as a high-density, durable medium, but most prior work used in vitro DNA synthesis and sequencing. This study advances the field by integrating storage directly into living cells, leveraging cellular replication to propagate the data and adding a built-in encryption layer through sequence obfuscation.

**「Impact」** The work establishes a practical path toward traceable genetic archives for engineered cells, enabling long-term lineage tracking and secure metadata embedding in therapeutic or research cell lines. Developers of cell-based therapies could use this to embed version control or safety information directly in the cell genome.

**Tags**: `#DNA data storage`, `#synthetic biology`, `#molecular cryptography`, `#in vivo computing`, `#biotechnology`

---
# 🚀 LLMs in Cyber Threat Intelligence (CTI)

> A curated collection of Large Language Model (LLM) resources focused on **generating, analyzing, and operationalizing Cyber Threat Intelligence**.

Welcome to the **Cyber Threat Intelligence (CTI)** section of Awesome GenAI CyberHub! This space is dedicated to exploring how LLMs are being utilized to process vast amounts of threat data, identify patterns, generate actionable intelligence, and attribute attacks. Here, you'll find links to relevant articles, research papers, tools, datasets, and proof-of-concepts.

---

## ✅ Curated Resources


### 📜 Research Papers

* [CTINexus: Automatic Cyber Threat Intelligence Knowledge Graph Construction Using Large Language Models](https://arxiv.org/html/2410.21060) **[Paper]** 

* [IntellBot: Retrieval Augmented LLM Chatbot for Cyber Threat Knowledge Delivery](https://arxiv.org/pdf/2411.05442v1) **[Paper]** 

* [Evaluation of LLM-based chatbots for OSINT-based Cyber Threat Awareness](https://www.sciencedirect.com/science/article/pii/S0957417424023765) **[Paper]** 

* [Towards an AI-Enhanced Cyber Threat Intelligence Processing Pipeline ](https://arxiv.org/pdf/2403.03265) **[Paper]**

* [The Use of Large Language Models (LLM) for Cyber Threat Intelligence (CTI) in Cybercrime Forums](https://arxiv.org/abs/2408.03354) **[Paper]** 

* [LLM-Assisted Proactive Threat Intelligence for Automated Reasoning](https://arxiv.org/abs/2504.00428) **[Paper]** 

* 📄 [CyberThreat-Eval: Can Large Language Models Automate Real-World Threat Research? (arXiv:2603.09452)](https://arxiv.org/abs/2603.09452) **[Paper]** 

* 📄 [Minerva: Reinforcement Learning with Verifiable Rewards for Cyber Threat Intelligence LLMs (arXiv:2602.00513)](https://arxiv.org/abs/2602.00513) **[Paper/Dataset]** - Exploits the fact that CTI standards define canonical identifiers and schemas, making model output deterministically verifiable — and therefore trainable with RLVR instead of supervised fine-tuning.

* 📄 [Synthetic APTs: the Collapse of TTP-Based Attribution (arXiv:2606.07158)](https://arxiv.org/abs/2606.07158) **[Paper]** - Runs agents configured as APT28, APT29, APT41, APT44, and Lazarus against AI defenders on live cyber ranges, and questions whether adversaries still leave a recognizable operational fingerprint once emulation is AI-driven.

* 📄 [Fully Automated End-to-End Adversary Emulation from MITRE ATT&CK Based CTI Using LLMs (arXiv:2607.14566)](https://arxiv.org/abs/2607.14566) **[Paper]** - Unifies playbook generation, execution, and failure recovery in one workflow: generates Caldera playbooks from CTI reports, runs them, and revises failed abilities through failure-type-aware recovery.

* 📄 [A Structured Cyber Threat Intelligence Dataset Using STIX 2.1 Entities and MITRE ATT&CK Mappings (arXiv:2607.23312)](https://arxiv.org/abs/2607.23312) **[Paper/Dataset]** - 150 CTI reports (2015–2026) annotated into 4,777 STIX entities and 1,273 attack patterns across 269 unique ATT&CK techniques, with open-source LLMs evaluated as automated judges.

* 📄 [LODESTONE: Linking System Events to Threat Intelligence for Evidence-Grounded Cyber Attack Investigation (arXiv:2611.29932)](https://arxiv.org/abs/2611.29932) **[Paper/Framework]** - A fine-tuned 4B LLM aligns provenance-graph events with CTI attack steps to write evidence-grounded attack reports; 91% attack identification vs 32% from provenance alone.

* 📄 [ARBITRA: Robust Document-Level ATT&CK Extraction via Multi-Expert Argumentation (arXiv:2610.39433)](https://arxiv.org/abs/2610.39433) **[Paper/Framework]** - Role-specialised LLM experts propose ATT&CK techniques from whole CTI reports and an argumentation framework checks each against the text; loses about half as much precision as frontier models on poisoned or conflicting reports.

* 📄 [MEvince: Knowledge-Constrained LLM Reasoning for Technique Identification from Malware Reports (arXiv:2611.07486)](https://arxiv.org/abs/2611.07486) **[Paper/Framework]** - Maps malware reports to ATT&CK techniques only where the text gives enough evidence, by tying LLM-extracted behaviours to technique definitions; 17% higher exact-ID F1 than the best of 11 baselines on 610 reports.


### 📚 Articles & Blog Posts

* [Modern LLM Approaches to Cyber Threat Intelligence Report Analysis (Medium)](https://medium.com/@juniper.cto.aiml.2021/modern-llm-approaches-to-cyber-threat-intelligence-report-analysis-65c93a2d11d1) **[Article]**

* [Enhancing Threat Intelligence with LLMs and AI (Medium)](https://medium.com/@bravekjh/enhancing-threat-intelligence-with-llms-and-ai-d6e055d539dc) **[Article]** 

* [Distillation, experimentation, and integration of AI adversarial use (Google Threat Intelligence Blog)](https://cloud.google.com/blog/topics/threat-intelligence/distillation-experimentation-integration-ai-adversarial-use) **[Blog]** - Guidance on integrating insights from adversarial AI into defender workflows and CTI production.

* [Google China APT31 Gemini story (The Register)](https://www.theregister.com/2026/02/12/google_china_apt31_gemini/) **[News]** - News coverage of APT31’s alleged use of Gemini; context for AI-enabled adversary tradecraft.

* [CrowdStrike Global Threat Report](https://www.crowdstrike.com/en-us/global-threat-report/) **[Report]** - Annual threat landscape trends and notable adversaries, including observations on attacker use of AI.

* [Google Cybersecurity Forecast 2026](https://services.google.com/fh/files/misc/cybersecurity-forecast-2026-en.pdf) **[Report]** - Forecast of key cybersecurity developments for 2026 with emphasis on AI-driven defense and offense.

* [Threat Actor Usage of AI Tools (Google Cloud Blog)](https://cloud.google.com/blog/topics/threat-intelligence/threat-actor-usage-of-ai-tools?linkId=60744249) **[Blog]** - Analysis of how threat actors are evolving their use of AI from productivity to novel malware and dynamic behavior changes.

* [From Narrative to Knowledge Graph: LLM-Driven Information Extraction in CTI (SentinelOne Labs)](https://www.sentinelone.com/labs/from-narrative-to-knowledge-graph-llm-driven-information-extraction-in-cyber-threat-intelligence/) **[Blog]** - Details the use of LLMs to automate the extraction of structured knowledge from unstructured threat reports.

* [Year in Review: AI-based threats (Cisco Talos)](https://blog.talosintelligence.com/year-in-review-ai-based-threats/) **[Blog]** - Recap of notable AI-enabled threat trends and defender takeaways.

* [California Western Law Review article (Scholarly Commons, article 1780)](https://scholarlycommons.law.cwsl.edu/cgi/viewcontent.cgi?article=1780&context=cwlr) **[Paper]** - Legal analysis touching on GenAI’s adversarial misuse and security implications.

* [Blue Helix: agentic OSINT researcher (Infoblox)](https://blogs.infoblox.com/security/blue-helix-agentic-osint-researcher/) **[Blog]** - Example of agentic OSINT workflows for security research and threat intelligence.

* [HYAS EyeSpy Proof of Concept](https://www.hyas.com/hubfs/HYAS_EyeSpy_Proof_of_Concept.pdf) **[Report]** - OSINT-centric perspective on identity exposure and attacker enablement.

* [Mandiant founder warns AI could change cyberattack dynamics (Axios, 13 May 2025)](https://www.axios.com/2025/05/13/mandiant-founder-artificial-intellience-cyberattack) **[News]**

* [Researchers at SAFE and MIT Sloan: AI powers up to 80% of modern ransomware attacks (SAFE Security)](https://safe.security/resources/blog/researchers-at-safe-and-mit-sloan-find-ai-powers-as-much-as-80-of-modern-ransomware-attacks/) **[Blog]**

* [SAFE CAMS / MIT working paper (7 Apr 2025)](https://cams.mit.edu/wp-content/uploads/Safe-CAMS-MIT-Article-Final-4-7-2025-Working-Paper.pdf?utm_medium=website&utm_source=direct&utm_campaign=safe-security) **[Paper]**

* [The Closed Quorum: Inside the first reported autonomous AI C2 implant (Cisco Talos, Sep 2026)](https://blog.talosintelligence.com/the-closed-quorum-inside-the-first-reported-autonomous-ai-c2-implant) **[Blog/Research]** - CAIRN's first published finding: a Go implant for Windows that replaces the C2 server with a panel of four commercial LLMs (DeepSeek, Qwen, Mistral, Gemini), each returning a schema-constrained JSON decision — inject, persist, steal, or move — resolved by plurality vote, with results relayed to a Discord webhook. A concrete datapoint on how fast malware moved from optional LLM features to autonomous orchestration.

### 🛠️ Tools & Frameworks

* [TTP-LLM](https://github.com/RezzFayyazi/TTP-LLM) **[Tool/GitHub]** - LLM-assisted extraction/mapping of adversary TTPs from unstructured text.

* [mitreattack-python](https://github.com/mitre-attack/mitreattack-python) **[Tool/GitHub]** - Python utilities for working with MITRE ATT&CK data (STIX, techniques, relationships).

* [cti-bench](https://github.com/xashru/cti-bench) **[Benchmark/GitHub]** - Benchmarking LLMs on CTI-style tasks.

### 🎥 Videos

* 🎥 [Effectively Navigating the Evolving AI Landscape in Threat Intelligence (YouTube)](https://www.youtube.com/watch?v=RepuHwg-JCA) **[Video]**

* 🎥 [Beyond the Basics: The Role of LLM in Modern Threat Intelligence (SANS Digital Forensics and Incident Response on YouTube)](http://www.youtube.com/watch?v=9PpfYaAxFq4) **[Video]** 

* 🎥 [HYAS EyeSpy proof-of-concept demo video](https://www.hyas.com/eyespy-proof-of-concept-demo-video) **[Video]**

### 🧑‍🏫 Presentations & Slides

* 🧑‍🏫 [Thomas Roccia & Roberto Rodriguez - Beyond the Basics: The Role of LLM in Modern Threat Intelligence](../../assets/docs/Thomas%20Roccia%20%26%20Roberto%20Rodriguez%20-%20Beyond%20the%20Basics.pdf) **[Slides]**

---

## Navigate Back

* [Back to Awesome GenAI CyberHub Main Page](../../README.md)

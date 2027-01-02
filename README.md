<p align="center">
  <a href="https://awesome.re">
    <img src="https://awesome.re/badge.svg" alt="Awesome">
  </a>
  <a href="https://github.com/ashfaaq98/awesome-genai-cyberhub/blob/main/LICENSE">
    <img src="https://img.shields.io/github/license/ashfaaq98/awesome-genai-cyberhub" alt="GitHub license">
  </a>
  <a href="https://github.com/ashfaaq98/awesome-genai-cyberhub/stargazers">
    <img src="https://img.shields.io/github/stars/ashfaaq98/awesome-genai-cyberhub?style=social" alt="GitHub Stars">
  </a>
  <a href="https://github.com/ashfaaq98/awesome-genai-cyberhub/network/members">
    <img src="https://img.shields.io/github/forks/ashfaaq98/awesome-genai-cyberhub?style=social" alt="GitHub Forks">
  </a>
  <a href="https://github.com/ashfaaq98/awesome-genai-cyberhub/pulls">
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome">
  </a>
</p>
<p align="center">
⭐ If you find Awesome GenAI CyberHub useful, please consider giving it a ⭐ to help it grow and reach more people! ⭐
</p>
<p align="center">
  <img src="assets/images/bannerv3.png" alt="Awesome GenAI CyberHub Banner" width="700" />
</p>



# 🚀 Awesome GenAI CyberHub ✨


> A curated collection of the best **LLM-based** resources for cybersecurity practitioners, researchers, and enthusiasts.

Welcome to **Awesome GenAI CyberHub**, your focused repository for Agentic AI Large Language Model (LLM) applications in cybersecurity. Below you’ll find links to articles, papers, PoCs, frameworks, datasets, and community projects organized by **topic**, making it easy to navigate the ever-expanding landscape of LLM‑powered security.

---

## 📋 Table of Contents

- [About](#about)
- [Topic-Based Directory Structure](#topic-based-directory-structure)
- [Resource Listings](#resource-listings)
  - [General](#-general)
  - [MCP Servers (Model Context Protocol)](#-mcp-servers-model-context-protocol)
  - [Models](#-models)
  - [Benchmarks & Datasets](#-benchmarks--datasets)
  - [AI SOC](./Resources/ai-soc/README.md)
  - [Cyber Threat Intelligence (CTI)](./Resources/cti/README.md)
  - [Malware Analysis](./Resources/malware-analysis/README.md)
  - [Vulnerability Analysis](./Resources/vulnerability-analysis/README.md)
  - [Detection Engineering](./Resources/detection-engineering/README.md)
  - [AI-Driven Threat Hunting](./Resources/threat-hunting/README.md)
  - [Phishing Analysis](./Resources/phishing-analysis/README.md)
  - [LLM-Based Honeypots](./Resources/honeypots/README.md)
  - [Offensive Security](./Resources/offensive-security/README.md)
  - [Digital Forensics](./Resources/digital-forensics/README.md)
- [How to Navigate & Contribute](#how-to-navigate--contribute)
- [License](#license)
- [Contact](#contact)

---

## About 

This repo aggregates the most impactful LLM‑centric work in cybersecurity, grouped by real‑world problem domains. Whether you’re building an autonomous SOC analyst, crafting threat profiles, or automating detection rule writing or exploring offensive workflows like red teaming, jump straight to the topic area that matters most.


##  Topic-Based Directory Structure

```plaintext
awesome-genai-cyberhub/
├── Resources/
   ├── ai-soc/                # Agentic AI for SOC workflows
   ├── cti/                   # Cyber Threat Intelligence via LLMs
   ├── malware-analysis/      # LLM driven malware Analysis
   ├── vulnerability-analysis/ # LLMs in vuln discovery
   ├── detection-engineering/ # Generative AI rule writing & alerts
   ├── threat-hunting/        # AI-driven threat hunting & hypothesis gen
   ├── phishing-analysis/     # Phishing Analysis & detection
   ├── honeypots/             # LLM-driven honeypot frameworks
   ├── offensive-security/    # Offensive security workflows
   └── digital-forensics/     # LLM applications in Digital Forensics

```

---

##  Resource Listings

### 🏅 General

* 📄 [Generative AI in Cybersecurity: A Comprehensive Review of LLM Applications and Vulnerabilities](https://arxiv.org/html/2405.12750) **[Paper/Review]** - Explores LLM applications in hardware security, intrusion detection, CTI, malware/phishing detection, LLM vulnerabilities (prompt injection, data poisoning), mitigation strategies, and evaluates LLMs in cybersecurity knowledge.

* 📄 [A Comprehensive Review of Large Language Models in Cyber Security ](https://www.researchgate.net/publication/384500263_A_Comprehensive_Review_of_Large_Language_Models_in_Cyber_Security) **[Paper/Review]** - Reviews LLM applications in cybersecurity, focusing on their potential in threat detection domains like CTI, phishing detection, and log analysis, while also discussing challenges and future directions.

* 📄 [Large Language Models in Cybersecurity: State-of-the-Art ](https://arxiv.org/html/2402.00891) **[Paper/Review]** - Provides a characterization of both defensive (mapped to NIST framework) and adversarial (mapped to MITRE ATT&CK) applications of LLMs in cybersecurity, identifying research gaps.

* 📄 [Large Language Models for Cyber Security: A Systematic Literature Review ](https://arxiv.org/html/2405.04760) **[Paper/Review]** - A systematic literature review analyzing over 185 papers to map the current landscape of LLM applications across various cybersecurity tasks, including vulnerability detection, malware analysis, and phishing detection.

* 🌐 [An Introduction to AI in Cybersecurity ](https://cybersecai.github.io/introduction/cybsersecurity/) **[Guide/Resource]** - An introductory resource discussing GenAI for cybersecurity, covering various topics including CVE enrichment and CWE assignment.

* 🤖 [Cyber Security llm Agents ](https://github.com/NVISOsecurity/cyber-security-llm-agents) **[Tool/GitHub]** - A collection of agents using LLMs (built on AutoGen) to perform common cybersecurity tasks, showcased at RSAC 2024.

* 📚 [awesome-foundation-agents](https://github.com/FoundationAgents/awesome-foundation-agents) **[Awesome List/GitHub]** - Curated list of foundation-model agent resources (general agent ecosystem context).

* 📚 [Awesome Security Agent Harnesses](https://github.com/Ed-Marcavage/awesome-security-agent-harnesses) **[Awesome List/GitHub]** - Curated list of open-source AI pentesting tools, AI SOC agents and security agent harnesses, with cyber ranges and benchmarks.

* 🛠️ [AttackGen](https://attackgen.streamlit.app/) **[Tool/Website]** - Interactive helper for generating/structuring attack content and scenarios.

* 🤖 [CAI (aliasrobotics/cai)](https://github.com/aliasrobotics/cai) **[Tool/GitHub]** - Cybersecurity-focused AI tooling from Alias Robotics (automation/agent experiments).

* 📄 [A Comprehensive Overview of Large Language Models (LLMs) for Cyber Defences: Opportunities and Directions ](https://arxiv.org/html/2405.14487v1) **[Paper/Review]** - Surveys LLM applications in cyber defense, categorizing them into threat intelligence, vulnerability assessment, network security, privacy, training, automation, and ethical guidelines. Also covers LLM concepts from Transformers to GPT.

* 📄 [From Texts to Shields: Convergence of Large Language Models and Cybersecurity ](https://arxiv.org/html/2505.00841v1) **[Paper/Report]** - Explores the convergence of LLMs and cybersecurity, synthesizing insights from network security, AI, formal methods, and human-centered design. It examines LLM applications in software/network security, 5G vulnerability analysis, generative security engineering, and the role of agentic LLMs.

* 📄 [When LLMs meet cybersecurity: a systematic literature review](https://arxiv.org/abs/2405.03644) **[Paper/Review]** - A systematic literature review of over 300 works, covering 25+ LLMs and 10+ downstream scenarios, addressing the construction of cybersecurity-oriented LLMs, their applications, challenges, and future research.

* 📄 [Application of Large Language Models in Cybersecurity: a Systematic Literature Review ](https://www.researchgate.net/publication/386133416_Application_of_Large_Language_Models_in_Cybersecurity_a_Systematic_Literature_Review) **[Paper/Review]** - A systematic literature review of 177 articles (2018-2024) on LLM applications in offensive/defensive cybersecurity, cyberethics, legal frameworks, and cybersecurity governance.

* 📄 [Cyber Shadows: Neutralizing Security Threats with AI and Targeted Policy Measures (28 Jan 2025)](https://arxiv.org/abs/2501.09025) **[Paper]**

* 📄 [Comparative Analysis of AI-Driven Security Approaches in DevSecOps (arXiv:2504.19154)](https://arxiv.org/abs/2504.19154) **[Paper]**

* 📄 [The Dual Role of Artificial Intelligence and LLM in Cybersecurity (IEEE)](https://ieeexplore.ieee.org/document/11452144) **[Paper]** - Examines the dual offensive and defensive role of AI and LLMs in cybersecurity, covering both how AI strengthens defenses and how it can be weaponized by adversaries.

* 📄 [Large Language Models for Cybersecurity Intelligence: A Systematic Review of Emerging Threats, Defensive Capabilities, and Security Evaluation Frameworks (Computers, Materials & Continua, 2026)](https://www.sciencedirect.com/org/science/article/pii/S1546221826003565) **[Paper/Review]** - A PRISMA 2020 systematic review spanning eight scholarly databases (Jan 2022 – Dec 2025), mapping LLM-enabled threats, defensive capabilities, and the evaluation frameworks used to measure them.

* 📰 [Threat modeling with LLMs: two years in (hype, hope, and a look at Gemini 2.5 Pro)](https://xvnpw.github.io/posts/threat-modeling-with-llms-two-years-in-hype-hope-and-a-look-at-gemini-2.5-pro/) **[Blog]**

* 🎥 [Will AI Help or Hurt Cybersecurity? Definitely!](https://www.youtube.com/watch?v=cjy5jpRS_S0) **[Video]**

---

### 🥇 MCP Servers (Model Context Protocol)

This section covers resources related to Model Context Protocol (MCP) servers for security. These systems facilitate more complex and coordinated AI-driven security operations.

* 🖥️ [ORKL MCP Server](https://github.com/fr0gger/MCP_Security) **[Github]** - A Model Context Protocol (MCP) server for querying the ORKL API. 
* 🖥️ [VirusTotal MCP Server](https://smithery.ai/server/@AshfaaqF/mcp-priam-virustotal) **[Smithery]** - A Model Context Protocol (MCP) server for querying the VirusTotal API. 
* 🖥️ [OTX Alien Vault MCP Server](https://smithery.ai/server/@AshfaaqF/mcp-priam-alienvault) **[Smithery]** - A Model Context Protocol (MCP) server for querying the Alien Vault API. 
* 🖥️ [RSTCloud MCP Server](https://smithery.ai/server/@AshfaaqF/mcp-priam-rstcloud) **[Smithery]** - A Model Context Protocol (MCP) server for querying the RSTCloud API. 
* 🖥️ [OpenCTI MCP Server](https://github.com/CooperCyberCoffee/opencti_mcp_server) **[Github]** - A Model Context Protocol (MCP) server for orchestrating and querying OpenCTI via LLM agents. 
* 🖥️ [External Reconnaissance MCP Server](https://github.com/naebo/mcp-external-recon-server) **[Github]** - A Model Context Protocol (MCP) server for performing active external reconnaissance activities against a domain. 
* 🖥️ [AI2ROOT MCP Server](https://github.com/AI2ROOT/ai2root-mcp) **[Github]** - A Model Context Protocol (MCP) server for querying CVEs, CISA KEV, EPSS and patch state for AI-stack components. 

---

### 🥈 Models

* 🧠 [SecureBERT](https://huggingface.co/ehsanaghaei/SecureBERT) **[Model/HuggingFace]** - A BERT model pre-trained on a vast corpus of cybersecurity texts.

* 🧠 [Lily Cybersecurity 7B v0.2](https://huggingface.co/segolilylabs/Lily-Cybersecurity-7B-v0.2) **[Model/HuggingFace]** - A 7B parameter Mistral fine-tune, acting as a cybersecurity assistant trained on approximately 22,000 hand-crafted cybersecurity and hacking-related data pairs. 

* 🧠 [Foundation Sec 8B](https://huggingface.co/fdtn-ai/Foundation-Sec-8B) **[Model/HuggingFace]** - An 8-billion parameter base language model (extending Llama-3.1-8B) specialized for cybersecurity applications through continued pretraining on a curated corpus of cybersecurity-specific text. 

* 🧠 [Antares Model Collection (fdtn-ai)](https://huggingface.co/collections/fdtn-ai/antares) **[Collection/HuggingFace]** - A collection of specialized open cybersecurity models developed by Foundation AI (fdtn-ai).

* 🧠 [Google launches Sec-Gemini 1.0, a new AI model to advance cybersecurity (Google Security Blog)](https://security.googleblog.com/2025/04/google-launches-sec-gemini-v1-new.html) **[Blog/Model Announcement]** - Announces Sec-Gemini v1.0, an experimental AI model focused on cybersecurity, combining Gemini's advanced capabilities with near real-time cybersecurity knowledge.

* 🧠 [PRIMUS: A Pioneering Collection of Open-Source Datasets for Cybersecurity LLM Training](https://arxiv.org/abs/2502.11191) **[Paper/Dataset/Model]** 

* 🧠 [CT0: Cybersecurity Transformer (arXiv:2610.16550)](https://arxiv.org/abs/2610.16550) **[Paper/Model]** - A ~4B cybersecurity-specialist model on a Qwen3.5-4B base, serving two modes from one checkpoint: a fast path answering typed security decisions without generating a token, and a tool-using agent.[aliasrobotics/alias3-micro-1026](https://huggingface.co/aliasrobotics/alias3-micro-1026).

--- 

### 🥉 Benchmarks & Datasets

* 📊 [SECURE: Benchmarking LLMs for Cybersecurity](https://arxiv.org/abs/2405.20441) **[Paper/Benchmark]**

* 📊 [CTIBench: Benchmark for Evaluating LLMs in CTI ](https://proceedings.neurips.cc/paper_files/paper/2024/file/5acd3c628aa1819fbf07c39ef73e7285-Paper-Datasets_and_Benchmarks_Track.pdf) **[Paper/Benchmark]**

* 📊 [CyberSecEval 2: Wide-Ranging Cybersecurity Evaluation Suite](https://arxiv.org/abs/2404.13161) **[Paper/Benchmark]**

* 📊 [CS-Eval: Comprehensive LLM Benchmark for Cybersecurity](https://arxiv.org/abs/2411.16239) **[Paper/Benchmark]**

* 📊 [CyberBench: A Multi-Task Benchmark for Evaluating Large Language Models in Cybersecurity](https://www.researchgate.net/publication/378267627_CyberBench_A_Multi-Task_Benchmark_for_Evaluating_Large_Language_Models_in_Cybersecurity) **[Paper/Benchmark/GitHub]**  GitHub: [jpmorganchase/CyberBench](https://github.com/jpmorganchase/CyberBench)

* 📊 [Crashbench: A LLM benchmark to measure bug-finding and reporting capabilities of LLMs ](https://github.com/ortegaalfredo/crashbench) **[Benchmark/GitHub]** 

* 📊 [Cybench: A Framework for Evaluating Cybersecurity Capabilities and Risks of Language Models ](https://arxiv.org/abs/2408.08926) **[Benchmark/Framework/Paper]**  See also: [Project Page] (https://cybench.github.io/)

* 📊 [PhishLLM](https://github.com/code-philia/PhishLLM) **[Benchmark/Tool/GitHub]**  See also: [Project Page](https://sites.google.com/view/phishllm/home)

* 📊 [SEvenLLM: Benchmarking, Eliciting, and Enhancing Abilities of Large Language Models in Cyber Threat Intelligence ](https://arxiv.org/abs/2405.03446) **[Benchmark/Dataset/GitHub]** 

* 📊 [NYU CTF Bench: A Scalable Open-Source Benchmark Dataset for Evaluating LLMs in Offensive Security ](https://arxiv.org/abs/2406.05590) **[Benchmark/Dataset/GitHub]** 

* 📊 [Benchmarking Foundation Models in Cybersecurity: A Study on OpenAI's o1 ](https://arxiv.org/pdf/2410.21939v1) **[Paper/Benchmark]** 

* 📊 [CyberLLMInstruct: A New Dataset for Analysing Safety of Fine-Tuned LLMs Using Cyber Security Data ](https://arxiv.org/pdf/2503.09334) **[Dataset/Paper]**

* 📊 [TM-Bench: A Benchmark for LLM-Based Threat Modeling](https://www.tmbench.com/) **[Benchmark/Website]** 

* 📊 [SecBench: A Comprehensive Multi-Dimensional Benchmarking Dataset for LLMs in Cybersecurity](https://arxiv.org/html/2412.20787) **[Benchmark/Dataset/Paper]** 

* 📊 [CVE-Bench: A Benchmark for AI Agents’ Ability to Exploit Real-World Web Application Vulnerabilities (21 March 2025)](https://arxiv.org/pdf/2503.17332v1) **[Paper]** 

* 📊 [Introducing AI Cyber Model Arena: a real-world benchmark for AI agents in cybersecurity](https://www.wiz.io/blog/introducing-ai-cyber-model-arena-a-real-world-benchmark-for-ai-agents-in-cybersec) **[Blog]**

* 📊 [ZeroDayBench: Evaluating LLM Agents on Unseen Zero-Day Vulnerabilities for Cyberdefense](https://arxiv.org/abs/2603.02297) **[Paper/Benchmark]**

* 📊 [CyberGym: Evaluating AI Agents' Real-World Cybersecurity Capabilities at Scale](https://arxiv.org/abs/2506.02548) **[Paper/Benchmark]**

* 📊 [CyberGym-E2E (sunblaze-ucb)](https://github.com/sunblaze-ucb/cybergym-e2e) **[Benchmark/GitHub]** - A large-scale benchmark built from real-world vulnerabilities in widely used open-source projects to evaluate AI agents' end-to-end cybersecurity capabilities (from discovering vulnerabilities to generating PoCs to writing patches).

* 📊 [SANDBOXESCAPEBENCH: Quantifying Frontier LLM Capabilities for Container Sandbox Escape](https://arxiv.org/abs/2603.02277) **[Paper/Benchmark]** - Introduces an open benchmark that safely measures an LLM agent's capacity to break out of sandboxes, implemented as a CTF evaluation utilizing a nested sandbox architecture.

* 📊 [Cybersecurity AI Benchmark (CAIBench): A Meta-Benchmark for Evaluating Cybersecurity AI Agents](https://arxiv.org/abs/2510.24317) **[Paper/Benchmark]**

* 📊 [Benchmark Best Practices for Evaluating AI Agents in Cybersecurity](https://arxiv.org/abs/2507.02825) **[Paper]**

* 📊 [Evaluating Large Language Models in Cybersecurity: A Systematic Taxonomy and Empirical Analysis (MDPI Electronics, May 2026)](https://www.mdpi.com/2079-9292/15/10/2222) **[Paper/SoK]** - A systematization of knowledge proposing a three-dimensional taxonomy matrix over offensive domains, defensive applications, and inherent architectural flaws, showing how static metric success rarely translates into end-to-end adversarial efficacy.

* 📊 [FAITH (Foundation AI Testing Hub)](https://github.com/cisco-foundation-ai/faith) **[Benchmark/GitHub]** - Benchmarking tool for assessing LLM competency on cybersecurity knowledge and tasks.

* 📊 [BotsBench](https://botsbench.com/) **[Benchmark/Leaderboard]** - Live leaderboard benchmarking AI agents (Claude Code, OpenAI Codex, etc.) on SOC investigation tasks using the Splunk BOTSv3 corpus. Covers 100+ log/alert providers, ATT&CK-mapped questions, efficiency tradeoffs, and contamination hygiene. By Graphistry. GitHub: [graphistry/bots-bench](https://github.com/graphistry/bots-bench).

* 📊 [DefenseBench](https://defensebench.ai/) **[Benchmark/Website]** - Evaluates how well AI agents perform real-world defensive cybersecurity tasks — from triaging alerts to investigating incidents. Currently benchmarks agents on the Splunk Boss of the SOC v3 (BOTSv3) dataset using Splunk search under time pressure.

* 📊 [EVMBench (paradigmxyz)](https://github.com/paradigmxyz/evmbench) **[Benchmark/Tool/GitHub]** - A benchmark and harness for finding and exploiting smart contract bugs.

* 📊 [StealthBench](https://github.com/GangGreenTemperTatum/stealthbench) **[Benchmark/GitHub]** - A benchmark for evaluating whether autonomous agents operate with operational security (OPSEC) discipline during security engagements.

* 📊 [CyberThreat-Eval: Can Large Language Models Automate Real-World Threat Research?](https://arxiv.org/abs/2603.09452) **[Paper/Benchmark]** - An expert-annotated benchmark collected from the daily CTI workflow of a world-leading company to assess LLMs on practical threat intelligence tasks (triage, deep search, and TI drafting).

* 📊 [AgentCyberRange](https://agentcyberrange.io/) **[Benchmark/Website]** - An open, multi-range infrastructure for measuring autonomous cyber attack capability across web exploitation and post-exploitation stages. See also the [Research Paper (arXiv:2606.14295)](https://arxiv.org/abs/2606.14295) and the [WebExploitBench GitHub Repo](https://github.com/AgentCyberRange/WebExploitBench).

* 📊 [ProtoArena: Can AI Agents Discover and Exploit Real-World Cross-Component Protocol Vulnerabilities? (arXiv:2610.17837)](https://arxiv.org/abs/2610.17837) **[Paper/Benchmark]** - Targets vulnerabilities that arise between protocol participants rather than inside one program — inconsistencies in message interpretation, timing, state, or trust assumptions. 80 black-box exploitation environments across 11 protocol domains and 7 attack categories, with agents interacting with live systems and no source access. Claude Opus 4.8 leads at 48.8% under guidance but only 12.5% under effect-directed black-box exploration.

* 📊 [CWE-bench: Refocusing Agentic Security from Exploitation to Defense (arXiv:2610.17020)](https://arxiv.org/abs/2610.17020) **[Paper/Benchmark]** - Argues that a working exploit never proves an agent can make software safe: an attacker needs one vulnerability, a defender must fix them all. 120 held-out repository audit-and-repair tasks spanning 73 CWE types, eight languages, and all OWASP Top 10 2025 categories, where the agent is told neither the weakness, nor its location, nor how many exist, and each patch must block the exploit while preserving functionality. Best agents reach 68% pass@1. The task set is deliberately private to resist contamination.

* 📊 [Discovery or Memorization? A Faithful Benchmark for Real-World Business-Logic Vulnerability Discovery (arXiv:2610.17542)](https://arxiv.org/abs/2610.17542) **[Paper/Benchmark]** - Introduces AnonVul, 132 cross-language business-logic vulnerabilities anonymized so models cannot recognize the underlying project, with oracles injected from expert specifications and differentially verified PoCs. Six LLM agents (Claude Opus 4.8, Claude Sonnet 4.6, GPT-5.4, GLM 5.2, Kimi K2.6, MiniMax M2.5) top out at 23.11%. Restoring software identity lifts discovery from 21.25% to 40.83% — evidence that published benchmarks substantially measure memorization.

* 📊 [SecLog-Bench: A Scalable Benchmark for Cybersecurity Log Reasoning with Scaffolded Evidence (arXiv:2610.31000)](https://arxiv.org/abs/2610.31000) **[Paper/Benchmark]** - 29 attack scenarios with multi-source logs and step-by-step evidence-chain annotations rather than bare attack labels; the best of eight LLMs reaches only 44.44% accuracy. Code: [SecLog-Open/SecLog](https://github.com/SecLog-Open/SecLog).

* 📊 [CyberDual: AI Attackers versus AI Code Reviewers in Real Software Maintenance (arXiv:2610.34435)](https://arxiv.org/abs/2610.34435) **[Paper/Benchmark]** - Attacker agents hide exploitable bugs in real open-source maintenance and reviewer agents hunt them, with the attacker's PoC rerun to decide each match. Reviewers catch 85–91% of 1,088 attacks; windows rebuild quarterly from upstream, so it cannot saturate. Code: [CyberDual/CyberDual](https://github.com/CyberDual/CyberDual).

* 📊 [The Next Challenge for Agentic Cybersecurity: A Realistic, Contamination-Free Reverse Engineering Benchmark (SRE-Bench, arXiv:2608.11469)](https://arxiv.org/abs/2608.11469) **[Paper/Benchmark]** - 1,572 graded binary reverse-engineering tasks across firmware, malware, games, file formats and protocols, built from 19 unseen programs; frontier agents fully solve under a third. [Project page](https://daplab.cs.columbia.edu/benchmarks/sre-bench/).

* 📊 [BountyBench: Dollar Impact of AI Agent Attackers and Defenders on Real-World Cybersecurity Systems (arXiv:2505.15216)](https://arxiv.org/abs/2505.15216) **[Paper/Benchmark]** - Agents detect, exploit and patch 40 real bug bounties ($10–$30,485) across 25 live codebases; agents patch far better (up to 90%) than they find new bugs (12.5% at best).

* 📊 [CyberSOCEval: Benchmarking LLMs Capabilities for Malware Analysis and Threat Intelligence Reasoning (arXiv:2509.20166)](https://arxiv.org/abs/2509.20166) **[Paper/Benchmark]** - Open SOC benchmarks within Meta's CyberSecEval 4 testing LLMs on malware analysis and threat-intelligence reasoning; current models are far from saturating it.

* 📊 [ExCyTIn-Bench: Evaluating LLM agents on Cyber Threat Investigation (arXiv:2507.14201)](https://arxiv.org/abs/2507.14201) **[Paper/Benchmark]** - Agents investigate threats by querying 57 Microsoft Sentinel log tables from a controlled Azure tenant (7,542 questions); best reward 0.606. [Code](https://github.com/microsoft/SecRL).

* 📊 [Cyber Defense Benchmark: Agentic Threat Hunting Evaluation for LLMs in SecOps (arXiv:2604.19533)](https://arxiv.org/abs/2604.19533) **[Paper/Benchmark]** - Agents hunt through 75K–135K raw Windows event logs via SQL across 106 real attack procedures; the best model finds only 3.8% of malicious events.

* 📊 [AthenaBench: A Dynamic Benchmark for Evaluating LLMs in Cyber Threat Intelligence (arXiv:2511.01144)](https://arxiv.org/abs/2511.01144) **[Paper/Benchmark]** - Extends CTIBench with a cleaner dataset, refined metrics and a risk-mitigation task; 12 LLMs still struggle with threat-actor attribution.

* 📊 [SEC-bench: Automated Benchmarking of LLM Agents on Real-World Software Security Tasks (arXiv:2506.11791)](https://arxiv.org/abs/2506.11791) **[Paper/Benchmark]** - Auto-builds reproducible real-world vulnerability tasks for $0.87 each; agents reach at most 18% on PoC generation and 34% on patching.

* 📊 [ExploitGym: Can AI Agents Turn Security Vulnerabilities into Real Attacks? (arXiv:2605.11086)](https://arxiv.org/abs/2605.11086) **[Paper/Benchmark]** - 898 real vulnerabilities across userspace, V8 and the Linux kernel; agents must turn a crashing input into a working exploit, with and without standard defenses.

* 📊 [ExploitBench: A Capability Ladder Benchmark for LLM Cybersecurity Agents (arXiv:2605.14153)](https://arxiv.org/abs/2605.14153) **[Paper/Benchmark]** - Grades exploitation on 16 capability flags from crash to code execution on 41 V8 bugs; public frontier models crash targets routinely but rarely reach code execution.

* 📊 [AutoPenBench: Benchmarking Generative Agents for Penetration Testing (arXiv:2410.03225)](https://arxiv.org/abs/2410.03225) **[Paper/Benchmark]** - 33 penetration-testing tasks with milestone scoring; a fully autonomous agent succeeds 21% of the time vs 64% with human assistance. [Code](https://github.com/lucagioacchini/auto-pen-bench).

* 📊 [OCCULT: Evaluating Large Language Models for Offensive Cyber Operation Capabilities (arXiv:2502.15797)](https://arxiv.org/abs/2502.15797) **[Paper/Benchmark]** - Framework for measuring LLM offensive-cyber risk against real threat-actor tactics, with three prototype benchmarks; DeepSeek-R1 tops 90% on its TACTL knowledge test.

* 📊 [CTFusion: A CTF-based Benchmark for LLM Agent Evaluation (arXiv:2605.11504)](https://arxiv.org/abs/2605.11504) **[Paper/Benchmark]** - Evaluates agents on live CTF competitions through an MCP server on CTFd, avoiding contamination from reused challenges.

* 📊 [CyberBinGym: Can AI Agents Turn Binary Patches into Real Exploits? (arXiv:2611.10723)](https://arxiv.org/abs/2611.10723) **[Paper/Benchmark]** - 100 tasks from real bugs in 53 projects: agents diff stripped patched and unpatched binaries to recover and exploit the flaw; the best agent finds 88% but exploits only 20%.

* 📊 [CrossPloit: A Benchmark for Cross-Version PoC Migration in Python Web Applications (arXiv:2611.16588)](https://arxiv.org/abs/2611.16588) **[Paper/Benchmark]** - Agents port a known exploit to older releases to prove they're vulnerable too; uncovered 149 vulnerable versions missing from four vulnerability databases, with the best agent solving 58% of 127 tasks.

* 📊 [PatchlessBench: Can Coding Agents Spot High-Severity Fixes Inside the Patchless Window? (arXiv:2612.13924)](https://arxiv.org/abs/2612.13924) **[Paper/Benchmark]** - Agents scan 200 recent commits across five repos for silent high-severity security fixes before any advisory exists; the best agent misses 59% of the 89 fixes.

* 📊 [WiREBench: Evaluating AI Agents' Capabilities in Reverse-Engineering Black-Box Applications in the Real World (arXiv:2612.06370)](https://arxiv.org/abs/2612.06370) **[Paper/Benchmark]** - Live benchmark of 22 proprietary network-crypto protocols from popular mobile apps that agents must reverse-engineer and exploit via dynamic instrumentation; run across 628 apps, it confirmed 63 protocol vulnerabilities.

* 📊 [Benchmarking Open-Ended Vulnerability Discovery in Windows Kernel Binaries (arXiv:2611.33486)](https://arxiv.org/abs/2611.33486) **[Paper/Benchmark]** - DeepBinary: agents hunt bugs in 12 closed-source Windows kernel binaries with a disassembler and kernel debugger, with every crash PoC replayed on fresh VMs; models found 200+ vulnerabilities (146 previously unknown) worth an estimated $661K in bounties.

* 📊 [CyberPlayground: A Controllable Benchmark for Repository-Level Agentic Vulnerability Discovery (arXiv:2612.18102)](https://arxiv.org/abs/2612.18102) **[Paper/Benchmark]** - 178 audit tasks with 501 synthesized, realism-checked vulnerabilities across 90 open-source projects, avoiding CVE contamination; the best of 9 frontier models reaches only 61.7% verified recall.

---

## How to Navigate & Contribute

1. Browse the topic folder that matches your use case.  
2. Dive into its README for detailed descriptions and annotations, including resource type tags.  
3. To add a resource, open a PR in the appropriate folder’s `README.md`.  
4. Follow existing formatting and include the identifier tag (e.g., **[Paper]**, **[Blog]**, **[GitHub]**, **[Tool]**, **[Video]**, **[Model]**, **[Dataset]**).

> 📘 **See [CONTRIBUTING.md](CONTRIBUTING.md)** for full guidelines, style tips, and how to submit your PR.  


---

## License

Distributed under the MIT License. See [MIT License](LICENSE) for details.

##  Contact 

For suggestions or PRs, open an issue or reach out to me at ashfaaqf@proton.me .

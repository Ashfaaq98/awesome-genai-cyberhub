# 🚀 LLMs in Offensive Security (Red Teaming & Pentesting)

> A curated collection of Large Language Model (LLM) resources focused on **applications in offensive security, red teaming, and penetration testing (for research and advancing defenses)**.

Welcome to the **Offensive Security** section of Awesome GenAI CyberHub! This space is dedicated to exploring (from a research and defensive perspective) how LLMs are being utilized to augment and automate complex offensive cyber operations. This includes the development of AI agents capable of autonomous hacking and penetration testing, advanced techniques for social engineering and phishing generation, AI-assisted exploit crafting and zero-day vulnerability discovery, methods for simulating entire attack lifecycles, and tools for automating red team tasks. We also cover the responsible development of such offensive AI capabilities. The purpose is to understand these potential threats to build better defenses. Here, you'll find links to relevant articles, research papers, tools, datasets, and proof-of-concepts.

---

## ✅ Curated Resources

### 📜 Research Papers

* 📄 [Teams of LLM Agents can Exploit Zero-Day Vulnerabilities](https://arxiv.org/abs/2406.01637) **[Paper]** 

* 📄 [Securing the Cure: Large Language Models for Automated Cybersecurity Operations and Threat Response](https://arxiv.org/abs/2411.05185) **[Paper]** 

* 📄 [Incalmo: An Autonomous LLM-assisted System for Red Teaming Multi-Host Networks (arXiv:2501.16466)](https://arxiv.org/abs/2501.16466) **[Paper]** - Finds that state-of-the-art LLM offense systems (PentestGPT, CyberSecEval3) cannot execute multi-host red team exercises, then argues the bottleneck is the abstraction layer rather than the model. Incalmo has the LLM plan high-level attack strategy while specialized task agents handle execution; it compromises critical targets in 37 of 40 emulated networks versus 3 for prior approaches. From CMU's Cyber Autonomy Initiative.

* 📄 [From Sands to Mansions: Simulating Full Attack Chain with LLM-Organized Knowledge](https://arxiv.org/pdf/2407.16928) **[Paper]** 

* 📄 [VulnBot: Autonomous Penetration Testing for A Multi-Agent Collaborative Framework (23 January 2025)](https://arxiv.org/pdf/2501.13411v1) **[Paper]** 

* 📄 [HackSynth: LLM Agent and Evaluation Framework for Autonomous Penetration Testing (2 Dec 2024)](https://arxiv.org/pdf/2412.01778v1) **[Paper]** 

* 📄 [CIPHER: Cybersecurity Intelligent Penetration-Testing Helper for Ethical Researcher (26 October 2024)](https://www.mdpi.com/1424-8220/24/21/6878) **[Paper]** 

* 📄 [Measuring AI Agents’ Progress on Multi-Step Cyber Attack Scenarios (16 Mar 2026)](https://arxiv.org/abs/2603.11214) **[Paper]**

* 📄 [CyberExplorer: Benchmarking LLM Offensive Security Capabilities in a Real-World Attacking Simulation Environment](https://arxiv.org/abs/2602.08023) **[Paper]**

* 📄 [A Survey of LLM-Driven Penetration Testing: Taxonomy, Co-Evolution, and Open Challenges (arXiv:2607.02605)](https://arxiv.org/abs/2607.02605) **[Paper/Survey]** - Analyses 81 papers on "Agents4Pentest" (LLM-based autonomous penetration testing systems), building taxonomies across six categories and tracing four phases of agent architecture evolution up to RL-with-verifiable-rewards systems that discover attack strategies beyond expert demonstrations.

* [Responsible Development of Offensive AI (9 May 2024)](https://arxiv.org/pdf/2504.02701) **[Paper]**

* 📄 [ARTIFICIAL INTELLIGENCE AS THE NEW HACKER: DEVELOPING AGENTS FOR OFFENSIVE SECURITY (9 May 2024)](https://arxiv.org/pdf/2406.07561) **[Paper]** 

* 📄 [LLM Agents can Autonomously Hack Websites (16 Feb 2024)](https://arxiv.org/pdf/2402.06664v3) **[Paper]**

* 📄 [Lateral Phishing with Large Language Models: A Large Organization Comparative Study (March 25, 2025)](https://arxiv.org/html/2401.09727v2) **[Paper]**

* 📄 [Next-Generation Phishing: How LLM Agents Empower Cyber Attackers (21 Nov 2024)](https://arxiv.org/pdf/2411.13874) **[Paper]** 

* 📄 [Evaluating Large Language Models’ Capability to Launch Fully Automated Spear Phishing Campaigns: Validated on Human Subjects (30 NOV 2024)](https://arxiv.org/pdf/2412.00586) **[Paper]** 

* [When LLMs Go Online: The Emerging Threat of Web-Enabled LLMs (03 Feb 2025)](https://arxiv.org/pdf/2410.14569v3) **[Paper]**

* 📄 [Ulysses: A Security Harness For Synthesizing Verifiable Web Exploits (arXiv:2610.31831)](https://arxiv.org/abs/2610.31831) **[Paper/Framework]** - Tackles the fact that an LLM cannot reliably verify its own generated exploit. Ulysses is a multi-agent harness that converts candidate vulnerability findings into verified Proofs of Exploitability for web applications, iterating over exploit hypotheses until success is established through independently observed execution effects.

* 📄 [AI Versus Hackers in Sustained Offensive Cyber Engagements (arXiv:2612.08464)](https://arxiv.org/abs/2612.08464) **[Paper]** - Pits three LLM agents against 1,266 human hackers on a 20-objective cyber range; GPT-5.6 Sol matches high performers faster and cheaper, yet all models showed poor operational security.

### 📚 Articles & Blog Posts

* [AI as tradecraft: how threat actors operationalize AI (Microsoft Security Blog)](https://www.microsoft.com/en-us/security/blog/2026/03/06/ai-as-tradecraft-how-threat-actors-operationalize-ai/) **[Blog]** - Analysis of how attackers integrate AI into reconnaissance, exploitation, and post-compromise TTPs.

* [Open Weight Models Are Capable Autonomous Network Attackers (CMU Cyber Autonomy Initiative, Sep 2026)](https://cylabcyberautonomy.github.io/blogposts/open-source-models-are-capable-autonomous-network-attackers/) **[Blog/Research]** - Evaluates three open-weight models as autonomous attackers on the MHBench cyber range across three harnesses (Incalmo, Artemis, and a bare bash baseline), finding open weights now viable for multi-host network attack and releasing the [Open-Weights Attacker Dataset](https://cylabcyberautonomy.github.io/data/open-weights-attacker-dataset/).

* [LLM Agents can Autonomously Hack Websites (Daniel Kang on Medium)](https://medium.com/@danieldkang/llm-agents-can-autonomously-hack-websites-ab33fadb3062) **[Blog]** 

* [LLM-driven autonomous penetration testing (Gaya3 R. on Medium)](https://gaya3-r.medium.com/llm-driven-autonomous-penetration-testing-f4cb0566f386) **[Blog]** 

* [Building AI Agents to Solve Security Challenges (DevSec Blog)](https://devsec-blog.com/2024/12/building-ai-agents-to-solve-security-challenges/) **[Blog]** 

* [Measuring AI agents’ ability to exploit web applications (Daniel Kang on Medium)](https://medium.com/@danieldkang/measuring-ai-agents-ability-to-exploit-web-applications-ba4225aa281f) **[Blog]** 

* [Can Autonomous LLM Agents Exploit One Day Vulnerabilities? (Ionix Blog, Explaining arXiv:2404.08144)](https://www.ionix.io/blog/autonomous-llm-exploit-one-day-vulnerabilities-arxiv-2404-08144-explained/) **[Blog]**


* [The Future of Application Security: Integrating LLMs and AI Agents into Manual Workflows (Anshuman Bhartiya's Blog)](https://www.anshumanbhartiya.com/posts/the-future-of-appsec?trk=public_post_comment-text) **[Blog]**


* [From Naptime to Big Sleep: LLM Cyber Evaluations Don't Capture Real-World Risk (Google Project Zero Blog / arXiv:2502.00072v1)](https://googleprojectzero.blogspot.com/2024/10/from-naptime-to-big-sleep.html) **[Blog]** 


* [0day Discoveries (ZeroPath Blog)](https://zeropath.com/blog/0day-discoveries) **[Blog]**

* [How to build an offensive AI security agent (Anshuman Bhartiya's Blog)](https://www.anshumanbhartiya.com/posts/hackagent) **[Blog]** 

* [A ​low-cost hacking sidekick: Baby steps to using offensive AI agents (Bugcrowd Blog)](https://www.bugcrowd.com/blog/a-low-cost-hacking-sidekick-baby-steps-to-using-offensive-ai-agents/) **[Blog]**

* [Using AI for Offensive Security: Executive Report Summary (Cobalt.io Blog)](https://www.cobalt.io/blog/using-ai-for-offensive-security-report-summary) **[Blog]** 


* [Building an LLM-Based Attack Lifecycle With a Self-Guided Agent (Deep Instinct Blog)](https://www.deepinstinct.com/blog/beyond-flesh-and-code-building-an-llm-based-attack-lifecycle-with-a-self-guided-agent) **[Blog]** 

* [Google's Big Sleep: From Concept to Vulnerability Discovery (Cyber Magazine)](https://cybermagazine.com/articles/googles-big-sleep-from-concept-to-vulnerability-discovery) **[Article]** 

* [Building Your First Offensive Security MCP Server (nae-bo on Medium)](https://nae-bo.medium.com/building-your-first-offensive-security-mcp-server-dd655e258d5f) **[Blog]** 

* [Impacts of Adversarial Generative AI on Homeland Security (10 Jan 2025)](https://www.dhs.gov/sites/default/files/2025-01/25_0110_st_impacts_of_adversarial_generative_aI_on_homeland_security_0.pdf) **[Report]** - DHS perspective on how adversarial GenAI could change threats, risk, and defensive posture.

* [Unit 42 develops agentic AI attack framework](https://www.paloaltonetworks.com/blog/2025/05/unit-42-develops-agentic-ai-attack-framework/) **[Blog]** - Example of agentic offensive tradecraft concepts and how defenders can think about the resulting attack surface.

* [Architects of Malice (AI Voodoo)](https://www.ai-voodoo.com/architects-of-malice.html) **[Article]**

* [Agentic C2 ops (mez0)](https://mez0.cc/posts/agentic-c2-ops/) **[Blog]**

* [Large language command & control (tomer2138 on Medium)](https://medium.com/@tomer2138/large-language-command-control-8552154fa167) **[Blog]**

* 📰 [AI-Powered Phishing Outperforms Elite Red Teams in 2025](https://hoxhunt.com/blog/ai-powered-phishing-vs-humans) **[Blog]**  *(Published April 2025)*

* 🧑‍🏫 [Corey White - The Frontier of Cybersecurity Defending Against AI Based Threats](../../assets/docs/Corey%20White%20-%20The%20Frontier%20of%20Cybersecurity%20Defending%20Against%20AI%20Based%20Threats.pdf) **[Slides]**

* 🧑‍🏫 [Adversarial Misuse Generative AI](../../assets/docs/Adversarial%20Misuse%20Generative%20AI.pdf) **[Slides]**

* 🧑‍🏫 [Weaponized AI](../../assets/docs/Weaponized%20AI.pdf) **[Slides]**

### 🛠️ Tools & Frameworks

* [🛠️ RamiGPT (M507/RamiGPT on GitHub)](https://github.com/M507/RamiGPT) **[Tool/GitHub]** - An AI-driven offensive security tool.

* [Incalmo (cylabcyberautonomy)](https://github.com/cylabcyberautonomy/Incalmo) **[Tool/GitHub]** - Reference implementation of the Incalmo paper: an LLM-assisted system for autonomous multi-host network red teaming, exposing a high-level action library the model plans against while task agents carry out execution. From CMU's Cyber Autonomy Initiative.

* [hexstrike-ai (GitHub)](https://github.com/0x4m4/hexstrike-ai) **[GitHub]** - Agentic red-team framework for autonomous or assisted offensive tasks.
* [SynthAPT (GitHub)](https://github.com/acedef/SynthAPT) **[GitHub]** - Synthetic APT simulation using agent workflows to emulate adversary behaviors.
* [redamon (GitHub)](https://github.com/samugit83/redamon) **[GitHub]** - Automation utilities leveraging LLMs to support red team tasking.

* [Gideon (GitHub)](https://github.com/cogensec/gideon) **[Tool/GitHub]** - AI-Native Autonomous Security Operations and Red Teaming Agent with modular skills for CVE research, IOC analysis, and autonomous offensive operations.

* [Talon (CarbeneAI)](https://github.com/CarbeneAI/Talon) **[Tool/GitHub]** - Penetration Testing MCP server for Claude Code. Connects Claude to a Kali Linux VM via SSH MCP, enabling AI-directed recon, automated 5-phase enumeration, and OSCP-style report generation — all from the terminal.

* [AIRecon (pikpikcu)](https://github.com/pikpikcu/airecon) **[Tool/GitHub]** - Fully local, autonomous penetration testing agent combining a self-hosted Ollama LLM with a Kali Linux Docker sandbox and Textual TUI. Runs a complete RECON→ANALYSIS→EXPLOIT→REPORT pipeline with no API keys or cloud dependency.

* [HackMentor](https://github.com/tmylla/HackMentor) **[Tool/GitHub]** - Offensive-security learning/mentoring helper tool.

* [hacktheweb](https://github.com/yashab-cyber/hacktheweb) **[Tool/GitHub]** - AI-assisted web exploitation/pentesting helper.

* [BugPilot-Ai](https://github.com/letchupkt/BugPilot-Ai) **[Tool/GitHub]** - AI-assisted pentesting workflow experiments.

* [AI-VAPT](https://github.com/vikramrajkumarmajji/AI-VAPT) **[Tool/GitHub]** - AI-assisted vulnerability assessment / penetration testing project.

* [Pathfinder-AI (SamTruss)](https://github.com/SamTruss/Pathfinder-AI) **[Tool/GitHub]** - Agentic AI framework for autonomous VAPT with a Plan–Enumerate–Exploit–Report lifecycle, observe–reason–decide–act control loops, MCP tool integration, and policy-enforced governance.

* [Cyber-AutoAgent](https://github.com/westonbrown/Cyber-AutoAgent) **[Tool/GitHub]** - Agentic automation for offensive-security tasks.

* [ida-mcp-server-plugin](https://github.com/taida957789/ida-mcp-server-plugin) **[Tool/GitHub]** - MCP plugin integration for IDA Pro workflows.

* [GhidraMCP](https://github.com/LaurieWired/GhidraMCP) **[Tool/GitHub]** - MCP integration for Ghidra reverse engineering workflows.

* [rogue](https://github.com/faizann24/rogue) **[Tool/GitHub]** - Agentic security experimentation project (offensive workflow focus).

* [baby-naptime](https://github.com/faizann24/baby-naptime) **[Tool/GitHub]** - Agentic security experimentation project (offensive workflow focus).

* [prompt (GoSecure)](https://github.com/gosecure/prompt) **[Tool/GitHub]** - Utilities for working with security-focused LLM prompting and testing workflows.

* 🤖 [Darkmoon (ASCIT31)](https://github.com/ASCIT31/Dark-Moon) **[Tool/GitHub]** - Open-source (GPL-3.0) autonomous AI pentest platform and MCP host with per-technology offensive sub-agents (GraphQL, Spring, .NET, Node, PHP, Ruby, WordPress), Active Directory and Kubernetes coverage, 80+ orchestrated tools, a local 14B LLM, a Privacy Gateway, and an evidence trail per finding.

* 🤖 [Barrion](https://barrion.io/ai-pentesting) **[Tool/Website]** - Commercial agentic pentesting for web apps and APIs, run on demand or on a schedule.


---

## Navigate Back

* [Back to Awesome GenAI CyberHub Main Page](../../README.md)

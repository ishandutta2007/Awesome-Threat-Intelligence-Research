![Awesome-Threat-Intelligence-Research Banner](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🛡️ Awesome-Threat-Intelligence-Research

## 🔍 Top Threat Intelligence & Research Tools Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Cyber Threat Intelligence (CTI) Platforms, OSINT, Malware Analysis, Attack Surface Discovery, IOC Feeds & Detection Rules*  

**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Threat Intelligence & Research**. These tools collect, correlate, enrich, and operationalize Indicators of Compromise (IOCs), adversary Tactics, Techniques, and Procedures (TTPs), dark web intelligence, internet-wide scan telemetry, and malware forensics.

**Open-source emphasis**: This section is heavily expanded with major active projects for Threat Intelligence Platforms (TIPs), OSINT automation, malware sandboxes, YARA/Sigma detection ecosystems, attack surface mapping, and MITRE ATT&CK knowledge bases — ideal for CTI analysts, threat hunters, SOC engineers, and security researchers.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🧰 Open-Source GitHub Projects](#-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The global Threat Intelligence market is estimated at **$10.4B–$26.7B in 2026** (growing at a **12.7%–15% CAGR**), driven by AI-assisted cyberattacks, cloud adoption, and regulatory mandates like NIS2. The sector is **moderately concentrated** at the enterprise core—anchored by major platforms such as CrowdStrike, Mandiant (Google Cloud), and Recorded Future (Mastercard)—while maintaining a **fragmented long tail** of specialized OSINT, dark-web, and niche feed providers.

---

## ☁️ SaaS/Hosted Platforms

Sorted by **Company Size (Valuation / Revenue)** descending:

| Platform | Description | Starting Price | Free Tier / Trial Limit | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Mandiant Threat Intelligence (Google Cloud)](https://google.com)** | Frontline incident-response-driven threat intelligence offering deep visibility into APT groups, ransomware operations, and emerging vulnerabilities. | Standard: ~$75,000/yr; Enterprise: ~$600,000/yr | No public self-serve free trial (custom sales PoC only; GCP offers $300/90-day general cloud credit) | Alphabet / Google Cloud (Mandiant acquired for **$5.4B**) |
| **[VirusTotal](https://virustotal.com)** | Crowdsourced file, URL, domain, and IP analysis platform aggregating 70+ antivirus scanners, behavioral sandboxes, and relationship graphs. | Enterprise/Premium API bundled in Google Threat Intelligence (~$75,000/yr) | Free Public API: **4 req/min**, **500 req/day** (~15,000/mo), non-commercial use only | Alphabet / Google Cloud (part of Google Threat Intelligence) |
| **[CrowdStrike Falcon Intelligence](https://crowdstrike.com)** | Automated threat intelligence and malware sandbox platform integrated with endpoint telemetry to attribute adversaries and generate actionable IOCs. | Custom quote per endpoint/employee (enterprise annual contract) | **15-day free trial** of Falcon platform (intelligence modules available to toggle/evaluate) | **~$230B–$235B** market cap; **$4.81B** annual revenue |
| **[Cloudflare Cloudforce One](https://cloudflare.com)** | Threat intelligence and research organization leveraging global network telemetry to track nation-state actors, DDoS trends, phishing campaigns, and zero-day exploits. | Custom Enterprise / Paid Cloudflare plans | **Free forever** Cloudflare account includes Threat Signals & Threat Events (**30-day** dataset retention) | **~$118B–$119B** market cap; **$3B+** annualized revenue |
| **[Recorded Future](https://recordedfuture.com)** | Real-time threat intelligence cloud correlating open-web, dark-web, technical, and geopolitical sources into an automated Intelligence Graph. | Entry/Single module: ~$40,000–$60,000 ACV | No public self-serve free trial (custom sales PoC & sample reports only) | Acquired by Mastercard for **$2.65B** (~$300M annual revenue) |
| **[Anomali](https://anomali.com)** | AI-powered security operations and Threat Intelligence Platform (TIP) aggregating global threat feeds for automated SIEM/SOAR correlation. | Average ~$93,000 ACV (up to $180,000+ based on data volume) | No public self-serve free trial (scheduled live demo & sales-led PoC only) | **~$315M** private valuation; **~$64M** est. annual revenue |
| **[ThreatConnect](https://threatconnect.com)** | Threat intelligence operations (TI Ops) and cyber risk quantification platform uniting CTI management, orchestration, and MITRE ATT&CK mapping. | Custom enterprise quote (cloud or on-premises deployment) | No public self-serve free trial (sales-led demo & tailored PoC only) | Acquired by Dataminr for **$290M** (~$26M–$40M+ est. ARR) |
| **[Flashpoint](https://flashpoint.io)** | Threat data and intelligence platform specializing in illicit dark-web communities, compromised credentials, ransomware leaks, and fraud monitoring. | Flashpoint Ignite: ~$19,600/user/yr; VulnDB: ~$14,700/yr | No self-serve free trial (guided PoC & free Threat Intelligence Capability Assessment) | **~$100M–$107M** est. annual revenue (private) |
| **[GreyNoise](https://greynoise.io)** | Internet-wide sensor network that identifies opportunistic mass-scanners and benign crawlers to filter out SOC alert noise and spot targeted attacks. | Paid team/enterprise tiers starting in the low thousands/yr | Free Community tier: **50 searches/wk** (business email), **8-hr** freshness, **10-day** recall, **3 alerts**, **1 blocklist** | **~$10M–$15M** est. ARR (private, VC-backed) |
| **[Shodan](https://shodan.io)** | Search engine for Internet-connected devices, exposed services, ICS/SCADA systems, SSL certificates, and external attack surface vulnerabilities. | **$69/mo** (Freelancer), **$359/mo** (Small Business), **$1,099/mo** (Corporate); **$49** one-time Membership | Free tier: limited web search results/day, no `vuln` CVE filter or bulk export, minimal API credits | Private, profitable lean SaaS (est. multi-million ARR) |

---

## 🧰 Open-Source GitHub Projects

Sorted by **GitHub_Stars** (descending):

- **[Sherlock](https://github.com/sherlock-project/sherlock)** [![GitHub_Stars](https://img.shields.io/github/stars/sherlock-project/sherlock?style=social&color=white)](https://github.com/sherlock-project/sherlock/stargazers)  
  Hunt down social media accounts by username across hundreds of social networks for OSINT investigations.

- **[Ghidra](https://github.com/NationalSecurityAgency/ghidra)** [![GitHub_Stars](https://img.shields.io/github/stars/NationalSecurityAgency/ghidra?style=social&color=white)](https://github.com/NationalSecurityAgency/ghidra/stargazers)  
  NSA's open-source software reverse engineering (SRE) suite and decompiler for deep malware research.

- **[CyberChef](https://github.com/gchq/CyberChef)** [![GitHub_Stars](https://img.shields.io/github/stars/gchq/CyberChef?style=social&color=white)](https://github.com/gchq/CyberChef/stargazers)  
  GCHQ's open-source "Cyber Swiss Army Knife" web app used to decode, decrypt, and carve threat artifacts.

- **[Nuclei](https://github.com/projectdiscovery/nuclei)** [![GitHub_Stars](https://img.shields.io/github/stars/projectdiscovery/nuclei?style=social&color=white)](https://github.com/projectdiscovery/nuclei/stargazers)  
  Fast, customizable open-source vulnerability and threat-hunting scanner powered by community YAML templates for newly disclosed CVEs and misconfigurations.

- **[radare2](https://github.com/radareorg/radare2)** [![GitHub_Stars](https://img.shields.io/github/stars/radareorg/radare2?style=social&color=white)](https://github.com/radareorg/radare2/stargazers)  
  UNIX-like reverse engineering framework and command-line toolset for binary analysis, disassembly, and malware forensics.

- **[SpiderFoot](https://github.com/smicallef/spiderfoot)** [![GitHub_Stars](https://img.shields.io/github/stars/smicallef/spiderfoot?style=social&color=white)](https://github.com/smicallef/spiderfoot/stargazers)  
  Automated open-source OSINT reconnaissance tool integrating 200+ data sources to map domains, IPs, leaks, threat feeds, and attack surfaces.

- **[theHarvester](https://github.com/laramies/theHarvester)** [![GitHub_Stars](https://img.shields.io/github/stars/laramies/theHarvester?style=social&color=white)](https://github.com/laramies/theHarvester/stargazers)  
  Classic open-source OSINT gathering tool for enumerating emails, subdomains, hosts, employee names, and open ports from public intelligence sources.

- **[Wazuh](https://github.com/wazuh/wazuh)** [![GitHub_Stars](https://img.shields.io/github/stars/wazuh/wazuh?style=social&color=white)](https://github.com/wazuh/wazuh/stargazers)  
  Open-source XDR and SIEM platform providing threat detection, integrity monitoring, incident response, and compliance across endpoints and cloud workloads.

- **[CrowdSec](https://github.com/crowdsecurity/crowdsec)** [![GitHub_Stars](https://img.shields.io/github/stars/crowdsecurity/crowdsec?style=social&color=white)](https://github.com/crowdsecurity/crowdsec/stargazers)  
  Collaborative, open-source behavior detection and crowdsourced IP threat intelligence blocking engine.

- **[OWASP Amass](https://github.com/owasp-amass/amass)** [![GitHub_Stars](https://img.shields.io/github/stars/owasp-amass/amass?style=social&color=white)](https://github.com/owasp-amass/amass/stargazers)  
  In-depth open-source attack surface mapping and asset discovery framework combining active DNS enumeration with passive threat intelligence APIs.

- **[Atomic Red Team](https://github.com/redcanaryco/atomic-red-team)** [![GitHub_Stars](https://img.shields.io/github/stars/redcanaryco/atomic-red-team?style=social&color=white)](https://github.com/redcanaryco/atomic-red-team/stargazers)  
  Open-source library of small, portable detection tests mapped directly to MITRE ATT&CK techniques for validating threat intelligence detections.

- **[Sigma](https://github.com/SigmaHQ/sigma)** [![GitHub_Stars](https://img.shields.io/github/stars/SigmaHQ/sigma?style=social&color=white)](https://github.com/SigmaHQ/sigma/stargazers)  
  Generic, open-source signature format for SIEM systems allowing threat researchers to share vendor-agnostic detection rules mapped to MITRE ATT&CK.

- **[OpenCTI (Open Cyber Threat Intelligence)](https://github.com/OpenCTI-Platform/opencti)** [![GitHub_Stars](https://img.shields.io/github/stars/OpenCTI-Platform/opencti?style=social&color=white)](https://github.com/OpenCTI-Platform/opencti/stargazers)  
  Modern open-source CTI platform built on a STIX 2.1 knowledge graph to structure, link, and visualize technical indicators, threat actors, and MITRE ATT&CK TTPs.

- **[Maltrail](https://github.com/stamparm/maltrail)** [![GitHub_Stars](https://img.shields.io/github/stars/stamparm/maltrail?style=social&color=white)](https://github.com/stamparm/maltrail/stargazers)  
  Lightweight open-source malicious traffic detection system leveraging publicly available blacklists, static trails, and heuristic sensor analysis.

- **[Zeek](https://github.com/zeek/zeek)** [![GitHub_Stars](https://img.shields.io/github/stars/zeek/zeek?style=social&color=white)](https://github.com/zeek/zeek/stargazers)  
  Powerful open-source network security monitoring framework that turns wire traffic into structured transaction logs for deep threat hunting.

- **[Caldera (MITRE)](https://github.com/mitre/caldera)** [![GitHub_Stars](https://img.shields.io/github/stars/mitre/caldera?style=social&color=white)](https://github.com/mitre/caldera/stargazers)  
  Open-source automated adversary emulation and cyber-research framework built on MITRE ATT&CK for testing detection engineering coverage.

- **[Suricata](https://github.com/OISF/suricata)** [![GitHub_Stars](https://img.shields.io/github/stars/OISF/suricata?style=social&color=white)](https://github.com/OISF/suricata/stargazers)  
  High-performance open-source network IDS, IPS, and NSM engine capable of inspecting live traffic against Emerging Threats and custom IOC rulesets.

- **[MISP (Malware Information Sharing Platform)](https://github.com/MISP/MISP)** [![GitHub_Stars](https://img.shields.io/github/stars/MISP/MISP?style=social&color=white)](https://github.com/MISP/MISP/stargazers)  
  Industry-standard open-source Threat Intelligence Platform (TIP) for storing, correlating, and sharing structured IOCs, threat events, and STIX/TAXII feeds.

- **[Cuckoo Sandbox](https://github.com/cuckoosandbox/cuckoo)** [![GitHub_Stars](https://img.shields.io/github/stars/cuckoosandbox/cuckoo?style=social&color=white)](https://github.com/cuckoosandbox/cuckoo/stargazers)  
  Pioneering open-source automated malware analysis system that detonates suspicious files and URLs in isolated environments to capture API calls and network traffic.

- **[IntelOwl](https://github.com/intelowlproject/IntelOwl)** [![GitHub_Stars](https://img.shields.io/github/stars/intelowlproject/IntelOwl?style=social&color=white)](https://github.com/intelowlproject/IntelOwl/stargazers)  
  Open-source threat intelligence and OSINT orchestration solution that queries 150+ external analyzers and malware tools via a single API call.

- **[Velociraptor](https://github.com/Velocidex/velociraptor)** [![GitHub_Stars](https://img.shields.io/github/stars/Velocidex/velociraptor?style=social&color=white)](https://github.com/Velocidex/velociraptor/stargazers)  
  Advanced open-source endpoint visibility, digital forensics, and threat-hunting platform using VQL queries to sweep fleets for IOCs at scale.

- **[FLOSS (FLARE Obfuscated String Solver)](https://github.com/mandiant/flare-floss)** [![GitHub_Stars](https://img.shields.io/github/stars/mandiant/flare-floss?style=social&color=white)](https://github.com/mandiant/flare-floss/stargazers)  
  Mandiant's open-source tool to automatically extract obfuscated strings from malware binaries.

- **[TheHive](https://github.com/TheHive-Project/TheHive)** [![GitHub_Stars](https://img.shields.io/github/stars/TheHive-Project/TheHive?style=social&color=white)](https://github.com/TheHive-Project/TheHive/stargazers)  
  Scalable security incident response platform tightly integrated with MISP and Cortex observables analysis.

- **[CAPEv2 (Malware Sandbox)](https://github.com/kevoreilly/CAPEv2)** [![GitHub_Stars](https://img.shields.io/github/stars/kevoreilly/CAPEv2?style=social&color=white)](https://github.com/kevoreilly/CAPEv2/stargazers)  
  Leading open-source automated malware analysis sandbox (fork of Cuckoo) specializing in payload extraction, YARA matching, and behavioral tracing.

- **[MITRE ATT&CK (STIX Data)](https://github.com/mitre/cti)** [![GitHub_Stars](https://img.shields.io/github/stars/mitre/cti?style=social&color=white)](https://github.com/mitre/cti/stargazers)  
  Globally accessible open knowledge base of adversary tactics and techniques maintained in machine-readable STIX 2.0/2.1 format.

- **[Yeti (Your Everyday Threat Intelligence)](https://github.com/yeti-platform/yeti)** [![GitHub_Stars](https://img.shields.io/github/stars/yeti-platform/yeti?style=social&color=white)](https://github.com/yeti-platform/yeti/stargazers)  
  Open-source threat intelligence repository designed to organize observables, TTPs, and forensic artifacts with automated enrichment plugins.

- **[Cortex](https://github.com/TheHive-Project/Cortex)** [![GitHub_Stars](https://img.shields.io/github/stars/TheHive-Project/Cortex?style=social&color=white)](https://github.com/TheHive-Project/Cortex/stargazers)  
  Powerful observable analysis and active response engine designed to enrich IOCs at scale alongside TheHive and MISP.

- **[DFIR-IRIS](https://github.com/dfir-iris/iris-web)** [![GitHub_Stars](https://img.shields.io/github/stars/dfir-iris/iris-web?style=social&color=white)](https://github.com/dfir-iris/iris-web/stargazers)  
  Collaborative incident response platform built for DFIR analysts to manage cases, IOCs, timelines, and investigation artifacts.

- **[YARA-X](https://github.com/VirusTotal/yara-x)** [![GitHub_Stars](https://img.shields.io/github/stars/VirusTotal/yara-x?style=social&color=white)](https://github.com/VirusTotal/yara-x/stargazers)  
  VirusTotal's official Rust-based pattern-matching engine enabling malware researchers to classify and hunt binary and text samples using custom rules.

- **[ail-framework](https://github.com/ail-project/ail-framework)** [![GitHub_Stars](https://img.shields.io/github/stars/ail-project/ail-framework?style=social&color=white)](https://github.com/ail-project/ail-framework/stargazers)  
  Open-source modular analysis framework designed to collect, crawl, and analyze unstructured information leaks from dark-web Tor sites, pastes, and chat channels.

**Frameworks for building custom systems**: Combine **OpenCTI** or **MISP** (STIX 2.1 threat intelligence & IOC repository), **IntelOwl + SpiderFoot** (automated OSINT & observable enrichment), **CAPEv2 + YARA-X + Ghidra** (malware detonation & reverse engineering), and **Sigma + Velociraptor** (detection rules & fleet-wide IOC hunting) for a complete open-source Threat Intelligence & Research lab.

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

⭐ Star the repo if you find it useful!

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Threat-Intelligence-Research&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Threat-Intelligence-Research&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome-Threat-Intelligence-Research**! 🙏  
If you find this curated list helpful for your security research, threat hunting, or SOC workflows, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new tools
- 📢 **Sharing** it with your team and community
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Threat intelligence research, active scanning, and malware analysis must only be conducted within authorized environments, legal boundaries, and responsible disclosure frameworks.

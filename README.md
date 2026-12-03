# Awesome-Threat-Intelligence-Research

# Top Threat Intelligence & Research Tools Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Cyber Threat Intelligence (CTI) Platforms, OSINT, Malware Analysis, Attack Surface Discovery, IOC Feeds & Detection Rules*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Threat Intelligence & Research**. These tools collect, correlate, enrich, and operationalize Indicators of Compromise (IOCs), adversary Tactics, Techniques, and Procedures (TTPs), dark web intelligence, internet-wide scan telemetry, and malware forensics.

**Examples** include Cloudflare Cloudforce One, Recorded Future, Mandiant Threat Intelligence, CrowdStrike Falcon Intelligence, Flashpoint, Anomali, ThreatConnect, VirusTotal, GreyNoise, and Shodan (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for Threat Intelligence Platforms (TIPs), OSINT automation, malware sandboxes, YARA/Sigma detection ecosystems, attack surface mapping, and MITRE ATT&CK knowledge bases — ideal for CTI analysts, threat hunters, SOC engineers, and security researchers.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Cloudflare Cloudforce One](https://cloudflare.com)**  
  Threat intelligence and research organization leveraging global network telemetry to track nation-state actors, DDoS trends, phishing campaigns, and zero-day exploits.

- **[Recorded Future](https://recordedfuture.com)**  
  Real-time threat intelligence cloud correlating open-web, dark-web, technical, and geopolitical sources into an automated Intelligence Graph.

- **[Mandiant Threat Intelligence (Google Cloud)](https://google.com)**  
  Frontline incident-response-driven threat intelligence offering deep visibility into APT groups, ransomware operations, and emerging vulnerabilities.

- **[CrowdStrike Falcon Intelligence](https://crowdstrike.com)**  
  Automated threat intelligence and malware sandbox platform integrated with endpoint telemetry to attribute adversaries and generate actionable IOCs.

- **[Flashpoint](https://flashpoint.io)**  
  Threat data and intelligence platform specializing in illicit dark-web communities, compromised credentials, ransomware leaks, and fraud monitoring.

- **[Anomali](https://anomali.com)**  
  AI-powered security operations and Threat Intelligence Platform (TIP) aggregating global threat feeds for automated SIEM/SOAR correlation.

- **[ThreatConnect](https://threatconnect.com)**  
  Threat intelligence operations (TI Ops) and cyber risk quantification platform uniting CTI management, orchestration, and MITRE ATT&CK mapping.

- **[VirusTotal](https://virustotal.com)**  
  Crowdsourced file, URL, domain, and IP analysis platform aggregating 70+ antivirus scanners, behavioral sandboxes, and relationship graphs.

- **[GreyNoise](https://greynoise.io)**  
  Internet-wide sensor network that identifies opportunistic mass-scanners and benign crawlers to filter out SOC alert noise and spot targeted attacks.

- **[Shodan](https://shodan.io)**  
  Search engine for Internet-connected devices, exposed services, ICS/SCADA systems, SSL certificates, and external attack surface vulnerabilities.


## Open-Source GitHub Projects

- **[MISP (Malware Information Sharing Platform)](https://github.com)**  
  Industry-standard open-source Threat Intelligence Platform (TIP) for storing, correlating, and sharing structured IOCs, threat events, and STIX/TAXII feeds.

- **[OpenCTI (Open Cyber Threat Intelligence)](https://github.com)**  
  Modern open-source CTI platform built on a STIX 2.1 knowledge graph to structure, link, and visualize technical indicators, threat actors, and MITRE ATT&CK TTPs.

- **[Yeti (Your Everyday Threat Intelligence)](https://github.com)**  
  Open-source threat intelligence repository designed to organize observables, TTPs, and forensic artifacts with automated enrichment plugins.

- **[IntelOwl](https://github.com)**  
  Open-source threat intelligence and OSINT orchestration solution that queries 150+ external analyzers and malware tools via a single API call.

- **[SpiderFoot](https://github.com)**  
  Automated open-source OSINT reconnaissance tool integrating 200+ data sources to map domains, IPs, leaks, threat feeds, and attack surfaces.

- **[theHarvester](https://github.com)**  
  Classic open-source OSINT gathering tool for enumerating emails, subdomains, hosts, employee names, and open ports from public intelligence sources.

- **[OWASP Amass](https://github.com)**  
  In-depth open-source attack surface mapping and asset discovery framework combining active DNS enumeration with passive threat intelligence APIs.

- **[Nuclei](https://github.com)**  
  Fast, customizable open-source vulnerability and threat-hunting scanner powered by community YAML templates for newly disclosed CVEs and misconfigurations.

- **[CAPEv2 (Malware Sandbox)](https://github.com)**  
  Leading open-source automated malware analysis sandbox (fork of Cuckoo) specializing in payload extraction, YARA matching, and behavioral tracing.

- **[Cuckoo Sandbox](https://github.com)**  
  Pioneering open-source automated malware analysis system that detonates suspicious files and URLs in isolated environments to capture API calls and network traffic.

- **[YARA / YARA-X](https://github.com)**  
  VirusTotal's official Rust-based pattern-matching engine enabling malware researchers to classify and hunt binary and text samples using custom rules.

- **[Sigma](https://github.com)**  
  Generic, open-source signature format for SIEM systems allowing threat researchers to share vendor-agnostic detection rules mapped to MITRE ATT&CK.

- **[MITRE ATT&CK (STIX Data)](https://github.com)**  
  Globally accessible open knowledge base of adversary tactics and techniques maintained in machine-readable STIX 2.0/2.1 format.

- **[Caldera (MITRE)](https://github.com)**  
  Open-source automated adversary emulation and cyber-research framework built on MITRE ATT&CK for testing detection engineering coverage.

- **[Atomic Red Team](https://github.com)**  
  Open-source library of small, portable detection tests mapped directly to MITRE ATT&CK techniques for validating threat intelligence detections.

- **[Velociraptor](https://github.com)**  
  Advanced open-source endpoint visibility, digital forensics, and threat-hunting platform using VQL queries to sweep fleets for IOCs at scale.

- **[Suricata](https://github.com)**  
  High-performance open-source network IDS, IPS, and NSM engine capable of inspecting live traffic against Emerging Threats and custom IOC rulesets.

- **[Zeek](https://github.com)**  
  Powerful open-source network security monitoring framework that turns wire traffic into structured transaction logs for deep threat hunting.

- **[ail-framework](https://github.com)**  
  Open-source modular analysis framework designed to collect, crawl, and analyze unstructured information leaks from dark-web Tor sites, pastes, and chat channels.

- **[Maltrail](https://github.com)**  
  Lightweight open-source malicious traffic detection system leveraging publicly available blacklists, static trails, and heuristic sensor analysis.

### Additional Strong Open-Source Options

- **[Ghidra](https://github.com)** for the NSA's open-source software reverse engineering (SRE) suite and decompiler for deep malware research.
- **[FLOSS (FLARE Obfuscated String Solver)](https://github.com)** for Mandiant's open-source tool to automatically extract obfuscated strings from malware binaries.
- **[CyberChef](https://github.com)** for GCHQ's open-source "Cyber Swiss Army Knife" web app used to decode, decrypt, and carve threat artifacts.
- **[CrowdSec](https://github.com)** for collaborative, open-source behavior detection and crowdsourced IP threat intelligence blocking.
- **[TheHive](https://github.com)** for scalable security incident response tightly integrated with MISP and Cortex observables analysis.

**Frameworks for building custom systems**: Combine **OpenCTI** or **MISP** (STIX 2.1 threat intelligence & IOC repository), **IntelOwl + SpiderFoot** (automated OSINT & observable enrichment), **CAPEv2 + YARA-X + Ghidra** (malware detonation & reverse engineering), and **Sigma + Velociraptor** (detection rules & fleet-wide IOC hunting) for a complete open-source Threat Intelligence & Research lab.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Threat intelligence research, active scanning, and malware analysis must only be conducted within authorized environments, legal boundaries, and responsible disclosure frameworks.

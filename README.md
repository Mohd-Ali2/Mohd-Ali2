# Mohammad Ali

**Entry-Level SOC Analyst (L1) | Blue Team | Security Operations**

Hyderabad, India

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mohdali07/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:mohd.ali77f@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Mohd-Ali2)
[![TryHackMe](https://img.shields.io/badge/TryHackMe-212C42?style=flat-square&logo=tryhackme&logoColor=white)](https://tryhackme.com/p/chan4o)

---

## About

I am focused on blue-team security operations, with a particular interest in SIEM investigations, endpoint activity, phishing analysis, and network traffic analysis.

Most of my practical work takes place in self-built lab environments and hands-on investigation exercises. I use these to practise the work expected of an entry-level SOC analyst: reviewing alerts, examining relevant evidence, validating suspicious activity, reaching a defensible conclusion, and documenting appropriate response actions.

The projects below are self-directed lab work and training investigations, not production SOC experience. I have included the investigation process and supporting evidence in each repository so the work can be reviewed directly.

## Selected Projects

### [Splunk Enterprise SOC Home Lab](https://github.com/Mohd-Ali2/SplunkEnterprise-HomeLab)

Designed and configured a multi-system SIEM lab using Splunk Enterprise, Universal Forwarder, Sysmon, Windows 11, Linux, and Kali Linux.

Used the environment to simulate and investigate seven security scenarios, including SSH and SMB brute-force activity, encoded PowerShell execution, suspicious account creation, login activity following repeated failures, and Linux cron-based persistence.

**Investigation work:**
- Developed seven SPL detections mapped to MITRE ATT&CK.
- Investigated the resulting events and reviewed supporting log evidence.
- Produced seven incident reports covering findings, evidence, response actions, and conclusions.
- Built a Splunk dashboard to provide visibility into the lab activity.

**Technologies:**

![Splunk](https://img.shields.io/badge/Splunk-000000?style=flat-square&logo=splunk&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-0078D6?style=flat-square&logo=windows&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![MITRE ATT&CK](https://img.shields.io/badge/MITRE%20ATT%26CK-003B5C?style=flat-square&logo=mitre&logoColor=white)

### [Phishing Email Investigation](https://github.com/Mohd-Ali2/phishing-email-investigation)

Investigated three `.eml` samples, consisting of two phishing emails and one benign email, to assess their legitimacy and identify indicators of compromise.

The analysis covered email headers, SPF/DKIM/DMARC results, sender and domain inconsistencies, and suspicious URLs. Extracted indicators were reviewed using VirusTotal and URLScan.

The investigation includes a verdict for each sample and practical response recommendations, including blocking guidance and follow-up checks in proxy logs to identify other potentially affected recipients.

**Technologies:**

![VirusTotal](https://img.shields.io/badge/VirusTotal-394EFF?style=flat-square&logo=virustotal&logoColor=white)
![Email](https://img.shields.io/badge/Email%20Security-555555?style=flat-square&logo=minutemailer&logoColor=white)

### [Wireshark Network Traffic Investigation](https://github.com/Mohd-Ali2/wireshark-network-traffic-investigation)

Analysed a malware-related PCAP from Malware-Traffic-Analysis.net involving a Word document infection.

Used DHCP and Kerberos traffic to establish host context, then examined DNS and HTTP activity to understand suspicious outbound communication. Extracted relevant indicators, reconstructed the activity timeline, and documented the findings in an incident report.

**Technologies:**

![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=flat-square&logo=wireshark&logoColor=white)
![Network Analysis](https://img.shields.io/badge/Network%20Forensics-444444?style=flat-square)

---

## Technical Focus

**Security Monitoring & Detection**

![Splunk](https://img.shields.io/badge/Splunk-000000?style=flat-square&logo=splunk&logoColor=white)
![Sysmon](https://img.shields.io/badge/Sysmon-0078D6?style=flat-square&logo=windows&logoColor=white)
![MITRE ATT&CK](https://img.shields.io/badge/MITRE%20ATT%26CK-003B5C?style=flat-square&logo=mitre&logoColor=white)

- Splunk Enterprise and Search Processing Language (SPL)
- Windows Event Logs and Sysmon
- MITRE ATT&CK mapping
- Alert investigation and evidence validation

**Network & Email Investigation**

![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=flat-square&logo=wireshark&logoColor=white)
![VirusTotal](https://img.shields.io/badge/VirusTotal-394EFF?style=flat-square&logo=virustotal&logoColor=white)

- Wireshark and PCAP analysis
- DNS and HTTP traffic analysis
- Email header and authentication analysis
- IOC extraction and enrichment

**Systems & Scripting**

![Windows](https://img.shields.io/badge/Windows-0078D6?style=flat-square&logo=windows&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)

- Windows and Linux administration basics
- Python, PowerShell, and Bash scripting

## Certifications

- **CompTIA Security+** — In Progress
- **Microsoft SC-200: Security Operations Analyst** — In Progress

## Ongoing Practice

- [TryHackMe](https://tryhackme.com/p/chan4o) — SOC Level 1 and Cyber Defense learning paths.
- [CyberDefenders](https://cyberdefenders.org/) — Blue-team investigation labs covering phishing, endpoint analysis, and network forensics.

I use these platforms to work through practical scenarios and strengthen my investigation skills beyond the projects documented here.

---

## Opportunities

Currently seeking **entry-level SOC Analyst (L1), MDR Analyst, and Security Operations Trainee** opportunities.

Based in Hyderabad, India. Open to opportunities in Mumbai, Pune, Hyderabad, Chennai, and Delhi NCR, with relocation flexibility.

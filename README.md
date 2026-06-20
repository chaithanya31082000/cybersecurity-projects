# Cybersecurity Projects Portfolio

**Chaithanya Thota**  
**MSc Cybersecurity Student at Brandenburgische Technische Universität Cottbus-Senftenberg — Germany | Google Cybersecurity Certified |ISTQB Foundation level certified| 3 Years Work Experience in Quality Assurance Testing**

---

## About This Repository

This repository contains hands-on cybersecurity projects completed independently 
alongside my Masters degree. Each project uses real tools and real-world scenarios 
to build practical skills beyond the classroom.

---

## Projects

### Project 1 — Phishing Email Analysis
**Status:** Completed — June 2026  
**File:** phishing_analysis_report_updated.pdf

Analyzed a live phishing campaign targeting Ledger cryptocurrency wallet users.
Identified a zero-day phishing site, analyzed attacker infrastructure, and 
documented the full findings in a threat intelligence report.

**Tools used:**  
- [PhishTank](https://phishtank.org) — Community phishing verification database  
- [VirusTotal](https://virustotal.com) — Multi-engine malware and URL scanner  
- [URLVoid](https://urlvoid.com) — Domain reputation checker  
- [DomainTools WHOIS](https://whois.domaintools.com) — Domain ownership lookup

---
### Project 2 — Network Traffic Analysis with Wireshark
**Status:** Completed — June 2026  
**File:** [network_traffic_analysis_report.pdf](./network_traffic_analysis_report.pdf)

Built a two-machine virtual lab (Kali Linux + Ubuntu Server) and used Wireshark 
to capture and analyze live network traffic. Captured ICMP, ARP, DHCP and TCP 
traffic, ran an Nmap port scan, and analyzed 2,000+ packets to identify traffic 
patterns that real SOC analysts look for daily.

**Tools used:**  
- [Wireshark](https://wireshark.org) — Network packet capture and analysis  
- [Nmap](https://nmap.org) — Network and port scanner  
- [VirtualBox](https://virtualbox.org) — Virtual machine platform  
- Kali Linux + Ubuntu Server 24.04 — Lab environment

---
### Project 3 — Password Hashing & Cracking with Hashcat

**Status:** Completed — June 2026
**File:** Project3_Password_Hashing_Cracking_Hashcat.pdf

Built a two-machine attack/target lab (Kali Linux + Ubuntu Server) and used Hashcat
to crack password hashes using four different techniques — dictionary, rule-based,
mask/brute-force, and a real Linux system password pulled from /etc/shadow.
Measured and compared cracking speeds across MD5 and SHA-512crypt (45,823 H/s vs.
733 H/s, a ~62x difference), and discovered that Hashcat 7.1.2 doesn't yet support
yescrypt, Ubuntu's modern default password hashing scheme.

**Tools used**:
- [Hashcat](https://hashcat.net/) — GPU/CPU-accelerated password recovery tool
- [rockyou.txt](https://github.com/danielmiessler/SecLists) — 14.3M-entry breach wordlist
- VirtualBox — Virtual machine platform
- Kali Linux 2026.1 + Ubuntu Server 24.04.4 LTS — Lab environment
---
## Skills Demonstrated

- Threat Intelligence Analysis
- Phishing Detection & IOC Documentation
- Network Packet Capture & Analysis
- Port Scanning & Network Reconnaissance
- Linux / Kali Linux
- Wireshark | Nmap | VirusTotal | URLVoid | PhishTank | DomainTools

---
## Connect With Me

[LinkedIn](www.linkedin.com/in/chaithanya-thota-31b79a182).

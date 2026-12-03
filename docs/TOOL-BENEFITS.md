# Tool benefits guide

What each of the **215 tools** in hackingtool is for, and how it helps a team
during **authorized** security testing (systems you own or have written permission to assess).

This is a capability map — not a how-to for attacks. For install/run details see [TOOLS.md](TOOLS.md) and [HOW-TO-USE.md](HOW-TO-USE.md).

## Category map

| Category | Tools | Team benefit |
|---|---:|---|
| Anonymously Hiding Tools | 5 | OpSec for testers—route or obscure engagement traffic when the rules of engagement require it. |
| Information gathering tools | 26 | Front door of every assessment: discover hosts, services, and public intel before deeper testing. |
| Wordlist Generator | 8 | Better password and content discovery lists → fewer blind guesses, faster wins on weak creds. |
| Wireless attack tools | 17 | Validate Wi‑Fi/WPA/WPS posture of networks you own or are hired to test. |
| SQL Injection Tools | 7 | Prove whether apps properly parameterize queries—high-impact web finding class. |
| Phishing attack tools | 13 | Run authorized awareness tests and measure click/credential-submit rates. |
| Web Attack tools | 23 | Core web app testing: crawl, fuzz, scan, fingerprint, and proxy traffic. |
| Post exploitation tools | 15 | Demonstrate business impact after access—priv-esc, pivoting, credential reuse. |
| Forensic tools | 12 | Blue-team/DFIR side: recover artifacts, analyze malware, and preserve evidence. |
| Payload creation tools | 6 | Generate controlled payloads for red-team exercises and detection testing. |
| Exploit framework | 6 | Structured exploitation against known vulns—confirm severity with proof, not theory. |
| Reverse engineering tools | 10 | Understand unknown binaries/APKs—malware analysis, mobile review, CTF. |
| DDOS Attack Tools | 7 | Only for contracted resilience/load tests; measures how services fail under pressure. |
| Remote Administrator Tools (RAT) | 4 | Simulates adversary C2/remote access so defenders can tune detections. |
| XSS Attack Tools | 6 | Find and verify cross-site scripting so apps harden encoding and CSP. |
| Steganography Tools | 10 | DFIR/CTF: detect covert channels and hidden payloads in media. |
| Active Directory Tools | 10 | Identity is the real perimeter—map paths to Domain Admin before attackers do. |
| Cloud Security Tools | 7 | Catch IAM/storage/K8s misconfigs that cause most cloud breaches. |
| Mobile Security Tools | 6 | Static/dynamic mobile app review for insecure storage, crypto, and runtime issues. |
| Other tools | 10 | Cross-cutting utilities (OSINT, encoding, helpers) that fill gaps between categories. |
| Password / Hash Cracking | 7 | Measure password policy effectiveness against real cracking capability. |

## Anonymously Hiding Tools

*OpSec for testers—route or obscure engagement traffic when the rules of engagement require it.*

| Tool | What it is | Benefit |
|---|---|---|
| Anonymously Surf | It automatically overwrites the RAM when the system shuts down and also changes your IP address. | Separates tester identity from engagement traffic when required. Routes traffic for OpSec or to reach segmented networks you may access. |
| Multitor | How to stay in multi places at the same time. | Separates tester identity from engagement traffic when required. Routes traffic for OpSec or to reach segmented networks you may access. |
| Tor + torsocks (SOCKS anonymity proxy) | The Tor daemon plus torsocks, which transparently pushes any single command through Tor's SOCKS proxy (default 127.0.0.1:9050). | Separates tester identity from engagement traffic when required. Routes traffic for OpSec or to reach segmented networks you may access. |
| proxychains-ng (chain traffic through proxies/Tor) | Forces a program's TCP connections through a chain of SOCKS/HTTP proxies (or Tor) defined in proxychains4.conf. | Separates tester identity from engagement traffic when required. Routes traffic for OpSec or to reach segmented networks you may access. |
| Whonix — Anonymity & Tor OpSec (docs) | Practical, tool-agnostic guidance on staying anonymous with Tor: leak vectors, DNS/UDP pitfalls, and what Tor does and does not protect. | Separates tester identity from engagement traffic when required. Learning/reference material that speeds research. |

## Information gathering tools

*Front door of every assessment: discover hosts, services, and public intel before deeper testing.*

| Tool | What it is | Benefit |
|---|---|---|
| Network Map (nmap) | Free and open source utility for network discovery and security auditing | Finds open services and known weaknesses faster than manual checks. Shows which ports/services are reachable on authorized hosts. |
| Port scanning | Interactive nmap wrapper for OS detection-style scans against a single target IP. | Shows which ports/services are reachable on authorized hosts. Finds open services and known weaknesses faster than manual checks. |
| Host to IP | Resolves a hostname to its IP address for quick recon. | Maps what’s exposed so you can prioritize what to test. Clarifies DNS records and naming that shape the environment. |
| RED HAWK (All In One Scanning) | All in one tool for Information Gathering and Vulnerability Scanning. | Helps assess web apps and HTTP services under scope. Maps what’s exposed so you can prioritize what to test. |
| ReconSpider(For All Scanning) | ReconSpider is most Advanced Open Source Intelligence (OSINT) Framework for scanning IP Address, Emails, Websites, Organizations and find out information from different sources. | Builds a public footprint without touching the target systems. Maps what’s exposed so you can prioritize what to test. |
| IsItDown (Check Website Down/Up) | Check Website Is Online or Not | Maps what’s exposed so you can prioritize what to test. Hosted utility you can open without a local install. |
| SecretFinder (like API & etc) | SecretFinder - A python script for find sensitive data like apikeys, accesstoken, authorizations, jwt,..etc and search anything on javascript files. Usage: python SecretFinder.py -h | Helps assess web apps and HTTP services under scope. Maps what’s exposed so you can prioritize what to test. |
| Port Scanner - rang3r | rang3r is a python script which scans in multi thread all alive hosts within your range that you specify. | Shows which ports/services are reachable on authorized hosts. Finds open services and known weaknesses faster than manual checks. |
| Breacher | An advanced multithreaded admin panel finder written in python. | Helps assess web apps and HTTP services under scope. Maps what’s exposed so you can prioritize what to test. |
| theHarvester (OSINT) | Gather emails, names, subdomains, IPs and URLs from public sources. Usage: theHarvester -d example.com -b all | Builds a public footprint without touching the target systems. Email-centric discovery for OSINT and phishing simulations. |
| Amass (Attack Surface Mapping) | In-depth subdomain enumeration and attack surface mapping. Usage: amass enum -d example.com | Expands the attack surface by discovering related hostnames. Maps what’s exposed so you can prioritize what to test. |
| Masscan (Fast Port Scanner) | Fastest internet port scanner — 10 million packets/sec. Usage: masscan -p1-65535 <IP> --rate=1000 | Shows which ports/services are reachable on authorized hosts. Finds open services and known weaknesses faster than manual checks. |
| RustScan (Modern Port Scanner) | Scans all 65k ports in 3 seconds, passes results to nmap automatically. Usage: rustscan -a <IP> -- -sV | Shows which ports/services are reachable on authorized hosts. Finds open services and known weaknesses faster than manual checks. |
| Holehe (Email → Social Accounts) | Check if an email address is registered on 120+ websites. Usage: holehe user@example.com | Builds a public footprint without touching the target systems. Email-centric discovery for OSINT and phishing simulations. |
| Maigret (Username OSINT) | Collect a dossier on a person by username across 3000+ sites. Usage: maigret <username> | Builds a public footprint without touching the target systems. Maps what’s exposed so you can prioritize what to test. |
| httpx (HTTP Toolkit) | Fast multi-purpose HTTP probing tool. Usage: httpx -l urls.txt -status-code -title -tech-detect | Helps assess web apps and HTTP services under scope. Maps what’s exposed so you can prioritize what to test. |
| SpiderFoot (OSINT Automation) | Automates OSINT collection for threat intelligence and attack surface mapping. | Builds a public footprint without touching the target systems. Maps what’s exposed so you can prioritize what to test. |
| Subfinder (Subdomain Enumeration) | Fast passive subdomain enumeration using multiple sources. | Expands the attack surface by discovering related hostnames. Maps what’s exposed so you can prioritize what to test. |
| TruffleHog (Secret Scanner) | Find, verify, and analyze leaked credentials across git repos, S3 buckets, filesystems. | Finds leaked secrets in repos before attackers do. Tests password hygiene and credential exposure risks. |
| Gitleaks (Git Secret Scanner) | Fast secret scanner for git repos — detects hardcoded passwords, API keys, tokens. | Finds leaked secrets in repos before attackers do. Tests password hygiene and credential exposure risks. |
| naabu (fast port scanner) | SYN/CONNECT port scanner built for reliability and speed; pipes cleanly into nmap/httpx. | Shows which ports/services are reachable on authorized hosts. Maps what’s exposed so you can prioritize what to test. |
| dnsx (DNS toolkit) | Fast, multi-purpose DNS toolkit for resolving and probing records from a list. | Clarifies DNS records and naming that shape the environment. Maps what’s exposed so you can prioritize what to test. |
| reconFTW (Automated Recon) | Chains the best-of-breed recon tools (subdomain enum, web probing, takeovers, port + vuln checks) into one automated pipeline against a domain. | Maps what’s exposed so you can prioritize what to test. Builds a public footprint without touching the target systems. |
| gowitness (Web Screenshots) | Single-binary web screenshotter (headless Chrome) — grab thumbnails of many hosts at once and browse them in a built-in report UI. Great for triaging a big host list. | Helps assess web apps and HTTP services under scope. Maps what’s exposed so you can prioritize what to test. |
| EyeWitness (Web Screenshots + Headers) | Screenshots websites, grabs server headers and flags likely default credentials — turns a host list into a skimmable HTML report. Reads nmap XML directly. | Helps assess web apps and HTTP services under scope. Maps what’s exposed so you can prioritize what to test. |
| Sn1per (Attack Surface Scanner) | All-in-one automated recon + vulnerability scanner that chains many tools into scan "modes" (normal/stealth/web/discover) and collects everything into workspaces. | Finds open services and known weaknesses faster than manual checks. Maps what’s exposed so you can prioritize what to test. |

## Wordlist Generator

*Better password and content discovery lists → fewer blind guesses, faster wins on weak creds.*

| Tool | What it is | Benefit |
|---|---|---|
| Cupp | Common User Passwords Profiler — generates personalized wordlists based on target info. | Builds realistic candidate lists tailored to the target. Validates whether weak passwords would fail real-world pressure. |
| Hashcat (Password Cracker) | World's fastest GPU/CPU password recovery tool — supports 300+ hash types. Usage: hashcat -m 0 -a 0 hashes.txt wordlist.txt | Recovers plaintext from captured hashes in lab/engagement scope. Validates whether weak passwords would fail real-world pressure. |
| John the Ripper | Open-source password security auditing and recovery tool. Usage: john --wordlist=wordlist.txt hashfile | Recovers plaintext from captured hashes in lab/engagement scope. Validates whether weak passwords would fail real-world pressure. |
| haiti (Hash Type Identifier) | Identify hash types — supports 300+ algorithms. Usage: haiti <hash> | Recovers plaintext from captured hashes in lab/engagement scope. Quick enrichment of emails, hashes, usernames, or hosts. |
| crunch (Wordlist Generator) | Generates wordlists from a character set and length range, with pattern and charset control — the standard offline candidate-list generator. | Builds realistic candidate lists tailored to the target. Stress-tests authentication strength within authorized limits. |
| CeWL (Custom Word List) | Spiders a target website and builds a custom wordlist from the words it finds — great for organization-specific password/username candidates. | Builds realistic candidate lists tailored to the target. Builds a public footprint without touching the target systems. |
| SecLists (Wordlist Collection) | The definitive curated collection of security wordlists — usernames, passwords, URLs, fuzzing payloads and more, used by nearly every web/CTF workflow. | Builds realistic candidate lists tailored to the target. Learning/reference material that speeds research. |
| Kali wordlists package (rockyou etc.) | The `wordlists` apt package ships staples like rockyou.txt under /usr/share/wordlists — the default starting point for password attacks on Kali/Debian. | Builds realistic candidate lists tailored to the target. Learning/reference material that speeds research. |

## Wireless attack tools

*Validate Wi‑Fi/WPA/WPS posture of networks you own or are hired to test.*

| Tool | What it is | Benefit |
|---|---|---|
| WiFi-Pumpkin | The WiFi-Pumpkin is a rogue AP framework to easily create fake networks while forwarding legitimate traffic to and from the unsuspecting target. | Assesses Wi‑Fi/BLE posture of networks you are allowed to test. Checks whether traffic can be intercepted in controlled lab scenarios. |
| pixiewps | Pixiewps is a tool written in C used to bruteforce offline the WPS pin exploiting the low or non-existing entropy of some Access Points (pixie dust attack). | Assesses Wi‑Fi/BLE posture of networks you are allowed to test. Stress-tests authentication strength within authorized limits. |
| Bluetooth Honeypot GUI Framework | You need at least 1 bluetooth receiver. Install libbluetooth-dev (Ubuntu) / bluez-libs-devel (Fedora) / bluez-devel (openSUSE). | Assesses Wi‑Fi/BLE posture of networks you are allowed to test. Observes traffic patterns on networks you control. |
| Fluxion | Fluxion is a remake of linset by vk496 with enhanced functionality. | Assesses Wi‑Fi/BLE posture of networks you are allowed to test. Measures user resilience with authorized awareness simulations. |
| Wifiphisher | Wifiphisher is a rogue Access Point framework for conducting red team engagements or Wi-Fi security testing. Easily achieve man-in-the-middle position against wireless clients by performing targeted Wi-Fi association att | Assesses Wi‑Fi/BLE posture of networks you are allowed to test. Measures user resilience with authorized awareness simulations. |
| Wifite | Wifite is an automated wireless attack tool. | Assesses Wi‑Fi/BLE posture of networks you are allowed to test. Validates whether weak passwords would fail real-world pressure. |
| Howmanypeople | Count the number of people around you by monitoring wifi signals. [@] WIFI ADAPTER REQUIRED [*] It may be illegal to monitor networks for MAC addresses on networks you do not own. | Assesses Wi‑Fi/BLE posture of networks you are allowed to test. Observes traffic patterns on networks you control. |
| Airgeddon (Wireless Attack Suite) | Multi-use bash script for auditing wireless networks. Covers WPA/WPA2, WEP, WPS, PMKID, evil twin, handshake capture and more. | Assesses Wi‑Fi/BLE posture of networks you are allowed to test. Validates whether weak passwords would fail real-world pressure. |
| hcxdumptool (PMKID Capture) | Capture packets and PMKID hashes from WLAN devices. Usage: hcxdumptool -i <iface> -o capture.pcapng --enable_status=1 | Assesses Wi‑Fi/BLE posture of networks you are allowed to test. Observes traffic patterns on networks you control. |
| hcxtools (PMKID/Hash Conversion) | Convert captured WLAN packets to hashcat/JtR-compatible format. Usage: hcxpcapngtool -o hashes.txt capture.pcapng | Assesses Wi‑Fi/BLE posture of networks you are allowed to test. Recovers plaintext from captured hashes in lab/engagement scope. |
| Bettercap (Network/WiFi/BLE MITM) | Swiss army knife for WiFi, BLE, HID, and Ethernet network recon and MITM attacks. | Assesses Wi‑Fi/BLE posture of networks you are allowed to test. Checks whether traffic can be intercepted in controlled lab scenarios. |
| aircrack-ng (WiFi security suite) | The core WiFi auditing suite — airmon-ng (monitor mode), airodump-ng (capture), aireplay-ng (deauth/injection), aircrack-ng (WEP/WPA cracking). | Assesses Wi‑Fi/BLE posture of networks you are allowed to test. Validates whether weak passwords would fail real-world pressure. |
| Kismet (wireless detector / WIDS) | Passive wireless detector, sniffer, and intrusion-detection system — maps APs/clients across WiFi/Bluetooth without transmitting. Ideal for blue-team monitoring and recon. | Assesses Wi‑Fi/BLE posture of networks you are allowed to test. Observes traffic patterns on networks you control. |
| Reaver (WPS PIN attack) | Brute-forces the WPS registrar PIN to recover a WPA/WPA2 passphrase; ships with wash to scan for WPS-enabled APs and supports pixie-dust mode. | Assesses Wi‑Fi/BLE posture of networks you are allowed to test. Stress-tests authentication strength within authorized limits. |
| WiGLE (wardriving map & API) | Crowd-sourced database mapping hundreds of millions of WiFi/cell networks by BSSID and location — look up an AP you're authorized to assess, or geolocate your own. | Assesses Wi‑Fi/BLE posture of networks you are allowed to test. Builds a public footprint without touching the target systems. |
| hashcat example hashes (WPA mode 22000) | Official hashcat hash-mode reference — find the right -m for WPA/PMKID (22000) and every other format when cracking captured handshakes. | Assesses Wi‑Fi/BLE posture of networks you are allowed to test. Recovers plaintext from captured hashes in lab/engagement scope. |
| Aircrack-ng: cracking WPA (tutorial) | Step-by-step official guide to capturing a handshake and cracking WPA/WPA2 with aircrack-ng — the canonical walkthrough for the whole capture-to-crack flow. | Assesses Wi‑Fi/BLE posture of networks you are allowed to test. Practice labs and courses to build skill safely. |

## SQL Injection Tools

*Prove whether apps properly parameterize queries—high-impact web finding class.*

| Tool | What it is | Benefit |
|---|---|---|
| Sqlmap tool | sqlmap is an open source penetration testing tool that automates the process of detecting and exploiting SQL injection flaws and taking over database servers. [!] python3 sqlmap.py -u [http://example.com] --batch --banne | Helps assess web apps and HTTP services under scope. Checks whether apps safely handle database queries. |
| NoSqlMap | NoSQLMap is an open source Python tool designed to audit and automate injection attacks. [*] Please install MongoDB. | Helps assess web apps and HTTP services under scope. Checks whether apps safely handle database queries. |
| Damn Small SQLi Scanner | DSSS is a fully functional SQL injection vulnerability scanner also supporting GET and POST parameters. Usage: python3 dsss.py -h \| -u [URL] | Helps assess web apps and HTTP services under scope. Checks whether apps safely handle database queries. |
| SQLScan | SQLScan is a quick web scanner to find SQL injection points. Not for educational purposes. | Helps assess web apps and HTTP services under scope. Checks whether apps safely handle database queries. |
| Ghauri (Modern SQLi Tool) | Fast, sqlmap-compatible SQL injection detection and exploitation tool that handles cases sqlmap misses (WAF/complex flows). | Helps assess web apps and HTTP services under scope. Checks whether apps safely handle database queries. |
| PortSwigger — SQL Injection Labs | Free hands-on SQLi labs + a clear cheat sheet (payloads per DBMS) from the makers of Burp Suite. | Practice labs and courses to build skill safely. Helps assess web apps and HTTP services under scope. |
| PayloadsAllTheThings — SQL Injection | Curated SQL injection payloads and bypasses per DBMS — auth bypass, error/blind/time-based, WAF evasion. | Quick technique lookup during engagements. Learning/reference material that speeds research. |

## Phishing attack tools

*Run authorized awareness tests and measure click/credential-submit rates.*

| Tool | What it is | Benefit |
|---|---|---|
| AdvPhishing | This is Advance Phishing Tool ! OTP PHISHING | Measures user resilience with authorized awareness simulations. Tests human-layer controls with pre-approved campaigns. |
| Setoolkit | The Social-Engineer Toolkit is an open-source penetration testing framework designed for social engineering. | Tests human-layer controls with pre-approved campaigns. Measures user resilience with authorized awareness simulations. |
| SocialFish | Automated Phishing Tool & Information Collector NOTE: username is 'root' and password is 'pass' | Measures user resilience with authorized awareness simulations. Tests password hygiene and credential exposure risks. |
| HiddenEye | Modern Phishing Tool With Advanced Functionality And Multiple Tunnelling Services [!] https://github.com/DarkSecDevelopers/HiddenEye | Measures user resilience with authorized awareness simulations. Tests password hygiene and credential exposure risks. |
| Evilginx3 | evilginx is a man-in-the-middle attack framework used for phishing login credentials along with session cookies, bypassing 2-factor authentication. Requires Go >= 1.18 installed. | Measures user resilience with authorized awareness simulations. Checks whether traffic can be intercepted in controlled lab scenarios. |
| SayCheese | Take webcam shots from target just by sending a malicious link | Tests human-layer controls with pre-approved campaigns. Measures user resilience with authorized awareness simulations. |
| QR Code Jacking | QR Code Jacking (Any Website) | Measures user resilience with authorized awareness simulations. Tests human-layer controls with pre-approved campaigns. |
| QRLJacking | QRLJacking — session hijacking attack vector targeting QR code based login | Measures user resilience with authorized awareness simulations. Tests human-layer controls with pre-approved campaigns. |
| Maskphish | Hide phishing URL under a normal looking URL (google.com or facebook.com) | Measures user resilience with authorized awareness simulations. Tests human-layer controls with pre-approved campaigns. |
| dnstwist | Domain name permutation engine for detecting typosquatting, phishing and brand impersonation | Builds a public footprint without touching the target systems. Clarifies DNS records and naming that shape the environment. |
| GoPhish (Phishing Simulation) | The standard open-source phishing-simulation platform for authorized awareness campaigns: web admin UI + REST API to build email templates, landing pages, sending profiles and track opens/clicks/submits. | Measures user resilience with authorized awareness simulations. Tests human-layer controls with pre-approved campaigns. |
| GoPhish Documentation | Official GoPhish docs — install, config.json, building campaigns/templates/landing-pages and the REST API for scripted phishing simulations. | Measures user resilience with authorized awareness simulations. Learning/reference material that speeds research. |
| MITRE ATT&CK — Phishing (T1566) | ATT&CK technique reference for phishing (spearphishing attachment/link/service) — adversary procedures, detections and mitigations to model and defend against in engagements. | Measures user resilience with authorized awareness simulations. Tests human-layer controls with pre-approved campaigns. |

## Web Attack tools

*Core web app testing: crawl, fuzz, scan, fingerprint, and proxy traffic.*

| Tool | What it is | Benefit |
|---|---|---|
| Skipfish | Skipfish – Fully automated, active web application security reconnaissance tool Usage: skipfish -o [FolderName] targetip/site | Helps assess web apps and HTTP services under scope. Surfaces known vulnerabilities for remediation planning. |
| SubDomain Finder | Sublist3r is a python tool designed to enumerate subdomains of websites using OSINT Usage: [1] python3 sublist3r.py -d example.com [2] python3 sublist3r.py -d example.com -p 80,443 | Expands the attack surface by discovering related hostnames. Maps what’s exposed so you can prioritize what to test. |
| Sub-Domain TakeOver | Sub-domain takeover vulnerability occur when a sub-domain (subdomain.example.com) is pointing to a service (e.g: GitHub, AWS/S3,..) that has been removed or deleted. Usage:python3 takeover.py -d www.domain.com -v | Expands the attack surface by discovering related hostnames. Helps assess web apps and HTTP services under scope. |
| Dirb | DIRB is a Web Content Scanner. It looks for existing (and/or hidden) Web Objects. It basically works by launching a dictionary based attack against a web server and analyzing the response. | Helps assess web apps and HTTP services under scope. Inventory of users, paths, shares, or configs you need for testing. |
| Nuclei (Vulnerability Scanner) | Fast, template-based vulnerability scanner used by 50k+ security teams. Usage: nuclei -u https://example.com | Helps assess web apps and HTTP services under scope. Surfaces known vulnerabilities for remediation planning. |
| ffuf (Web Fuzzer) | Fast web fuzzer — content discovery, parameter fuzzing, vhost discovery. Usage: ffuf -w wordlist.txt -u https://example.com/FUZZ | Helps assess web apps and HTTP services under scope. Discovers hidden paths/parameters that scanners miss. |
| Feroxbuster (Directory Brute Force) | Fast, recursive content discovery tool written in Rust. Usage: feroxbuster -u https://example.com -w wordlist.txt | Helps assess web apps and HTTP services under scope. Inventory of users, paths, shares, or configs you need for testing. |
| Nikto (Web Server Scanner) | Scan web servers for dangerous files, outdated software, misconfigurations. Usage: nikto -h https://example.com | Helps assess web apps and HTTP services under scope. Surfaces known vulnerabilities for remediation planning. |
| wafw00f (WAF Detector) | Fingerprint and identify Web Application Firewalls (WAF). Usage: wafw00f https://example.com | Helps assess web apps and HTTP services under scope. Identifies tech stacks so testing is accurate and efficient. |
| Katana (Web Crawler) | Next-generation crawling and spidering framework from ProjectDiscovery. Usage: katana -u https://example.com | Helps assess web apps and HTTP services under scope. Walks sites to collect links and endpoints for later testing. |
| Gobuster (Dir/DNS/Vhost Brute Force) | Directory/file, DNS, and vhost brute-forcing tool written in Go. | Helps assess web apps and HTTP services under scope. Inventory of users, paths, shares, or configs you need for testing. |
| Dirsearch (Web Path Discovery) | Web path brute-forcing tool for discovering directories and files on web servers. | Helps assess web apps and HTTP services under scope. Inventory of users, paths, shares, or configs you need for testing. |
| OWASP ZAP (Web App Scanner) | Full-featured web application security scanner — proxy, spider, fuzzer, scanner. | Helps assess web apps and HTTP services under scope. Surfaces known vulnerabilities for remediation planning. |
| testssl.sh (TLS/SSL Checker) | Check TLS/SSL ciphers, protocols, and cryptographic flaws on any port. | Helps assess web apps and HTTP services under scope. Finds open services and known weaknesses faster than manual checks. |
| Arjun (HTTP Parameter Discovery) | HTTP parameter discovery suite that finds hidden GET/POST parameters. | Helps assess web apps and HTTP services under scope. Discovers hidden paths/parameters that scanners miss. |
| Caido (Web Security Auditing) | Lightweight, modern web security auditing toolkit — Burp Suite alternative written in Rust. | Helps assess web apps and HTTP services under scope. Finds open services and known weaknesses faster than manual checks. |
| mitmproxy (Intercepting Proxy) | Interactive TLS-capable intercepting HTTP proxy for pentesters and developers. | Helps assess web apps and HTTP services under scope. Checks whether traffic can be intercepted in controlled lab scenarios. |
| WhatWeb (Web Fingerprinter) | Identifies web technologies — CMS, frameworks, servers, JS libs — via 1800+ plugins. | Helps assess web apps and HTTP services under scope. Identifies tech stacks so testing is accurate and efficient. |
| WPScan (WordPress Scanner) | Black-box WordPress security scanner — enumerates users, plugins, themes and known CVEs. | Helps assess web apps and HTTP services under scope. Surfaces known vulnerabilities for remediation planning. |
| PortSwigger Web Security Academy | Free, hands-on labs + guides for every major web vuln class, from the makers of Burp Suite. | Practice labs and courses to build skill safely. Helps assess web apps and HTTP services under scope. |
| PayloadsAllTheThings | Massive repo of payloads and bypass techniques for web attacks — SQLi, XSS, SSTI, SSRF, upload, and more. | Quick technique lookup during engagements. Learning/reference material that speeds research. |
| HackTricks | Go-to pentest wiki: methodology and copy-paste commands for web, network, cloud and privilege escalation. | Quick technique lookup during engagements. Learning/reference material that speeds research. |
| revshells.com (Reverse Shell Generator) | Pick shell type/IP/port and it generates the exact bash/python/nc/powershell one-liner (and a listener). | Validates egress controls and host monitoring for callbacks. Quick technique lookup during engagements. |

## Post exploitation tools

*Demonstrate business impact after access—priv-esc, pivoting, credential reuse.*

| Tool | What it is | Benefit |
|---|---|---|
| pwncat-cs (Reverse Shell Handler) | Post-exploitation platform — manages reverse/bind shells with automation. Handles file upload/download, persistence, privilege escalation. Usage: pwncat-cs -lp 4444 | Shows impact after initial access—what an attacker could reach. Validates egress controls and host monitoring for callbacks. |
| Sliver (C2 Framework) | Cross-platform adversary emulation/red team C2 framework — mTLS, HTTP(S), DNS, WireGuard. | Practices command-and-control detection and response scenarios. Shows impact after initial access—what an attacker could reach. |
| PEASS-ng — LinPEAS/WinPEAS (Priv Esc) | Privilege escalation enumeration scripts for Linux and Windows. | Finds paths from low privilege to admin on systems in scope. Shows impact after initial access—what an attacker could reach. |
| Ligolo-ng (Tunneling/Pivoting) | Advanced tunneling/pivoting tool using TUN interfaces — no SOCKS needed. | Routes traffic for OpSec or to reach segmented networks you may access. Tests how far a foothold can spread inside the network. |
| Chisel (HTTP Tunnel) | Fast TCP/UDP tunnel over HTTP, secured via SSH — pivoting and port forwarding. | Routes traffic for OpSec or to reach segmented networks you may access. Tests how far a foothold can spread inside the network. |
| Evil-WinRM (Windows Remote Shell) | Ultimate WinRM shell for hacking/pentesting Windows machines. | Tests how far a foothold can spread inside the network. Tests password hygiene and credential exposure risks. |
| Mythic (C2 Platform) | Collaborative, multi-payload C2 platform designed for red team operations. | Practices command-and-control detection and response scenarios. Shows impact after initial access—what an attacker could reach. |
| pspy (unprivileged process snooping) | Watch commands, cron jobs and other processes run by any user — including root — without needing privileges. The fastest way to spot an exploitable scheduled task. | Shows impact after initial access—what an attacker could reach. Finds paths from low privilege to admin on systems in scope. |
| linux-smart-enumeration (lse.sh) | Privesc enum script with tunable verbosity — shows only what matters at level 0, more context at -l1, and a full dump at -l2. Quieter and more readable than LinPEAS. | Finds paths from low privilege to admin on systems in scope. Shows impact after initial access—what an attacker could reach. |
| LaZagne (Local Credential Recovery) | Dumps passwords stored locally by the OS and dozens of apps — browsers, Wi-Fi, sysadmin tools, mail, databases, git — from a host you already have access to. | Tests password hygiene and credential exposure risks. Shows impact after initial access—what an attacker could reach. |
| HackTricks (post-ex / privesc playbook) | The de-facto methodology wiki — Linux/Windows/AD/cloud privesc and post-ex, step by step. | Shows impact after initial access—what an attacker could reach. Finds paths from low privilege to admin on systems in scope. |
| LOLBAS (Windows living-off-the-land binaries) | GTFOBins for Windows — signed built-in binaries abused for execution, download, and bypass. | Finds paths from low privilege to admin on systems in scope. Shows impact after initial access—what an attacker could reach. |
| revshells.com (reverse shell generator) | Pick shell type/IP/port and it generates the exact bash/python/nc/powershell one-liner (and a listener). | Validates egress controls and host monitoring for callbacks. Shows impact after initial access—what an attacker could reach. |
| PayloadsAllTheThings (payload + technique cheatsheets) | Huge curated collection of payloads and post-ex/privesc bypass techniques per topic. | Builds engagement payloads for controlled red-team exercises. Shows impact after initial access—what an attacker could reach. |
| mimikatz (Windows credential dumping — reference) | The canonical Windows credential/ticket extraction tool. Listed as a reference (build/deploy is Windows-specific and heavily AV-flagged) — grab the signed release from the repo and run on an authorized host. | Tests password hygiene and credential exposure risks. Shows impact after initial access—what an attacker could reach. |

## Forensic tools

*Blue-team/DFIR side: recover artifacts, analyze malware, and preserve evidence.*

| Tool | What it is | Benefit |
|---|---|---|
| Autopsy | Autopsy is a platform that is used by Cyber Investigators. [!] Works in any OS [!] Recover Deleted Files from any OS & Media [!] Extract Image Metadata | Recovers evidence from disk, memory, or captures after incidents. Extracts embedded file metadata that leaks sensitive context. |
| Wireshark | Wireshark is a network capture and analyzer tool to see what’s happening in your network. And also investigate Network related incident | Supports network-layer discovery and validation. Recovers evidence from disk, memory, or captures after incidents. |
| Bulk extractor | Extract useful information without parsing the file system | Recovers evidence from disk, memory, or captures after incidents. Analyzes RAM artifacts for malware or credential remnants. |
| Disk Clone and ISO Image Acquire | Guymager is a free forensic imager for media acquisition. | Recovers evidence from disk, memory, or captures after incidents. Low-level binary inspection and carving. |
| Toolsley | Toolsley got more than ten useful tools for investigation. [+]File signature verifier [+]File identifier [+]Hash & Validate [+]Binary inspector [+]Encode text [+]Data URI generator [+]Password generator | Learning/reference material that speeds research. Hosted utility you can open without a local install. |
| Volatility 3 (Memory Forensics) | The world's most widely used memory forensics framework. Usage: python3 vol.py -f memory.dmp windows.pslist | Recovers evidence from disk, memory, or captures after incidents. Analyzes RAM artifacts for malware or credential remnants. |
| Binwalk (Firmware Analysis) | Analyze, reverse engineer, and extract firmware images. Usage: binwalk -e firmware.bin | Recovers evidence from disk, memory, or captures after incidents. Low-level binary inspection and carving. |
| pspy (Process Monitor — No Root) | Monitor Linux processes without root — detects cron jobs, scheduled tasks, other users' commands. | Recovers evidence from disk, memory, or captures after incidents. Shows impact after initial access—what an attacker could reach. |
| ExifTool (Metadata) | The standard tool for reading, writing and stripping metadata (EXIF/IPTC/XMP/GPS) across images, PDFs, office docs and video. | Recovers evidence from disk, memory, or captures after incidents. Extracts embedded file metadata that leaks sensitive context. |
| Foremost (File Carving) | Recovers files from disk images or raw data by carving on file headers/footers — recovers deleted files with no filesystem. | Recovers evidence from disk, memory, or captures after incidents. Low-level binary inspection and carving. |
| Eric Zimmerman's Tools | The go-to free Windows DFIR toolset — registry, MFT, event-log, timeline and shellbag parsers. | Learning/reference material that speeds research. Recovers evidence from disk, memory, or captures after incidents. |
| MalwareBazaar (Sample Database) | abuse.ch's searchable repository of real malware samples and IOCs for analysis and detection engineering. | Hosted utility you can open without a local install. Learning/reference material that speeds research. |

## Payload creation tools

*Generate controlled payloads for red-team exercises and detection testing.*

| Tool | What it is | Benefit |
|---|---|---|
| The FatRat | TheFatRat provides an easy way to create backdoors and payloads which can bypass most anti-virus. | Builds engagement payloads for controlled red-team exercises. Validates egress controls and host monitoring for callbacks. |
| Stitch | Stitch is a Cross Platform Python Remote Administrator Tool. [!] Refer to the project link for Windows & macOS support. | Builds engagement payloads for controlled red-team exercises. Practices command-and-control detection and response scenarios. |
| Venom Shellcode Generator | Venom exploits apache2 webserver to deliver LAN payloads via fake webpages. | Builds engagement payloads for controlled red-team exercises. Validates egress controls and host monitoring for callbacks. |
| Mob-Droid | Generates metasploit payloads easily without typing long commands. | Builds engagement payloads for controlled red-team exercises. Assesses mobile apps and device-side risks. |
| msfvenom (Payload Generator) | Metasploit's standalone payload generator + encoder — build reverse/bind shells and Meterpreter stagers in any format (exe, elf, apk, php, raw shellcode). | Builds engagement payloads for controlled red-team exercises. Validates egress controls and host monitoring for callbacks. |
| LOLBAS (Living Off The Land Binaries) | Searchable catalog of trusted Windows binaries/scripts that can be abused to execute payloads, download files, or bypass controls. | Learning/reference material that speeds research. Builds engagement payloads for controlled red-team exercises. |

## Exploit framework

*Structured exploitation against known vulns—confirm severity with proof, not theory.*

| Tool | What it is | Benefit |
|---|---|---|
| RouterSploit | The RouterSploit Framework is an open-source exploitation framework dedicated to embedded devices | Supports network-layer discovery and validation. Targets routers/IoT gear in lab or authorized assessments. |
| Commix | Automated All-in-One OS command injection and exploitation tool. Commix can be used from web developers, penetration testers or even security researchers in order to test web-based applications with the view to find bugs | Helps assess web apps and HTTP services under scope. Confirms whether a finding is actually exploitable (authorized only). |
| Metasploit Framework | The de-facto exploitation framework — thousands of exploits, payloads, and post modules, with Meterpreter for post-exploitation. | Confirms whether a finding is actually exploitable (authorized only). Shows impact after initial access—what an attacker could reach. |
| SearchSploit (Exploit-DB CLI) | Offline command-line search over the Exploit-DB archive — find, examine and copy public exploits without a browser. | Confirms whether a finding is actually exploitable (authorized only). Maps what’s exposed so you can prioritize what to test. |
| Exploit-DB (Online Archive) | The searchable web archive of public exploits and shellcode behind SearchSploit. | Hosted utility you can open without a local install. Learning/reference material that speeds research. |
| Metasploit Unleashed (Free Course) | OffSec's free, comprehensive Metasploit Framework course — from basics to post-exploitation and pivoting. | Practice labs and courses to build skill safely. Learning/reference material that speeds research. |

## Reverse engineering tools

*Understand unknown binaries/APKs—malware analysis, mobile review, CTF.*

| Tool | What it is | Benefit |
|---|---|---|
| Androguard | Androguard is a Reverse engineering, Malware and goodware analysis of Android applications and more | Understands binary behavior without source code. Reviews Android packages for insecure mobile patterns. |
| Apk2Gold | Apk2Gold is a CLI tool for decompiling Android apps to Java | Understands binary behavior without source code. Reviews Android packages for insecure mobile patterns. |
| JadX | Jadx is Dex to Java decompiler. [*] decompile Dalvik bytecode to java classes from APK, dex, aar and zip files [*] decode AndroidManifest.xml and other resources from resources.arsc | Understands binary behavior without source code. Reviews Android packages for insecure mobile patterns. |
| Ghidra (NSA Reverse Engineering) | NSA's software reverse engineering framework — disassembly, decompilation, scripting. | Understands binary behavior without source code. Low-level binary inspection and carving. |
| Radare2 (RE Framework) | Portable UNIX-like reverse engineering framework and command-line toolset. | Understands binary behavior without source code. Low-level binary inspection and carving. |
| apktool (APK Decode/Rebuild) | Decodes APK resources and smali, and rebuilds them into a new APK — the standard for editing/analyzing Android app internals. | Understands binary behavior without source code. Reviews Android packages for insecure mobile patterns. |
| GDB (GNU Debugger) | The standard Linux debugger for stepping through, disassembling and inspecting native binaries; pair with pwndbg or GEF for exploit-dev ergonomics. | Understands binary behavior without source code. Low-level binary inspection and carving. |
| binutils (strings / objdump / readelf) | The core GNU binary toolkit — quick static triage of an executable without a full disassembler: printable strings, disassembly, ELF headers and symbols. | Understands binary behavior without source code. Low-level binary inspection and carving. |
| crackmes.one (RE Practice) | A large archive of legal crackme binaries to practice reverse engineering against, tagged by platform, language and difficulty. | Learning/reference material that speeds research. Practice labs and courses to build skill safely. |
| Malware Unicorn RE101 (Workshop) | A free, hands-on introductory reverse-engineering and malware-analysis workshop covering static and dynamic analysis fundamentals. | Learning/reference material that speeds research. Practice labs and courses to build skill safely. |

## DDOS Attack Tools

*Only for contracted resilience/load tests; measures how services fail under pressure.*

| Tool | What it is | Benefit |
|---|---|---|
| DDoS | Best DDoS Attack Script With 36 Plus Methods. DDoS attacks for SECURITY TESTING PURPOSES ONLY! | Load/availability testing only on systems explicitly approved for DoS tests. Supports network-layer discovery and validation. |
| SlowLoris | Slowloris is basically an HTTP Denial of Service attack. It sends lots of HTTP requests. | Load/availability testing only on systems explicitly approved for DoS tests. Helps assess web apps and HTTP services under scope. |
| UFOnet | UFONet is a free software, P2P and cryptographic disruptive toolkit that allows performing DoS and DDoS attacks. | Load/availability testing only on systems explicitly approved for DoS tests. Helps assess web apps and HTTP services under scope. |
| SaphyraDDoS | A Python DDoS script for SECURITY TESTING PURPOSES ONLY. | Load/availability testing only on systems explicitly approved for DoS tests. Helps assess web apps and HTTP services under scope. |
| hping3 (Packet Crafter / Flooder) | Command-line TCP/IP packet crafter and analyzer — sends custom SYN/UDP/ICMP packets, the classic tool for controlled SYN-flood and firewall/latency testing. | Load/availability testing only on systems explicitly approved for DoS tests. Supports network-layer discovery and validation. |
| slowhttptest (Slow-HTTP DoS Tester) | Configurable Layer-7 slow-HTTP attack simulator (slowloris, slow POST body, slow read, range) for testing how well a web server survives low-bandwidth DoS. | Load/availability testing only on systems explicitly approved for DoS tests. Helps assess web apps and HTTP services under scope. |
| OWASP Denial of Service Cheat Sheet | OWASP's guidance on how DoS/DDoS attacks work and the application- and network-layer defenses to test for — the blue-team companion to these tools. | Load/availability testing only on systems explicitly approved for DoS tests. Helps assess web apps and HTTP services under scope. |

## Remote Administrator Tools (RAT)

*Simulates adversary C2/remote access so defenders can tune detections.*

| Tool | What it is | Benefit |
|---|---|---|
| Villain (Reverse Shell / C2 Manager) | A lightweight multi-session C2 that manages reverse/HoaxShell sessions, adds amsi/logging-bypass shell prompts, and can share sessions between teammates. Great for turning a caught shell into a managed, upgradeable sessi | Practices command-and-control detection and response scenarios. Validates egress controls and host monitoring for callbacks. |
| hoaxshell (HTTP(S) PowerShell Reverse Shell) | An unconventional Windows reverse-shell handler that tunnels the C2 channel over plain HTTP(S) requests (no raw TCP socket), which slips past defenses that only watch for classic reverse-shell traffic. Generates the Powe | Validates egress controls and host monitoring for callbacks. Practices command-and-control detection and response scenarios. |
| Merlin (cross-platform C2) | A cross-platform (Windows/Linux/macOS) post-exploitation C2 written in Go, using HTTP/2 and HTTP/3 for its agent traffic. Grab a signed release from the repo and run the server/agent only on authorized infrastructure and | Practices command-and-control detection and response scenarios. Shows impact after initial access—what an attacker could reach. |
| Covenant (.NET C2) | A collaborative .NET C2 with a web UI, built around Grunt implants for Windows / .NET environments. Runs via Docker or `dotnet run`; stand the team server up on infrastructure you own and only task in-scope hosts. | Practices command-and-control detection and response scenarios. Shows impact after initial access—what an attacker could reach. |

## XSS Attack Tools

*Find and verify cross-site scripting so apps harden encoding and CSP.*

| Tool | What it is | Benefit |
|---|---|---|
| DalFox (Finder of XSS) | XSS Scanning and Parameter Analysis tool. | Helps assess web apps and HTTP services under scope. Validates output encoding and script-injection defenses. |
| XSS Payload Generator | XSS PAYLOAD GENERATOR - XSS SCANNER - XSS DORK FINDER | Helps assess web apps and HTTP services under scope. Validates output encoding and script-injection defenses. |
| Advanced XSS Detection Suite | XSStrike is a Python-based tool designed to detect and exploit XSS vulnerabilities. | Helps assess web apps and HTTP services under scope. Validates output encoding and script-injection defenses. |
| kxss (Reflection Finder) | Reads URLs on stdin and reports which parameters reflect and which special characters (<>"'`) go through unfiltered — a fast pre-filter before payloading. | Helps assess web apps and HTTP services under scope. Validates output encoding and script-injection defenses. |
| PortSwigger — XSS Labs | Free hands-on cross-site-scripting labs (reflected, stored, DOM, contexts) plus a clear XSS cheat sheet from the makers of Burp Suite. | Practice labs and courses to build skill safely. Helps assess web apps and HTTP services under scope. |
| PayloadsAllTheThings — XSS Injection | Curated XSS payloads, filter bypasses, and context-specific vectors (attribute, JS, DOM, polyglot). | Quick technique lookup during engagements. Learning/reference material that speeds research. |

## Steganography Tools

*DFIR/CTF: detect covert channels and hidden payloads in media.*

| Tool | What it is | Benefit |
|---|---|---|
| SteganoHide | Classic steganography utility for hiding and extracting messages in image files. | Useful in CTF/DFIR when you need to check images for hidden content. |
| Stegseek (fast steganography cracker) | Stegseek brute-forces and extracts steghide-embedded data extremely fast | Finds hidden data in media—useful in CTF/DFIR work. Recovers plaintext from captured hashes in lab/engagement scope. |
| stegseek (fast steghide cracker) | Cracks steghide-embedded files 1000x+ faster than stegcracker; the go-to for a passphrase-protected JPEG in a CTF. | Finds hidden data in media—useful in CTF/DFIR work. Stress-tests authentication strength within authorized limits. |
| zsteg (PNG/BMP LSB detector) | Detects LSB stego, hidden text and appended data in PNG/BMP images — the first thing to run on a suspicious PNG. | Finds hidden data in media—useful in CTF/DFIR work. Image-focused analysis (stego/metadata/payloads). |
| outguess (JPEG stego) | Classic redundancy-preserving steganography for JPEG; a common alternative to steghide in CTF challenges. | Finds hidden data in media—useful in CTF/DFIR work. Image-focused analysis (stego/metadata/payloads). |
| ExifTool (metadata reader) | Reads/writes metadata in images, PDFs and media; flags live in EXIF comments, GPS and maker-note fields more often than you'd think. | Finds hidden data in media—useful in CTF/DFIR work. Extracts embedded file metadata that leaks sensitive context. |
| Aperi'Solve (all-in-one image stego) | Upload an image and it runs zsteg, steghide, binwalk, exiftool, foremost and layer/bit-plane analysis in one pass — the fastest triage for a mystery image. | Finds hidden data in media—useful in CTF/DFIR work. Image-focused analysis (stego/metadata/payloads). |
| StegOnline (in-browser LSB explorer) | Browser tool to toggle bit planes / colour channels, extract LSB data and view image layers — no upload to a server needed. | Finds hidden data in media—useful in CTF/DFIR work. Image-focused analysis (stego/metadata/payloads). |
| Futureboy Stegano decoder | Classic online steghide-style hide/reveal service; handy when you can't install steghide locally. | Finds hidden data in media—useful in CTF/DFIR work. Hosted utility you can open without a local install. |
| stego-toolkit (Docker kit + checklist) | DominicBreuker's Docker image bundling ~all common stego/forensics tools plus a practical 'which tool for which file' checklist — the reference to keep open during a CTF. | Finds hidden data in media—useful in CTF/DFIR work. Learning/reference material that speeds research. |

## Active Directory Tools

*Identity is the real perimeter—map paths to Domain Admin before attackers do.*

| Tool | What it is | Benefit |
|---|---|---|
| BloodHound (AD Attack Paths) | Uses graph theory to reveal hidden attack paths in Active Directory/Azure environments. | Maps Windows domain risk and identity attack paths. Inventory of users, paths, shares, or configs you need for testing. |
| NetExec — nxc (Network Pentesting) | Swiss army knife for pentesting Windows/AD networks. Successor to CrackMapExec. | Maps Windows domain risk and identity attack paths. Supports network-layer discovery and validation. |
| Impacket (Network Protocol Tools) | Python classes for working with SMB, MSRPC, Kerberos, LDAP, and more. | Maps Windows domain risk and identity attack paths. Tests password hygiene and credential exposure risks. |
| Responder (LLMNR/NBT-NS Poisoner) | LLMNR/NBT-NS/MDNS poisoner with rogue authentication servers for credential capture. | Maps Windows domain risk and identity attack paths. Tests password hygiene and credential exposure risks. |
| Certipy (AD Certificate Abuse) | Active Directory Certificate Services enumeration and abuse tool. | Maps Windows domain risk and identity attack paths. Tests password hygiene and credential exposure risks. |
| Kerbrute (Kerberos Brute Force) | Kerberos pre-auth brute-forcer for username enumeration and password spraying. | Maps Windows domain risk and identity attack paths. Stress-tests authentication strength within authorized limits. |
| ldapdomaindump (AD LDAP Dumper) | Dumps AD users, groups, computers, policies and trusts over LDAP into browsable HTML/JSON/greppable output — great for offline domain enumeration. | Maps Windows domain risk and identity attack paths. Inventory of users, paths, shares, or configs you need for testing. |
| Coercer (Authentication Coercion) | Automatically coerces a Windows host to authenticate to an attacker-controlled listener across many RPC methods (MS-RPRN / PetitPotam / DFSCoerce / …), feeding NTLM relay or hash capture. | Maps Windows domain risk and identity attack paths. Validates NTLM/auth relay defenses in Windows networks. |
| PCredz (Credential Extractor) | Harvests credentials from live traffic or pcap files — NTLM (HTTP/SMB/LDAP/SQL), Kerberos AS-REQ, and even credit-card numbers. Great for mining Responder / relay captures. | Maps Windows domain risk and identity attack paths. Tests password hygiene and credential exposure risks. |
| The Hacker Recipes (AD) | Maintained, well-organized methodology for Active Directory attacks — recon, movement, credential theft, Kerberos and ADCS — with the exact tool commands for each step. | Learning/reference material that speeds research. Maps Windows domain risk and identity attack paths. |

## Cloud Security Tools

*Catch IAM/storage/K8s misconfigs that cause most cloud breaches.*

| Tool | What it is | Benefit |
|---|---|---|
| Prowler (Cloud Security Scanner) | Open-source security tool for AWS, Azure, GCP, and Kubernetes assessments. | Audits cloud accounts for misconfigurations and exposed assets. Finds open services and known weaknesses faster than manual checks. |
| ScoutSuite (Multi-Cloud Auditing) | Multi-cloud security auditing tool for AWS, Azure, GCP, Alibaba, and Oracle. | Audits cloud accounts for misconfigurations and exposed assets. Finds open services and known weaknesses faster than manual checks. |
| Pacu (AWS Exploitation Framework) | AWS exploitation framework for offensive security testing of AWS environments. | Audits cloud accounts for misconfigurations and exposed assets. Confirms whether a finding is actually exploitable (authorized only). |
| Trivy (Container/K8s Scanner) | Comprehensive vulnerability scanner for containers, Kubernetes, IaC, and code. | Finds open services and known weaknesses faster than manual checks. Surfaces known vulnerabilities for remediation planning. |
| Checkov (IaC Misconfig Scanner) | Static analysis for infrastructure-as-code (Terraform, CloudFormation, Kubernetes, Helm, ARM, Dockerfiles) that flags insecure cloud configuration before deploy. | Audits cloud accounts for misconfigurations and exposed assets. Finds open services and known weaknesses faster than manual checks. |
| HackTricks Cloud (cloud pentest playbook) | The cloud-focused HackTricks book — AWS/GCP/Azure/Kubernetes enumeration, privilege-escalation and post-exploitation techniques with copy-paste commands. | Learning/reference material that speeds research. Audits cloud accounts for misconfigurations and exposed assets. |
| flaws.cloud (AWS Security Challenge) | A free hands-on AWS security lab that walks through common S3/IAM misconfigurations as a CTF — a safe, authorized target to practice cloud recon on. | Practice labs and courses to build skill safely. Audits cloud accounts for misconfigurations and exposed assets. |

## Mobile Security Tools

*Static/dynamic mobile app review for insecure storage, crypto, and runtime issues.*

| Tool | What it is | Benefit |
|---|---|---|
| MobSF (Mobile Security Framework) | All-in-one mobile app pentesting, malware analysis, and security assessment. | Assesses mobile apps and device-side risks. Reviews Android packages for insecure mobile patterns. |
| Frida (Dynamic Instrumentation) | Dynamic instrumentation toolkit for runtime hooking on Android, iOS, Windows, macOS, Linux. | Assesses mobile apps and device-side risks. Understands binary behavior without source code. |
| Objection (Mobile Runtime Exploration) | Runtime mobile exploration toolkit powered by Frida — no jailbreak/root required. | Assesses mobile apps and device-side risks. Understands binary behavior without source code. |
| adb (Android Debug Bridge) | Android Debug Bridge — the core CLI for talking to Android devices/emulators: install/pull APKs, shell, and read logs. | Assesses mobile apps and device-side risks. Reviews Android packages for insecure mobile patterns. |
| OWASP MAS (Mobile App Security) | OWASP Mobile Application Security project — the MASVS standard and the MASTG testing guide with concrete Android/iOS test cases. | Assesses mobile apps and device-side risks. Learning/reference material that speeds research. |
| Frida CodeShare | Community repository of ready-to-run Frida scripts (SSL-pinning bypasses, root-detection bypasses, tracing) — load with `frida --codeshare`. | Assesses mobile apps and device-side risks. Understands binary behavior without source code. |

## Other tools

*Cross-cutting utilities (OSINT, encoding, helpers) that fill gaps between categories.*

| Tool | What it is | Benefit |
|---|---|---|
| MySMS | Script that generates an Android App to hack SMS through WAN [!] You have to install Some Manually Refer Below Link: [+] https://github.com/papusingh2sms/mysms | Builds engagement payloads for controlled red-team exercises. Assesses mobile apps and device-side risks. |
| HatCloud(Bypass CloudFlare for IP) | HatCloud build in Ruby. It makes bypass in CloudFlare for discover real IP. | Maps what’s exposed so you can prioritize what to test. Supports network-layer discovery and validation. |
| Hash Buster | Features: Automatic hash type identification Supports MD5, SHA1, SHA256, SHA384, SHA512 | Recovers plaintext from captured hashes in lab/engagement scope. Quick enrichment of emails, hashes, usernames, or hosts. |
| Sherlock | Hunt down social media accounts by username across social networks For More Usage >>python3 sherlock --help | Builds a public footprint without touching the target systems. Maps what’s exposed so you can prioritize what to test. |
| SocialScan \| Username or Email | Check email address and username availability on online platforms with 100% accuracy | Builds a public footprint without touching the target systems. Maps what’s exposed so you can prioritize what to test. |
| Pixload | Pixload -- Image Payload Creating tools Pixload is Set of tools for creating/injecting payload into images. | Builds engagement payloads for controlled red-team exercises. Finds hidden data in media—useful in CTF/DFIR work. |
| Gospider | Gospider - Fast web spider written in Go | Helps assess web apps and HTTP services under scope. Walks sites to collect links and endpoints for later testing. |
| Terminal Multiplexer | Terminal Multiplexer (tilix) is a tiling terminal emulator that allows opening several terminal sessions inside one window. | Quick technique lookup during engagements. Learning/reference material that speeds research. |
| Crivo | A tool for extracting and filtering URLs, IPs, domains, and subdomains from web pages or text, with built-in web scraping capabilities. See: python3 crivo_cli.py -h | Supports network-layer discovery and validation. Maps what’s exposed so you can prioritize what to test. |
| CyberChef (Cyber Swiss-Army Knife) | GCHQ's browser-based workbench for encoding/decoding, encryption, compression, hashing and data analysis — chain 'recipes' to decode CTF/forensics artifacts with no install. | Learning/reference material that speeds research. Hosted utility you can open without a local install. |

## Password / Hash Cracking

*Measure password policy effectiveness against real cracking capability.*

| Tool | What it is | Benefit |
|---|---|---|
| hashcat (GPU hash cracker) | World's fastest password recovery tool; cracks 300+ hash types on GPU/CPU. | Recovers plaintext from captured hashes in lab/engagement scope. Validates whether weak passwords would fail real-world pressure. |
| John the Ripper (jumbo) | Classic CPU cracker with format auto-detect and hundreds of *2john extractors. | Recovers plaintext from captured hashes in lab/engagement scope. Validates whether weak passwords would fail real-world pressure. |
| hydra (Network Login Cracker) | Fast ONLINE (network) login brute-forcer — throws wordlists at live services: SSH, FTP, RDP, SMB, HTTP forms and 50+ more protocols. The online counterpart to hashcat/John. | Stress-tests authentication strength within authorized limits. Validates whether weak passwords would fail real-world pressure. |
| CrackStation (online lookup) | Free lookup for unsalted MD5/SHA1/SHA256 against a 15B-entry rainbow table. Try before you brute-force. | Recovers plaintext from captured hashes in lab/engagement scope. Hosted utility you can open without a local install. |
| hashes.com (hash identifier + lookup) | Identify an unknown hash type and look it up / submit for cracking. | Recovers plaintext from captured hashes in lab/engagement scope. Hosted utility you can open without a local install. |
| CyberChef (the cyber swiss-army knife) | In-browser encode/decode, hashing, and data transforms — great for base64, hex, ROT, JWTs. | Hosted utility you can open without a local install. Learning/reference material that speeds research. |
| GTFOBins (unix binary abuse) | Curated list of how legit unix binaries can be abused for privesc / shell escape — the go-to after a foothold. | Finds paths from low privilege to admin on systems in scope. Learning/reference material that speeds research. |


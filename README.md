# Technical Write-Ups

A collection of penetration testing walkthroughs, CTF write-ups, and security lab documentation covering web application security, network enumeration, and privilege escalation.

## Repository Structure

- [`KC7/`](./KC7) — Blue team and threat hunting investigations using Kusto Query Language (KQL).
- [`PortSwigger-Web-Security/`](./PortSwigger-Web-Security) — Web Security Academy lab walkthroughs focusing on API and web vulnerabilities.
- [`TryHackMe/`](./TryHackMe) — Room write-ups covering reconnaissance, exploitation, network services, and Linux/Windows privilege escalation.
- [`images/`](./images) — Local screenshots and supporting assets referenced by the write-ups.

## TryHackMe

| Room / Write-Up | Category | Topics / Techniques |
|:---|:---:|:---|
| [TryHackMe Fundamentals: Networking, LAN Essentials & Linux](./TryHackMe/TryHackMe%20Fundamentals%3A%20Networking%2C%20Lan%20essentials%20%26%20Linux.md) | Fundamentals | Linux FHS, SUID, permissions, OSI vs TCP/IP, ARP, DHCP, Nmap, Wireshark |
| [OWASP Top 10 2025: IAAA Failures](./TryHackMe/TryhackMe%20OWASP%20Top%2010%202025.%20Room%3A%20IAAA%20Failures.md) | Web Security | OWASP Top 10, IDOR, Broken Access Control, Authentication Failures |
| [OhSINT](./TryHackMe/OhSINT%20Try%20Hack%20Me%20ROOM:.md) | OSINT | Reconnaissance, Social Media Intelligence, EXIF metadata analysis |
| [Bounty Hacker](./TryHackMe/Bounty%20Hacker.md) | Easy CTF | Nmap, Anonymous FTP, Hydra SSH brute force, `tar` sudo privilege escalation |
| [Fowsniff](./TryHackMe/Fowsniff.md) | Easy CTF | Nmap, OSINT hash cracking, POP3/IMAP enumeration, SSH, privilege escalation |
| [Pickle Rick](./TryHackMe/Pickle%20Rick.md) | Easy CTF | Nmap, FFUF, source inspection, command injection, `sudo` privilege escalation |
| [RootMe](./TryHackMe/RootMe.md) | Web & Privesc | FFUF, PHP file upload bypass, reverse shell, SUID Python |
| [Library](./TryHackMe/Library%20:TryHackMe%20walkthrough.md) | Easy CTF | Nmap, FFUF, `robots.txt`, Hydra SSH brute force, `sudo` Python `bak.py` privesc |
| [Thompson](./TryHackMe/Thompson%20%3A%20TryHackMe.md) | Easy CTF | Nmap, Apache Tomcat Manager WAR deploy, reverse shell, writable cron script privesc |
| [AnonForce](./TryHackMe/AnonForce%20%3A%20TryHackMe.md) | Easy CTF | Anonymous FTP, PGP key cracking (`gpg2john`), shadow hash cracking, SSH root access |
| [Vulnversity](./TryHackMe/Vulnversity%20%20TryHackMe.md) | Web & Privesc | Reconnaissance, file upload extension bypass, SUID `systemctl` exploit |
| [Blue](./TryHackMe/Blue%20TryHackMe%20.md) | Network Exploitation | EternalBlue (MS17-010), Metasploit, post-exploitation, hash dumping |
| [Airplane](./TryHackMe/TryHackMe%20AIRPLANE%20.md) | Black Box CTF | Directory fuzzing, Local File Inclusion (LFI), `gdb` sudo privilege escalation |
| [Mr. Robot](./TryHackMe/TryHackMe%20MR.Robot%20%20.md) | Web & Privesc | `robots.txt` discovery, WordPress brute force, Theme Editor RCE, SUID `nmap` |
| [Python Playground](./TryHackMe/Tryhackme%20%20%3A%20python%20playground%20walkthrough.md) | Hard CTF | Client-side JS bypass, Python jailbreak, shared mount SUID escape |

## PortSwigger Web Security

| Lab / Topic | Category | Description |
|:---|:---:|:---|
| [API Testing](./PortSwigger-Web-Security/API%20Test.md) | API Security | API reconnaissance, exploiting endpoints via documentation, hidden parameter discovery |

## KC7

| Investigation / Write-Up | Category | Topics / Techniques |
|:---|:---:|:---|
| [JoJo's Hospital Ransomware Investigation](./KC7/JoJo's%20Hospital%20Ransomware%20Investigation.md) | Threat Hunting / DFIR | KQL, ransomware triage, process/network/passive DNS analysis, data exfiltration, auth logs |
| [JoJo's Hospital Ransomware Investigation (Section 2)](./KC7/JoJo's%20Hospital%20Ransomware%20Investigation_sec-2.md) | Threat Hunting / DFIR | KQL, malvertising, Cobalt Strike initial access, network discovery, credential theft |
| [Valdoria Vote](./KC7/Valdoria%20Vote.md) | Threat Hunting / DFIR | KQL, phishing domain tracking, credential compromise, vishing, election infrastructure |

---

> All techniques documented here are for authorized testing, CTF practice, and educational purposes.

# Hi, I’m Uma Dhatri 👋

### Security Researcher · Security Engineer · Reverse Engineer · CTF Creator

I’m a cybersecurity researcher and Project Engineer at **Advanced Security Threat Research and Architecture (ASTRA) Lab, IIT Madras**. I build, break, operate, and analyze systems to understand how they behave under real-world conditions.

My work focuses on **security engineering, vulnerability research, binary reverse engineering, network-policy verification, honeypot infrastructure, and CTF challenge development**. I am particularly interested in projects that turn security theory into working systems—whether that means observing attacks in the wild, validating access-control policies, or building practical cybersecurity labs.

```text
Observe the attack. Understand the system. Engineer the defense.
```

---

## 🛡️ Featured Security Projects

### 🍯 [Honeystack](https://github.com/umadhatri/Honeystack)

A self-hosted, containerized honeypot and threat-intelligence platform designed to capture, enrich, classify, and visualize attacks from the public internet.

Honeystack combines:

* Isolated SSH and HTTP trap sensors
* A FastAPI ingestion and query backend
* Asynchronous threat-intelligence enrichment
* PostgreSQL and Redis-backed telemetry processing
* AbuseIPDB and GeoIP enrichment
* MITRE ATT&CK technique mapping
* Coordinated campaign detection
* A React-based SOC dashboard
* Automated security-report generation
* Docker Compose and Terraform-based deployment

During its first month in the wild, Honeystack captured **53,232 security events from more than 1,068 unique source IP addresses**, including SSH credential spraying, HTTP vulnerability probes, exposed-secret discovery attempts, and automated shell-verification activity.

#### Field Notes

* 📖 [My Honeypot Caught 4,738 Attacks in 2 Weeks. Here’s What I Learned](https://medium.com/@umasatyanarayana35/my-honeypot-caught-4-738-attacks-in-2-weeks-heres-what-i-learned-5536ae906f9c)
* 📖 [A Month in the Wild: Analyzing 53,232 Attacks on My Honeypot](https://medium.com/@umasatyanarayana35/a-month-in-the-wild-analyzing-53-232-attacks-on-my-honeypot-33f1557b0675)

---

### 🔐 Tailscale/Headscale ACL Verification Engine

An automated verification engine for **Headscale ACL policies** used in CySTAR’s multi-tenant cybersecurity lab platform at IIT Madras.

The verifier detects access-control misconfigurations before they become security incidents—without requiring engineers to manually inspect every rule or deploy experimental policies to a live Headscale server.

It is designed to validate:

* Expected communication between authorized nodes
* Tenant isolation boundaries
* Unauthorized cross-tenant access
* Port- and protocol-specific permissions
* Policy changes before production deployment
* Regression behavior across evolving ACL configurations

The project transforms ACL validation from a manual spot-checking process into a repeatable security-control test.

---

## 🔍 What I Work On

* 🍯 Operating honeypots and analyzing real-world attack telemetry
* 🧩 Binary reverse engineering and program analysis
* 🔐 Security testing and vulnerability research
* 🌐 Network segmentation and access-control verification
* 🏴 CTF challenge design and infrastructure
* 🧪 Reproducible cybersecurity labs and test environments
* 🖥️ Security-focused backend systems and web interfaces
* 📊 Threat telemetry pipelines and security dashboards

---

## 🚧 Current Focus

* Expanding Honeystack with additional protocol traps and deeper attack telemetry
* Studying automated scanning, credential spraying, and botnet behavior
* Building verification systems for multi-tenant network-security policies
* Exploring binary analysis and vulnerability-discovery techniques
* Developing practical CTF challenges and cybersecurity lab environments
* Designing beginner-friendly, hands-on security workshops
* Engineering isolated and resource-efficient Proxmox environments

---

## 🤝 Open to Collaboration

I’m interested in collaborating on:

* Honeypots and deception systems
* Security telemetry and threat-intelligence platforms
* Reverse-engineering and program-analysis tools
* Network-policy testing and verification
* CTF challenges and cyber-range infrastructure
* Vulnerability research
* Security-focused open-source projects
* Practical cybersecurity education

---

## 💬 Ask Me About

`Honeypots` · `Threat Telemetry` · `Binary Reversing` · `CTF Development` · `Web Security` · `Network ACLs` · `Linux` · `Security Labs`

---

## 🧰 Technical Toolkit

### Programming and Scripting

![Python](https://img.shields.io/badge/Python-3670A0?style=for-the-badge\&logo=python\&logoColor=ffdd54)
![C](https://img.shields.io/badge/C-00599C?style=for-the-badge\&logo=c\&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge\&logo=c%2B%2B\&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-323330?style=for-the-badge\&logo=javascript\&logoColor=F7DF1E)
![Bash](https://img.shields.io/badge/Bash-121011?style=for-the-badge\&logo=gnu-bash\&logoColor=white)

### Security and Networking

![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge\&logo=linux\&logoColor=black)
![Tailscale](https://img.shields.io/badge/Tailscale-242424?style=for-the-badge\&logo=tailscale\&logoColor=white)
![Nmap](https://img.shields.io/badge/Nmap-4682B4?style=for-the-badge)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=for-the-badge\&logo=wireshark\&logoColor=white)
![Burp Suite](https://img.shields.io/badge/Burp_Suite-FF6633?style=for-the-badge\&logo=burpsuite\&logoColor=white)
![Ghidra](https://img.shields.io/badge/Ghidra-BD1E2D?style=for-the-badge)

### Backend and Data Infrastructure

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge\&logo=fastapi\&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge\&logo=django\&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge\&logo=flask\&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge\&logo=postgresql\&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge\&logo=redis\&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=for-the-badge\&logo=mariadb\&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge\&logo=mysql\&logoColor=white)

### Infrastructure and DevOps

![Docker](https://img.shields.io/badge/Docker-0DB7ED?style=for-the-badge\&logo=docker\&logoColor=white)
![Proxmox](https://img.shields.io/badge/Proxmox-E57000?style=for-the-badge\&logo=proxmox\&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=for-the-badge\&logo=terraform\&logoColor=white)
![Microsoft Azure](https://img.shields.io/badge/Microsoft_Azure-0078D4?style=for-the-badge\&logo=microsoftazure\&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05033?style=for-the-badge\&logo=git\&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-121011?style=for-the-badge\&logo=github\&logoColor=white)

### Interfaces

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge\&logo=react\&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge\&logo=next.js\&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge\&logo=tailwind-css\&logoColor=white)

---

## ✍️ Security Writing

I write about the engineering lessons, attack patterns, and operational problems I encounter while building and running security systems.

* [A Month in the Wild: Analyzing 53,232 Attacks on My Honeypot](https://medium.com/@umasatyanarayana35/a-month-in-the-wild-analyzing-53-232-attacks-on-my-honeypot-33f1557b0675)
* [My Honeypot Caught 4,738 Attacks in 2 Weeks. Here’s What I Learned](https://medium.com/@umasatyanarayana35/my-honeypot-caught-4-738-attacks-in-2-weeks-heres-what-i-learned-5536ae906f9c)

---

## 🌐 Connect With Me

[![Medium](https://img.shields.io/badge/Medium-000000?style=for-the-badge\&logo=medium\&logoColor=white)](https://medium.com/@umasatyanarayana35)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge\&logo=linkedin\&logoColor=white)](https://linkedin.com/in/uma-dhatri)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge\&logo=instagram\&logoColor=white)](https://instagram.com/uma_dhatri)
[![Gmail](https://img.shields.io/badge/Email-D14836?style=for-the-badge\&logo=gmail\&logoColor=white)](mailto:umadhatridurvasula@gmail.com)

🎬 I also write about films at [The Movie Fiend](https://substack.com/@themoviefiend).

---

<p align="center">
  <i>I build security systems, expose them to reality, and study what happens next.</i>
</p>

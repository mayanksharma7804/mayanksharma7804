<div align="center">

# Hi, I'm Mayank Sharma 👋

### Security Engineer in the making · I build tools that detect attacks, not just slides about them

**B.Tech CSE (final year) · AKGEC Ghaziabad · Delhi NCR**

[![Email](https://img.shields.io/badge/Email-mayanksh784%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:mayanksh784@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Mayank%20Sharma-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/mayank-sharma-b0696131a)
![Open to work](https://img.shields.io/badge/Open%20to-2027%20Full--time%20Roles-2ea44f?style=flat-square)

</div>

---

## 🧭 About me

- 🛡️ I work at the point where **security meets software**: detection engineering, SIEM pipelines, and the security of AI agents.
- 🔬 I measure what I build. My projects come with benchmarks, false-positive rates and error analysis, not just a demo.
- 🎯 **Looking for:** Security Engineer · SOC / Detection Engineer · Cloud Security · Backend (Python) roles.
- 🏃 Off-screen: hybrid athlete, and Youth Officer at **Pawzz Foundation** (fundraising and team lead).

---

## 🚀 Featured projects

### 🔐 [AgentGate](https://github.com/mayanksharma7804/Agent-Gate): a runtime security gateway for AI agents (MCP)
A proxy between an AI agent (Claude Desktop, Cursor, VS Code) and its MCP tool servers. It checks every JSON-RPC message, blocks attacks, and sends structured audit events to **Splunk**.

- Detects **tool poisoning, rug pulls, invisible-Unicode injection, SSRF, command injection, secret leaks**, and data exfiltration across tool calls (using taint tracking), all mapped to the **OWASP MCP Top 10**
- Built **AgentGate-Bench**: 60 attack cases plus 112 benign cases from **42 real MCP servers (709 tools)**
- **77% recall · 5% false-positive rate · 0.26 ms p95 added latency**, measured on a frozen test split
- On the same cases it caught **23/31** tool-definition attacks, compared with **6/31** for Cisco's MCP Scanner
- Splunk dashboard with correlation rules, Sigma → SPL detections, CI on Linux + Windows, and a PyPI release pipeline

`Python` `MCP` `Splunk` `pySigma` `ONNX` `pytest` `GitHub Actions`

### 🧠 [FedGuard](https://github.com/mayanksharma7804/FedGuard01): privacy-preserving, attack-resistant federated intrusion detection *(final-year team project)*
Organisations train one shared intrusion-detection model **without sharing raw network data**. FedGuard is a new aggregation method that can tell differential-privacy noise apart from malicious updates.

- CNN-LSTM model trained on **NF-UNSW-NB15-v2** (104K network flows, 10 traffic classes)
- DP-SGD with per-client privacy accounting (ε ∈ {1, 3, 8}), tested against sign-flip and poisoning attackers
- The AutoGM baseline sidelines **27–40% of honest clients**; FedGuard sidelines **at most 10%**, at the same accuracy
- **144 experiment runs** across laptops and Kaggle GPUs, with seeds and configs recorded so every result can be reproduced

`PyTorch` `Flower` `Opacus` `Differential Privacy` `Federated Learning`

### 🧪 [EZBI](https://github.com/mayanksharma7804/EZBI): Ephemeral Zero-Trust Browser Isolation
A Chrome extension that opens untrusted links in a **throwaway Docker container** and streams only the pixels back to you. When you close the tab, the container is destroyed, so malware and session hijacking never reach your machine.

`FastAPI` `Docker` `Chromium` `noVNC` `Chrome Extension`

### 🕵️ [SOC Investigation Lab](https://github.com/mayanksharma7804/SOC-Investigation): attack simulation and detection in Splunk
A Docker lab with an attacker machine and a victim machine. It runs reconnaissance, an SSH brute-force attack and a reverse shell, sends victim telemetry to **Splunk** via Rsyslog, and detects each stage with SPL queries.

`Docker` `Splunk` `Rsyslog` `Python` `Bash`

### 🚦 [Smart Traffic Management System](https://github.com/mayanksharma7804/Smart-Traffic) · [Live site ↗](https://smart-traffic-29aef.web.app/)
A traffic-monitoring web platform for Ghaziabad with live maps, analytics and an admin panel, hosted on Firebase.

`JavaScript` `Firebase` `Leaflet` `Chart.js`

---

## 🛠️ Tech I use

**Security**
![Splunk](https://img.shields.io/badge/Splunk-000000?style=flat-square&logo=splunk&logoColor=white)
![Sigma](https://img.shields.io/badge/Sigma%20Rules-4B32C3?style=flat-square)
![Kali Linux](https://img.shields.io/badge/Kali%20Linux-557C94?style=flat-square&logo=kalilinux&logoColor=white)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=flat-square&logo=wireshark&logoColor=white)
![Nmap](https://img.shields.io/badge/Nmap-0E83CD?style=flat-square)
![OWASP](https://img.shields.io/badge/OWASP-000000?style=flat-square&logo=owasp&logoColor=white)

**Languages**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)

**Backend, ML & infrastructure**
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)

---

## 🔭 Currently building

- 📱 **SSB-Prep-App**: an Android app (Kotlin, Jetpack Compose) for defence aspirants, with timed WAT, SRT, TAT and OIR practice
- 📏 **AgentGate v0.1**: a held-out red-team attack set and a public PyPI release

---

## 📜 Certifications

**Infosys:** Certified Ethical Hacker · Cyber Security & Applied Ethical Hacking  
**Cisco Networking Academy:** Introduction to Cybersecurity  
**Job simulations:** Verizon Cloud Computing Engineer · EA Software Engineering  
**Internship:** Cyber Security Intern at NullClass

---

<div align="center">

**Have a role in security or backend engineering? I'd love to talk. [mayanksh784@gmail.com](mailto:mayanksh784@gmail.com)**

</div>

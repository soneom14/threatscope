<p align="center">
  <img src="assets/banner.svg" alt="OM // ThreatScope — Cybersecurity SOC simulator and CTF gauntlet" width="100%">
</p>

<p align="center">
  <a href="https://soneom14.github.io/threatscope/"><img src="https://img.shields.io/badge/Live-Demo-22c55e?style=for-the-badge" alt="Live demo"></a>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" alt="MIT License">
  <img src="https://img.shields.io/badge/Dependencies-None-brightgreen?style=for-the-badge" alt="No dependencies">
</p>

<p align="center">
  <b>An interactive cybersecurity command center and CTF gauntlet.</b><br>
  Analyze phishing URLs, test password strength, respond to incidents under pressure,<br>
  then capture five flags across terminal forensics, log hunting, JWT security, subnetting, and code audit.
</p>

<p align="center">
  <a href="https://soneom14.github.io/threatscope/"><b>▶ Play the live demo</b></a>
  &nbsp;·&nbsp;
  <a href="#installation">Installation</a>
  &nbsp;·&nbsp;
  <a href="#features">Features</a>
  &nbsp;·&nbsp;
  <a href="#how-to-play">How to play</a>
</p>

---

## Why ThreatScope?

Cybersecurity concepts stick when you **use them under pressure**, not when you memorize definitions.

ThreatScope turns core blue-team and security-engineering skills into a playable, zero-install web app:

- Spot phishing infrastructure before entering credentials
- Understand why long passphrases beat complex passwords
- Make incident-response decisions like a SOC analyst
- Read auth logs and reconstruct an intrusion chain
- Recognize real-world flaws such as JWT `alg: "none"` and SQL injection
- Practice subnetting until network addresses become automatic

Everything runs **locally in your browser**. No backend, no account, no data leaves your device.

---

## Features

### Level 1 — SOC Command Center

<p align="center">
  <img src="assets/level1-soc.svg" alt="ThreatScope Level 1 SOC Command Center features" width="92%">
</p>

| Module | What it does |
|---|---|
| **Global attack surface** | Animated canvas attack map with arcs converging on a Pune SOC, a streaming security feed, threat levels, and an attack-surge mode |
| **PhishCheck** | Heuristic phishing-URL analyzer that flags raw IP hosts, punycode, brand impersonation, high-abuse TLDs, deep subdomains, missing HTTPS, and urgency language — with an explained 0–100 risk score |
| **Password Lab** | Estimates password entropy and offline crack time at 10 billion guesses per second |
| **Incident Response** | Five on-call scenarios covering brute force, phishing, ransomware, exposed databases, and USB baiting |
| **Decode Lab** | Base64 encode/decode, SHA-256 hashing, and Caesar-cipher brute force |

### Level 2 — CTF Gauntlet

<p align="center">
  <img src="assets/level2-ctf.svg" alt="ThreatScope Level 2 CTF Gauntlet challenges" width="92%">
</p>

Five flags, **1000 points**. Hints cost 25 points and wrong answers cost 10.

| # | Challenge | Skill tested |
|---|---|---|
| 1 | **The Ghost Server** | Terminal navigation, hidden files, Base64 decoding |
| 2 | **Log Hunt** | Auth-log analysis, password spraying, privilege escalation, data exfiltration |
| 3 | **The Forged Admin** | JWT structure and the `alg: "none"` authentication bypass |
| 4 | **Subnet Strike** | CIDR block sizes and network-address calculation, with freshly generated problems |
| 5 | **Code Audit Boss** | SQL injection recognition and parameterized-query remediation |

Ranks progress from **Script Kiddie** to **SOC Legend**.

---

## Installation

ThreatScope has **no dependencies and no build step**. Choose whichever option suits you.

### Option 1 — Play online (recommended)

Open the live demo:

**https://soneom14.github.io/threatscope/**

### Option 2 — Clone and open

```bash
git clone https://github.com/soneom14/threatscope.git
cd threatscope
```

Then open `index.html` in any modern browser:

```bash
# macOS
open index.html

# Linux
xdg-open index.html

# Windows (PowerShell)
start index.html
```

### Option 3 — Run a local server

Useful if you want to test changes exactly as they would behave when hosted:

```bash
git clone https://github.com/soneom14/threatscope.git
cd threatscope
python3 -m http.server 8000
```

Then visit:

```text
http://localhost:8000
```

Stop the server with `Ctrl + C`.

> **Requirements:** any modern browser. Python 3 is only needed for Option 3. Node.js is not required.

---

## How to play

1. Start on the **attack map** and trigger an attack surge.
2. Open **PhishCheck** and compare a suspicious URL with a legitimate one.
3. Test a weak password and a long passphrase in the **Password Lab**.
4. Complete the **Incident Response** scenarios.
5. Move to the CTF tabs and capture all five flags:
   - Terminal: start with `help`
   - Log Hunt: find the external attacker IP
   - JWT: decode the token before choosing a fix
   - Subnet: calculate the network address for the generated host
   - Code Audit: choose the remediation that separates code from data
6. Aim for **900+ points** to earn the SOC Legend rank.

---

## Project structure

```text
threatscope/
├── index.html              # Complete app: UI, styles, simulation, tools and CTF logic
├── README.md               # Project documentation
├── LICENSE                 # MIT License
└── assets/
    ├── banner.svg          # Repository banner
    ├── level1-soc.svg      # Level 1 feature preview
    └── level2-ctf.svg      # Level 2 CTF preview
```

## Tech stack

- **HTML5** for structure
- **CSS3** for the responsive dark SOC interface
- **Vanilla JavaScript** for simulation, analysis tools, scoring, and challenges
- **Canvas API** for the animated attack map
- **Web Crypto API** for SHA-256 hashing
- **GitHub Pages** for hosting

## Security note

ThreatScope is an educational simulator. The terminal, logs, tokens, and vulnerable code are intentionally crafted training scenarios. Use the techniques only on systems you own or are authorized to test.

## Roadmap

- [ ] Level 3: multi-stage incident with branching consequences
- [ ] More CTF categories: DNS, HTTP headers, Linux permissions, and cryptography
- [ ] Timed mode and shareable score card
- [ ] Additional PhishCheck signals and explainability
- [ ] Accessibility and keyboard-navigation improvements

## Contributing

Issues and pull requests are welcome. Good contributions include new incident scenarios, additional CTF challenges, clearer explanations, and UI polish. Please keep the project dependency-free so it remains instant to run anywhere.

## 👤 Author

<div align="center">

<a href="https://github.com/soneom14"><img src="https://github.com/soneom14.png" width="80" alt="Om Sone on GitHub" style="border-radius: 50%;"></a>

### [Om Sone](https://github.com/soneom14)

Cybersecurity student · MIT ADT University, Pune · building India's affordable cyber-range for colleges

Aspire Leaders Program 2026 graduate · SciX India Hackathon prototype round

[![GitHub followers](https://img.shields.io/github/followers/soneom14?style=social)](https://github.com/soneom14)
[![ThreatScope stars](https://img.shields.io/github/stars/soneom14/threatscope?style=social)](https://github.com/soneom14/threatscope)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Om%20Sone-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/om-sone-ba591a352/)

[GitHub Profile](https://github.com/soneom14) · [💼 LinkedIn — Om Sone](https://www.linkedin.com/in/om-sone-ba591a352/) · [🔭 ThreatScope Live Demo](https://soneom14.github.io/threatscope/) · [🛡️ PacketGuard (sister project)](https://soneom14.github.io/-PacketGuard/) · [PacketGuard Repo](https://github.com/soneom14/-PacketGuard)

</div>

## License

This project is licensed under the [MIT License](LICENSE).

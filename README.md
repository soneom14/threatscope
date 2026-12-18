# OM // ThreatScope

An interactive cybersecurity command center and CTF gauntlet, built by **om sone** ([@soneom14](https://github.com/soneom14)) — MIT ADT University, Pune.

No build step, no dependencies. Open `index.html` in any browser and play.

## Level 1 — SOC Command Center

- **Live attack simulation** — animated attack arcs converging on a Pune SOC, with a streaming security feed and surge mode
- **PhishCheck** — heuristic phishing-URL analyzer (IP hosts, punycode, brand impersonation, high-abuse TLDs, urgency language) with an explained risk score
- **Password Lab** — entropy estimation and offline crack-time calculation
- **Incident Response game** — five on-call scenarios graded like a real SOC
- **Decode Lab** — Base64, SHA-256, and Caesar brute-force

## Level 2 — CTF Gauntlet

Five flags, 1000 points, hints cost 25, wrong answers cost 10:

1. **Terminal forensics** — find and decode a hidden flag on a simulated box
2. **Log hunt** — identify the attacker in an auth log
3. **Forged JWT** — spot the `alg: "none"` flaw and the correct fix
4. **Subnet strike** — live-generated network-address problems
5. **Code audit** — find the SQL injection and choose the real remediation

Ranks run from *Script Kiddie* to *SOC Legend*.

## Why I built it

Cybersecurity concepts stick when you use them under pressure. ThreatScope turns phishing analysis, log forensics, JWT security, subnetting, and secure coding into something you can play, break, and learn from in ten minutes.

## Tech

Vanilla HTML, CSS, and JavaScript. Canvas for the attack map, Web Crypto for SHA-256. Everything runs locally — no data leaves the browser.

## License

MIT

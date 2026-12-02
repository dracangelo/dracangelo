# Hi, I'm Kelvin 👋

**Security engineer focused on detection engineering, security tooling, and GRC.**
I build things that find problems (scanners, detections, email filters) and the documents that turn those findings into decisions (gap analyses, policies, playbooks).

I also build for the web, so my tools ship with usable dashboards and APIs, not just CLIs.

📫 Reach me: `kelvinmbuguaw@gmail.com` ·

---

## Featured projects

| Project | What it is | Stack |
|---|---|---|
| 🔭 [**enumscan**](https://github.com/dracangelo/upgraded-fiesta) | Scope-locked reconnaissance and enumeration framework for **authorized** assessments. Event-driven engine, port scanning and service fingerprinting, HTTP/TLS/API enumeration, vulnerability prioritization with NVD, CISA KEV and EPSS, a Lua/gRPC plugin SDK, and a local dashboard. | Go, SQLite/PostgreSQL |
| 🛡️ [**detection-rules**](https://github.com/dracangelo/detection-rules) | Detection-as-code for Windows. Sigma rules mapped to MITRE ATT&CK, each with sample logs and tests, linted with `sigma-cli` on every push, and validated against Atomic Red Team simulations in an isolated lab. | Sigma, YAML, GitHub Actions |
| 📧 [**email-security-gateway**](https://github.com/dracangelo/email-security-gateway) | Automated email triage that filters threats before they reach employee inboxes. | Python |
| 🧪 [**wazuh**](https://github.com/dracangelo/wazuh) | Custom Wazuh detection rules. | Wazuh, XML |
| 🖥️ [**noc**](https://github.com/dracangelo/noc) | Working NOC simulator. | |

### GRC and policy work

| Project | What it is |
|---|---|
| 📊 [**gap-analysis**](https://github.com/dracangelo/gap-analysis) | Gap analysis of fictional companies, using data modeled to be as realistic as possible. |
| 🚨 [**incident-response**](https://github.com/dracangelo/incident-response) | Incident response playbook. |
| 📝 [**password-policy-checker**](https://github.com/dracangelo/password-policy-checker) | Security policy writing (Acceptable Use and Incident Response policy) for a fictional company. |

---

## What I care about in my own tools

Taken from how enumscan is built:

- **Authorization first.** Targets must match a configured scope before any module runs. Intrusive checks sit behind a second gate that is off by default.
- **Fail closed.** Missing keys, unconfigured secret providers and unverified plugins stop the run instead of degrading silently.
- **Protect the evidence.** Scan data is encrypted at rest (AES-256-GCM), secrets are stored as redacted fingerprints, and state-changing API calls are audit-logged.
- **Supply chain.** Release artifacts are signed and carry build-provenance attestations. CI runs CodeQL, dependency review and `govulncheck`.
- **Say what's heuristic.** Reports label inferred findings as inferred and never present them as confirmed compromise.

---

## Toolbox

**Security:** Detection engineering (Sigma, Wazuh, MITRE ATT&CK, Atomic Red Team) · Splunk/SPL · Recon and enumeration · Email security (SPF/DKIM/DMARC) · Vulnerability prioritization (CVSS, EPSS, KEV) · GRC (gap analysis, policy, IR)

**Build:** Go · Python · HTML/CSS/JavaScript · SQL · Docker · GitHub Actions

---

## Currently

- Hardening enumscan's operational safety controls and data protection
- Extending email-security-gateway toward a production-ready single-tenant deployment
- Growing my detection-rules coverage and test suite

<sub>All offensive tooling here is built for authorized testing and lab use only.</sub>

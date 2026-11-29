# BSCP Exam Playbook & Notes

> A decision-driven methodology for the **Burp Suite Certified Practitioner (BSCP)** exam — recon, a per-stage decision map, and a deep-dive walkthrough for every major web-vulnerability class.

[![Docs](https://img.shields.io/badge/docs-online-2ea44f?logo=readthedocs&logoColor=white)](https://mrr10.github.io/bscp-notes/) ![Focus](https://img.shields.io/badge/exam-BSCP-orange) ![Tooling](https://img.shields.io/badge/tooling-Burp%20Suite%20Pro-ff6633) ![License](https://img.shields.io/github/license/MrR10/bscp-notes?color=blue) ![Last commit](https://img.shields.io/github/last-commit/MrR10/bscp-notes)

> 📖 **Read these notes as a searchable site → [mrr10.github.io/bscp-notes](https://mrr10.github.io/bscp-notes/)** — instant search, dark mode, all 17 vulnerability playbooks.

These are structured study notes for the BSCP. The idea is simple: **don't memorise payloads, navigate decisions.** You read the signal the app gives you, follow the branch to the right vulnerability class, then open that class's page. Every page is built to *teach*, not just list — *why the bug exists → the one rule → a decision tree → the method with the reasoning → how to read the response → failure modes.*

---

## The exam at a glance

| | |
|---|---|
| **Duration** | 4 hours |
| **Targets** | 2 vulnerable apps (the practice exam has 1) |
| **Structure** | 3 stages per app, completed in order |
| **Open book** | Yes — username/password wordlists and the XSS cheat sheet are provided |
| **The victim** | A simulated user browsing **Chromium** — XSS must fire in Chrome |
| **Network** | Outbound from targets is blocked except **Burp Collaborator** and the exploit server |
| **Discovery** | Vulnerable pages are **not hidden** — you never need to guess folder/parameter names |
| **Requirement** | A valid Burp Suite **Professional** licence at exam time |

---

## How the exam works — the master flow

```mermaid
flowchart TD
  A["2 apps · 4 hours · open book"] --> B["Recon each app: map every page + insertion point"]
  B --> C["Targeted scan: key requests only"]
  C --> D["STAGE 1 — Get ANY user account"]
  D --> E["STAGE 2 — Reach /admin"]
  E --> F["STAGE 3 — Read /home/carlos/secret"]
  F --> G["Submit solution"]
```

The three stages are a **staircase** — you can't reach `/admin` without a user account, and you can't read the file without admin. If an exploit "won't work," you're often standing on the wrong step: re-check that the previous stage is genuinely complete.

> **Classes aren't locked to a stage.** SQLi might be your Stage-1 foothold *or* your Stage-3 file read; XSS can take a user in Stage 1 or the admin in Stage 2. The groupings below show where each class most often earns its keep — not a rule.

> **Read [The BSCP mindset & method](methodology/mindset.md) first.** It's the heart of this repo — how to *think* across the three stages, how to read a response instead of spraying payloads, and the stuck-protocol for when you hit a wall. Every other page is detail underneath it. Then see the [worked solve](walkthrough/example-solve.md) to watch the method chain all three stages.

---

## Contents

### Methodology
- [**The BSCP mindset & method**](methodology/mindset.md) — how to think across the three stages, read responses, and the stuck-protocol (**start here**)
- [Recon — map before you attack](methodology/recon.md)
- [Exam strategy — time budget, tooling, common mistakes](methodology/exam-strategy.md)
- [Burp & exam prep](setup/burp-prep.md) — extensions, settings, provided wordlists/cheat-sheet, pre-exam checklist
- [Per-app tracking template](reporting/tracking-template.md) — keep the three-stage chain and your credentials straight (doubles as a writeup skeleton)
- [**Worked solve — the mindset in motion**](walkthrough/example-solve.md) — a full fictional app, recon → user → admin → reading the secret, narrated
- [**References & further reading**](references/external-resources.md) — PortSwigger Academy per vulnerability class, plus HackTricks, PayloadsAllTheThings, and the botesjuan study guide

### Stage 1 — Foothold (get any user account)
- [Cross-Site Scripting (XSS)](vulns/xss.md)
- [SQL Injection](vulns/sql-injection.md)
- [Authentication & Brute-Force](vulns/authentication.md)
- [Web Cache Poisoning](vulns/web-cache-poisoning.md)
- [Host Header Attacks](vulns/host-header.md)
- [HTTP Request Smuggling](vulns/request-smuggling.md)

### Stage 2 — Privilege escalation (reach `/admin`)
- [Broken Access Control / IDOR](vulns/access-control.md)
- [JWT Attacks](vulns/jwt.md)
- [CSRF](vulns/csrf.md)
- [Prototype Pollution](vulns/prototype-pollution.md)
- [API / GraphQL / CORS](vulns/api-graphql-cors.md)
- *(SQL Injection — often the admin-hash workhorse here)*

### Stage 3 — Data exfiltration (read the secret)
- [Server-Side Template Injection (SSTI)](vulns/ssti.md)
- [OS Command Injection](vulns/command-injection.md)
- [Path Traversal / LFI](vulns/path-traversal.md)
- [XML External Entity (XXE)](vulns/xxe.md)
- [Server-Side Request Forgery (SSRF)](vulns/ssrf.md)
- [Insecure Deserialization](vulns/deserialization.md)
- *(Prototype pollution — server-side; SQLi — file read)*

---

## How to use these notes

1. **Recon the app** with [`methodology/recon.md`](methodology/recon.md) and list every insertion point.
2. **Identify the stage** you're on and open the matching section above.
3. **Match the signal** you observe to a branch in that stage, and open the class page.
4. **Follow the walkthrough** on that page: confirm the bug, then exploit it.
5. Keep [`exam-strategy.md`](methodology/exam-strategy.md) in mind for time budget and the mistakes that lose exams.

Every payload in these notes is a **context template** — identify the exact context/engine/DBMS first, then adapt. For an exact worked solution to a specific lab, pair these notes with the official PortSwigger Academy solutions.

---

## References

📚 Full categorised list: **[References & further reading](references/external-resources.md)** — PortSwigger Academy linked per vulnerability class, plus the key external guides.

- [PortSwigger Web Security Academy — all labs](https://portswigger.net/web-security/all-labs)
- [BSCP — how to prepare & exam hints](https://portswigger.net/web-security/certification/how-to-prepare)
- [PortSwigger XSS cheat sheet](https://portswigger.net/web-security/cross-site-scripting/cheat-sheet)
- [PortSwigger SQL injection cheat sheet](https://portswigger.net/web-security/sql-injection/cheat-sheet)
- [PayloadsAllTheThings](https://swisskyrepo.github.io/PayloadsAllTheThings/)
- [botesjuan/Burp-Suite-Certified-Practitioner-Exam-Study](https://github.com/botesjuan/Burp-Suite-Certified-Practitioner-Exam-Study) — exhaustive community notes

---

## Disclaimer

These notes target **PortSwigger's deliberately vulnerable Web Security Academy labs** and the **BSCP exam environment**. Only ever test systems you are explicitly authorised to test.

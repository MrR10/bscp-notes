# References & further reading

Curated external resources for the BSCP. The exam is built directly on PortSwigger's
own material, so the Web Security Academy is the primary reference — the links below
map to the vulnerability playbooks in these notes (links verified Nov 2026).

> **Exam reminder:** the BSCP **bans AI/LLM assistance**. It's open-book for your own
> notes and PortSwigger's material — use these to prepare, not during the exam.

---

## 🎯 Start here (BSCP-specific)

- **[PortSwigger Web Security Academy](https://portswigger.net/web-security)** — free, authoritative, and the exact source material the exam draws from. Work the labs, not just the reading.
- **[All Academy labs](https://portswigger.net/web-security/all-labs)** — the full lab index; aim to clear the *Practitioner*-level labs in every category.
- **[BSCP certification page](https://portswigger.net/web-security/certification)** — official exam format, booking, and the practice exam.
- **[botesjuan — BSCP Exam Study](https://github.com/botesjuan/Burp-Suite-Certified-Practitioner-Exam-Study)** — the community's go-to field guide for exam-day tactics and gotchas.
- **[Burp Suite documentation](https://portswigger.net/burp/documentation)** — know your tool: Repeater, Intruder, Turbo Intruder, and the extensions you'll rely on.

## 📚 General web-hacking references

- **[HackTricks — Pentesting Web](https://book.hacktricks.wiki/en/network-services-pentesting/pentesting-web/index.html)** — broad checklists and bypasses across every class.
- **[PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings)** — the payload/bypass encyclopaedia.
- **[OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)** — concise, correct guidance per topic.
- **[OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)** — a structured testing methodology.

## 🧩 By vulnerability class (maps to the playbooks)

Each links to the PortSwigger topic that the matching playbook in this repo is built around.

- **Access control / IDOR** → <https://portswigger.net/web-security/access-control>
- **Authentication** → <https://portswigger.net/web-security/authentication>
- **SQL injection** → <https://portswigger.net/web-security/sql-injection>
- **Cross-site scripting (XSS)** → <https://portswigger.net/web-security/cross-site-scripting>
- **CSRF** → <https://portswigger.net/web-security/csrf>
- **SSRF** → <https://portswigger.net/web-security/ssrf>
- **XXE injection** → <https://portswigger.net/web-security/xxe>
- **Server-side template injection** → <https://portswigger.net/web-security/server-side-template-injection>
- **OS command injection** → <https://portswigger.net/web-security/os-command-injection>
- **Path traversal** → <https://portswigger.net/web-security/file-path-traversal>
- **Insecure deserialization** → <https://portswigger.net/web-security/deserialization>
- **HTTP request smuggling** → <https://portswigger.net/web-security/request-smuggling>
- **Prototype pollution** → <https://portswigger.net/web-security/prototype-pollution>
- **JWT attacks** → <https://portswigger.net/web-security/jwt>
- **API testing / GraphQL** → <https://portswigger.net/web-security/api-testing> · <https://portswigger.net/web-security/graphql>
- **CORS** → <https://portswigger.net/web-security/cors>
- **Host header attacks** → <https://portswigger.net/web-security/host-header>
- **Web cache poisoning** → <https://portswigger.net/web-security/web-cache-poisoning>

---

*See also the in-repo [methodology & mindset](../methodology/mindset.md) and the [worked solve](../walkthrough/example-solve.md).*

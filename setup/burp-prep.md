# Burp & exam prep

[← Back to index](../README.md)

The BSCP exam is fought **entirely in Burp Suite Professional** — there's no Kali tool-staging like OSCP, so "setup" here means having the right extensions, settings, and provided resources ready *before* the clock starts. Do this the day before, not at minute zero.

> This is the BSCP analogue of OSCP's `setup.sh` — BSCP's tooling is GUI (Burp extensions + config), so it's a checklist rather than a script.

## 1. Burp Suite Professional (required)

You **cannot** sit the exam on Community Edition — the exam needs the Scanner, Intruder at full speed, and Collaborator, all Pro-only. Confirm your licence is active well before exam day.

## 2. Extensions (BApp Store — install & test these now)

| Extension | Why you need it |
|---|---|
| **Param Miner** | finds unkeyed headers/params → [web cache poisoning](../vulns/web-cache-poisoning.md), hidden parameters |
| **HTTP Request Smuggler** | detects + builds CL.TE/TE.CL/H2 desync → [request smuggling](../vulns/request-smuggling.md) (does the byte math for you) |
| **JWT Editor** | sign/forge/tamper tokens → [JWT attacks](../vulns/jwt.md) |
| **Turbo Intruder** | fast, scriptable brute/fuzz when Intruder is too slow |
| **Hackvertor** | inline encoding/decoding/encryption in requests (handy for filter bypasses) |
| **Collaborator Everywhere** *(optional)* | auto-injects Collaborator payloads to surface blind bugs during browsing |

**DOM Invader** is built into Burp's browser — enable it (Burp's browser → extensions) for [DOM XSS](../vulns/xss.md) and [prototype pollution](../vulns/prototype-pollution.md) source→sink tracing. Test every extension loads cleanly *before* exam day.

## 3. Settings to get right

- **Scope:** add the target app to scope and set Burp to log/intercept in-scope only — keeps the site map and history clean across two apps.
- **Use Burp's browser** for testing payloads: the victim runs **Chromium**, so if a vector fires in Burp's Chromium-based browser, it fires for the victim.
- **Intruder:** Pro removes the throttle — but mind lab rate-limits. Have resource pools ready for parallel work across two apps.
- **Repeater:** know the **"Update Content-Length"** toggle (turn it **off** for [request smuggling](../vulns/request-smuggling.md)).

## 4. Provided resources — load them before you start

The exam gives you three things; have them ready in Intruder:

- **Username wordlist** and **password wordlist** → load as Intruder payload lists for [authentication](../vulns/authentication.md) enumeration/brute-force and spraying.
- **XSS cheat sheet** → the tag/event lists are built for the allowed-tags/events enumeration method ([XSS](../vulns/xss.md)); keep it open.

## 5. The two outbound channels (the only ones that work)

Targets can reach **only** the exploit server and Burp Collaborator — build every exfil around them:

- **Exploit server:** hosts your attacker pages (XSS delivery, CSRF forms, malicious DTDs) and shows an **access log** where stolen tokens/cookies land. Know how to host a page and read the log fast.
- **Burp Collaborator:** your out-of-band oracle — DNS/HTTP pingbacks for blind SQLi, blind XXE, SSRF, blind command injection. Click "Copy to clipboard" to generate a payload domain.

## 6. Pre-exam checklist

```text
[ ] Burp Suite Professional licence active
[ ] Param Miner, HTTP Request Smuggler, JWT Editor, Turbo Intruder, Hackvertor installed + tested
[ ] DOM Invader enabled in Burp's browser
[ ] username + password wordlists saved and loadable in Intruder
[ ] XSS cheat sheet open in a tab
[ ] confirmed Burp's browser works for testing (Chromium)
[ ] know how to: host an exploit-server page, read its access log, generate a Collaborator payload
[ ] Repeater "Update Content-Length" toggle located
[ ] note-taking app ready (see the tracking template)
[ ] quiet environment + webcam/ID ready (auto-proctored)
```

Everything else is on the technique pages. Walk in with the tools loaded and the method ([mindset](../methodology/mindset.md)) in your head.

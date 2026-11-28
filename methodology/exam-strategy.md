# Exam strategy

[← Back to index](../README.md) · Pair with the [mindset page](mindset.md).

## Format

| | |
|---|---|
| **Duration** | 4 hours, auto-proctored (ID check) |
| **Targets** | 2 web apps (the practice exam has 1) |
| **Structure** | 3 stages per app, in order: user account → `/admin` → read `/home/carlos/secret` |
| **Open book** | Yes — username/password wordlists and the XSS cheat sheet are provided |
| **Victim** | A simulated user browsing **Chromium** — XSS must fire in Chrome |
| **Outbound** | Blocked from targets except **Burp Collaborator** and the exploit server |
| **Pass** | Solve both apps fully; you need a valid Burp Suite **Professional** licence |

## The staircase logic (why order matters)

The three stages are a **staircase**, and that shapes everything. You can't reach `/admin` without a user account, and you can't read the secret without admin. Two consequences:

- **If an exploit "won't work," suspect the stair, not the payload.** A failing Stage-3 file-read is very often because you don't actually hold the admin session you assumed — re-confirm the previous stage before debugging the current one.
- **Each stage is a fresh puzzle.** The bug that got you a user account tells you nothing about how admin is gated. Re-enumerate the new surface at each step (what does the admin panel expose that the user view didn't?).

## Tooling

Burp Suite **Professional** is required. Load up front: **Param Miner**, **HTTP Request Smuggler**, and use **DOM Invader** (Burp's browser) for DOM XSS and client-side prototype pollution. The **exploit server** hosts your attacker pages and shows an access log (where exfiltrated data lands); **Collaborator** is your out-of-band oracle for blind bugs. These two are the only outbound the targets can reach — build around them.

## Time management

| Window | Focus |
|---|---|
| 0:00–0:20 | Recon both apps; list insertion points; queue targeted scans |
| 0:20–1:40 | App 1: push through all three stages |
| 1:40–3:00 | App 2: all three stages |
| 3:00–3:40 | Finish whichever stage you're closest on; let scan results guide you |
| 3:40–4:00 | Buffer — re-test flaky exploits, confirm both secrets submitted |

- **If one stage eats more than ~40 minutes, switch apps.** A fresh target usually hands you an easier win and resets your thinking; come back to the stuck one later.
- **Prefer non-interactive routes** (server-side) over waiting on the simulated victim — faster and more reliable (see [mindset](mindset.md)).
- **Confirm before you build.** The HttpOnly cookie-stealer that can never work is the classic time-sink; five seconds reading `Set-Cookie` saves it.

## Note-taking

Keep per-app notes: every insertion point, every credential/token found, every working payload, and **which stage each belongs to**. You'll chain three bugs per app — losing track of a Stage-1 credential you need again in Stage 2 is a common, avoidable waste.

## Common ways people lose the exam

- **Spraying payloads without reading the response** — the #1 mistake; read how your input reflects/returns *first*.
- **Building exfil before confirming the bug fires** — debug one unknown at a time.
- **Ignoring HttpOnly** — cookie-stealers against HttpOnly sessions silently return nothing.
- **Guessing the injection context** instead of reading where the marker landed.
- **Full-scanning** — it won't finish; scan selected insertion points.
- **Skipping a stage** — a failing exploit often means the previous stage isn't really complete.
- **Stale CSRF tokens / no baseline** — makes working exploits read as broken.

# Exam strategy — tips, mistakes, time budget

[← Back to index](../README.md)

## Golden tips

- **Non-interactive exploits first.** In Stage 1, a server-side route (SQLi, cache poisoning, host header, smuggling) beats waiting on the simulated victim — it's faster and more reliable, and often feeds later stages.
- **Exploit-server delivery only when a victim is actually required.** If a non-interactive route exists, take it.
- **Confirm with a dummy value.** Test a payload against a harmless test cookie / your own account before firing at a real session, so you debug the exploit, not the target.
- **Carlos isn't always the target.** A weaker account may be the intended foothold — enumerate users, don't fixate.
- **Valid accounts leak.** Different error messages, response lengths, or timings reveal real usernames.
- **Read the source.** Dev comments, JS sinks, and exposed `.git` hand you paths and bugs for free.
- **Grind mystery labs.** They train the identify-the-vuln reflex that actually costs you time on exam day.

## Common ways people lose the exam

- **Thrashing between approaches.** One branch per time block; abandoning a confirmed vuln burns the clock twice.
- **Building exfil before confirming the bug fires.** Debug one unknown at a time.
- **Ignoring HttpOnly.** Cookie-stealers against HttpOnly sessions silently return nothing.
- **Guessing the injection context.** Read the sink / JS; craft the minimal breakout.
- **Full-scanning the app.** It won't finish — scan selected insertion points only.
- **Skipping a stage.** If an exploit refuses to land, verify the previous stage is truly complete.
- **Stale CSRF tokens in Repeater.** Refetch the form for a fresh token when results stop making sense.
- **Guessing paths.** Vulnerable pages aren't hidden — brute-forcing directory names means you've misread the challenge.

## A time budget that leaves slack

Two apps in four hours. The discipline is finishing an app's three stages, not perfecting one bug.

| Window | Focus |
|--------|-------|
| 0:00–0:20 | Recon both apps, targeted scans queued, insertion points listed. |
| 0:20–1:30 | App 1: push through all three stages. |
| 1:30–2:40 | App 2: all three stages. |
| 2:40–3:40 | Finish whichever stage you're stuck on; let scanner results guide you. |
| 3:40–4:00 | Buffer — re-test flaky exploits, confirm both secrets submitted. |

> If one stage eats more than ~40 minutes, switch to the other app and come back. A fresh target often hands you an easier win and resets your thinking.

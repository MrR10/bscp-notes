# Per-app tracking template

[← Back to index](../README.md)

BSCP is **auto-graded** — you submit `/home/carlos/secret` and the app marks itself solved, so there's **no written report** like OSCP. But you still chain *three bugs per app across two apps*, and losing track of a credential or insertion point you need again is a real, avoidable time-sink. Fill this in **as you go**.

> This is the BSCP analogue of OSCP's report template. It's a working tracker, not a deliverable — but it also doubles as a **lab-writeup skeleton** if you document labs for a blog or portfolio afterward.

Copy this block once per app.

---

## App &lt;1 / 2&gt; — &lt;base URL&gt;

### Recon — insertion points
```text
[ ] whole app browsed logged-out AND logged-in; site map populated
[ ] JS read for DOM sinks + hidden endpoints

Insertion points (param / header / cookie / JSON field -> which request):
  -
  -
Baselines captured (request -> status/length):
  -
Admin gate (Stage 2 lead — how is /admin protected?):
  -
Admin features that touch FS/OS (Stage 3 lead):
  -
```

### Credentials & tokens found (reuse these everywhere)
| Value | Type | Source | Works on / stage |
|---|---|---|---|
| | | | |
| | | | |

### Stage 1 — user account
```text
Vulnerability / route:
How the response confirmed it (what I read):
Foothold steps (the working payload/requests):
Account obtained:
```

### Stage 2 — reach /admin
```text
How admin was gated:
Vulnerability / route:
Exploit steps:
Admin access confirmed (what the response showed):
```

### Stage 3 — read /home/carlos/secret
```text
Admin feature abused:
Vulnerability / route:
Exploit steps:
SECRET:
Submitted? [ ]
```

---

## Quick discipline reminders

- **Read the response before the next payload** — note *what signal* confirmed each step, not just the payload.
- **Confirm before you build** — HttpOnly? bug actually fires? right stair? (see [mindset](../methodology/mindset.md)).
- **Every credential is a master key** — try it across every service and the other app.
- **Stuck 15 min?** run the [stuck-protocol](../methodology/mindset.md#the-stuck-protocol-what-to-do-at-a-wall), then switch apps.

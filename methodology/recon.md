# Recon — before you attack anything

[← Back to index](../README.md)

Fifteen minutes here saves an hour later. The goal of recon is a **complete list of insertion points**, not a solved stage.

## 1. Map the surface

- Browse every page with Burp proxying so the **site map** fills in.
- Log in with any account you're given (often `wiener:peter`) and browse again — authenticated pages differ.
- Note each feature: search, account, post/comment, upload, cart, API, admin.

## 2. Content discovery

Pages aren't hidden, but the hints to them are scattered around.

- Burp content discovery / **ffuf** with a sensible wordlist.
- `/robots.txt`, `/sitemap.xml`, and an exposed `/.git` (reconstruct source).
- Read JS files and HTML comments for dev notes, hidden endpoints, and DOM sinks.

## 3. Targeted scanning (not a full scan)

A full-app scan won't finish in time. Right-click individual requests → **Scan**, focusing on the loudest points, and let passive + active checks flag the obvious issues while you reason about the rest.

- Scan: the search request, each account/profile update, login, any upload, and anything carrying serialized, XML, or JSON-merge data.
- Use **Scan defined insertion points** on specific parameters you suspect; try **XInclude** where input lands in server-side XML.
- Treat findings as leads to confirm manually — the exam wants **exploitation**, not a scanner report.

## The objective each app

| Stage | Goal |
|------|------|
| **1 — Foothold** | Get access to any user account (a session). |
| **2 — Privilege escalation** | Use that account to reach the admin interface at `/admin`. |
| **3 — Data exfiltration** | Use admin to read `/home/carlos/secret` and submit it. |

Work them in order — each unlocks the next.

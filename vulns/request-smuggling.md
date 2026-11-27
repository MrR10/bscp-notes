# HTTP Request Smuggling

[← Back to index](../README.md) · Stage 1 (capture a session) / Stage 2 (reach `/admin`)

The fiddliest class on the exam. When the front-end and back-end disagree on where a request ends, you can prefix the **next** user's request. Lean on the **HTTP Request Smuggler** extension — hand-counting bytes is how this goes wrong.

> **The one rule:** **Find** a front-end/back-end parsing disagreement (CL vs TE, or an HTTP/2 downgrade) → **confirm** it with a differential response (not just timing) → **weaponize** by smuggling a prefix onto the next request.

## Decision tree

```mermaid
flowchart TD
  A["Which protocol to the front-end?"] --> H1["HTTP/1.1"]
  A --> H2["HTTP/2"]
  H1 --> DET["Run Smuggler probe / timing test"]
  DET --> CLTE["CL.TE"]
  DET --> TECL["TE.CL"]
  H2 --> DG["Front-end downgrades to 1.1?"]
  DG -->|yes| DESYNC["H2.CL or H2.TE desync"]
  DG -->|rewrites headers| CRLF["H2 CRLF injection"]
  CLTE --> CONF["Confirm with differential response"]
  TECL --> CONF
  DESYNC --> CONF
  CRLF --> CONF
  CONF --> G{"Goal?"}
  G -->|reach admin| BYP["Prefix a restricted path"]
  G -->|take a session| CAP["Capture next user's request"]
  G -->|hit the victim| XSSD["Smuggle reflected XSS"]
```

## 1. The mechanism

- **Content-Length (CL):** body is N bytes. **Transfer-Encoding: chunked (TE):** body ends at a `0`-size chunk.
- Send both, obfuscate one so only one server honours it → they disagree on the boundary.
- **CL.TE** = front uses CL, back uses TE. **TE.CL** = the reverse. **TE.TE** = both support TE, one is tricked.

## 2. Detect

- Automated: right-click → **HTTP Request Smuggler → Smuggle probe**. It computes the exact lengths humans get wrong.
- Manual timing (CL.TE): a back-end waiting for a chunk that never arrives **hangs**.

> **Disable Repeater's "Update Content-Length"** and send over HTTP/1.1 for manual tests, or your lengths get rewritten.

## 3. CL.TE and TE.CL

```http
# CL.TE  (front=CL, back=TE) — trailing 'G' prefixes the next request
POST / HTTP/1.1
Host: TARGET
Content-Length: 6
Transfer-Encoding: chunked

0

G
```

```http
# TE.CL  (front=TE, back=CL) — let the extension compute chunk sizes
POST / HTTP/1.1
Host: TARGET
Content-Length: 4
Transfer-Encoding: chunked

5c
GPOST /admin HTTP/1.1
...
0

```

```http
# TE obfuscation (TE.TE) — hide TE from one parser
Transfer-Encoding: xchunked
Transfer-Encoding:[tab]chunked
Transfer-Encoding: chunked
Transfer-Encoding: x
```

## 4. HTTP/2 desync

If the front-end speaks HTTP/2 to you but **downgrades to 1.1** behind it, the explicit length is lost:

- **H2.CL / H2.TE:** declare a CL/TE the downgraded back-end obeys (Smuggler's HTTP/2 probes find these).
- **H2.CRLF injection:** inject `\r\n` inside an HTTP/2 header value to split a header or smuggle a request line after downgrade.

## 5. Weaponize

- **Reach a restricted path (Stage 2):** smuggle a prefix for `/admin` so the back-end serves it past the front-end's access control.
- **Capture a user's request (Stage 1):** smuggle a prefix that appends the victim's next request (and session cookie) into a field you can read back (a comment, your account page).
- **Deliver reflected XSS / response-queue poisoning:** a smuggled request whose response carries your XSS reaches the next user with no click.

> **Exam angle:** smuggling is a non-interactive route — capturing a session or reaching `/admin` without waiting on the victim is exactly the reliable foothold/lift Stage 1 rewards.

## Troubleshooting

- **Content-Length auto-rewrite** → turn off Repeater's update-CL; send raw over HTTP/1.1.
- **No desync first try** → send the attack, then immediately a normal request; the prefix lands on request #2.
- **Inconsistent** → connection reset or load-balanced elsewhere; retry, use the extension's repeat.
- **Lengths off by one** → CRLF is two bytes; let the extension calculate.
- **HTTP/2 target** → don't force 1.1; the downgrade is the bug.
- **Intermittent "works"** → normal for smuggling; confirm with a differential (404 vs 200 on the smuggled path).

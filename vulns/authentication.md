# Authentication & Brute-Force

[← Back to index](../README.md) · Stage 1 (get an account)

The exam hands you a username and a password wordlist — authentication bugs turn those into an account.

> **The one rule:** Get a valid username *before* brute-forcing the password — otherwise you're multiplying two unknowns. The app almost always leaks which usernames are real through a differential.

## Decision tree

```mermaid
flowchart TD
  A["Login / reset / register present"] --> B["Enumerate a valid username"]
  B --> C{"What differential leaks it?"}
  C -->|different message| M["Message-based enum"]
  C -->|different length| L["Length-based enum"]
  C -->|timing| T["Timing-based enum"]
  M --> D{"Then attack what?"}
  L --> D
  T --> D
  D -->|password| BF["Brute-force with list"]
  D -->|reset flow| PR["Reset abuse"]
  D -->|2FA| TFA["2FA bypass"]
  D -->|remember-me| RM["Forge/brute cookie"]
  BF --> WIN["Account access"]
  PR --> WIN
  TFA --> WIN
  RM --> WIN
```

## 1. Enumerate a valid username

Intruder the username field with the provided list; grep for what differs on a hit:

- **Message:** "Invalid username" vs "Invalid password".
- **Length:** a few bytes' difference.
- **Timing:** a valid user triggers a slow hash check — submit a very long password and watch response time.
- Watch for tiny tells (trailing period, case) the app doesn't intend.

## 2. Brute-force the password

```text
Intruder: username fixed, password = wordlist; grep the success differentiator (302, length)
# rate-limit / lockout bypass:
X-Forwarded-For: 1.2.3.4           # rotate per request
# interleave a valid login to reset the counter
```

## 3. Password reset abuse

```http
POST /forgot-password/refresh
username=administrator&token=        # hidden-field trust / token drop
# host-header poisoning: Host: EXPLOIT  -> reset link points at you
# change-password endpoint that omits the current password
```

## 4. 2FA bypass & remember-me

- **2FA:** skip the step (browse to the post-login page after step 1); brute the code (often 4 digits, no rate limit) with macros; swap the account between step 1 and step 2.
- **Stay-logged-in cookie:** decode it — often `user:hash(password)`. Brute the hash offline, or forge it once you crack a password.

```bash
echo 'd2llbmVyOjUx...' | base64 -d     # user:md5/sha -> rebuild for administrator
```

## Troubleshooting

- **No obvious enum differential** → try the timing method (huge password) or diff with Comparer.
- **Lockout hits fast** → rotate `X-Forwarded-For`, or interleave a known-good login.
- **Reset token tied to session** → username-swap or token-drop variants.
- **2FA blocks you** → test step-skipping and account-swap before brute-forcing the code.
- **Cookie opaque** → base64/hex-decode; look for a username and a rebuildable hash.

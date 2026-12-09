# Day 8: OWASP Top 10 (2025) — IAAA Failures

**Date:** 2026-12-09
**Platform:** TryHackMe
**Module:** OWASP Top 10 (2025)
**Room:** OWASP Top 10 2025: IAAA Failures
**Categories covered:** A01 (Broken Access Control), A07 (Identification and Authentication Failures), A09 (Security Logging and Monitoring Failures)
**Difficulty:** Easy

---

## Goal

This room groups three OWASP categories under one theme: **IAAA**, Identification, Authentication, Authorization, and Accounting. Each task demonstrates what happens when one of those four pillars fails.

**Analogy:** think of IAAA as four separate checks at a building's entrance: who are you claiming to be (Identification), can you prove it (Authentication), are you allowed in this specific room (Authorization), and is anyone keeping a log of who came and went (Accounting). Breaking any one of the four lets something through.

---

## Part 1: A01 — Broken Access Control (IDOR)

### The vulnerability

**Insecure Direct Object Reference (IDOR):** the app uses a simple, predictable ID straight from the URL to decide what data to return, without checking whether the logged-in user is actually allowed to see that record.

### Steps

Target URL:
```
https://bank.thm/accounts?id=7
```

The `id` parameter directly controls which account's data loads, with **no check** that the requesting user owns that account.

Simply changing `id` to different values (1 through 10, per the app's own hint) pulled up other users' account details, balance, and account number, including:

```
Account ID: 7
Account Number: ****6789
Account Balance: $1,234,567.89
Flag: THM{Found.the.Millionare!}
```

### Why this worked

The authorization check that should ask "does this logged-in user own account #7?" simply doesn't exist. The server treats any valid `id` as fair game, regardless of who's asking.

### Fix

- Verify server-side that the authenticated user actually owns (or is permitted to view) the requested resource, every time, not just at login
- Use unpredictable or indirect references (e.g. a UUID or a server-side mapping) instead of sequential IDs, so guessing a neighboring ID isn't even possible
- Log and alert on repeated access attempts across many sequential IDs, that pattern itself is a strong indicator of IDOR exploitation in progress

---

## Part 2: A07 — Identification and Authentication Failures (account confusion)

### The vulnerability

The registration system treats usernames as case-sensitive when creating a new account, but the **login/session system treats them as case-insensitive** (or some other inconsistency in how identity is matched). This mismatch let me register a username that **collides with an existing admin account**.

### Steps

1. Went to the registration page and created a new account using the username `aDmiN` (mixed case) instead of `admin`
2. The registration succeeded, the app's case-sensitive check for "does this username already exist" didn't flag it as a duplicate of `admin`
3. Logged in with the new `aDmiN` account
4. The resulting session landed on the **existing `admin` account's dashboard**, not a fresh account:

```
Account Dashboard — Welcome back, admin
Account Balance: $1,000,000.00
Account Description: THM{Account.confusion.FTW!}
Username: admin
```

### Why this worked

Two different parts of the app disagreed on what counts as "the same identity": the registration form's uniqueness check compared usernames **case-sensitively** (so `aDmiN` looked unique), while whatever handles session/account lookup afterward compared them **case-insensitively** (so `aDmiN` and `admin` resolved to the same underlying account). That inconsistency is the actual bug, not the case difference itself.

### Fix

- Normalize identity consistently across the **entire** authentication flow, registration, login, and session lookup should all use the same case-sensitivity rule
- Enforce true uniqueness at the database level (e.g. store and compare usernames in lowercase) rather than relying on application-layer checks that might not agree with each other
- Treat "is this username already taken" as a single source of truth, checked the same way everywhere

---

## Part 3: A09 — Security Logging and Monitoring Failures

### The vulnerability

The application's access logs show a clear, sustained brute-force attack against the `admin` account, dozens of failed login attempts from a single IP, followed by a successful login and immediate access to a sensitive endpoint, and **nothing in the system appears to have detected or blocked any of it**.

### What the logs showed

```
203.0.113.45   POST  /login?user=admin&pass=admin123     401 Unauthorized
203.0.113.45   POST  /login?user=admin&pass=password     401 Unauthorized
203.0.113.45   POST  /login?user=admin&pass=12345        401 Unauthorized
203.0.113.45   POST  /login?user=admin&pass=letmein      401 Unauthorized
203.0.113.45   POST  /login?user=admin&pass=qwerty       401 Unauthorized
203.0.113.45   POST  /login?user=admin&pass=Password123  200 OK
203.0.113.45   GET   /supersecretadminstuff               200 OK
```

### Why this is a failure, even though the attack itself is "just" brute force

This is the same attack shape as my Day 3/4 work (Hydra-style brute force), but the point of this task isn't the attack, it's that the **logs exist and clearly show it, yet nothing acted on them**:
- No account lockout after repeated failures
- No rate limiting on the login endpoint
- No alert fired when one IP racked up five-plus `401`s in seconds
- The successful login and the immediate hit on a sensitive URL (`/supersecretadminstuff`) right after should have been an automatic red flag

Good logging that nobody (and nothing automated) reviews is barely better than no logging at all.

### Fix

- Implement account lockout or exponential backoff after N failed attempts from the same source
- Alert automatically on a threshold of failed logins per IP/account in a short window (exactly the detection rule I built in my `parser.py` back on Day 3/4)
- Flag and review any sequence of "many failures → one success → immediate sensitive access" as high priority, that pattern alone is a strong brute-force-then-pivot indicator
- Logging without monitoring is a false sense of security, the data has to actually be watched

---

## MITRE ATT&CK mapping

| Behaviour | Technique |
|-----------|-----------|
| IDOR via sequential account IDs | T1213 Data from Information Repositories (access to data outside authorized scope) |
| Username case-mismatch exploited to hijack admin session | T1078 Valid Accounts |
| Sustained brute force with no detection | T1110.001 Password Guessing |
| Undetected privileged access after compromise | T1078.001/.003 Valid Accounts (Default/Local Accounts) |

---

## What I learned

1. **IDOR and the account-confusion bug are both "missing check" bugs**, not clever exploits. The skill here is noticing *what check should exist but doesn't*, not writing exploit code.
2. **Authentication and authorization are different layers, and both have to be consistent with themselves.** The account confusion bug wasn't really about case sensitivity, it was about two parts of the same app disagreeing on identity rules.
3. **Logging is only half of Accounting.** The other half is monitoring and response, a perfect log of an attack that nobody watches doesn't stop anything.
4. This ties directly back to my Day 3 blue-team work and my mini brute-force detection rule, the exact pattern I was alerting on there is the exact failure demonstrated in Part 3 here.

---

## References

- OWASP Top 10 2021/2025, A01 Broken Access Control: https://owasp.org/Top10/A01_2021-Broken_Access_Control/
- OWASP Top 10 2021/2025, A07 Identification and Authentication Failures: https://owasp.org/Top10/A07_2021-Identification_and_Authentication_Failures/
- OWASP Top 10 2021/2025, A09 Security Logging and Monitoring Failures: https://owasp.org/Top10/A09_2021-Security_Logging_and_Monitoring_Failures/

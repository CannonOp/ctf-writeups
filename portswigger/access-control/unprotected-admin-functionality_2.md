# Day 7: Unprotected Admin Functionality with Unpredictable URL

**Date:** 2026-12-09
**Platform:** PortSwigger Web Security Academy
**Category:** Access Control Vulnerabilities
**Difficulty:** Apprentice

---

## Goal

Find and access an admin panel that isn't linked anywhere in the normal site navigation, then use it to delete a user account (`carlos`).

**Analogy:** this is like a building with no sign on a door marked "Staff Only", the door isn't locked, it's just not on the directory. Anyone who happens to find it can walk straight in. "Unpredictable URL" just means the admin path isn't something obvious like `/admin`, it's a random-looking string, but random isn't the same as protected.

---

## The vulnerability

This is an example of a **broken access control** flaw, specifically **security through obscurity**: the application assumes that because the admin panel's URL isn't advertised in the UI, nobody will find it. It performs no actual check (no login requirement, no role check) on who's allowed to load that page. If the URL leaks anywhere, anyone gets full admin access.

---

## Steps

### 1. Reviewed the page source

I viewed the lab's home page source (via the browser's developer tools / view-source) looking for anything that referenced an admin path.

### 2. Found the hidden admin path in a script

The page included a JavaScript reference that disclosed the admin panel's location:

```
/admin-fu7zui
```

The path uses a random suffix (`fu7zui`) instead of something guessable like `/admin`, which is the "unpredictable URL" part of the lab's name, but since it was still exposed client-side, it wasn't actually secret.

### 3. Navigated directly to the admin panel

```
https://<lab-id>.web-security-academy.net/admin-fu7zui
```

No login prompt, no permission check, the panel loaded immediately and showed a **Users** list with delete options next to each account.

### 4. Deleted the target user

Clicked **Delete** next to `carlos`.

**Result:**
```
Congratulations, you solved the lab!
User deleted successfully!

Users
wiener - Delete
```

`carlos` was removed, confirming the admin action went through with no authorization check at all.

---

## Why this worked

1. **No authentication check** on the admin route itself, loading the URL was enough
2. **No authorization check** even if a session existed, nothing verified the current user had admin rights
3. **Obscurity mistaken for security**, the only thing hiding the panel was that its URL wasn't linked anywhere in the normal UI, but it was still present in page source, which anyone can read

---

## MITRE ATT&CK mapping

| Behaviour | Technique |
|-----------|-----------|
| Discovering a hidden admin path via client-side source | T1595.002 Active Scanning: Vulnerability Scanning (reconnaissance analog) |
| Accessing functionality with no authorization check | T1548 Abuse Elevation Control Mechanism (conceptually, in a web context this maps to OWASP A01:2021 Broken Access Control rather than a classic ATT&CK technique) |

**OWASP mapping:** A01:2021 – Broken Access Control

---

## How this would be fixed

1. **Require authentication** on every admin route, not just the ones linked in a nav menu
2. **Require authorization** (role/permission check) after authentication, "logged in" should not automatically mean "allowed to do this"
3. **Never rely on URL obscurity** as a security control, anything shipped to the client (including JS files) can be read by the user
4. **Centralize access control checks**, e.g. middleware that runs on every request to `/admin/*`, rather than hoping developers remember to add checks page by page

---

## Detection angle (for monitoring/SIEM thinking)

- An admin-panel action (like a user deletion) performed by a session that never authenticated as an admin, or has no session at all, is a strong signal
- Logging should capture **who** performed a privileged action, not just **that** it happened, if admin routes don't even check identity, this is often the only way to catch misuse after the fact
- A spike of requests to newly-created or rarely-used URL paths (especially ones matching patterns like `/admin-[random]`) can indicate directory/path discovery in progress

---

## What I learned

1. Access control bugs don't always need clever exploitation, sometimes the "vulnerability" is just that a check was never written at all
2. Client-side code (HTML, JS) is never a safe place to hide something security-sensitive, anything sent to the browser can be read
3. This is a good reminder that pentesting isn't only about brute-forcing or buffer overflows, reading page source carefully is often the fastest path in

---

## References

- OWASP Top 10 2021, A01: Broken Access Control: https://owasp.org/Top10/A01_2021-Broken_Access_Control/
- PortSwigger Web Security Academy, Access control vulnerabilities: https://portswigger.net/web-security/access-control

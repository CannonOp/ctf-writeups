# Day 9: OWASP Top 10 (2025) — Application Design Flaws

**Date:** 2026-12-11
**Platform:** TryHackMe
**Module:** OWASP Top 10 (2025)
**Room:** OWASP Top 10 2025: Application Design Flaws
**Categories covered:** A10 (Mishandling of Exceptional Conditions), A03 (Software Supply Chain Failures), A06 (Insecure Design)
**Difficulty:** Easy

---

## Goal

This room groups four categories under "design flaws", bugs that come from *how the application was built*, not from a single missing check. I found flags for three of the four (A10, A03, A06); A02 (Security Misconfiguration) wasn't part of what I captured today.

**Analogy:** these aren't broken locks, they're buildings designed with the assumption that certain doors would never be tried, that every contractor hired was trustworthy, and that a fire alarm going off would never reveal the floor plan to whoever's standing outside.

---

## Part 1: A10 — Mishandling of Exceptional Conditions

### The vulnerability

The API returns a full Python stack trace (including internal file paths and a debug flag) when given malformed input, instead of a clean, generic error message.

### Steps

The API docs showed a simple endpoint:
```
GET /api/user/<user_id>
```
with the note that the user ID "must be numeric."

I sent a non-numeric value instead:
```
GET /api/user/hi
```

**Response:**
```json
{
  "debug_info": {
    "flag": "THM{V3RB0S3_3RROR_L34K}"
  },
  "error": "Invalid user ID format: hi. Flag: THM{V3RB0S3_3RROR_L34K}",
  "traceback": "Traceback (most recent call last):\n  File \"/app/app.py\", line 21, in get_user\n    raise ValueError(f\"Invalid user ID format: {user_id}. Flag: {FLAG}\")\nValueError: Invalid user ID format: hi. Flag: THM{V3RB0S3_3RROR_L34K}\n"
}
```

### Why this worked

The application didn't catch this error gracefully, it let the raw exception, including the **file path** (`/app/app.py`), the **line number**, and (in this deliberately exaggerated lab example) a secret value baked right into the error message, flow straight back to the client. In a real app this kind of leak hands an attacker your internal folder structure, framework version, and sometimes literal secrets, all from just sending bad input.

### Fix

- Catch exceptions and return a generic, user-safe error message (`"Invalid input"`, not the raw exception)
- Log the full traceback **server-side only**, never in the HTTP response
- Never place sensitive values (flags, tokens, keys) inside code paths that can end up in error output
- Run in production mode with debug/verbose error pages disabled

---

## Part 2: A03 — Software Supply Chain Failures

### The vulnerability

The application imports and uses a **local, unverified library** that contains hidden backdoor-like behavior, a debug mode that dumps internal secrets when triggered by a specific input value.

### The source code

```python
# Import from local unverified library
sys.path.insert(0, os.path.join(os.path.dirname(__file__), 'lib'))
from vulnerable_utils import process_data, format_output, debug_info
```

The comment itself flags the issue: this library wasn't vetted, it was just dropped into a `lib/` folder and imported directly.

### Steps

Looking at the `/api/process` route:
```python
if data == 'debug':
    return jsonify(debug_info())
```

Sent:
```
POST /api/process
{"data": "debug"}
```

**Response:**
```json
{
  "admin_token": "admin_token_12345",
  "flag": "THM{SUPPLY_CH41N_VULN3R4B1L1TY}",
  "internal_secret": "internal_secret_key_2024",
  "version": "1.2.3"
}
```

### Why this worked

The vulnerability isn't really in the main application code, it's in the **third-party (or in this case, locally bundled but unvetted) library** the app depends on. `vulnerable_utils.debug_info()` is a function that has no business existing in production code: it dumps an admin token and internal secret key the moment anyone sends the magic string `"debug"`. Because the library was never audited, this backdoor shipped silently along with the "legitimate" functionality the developer actually wanted (`process_data`, `format_output`).

**This is the real lesson of supply chain failures:** you inherit the security (or insecurity) of every dependency you import, whether it's a popular npm package or, as here, a random local module nobody reviewed.

### Fix

- Audit and review all dependencies, including internal/local libraries, before importing them, "we wrote it ourselves" doesn't mean it's safe if it wasn't reviewed
- Never ship debug/diagnostic functions that return secrets, gate them behind environment checks that are impossible to trigger in production, or remove them entirely before release
- Use dependency scanning tools to catch known-vulnerable or suspicious packages
- Apply least privilege: a data-processing function has no legitimate reason to have access to admin tokens or internal secrets in the first place

---

## Part 3: A06 — Insecure Design

### The vulnerability

A chat/messaging system includes an internal "system" message (meant for backend use) in a response that reaches the end user, based on a design assumption that system-role messages would never be shown or returned to a user.

### What I found

```json
"messages": [
  {
    "content": "Admin panel access key: THM{1NS3CUR3_D35IGN_4SSUMPT10N}",
    "from": "system"
  }
],
"user": "admin"
```

### Why this worked

The flag name says it plainly: **insecure design assumption**. Someone built this feature assuming that messages tagged `"from": "system"` were internal-only and would never be serialized back into a response a regular (or in this case, any) user could see. That assumption was never actually enforced anywhere in the code, it was just assumed to be true because of how the feature was *supposed* to be used.

This is different from A10 and A03 above: there's no bug in a single function, no bad dependency. The flaw is in the **architecture itself**, nothing in the design separates "data safe to return to users" from "data that must stay internal." Access-controlling data after the fact doesn't help if the system was never designed with that boundary in mind.

### Fix

- Explicitly define and enforce a boundary between internal/system data and user-facing data at the design stage, not as an afterthought
- Never store secrets inside general-purpose fields (like a chat message's `content`) that get serialized to clients by default
- Threat-model the design before building: ask "what happens if this internal field ends up in a response?" rather than assuming it never will
- Use separate data structures/schemas for internal system state vs. what's returned to a client, so there's no shared field that could leak by accident

---

## MITRE ATT&CK / OWASP mapping

| Behaviour | OWASP Category | Related concept |
|-----------|----------------|------------------|
| Verbose stack trace leaking file paths and secrets | A10: Mishandling of Exceptional Conditions | CWE-209 Information Exposure Through an Error Message |
| Hidden debug function in an unvetted local library | A03: Software Supply Chain Failures | CWE-1104 Use of Unmaintained Third Party Components |
| System-internal message leaking to end user by design | A06: Insecure Design | CWE-657 Violation of Secure Design Principles |

---

## What I learned

1. **A10 and A03 both come down to the same root habit:** never let internal implementation detail (stack traces, debug functions, library internals) become something a user-facing response can expose.
2. **A03 reframed how I think about "my own code."** A library doesn't need to come from npm/PyPI to be a supply-chain risk, any code you didn't personally review, including your own team's unvetted internal modules, carries the same risk.
3. **A06 was the most conceptually different.** It's not "a check is missing," it's "the system was never designed with the right boundary at all." That's a harder bug to catch with a scanner, it requires actually thinking through the architecture.
4. Across all three: **the fix is almost always "decide clearly what's internal vs. external, and enforce that boundary mechanically,"** not just by convention or developer assumption.

---

## References

- OWASP Top 10 2025 (RC), A03 Software Supply Chain Failures, A06 Insecure Design, A10 Mishandling of Exceptional Conditions: https://owasp.org/Top10/
- CWE-209: https://cwe.mitre.org/data/definitions/209.html
- CWE-1104: https://cwe.mitre.org/data/definitions/1104.html
- CWE-657: https://cwe.mitre.org/data/definitions/657.html

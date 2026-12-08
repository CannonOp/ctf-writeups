# Unprotected Admin Functionality

- **Platform:** PortSwigger Web Security Academy
- **Category:** Broken Access Control (vertical privilege escalation)
- **Difficulty:** Apprentice
- **Lab:** https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality

## Objective
Access the unprotected admin panel and delete the user `carlos`.

## Steps
1. Started with basic recon: checked `/robots.txt`.
2. Found a `Disallow` rule pointing to `/administrator-panel`.
3. Browsed to `/administrator-panel` directly. It loaded without any login.
4. Deleted the user `carlos` to solve the lab.

## Root cause
The developer likely assumed only logged-in admins would reach `/administrator-panel`. The server never checks who is requesting it, neither authentication (are you logged in?) nor authorization (are you an admin?).

## Impact
Any visitor can perform admin actions, such as deleting users.

## Fix
- Enforce a server-side admin role check on every admin page and action.
- Deny access by default.
- Don't rely on hidden URLs. `robots.txt` is not access control and can reveal sensitive paths.

## Takeaway
Check `robots.txt` and the sitemap early during recon.

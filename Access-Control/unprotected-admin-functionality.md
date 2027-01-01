# Unprotected admin functionality

**Platform:** PortSwigger Web Security Academy  
**Category:** Access control  
**Lab status:** Solved

## Objective

Locate the unprotected administrator panel and delete the user `carlos`.

## Discovery

The application's `robots.txt` file discloses the administrator panel path through a `Disallow` entry.

Request the file by appending `/robots.txt` to the lab's base URL and inspect its contents. The disclosed path is:

```text
/administrator-panel
```

## Exploitation

1. Open the lab instance.
2. Visit `/robots.txt` on the lab domain.
3. Read the `Disallow` entry to identify the hidden admin path.
4. Navigate directly to `/administrator-panel`.
5. Use the admin panel's delete action for the user `carlos`.

## Evidence and result

The supplied screenshot shows the browser at `/administrator-panel`, the PortSwigger **“Congratulations, you solved the lab!”** banner, and the message **“User deleted successfully!”** The remaining user list shows `wiener`.

Screenshot file to be added alongside this report:

```text
Access-Control/unprotected-admin-solved.png
```

## Root cause

The application exposes the administrator panel path in `robots.txt` and does not enforce appropriate server-side authorization on the administrative functionality. The `robots.txt` convention is intended to guide well-behaved crawlers, not to protect sensitive resources.

## Impact

An attacker who discovers the path can access administrative functionality and perform privileged actions, including deleting user accounts.

## Remediation

- Enforce authentication and role-based authorization on every administrative endpoint and action.
- Treat all URLs as discoverable. Do not rely on obscurity or `robots.txt` to protect sensitive functionality.
- Apply authorization checks on the server for each request, including state-changing actions.
- Log and monitor unauthorized access attempts.

## Key takeaway

A path listed in `robots.txt` is public information. Sensitive administrative functionality must be protected by server-side access control, not hidden URLs.

## References

- [PortSwigger lab: Unprotected admin functionality](https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality)
- [PortSwigger: Unprotected functionality](https://portswigger.net/web-security/access-control)

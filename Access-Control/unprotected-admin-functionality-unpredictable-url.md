# Unprotected admin functionality with unpredictable URL

**Platform:** PortSwigger Web Security Academy  
**Category:** Access control  
**Difficulty:** Apprentice  
**Lab status:** Solved

## Objective

Find the application's unprotected administrator panel at an unpredictable URL and use it to delete the user `carlos`.

## Discovery

The lab's administrator path was:

```text
/admin-2m8dko
```

The path is disclosed in the application's client-side page source. Inspecting the home page source reveals the hidden admin URL even though the admin link is not presented to an ordinary user.

## Exploitation

1. Open the lab home page.
2. View the page source (or inspect the HTML/JavaScript in Burp Suite).
3. Locate the JavaScript that contains the administrator panel path, `/admin-2m8dko`.
4. Browse directly to:

   ```text
   https://0ae70068046180ac80ba67f4007600a8.web-security-academy.net/admin-2m8dko
   ```

5. The admin panel is accessible without a proper server-side authorization check.
6. Use the admin panel's **Delete** action for the user `carlos`.

## Evidence and result

The supplied browser screenshot shows all of the following:

- The browser is on the discovered `/admin-2m8dko` path.
- PortSwigger displays **“Congratulations, you solved the lab!”**
- The page reports **“User deleted successfully!”**
- The remaining user list shows `wiener`.

This confirms successful completion of the lab. The screenshot was supplied with this write-up; the report does not reproduce any HTTP request/response capture that was not provided.

## Root cause

The application relies on an obscure URL to conceal administrative functionality, but the URL is exposed in client-side source code. More importantly, the server does not enforce authentication and authorization for the administrative endpoint. Anyone who discovers the path can access the functionality.

## Impact

An unauthenticated or insufficiently authorized user can reach administrative functionality and perform privileged actions, including deleting user accounts. This can lead to account disruption and broader administrative compromise depending on the exposed functions.

## Remediation

- Enforce authentication and role-based authorization on the server for every administrative endpoint and action.
- Do not treat hidden, random, or difficult-to-guess URLs as an access-control mechanism.
- Apply authorization checks to the action endpoint itself, not only to links or UI elements.
- Log and monitor unauthorized attempts to access administrative functionality.

## Key takeaway

**Security through obscurity is not access control.** Client-side source is visible to users, so sensitive operations must be protected by server-side authorization checks.

## References

- [PortSwigger lab: Unprotected admin functionality with unpredictable URL](https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality-with-unpredictable-url)
- [PortSwigger: Access control vulnerabilities](https://portswigger.net/web-security/access-control)

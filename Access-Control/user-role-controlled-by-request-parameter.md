# User role controlled by request parameter

**Platform:** PortSwigger Web Security Academy  
**Category:** Access control  
**Difficulty:** Apprentice  
**Vulnerability:** Broken access control / vertical privilege escalation  
**Lab status:** Solved

## Lab objective

The application exposes an administrative panel at `/admin`. It decides whether a visitor is an administrator by checking a client-side cookie. The objective is to access the admin panel using the supplied low-privileged account and delete the user `carlos`.

The lab credentials are `wiener:peter`.

## Vulnerability overview

The application uses an `Admin` cookie as an authorization signal. During login, the server sets this cookie to `false` for the ordinary user. Because the application trusts a value that the client can modify, an authenticated user can change it to `true` and gain access to administrative functionality.

This is a vertical privilege escalation: a lower-privileged user obtains access to functionality intended for an administrator.

## Reproduction steps

1. Open the lab and request `/admin`. Confirm that the ordinary user cannot access the admin panel.
2. Log in with the supplied credentials: `wiener:peter`.
3. In Burp Suite, inspect the login response. The response sets an `Admin` cookie with the value `false`.
4. Modify the cookie value from `false` to `true`. If intercepting the response, edit the `Set-Cookie` header before forwarding it. Alternatively, update the cookie in the browser's storage or modify the `Cookie` header in a controlled request.
5. Request `/admin` again while authenticated with the modified cookie.
6. The admin panel should now be accessible. Use its delete function for the user `carlos`.
7. Confirm that the lab reports successful completion.

## HTTP evidence: illustrative examples

The following snippets show the relevant cookie change. They are representative examples, not captured traffic from this specific run. Actual headers and additional cookies may differ.

Login response:

```http
HTTP/2 302 Found
Set-Cookie: Admin=false; Secure; HttpOnly
```

Modified cookie on a subsequent request:

```http
GET /admin HTTP/2
Host: <your-lab-host>
Cookie: session=<your-session-cookie>; Admin=true
```

Do not publish real session identifiers or other authentication tokens.

## Root cause

The server relies on a client-controlled cookie to determine the user's privilege level. The authorization decision is therefore based on data the user can alter, rather than on a trusted server-side identity and role.

Cookie flags such as `Secure`, `HttpOnly`, and `SameSite` can improve cookie protection, but they do not make a client-supplied role value trustworthy or enforce authorization.

## Impact

If this pattern exists in a real application, an authenticated low-privileged user may be able to access administrative pages and perform privileged actions, potentially including account or data manipulation.

The demonstrated impact in this lab is unauthorized access to the admin panel and deletion of another user.

## Remediation

- Store user roles and privilege assignments on the server, associated with the authenticated session or user identity.
- Enforce authorization checks on every privileged server-side endpoint and action.
- Never use a client-editable cookie, request parameter, or header as the source of truth for authorization.
- Apply deny-by-default access control and verify permissions for each requested resource and operation.
- Add tests confirming that ordinary users cannot access admin routes or invoke admin actions, even after modifying cookies or other client-side values.

## Key takeaway

Authentication establishes who the user is. Authorization must independently determine what that user is allowed to do. A role value supplied by the client must never be trusted as proof of administrative privilege.

## References

- [PortSwigger Web Security Academy: User role controlled by request parameter](https://portswigger.net/web-security/access-control/lab-user-role-controlled-by-request-parameter)
- [PortSwigger: Testing for parameter-based access control](https://portswigger.net/burp/documentation/desktop/testing-workflow/vulnerabilities/access-controls/param-based-access-control)

## Evidence note

The lab was marked solved during practice. No original screenshot or raw Burp request/response capture was supplied with this write-up. Add a sanitized completion screenshot to this folder if you want visual evidence included in the repository.

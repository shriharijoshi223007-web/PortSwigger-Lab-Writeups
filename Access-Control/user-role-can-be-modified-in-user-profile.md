# User role can be modified in user profile

**Platform:** PortSwigger Web Security Academy  
**Category:** Access control  
**Difficulty:** Apprentice  
**Status:** Solved

## Lab objective

Access the administrator panel at `/admin` and delete the user `carlos`. The lab permits access to the admin panel only for authenticated users whose `roleid` is `2`.

## Vulnerability

The profile email-update functionality accepts an additional user-controlled `roleid` property. This is a mass-assignment vulnerability that allows a normal user to modify a security-sensitive account attribute and escalate their privileges.

## Reproduction

1. Log in using the lab-provided credentials: `wiener:peter`.
2. Open the account page and use the change-email feature.
3. Intercept the email-update request in Burp Suite Proxy and send it to Repeater.
4. Inspect the response. It discloses the current role identifier, normally `roleid: 1`.
5. In the JSON request body, include the role property alongside the email field. For example:

   ```http
   POST /my-account/change-email HTTP/2
   Content-Type: application/json
   Cookie: session=<your-session-cookie>

   {
     "email": "new-address@example.com",
     "roleid": 2
   }
   ```

   Use the actual request path, headers, and session from your own lab instance. Do not publish session cookies.
6. Send the modified request. Confirm from the response that the role identifier has changed to `2`.
7. Browse to `/admin`. The account should now have access to the administrator panel.
8. Use the panel to delete `carlos` and confirm that PortSwigger marks the lab as solved.

## Security impact

A low-privileged authenticated user can assign themselves an administrator role. This is vertical privilege escalation and may expose all administrative functions available to the promoted account.

## Root cause

The server accepts client-supplied profile properties without an allowlist or authorization check. A field intended to be controlled only by trusted administrative logic, such as `roleid`, is mass-assigned from the user's request.

## Remediation

- Use an explicit allowlist of fields that users may update through profile endpoints.
- Never accept role, privilege, account-status, or ownership fields from ordinary user profile requests.
- Enforce authorization on the server for every privileged action and administrative route.
- Assign roles through a separate privileged workflow with appropriate authorization and audit logging.
- Add tests that attempt to submit unexpected properties such as `roleid` during profile updates.

## Evidence

The lab was reported as solved. Add the completion screenshot to this folder if you want it embedded in the report. Suggested filename:

`user-role-modified-solved.png`

After uploading it, add this Markdown under the evidence heading:

```markdown
![PortSwigger lab solved confirmation](user-role-modified-solved.png)
```

## Key takeaway

Never bind arbitrary request properties directly to a user model. Profile update endpoints should modify only explicitly permitted fields, while authorization-sensitive attributes must remain under trusted server-side control.

## References

- [PortSwigger lab: User role can be modified in user profile](https://portswigger.net/web-security/access-control/lab-user-role-can-be-modified-in-user-profile)
- [PortSwigger: Access control vulnerabilities](https://portswigger.net/web-security/access-control)

## Disclaimer

This write-up documents an authorized PortSwigger Web Security Academy lab. Test only systems you own or are explicitly authorized to assess.

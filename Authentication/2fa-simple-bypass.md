# 2FA simple bypass

**Platform:** PortSwigger Web Security Academy  
**Category:** Authentication (Multi-factor authentication bypass)  
**Lab:** [2FA simple bypass](https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-simple-bypass)  
**Objective:** Access Carlos's account page despite not knowing his 2FA verification code.

## Vulnerability overview

The lab's authentication flow verifies the username and password, then asks for a second-factor code. However, the application does not adequately enforce the 2FA completion state when a user navigates directly to the account page. This creates an authentication workflow bypass.

## Lab credentials

- Your account: `wiener:peter`
- Victim account: `carlos:montoya`

These are credentials supplied by the PortSwigger training lab. Never reuse them outside the lab.

## Reproduction

1. Log in to the lab using the Wiener account.
2. Open the email client and retrieve the 2FA code sent for that account.
3. Complete the 2FA step and open the account page.
4. Note the account-page path, typically `/my-account`.
5. Log out.
6. Log in using the lab's Carlos credentials.
7. When the application prompts for the 2FA code, do not complete that step.
8. Manually navigate to the account page path noted earlier:

```text
/my-account
```

9. Verify whether the account page loads as Carlos. The lab is solved when Carlos's account page is accessible.

## Why it works

The application has not consistently enforced the second-factor requirement on access to the protected account resource. The login flow presents a 2FA challenge, but the account endpoint accepts the partially authenticated session.

## Root cause

The server relies on the front-end flow or an incomplete session state rather than checking, on every protected request, that all required authentication factors have been completed.

## Impact

An attacker who knows or obtains a victim's password may bypass the second factor and access the victim's account. This undermines the protection provided by MFA.

## Remediation

- Track authentication state explicitly, distinguishing password-verified sessions from fully authenticated sessions.
- Enforce completed MFA on every protected endpoint on the server side.
- Do not rely on hidden pages, client-side redirects, or navigation order for access control.
- Invalidate or restrict partially authenticated sessions.
- Add automated tests that request protected resources before and after MFA completion.

## Key learning

MFA is only effective when the server enforces the second factor on every protected resource. Test direct navigation and replay requests, not only the visible login sequence.

## References

- [PortSwigger lab](https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-simple-bypass)
- [PortSwigger: Multi-factor authentication](https://portswigger.net/web-security/authentication/multi-factor)

> Training-lab documentation. Test only in the authorized PortSwigger lab environment.

## Evidence availability

This is a retrospective write-up for a lab completed earlier. The original screenshot and HTTP request/response capture were not retained. The solution flow is documented for learning purposes; no original evidence is claimed or reproduced.

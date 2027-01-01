# SQL injection vulnerability allowing login bypass

**Platform:** PortSwigger Web Security Academy  
**Category:** SQL Injection (Authentication bypass)  
**Lab:** [SQL injection vulnerability allowing login bypass](https://portswigger.net/web-security/sql-injection/lab-login-bypass)  
**Objective:** Authenticate as the `administrator` user.

## Vulnerability overview

The login function is vulnerable to SQL injection in the username field. The application appears to incorporate the supplied username into a database query without safely parameterizing it. A crafted value can alter the query's logic and comment out the remaining query text.

## Reproduction with Burp Suite

1. Open the lab and submit a login attempt using a harmless username and password.
2. Intercept the login request in Burp Suite Proxy and send it to Repeater.
3. Change the username parameter to:

```sql
administrator'--
```

4. Forward the modified request.
5. Verify that the application authenticates the session as the administrator account.

If the request is form-urlencoded, ensure the apostrophe and comment characters are transmitted correctly. The exact parameter encoding depends on the request format.

## Why it works

The apostrophe attempts to terminate the application's quoted username value. The double hyphen begins an SQL comment, causing the remainder of the original query (which may include password verification) to be ignored. The resulting query logic can authenticate the requested administrator username without a valid password.

## Root cause

User-controlled login data is incorporated into SQL through unsafe string construction instead of parameterized queries.

## Impact

An authentication-bypass SQL injection can allow an attacker to access accounts without knowing their passwords. The impact may include exposure or modification of account data and privileged functionality.

## Remediation

- Use parameterized queries or prepared statements for every database operation.
- Never concatenate raw username or password input into SQL.
- Apply least-privilege database permissions.
- Return generic authentication errors and avoid leaking database details.
- Add security tests for authentication logic and SQL injection regressions.

## Key learning

A login form is a database input surface. Test the complete request in Burp, and confirm the resulting authenticated identity rather than treating a successful HTTP response alone as proof of an account takeover.

## References

- [PortSwigger lab](https://portswigger.net/web-security/sql-injection/lab-login-bypass)
- [PortSwigger: SQL injection](https://portswigger.net/web-security/sql-injection)

> Training-lab documentation. Test only in the authorized PortSwigger lab environment.

## Evidence availability

This is a retrospective write-up for a lab completed earlier. The original screenshot and HTTP request/response capture were not retained. The solution flow is documented for learning purposes; no original evidence is claimed or reproduced.

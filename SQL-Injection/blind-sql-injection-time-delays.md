# Blind SQL injection with time delays

**Platform:** PortSwigger Web Security Academy  
**Category:** SQL Injection (Blind SQL injection / time-based)  
**Lab:** [Blind SQL injection with time delays](https://portswigger.net/web-security/sql-injection/blind/lab-time-delays)  
**Objective:** Exploit the tracking cookie injection point to trigger a conditional database time delay of approximately 10 seconds.

## Vulnerability overview

The application uses a `TrackingId` cookie for analytics and includes its value in a SQL query. Query results and database errors are not reflected in the response, so ordinary response-content comparison does not reveal whether an injected condition is true.

Because the query executes synchronously, a database-side delay can be used as an observable signal. A noticeably delayed response indicates that the injected delay function was executed.

## Step 1: Identify the injection point

1. Open the lab and intercept a request in Burp Suite.
2. Send the request to Repeater.
3. Locate the `TrackingId` cookie.
4. Keep the session cookie unchanged and modify only the `TrackingId` value during testing.

A single quote or an invalid expression may not produce a visible error because the application suppresses database errors. Use response timing as the primary signal.

## Step 2: Trigger a time delay

The lab uses PostgreSQL-compatible syntax. Append a conditional statement to the tracking cookie value:

```sql
x';SELECT CASE WHEN (1=1)
THEN pg_sleep(10)
ELSE pg_sleep(0)
END--
```

URL-encoded form of the injected value:

```text
x'%3BSELECT+CASE+WHEN+(1=1)+THEN+pg_sleep(10)+ELSE+pg_sleep(0)+END--
```

Send the request and measure the response time. A response taking approximately 10 seconds indicates that the injected statement executed the delay.

If testing manually, compare against a normal request and repeat carefully to account for network latency. Do not interpret a single slow response as proof without a baseline.

## Step 3: Verify the lab result

The lab is solved when the application recognizes the successful time-delay exploit and displays the **Lab Solved** state.

This exercise requires demonstrating a time delay only. It does not require extracting usernames or passwords; that is covered by the separate information-retrieval variant of the lab.

## Why it works

The injected SQL uses a conditional expression:

- `CASE WHEN (1=1)` evaluates to true.
- `pg_sleep(10)` pauses PostgreSQL query execution for approximately 10 seconds.
- The `ELSE` branch provides a zero-second delay when the condition is false.
- The comment marker prevents the remainder of the original query from interfering with the injected statement, assuming the injection context accepts this syntax.

The application does not display query output, but the synchronous execution time becomes a side channel.

## Root cause

The application incorporates an untrusted cookie value into a SQL statement without safely parameterizing it. Treating analytics cookies as trusted input creates an injection point even though the cookie is not part of a visible form.

## Impact

Time-based blind SQL injection can allow an attacker to infer database behavior and, when more complex conditional expressions are possible, extract data one condition at a time. This can be slow and noisy, but the absence of visible query output does not make the vulnerability harmless.

## Remediation

- Use parameterized queries or prepared statements for cookie values and all other untrusted input.
- Do not construct SQL by concatenating request data.
- Apply least-privilege permissions to the application's database account.
- Treat analytics identifiers and other client-controlled cookies as untrusted.
- Monitor unusual query latency and repeated requests that may indicate time-based probing.
- Avoid relying on hidden database errors as a security control.

## Key learning

Blind SQL injection can be confirmed through a timing side channel even when the response body and status code remain unchanged. Establish a normal-response baseline, use a controlled delay, and compare response times before concluding that the injection succeeded.

## References

- [PortSwigger lab: Blind SQL injection with time delays](https://portswigger.net/web-security/sql-injection/blind/lab-time-delays)
- [PortSwigger: Blind SQL injection](https://portswigger.net/web-security/sql-injection/blind)

> Training-lab documentation. Use these techniques only in the authorized PortSwigger Web Security Academy environment. Do not publish real credentials, session cookies, or tokens.

## Evidence availability

This is a retrospective write-up for a lab completed earlier. Original screenshots and HTTP request/response captures were not supplied for this entry, so the report documents the technique and verification criteria without claiming to include original evidence.

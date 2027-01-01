# SQL injection: querying the database version on Oracle

**Platform:** PortSwigger Web Security Academy  
**Category:** SQL Injection (UNION-based database fingerprinting)  
**Lab:** [Querying the database version on Oracle](https://portswigger.net/web-security/sql-injection/examining-the-database/lab-querying-database-version-oracle)  
**Objective:** Display the Oracle database version string.

## Vulnerability overview

The product category filter is vulnerable to UNION-based SQL injection. The application reflects query results, allowing a second SELECT statement to retrieve database metadata.

## Step 1: Determine the query structure

Intercept the category-filter request with Burp Suite and send it to Repeater. The lab query returns two text-compatible columns. Oracle requires a FROM clause in SELECT statements, so use the built-in `dual` table for a test:

```sql
' UNION SELECT 'abc','def' FROM dual--
```

Confirm that the test values appear in the response.

## Step 2: Retrieve the Oracle version

Use the following payload:

```sql
' UNION SELECT BANNER,NULL FROM v$version--
```

Send the modified request and inspect the response for Oracle version information.

## Why it works

- `UNION SELECT` appends the result of the injected query to the original query.
- The number and compatible data types of the selected columns must match the original query.
- Oracle requires a FROM clause for a SELECT statement.
- `dual` is a built-in one-row table useful for expressions.
- `v$version` exposes Oracle database version banners.

## Root cause

The application uses untrusted category input in a dynamically constructed SQL query and returns the results without safely isolating the intended query.

## Remediation

- Use prepared statements and bound parameters.
- Avoid dynamically concatenating untrusted values into SQL.
- Restrict access to database metadata views where appropriate.
- Use least-privilege database accounts.
- Return only the data required by the application feature.

## Key learning

SQL injection payloads are database-specific. Oracle's SELECT syntax and metadata views differ from MySQL and Microsoft SQL Server, so identify the database engine before choosing version queries.

## References

- [PortSwigger lab](https://portswigger.net/web-security/sql-injection/examining-the-database/lab-querying-database-version-oracle)
- [PortSwigger: Examining the database](https://portswigger.net/web-security/sql-injection/examining-the-database)

> Training-lab documentation. Test only in the authorized PortSwigger lab environment.

## Evidence availability

This is a retrospective write-up for a lab completed earlier. The original screenshot and HTTP request/response capture were not retained. The solution flow is documented for learning purposes; no original evidence is claimed or reproduced.

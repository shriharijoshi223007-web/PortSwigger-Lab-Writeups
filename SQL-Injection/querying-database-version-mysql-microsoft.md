# SQL injection: querying the database version on MySQL and Microsoft SQL Server

**Platform:** PortSwigger Web Security Academy  
**Category:** SQL Injection (UNION-based database fingerprinting)  
**Lab:** [Querying the database version on MySQL and Microsoft](https://portswigger.net/web-security/sql-injection/examining-the-database/lab-querying-database-version-mysql-microsoft)  
**Objective:** Display the database version string.

## Vulnerability overview

The product category filter is vulnerable to UNION-based SQL injection. The application returns query results in its response, allowing an injected SELECT statement to retrieve database metadata.

## Step 1: Determine the query structure

Intercept a category-filter request in Burp Suite and send it to Repeater. The lab query returns two columns, both compatible with text. A test payload is:

```sql
' UNION SELECT 'abc','def'#
```

In the URL parameter, the spaces may be represented as plus signs:

```text
'+UNION+SELECT+'abc','def'#
```

Confirm that the response displays the test strings in the returned product results.

## Step 2: Retrieve the database version

Use the Microsoft SQL Server/MySQL version expression:

```sql
' UNION SELECT @@version,NULL#
```

Submit the modified category request and inspect the response for the version string.

## Why it works

- `UNION SELECT` appends rows from a second SELECT statement to the original query.
- The injected SELECT must return the same number of columns as the original query.
- The selected expressions must be compatible with the corresponding column data types.
- `@@version` returns version information in both MySQL and Microsoft SQL Server.
- The `#` character is used as a comment marker for the lab's MySQL-compatible query syntax.

## Root cause

The category parameter is incorporated into a SQL query without safe parameter binding, and the query results expose the output of the injected SELECT.

## Remediation

- Use parameterized queries.
- Avoid exposing database errors or internal metadata to users.
- Apply least-privilege database permissions.
- Restrict the data returned by application queries to what the feature requires.

## Key learning

UNION-based SQL injection requires matching the original query's column count and compatible data types. Database-specific syntax matters: comment markers and version functions differ between database engines.

## References

- [PortSwigger lab](https://portswigger.net/web-security/sql-injection/examining-the-database/lab-querying-database-version-mysql-microsoft)
- [PortSwigger: Examining the database](https://portswigger.net/web-security/sql-injection/examining-the-database)

> Training-lab documentation. Test only in the authorized PortSwigger lab environment.

## Evidence availability

This is a retrospective write-up for a lab completed earlier. The original screenshot and HTTP request/response capture were not retained. The solution flow is documented for learning purposes; no original evidence is claimed or reproduced.

# SQL injection UNION attack: determining the number of columns

**Platform:** PortSwigger Web Security Academy  
**Category:** SQL Injection (UNION-based)  
**Lab:** [SQL injection UNION attack, determining the number of columns returned by the query](https://portswigger.net/web-security/sql-injection/union-attacks/lab-determine-number-of-columns)  
**Objective:** Determine how many columns the original SQL query returns by injecting a UNION SELECT statement containing NULL values.

## Vulnerability overview

The product category filter is vulnerable to SQL injection. The application returns query results in its response, making it possible to use a UNION-based attack to append a second SELECT result to the original query.

For a UNION query to work, both SELECT statements must return the same number of columns. The first task is therefore to identify the number of columns in the original query.

## Step 1: Intercept the category request

1. Open the lab and browse to a product category.
2. Intercept the request in Burp Suite Proxy.
3. Send the request to Repeater.
4. Locate the `category` parameter in the request and modify only this parameter during testing.

## Step 2: Test the UNION column count

Start with a UNION SELECT containing one NULL value:

```sql
' UNION SELECT NULL--
```

The application returns an error. This indicates that the injected SELECT does not match the number of columns expected by the original query.

Add another NULL value:

```sql
' UNION SELECT NULL,NULL--
```

If the error remains, continue adding NULL values one at a time:

```sql
' UNION SELECT NULL,NULL,NULL--
```

The lab is solved when the number of NULL expressions matches the original query's column count and the application accepts the UNION result.

## Step 3: Verify the result

Observe the response in Burp Repeater after each test:

- A database error indicates that the current UNION column count is not accepted.
- A successful response without the column-count error indicates that the injected SELECT has the required number of columns.
- The lab completion banner confirms that the challenge has been solved.

Record the successful payload and response from your own lab instance if retaining original evidence.

## Why it works

SQL UNION combines the results of two SELECT statements. The statements must have the same number of columns, and corresponding columns must have compatible data types.

NULL is useful during column-count discovery because it can be converted to many SQL data types. Increasing the number of NULL expressions systematically reveals the number of columns expected by the original query.

## Root cause

The application incorporates the user-controlled category parameter into a SQL query without safely separating data from SQL syntax. This allows an attacker to alter the structure of the database query.

## Impact

A UNION-based SQL injection may allow an attacker to retrieve data from other database tables if the application reflects query results. The potential impact depends on the database permissions, query structure, and data exposed by the application.

## Remediation

- Use parameterized queries or prepared statements for category filters.
- Never concatenate untrusted input directly into SQL statements.
- Apply least-privilege permissions to the application's database account.
- Handle database errors safely and avoid exposing internal query details to users.
- Include SQL injection tests in application security reviews.

## Key learning

Before attempting to retrieve data with a UNION attack, determine the original query's column count. Incrementally adding NULL values is a simple and reliable way to identify a matching column count in a controlled lab.

## References

- [PortSwigger lab: Determining the number of columns](https://portswigger.net/web-security/sql-injection/union-attacks/lab-determine-number-of-columns)
- [PortSwigger: UNION attacks](https://portswigger.net/web-security/sql-injection/union-attacks)

> Training-lab documentation. Use these techniques only in the authorized PortSwigger Web Security Academy environment. Do not publish real credentials, session cookies, or tokens.

## Evidence availability

This is a retrospective write-up for a lab completed earlier. Original screenshots and HTTP request/response captures were not supplied for this entry, so the report documents the solution method and verification criteria without claiming to include original evidence.

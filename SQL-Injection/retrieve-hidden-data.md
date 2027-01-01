# SQL injection in WHERE clause allowing retrieval of hidden data

**Platform:** PortSwigger Web Security Academy  
**Category:** SQL Injection (WHERE-clause manipulation)  
**Lab:** [SQL injection in WHERE clause allowing retrieval of hidden data](https://portswigger.net/web-security/sql-injection/lab-retrieve-hidden-data)  
**Objective:** Display unreleased products.

## Vulnerability overview

The product category filter uses a database query similar to:

```sql
SELECT * FROM products
WHERE category = 'Gifts' AND released = 1
```

The category parameter is vulnerable to SQL injection. By changing the WHERE-clause condition, the filter can be made to return products that the application intended to hide.

## Reproduction with Burp Suite

1. Open a product category page.
2. Intercept the category-filter request in Burp Suite and send it to Repeater.
3. Modify the `category` parameter to:

```sql
' OR 1=1--
```

4. Send the request and inspect the product list in the response.

For a URL-encoded query parameter, the equivalent commonly appears as:

```text
category='+OR+1=1--
```

## Why it works

The injected `OR 1=1` condition is always true. The SQL comment marker causes the remainder of the original query, including the intended `released = 1` restriction, to be ignored. The database therefore returns rows beyond the intended released-products subset.

## Expected result

The response includes one or more unreleased products, and the lab marks the challenge as solved.

## Root cause

The application concatenates a user-controlled category value into a SQL WHERE clause without parameterization.

## Impact

An attacker may bypass application-level data filters and retrieve records that should not be visible through the current feature. The broader impact depends on which tables and records the vulnerable query can access.

## Remediation

- Use prepared statements with bound parameters.
- Do not construct SQL by concatenating request parameters.
- Enforce authorization and data-visibility rules independently of client-controlled filters.
- Restrict database accounts to the minimum required permissions.
- Add regression tests for filter manipulation.

## Key learning

A filter is not an authorization boundary. Server-side access rules must remain effective even when an attacker modifies the filter parameter.

## References

- [PortSwigger lab](https://portswigger.net/web-security/sql-injection/lab-retrieve-hidden-data)
- [PortSwigger: SQL injection](https://portswigger.net/web-security/sql-injection)

> Training-lab documentation. Test only in the authorized PortSwigger lab environment.

## Evidence availability

This is a retrospective write-up for a lab completed earlier. The original screenshot and HTTP request/response capture were not retained. The solution flow is documented for learning purposes; no original evidence is claimed or reproduced.

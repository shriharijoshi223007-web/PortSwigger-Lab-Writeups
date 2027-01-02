# PortSwigger Web Security Academy Lab Write-ups

Hands-on web security research, lab solutions, exploitation notes, and remediation guidance.

## Completed lab write-ups

### Path Traversal
- [File path traversal, simple case](Path-Traversal/file-path-traversal-simple-case.md)

### Cross-Site Scripting (XSS)
- [DOM XSS: jQuery href attribute sink](XSS/DOM-Based/jquery-href-attribute-sink.md)
- [DOM XSS: jQuery selector sink with hashchange](XSS/DOM-Based/jquery-selector-hashchange-event.md)
- [Reflected XSS: HTML context with nothing encoded](XSS/Reflected/reflected-xss-html-context-nothing-encoded.md)

### SQL Injection
- [Login bypass](SQL-Injection/login-bypass.md)
- [Retrieve hidden data](SQL-Injection/retrieve-hidden-data.md)
- [Query database version: MySQL and Microsoft SQL Server](SQL-Injection/querying-database-version-mysql-microsoft.md)
- [Query database version: Oracle](SQL-Injection/querying-database-version-oracle.md)
- [List database contents: non-Oracle](SQL-Injection/listing-database-contents-non-oracle.md)
- [Blind SQL injection with time delays](SQL-Injection/blind-sql-injection-time-delays.md)
- [UNION attack: determine number of columns](SQL-Injection/union-attack-determine-number-of-columns.md)

### Access Control
- [User role can be modified in user profile](Access-Control/user-role-can-be-modified-in-user-profile.md)
- [User role controlled by request parameter](Access-Control/user-role-controlled-by-request-parameter.md)
- [Unprotected admin functionality](Access-Control/unprotected-admin-functionality.md)
- [Unprotected admin functionality with unpredictable URL](Access-Control/unprotected-admin-functionality-unpredictable-url.md)

### Authentication
- [2FA simple bypass](Authentication/2fa-simple-bypass.md)

## Vulnerability categories

| Category | Coverage |
|---|---|
| [Path Traversal](Path-Traversal/) | Directory traversal and arbitrary file read |
| [SQL Injection](SQL-Injection/) | SQL injection techniques |
| [Cross-Site Scripting](XSS/) | Reflected, stored, and DOM-based XSS |
| [Access Control](Access-Control/) | IDOR and authorization flaws |
| [Authentication](Authentication/) | Authentication vulnerabilities |
| [Server-Side Vulnerabilities](Server-Side-Vulnerabilities/) | SSRF, XXE, SSTI, and OS command injection |
| [API Security](API-Security/) | API authorization and input-handling issues |
| [Business Logic](Business-Logic/) | Business logic vulnerabilities |
| [File Upload](File-Upload/) | Unsafe file upload handling |
| [Other Vulnerabilities](Other-Vulnerabilities/) | CSRF, CORS, clickjacking, and information disclosure |

## Report structure

Each write-up aims to document:
1. Lab objective and vulnerability type
2. Relevant request and response evidence
3. Reproduction steps and observed impact
4. Root cause and remediation
5. Key takeaways

## Disclaimer

These reports document authorized practice in PortSwigger Web Security Academy. Test only systems you own or are explicitly authorized to assess. Remove session cookies, credentials, tokens, and other secrets from all published evidence.

## Documentation status

The nine lab write-ups added in this retrospective batch document labs completed earlier. Original screenshots and HTTP request/response captures were not retained, so these pages describe the techniques and solution flow but do not claim to provide original evidence. Future write-ups will include screenshots and sanitized request/response evidence where available.

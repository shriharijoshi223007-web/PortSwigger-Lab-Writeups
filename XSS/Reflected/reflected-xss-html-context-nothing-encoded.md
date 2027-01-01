# Reflected XSS into HTML context with nothing encoded

**Platform:** PortSwigger Web Security Academy  
**Category:** Reflected Cross-Site Scripting (XSS)  
**Lab:** [Reflected XSS into HTML context with nothing encoded](https://portswigger.net/web-security/cross-site-scripting/reflected/lab-html-context-nothing-encoded)  
**Objective:** Execute JavaScript through the search functionality.

## Vulnerability overview

The search feature reflects the supplied search term into the HTML response without encoding it for the HTML context. As a result, input containing HTML markup is interpreted by the browser as markup rather than displayed as inert text.

## Reproduction

1. Open the lab and locate the search box.
2. Submit this payload:

```html
<script>alert(1)</script>
```

3. Confirm that the browser executes the JavaScript and displays the alert.

## Expected result

The alert executes when the search response is rendered. This confirms reflected XSS in the search functionality.

## Root cause

The application inserts untrusted input into an HTML response without context-appropriate output encoding.

## Impact

Reflected XSS can execute script in the context of the vulnerable site's origin when a victim visits a crafted URL or submits attacker-controlled input. Depending on the application, this may enable unauthorized actions or exposure of data available to the script.

## Remediation

- Apply context-aware output encoding wherever untrusted data is inserted into HTML.
- Prefer safe text APIs such as `textContent` when inserting plain text into the DOM.
- Avoid constructing HTML through string concatenation.
- Validate input according to business requirements, but do not rely on input filtering as the XSS defense.
- Deploy a restrictive Content Security Policy as an additional layer.

## Key learning

The important test is not simply whether a payload is reflected. Inspect the response context and determine whether the browser parses the input as executable markup.

## References

- [PortSwigger lab](https://portswigger.net/web-security/cross-site-scripting/reflected/lab-html-context-nothing-encoded)
- [PortSwigger: Reflected XSS](https://portswigger.net/web-security/cross-site-scripting/reflected)

> Training-lab documentation. Test only in the authorized PortSwigger lab environment.

## Evidence availability

This is a retrospective write-up for a lab completed earlier. The original screenshot and HTTP request/response capture were not retained. The solution flow is documented for learning purposes; no original evidence is claimed or reproduced.

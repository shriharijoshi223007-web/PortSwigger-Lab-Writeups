# DOM XSS in jQuery anchor `href` attribute sink using `location.search`

**Platform:** PortSwigger Web Security Academy  
**Category:** DOM-based Cross-Site Scripting (XSS)  
**Lab:** [DOM XSS in jQuery anchor href attribute sink](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-jquery-href-attribute-sink)  
**Objective:** Make the Back link execute JavaScript and call `alert(document.cookie)`.

## Vulnerability overview

The Submit feedback page reads the `returnPath` query parameter from `location.search` and assigns it to an anchor's `href` attribute through jQuery's `.attr()` method. Because the value is attacker-controlled and a JavaScript URL is accepted, the link becomes an executable navigation sink.

## Reproduction

1. Open the Submit feedback page in the lab.
2. Add a harmless value to the `returnPath` parameter, for example `?returnPath=/test123`.
3. Inspect the Back link in DevTools and confirm that the supplied value is placed in its `href` attribute.
4. Set the parameter to the following payload:

```text
?returnPath=javascript:alert(document.cookie)
```

5. Load the modified URL and click the Back link.

## Expected result

The JavaScript URL executes when the Back link is activated and calls `alert(document.cookie)`. This demonstrates DOM XSS through the flow:

`location.search` → jQuery `.attr("href", ...)` → clickable anchor.

## Root cause

Untrusted URL data is assigned to a navigation attribute without validating the URL scheme or restricting destinations to safe relative paths.

## Impact

If exploited against a real application, DOM XSS could execute script in the victim's origin, potentially enabling unauthorized actions or access to data exposed to JavaScript. The practical impact depends on the application's security controls, including cookie flags and available account functionality.

## Remediation

- Do not place arbitrary user-controlled strings into `href` attributes.
- Parse and validate destinations with the URL API.
- Allow only expected schemes, typically `https:` and safe relative URLs.
- Prefer mapping a fixed set of identifiers to server-controlled destinations.
- Use a Content Security Policy as defense in depth, not as the primary fix.

## Key learning

A value can become dangerous even when it is not inserted as HTML. DOM XSS can arise from unsafe assignment to URL-bearing attributes. Identify both the source and the sink, then verify whether the browser interprets the resulting value as executable navigation.

## References

- [PortSwigger lab](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-jquery-href-attribute-sink)
- [PortSwigger: DOM-based XSS](https://portswigger.net/web-security/cross-site-scripting/dom-based)

> Training-lab documentation. Test only in the authorized PortSwigger lab environment.

## Evidence availability

This is a retrospective write-up for a lab completed earlier. The original screenshot and HTTP request/response capture were not retained. The solution flow is documented for learning purposes; no original evidence is claimed or reproduced.

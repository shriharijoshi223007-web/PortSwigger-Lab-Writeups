# DOM XSS in jQuery selector sink using a hashchange event

**Platform:** PortSwigger Web Security Academy  
**Category:** DOM-based Cross-Site Scripting (XSS)  
**Lab:** [DOM XSS in jQuery selector sink using a hashchange event](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-jquery-selector-hash-change-event)  
**Objective:** Deliver an exploit that calls `print()` in the victim's browser.

## Vulnerability overview

The home page uses the URL fragment (`location.hash`) as input to jQuery's `$()` selector. A hash-change handler uses the selected element to scroll to a post. In vulnerable jQuery patterns, attacker-controlled fragment data can be interpreted as HTML rather than only as a selector.

## Exploitation workflow

1. Open the lab home page and inspect its JavaScript using DevTools or Burp.
2. Identify the `hashchange` event handler and the use of `$(location.hash)`.
3. Open the lab's Exploit Server.
4. Put the following iframe in the exploit server's Body, replacing the host with the current lab host:

```html
<iframe src="https://YOUR-LAB-ID.web-security-academy.net/#"
        onload="this.src+='<img src=x onerror=print()>'"></iframe>
```

5. Store the exploit and use **View exploit** to check that the print dialog is triggered.
6. Return to the Exploit Server and select **Deliver to victim**.

## Why the payload works

- The iframe first loads the lab with an empty fragment.
- Its `onload` handler appends an HTML payload to the fragment.
- Changing the fragment fires the page's `hashchange` handler.
- The vulnerable jQuery selector processes the injected markup.
- The image fails to load, triggering its `onerror` handler and calling `print()`.

## Root cause

The application passes attacker-controlled fragment data into a jQuery HTML/selector-processing sink without safely constraining the input.

## Remediation

- Avoid passing untrusted strings to jQuery's `$()` when they may be interpreted as HTML.
- Use safe DOM APIs such as `document.getElementById()` for element lookup.
- Treat URL fragments as untrusted input.
- Upgrade outdated libraries and verify the behavior of the exact version in use.
- Apply a restrictive Content Security Policy as defense in depth.

## Key learning

DOM XSS often requires understanding the complete source-to-sink flow. The iframe technique is useful in this lab because it changes the fragment after the initial load, causing the vulnerable `hashchange` handler to run without a victim manually changing the URL.

## References

- [PortSwigger lab](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-jquery-selector-hash-change-event)
- [PortSwigger: DOM-based XSS](https://portswigger.net/web-security/cross-site-scripting/dom-based)

> Training-lab documentation. Test only in the authorized PortSwigger lab environment.

## Evidence availability

This is a retrospective write-up for a lab completed earlier. The original screenshot and HTTP request/response capture were not retained. The solution flow is documented for learning purposes; no original evidence is claimed or reproduced.

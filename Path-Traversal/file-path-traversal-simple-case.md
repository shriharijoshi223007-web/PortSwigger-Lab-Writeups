# File Path Traversal: Simple Case

## Lab and vulnerability

**Platform:** PortSwigger Web Security Academy  
**Vulnerability:** File path traversal (directory traversal)  
**Affected parameter:** `filename`  
**Observed impact:** Reading a file outside the intended image directory

## Summary

The image endpoint accepted a filename containing directory traversal sequences. By supplying a traversal path that resolved to `/etc/passwd`, the application returned the contents of that system file in the HTTP response.

This demonstrates that the application did not sufficiently constrain the requested file path to the intended image directory.

## Reproduction

1. Open the lab and intercept an image request in Burp Suite.
2. Identify the image endpoint and its `filename` parameter.
3. Replace the normal image filename with the following test value:

   ```text
   ../../../etc/passwd
   ```

4. Send the modified request.
5. Inspect the response body. The observed response contained Linux account entries from `/etc/passwd`, confirming that the file was read.

Example request shape (session cookie intentionally omitted):

```http
GET /image?filename=../../../etc/passwd HTTP/2
Host: <your-lab-host>
```

## Evidence screenshot

![PortSwigger lab solved confirmation](Screenshot%202027-01-01%20113330.png)

## Evidence and interpretation

The response returned content beginning with standard `/etc/passwd` account records, including system accounts such as `root` and `www-data`.

This is evidence of arbitrary file read through path traversal. It does **not**, by itself, demonstrate remote code execution or write access.

## Root cause

The application appears to use user-controlled path input to locate a file without robustly enforcing that the resolved path remains inside the intended image directory.

## Remediation

- Prefer mapping an opaque file identifier to a server-side filename instead of accepting arbitrary paths.
- Canonicalize and resolve the requested path before opening it.
- Verify that the resolved path is a child of the approved image directory.
- Reject traversal sequences and unexpected path formats as an additional validation layer.
- Run the application with the minimum filesystem permissions required.
- Avoid exposing sensitive operating-system files to the application account.

Illustrative Python validation:

```python
from pathlib import Path

IMAGE_DIR = Path("/srv/app/images").resolve()

def resolve_image(user_filename: str) -> Path:
    candidate = (IMAGE_DIR / user_filename).resolve()

    if not candidate.is_relative_to(IMAGE_DIR):
        raise ValueError("Invalid image path")

    if not candidate.is_file():
        raise FileNotFoundError("Image not found")

    return candidate
```

The code above is an example mitigation pattern, not the confirmed source code of the lab application. Production code should also account for symlink behavior and filesystem race conditions.

## Key takeaways

- Treat file paths supplied by users as untrusted input.
- Validate the canonical resolved path, not only the raw string.
- Restrict filesystem permissions to reduce the impact of a traversal flaw.
- Redact cookies, tokens, and credentials from screenshots and reports.

## References

- [PortSwigger Web Security Academy: Path Traversal](https://portswigger.net/web-security/file-path-traversal)

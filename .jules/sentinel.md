## 2024-05-23 - Secure File Permissions
**Vulnerability:** Sensitive files (`cookies.jar`, `settings.json`, `log.txt`, `dump.dat`) were created with default umask permissions (often `0o664`), allowing other users on the system to read potentially sensitive data (like session tokens) or modify them (RCE risk with `pickle` in `cookies.jar`).
**Learning:** `aiohttp.CookieJar` uses `pickle` for serialization by default, which is an RCE vector if the file is writable by others. Default file creation in Python follows the system umask, which is often permissive.
**Prevention:** Explicitly restrict file permissions to `0o600` (Read/Write by Owner only) for sensitive files immediately after creation or before access. Use `os.chmod` on POSIX systems.

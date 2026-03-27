## 2025-03-27 - [Path Traversal in Net Message]
**Vulnerability:** Untrusted string input from net.ReadString() used in file.Delete.
**Learning:** Net messages are easily spoofed by malicious clients; even admin-only ones can be exploited if they don't sanitize input.
**Prevention:** Sanitize any user-provided string used in file operations by stripping characters like `.` and `/`.

## 2025-03-27 - [Remote Code Execution via External Pastebin]
**Vulnerability:** RunString() on body of http.Fetch from Pastebin.
**Learning:** Using external services to dynamically load code creates a permanent backdoor and a significant security risk.
**Prevention:** Avoid dynamic code execution from external sources. Use local files or data-only formats.

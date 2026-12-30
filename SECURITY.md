# Security Policy — Cognitive Storage Engine (CSE Desktop)

Publisher: **Paramjeet Singh** (Brand: **Sehra Softwares**)  
Location: Delhi, India  
Website: https://csengine.online  
Public Releases: https://github.com/Param344/cse-releases

## Supported Versions

| Version | Supported |
| --- | --- |
| `1.1.2+` (Public Beta) | Yes |
| `< 1.1.2` | No — superseded; please upgrade |

## Reporting a Vulnerability (Private Disclosure Only)

**Please do NOT open public GitHub Issues for security vulnerabilities.**

Submit vulnerability reports privately via **GitHub Private Vulnerability Reporting**:

- https://github.com/Param344/cse-releases/security/advisories/new
- Security policy: https://csengine.online/security
- RFC 9116 metadata: https://csengine.online/.well-known/security.txt

For **non-security** bug reports, install questions, or feature requests, use:

- https://github.com/Param344/cse-releases/issues/new
- https://csengine.online/support

Please include:
- Affected version and OS (e.g., `v1.1.2`, macOS Apple Silicon / Intel / Windows x64)
- Clear reproduction steps or a minimal proof of concept
- Expected vs. actual impact

We aim to acknowledge reports within **3 business days**, keep you updated through remediation, and credit researchers in release notes (unless you prefer anonymity).

## Architecture & Scope

- Local analysis binds to `127.0.0.1` (default port `8787`) and, starting in `v1.1.2`, requires a per-session CSPRNG bearer token / `HttpOnly; SameSite=Strict` cookie in packaged desktop builds.
- Repository scanning is read-only, and source code is not uploaded.
- The local SQLite database (`~/.cse/cse.db`) is protected by OS user-account permissions (it is **not** encrypted with SQLCipher by default in `v1.1.x`; optional encrypted export vaults are supported separately).
- Out of scope: DoS against your own workstation, physical access to an unlocked machine, and vulnerabilities requiring prior full OS compromise.

# Cognitive Storage Engine (CSE Desktop)

**Deterministic, zero-LLM, local-first codebase intelligence for developers.**

Official public release repository for **CSE Desktop** installers, checksums, and release notes.  
*Website: [csengine.online](https://csengine.online) · Download: [csengine.online/download](https://csengine.online/download) · Docs: [csengine.online/docs](https://csengine.online/docs) · Support: [csengine.online/support](https://csengine.online/support)*

![Latest Release](https://img.shields.io/github/v/release/Param344/cse-releases?label=latest%20release&color=4f46e5)
![Status](https://img.shields.io/badge/status-public%20beta-0ea5e9)
![Platform](https://img.shields.io/badge/platform-macOS%20(Windows%20in%20review)-1e293b)
![Architecture](https://img.shields.io/badge/engine-deterministic%20%7C%20zero--LLM-10b981)
![License](https://img.shields.io/badge/license-proprietary-64748b)

> **Security notice:** Please use **`v1.1.2` or newer**. Earlier builds (`< 1.1.2`) are superseded and should not be used—upgrade to `v1.1.2` for loopback bearer-token authentication and Phase 0 hardening fixes.

---

## Latest Release — `v1.1.2` (Public Beta)

**[Download latest release →](https://github.com/Param344/cse-releases/releases/latest)**

| Platform | Artifact | Size | SHA-256 | Status |
| --- | --- | --- | --- | --- |
| **macOS** (Intel / Apple Silicon via Rosetta 2) | `CSE-Desktop-1.1.2.dmg` | 112.3 MB (`117,800,772` B) | `e434021287c1dad54d1d133c86c5ab689685c540b85b88ea054b027fd5f5515c` | Available |
| **macOS** (Archive) | `CSE-Desktop-1.1.2-mac.zip` | 109.3 MB (`114,606,356` B) | `839b45fb2f9b6260fd1149383e0e2529977349b8a2c8dad8200c5f499e8d24e7` | Available |
| **Windows** (x64) | Microsoft Store / `.appx` | — | — | In Store certification *(v1.1.2 rebuild queued)* |

Checksums and release metadata are included in `SHA256SUMS.txt` and `latest-mac.yml` on each release.

---

## What CSE Does

CSE parses local repositories read-only with deterministic static analysis (42 AST analyzers) and builds a structured, browsable knowledge graph on your machine—without LLM calls, cloud indexing, or source code uploads.

* **6-Level Cognitive Hierarchy:** Navigate from repositories down through packages, files, symbols, and structural relationships.
* **Dependency Graph (Package & File Level):** Explore imports, cycles, and cross-module coupling with auto-fitting canvas views.
* **Snapshots & Architecture Evolution:** Re-scan projects after edits to compare structural changes over time.
* **Free Community Tier (Default):** Opens directly with no login, account, or license key required—includes up to **3 local projects**, core scanning, local graph views, and JSON/Markdown exports.
* **Pro & Enterprise Tiers:** Higher limits and advanced intelligence workflows unlock via offline `.cselic` license keys *(online checkout launching soon)*.

---

## Quick Start (macOS)

1. Download **`CSE-Desktop-1.1.2.dmg`** from the [v1.1.2 release page](https://github.com/Param344/cse-releases/releases/tag/v1.1.2).
2. *(Optional)* Verify the checksum before opening:
   ```bash
   shasum -a 256 ~/Downloads/CSE-Desktop-1.1.2.dmg

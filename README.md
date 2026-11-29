<div align="center">

# 🛡️ DevOpsVaultX · License Revocation Feed

**Zero-Knowledge SHA-256 Software Certificate Registry**

[![Endpoint Status](https://img.shields.io/badge/Feed-Online-10b981?style=for-the-badge&logo=githubpages&logoColor=white)](https://sachinthokal.github.io/devopsvaultx-license-feed/revoked.json)
[![Cryptography](https://img.shields.io/badge/Signing-Ed25519%20%2B%20SHA--256-0f766e?style=for-the-badge)](#how-verification-works)
[![Schema](https://img.shields.io/badge/Schema-devopsvaultx--revocation--v1-0b1324?style=for-the-badge)](#feed-schema)

[🌐 Official Portal](https://devopsvaultx.com) · [📄 Live JSON Feed](https://sachinthokal.github.io/devopsvaultx-license-feed/revoked.json) · [✉️ Contact Support](mailto:sachin.devops99@gmail.com)

</div>

---

## Overview

This repository hosts the public **DevOpsVaultX License Revocation Feed** (`devopsvaultx-revocation-v1`) used by offline-first workstation software licensed by **DevOpsVaultX**.

### Privacy & Security Model
- **Zero Sensitive Data:** `revoked.json` contains **only irreversible SHA-256 digests** of revoked `MD1` license tokens.
- **No Client Metadata Exposed:** Client names, emails, device fingerprints, and raw license keys are **never published** here.
- **Offline-First Safe:** Clients verify Ed25519 hardware-bound keys offline and periodically synchronize revocation status via HTTPS.

---

## Endpoints

| Resource | URL |
| :--- | :--- |
| **Trust Portal UI** | `https://sachinthokal.github.io/devopsvaultx-license-feed/` |
| **Revocation JSON Feed** | `https://sachinthokal.github.io/devopsvaultx-license-feed/revoked.json` |

---

## Feed Schema

```json
{
  "schema": "devopsvaultx-revocation-v1",
  "updated_at": "2026-11-29T00:00:00+00:00",
  "count": 0,
  "revoked": {
    "<64-char-sha256-hex-of-license-key>": "Revocation notice"
  }
}
```

## How Verification Works

1. Workstation software holds a vendor-signed `MD1.<payload>.<signature>` certificate bound to its hardware fingerprint.
2. When online, the workstation computes `SHA-256(license_key)` locally and queries `revoked.json`.
3. If the digest matches an entry, the workstation transitions immediately to **Read-Only Mode** until a restored or re-issued certificate is bound.

---

## Vendor Support

- **Organization:** DevOpsVaultX
- **Maintainer:** Sachin Thokal (`Founder & DevOps Engineer`)
- **Email:** sachin.devops99@gmail.com
- **Phone / WhatsApp:** +91 8804171399
- **Portal:** https://devopsvaultx.com
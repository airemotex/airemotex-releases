# AIRemoteX Releases

Official client distribution repository and public issue tracker for **[AIRemoteX](https://airemotex.com)** — an AI-native, zero-knowledge end-to-end encrypted (E2EE) remote operations platform for Windows, macOS, Linux, and Android.

> **Distribution Repository Notice**: This repository hosts official pre-built client binaries, checksums (`SHA256SUMS.txt`), legal notices, and public issue tracking. AIRemoteX is proprietary commercial software; source code is maintained privately and all downloads are governed by [`TERMS.md`](./TERMS.md).

---

## Quick Downloads (Latest Release)

| Platform | Package | Download |
| --- | --- | --- |
| **Windows 10/11 (x64)** | Desktop Workbench Installer *(Recommended)* | [`AIRemoteX-Desktop-Setup-win64.exe`](https://github.com/airemotex/airemotex-releases/releases/latest/download/AIRemoteX-Desktop-Setup-win64.exe) |
| **Windows 10/11 (x64)** | Desktop Portable Archive & Managed Endpoint (`aro-endpoint.exe`) | [Browse Latest Release Assets](https://github.com/airemotex/airemotex-releases/releases/latest) |
| **Linux (x64 / ARM64)** | Headless Managed Endpoint (`aro-endpoint-linux-amd64`, `aro-endpoint-linux-arm64`) | [Browse Latest Release Assets](https://github.com/airemotex/airemotex-releases/releases/latest) |
| **Android (ARM64)** | Mobile App APK | [`AIRemoteX-android-arm64.apk`](https://github.com/airemotex/airemotex-releases/releases/latest/download/AIRemoteX-android-arm64.apk) |
| **macOS (Apple Silicon / Intel)** | Headless CLI & MCP Server (`aro-darwin-arm64`, `aro-darwin-amd64`) | [Browse Latest Release Assets](https://github.com/airemotex/airemotex-releases/releases/latest) |
| **Linux (x64 / ARM64)** | Headless CLI & MCP Server (`aro-linux-amd64`, `aro-linux-arm64`) | [Browse Latest Release Assets](https://github.com/airemotex/airemotex-releases/releases/latest) |

All release assets and versioned archives are published on the [**Releases**](https://github.com/airemotex/airemotex-releases/releases) page.

---

## Verify Download Integrity (SHA-256)

Every release includes a `SHA256SUMS.txt` file covering all published client binaries. You can verify any downloaded file before running it:

**Windows (PowerShell):**
```powershell
Get-FileHash .\AIRemoteX-Desktop-Setup-win64.exe -Algorithm SHA256
```

**macOS:**
```bash
shasum -a 256 aro-darwin-arm64
```

**Linux:**
```bash
sha256sum -c --ignore-missing SHA256SUMS.txt
```

In-app updates for Desktop, Endpoint, and Android are additionally protected by offline Ed25519 release signatures verified locally before installation.

---

## Feedback, Bug Reports & Support

- **Bug Reports & Feature Requests**: Open a public issue in [**Issues**](https://github.com/airemotex/airemotex-releases/issues/new/choose). Please do **not** include passwords, API keys, bind tokens, or personal workspace secrets in public issues.
- **Security Vulnerabilities**: Follow our responsible disclosure process in [`SECURITY.md`](./SECURITY.md).
- **Account, Billing & Enterprise Support**: Email [support@airemotex.com](mailto:support@airemotex.com) or visit [airemotex.com](https://airemotex.com).

---

## Legal & Acceptable Use

- **Terms of Service & Acceptable Use**: [`TERMS.md`](./TERMS.md) (`TermsVersion = 2026-11`) — AIRemoteX may only be installed on machines you own or have explicit written authorization to manage. Unauthorized access or abuse is strictly prohibited.
- **Third-Party Open-Source Notices**: [`THIRD_PARTY_NOTICES.txt`](./THIRD_PARTY_NOTICES.txt)

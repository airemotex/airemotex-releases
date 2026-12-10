# Security Policy

## Reporting a Vulnerability

We take the security of AIRemoteX seriously. If you discover a security vulnerability, privacy issue, or abuse vector affecting AIRemoteX clients, protocols, or cloud services, **please do not open a public GitHub Issue**.

Instead, report it privately via email:

- **Email**: [support@airemotex.com](mailto:support@airemotex.com)
- **Subject**: `[Security] <Brief summary of the issue>`

Please include:
1. Affected component and version (e.g., Desktop, Endpoint, Android, CLI/MCP, Cloud Hub).
2. Clear reproduction steps or proof-of-concept details.
3. Expected security impact and any suggested remediation.

We aim to acknowledge security reports promptly and coordinate remediation before public disclosure.

---

## Release Integrity & Verification

- Every public release on this repository includes `SHA256SUMS.txt` for verifying downloaded artifacts.
- Official client auto-updates are signed with an offline Ed25519 release signing key and verified by the client prior to applying updates.
- Official Android releases are signed with a single permanent release keystore; mismatches are rejected automatically by Android and our release pipeline.

## Abuse & Unauthorized Access Reports

AIRemoteX enforces strict acceptable-use rules (see [`TERMS.md`](./TERMS.md)). To report suspected unauthorized remote access, fraud, or policy abuse, please contact [support@airemotex.com](mailto:support@airemotex.com) immediately with any relevant timestamps or identifiers.

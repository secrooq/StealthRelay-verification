# How to Verify StealthRelay

Use these steps to independently inspect client-side encryption behavior and review StealthRelay's legal and privacy commitments.

## 1. Network Payload Verification (Browser DevTools)

1. Open https://stealthrelay.com/ and sign in to your own workspace only.
2. Open browser **DevTools > Network**.
3. Create or save a test note, file, password, or message, and inspect the outgoing request payloads. Verify that payloads contain ciphertext blobs, IVs, and public routing metadata only—no plaintext content leaves your device.

> **Scope Reminder:** Test only your own workspace. Do not test other users' workspaces, run automated scanners, or perform load/DoS testing.

## 2. Review Legal, Privacy & Governance Commitments

Inspect the published legal documents directly on the site to verify retention, logging, and processor commitments:

- **Privacy Policy:** https://stealthrelay.com/privacy
  - Confirm the three-layer logging boundary: zero plaintext content logs, account/billing records kept for tax compliance, and non-content operational security logs deleted after 48 hours.
  - Confirm marketing analytics run only on public pages after explicit opt-in consent.
- **Terms of Service:** https://stealthrelay.com/terms
  - Confirm Secrooq Ltd. (England and Wales) governance, client-side key custody responsibilities, acceptable use, and the 14-day money-back guarantee for first-time paid subscriptions.
- **Data Processing Addendum (DPA):** https://stealthrelay.com/dpa
  - Confirm GDPR Article 28 and UK GDPR Standard Contractual Clauses (SCCs), authorized sub-processors, and data deletion commitments.
- **System Status & Documentation:**
  - https://stealthrelay.com/docs
  - https://stealthrelay.com/status

## 3. Reporting Security Findings

If you discover a security issue during verification, report it privately via https://stealthrelay.com/contact in accordance with `SECURITY.md`. Do not open public issues with vulnerability details.

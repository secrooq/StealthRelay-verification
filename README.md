# StealthRelay - Confidential Zero Trace Workspace (Verification Kit)

Closed source product with verifiable client-side encryption. Verification kit only, not open-source product.

StealthRelay is a 16-product encrypted workspace: Relay, Vanish, Vault, Pass, Writer, Sheet, Notes, Canvas, Tasks, Calendar, Contacts, Bookings, Meeting, Chat, CRM, Sign.

## Crypto
AES-256-GCM, NIST FIPS 203 ML-KEM-768, GF(2^8) Shamir 2-of-3 for key material, Argon2id, PBKDF2 600k, FIDO2 Passkeys. No AI training on workspace content.

## What is NOT in this repo
No source code. No app. No workers. No admin panels. No keys. No customer data. No production config.

## How to verify
1. Open stealthrelay.com and sign in to your own workspace only.
2. Open browser DevTools > Network.
3. Check payloads are ciphertext blobs, IVs, and public routing metadata. No plaintext content leaves the device.

## Pricing
Per workspace, not per seat.
Free 2 GB, Starter $15/mo, Pro $41/mo, Enterprise $79/mo yearly. 14-day money-back on first paid subscription.
White-Label: Cloud $2,900 + $990/mo. On-Premise $4,900 + $24,900/yr. Apply + call, not direct checkout.

## Logs
No content logs. Account and billing kept for tax. Operational logs contain no content and are deleted after 48 hours. Consent-gated marketing analytics on public pages only.

## Links
- Site: https://stealthrelay.com/
- Docs: https://stealthrelay.com/docs
- Status: https://stealthrelay.com/status
- Contact: https://stealthrelay.com/contact

## License
StealthRelay Verification Kit License. All Rights Reserved. Verification and security review only.

# StealthRelay Architecture Overview

High-level data and trust boundary overview for security verification. This document intentionally omits implementation details, routes, file paths, and runtime versions.

## High-Level Flow

```
+-------------------------------------------------------------------+
|                     USER DEVICE (TRUSTED BOUNDARY)                |
|                                                                   |
|  1. Authentication: FIDO2 Passkey (biometric / hardware key)      |
|  2. Key Derivation: Argon2id (PIN / 12-word Seed) & PBKDF2 600k   |
|  3. Client-Side Encryption: AES-256-GCM + ML-KEM-768 wrapping     |
|  4. Key Material Splitting: GF(2^8) Shamir 2-of-3                 |
|  5. Metadata Scrubbing: EXIF stripped in browser before upload    |
+---------------------------------+---------------------------------+
                                  |
                  Ciphertext blobs, IVs, and public
                  routing metadata only (TLS in transit)
                                  v
+-------------------------------------------------------------------+
|                 UNTRUSTED TRANSPORT & STORAGE LAYER               |
|                                                                   |
|  - Edge Routing: Stateless request routing; no plaintext access   |
|  - Encrypted Object Storage: Ciphertext chunks only               |
|  - Operational Security Logs: Non-content only, 48-hour retention |
|  - No AI Training: External models never access workspace content |
+-------------------------------------------------------------------+
```

## Trust Boundaries

- **Client Device Boundary:** All encryption, decryption, formula calculation, and document rendering occur locally on the user device. Decryption keys and the 12-word recovery seed remain under user custody.
- **Server Boundary:** Infrastructure receives authenticated ciphertext, initialization vectors (IVs), blind search tokens, and minimal account/billing metadata required to operate the service and meet tax obligations.
- **Recovery Boundary:** Primary sign-in uses FIDO2 Passkeys only. Adding a new device uses QR + 6-digit approval from an existing signed-in device. Full account recovery requires both the 12-word Seed and Backup Email OTP with a 48-hour security hold.
- **Deployment Boundary:**
  - **Standard SaaS:** Secrooq Ltd. cannot open workspace content.
  - **White-Label Cloud:** Secrooq Ltd. operates hosting infrastructure and host keys; customer controls workspace access.
  - **White-Label On-Premise:** Customer operates hosting infrastructure and all keys in their own environment.

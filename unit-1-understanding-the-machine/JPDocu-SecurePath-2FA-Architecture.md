# JPDocu SecurePath Platform
## Two-Factor Authentication (2FA) — Security Architecture Document

**Document ID:** SP-SEC-2FA-001  
**Version:** 2.1  
**Status:** Internal — Engineering Review Complete  
**Author:** Platform Security Engineering Team  
**Last Updated:** 2026-07-15  

> **FICTIONAL DOCUMENT — Course Material**  
> This document is a fictional technical artifact created by JPDocu Services LTD for educational use in the course *"Getting Started with AI as a Technical Writer."* The company "JPDocu SecurePath Platform" is fictitious. Any resemblance to real products or companies is coincidental. © JPDocu Services LTD. All rights reserved.

---

## 1. Executive Summary

This document describes the technical architecture for the Two-Factor Authentication (2FA) subsystem introduced in JPDocu SecurePath Platform version 4.0. The implementation replaces the legacy single-factor password authentication layer with a standards-compliant, multi-factor authentication framework. The primary protocols implemented are Time-based One-Time Password (TOTP) as defined in RFC 6238 and FIDO2/WebAuthn as defined in the W3C Web Authentication specification Level 2.

The goals of this implementation are:

- Reduce the risk of account takeover attacks resulting from credential stuffing and phishing.
- Comply with SOC 2 Type II access control requirements and ISO/IEC 27001:2022 Annex A.8.5 (Secure Authentication).
- Provide a frictionless user enrollment flow that achieves a target enrollment completion rate of ≥ 85% without requiring support intervention.
- Support enterprise customers requiring SAML 2.0 and OIDC federated identity providers as the primary authenticator with 2FA as a fallback policy layer.

---

## 2. Scope and Applicability

This document covers the authentication subsystem only. It does not cover:

- Authorization and Role-Based Access Control (RBAC) — see SP-SEC-RBAC-007
- Session management and JWT token lifecycle — see SP-SEC-SESS-003
- Single Sign-On (SSO) federation layer — see SP-SEC-SSO-012
- Audit logging and SIEM integration — see SP-OPS-LOG-004

The 2FA subsystem applies to all interactive user sessions initiated through the SecurePath web application and the SecurePath CLI client. It does not apply to machine-to-machine API authentication, which uses mutual TLS (mTLS) and service account tokens.

---

## 3. Background: Authentication Protocol Overview

### 3.1 TOTP — Time-Based One-Time Password (RFC 6238)

TOTP is an extension of HOTP (HMAC-based One-Time Password, RFC 4226). It generates a short-lived numeric code from a shared secret and the current Unix timestamp, divided into 30-second time steps.

**Algorithm:**

```
T = floor((Current Unix Time - T0) / X)
TOTP = HOTP(K, T)
HOTP(K, C) = Truncate(HMAC-SHA1(K, C))
```

Where:
- `K` — the shared secret key (base32-encoded, 160-bit minimum)
- `T0` — the Unix epoch (0)
- `X` — the time step duration (30 seconds, configurable to 60)
- `HMAC-SHA1` — Hash-based Message Authentication Code using SHA-1 digest
- `Truncate` — dynamic truncation function producing a 6–8 digit code

The shared secret `K` is generated server-side using a CSPRNG (Cryptographically Secure Pseudo-Random Number Generator) during enrollment and transmitted once to the client via a QR code encoded as an `otpauth://` URI. The secret is never transmitted again after initial enrollment. SecurePath stores `K` encrypted at rest using AES-256-GCM with a per-tenant encryption key managed by the platform's KMS (Key Management Service).

**Clock Drift Tolerance:** The validation logic accepts T−1, T, and T+1 windows (i.e., ±30 seconds) to tolerate clock skew between client and server. Extending the window beyond T±2 is disabled by policy to prevent replay attacks.

**Replay Prevention:** Successfully used TOTP codes are stored in a short-lived Redis cache with a TTL of 90 seconds. Any reuse of a valid code within this window is rejected with a `401 TOTP_REPLAY_DETECTED` error.

### 3.2 HOTP — HMAC-Based One-Time Password (RFC 4226)

HOTP is the counter-based predecessor to TOTP. SecurePath implements HOTP exclusively for the backup code subsystem (see Section 5.2). In this context, `C` is an incrementing counter rather than a time value. Backup codes are pre-computed at enrollment time for counter values C=0 through C=9, yielding 10 single-use codes.

### 3.3 FIDO2 / WebAuthn

FIDO2 is an umbrella specification comprising:

- **CTAP2 (Client to Authenticator Protocol 2)** — the protocol between the browser/platform and a hardware security key (e.g., YubiKey, Titan Key) or a platform authenticator (e.g., Touch ID, Windows Hello).
- **WebAuthn (Web Authentication API, W3C Level 2)** — the browser API that mediates between the relying party (the web application) and the CTAP2 authenticator.

WebAuthn uses asymmetric cryptography. During registration, the authenticator generates a key pair. The public key and a credential ID are sent to and stored by the relying party. The private key never leaves the authenticator. During authentication, the relying party sends a challenge; the authenticator signs it with the private key; the relying party verifies the signature against the stored public key.

SecurePath supports WebAuthn as a second-factor authenticator (a "roaming authenticator" in FIDO2 terminology). Platform authenticators (passkeys) are on the product roadmap for version 4.2 but are out of scope for this document.

Supported COSE (CBOR Object Signing and Encryption) algorithm identifiers:
- ES256 (ECDSA with P-256 and SHA-256) — preferred
- RS256 (RSASSA-PKCS1-v1_5 with SHA-256) — supported for legacy key compatibility
- EdDSA (Ed25519) — supported, experimental

---

## 4. System Architecture

### 4.1 Component Overview

The 2FA subsystem consists of the following components:

| Component | Technology | Responsibility |
|---|---|---|
| `auth-service` | Go 1.22, gRPC | Core authentication logic, token issuance, 2FA validation |
| `enrollment-service` | Go 1.22, REST/JSON | TOTP secret generation, QR code provisioning, WebAuthn registration ceremony |
| `session-store` | Redis 7.2 (clustered) | TOTP replay cache, session state, rate limit counters |
| `kms-proxy` | Rust, internal gRPC | Wraps AWS KMS for encryption/decryption of 2FA secrets |
| `user-db` | PostgreSQL 16 | Stores enrolled factor metadata, credential IDs, public keys |
| `notification-service` | Node.js 20 | Sends enrollment confirmation and recovery emails |
| `webapp` (frontend) | React 18, TypeScript | Enrollment UI, QR code display, TOTP input, WebAuthn trigger |

### 4.2 Authentication Flow — TOTP

```
User submits username + password
        │
        ▼
auth-service validates password (Argon2id hash comparison)
        │
        ├── FAIL → 401 INVALID_CREDENTIALS (rate-limited: 5 attempts / 15 min / IP)
        │
        └── PASS → check 2FA enrollment status
                        │
                        ├── NOT ENROLLED → issue short-lived session token (no 2FA required for legacy accounts during migration window)
                        │
                        └── ENROLLED → issue 2FA challenge token (TTL: 5 min)
                                        │
                                        ▼
                               User submits TOTP code
                                        │
                                        ├── INVALID / EXPIRED → 401 TOTP_INVALID (max 3 attempts before lockout)
                                        ├── REPLAY → 401 TOTP_REPLAY_DETECTED
                                        └── VALID → issue full session JWT (TTL: 8h, refresh token TTL: 30d)
```

### 4.3 Enrollment Flow

```
User initiates enrollment (Settings → Security → Enable 2FA)
        │
        ▼
enrollment-service generates 160-bit secret K via CSPRNG
        │
        ▼
K encrypted via kms-proxy → stored in user-db
        │
        ▼
enrollment-service generates otpauth:// URI
        │
        ▼
QR code rendered client-side (never transmitted as image — URI only)
        │
        ▼
User scans QR code with authenticator app (Google Authenticator, Authy, 1Password, etc.)
        │
        ▼
User submits confirmation TOTP code (verifies successful enrollment)
        │
        ▼
enrollment-service marks factor as ACTIVE in user-db
        │
        ▼
backup codes generated (HOTP C=0..9), displayed once, stored as bcrypt hashes
        │
        ▼
notification-service sends enrollment confirmation email
```

---

## 5. Security Controls

### 5.1 Rate Limiting and Lockout Policy

All authentication endpoints are protected by a multi-layer rate limiting strategy:

| Layer | Limit | Window | Action |
|---|---|---|---|
| IP-level (password) | 20 requests | 15 minutes | Temporary block + CAPTCHA challenge |
| Account-level (password) | 5 failures | 15 minutes | Account soft-lock, email notification |
| IP-level (TOTP) | 10 requests | 5 minutes | Temporary block |
| Account-level (TOTP) | 3 failures | 5 minutes | 2FA challenge invalidated, re-login required |
| Enrollment | 3 attempts | 1 hour | Enrollment disabled, support ticket required |

Rate limit state is stored in Redis with atomic INCR + EXPIRE operations to prevent race conditions in the distributed deployment.

### 5.2 Backup Codes

Ten single-use backup codes are issued at enrollment. Each code is an 8-character alphanumeric string (approximately 41.4 bits of entropy). Codes are:

- Displayed to the user exactly once, immediately after enrollment.
- Never stored in plaintext — only bcrypt hashes (cost factor 12) are persisted.
- Invalidated individually upon use (HOTP counter incremented in user-db).
- All invalidated upon successful 2FA re-enrollment.

Users are warned at login if fewer than 3 backup codes remain.

### 5.3 Secret Storage and Key Management

TOTP shared secrets are stored encrypted in PostgreSQL using AES-256-GCM. Encryption is performed by `kms-proxy`, which wraps AWS KMS. The data encryption key (DEK) is unique per user and is itself encrypted by a tenant-level key encryption key (KEK) stored in AWS KMS. This follows the envelope encryption pattern.

The plaintext secret `K` is held in `auth-service` memory only for the duration of the validation operation and is not written to logs, traces, or error messages under any circumstances. Log scrubbing middleware is applied at the HTTP and gRPC boundary layers to prevent accidental secret leakage.

### 5.4 Transport Security

All communication between components is encrypted in transit:

- External (browser ↔ webapp): TLS 1.3 minimum, TLS 1.2 permitted for compatibility. Cipher suites: TLS_AES_256_GCM_SHA384 (preferred), TLS_CHACHA20_POLY1305_SHA256.
- Internal (service ↔ service): mTLS enforced via service mesh (Istio 1.20). Certificate rotation: 24 hours.

### 5.5 Threat Model Summary

| Threat | Mitigation |
|---|---|
| Phishing (credential theft) | TOTP / WebAuthn as second factor; WebAuthn is phishing-resistant by origin binding |
| Credential stuffing | Rate limiting, account lockout, breach password detection (HaveIBeenPwned API, k-anonymity model) |
| TOTP code replay | Redis-backed replay cache, 90-second TTL |
| Secret exfiltration | Envelope encryption, KMS, log scrubbing, secret never persisted in plaintext |
| SIM swapping | SMS-based OTP explicitly not supported; TOTP apps and hardware keys only |
| Brute force (TOTP) | 6-digit code = 1,000,000 combinations; rate limiting reduces effective search space to < 10 codes per lockout window |
| Authenticator app loss | Backup codes, account recovery via verified email + identity verification |

---

## 6. Compliance and Standards References

| Standard | Requirement | Implementation |
|---|---|---|
| NIST SP 800-63B | AAL2 — multi-factor authentication required for sensitive operations | TOTP + password satisfies AAL2 |
| RFC 6238 | TOTP specification | Full compliance; 30-second step, HMAC-SHA1, 6-digit output |
| RFC 4226 | HOTP specification | Implemented for backup codes |
| W3C WebAuthn Level 2 | WebAuthn relying party | ES256 preferred, RS256 supported |
| SOC 2 Type II (CC6.1) | Logical access controls | 2FA enforcement policy, audit logging |
| ISO/IEC 27001:2022 A.8.5 | Secure authentication | MFA enforcement, rate limiting, session controls |
| GDPR Art. 32 | Appropriate technical measures | Encryption at rest and in transit, minimal data retention |

---

## 7. Known Limitations and Open Items

| ID | Description | Status | Owner |
|---|---|---|---|
| 2FA-LIM-01 | TOTP not enforced for legacy API key authentication | Accepted risk — API keys scoped to read-only by policy | Security Engineering |
| 2FA-LIM-02 | WebAuthn resident keys (passkeys) not yet supported | Planned for v4.2 | Platform Team |
| 2FA-LIM-03 | 2FA enforcement is opt-in for free-tier accounts during migration window (ends 2026-10-01) | Temporary policy | Product |
| 2FA-LIM-04 | Backup code entropy (41.4 bits) below NIST SP 800-63B recommendation of 64 bits for memorized secrets | Under review — planned fix in v4.1 | Security Engineering |
| 2FA-LIM-05 | Clock drift tolerance window (±30s) slightly exceeds NIST recommendation; extending to ±60s rejected by policy | Closed — accepted | Security Engineering |

---

## 8. Glossary

| Term | Definition |
|---|---|
| 2FA | Two-Factor Authentication. A security mechanism requiring two independent forms of identity verification. |
| AAL | Authenticator Assurance Level. NIST SP 800-63B classification for authentication strength (AAL1–AAL3). |
| AES-256-GCM | Advanced Encryption Standard with 256-bit key in Galois/Counter Mode. An authenticated encryption scheme. |
| Argon2id | A memory-hard password hashing algorithm. Winner of the Password Hashing Competition (PHC). |
| CBOR | Concise Binary Object Representation. A binary data serialization format used in FIDO2/CTAP2. |
| COSE | CBOR Object Signing and Encryption. Used in WebAuthn to identify cryptographic algorithms. |
| CSPRNG | Cryptographically Secure Pseudo-Random Number Generator. |
| CTAP2 | Client to Authenticator Protocol version 2. The FIDO Alliance protocol between a platform and a hardware authenticator. |
| DEK | Data Encryption Key. In envelope encryption, the key that directly encrypts data. |
| ECDSA | Elliptic Curve Digital Signature Algorithm. |
| FIDO2 | Fast Identity Online 2. An open authentication standard comprising WebAuthn and CTAP2. |
| HMAC | Hash-based Message Authentication Code. A MAC using a cryptographic hash function. |
| HOTP | HMAC-based One-Time Password (RFC 4226). Counter-based OTP algorithm. |
| JWT | JSON Web Token. A signed, optionally encrypted token used for session representation. |
| KEK | Key Encryption Key. In envelope encryption, the key that encrypts the DEK. |
| KMS | Key Management Service. A managed service for creating and controlling cryptographic keys. |
| mTLS | Mutual TLS. TLS in which both client and server authenticate each other with certificates. |
| OTP | One-Time Password. A password valid for a single use or a short time window. |
| OIDC | OpenID Connect. An identity layer on top of OAuth 2.0. |
| QR Code | Quick Response Code. A 2D barcode used here to transmit the otpauth:// enrollment URI to an authenticator app. |
| RAC | Relying Party. In WebAuthn, the web application that requests and verifies authentication assertions. |
| RBAC | Role-Based Access Control. |
| Redis | An open-source, in-memory data structure store used here for rate limiting and replay prevention. |
| SAML 2.0 | Security Assertion Markup Language 2.0. An XML-based standard for federated identity. |
| SHA-1 | Secure Hash Algorithm 1. Used in HMAC-SHA1 within the TOTP algorithm. Note: SHA-1 is deprecated for most uses but remains in the TOTP spec (RFC 6238). |
| SSO | Single Sign-On. Authentication mechanism allowing one login to access multiple systems. |
| TLS 1.3 | Transport Layer Security version 1.3. The current standard for encrypted communication. |
| TOTP | Time-based One-Time Password (RFC 6238). A time-step OTP algorithm derived from HOTP. |
| WebAuthn | Web Authentication API (W3C). Browser API enabling public-key credential authentication. |

---

*End of Document — SP-SEC-2FA-001 v2.1*  
*© JPDocu Services LTD. Fictional document created for educational purposes.*

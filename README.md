# VaultRelay

**Lightweight, self-hosted, zero-knowledge End-to-End Encrypted (E2EE) messaging and encrypted file-sharing core** designed for small teams and applications handling sensitive professional communications (healthcare/therapy, legal counseling, coaching).

> **Project Status:** Specification & Pre-alpha — submitted to the NLnet Restack Fund (`2027-01-0a3`).

---

## Why VaultRelay?

Small platforms and independent practitioners often face a difficult choice:
- **Commercial Chat APIs** are closed-source, expensive at scale, and store plaintext messages on third-party clouds (creating GDPR and confidentiality risks).
- **Heavy federated stacks** introduce significant operational overhead (RAM, complex room/key-recovery UX) when a team simply needs an embeddable, single-container E2EE component.

**VaultRelay** provides a minimal, sovereign building block: a single-container **Java 17 / Netty WebSocket** zero-knowledge relay paired with reusable **Flutter (Android/iOS)** and **TypeScript (Web)** client SDKs.

---

## High-Level Architecture

```text
+---------------------------+                      +---------------------------+
|   Client A (Flutter/Web)  |                      |   Client B (Flutter/Web)  |
| - Keygen (X25519/Ed25519) |                      | - Keygen (X25519/Ed25519) |
| - Double Ratchet Session  |                      | - Double Ratchet Session  |
| - Chunked ChaCha20-Poly1305|                     | - Local Decryption        |
+-------------+-------------+                      +-------------+-------------+
              |                                                  ^
              |  Opaque Ciphertext Envelope                      |  Opaque Ciphertext Envelope
              v                                                  |
+------------------------------------------------------------------------------+
|                  VaultRelay Server (Java 17 / Netty / Docker)                |
|  - Zero-Knowledge Relay (no plaintext messages, files, or private keys)      |
|  - Multi-Tenant Isolation & Custom Auth (JWT / OIDC)                         |
|  - TTL-Based Encrypted Offline Queue & Cryptographic Erasure                 |
|  - Zero-Plaintext Push Notification Wake-Up Triggers                         |
+------------------------------------------------------------------------------+
```

---

## Core Cryptographic Design

VaultRelay does not invent custom cryptography. It builds on audited, industry-standard primitives:
- **Key Agreement & Identity:** `X25519` / `Ed25519`
- **Session Encryption:** `Double Ratchet` (with MLS-compatible framing considerations)
- **Authenticated Encryption (Messages & File Chunks):** `ChaCha20-Poly1305`
- **Client-Side Key Backup:** `Argon2id` passphrase key derivation
- **Interoperability:** Shared canonical JSON test vectors verified in CI across Dart/Flutter and TypeScript/Web

---

## Planned Repository Structure

```text
vaultrelay/
├── spec/            # Protocol specification, threat model, and JSON test vectors
├── relay-server/    # Java 17 / Netty WebSocket zero-knowledge relay + Docker setup
├── sdk-flutter/     # Flutter (Android/iOS) E2EE client SDK
├── sdk-web/         # TypeScript (Web / WebCrypto) E2EE client SDK
└── examples/        # Minimal 1-to-1 encrypted web & mobile demo applications
```

---

## Roadmap

1. **Milestone 1:** Protocol specification, threat model, and cross-platform JSON test vectors
2. **Milestone 2:** Zero-knowledge relay server core, TTL offline queue, zero-plaintext push triggers, and Docker Compose setup
3. **Milestone 3:** Flutter (Dart) and TypeScript (Web) E2EE client SDKs with secure keystore integration
4. **Milestone 4:** Streaming chunked encrypted file transfer and multi-device sync / revocation
5. **Milestone 5:** Independent security peer review, reference demo apps, and `v1.0.0` release (`GitHub`, `pub.dev`, `npm`)

---

## License

Licensed under the [Apache License 2.0](LICENSE).

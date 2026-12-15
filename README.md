# EviSign — Signed, Sealed & Delivered (`evisign.net`)

**Post-Quantum Remote Online Notarization (RON) & Tamper-Evident Electronic Courier**

Built by [SuperStack Solutions](https://superstack.solutions) for law firms, title companies, independent Texas Online Notaries, and executive signers.

---

## Try the Live Interactive Sandboxes
- **Primary Sandbox:** https://demo.evisign.net
- **Mirror Sandbox:** https://sandbox.superstack.solutions

> **Sandbox Notice:** Both demo links run in an isolated evaluation environment completely separate from production. Test booking a slot, entering the PQC RON Video Room, drawing a live signature, sealing a dossier, and verifying a tamper-evident receipt directly in your browser.

---

## Illustrated Walkthroughs
- **[The Signer Experience Tutorial](docs/SIGNER_TUTORIAL.md)** — Zero-account customer journey from slot booking to live video signing and 2-channel OTP courier pickup.
- **[The Independent Notary Experience Tutorial](docs/NOTARY_TUTORIAL.md)** — Notary onboarding, 30-minute availability scheduling, live RON room controls, electronic sealing, and Web Chain anchoring.

---

## Platform Security & Cryptographic Guarantees
- **Zero-Account Signer Flow:** Signers never create an account or install software; access uses two-channel delivery (link + out-of-band PIN/OTP).
- **Post-Quantum Ready:** Engineered around NIST post-quantum standards — **FIPS 203 (`ML-KEM`)** key encapsulation, **FIPS 204 (`ML-DSA-65`)** digital co-signatures, **AES-256-GCM** encrypted at-rest vaults, and **SHA-384** integrity digests.
- **Zero-PII Public Proofs:** Only cryptographic digests, timestamps, and verification status touch the public Web Chain — legal documents, IDs, and recordings never touch any public ledger.
- **Independent Offline Verification:** Any opposing counsel, judge, or title officer can verify a sealed packet's `SHA-384` custody receipt without trusting SuperStack servers.

---

## Notice
This repository is a public product showcase and visual walkthrough. Application source code, backend services, database schemas, and compliance integrations are proprietary to **SuperStack Solutions** and maintained in private repositories.

For enterprise pilots, law-firm onboarding, or Systems Integrator partnerships, visit **[superstack.solutions](https://superstack.solutions)** or **[evisign.net](https://evisign.net)**.

© 2026 SuperStack Solutions. All rights reserved.

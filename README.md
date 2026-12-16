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

## Platform Security & Compliance Capabilities
- **21-State RON & 10-Year TX SB 693 Record Vault (`/notary?tab=journal`):** Supports both Online (RON) Notaries across 21 supported states and Traditional/Mobile TX notaries (`$0` KBA/EVS cost for in-person § 406.014 entries), SHA-384 + ML-DSA-65 chaining, zero-PII WebChain anchoring, and 1-click JSON + PQC, CSV, Printable PDF, and sole-control decrypted A/V export.
- **Notary Vetting Kanban Board (`/notary-board`):** Interactive 4-stage `1 TAC Ch. 87` / SB 693 compliance board with Human-Only Approve Gate.
- **2-Player Co-Op Demo (`/coop`), Cloudflare Realtime TURN & Persona Embedded Flow (Sandbox):** Instant QR + 4-digit join code for dual-device Mac + iPhone sessions with cross-browser PQC media negotiation.
- **Zero-Account Signer Flow:** Signers never create an account or install software; access uses two-channel delivery (link + out-of-band PIN/OTP).
- **Post-Quantum Ready:** Engineered around NIST post-quantum standards — **FIPS 203 (`ML-KEM`)** key encapsulation, **FIPS 204 (`ML-DSA-65`)** digital co-signatures, **AES-256-GCM** encrypted at-rest vaults, and **SHA-384** integrity digests.
- **Zero-PII Public Proofs:** Private signer details, addresses, IDs, documents, and A/V recordings stay inside the AES-256-GCM encrypted Vault (exported on demand by the notary); only non-PII SHA-384 digests, UTC timestamps, 10-year retention dates, and cryptographic signatures touch public `/webchain`.
- **Independent Offline Verification:** Any opposing counsel, judge, or title officer can verify a sealed packet's `SHA-384` custody receipt without trusting SuperStack servers.

---

## Notice
This repository is a public product showcase and visual walkthrough. Application source code, backend services, database schemas, and compliance integrations are proprietary to **SuperStack Solutions** and maintained in private repositories.

For enterprise pilots, law-firm onboarding, or Systems Integrator partnerships, visit **[superstack.solutions](https://superstack.solutions)** or **[evisign.net](https://evisign.net)**.

© 2026 SuperStack Solutions. All rights reserved.

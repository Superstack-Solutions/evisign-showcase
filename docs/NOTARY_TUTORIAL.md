# The Independent Notary Experience — Step-by-Step Visual Tutorial

**Role:** Independent Commissioned Texas Online Notary Public (Neutral Third Party)

## Step 1: First-Time Registration & 1-Click Returning Sign-In
New notaries register once on `/notary` and are signed in automatically (`localStorage`). Returning notaries on any device can enter their email and click **Email Sign-In Link** for a single-use, 15-minute 1-click login:

![Step 1: Independent Notary Sign-In & Registration](./images/notary_step1_signin_register.png)

## Step 2: Publishing 30-Minute Slots & Managing the Booking Queue
Enter a shift window once (e.g., `09:00–17:00`) with **30 min (Default)** selected to auto-split into individual bookable appointments. Assigned slot bookings email a 1-click room button + `.ics`; ASAP queue requests email a link straight to **Open Firm Booking Queue**:

![Step 2A: Notary Desk — Calendar & 30-Min Slot Splitter](./images/notary_step2a_desk_30min_slots.png)

![Step 2B: Open Firm Booking Queue & Assigned Sessions](./images/notary_step2b_queue_sessions.png)

## Step 3: Running the PQC RON Video Room, Live Signature & TX Electronic Seal
Inside **`/ron`**, the Notary reviews uploaded client files in **📁 Linked Dossier & Documents** (1-click **👁 View**), confirms the Signer checks the Recording Consent box, starts **AES-256-GCM** encrypted AV recording, watches the Signer's drawn signature appear **automatically in real time (~1.2s)** inside **`✍️ Signer Signature & TX Seal`**, clicks **`🔏 Apply TX Electronic Seal & ML-DSA-65 Stamp`**, completes the Texas statutory checklist (**\$35.00 max fee cap**), and seals the hash-chained eJournal entry:

![Step 3: Notary PQC RON Video Room](./images/notary_step3_notary_ron_room.png)

## Step 4: Tamper-Evident Git Web Chain Verification
Every completed recording, eJournal entry, and Courier seal is anchored to `/webchain` with **SHA-384 + ML-DSA-65 + Ed25519** (zero PII on-chain):

![Step 4: SuperStack Git Web Chain](./images/notary_step4_webchain.png)

## Step 5: 10-Year TX SB 693 Record Vault & Notary Vetting Board
- **10-Yr Vault (`/notary?tab=journal`):** Supports both Online (RON) Notaries and Traditional/Mobile Texas Notaries (`$0` KBA/EVS cost) with 10-year retention stamps, zero-PII WebChain proofs, and 1-click sole-control export (signed JSON, CSV, Printable PDF, and decrypted A/V video).
- **Notary Vetting Kanban Board (`/notary-board`):** Interactive 4-stage `1 TAC Ch. 87` / SB 693 vetting board enforcing Human-Only Approval before live commission activation.
- **2-Player Co-Op Demo (`/coop`):** Instant QR code + 4-digit join code for side-by-side desktop Notary + mobile Signer walkthroughs.

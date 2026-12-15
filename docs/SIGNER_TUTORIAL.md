# The Signer Experience — Step-by-Step Visual Tutorial

**Zero-Account Promise:** The Signer never creates an account, installs an app, or remembers a password.

## Step 1: Picking a 30-Minute Notary Slot & Attaching Documents (`/book`)
A law firm or client opens **`/book`**, selects an individual **30-minute** appointment window on the live Texas Notary calendar, and optionally attaches individual file(s) (**`📄 Attach File(s)`**) or an entire folder (**`📁 Attach Whole Folder`**, up to 25 files / 30 MB — automatically Bates-numbered, SHA-384 hashed, and AES-256-GCM encrypted):

![Step 1: Live Independent TX Notary 30-Minute Availability Slots](./images/signer_step1_booking_slots.png)

Immediately after booking, the Signer receives an email invite + `.ics` calendar attachment. For two-channel security, the 6-digit Room PIN is intentionally omitted from the email and shared separately by the firm or notary.

## Step 2: Entering the PQC RON Video Room (PIN Gate)
At appointment time, the Signer opens their room link or enters their **Session ID** and **6-Digit Room PIN** on `/ron`:

![Step 2: Remote Online Notary Room Entry & 6-Digit PIN Gate](./images/signer_step2_room_pin_gate.png)

## Step 3: Inside the Live PQC RON Video Room — Consent, Dossier Review & Live Signature Pad
Inside the room, the Signer sees their Notary, Session Summary, **📁 Linked Dossier & Documents** (with 1-click **👁 View** for decrypted PDFs/exhibits), the **blank/unchecked Signer Recording Consent box**, a live **✍️ Sign Document Pad** (mouse, trackpad, touch, or Apple Pencil), and a collapsible **Audit Chat** drawer:

1. **Review Documents:** Open any linked exhibit inside **📁 Linked Dossier & Documents**.
2. **Give Recording Consent:** Actively check the blank **I consent to audio-video recording** checkbox.
3. **Draw & Submit Signature:** Draw your signature on the white pad, confirm your full legal name, and click **`✍️ Apply & Submit Electronic Signature`**.
4. **Live Notary Notification & TX Seal:** Within ~1.2 seconds, your drawn signature + SHA-384 digest automatically appear on the Notary's screen, unlocking **`🔏 Apply TX Electronic Seal & ML-DSA-65 Stamp`**. Once stamped, your screen updates live with the seal confirmation.

![Step 3A: Joined PQC RON Video Room](./images/signer_step3_joined_ron_room.png)

![Step 3B: Live Audit Chat Drawer Open](./images/signer_step3b_ron_room_chat.png)

## Step 4: Picking Up the Sealed Dossier (Electronic Courier)
After sealing and dispatch, the recipient opens their one-time pickup link on `/courier`, enters their out-of-band **6-Digit OTP** (5-attempt lockout protected), and downloads the decrypted dossier + SHA-384 custody receipt:

![Step 4: Electronic Courier — Verified Recipient Pickup Gate](./images/signer_step4_courier_pickup.png)

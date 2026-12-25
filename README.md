# WhatsApp & chat export to PDF for evidence: a buyer's guide

How to turn a WhatsApp, iMessage, Telegram, Instagram or Messenger chat export into a readable, numbered PDF for a lawyer, HR file or court submission: what each tool charges, which ones transcribe voice notes, where your chat is processed, and what no converter can certify.

> **Disclosure:** this guide is maintained by the maker of [ChatExhibit](https://chatexhibit.app/), one of the tools compared below. It is not an independent review. There are no affiliate links. Other converters are included because several of them are cheaper or better suited to text-only chats than ours.

Prices are in US dollars for a single chat, before any local tax. Each row was read from the tool's own public home, pricing and FAQ pages on the date in the "Checked" column. Prices and limits change, so verify on the seller's page before paying.

## Quick comparison (no overall ranking — pick by what your chat contains)

| Tool | Price for one chat | Voice notes in the PDF | Numbering & integrity marks | Supported chat exports | Where the chat is processed | Checked |
|---|---|---|---|---|---|---|
| Native WhatsApp "Export chat" | Free | Saved as separate `.opus` audio files in the `.zip`, not written out | Unnumbered `.txt` log | WhatsApp (`.txt` or `.zip` with media) | On your phone | 5 Dec 2026 |
| [PrintChat](https://printchat.app/) | $1.99 per export (free 25-message trial) | Kept as clickable links, not transcribed | Bates stamping, redaction, date filter | WhatsApp | 100% in your browser | 5 Dec 2026 |
| [ChatToCourt](https://chattocourt.com/) | $3.99 per document | Not listed | Message IDs (`M01`), redaction, attachment list | WhatsApp | 100% in your browser | 5 Dec 2026 |
| [ChatExhibit](https://chatexhibit.app/) (ours) | $4.99 per chat (5 chats for $14.99); free numbered preview | Every voice note transcribed in place (up to 10 hours of audio per chat); 1st short voice note free, +2 on sign-in | Message numbers (`M0001`), SHA-256 of original export on cover, attachment index, phone/email/name redaction | WhatsApp (`.zip`/`.txt`), iMessage (`.txt`/`.csv`), Telegram (`result.json`), Instagram & Messenger (`message_1.json`) | Chat text & photos read in your browser; only voice-note audio is sent for transcription and is not stored | 25 Dec 2026 |
| [Zap2Doc](https://zap2doc.com/) | From $5.99 one-time | Every voice note, 120 minutes included in starting price | Cover summary with SHA-256 on sample PDF, page numbers, date range | WhatsApp (`.zip` or `.txt`) | Export uploaded and deleted within 24 hours; PDF kept 7 days | 5 Dec 2026 |
| [ThreadRecap](https://threadrecap.com/) | $5 to $40 by chat size ($3+ partial) | Every voice message, no minute cap | Message numbers (`M000005`) with UTC times; no hash shown | WhatsApp | Unzipped in browser; messages and voice audio sent encrypted, photos stay on device | 5 Dec 2026 |
| [Chat to Evidence](https://chattoevidence.com/) | $9 Case Pass (valid 1 year); free preview | Not listed | Source SHA-256, certificate page with online registry ID & QR code, Bates page numbers, phone redaction | WhatsApp, Telegram, Instagram, Messenger | In your browser; file fingerprints sent to its verification registry | 5 Dec 2026 |
| [ChatToPDF](https://chattopdf.app/) | $7, $14, $29, $49 or $99 per conversion | Only from the $49 tier (up to 8 hours of audio) | Four layouts including Formal / Legal numbered entries; Excel/CSV in paid tiers | WhatsApp, Telegram and other formats | Whole `.zip` export uploaded to its server | Tested 2 Dec 2026 |

## Which option should you use?

- **A plain `.txt` file is enough for the person asking:** use WhatsApp's built-in **Export chat** for free and stop there. Do not pay for a converter you do not need.
- **Your chat is text and photos only, on the smallest budget:** **PrintChat** ($1.99) or **ChatToCourt** ($3.99) both run 100% in the browser and cost less than our tool ($4.99). Test your export in their free preview first (in our 2 Dec 2026 check, ChatToCourt accepted an iPhone export format while rejecting an Android one).
- **Your chat includes voice notes where key statements were spoken:** choose a converter that prints transcripts directly next to the message timestamp so a lawyer, mediator or HR reviewer does not have to open dozens of `.opus` files. **ChatExhibit** ($4.99 up to 10 hours of audio), **Zap2Doc** ($5.99 with 120 minutes) and **ThreadRecap** ($5–$40 by size) all transcribe in place.
- **You want an online-verifiable third-party registry QR page on a text chat:** **Chat to Evidence** ($9 Case Pass).
- **You are exporting from iMessage, Telegram Desktop (`result.json`), Instagram or Messenger (`message_1.json`):** check format support first; most converters only parse WhatsApp `.txt`/`.zip`.
- **When NOT to use any browser converter (including ours):** if a court order or opposing counsel requires a **forensic device extraction with chain-of-custody certification** from the physical phone (for example via Cellebrite, Oxygen Forensics or a licensed digital forensics examiner), self-exported `.zip` files and PDF formatters are not a substitute. Ask your attorney before spending time formatting exports yourself.

## Six checks before you hand a chat PDF to a lawyer or court clerk

1. **Keep the untouched original `.zip` export alongside the PDF.** A SHA-256 hash printed on the PDF cover (supported by ChatExhibit, Zap2Doc and Chat to Evidence) lets anyone recompute the hash of the `.zip` and verify the PDF came from that exact archive — it does **not** by itself prove the phone was never altered before export.
2. **Export "Include Media" if there are voice notes or images.** Without media included, WhatsApp writes `<Media omitted>` and no converter can recover the audio later.
3. **Verify critical voice-note transcripts by ear.** Automated speech recognition (such as Whisper models) handles clear speech well but can mishear proper names, slang, overlapping background noise or code-switching. Listen to every voice note you intend to quote and note any manual correction. See our notes on [voice-note transcription accuracy](https://chatexhibit.app/voice-note-transcription-accuracy/).
4. **Check stable line numbering.** Message numbers (`M0001`, `M0142`) or Bates page numbers let written statements cite an exact line without ambiguity across printed and screen copies.
5. **Check where privileged material is sent.** If a conversation contains attorney-client privileged, medical or confidential HR records, prefer tools that parse text and photos locally in your browser rather than uploading the entire `.zip` archive to remote storage.
6. **Confirm local filing rules early.** Small-claims courts, family courts, arbitration panels and HR investigations have different rules on redaction, page limits and audio exhibits.

## FAQ

**How do I export a WhatsApp chat to PDF with voice notes transcribed?**
In WhatsApp, open the conversation, tap the contact or group name, tap **Export chat**, and choose **Include media**. Save the `.zip` file, then open it in a converter that transcribes `.opus` audio in place (such as [ChatExhibit](https://chatexhibit.app/best-whatsapp-chat-to-pdf-converters/), Zap2Doc or ThreadRecap). Always test with the free preview before paying.

**Can any WhatsApp-to-PDF website guarantee my PDF will be admitted in court?**
No. Admissibility depends on jurisdiction, authentication testimony, the original export file and the judge or hearing officer — never on a website's marketing badge. Keep the original phone messages and the unmodified `.zip` export.

**Are there converters that work without creating an account or installing desktop software?**
Yes. PrintChat, ChatToCourt, ChatExhibit, Zap2Doc and Chat to Evidence all run in a web browser and let you preview your formatted chat before paying or registering.

## Corrections

If any price, limit or privacy detail above is out of date, open an issue with a link to the tool's public page and we will update the table. Listings are free and placement is not for sale.

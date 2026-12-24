# TrustReceipt — GenHacks

**Verify a payment receipt before you trust it.** Small online sellers ship products against fake JazzCash / Easypaisa / bank-transfer screenshots every day; the money never arrived. TrustReceipt checks the receipt text a buyer sends and returns an explainable trust score with evidence and a shareable verdict.

- **Event:** GenHacks (CAD 1,050 pool), registered. **Deadline: Dec 26, 2026, 12:00 AM ET** (earliest listing — plan to this; re-verify official page before filing). Demo video ≤3 min per scaffold plan.
- **Status:** single-file demo built Dec 18, 2026. **Not submitted.** Submission only on Umar's explicit GO.
- **Prior plan:** `~/workspace/proactivity/parallel-2026-12-17/genhacks-trustreceipt-scaffold-plan.md` (full Next.js + registry + eval plan). This demo is the zero-dependency core of that plan: the deterministic check engine, usable today.

## Run

Open `index.html` in any browser. No build, no dependencies, no network. Three one-click samples (clean / amount-edited / invoice scam) load and verify immediately.

## What it does (honestly)

Paste receipt/invoice **text** (this demo does not do image forensics and has no bank/JazzCash/Easypaisa integration and no live AI). It extracts provider, amount, amount-in-words, sender, receiver, transaction ID, date, status, balances — then runs deterministic checks, each shown with points deducted:

- Amount in words ≠ amount in figures (classic amount-edit tell)
- Balance arithmetic (previous − amount ≠ new balance)
- **Expected amount / expected receiver mismatch** (seller enters what the payment *should* say — the strongest practical signal)
- Pending/failed status passed off as paid
- Future or stale date; missing/short transaction ID
- Pressure/secrecy language; gift-card/crypto/wire demands; "bank details changed"; advance-fee patterns
- Duplicate fingerprint (localStorage in this demo; cross-seller hash registry is the production design in the scaffold plan)

Score: start 100, deduct per finding. ≥80 Likely genuine · 55–79 Suspicious · <55 High risk · too few fields → Inconclusive. Every verdict includes "what to do next" and a copyable shareable verdict for WhatsApp. Probabilistic assist, not a guarantee — ground truth is always the credit in the seller's own app.

## Verified (Dec 18, 2026)

Node logic tests extracted from the page: clean sample 100/Likely genuine; amount-edited sample 0/High risk (words mismatch + arithmetic + expected-amount + short ID); invoice-scam sample 10/High risk; gibberish → Inconclusive; pending status penalised; words-to-number and fingerprint stability checked. All script blocks syntax-checked.

## Roadmap to submission strength (from scaffold plan)

Image upload + OCR extraction, typography/metadata forensics, cross-seller duplicate registry (hash-only, Supabase), labelled synthetic eval set with measured accuracy, Roman Urdu findings, ≤3-min captioned video with verdict in first 30s. New-build boundary: fresh build; ScamShield is prior work, not resubmitted/rebranded. AI/tools disclosure required at filing.

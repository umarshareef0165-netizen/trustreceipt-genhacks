# GenHacks — Submission Draft (DO NOT SUBMIT without Umar's explicit GO)

**Project:** TrustReceipt — verify a payment screenshot before you trust it
**Deadline:** Dec 26, 2026, 12:00 AM ET (earliest listing; conflicting later listing exists — re-verify official Devpost page, freeze Dec 24, file Dec 25 PKT per scaffold plan)
**Prize pool:** CAD 1,050 · Judging (per plan, re-verify): Impact 25 / Technical 25 / Creativity 25 / Presentation 25

## Tagline
Deterministic, explainable verification for the payment receipts small sellers are scammed with every day.

## Problem
Online sellers (Instagram/WhatsApp/Facebook shops) ship against edited JazzCash/Easypaisa/bank screenshots. One seller alone cannot spot an edited amount or know the same screenshot was sent to five other shops.

## What it does
Paste receipt/invoice text + what the payment *should* say (expected amount/receiver). TrustReceipt extracts fields and runs explainable checks — amount-words vs figures, balance arithmetic, expected-value mismatch, status, date, transaction ID, pressure language, payment-method red flags, duplicate fingerprint — returning a 0–100 score, tier (Likely genuine / Suspicious / High risk / Inconclusive), evidence per point deducted, next-step guidance, and a shareable verdict.

## Built with
Single-file HTML/CSS/JS demo (zero dependencies). Deterministic rule engine; **no live AI in this demo** — labelled honestly in-app. Production design (scaffold plan): Next.js, OCR/vision extraction, hash-only cross-seller duplicate registry, synthetic eval harness.

## Honesty / limits
Probabilistic assist, not a guarantee; disclaimer on every result; no claimed JazzCash/Easypaisa integration; no fake-receipt generator or evasion content. Fresh build in the event window; prior ScamShield work not resubmitted.

## Remaining before filing (GO steps)
1. Umar GO to proceed to submission prep.
2. Decide scope: file this demo as-is vs build image/OCR + registry version (scaffold plan §11 schedule).
3. Deploy live URL (Vercel/GitHub Pages), verify logged-out mobile+desktop.
4. Public repo + README screenshots; AI/tools disclosure text.
5. Demo video ≤3:00, captioned, verdict by 0:30 (script in scaffold plan §8).
6. Re-verify official deadline/rules on Devpost; fill draft; **submit only on explicit GO**.

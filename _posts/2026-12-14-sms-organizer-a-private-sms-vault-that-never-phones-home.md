---
layout: post
title: "sms-organizer: a private SMS vault that never phones home"
date: 2026-12-14T17:00:00+05:30
canonical_url: https://dev.to/authoritydmc/sms-organizer-a-private-sms-vault-that-never-phones-home-hi7
tags:
  - android
  - privacy
  - opensource
  - showdev
---

Microsoft's SMS Organizer was genuinely useful — categories, OTP cards, bill reminders — and it's gone. **sms-organizer** is a privacy-first successor for Android, built around one rule: your messages stay on your device. (AI-assisted; directed, reviewed and tested on real Android devices.)

## Fully offline core

No account, no cloud, no trackers: sorting, classification, search and reminders all run on the phone itself — offline natural-language search across the whole inbox included. The only network calls are the optional ones you trigger or that keep the app current: OTA update checks, courier tracking when you tap a parcel, and sender brand-logo lookups. Backups are encrypted blobs *you* export (Drive/SAF) — plaintext never leaves the device.

![Passbook and balances](https://ota.rajlabs.in/static/screenshots/in.rajlabs.app.smsorganizer/v3-06_passbook_and_balances.png)

![Scam and phishing warnings](https://ota.rajlabs.in/static/screenshots/in.rajlabs.app.smsorganizer/v3-05_scam_and_phishing_warnings.png)

![Security shield](https://ota.rajlabs.in/static/screenshots/in.rajlabs.app.smsorganizer/v3-13_security_shield.png)

Demo slideshow (screenshots tour — passbook, scam shield, courier, security):

<video controls muted loop playsinline style="max-width:360px;width:100%" poster="https://ota.rajlabs.in/static/screenshots/in.rajlabs.app.smsorganizer/v3-06_passbook_and_balances.png"><source src="https://raw.githubusercontent.com/authoritydmc/shutpc/main/assets/sms-demo.mp4" type="video/mp4">Demo slideshow (MP4)</video>


## Privacy is the architecture, not a setting

- **Encrypted local vault** — SMS storage encrypted with Android Keystore-backed AES-256-GCM streamed storage, with migration that removes legacy plaintext after moving to the vault
- **On-device classification in two tiers** — instant heuristics (OTP codes, UPI wallets/UTR/RRN references, debit/credit amounts, masked accounts like `XX1234`, balance extraction, courier numbers) in under 0.1 ms, then a multi-class Naive Bayes classifier with 230+ token priors (Personal, Transactions, Promotions, Spam/Fraud, SIM-binding) in under 0.5 ms
- **Privacy sanitizer** — a deterministic redactor strips PAN, Aadhaar, emails, account numbers, UPI references, balances and phone numbers before anything is shared or exported
- **Encrypted backups you control** — password-derived AES-256-GCM (PBKDF2-HMAC-SHA256, 600k iterations, versioned `ZK01` envelopes) for Drive/SAF export; zero plaintext leaves the device
- **Zero telemetry** — no ad trackers, no analytics SDKs. The transparency audit in the repo lists exactly what ever leaves the device: OTA version check, courier AWB tracking on tap, and brand-logo lookups — nothing else

## The organizer part

Smart categories (Personal, Transactions, Promotions, Reminders, Offers, Archive, Blocked/Spam), a financial passbook with credit-card billing countdowns and spend analytics, OTP cards with 1-tap copy, auto-copy and expiry indicators, bill/flight/train reminders, auto-clean rules for OTPs and SIM-binding messages, dual-SIM support, and offline natural-language search. Android 14/15 default-SMS-app compatible.

Stack: Kotlin 2.0+, Jetpack Compose + Material 3, minSdk 26.

**Get it:** https://ota.rajlabs.in/app?package_name=in.rajlabs.app.smsorganizer — Android, distributed and updated via RajLabs OTA (source is private).

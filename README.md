# HermesCrew — Marine Crew Certification Tracker

Built with **Hermes Agent**. Tracks crew certifications against Transport Canada Marine Personnel Regulations (SOR/2007-115) and STCW Convention requirements.

**Live demo:** https://rapid-vortex-73jv.here.now/

> Note for Rubin: This is the Hermes-built version. A separate Claude-built version may exist. The "Hermes" prefix distinguishes this one.

## What it does

- **Rules Engine** — 10 ranks x 2 voyage streams (Domestic Great Lakes / STCW International). Auto-determines required certificates per position.
- **Coordinator Dashboard** — Fleet compliance percent, expired certs, expiring alerts, missing/unverified gaps. Clickable tiles drill into filtered crew lists.
- **Crew Self-Service** — Per-crew compliance ring, certificate list, document viewing, Download My Data and Delete My Data buttons.
- **Certs Required Column** — Shows e.g. "6/8 required" per crew member with color-coding.
- **Editable Rules Matrix** — Add/remove required certificates per rank and voyage class. All changes logged in audit trail.
- **Regulation Watch** — Monitors Transport Canada, ISED, and IMO source pages for changes. Per-source baseline tracking.
- **Document Upload** — IndexedDB storage with Canvas image compression. MIME whitelist (JPEG/PNG/WebP/PDF). 10MB limit.
- **Verified Documents** — Certificates do not count toward compliance until coordinator marks them verified.

## Security and Privacy (v2.1)

- **AES-256-GCM encryption at rest** — PBKDF2 key derivation (200,000 iterations, SHA-256). All localStorage and IndexedDB data encrypted.
- **Demo Mode** — "Skip encryption" option for demonstrations. Data stored as plain text.
- **Privacy consent banner** — PIPEDA/GDPR-aligned notice on first visit.
- **Per-person data export/deletion** — Crew members can export or delete their own data.
- **Audit trail** — Every change logged with timestamp, role, action, and detail.

## Two certification streams

| Stream | Vessels | Medical Validity | Key MED |
|--------|---------|-----------------|---------|
| **Domestic** | Great Lakes / inland | 5 years | MED Domestic Vessel Safety |
| **STCW** | International / outside Anticosti | 2 years | STCW Basic Safety, Survival Craft, Advanced Firefighting |

## Regulatory references

All rules linked to official sources within the app:
- Transport Canada — Marine Personnel Regulations (SOR/2007-115)
- Transport Canada — Marine Medical Certificate Requirements
- Transport Canada — Marine Emergency Duties (MED) Training
- ISED Canada — ROC-MC Radio Operator Certificate
- Canada Shipping Act, 2001
- IMO — STCW Convention
- Transport Canada — Fatigue Management at Sea

## Built with

- **Hermes Agent** (Nous Research)
- Single-file HTML, zero dependencies
- Web Crypto API, IndexedDB, localStorage
- No server, no analytics, no tracking

---

**Created by Rubin Varghese** — June 13, 2026 — HermesCrew v2.1

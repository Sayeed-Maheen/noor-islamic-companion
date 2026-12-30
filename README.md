<p align="center">
  <img src="images/noor-logo.png" alt="NOOR Logo" width="110" />
</p>

<h1 align="center">NOOR — Islamic Companion App & Admin Studio</h1>

<p align="center">
  A calm, multilingual Islamic companion mobile app (Flutter) paired with a custom Django Unfold operations & content studio — built with authentic citations, offline-first prayer tools, and reliable push notifications.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-3.x-0B6B50?style=flat-square&logo=flutter&logoColor=white" alt="Flutter" />
  <img src="https://img.shields.io/badge/Django-REST%20Framework-064633?style=flat-square&logo=django&logoColor=white" alt="Django REST" />
  <img src="https://img.shields.io/badge/PostgreSQL-Neon-158E69?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Firebase-FCM-C6A15B?style=flat-square&logo=firebase&logoColor=white" alt="Firebase FCM" />
  <img src="https://img.shields.io/badge/Languages-EN%20%7C%20BN%20%7C%20AR-0B6B50?style=flat-square" alt="Multilingual" />
</p>

<p align="center">
  <img src="images/feature-banner.svg" alt="NOOR Feature Banner" width="100%" />
</p>

---

## Overview

**NOOR** is a full-stack Islamic companion platform designed for daily worship with clarity, speed, and zero clutter. This repository serves as a **public portfolio showcase** featuring screenshots, UI mockups, and architecture diagrams from the private production codebase.

> **Note:** Source code is kept in private repositories. This showcase highlights the UI/UX design, admin studio, and system architecture.

---

## Mobile App Preview

<p align="center">
  <img src="images/app-preview.png" alt="NOOR Mobile App Preview" width="100%" /><br />
  <sub><b>Home Dashboard</b> · <b>Prayer Times</b> (with prohibited-time alerts) · <b>Quran Reader</b> · <b>99 Names of Allah</b> — Dark &amp; Light Mode</sub>
</p>

---

## Admin Studio (NOOR Sanctuary)

Custom **Django Unfold** admin dashboard styled with NOOR's emerald-and-gold palette (Light & Dark mode, mobile responsive) for managing multilingual content, verified sources, users, and push announcements.

<p align="center">
  <img src="images/admin/admin-preview.png" alt="NOOR Admin Studio Preview" width="100%" /><br />
  <sub><b>Operations Dashboard</b> (content pipeline, EN/BN/AR parity &amp; push metrics) · <b>Multilingual Content Studio</b></sub>
</p>

---

## System Architecture & User Flow

<p align="center">
  <img src="images/diagrams/system-architecture.svg" alt="NOOR System Architecture" width="100%" />
</p>

<p align="center">
  <img src="images/diagrams/app-ui-flow.svg" alt="NOOR App UI Flow" width="100%" />
</p>

---

## Key Features

### Mobile App (Flutter + Riverpod)
- **Prayer Times & Tracker:** Accurate location-based 5 Fard prayer schedules (Hanafi & Shafi), forbidden times, Hijri date, and Jummah handling on Fridays.
- **Offline-First & Connectivity Aware:** Keyed local prayer caching, last-saved location fallback with clear indicator, and smart network backoff.
- **Quran, Hadith & Knowledge:** Surah reader with bookmarks & audio, Hadith collections, 99 Names of Allah, Dua & Azkar with category filters, and Islamic Stories.
- **Daily Worship Tools:** Digital Tasbeeh, Qibla compass, Ramadan planner, Hijri calendar with moon-sighting adjustment, Fasting logs, Zakat calculator, and Masjid Finder.
- **Reliable Notifications:** Hybrid local `alarmClock` reminders + Firebase Cloud Messaging (FCM) push alerts with deduplication and a one-tap OEM background helper.
- **Multilingual & Accessible:** Full **English**, **Bangla**, and **Arabic (RTL)** localization with crafted Light and Dark themes plus Guest Mode support.

### Backend & Operations (Django REST + Vercel + Neon)
- **REST API (135 OpenAPI operations):** JWT auth with rotation, throttled public/auth endpoints, normalized JSON error envelopes, and Swagger/OpenAPI schema.
- **Editorial Content Studio:** Role-based authoring & review workflow requiring verified Quran/Hadith citations before publishing.
- **Push & Notification Engine:** Firebase Admin SDK integration with device registration, admin broadcast tools, and deduplicated server-side reminder enqueueing.
- **Security Hardened:** Proxy SSL headers, scoped throttling, `select_for_update(skip_locked=True)` dispatch safety, and strict metadata/input validation.

---

## Engineering Challenges Solved

- **Release-mode notification icons stripped by R8:** Debug builds showed all prayer alarms, while release APKs scheduled `0` alarms because R8 removed `noor_notif_large_icon`. Traced via `resources.txt`, added explicit `res/raw/keep.xml` rules plus a defensive runtime fallback, and paired with `AndroidScheduleMode.alarmClock` for reliable delivery on OEM devices.
- **Serverless `401` timeouts caused by `Content-Length` mismatch:** Unauthenticated requests hung for 18s on Vercel HTTP/1.1 after a DRF exception middleware double-wrapped already-normalized JSON envelopes without updating `Content-Length`. Fixed idempotency and added regression tests, dropping `401` latency from `18s timeout` to `< 0.8s`.
- **Offline-first prayer & location resilience:** Built keyed local caching (coordinates, madhhab, calculation method) with last-saved location fallback and smart network backoff so daily worship tools stay usable without internet or active GPS.

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Mobile App** | Flutter, Dart, Riverpod, GoRouter, Dio, Geolocator, Flutter Local Notifications, Firebase Messaging |
| **Backend API** | Python, Django, Django REST Framework, SimpleJWT, drf-spectacular (OpenAPI 3) |
| **Admin Panel** | Django Unfold (custom emerald & gold light/dark theme) |
| **Database & Hosting** | PostgreSQL (Neon), Vercel Serverless, WhiteNoise |
| **External Services** | Firebase Cloud Messaging (FCM), Brevo Email, Quran Foundation API, Sunnah.com, OpenStreetMap |

---

## Author

**Md. Sayeed Hassan Maheen**
- GitHub: [@Sayeed-Maheen](https://github.com/Sayeed-Maheen)

---

<p align="center">
  <sub>Built with care &amp; dedication. All visual assets &copy; Md. Sayeed Hassan Maheen.</sub>
</p>

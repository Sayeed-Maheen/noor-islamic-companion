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
  <img src="images/app-preview-mockup.svg" alt="NOOR Mobile App Preview Mockup" width="100%" />
</p>

<table>
  <tr>
    <td align="center" width="25%">
      <img src="images/app/home-dashboard.png" alt="Home Dashboard" width="220" /><br />
      <sub><b>Home Dashboard</b><br />Live prayer countdown, Hijri date &amp; quick tools</sub>
    </td>
    <td align="center" width="25%">
      <img src="images/app/prayer-times.png" alt="Prayer Times" width="220" /><br />
      <sub><b>Prayer Times</b><br />Daily Salah schedule &amp; prohibited-time alerts</sub>
    </td>
    <td align="center" width="25%">
      <img src="images/app/quran-reader.png" alt="Quran Reader" width="220" /><br />
      <sub><b>Quran Reader</b><br />Arabic script, phonetic guide, audio &amp; tafsir</sub>
    </td>
    <td align="center" width="25%">
      <img src="images/app/allah-names.png" alt="99 Names of Allah" width="220" /><br />
      <sub><b>99 Names of Allah</b><br />Reflections, duas &amp; verified citations</sub>
    </td>
  </tr>
</table>

<p align="center">
  <img src="images/app/digital-tasbeeh.png" alt="Digital Tasbeeh" width="220" /><br />
  <sub><b>Digital Tasbeeh</b> — Calm counter with targets &amp; saved sessions</sub>
</p>

---

## Admin Studio (NOOR Sanctuary)

Custom **Django Unfold** admin dashboard styled with NOOR's emerald-and-gold palette (Light & Dark mode, mobile responsive) for managing multilingual content, verified sources, users, and push announcements.

<p align="center">
  <img src="images/admin/admin-dashboard.png" alt="NOOR Admin Dashboard" width="100%" /><br />
  <sub><b>Operations Dashboard</b> — Content pipeline, EN/BN/AR coverage parity &amp; push metrics</sub>
</p>

<p align="center">
  <img src="images/admin/admin-content-studio.png" alt="NOOR Content Studio" width="100%" /><br />
  <sub><b>Multilingual Content Studio</b> — Sourced Dua, Azkar, Stories &amp; 99 Names management</sub>
</p>

<p align="center">
  <img src="images/admin/admin-panel-overview.svg" alt="NOOR Admin Panel UI Overview" width="100%" />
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
- **REST API (135 OpenAPI endpoints):** JWT auth with rotation, throttled public/auth endpoints, normalized JSON error envelopes, and Swagger/OpenAPI schema.
- **Editorial Content Studio:** Role-based authoring & review workflow requiring verified Quran/Hadith citations before publishing.
- **Push & Notification Engine:** Firebase Admin SDK integration with device registration, admin broadcast tools, and deduplicated server-side reminder enqueueing.
- **Security Hardened:** Proxy SSL headers, scoped throttling, `select_for_update(skip_locked=True)` dispatch safety, and strict metadata/input validation.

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

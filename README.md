# 📻 Radio Médenine — Official Mobile App & Broadcast CMS Ecosystem

![Platform](https://img.shields.io/badge/Platform-Android%20(Kotlin)%20%7C%20Web%20CMS%20%7C%20Node.js%20API-0284C7?style=for-the-badge)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack_Compose-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white)
![React](https://img.shields.io/badge/React_Admin_CMS-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![Status](https://img.shields.io/badge/Access-Proprietary_Client_Project-amber?style=for-the-badge)

> **🔒 Commercial & Proprietary Notice:** This repository serves as the **Public Architecture & Engineering Case Study** for **Radio Médenine (Médenine, Tunisia)**. The production Android, Backend API, and Admin CMS source code is maintained in a private repository (`radio-medenine-core`) to protect station infrastructure.

---

## 🎯 Product Vision & Problem Solved

**Radio Médenine** is a regional radio station in Médenine, Tunisia that publishes news, live broadcasts, and community programmes primarily across Facebook and YouTube. Previously, the station had no native mobile application and no dedicated editorial dashboard to organize articles, live streams, and youth programmes.

This system delivers:
1. **A Native Arabic-First RTL Android Application** (`Kotlin` + `Jetpack Compose`) giving listeners a fast, distraction-free mobile experience for live broadcasts, regional news, and recorded programmes.
2. **A Non-Technical Web Editorial CMS** (`React` + `TypeScript`) enabling station editors to publish articles, manage categories, and switch live broadcast sources without touching code.
3. **A Contract-Driven Backend API** (`Node.js` + `PostgreSQL`) that validates, normalizes, and serves station content with zero media-hosting overhead.

---

## 🧠 Core Architectural Decisions

### 1. Dual-Source Media Model (YouTube vs. Facebook)
The system is purposefully architected to zero out video hosting and bandwidth costs while respecting platform boundaries:

| Capability | YouTube Source | Facebook Source |
| :--- | :--- | :--- |
| **Playback Behavior** | Played **in-app** via a controlled embedded YouTube player | Opened **externally** via the native Facebook app or system browser |
| **Database Payload** | Extracted 11-character YouTube Video ID | Strictly validated & canonicalized public Facebook URL |
| **Validation Pipeline** | URL parsed server-side; raw link discarded after ID extraction | Checked against an exact host allowlist (`facebook.com`, `fb.watch`) and rebuilt cleanly |

- **Zero Meta Graph API or OAuth Fragility:** Nothing is scraped, re-hosted, or dependent on expiring Meta access tokens.

### 2. Unified Content Engine across 4 Arabic RTL Navigation Tabs

| Tab # | Arabic Title | Section | Engineering Architecture |
| :---: | :--- | :--- | :--- |
| **1** | **البث المباشر** | **Live Broadcast** | Real-time active stream configuration; plays YouTube live streams in-app or launches Facebook Live externally. |
| **2** | **أخبار** | **Regional News** | Full end-to-end editorial pipeline with category chips (including `رياضة` / Sports news filter), rich text, cover photography, and source video links. |
| **3** | **شباب ومجتمع** | **Youth & Community** | Powered by the unified Programmes engine filtered cleanly to the Youth category. |
| **4** | **برامج** | **Recorded Programmes** | Shared programme model, editor, and media player supporting both YouTube and Facebook broadcast archives. |

---

## 🏛️ End-to-End System Topology

```mermaid
flowchart LR
  subgraph Editors["Station Editorial Team"]
    CMS["React + TypeScript Admin CMS\nNews Editor • Programme Manager • Live Switcher"]
  end

  subgraph Server["Backend & Contracts Layer"]
    Contracts["Shared TypeScript Contracts\nURL Canonicalization & DTO Schemas"]
    API["Node.js REST API\nAuth • Media Validator • Public Feeds"]
    DB[("PostgreSQL Database\nnews • programmes • live_config")]
  end

  subgraph Listeners["Radio Listeners (Tunisia & Diaspora)"]
    Android["Native Android App (Kotlin / Compose)\nRTL Arabic UI • In-App YouTube • External FB Handoff"]
  end

  CMS --> Contracts
  Contracts --> API
  API <--> DB
  Android <--> API
```

---

## 🛠️ Tech Stack Summary

- **Mobile Client (`android/`):** Native Android, Kotlin, Jetpack Compose, Material 3 RTL Arabic typography, Retrofit/OkHttp, Coroutines & StateFlow.
- **Editorial Web CMS (`admin/`):** React, TypeScript, Vite, Tailwind CSS, Role-Based Editorial Authentication.
- **Backend & Shared Contracts (`backend/` & `contracts/`):** Node.js, TypeScript, PostgreSQL, strict URL parsing & allowlist validation.

---

## 👨‍💻 Author

**Wajdi** — Full-Stack & Mobile Software Engineer  
- GitHub: [@wajdi0mk](https://github.com/wajdi0mk)

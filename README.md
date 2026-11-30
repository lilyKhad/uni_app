# 🎓 UniApp: UMBB University Guide

[![Android](https://img.shields.io/badge/Android-API%2024%2B-green.svg)](https://developer.android.com)
[![Kotlin](https://img.shields.io/badge/Kotlin-1.9%2B-purple.svg)](https://kotlinlang.org)
[![Material Design 3](https://img.shields.io/badge/Material-3-blue.svg)](https://m3.material.io)
[![License](https://img.shields.io/badge/License-Unspecified-lightgrey.svg)](#13-license)

**UniApp** is a native Android application that serves as an interactive campus and academic guide for **Université M'Hamed Bougara de Boumerdès (UMBB)**. It gives students, faculty members, prospective applicants, and visitors instant access to faculties, departments, specialties, campus locations, contact details, and bilingual (English / Arabic) support.

---

## 📋 Table of Contents

- [1. Project Title and Introduction](#1-project-title-and-introduction)
- [2. Project Overview](#2-project-overview)
- [3. Features](#3-features)
- [4. Screenshots](#4-screenshots--design-mockups)
- [5. Technologies and Tools](#5-technologies-and-tools)
- [6. Project Architecture](#6-project-architecture)
- [7. Application Workflow](#7-application-workflow)
- [8. Installation and Setup](#8-installation-and-setup)
- [9. Usage Guide](#9-usage-guide)
- [10. Localization](#10-localization)
- [11. Team and Contributors](#11-team-and-contributors)
- [12. Future Improvements](#12-future-improvements)
- [13. License](#13-license)

---

## 1. Project Title and Introduction

| | |
| :--- | :--- |
| **Project Name** | UniApp (UMBB University Guide) |
| **Description** | A native Android app that helps users navigate the academic structure, campuses, and contact resources of UMBB. |
| **Main Purpose** | Simplify campus navigation and present structured academic information (faculties, departments, specialties) in English and Arabic, with dark and light mode support. |
| **Problem It Solves** | University information is scattered across many sources. UniApp brings faculty directories, department details, campus geolocation, and administrative contacts into one mobile interface. |
| **Target Users** | Current UMBB students, prospective applicants, faculty and academic staff, and campus visitors. |

---

## 2. Project Overview

UniApp is built with a clean, modular, Activity-based architecture. Each Activity handles one part of the experience: discovery, browsing, detailed inspection, campus geolocation, and language management.

The journey starts at the **Discover Dashboard**, where users can search for academic resources, explore faculties and departments, open campus maps, or switch language and theme instantly. Core sections are reachable from a persistent bottom navigation bar and card-based shortcuts.

---

## 3. Features

### 🏛️ Discover Dashboard
- **Quick search bar** to jump straight into faculty and department searches.
- **Featured navigation cards** for Faculties, Departments, and Campus Locations.
- **Persistent bottom navigation** between Discover, Faculties, and Locations.

### 📚 Faculties & Departments Browser
- **Tabbed interface** to switch between all faculties and all departments.
- **Real-time search filtering** that updates as you type.
- **RecyclerView lists** built with Material Design card components.

### 🔍 Detailed Faculty & Department Views
- **Descriptions** of faculty missions and department focus areas.
- **Specialties list** for each department.
- **Direct contact actions** using the dialer (`ACTION_DIAL`), SMS (`ACTION_SENDTO`), and email (`mailto:`) intents, populated with official contact data.
- **One-tap map opening** for campus locations in an external map app.

### 📍 Campus Locations & Maps
- **Campus directory** with cards for each UMBB campus (North, South, West, Boudouaou) and the faculties located there.
- **Map integration** that opens campus coordinates or the main university map through `MapHelper`.

### 🌐 Bilingual Support (English & Arabic)
- **Instant language switching** using Android 13+ App Locales (`AppCompatDelegate.setApplicationLocales`).
- **Full RTL support**, with the layout mirrored automatically when Arabic is selected.

### 🌙 Dark & Light Mode
- **Instant theme switching** between Light and Dark.
- **Persistence:** theme preferences are saved locally with `SharedPreferences`.

---

## 4. Screenshots & Design Mockups

### 🎨 UI/UX Design Mockups
The initial design covering Discover, Faculties, Faculty Details, and Department Details:

![Design Mockups](app/src/main/res/mipmap-xxxhdpi/figma.png)

### 📱 Implemented Application Screens
Screenshots captured from the running Android app:

| Discover Dashboard | Faculties Browser | Campus Locations |
| :---: | :---: | :---: |
| ![Discover Screen](app/src/main/res/mipmap-xxxhdpi/discover.png) | ![Faculties Screen](app/src/main/res/mipmap-xxxhdpi/faculties.png) | ![Location Screen](app/src/main/res/mipmap-xxxhdpi/location.png) |

---

## 5. Technologies and Tools

| Category | Technology / Library | Version | Description |
| :--- | :--- | :--- | :--- |
| **Language** | Kotlin | 1.9+ | Primary programming language |
| **Platform** | Android SDK / AndroidX | Min API 24 / Target & Compile 37 | Core Android platform APIs |
| **UI Library** | Material Design 3 | 1.14.0 | Material components, cards, buttons, bottom navigation |
| **Layouts** | ConstraintLayout | 2.2.2 | Flexible, responsive view hierarchies |
| **Activity APIs** | Activity KTX | 1.13.0 | Kotlin extensions for the Activity lifecycle |
| **Compatibility** | AndroidX AppCompat | 1.8.0 | Backward-compatible components and App Locales support |
| **Build System** | Gradle (Kotlin DSL) | AGP 9.5.1 | Gradle configuration with Version Catalogs (`libs.versions.toml`) |
| **IDE** | Android Studio | Latest | Integrated development environment |

---

## 6. Project Architecture

The project follows an Activity-based structure inside the `com.example.uniapp` package.

### Directory Structure
```text
uniApp/
├── app/
│   ├── build.gradle.kts
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/com/example/uniapp/
│       │   ├── DepartmentAdapter.kt
│       │   ├── DepartmentDetailsActivity.kt
│       │   ├── DiscoverActivity.kt
│       │   ├── FacultiesActivity.kt
│       │   ├── FacultyAdapter.kt
│       │   ├── FacultyDetailsActivity.kt
│       │   ├── LanguageActivity.kt
│       │   ├── LanguageHelper.kt
│       │   ├── LocationActivity.kt
│       │   ├── MapHelper.kt
│       │   └── UmbbData.kt
│       └── res/
│           ├── drawable/     # Vectors, selectors, backgrounds
│           ├── layout/       # Activity and list item layouts
│           ├── menu/         # Bottom navigation menu
│           ├── mipmap-xxxhdpi/ # Design mockup and screen captures
│           ├── values/       # English strings, colors, themes, styles
│           ├── values-ar/    # Arabic strings
│           └── values-night/ # Dark mode overrides
├── build.gradle.kts
├── settings.gradle.kts
└── gradle.properties
```

### Core Components
- **`DiscoverActivity`**: Entry point and dashboard.
- **`FacultiesActivity`**: Tabbed browser for faculties and departments, with real-time filtering.
- **`FacultyDetailsActivity`**: Faculty description, contact buttons, and list of departments.
- **`DepartmentDetailsActivity`**: Department information and academic specialties.
- **`LocationActivity`**: Campus overview and map integration.
- **`LanguageActivity`**: Language management screen (currently a stub).
- **`UmbbData`**: Static data repository for faculties, departments, specialties, and campuses.
- **`LanguageHelper`**: Runtime language switching and highlight states.
- **`MapHelper`**: Builds geographic map query intents.

---

## 7. Application Workflow

```mermaid
graph TD
    A[DiscoverActivity<br/>Dashboard] -->|Faculties / Search| B[FacultiesActivity<br/>Faculties & Departments]
    A -->|Location / View Map| C[LocationActivity<br/>Campuses & Maps]
    B -->|Select Faculty| D[FacultyDetailsActivity<br/>Faculty Info & Departments]
    B -->|Select Department| E[DepartmentDetailsActivity<br/>Department Info & Specialties]
    D -->|Select Department| E
    C -->|Select Campus| F[External Map App<br/>Geolocation Intent]
```

Theme and language can be toggled from any screen through the top app bar.

---

## 8. Installation and Setup

### Prerequisites
- **Android Studio** (Hedgehog / Iguana or newer recommended)
- **JDK 11** or higher
- **Android SDK** with Compile SDK 37 and Min SDK 24
- A physical Android device (Android 7.0+) or an Android Emulator

### Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/lilyKhad/uni_app.git
   ```

2. **Open the project in Android Studio**
   - Select **Open** and choose the cloned `uni_app` folder.

3. **Sync Gradle**
   - Let Android Studio download dependencies, or run **File > Sync Project with Gradle Files**.

4. **Set up a device**
   - Open **Device Manager** and create or launch a virtual device (API 24 or higher).
   - Or connect a physical device with USB debugging enabled.

5. **Build and run**
   - Click **Run 'app'** (▶) or press `Shift + F10`.

---

## 9. Usage Guide

1. **Launch the app.** It opens on the **Discover Dashboard**, with search, featured cards, and map links.
2. **Browse faculties and departments.** Tap **Faculties** or **Departments** to open `FacultiesActivity`, then use the search bar to filter.
3. **View details.** Tap a faculty to see its description, phone, email, and departments. Tap a department to see its specialties.
4. **Contact a faculty.** On a details screen, tap the Call, SMS, or Email button to open your device's native app.
5. **Check locations.** Tap **Location** in the bottom navigation to see all campuses, then tap a card to open directions.
6. **Change language or theme.** Use the language switch (EN / العربية) or the theme icon in the top app bar.

---

## 10. Localization

UniApp is bilingual, with English and Arabic support:
- **English (default):** `app/src/main/res/values/strings.xml`
- **Arabic (`ar`):** `app/src/main/res/values-ar/strings.xml`
- **Mechanism:** Android's `AppCompatDelegate.setApplicationLocales`, which switches language at runtime without restarting the app and supports full RTL layout.

---

## 11. Team and Contributors

UniApp was built by the following contributors:

| Photo | Name | GitHub | Role |
| :---: | :--- | :--- | :--- |
| <img src="https://github.com/lilyKhad.png" width="60" alt="lilyKhad"/> | Khadidja Bourzama | [@lilyKhad](https://github.com/lilyKhad) | Project Author & Maintainer |
| <img src="https://github.com/Hania-Ziane.png" width="60" alt="Hania-Ziane"/> | Ziane Hania | [@Hania-Ziane](https://github.com/Hania-Ziane) | Contributor |
| <img src="https://github.com/Ryry205.png" width="60" alt="Ryry205"/> | Ryry205 | [@Ryry205](https://github.com/Ryry205) | Contributor |

**Institution:** Université M'Hamed Bougara de Boumerdès (UMBB)

> 🤝 Want to contribute? Pull requests and suggestions are welcome. Please open an issue or submit a PR.

---

## 12. Future Improvements

- [ ] **Favorites & bookmarks:** Save frequently accessed faculties, departments, or courses.
- [ ] **Interactive campus map:** Integrate the Google Maps SDK in `LocationActivity` for in-app navigation.
- [ ] **Student schedule & timetable:** Personal class schedule and exam timetable tracker.
- [ ] **Offline caching:** Local Room database for faster offline access to university directories.
- [ ] **Push notifications:** Announcements, events, and deadline alerts.

---

## 13. License

This project currently has no specific license (**All Rights Reserved / Unspecified**). Please contact the repository owner for permission regarding commercial use or redistribution.
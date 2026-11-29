# 🎓 UniApp — UMBB University Guide

[![Android CI](https://img.shields.io/badge/Android-API%2024%2B-green.svg)](https://developer.android.com)
[![Kotlin](https://img.shields.io/badge/Kotlin-1.9%2B-purple.svg)](https://kotlinlang.org)
[![Material Design 3](https://img.shields.io/badge/Material-3-blue.svg)](https://m3.material.io)
[![License](https://img.shields.io/badge/License-None-lightgrey.svg)](LICENSE)

**UniApp** is a comprehensive, modern Android application developed to serve as an interactive campus and academic guide for **Université M'Hamed Bougara de Boumerdès (UMBB)**. It provides students, faculty members, prospective applicants, and visitors with instant access to faculties, academic departments, study specialties, campus locations, contact details, and bilingual support.

---

## 📋 Table of Contents

- [1. Project Title and Introduction](#1-project-title-and-introduction)
- [2. Project Overview](#2-project-overview)
- [3. Features](#3-features)
- [4. Screenshots](#4-screenshots)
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

* **Project Name:** UniApp (UMBB University Guide)
* **Description:** A native Android application designed to navigate the academic structure, campuses, and contact resources of Université M'Hamed Bougara de Boumerdès (UMBB).
* **Main Purpose:** Simplify campus navigation and provide structured academic information (faculties, departments, specialties) in both English and Arabic with seamless dark/light mode support.
* **Problem It Solves:** Eliminates fragmentation in accessing university information by consolidating faculty directories, department details, campus geolocation, and administrative contact channels into a single, intuitive mobile interface.
* **Target Users:** Current UMBB students, prospective university applicants, faculty members, academic staff, and campus visitors.

---

## 2. Project Overview

UniApp is built with a clean, modular architecture centered around dedicated Activities for discovery, browsing, detailed inspection, geolocation, and localization. 

The application workflow starts at the **Discover Dashboard**, where users can quickly search for academic resources, explore faculties and departments, view campus maps, or switch languages and themes instantly. Navigation between core sections is facilitated through a persistent bottom navigation bar and intuitive card-based shortcuts.

---

## 3. Features

### 🏛️ Discover Dashboard
- **Quick Search Bar:** Instantly jump into faculty and department searches.
- **Featured Navigation Cards:** Quick-access cards for Faculties, Departments, and Campus Locations.
- **Persistent Bottom Navigation:** Seamless switching between Discover, Faculties, and Locations.

### 📚 Faculties & Departments Browser
- **Tabbed Interface:** Switch effortlessly between browsing all Faculties and all Departments.
- **Real-time Search Filtering:** Filter faculties and departments dynamically as you type.
- **Grid & List Layouts:** Clean RecyclerView implementations utilizing Material Design card components.

### 🔍 Detailed Faculty & Department Views
- **Comprehensive Descriptions:** Detailed overviews of faculty missions and department focus areas.
- **Specialties List:** View academic specialties associated with each department.
- **Direct Communication Actions:** Integrated dialer (`ACTION_DIAL`), SMS (`ACTION_SENDTO`), and email (`mailto:`) intents leveraging official faculty contact data.
- **Campus Geolocation:** One-tap integration to open campus locations on external map applications.

### 📍 Campus Locations & Maps
- **Campus Directory:** View cards for all UMBB campuses (North, South, West, Boudouaou) along with the faculties located in each.
- **Interactive Map Integration:** Open specific campus coordinates or the main university map query via `MapHelper`.

### 🌐 Bilingual Support (English & Arabic)
- **Instant Language Switching:** Seamlessly toggle between English and Arabic using Android 13+ App Locales (`AppCompatDelegate.setApplicationLocales`).
- **Full RTL Support:** Automatic right-to-left UI layout mirroring when Arabic is selected.

### 🌙 Dark & Light Mode Toggle
- **Instant Theme Switching:** Toggle between Light and Dark themes on the fly.
- **Persistence:** User theme preferences are saved locally using `SharedPreferences`.

---

## 4. Screenshots & Design Mockups

This section showcases the UI design mockups alongside the implemented Android application screens.

### 🎨 UI/UX Design Mockups
The initial design framework and flow covering Discover, Faculties, Faculty Details, and Department Details:

![Design Mockups](docs/screenshots/design_mockup.png)

### 📱 Implemented Application Screens
Real screenshots captured from the running Android application:

| Discover Dashboard | Faculties Browser | Campus Locations |
| :---: | :---: | :---: |
| ![Discover Screen](docs/screenshots/ui_discover.png) | ![Faculties Screen](docs/screenshots/ui_faculties.png) | ![Location Screen](docs/screenshots/ui_location.png) |

> 💡 **Note:** All screenshot image assets are stored in the `docs/screenshots/` directory.

---

## 5. Technologies and Tools

UniApp is engineered using modern Android development best practices and robust libraries:

| Category | Technology / Library | Version | Description |
| :--- | :--- | :--- | :--- |
| **Language** | Kotlin | 1.9+ | Primary programming language |
| **Framework** | Android SDK / AndroidX | API 24+ (Min) / 37 (Target/Compile) | Core Android platform APIs |
| **UI Library** | Material Design 3 | 1.14.0 | Material components, cards, buttons, bottom navigation |
| **UI Layouts** | ConstraintLayout | 2.2.2 | Flexible and responsive view hierarchies |
| **Activity APIs** | Activity KTX | 1.13.0 | Kotlin extensions for Activity lifecycle and view model support |
| **AppCompat** | AndroidX AppCompat | 1.8.0 | Backward-compatible UI components & App Locales support |
| **Build System** | Gradle (Kotlin DSL) | 9.5.1 (AGP) | Modern Gradle configuration with Version Catalogs (`libs.versions.toml`) |
| **Environment** | Android Studio | Latest | Integrated Development Environment |

---

## 6. Project Architecture

The project follows a clean MVC/Activity-based architecture organized into standard Android packages (`com.example.uniapp`).

### Directory Structure Tree
```text
uniApp/
├── app/
│   ├── build.gradle.kts
│   └── src/
│       └── main/
│           ├── AndroidManifest.xml
│           ├── java/com/example/uniapp/
│           │   ├── DepartmentAdapter.kt
│           │   ├── DepartmentDetailsActivity.kt
│           │   ├── DiscoverActivity.kt
│           │   ├── FacultiesActivity.kt
│           │   ├── FacultyAdapter.kt
│           │   ├── FacultyDetailsActivity.kt
│           │   ├── LanguageActivity.kt
│           │   ├── LanguageHelper.kt
│           │   ├── LocationActivity.kt
│           │   ├── MapHelper.kt
│           │   └── UmbbData.kt
│           └── res/
│               ├── drawable/          # Custom vectors, selectors, and backgrounds
│               ├── layout/            # XML layout files for activities and list items
│               ├── menu/              # Bottom navigation menu definitions
│               ├── values/            # English strings, colors, themes, styles
│               ├── values-ar/         # Arabic localized strings
│               └── values-night/      # Dark mode overrides
├── build.gradle.kts
├── settings.gradle.kts
└── gradle.properties
```

### Core Components & Responsibilities
- **`DiscoverActivity`**: Main entry point and dashboard.
- **`FacultiesActivity`**: Tabbed browser for faculties and departments with real-time search filtering.
- **`FacultyDetailsActivity`**: Detailed view displaying faculty description, contact buttons, and departmental listing.
- **`DepartmentDetailsActivity`**: Detailed view displaying department information and academic specialties.
- **`LocationActivity`**: Campus overview and map integration.
- **`LanguageActivity`**: Standalone language management stub.
- **`UmbbData`**: Static data repository storing UMBB faculties, departments, specialties, and campus details.
- **`LanguageHelper`**: Utility object managing runtime language switching and highlight states.
- **`MapHelper`**: Utility object handling geographic map query intents.

---

## 7. Application Workflow

The following flowchart illustrates the user navigation flow across the application screens:

```mermaid
graph TD
    A[DiscoverActivity <br/> Dashboard] -->|Tap Faculties / Search| B[FacultiesActivity <br/> Faculties & Departments]
    A -->|Tap Location / View Map| C[LocationActivity <br/> Campuses & Maps]
    B -->|Select Faculty| D[FacultyDetailsActivity <br/> Faculty Info & Departments]
    B -->|Select Department| E[DepartmentDetailsActivity <br/> Department Info & Specialties]
    D -->|Select Department| E
    C -->|Select Campus| F[External Map App <br/> Geolocation Intent]
    A -->|Toggle Theme / Language| A
    B -->|Toggle Theme / Language| B
    D -->|Toggle Theme / Language| D
    E -->|Toggle Theme / Language| E
    C -->|Toggle Theme / Language| C
```

---

## 8. Installation and Setup

Follow these steps to set up and run UniApp locally on your machine:

### Prerequisites
- **Android Studio** (Hedgehog / Iguana or newer recommended)
- **JDK 11** or higher
- **Android SDK** (Compile SDK 37, Min SDK 24)
- Physical Android device (Android 7.0+) or Android Emulator

### Step-by-Step Instructions

1. **Clone the Repository**
   ```bash
   git clone https://github.com/lilyKhad/uni_app.git
   ```

2. **Open in Android Studio**
   - Launch Android Studio.
   - Select **Open** and choose the cloned `uni_app` root folder.

3. **Synchronize Gradle**
   - Allow Android Studio to automatically download dependencies and synchronize Gradle files. Alternatively, click **File > Sync Project with Gradle Files**.

4. **Configure an Emulator / Device**
   - Open the **Device Manager** in Android Studio.
   - Create or launch a Virtual Device (API 24 or higher recommended).
   - Alternatively, connect a physical Android device with USB Debugging enabled.

5. **Build and Run**
   - Click the **Run 'app'** button (▶) in the toolbar or press `Shift + F10`.

---

## 9. Usage Guide

1. **Launching the App:** The app opens to the **Discover Dashboard** (`DiscoverActivity`), presenting quick search, featured cards, and map links.
2. **Browsing Faculties & Departments:** Tap on **Faculties** or **Departments** to open `FacultiesActivity`. Use the search bar to filter items instantly.
3. **Viewing Details:** Tap any faculty card to view its description, contact phone/email, and associated departments. Tap any department to see its specialties.
4. **Contacting Facilities:** In the Faculty or Department details screen, tap the Call, SMS, or Email buttons to launch your device's native communication apps.
5. **Checking Locations:** Tap **Location** in the bottom navigation bar to view all UMBB campuses and tap cards to open map directions.
6. **Switching Language & Theme:** Tap the language switcher (EN / العربية) or the theme toggle icon in the top app bar of any screen to instantly switch languages or toggle dark/light mode.

---

## 10. Localization

UniApp supports bilingual localization for English and Arabic:
- **English (Default):** Located in `app/src/main/res/values/strings.xml`.
- **Arabic (`ar`):** Located in `app/src/main/res/values-ar/strings.xml`.
- **Mechanism:** Leverages Android's native `AppCompatDelegate.setApplicationLocales` for dynamic, zero-restart language switching with full RTL layout support.

---

## 11. Team and Contributors

- **Project Author / Maintainer:** [lilyKhad](https://github.com/lilyKhad)
- **Institution:** Université M'Hamed Bougara de Boumerdès (UMBB)

> Want to contribute? Pull requests and suggestions are welcome! Please feel free to open an issue or submit a PR.

---

## 12. Future Improvements

The following enhancements are planned for future releases:
- [ ] **Favorites & Bookmarks:** Allow users to bookmark frequently accessed faculties, departments, or courses.
- [ ] **Interactive Campus Map:** Integrate Google Maps SDK directly inside `LocationActivity` for in-app navigation.
- [ ] **Student Schedule & Timetable:** Add a personalized class schedule and exam timetable tracker.
- [ ] **Offline Caching:** Implement local Room database caching for faster offline loading of university directories.
- [ ] **Push Notifications:** Send important announcements, events, and deadline alerts to users.

---

## 13. License

This project is licensed under no specific license (**All Rights Reserved / Unspecified**). Please contact the repository owner for permissions regarding commercial use or redistribution.

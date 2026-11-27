# Wander Android

A native Android travel and destination itinerary companion application built with Kotlin and XML layouts, helping users explore Philippine travel destinations and organize multi-day trip plans.

![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?style=flat-square&logo=android&logoColor=white)
![Language](https://img.shields.io/badge/Language-Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Build System](https://img.shields.io/badge/Build-Gradle_Kotlin_DSL-02303A?style=flat-square&logo=gradle&logoColor=white)
![Status](https://img.shields.io/badge/Status-In_Development-F59E0B?style=flat-square)

---

## Features

* **Animated Splash & Onboarding:** Smooth entry experience powered by fade-in XML animations (`fade_in.xml`) before routing users to authentication or the main dashboard.
* **User Authentication:** Dedicated login (`LoginActivity`) and account registration (`RegisterActivity`) flows with form validation.
* **Destination Explorer:** Browse curated tourist spots and view rich destination breakdowns, highlights, and travel details inside `DetailActivity`.
* **Multi-Day Itinerary Planner:** Organize, review, and manage daily travel schedules and planned stops via `ItineraryActivity`.
* **Bottom Navigation & Settings:** Seamless navigation across core views using `bottom_nav_menu.xml`, paired with customizable account and app preferences in `SettingsActivity`.

---

## How it Works

1. **Launch & Routing:** `SplashActivity` initializes the app theme and entry animation before transitioning to `LoginActivity` or `MainActivity`.
2. **Account Access:** Users sign in through `LoginActivity` or register a new profile in `RegisterActivity`.
3. **Explore & Plan:** From `MainActivity`, users browse featured destinations, open `DetailActivity` to inspect location specifics, and organize trip schedules inside `ItineraryActivity`.
4. **Preferences & Configuration:** Users adjust travel preferences, theme modes (`values` and `values-night`), and account settings inside `SettingsActivity`.

---

## Tech Stack

* **Language:** Kotlin
* **UI Framework:** Android XML Layouts & Material Components
* **Build System:** Gradle (Kotlin DSL with `libs.versions.toml` version catalog)
* **Architecture:** Activity-based UI flow (`com.example.wander.ui`)
* **Testing:** JUnit (`ExampleUnitTest.kt`) & AndroidX Instrumented Testing (`ExampleInstrumentedTest.kt`)

---

## Project Structure

```text
Wander_Android/
├── app/
│   ├── build.gradle.kts
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml
│       │   ├── java/com/example/wander/
│       │   │   ├── MainActivity.kt
│       │   │   └── ui/
│       │   │       ├── DetailActivity.kt
│       │   │       ├── ItineraryActivity.kt
│       │   │       ├── LoginActivity.kt
│       │   │       ├── RegisterActivity.kt
│       │   │       ├── SettingsActivity.kt
│       │   │       └── SplashActivity.kt
│       │   ├── keepRules/
│       │   │   └── rules.keep
│       │   └── res/
│       │       ├── anim/               # Fade-in transition animations
│       │       ├── drawable/           # Vector icons, backgrounds, and brand assets
│       │       ├── layout/             # Activity XML layouts
│       │       ├── menu/               # Bottom navigation menu definitions
│       │       ├── mipmap-*/           # Adaptive launcher icons
│       │       ├── values/             # Colors, strings, and light theme
│       │       ├── values-night/       # Dark theme configuration
│       │       └── xml/                # Backup and data extraction rules
│       ├── test/                       # Local unit tests
│       └── androidTest/                # Instrumented device tests
├── gradle/
│   └── libs.versions.toml              # Centralized dependency versions
├── build.gradle.kts
└── settings.gradle.kts
```

---

## Getting Started

### Prerequisites

* **Android Studio:** Ladybug or newer recommended
* **JDK:** Java 17 or higher
* **Android SDK:** Compile/Target SDK configured in `gradle/libs.versions.toml`

### Installation

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/k1iff/Wander_Android.git](https://github.com/k1iff/Wander_Android.git)
   cd Wander_Android
   ```

2. **Open in Android Studio:**
   * Launch Android Studio and select **Open**.
   * Navigate to the cloned `Wander_Android` directory and click **OK**.

3. **Sync Gradle & Run:**
   * Allow Android Studio to download dependencies and sync `gradle/libs.versions.toml`.
   * Select an Android Emulator or physical Android device with USB debugging enabled.
   * Click **Run** (`Shift + F10`) to build and install the app.

---

## Usage Examples

* **Exploring Destinations:** Launch the app, sign in via `LoginActivity`, and tap any destination card on `MainActivity` to open `DetailActivity` for full spot details.
* **Managing Itineraries:** Use the bottom navigation bar (`bottom_nav_menu.xml`) to switch to `ItineraryActivity` and review your planned daily activities.
* **Customizing Settings:** Open `SettingsActivity` from the navigation bar to update account preferences and toggle theme behavior.

---

## How to Contribute

1. **Fork the repository** on GitHub.
2. **Create a feature branch** from `main`:
   ```bash
   git checkout -b feature/your-feature-name
   ```
3. **Commit your changes** with clear, descriptive messages:
   ```bash
   git commit -m "Add destination filtering in MainActivity"
   ```
4. **Push to your branch** and open a **Pull Request** detailing your updates.

---

## Important Links

* **Repository:** [github.com/k1iff/Wander_Android](https://github.com/k1iff/Wander_Android)
* **iOS Companion App:** [github.com/k1iff/Wander_iOS](https://github.com/k1iff/Wander_iOS)
* **Issues & Bug Reports:** [github.com/k1iff/Wander_Android/issues](https://github.com/k1iff/Wander_Android/issues)

---

Made by [k1iff](https://github.com/k1iff)

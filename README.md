# MentalMath

A fun Android app for practicing and improving mental arithmetic. 
Challenge yourself with different game modes and track your progress 
across sessions.

## Status

✅ **Playable.** Core game modes implemented; not yet published to Play Store.

## Features

- **Four game modes:**
  - **Casual** — relaxed practice with no pressure
  - **Practice** — focused training on specific operation types
  - **Time Attack** — solve as many problems as possible before time runs out
  - **Survival** — one wrong answer ends the session
- Configurable difficulty levels
- Score tracking and session feedback
- Clean Jetpack Compose UI with Material 3 theming

## Tech Stack

- **Kotlin** + **Jetpack Compose**
- **MVVM** architecture with `ViewModel`
- **Navigation Compose** for screen routing
- **Material 3** design system
- Min SDK 26 (Android 8.0+) · Target SDK 36

## Architecture

```
app/src/main/java/com/example/mentalmath/
├── ui/
│   ├── screens/        # LandingScreen, QuizScreen, ScoreScreen, SelectionScreen
│   ├── components/     # Reusable UI components per screen
│   ├── viewmodel/      # State management
│   └── theme/          # Material 3 theming
└── logic/
    ├── gamemodes/      # Strategy pattern for game mode behavior
    ├── generators/     # Math problem generation
    ├── models/         # Domain models (quiz, gamemode, core)
    ├── managers/       # Session and state management
    └── utils/          # Helpers
```

The `logic` layer is intentionally UI-agnostic — game modes are 
pluggable via a factory, and problem generation is decoupled from 
rendering. This keeps the domain testable independently of Android.

## Getting Started

### Prerequisites

- Android Studio (latest stable)
- JDK 11+
- An Android device or emulator running API 26+

### Running

1. Clone the repo
2. Open in Android Studio
3. Let Gradle sync
4. Run on a device or emulator

```bash
git clone https://github.com/mariusflores/mentalmath.git
```

### Building an APK

```bash
./gradlew assembleDebug
```

Output: `app/build/outputs/apk/debug/app-debug.apk`

## Roadmap

- [ ] Publish to Google Play Store
- [ ] Session history and statistics
- [ ] Customizable problem ranges per game mode
- [ ] Accessibility improvements

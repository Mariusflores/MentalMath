# MentalMath

A fun Android app for practicing and improving mental arithmetic. 
Challenge yourself with different game modes and track your progress 
across sessions.

## Status

✅ **Playable.** Core game modes implemented; development paused.

**Note:** Development is currently on hold. After switching to an ARM-based 
laptop and not owning an Android device, the lack of emulator options made continued development difficult. A future rewrite in Flutter (to target both iOS 
and Android) is under consideration.

## Features

- **Four game modes:**
  - **Casual** — relaxed practice with no pressure
  - **Practice** — focused training play until you quit. Simple statistics after session
  - **Time Attack** — solve as many problems as possible before time runs out
  - **Survival** — You are given 3 lives. Try to survive as long as possible
- Configurable difficulty levels and number of problems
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

Development is currently paused. If resumed, likely directions include:

- [ ] Rewrite in Flutter for cross-platform (iOS + Android) support
- [ ] Publish to stores (Play Store / App Store)
- [ ] Session history and statistics
- [ ] Customizable problem ranges per game mode
- [ ] Accessibility improvements

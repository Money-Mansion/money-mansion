# Money Mansion

A Flutter financial-literacy app that brings money management into a virtual home. Users can record income and expenses, work towards savings goals, complete learning activities and furnish their room.

[Project overview and interactive room](https://sobek.sk/projects/money-mansion)

<img src="https://sobek.sk/images/money-mansion-room.webp" alt="Money Mansion: furnished room and a financial-literacy tip" width="270">

## Recognition

**Team achievements, 2026:**
- Winner of the **Community Support** category and the **Audience Award** at [LAB IT Creativity](https://www.labitcreativity.sk/rocnik-2026).
- Finalist: **top 12 of 87 teams** at [Founders Challenge](https://ickk.sk/founders-challenge/).

## What is implemented

- An interactive room editor with furniture placement, flipping, inventory and saved layouts.
- Financial screens for transactions, charts and savings goals.
- Lessons, quizzes and progress tracking.
- Onboarding and guided tutorials.
- Slovak and English localisation.
- Local SQLite storage and shared preferences.
- An internal developer dashboard for test balances, resets and logs.

## Team and contributions

Money Mansion is a **team project**. Šimon Sobek’s main contributions are the room-editing mechanic, financial screen, onboarding, tutorial and developer dashboard. The shop and the wider app include work by other team members.

## Run locally

Install a current stable Flutter SDK, its native platform toolchain and a supported device or emulator.

```sh
git clone https://github.com/Money-Mansion/money-mansion.git
cd money-mansion
flutter pub get
flutter devices
flutter run -d <device-id>
```

Android is a useful starting point. For Windows development with the desktop toolchain installed:

```sh
flutter run -d windows
```

The app uses native SQLite / FFI; a Chrome run is not an equivalent substitute for testing native storage.

## Checks

```sh
flutter analyze
flutter test
```

Tests include financial-chart data handling, semantic version comparisons and widget behaviour.

## Where to look

| Area | Source |
| --- | --- |
| App startup and providers | [lib/main.dart](lib/main.dart) |
| Room interaction | [lib/screens/room_edit_screen.dart](lib/screens/room_edit_screen.dart), [lib/games/room_world.dart](lib/games/room_world.dart) |
| Financial management | [lib/screens/financial_management_screen.dart](lib/screens/financial_management_screen.dart) |
| Onboarding | [lib/screens/onboarding_screen.dart](lib/screens/onboarding_screen.dart) |
| Tutorial state | [lib/services/tutorial_provider.dart](lib/services/tutorial_provider.dart) |
| Developer tools | [lib/features/developer/](lib/features/developer/) |
| Persistence | [lib/services/](lib/services/) |
| Tests | [test/](test/) |

**Stack:** Dart, Flutter, Flame, Provider, SQLite, SharedPreferences and fl_chart.

Release signing and other private build configuration belong in the repository’s configured secret storage, not in source files.

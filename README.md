# ✨ Flutter Glass Counter

A counter app that goes beyond the Flutter template: a **glassmorphism** card over an **animated radial-gradient background**, with smooth number transitions and haptic feedback.

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white)

## Features

- Frosted-glass card built with `BackdropFilter` and `ImageFilter.blur`
- Continuously animated radial-gradient background
- `AnimatedSwitcher` transition every time the number changes
- Haptic feedback on increment (light) and reset (medium)
- Material 3 styling

## What I practised

- Explicit animations with `AnimationController` and `AnimatedBuilder`
- Implicit animations with `AnimatedSwitcher`
- Blur and layering effects with `Stack` and `BackdropFilter`
- Platform services (`HapticFeedback`)

## Run it

Requires the [Flutter SDK](https://docs.flutter.dev/get-started/install) (Dart 3).

```bash
git clone https://github.com/ArrowBytes/flutter_counter.git
cd flutter_counter
flutter pub get
flutter run
```

Runs on Android, iOS, web and desktop.

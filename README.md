# Flutter Glass Counter

**A counter app with a frosted-glass card, animated gradient background and haptic feedback.**

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart_3-0175C2?style=flat-square&logo=dart&logoColor=white)
![Material 3](https://img.shields.io/badge/Material_3-757575?style=flat-square&logo=materialdesign&logoColor=white)

---

## Overview

A take on the classic Flutter counter that focuses on visual polish: layered blur effects, continuous background animation and smooth number transitions.

## Features

- **Glassmorphism:** frosted card built with `BackdropFilter` and `ImageFilter.blur`.
- **Animated background:** continuously moving radial gradient.
- **Number transitions:** `AnimatedSwitcher` on every change.
- **Haptics:** light feedback on increment, medium on reset.

## Tech stack

| Layer | Technology |
|---|---|
| UI | Flutter, Material 3 |
| State | `StatefulWidget`, `setState` |
| Animation | `AnimationController`, `AnimatedBuilder`, `AnimatedSwitcher` |
| Platform | `HapticFeedback` |

## Getting started

### Prerequisites

- [Flutter SDK](https://docs.flutter.dev/get-started/install) with Dart 3.8+

### Installation

```bash
git clone https://github.com/ArrowBytes/flutter-counter.git
cd flutter-counter
flutter pub get
flutter run
```

Runs on Android, iOS, web and desktop.

## Project structure

```
lib/main.dart          the whole app
test/widget_test.dart  widget test scaffold
```

---

<sub>Built by <a href="https://github.com/ArrowBytes">Pramath Ram</a> · <a href="https://linkedin.com/in/pramathram">LinkedIn</a> · <a href="mailto:rampramath@gmail.com">Email</a></sub>

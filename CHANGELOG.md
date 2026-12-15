# CHANGELOG

## 2.0.0

- **Breaking change** — The loader now uses `material_ui`. Migrate the host
  `MaterialApp` and widget tests to `package:material_ui/material_ui.dart`
  before upgrading. See the [migration guide](README.md#migrating-from-1x).
- Require Flutter 3.47.0 or later and Dart 3.13.0 or later in the Dart 3 series.
- Update both Android projects to Android Gradle Plugin 9.1.1 for Flutter 3.50.

## 1.0.4

- Align both Android projects with Flutter 3.47: Gradle 9.3.1, AGP 9.1.0, Kotlin 2.4.0, and Java 17.
- Preserve the package's Dart 3.2.2 minimum
- Make `showLoader` dismiss its dialog when the callback fails.

## 1.0.2

- Added the [DfSettings] class for setting loaders global configuration

## 1.0.1

- Updated package description
- Added the example project
- Changed method name

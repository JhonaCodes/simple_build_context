## 1.2.0

* Fixed compile errors on current Flutter: `context.bottomAppBarTheme` now returns `BottomAppBarThemeData` and `context.appBarTheme` returns `AppBarThemeData`, the types `ThemeData` exposes today.
* Flutter 3.50: replaced the deprecated `package:flutter/material.dart` imports with `package:material_ui/material_ui.dart` (now a direct dependency) where Material types are used, and `package:flutter/widgets.dart` elsewhere.
* Requires Dart `^3.14.0` and Flutter `>=3.50.0`. Older toolchains keep resolving 1.1.0.
* `flutter_lints ^6.0.0`; applied `dart fix` and the current `dart format` style.

## 1.1.0

* Removed unnecessary platform folders (android, ios, linux, macos, windows).
* Documented and improved `example/example.dart` with more use cases.
* Generated and fixed test cases in `test/simple_build_context_test.dart`.
* Updated to the latest version of Flutter and improved code documentation.

## 1.0.0

* TODO: Describe initial release.

## 1.0.1

* Minor changes

## 1.0.2

* Added correct licence

## 1.0.3

* Added visual changes for README.md

## 1.0.4

* Correct example.


## 1.0.5

* Upgrade SDK
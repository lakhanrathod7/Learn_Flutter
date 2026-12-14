# Lesson 03: Flutter Project Structure, `pubspec.yaml`, CLI Commands & Build Modes

---

## 1. Introduction
A production-grade Flutter application requires a clean directory structure, precise dependency management in `pubspec.yaml`, mastery of Flutter CLI tooling, and a firm grasp of Flutter’s 3 runtime build modes (**Debug**, **Profile**, and **Release**).

---

## 2. What We Will Learn
- Standard Flutter project root folder layout (`android/`, `ios/`, `lib/`, `pubspec.yaml`).
- Structural breakdown of `pubspec.yaml` (dependencies, dev_dependencies, assets, fonts, environment constraints).
- Key Flutter CLI commands used in daily development.
- Internal differences between **Hot Reload** and **Hot Restart**.
- Execution differences across **Debug**, **Profile**, and **Release** modes.

---

## 3. Flutter Project Root Structure

```
my_flutter_project/
├── .dart_tool/              # Temporary Dart compilation & package metadata
├── android/                 # Android native Gradle project wrappers & manifest
├── ios/                     # iOS Xcode workspace, Podfile & Info.plist
├── lib/                     # Application Dart source code entry points
│   └── main.dart            # Main application entry point
├── test/                    # Unit, Widget, and Integration tests
├── web/                     # Web app entry points and index.html
├── windows/ macos/ linux/   # Desktop native embedder hosts
├── .gitignore               # Git version control exclusions
├── analysis_options.yaml    # Linter rules and static code analysis settings
├── pubspec.lock             # Exact locked versions of all transient packages
└── pubspec.yaml             # Project configuration, assets, & dependencies
```

---

## 4. `pubspec.yaml` Structure Deep Dive

```yaml
name: flutterlearn
description: "Senior Flutter Mastery Application"
publish_to: 'none' # Prevents accidental publishing to pub.dev

version: 1.0.0+1 # Version Name (1.0.0) + Build Number (1)

environment:
  sdk: '>=3.0.0 <4.0.0' # Dart 3.x constraint

dependencies:
  flutter:
    sdk: flutter
  cupertino_icons: ^1.0.8
  provider: ^6.1.2 # Production package dependency

dev_dependencies:
  flutter_test:
    sdk: flutter
  flutter_lints: ^3.0.0 # Static analysis linter rules

flutter:
  uses-material-design: true

  # Asset Bundling Configuration
  assets:
    - assets/images/logo.png
    - assets/config/env.json

  # Custom Font Family Declaration
  fonts:
    - family: RobotoCustom
      fonts:
        - asset: assets/fonts/Roboto-Regular.ttf
        - asset: assets/fonts/Roboto-Bold.ttf
          weight: 700
```

---

## 5. Hot Reload vs. Hot Restart

| Feature | Hot Reload (`r`) | Hot Restart (`R`) |
| :--- | :--- | :--- |
| **Execution Time** | Sub-second (< 1 second). | 2 - 5 seconds. |
| **What It Preserves** | **Preserves Application State** (values in memory stay intact). | **Destroys and resets Application State** to zero. |
| **Internal Process** | Injects updated Kernel AST code deltas into running Dart VM; triggers `setState()` / widget rebuild. | Re-initializes Dart VM isolate and executes `main()` from scratch. |
| **When to Use** | UI layout tweaks, color adjustments, text changes. | Changes to `main()`, `initState()`, global singletons, or native plugins. |

---

## 6. Runtime Build Modes: Debug vs. Profile vs. Release

```
  DEBUG MODE                PROFILE MODE               RELEASE MODE
(JIT VM / DevTools)       (AOT Native + DevTools)   (Stripped AOT Binary)
  - Hot Reload ✅           - Hot Reload ❌           - Hot Reload ❌
  - Assertions ✅           - Assertions ❌           - Assertions ❌
  - Performance: Slow       - Performance: Near Native- Performance: Maximum
```

1. **Debug Mode (`flutter run`)**:
   - Compiles via JIT. Includes Dart VM, CFE, DevTools hooks, and assertion checks.
   - **Never measure performance or frame rates in Debug mode!**
2. **Profile Mode (`flutter run --profile`)**:
   - Compiles via AOT (native code) but retains tracing hooks for Flutter DevTools to profile CPU, Memory, and Frame rendering.
3. **Release Mode (`flutter run --release`)**:
   - Compiles via AOT into stripped native binaries (APK/AAB/IPA). Tree-shaking removes unused code and resources for minimal footprint and maximum speed.

---

## 7. Essential Flutter CLI Command Reference

```bash
# Analyze code for errors and static linter warnings
flutter analyze

# Verify local SDK, Android Studio, Xcode, and device setup
flutter doctor -v

# Fetch all packages listed in pubspec.yaml
flutter pub get

# Upgrade package dependencies to latest compatible versions
flutter pub upgrade

# Run app in Profile mode to measure FPS & Memory
flutter run --profile

# Build signed Android App Bundle for Google Play Store
flutter build appbundle --release

# Execute unit and widget tests
flutter test
```

---

## 8. Common Mistakes & Anti-Patterns

### ❌ BAD: Misaligning Asset Paths in `pubspec.yaml`
```yaml
# BAD: Missing trailing slash or invalid indentation will cause "Asset not found" runtime exceptions!
flutter:
assets:
  - assets/images/
```

### ✅ GOOD: Proper Indentation and Path Formatting
```yaml
# GOOD: Two-space indentation under flutter key.
flutter:
  uses-material-design: true
  assets:
    - assets/images/
```

---

## 9. Interview Preparation

### Intermediate Level
**Q: What is the difference between Hot Reload and Hot Restart in Flutter?**
*Short Pitch*: Hot Reload injects updated Dart code deltas directly into the running VM while preserving current app state, completing in under a second. Hot Restart destroys the current state, reinitializes the Dart isolate, and re-executes `main()`, taking a few seconds.

---

## 10. Practical Exercises
1. Execute `flutter analyze` in your project terminal and fix any linter warnings reported.
2. Run your app using `flutter run --profile` and connect Flutter DevTools to inspect CPU and memory graphs.

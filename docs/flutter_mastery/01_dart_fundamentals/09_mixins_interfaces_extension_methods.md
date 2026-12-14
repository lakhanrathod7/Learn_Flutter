# Lesson 09: Mixins, Implicit Interfaces, Abstract Classes, and Extension Methods

## A. Topic Introduction
Dart offers flexible composition capabilities beyond standard single-class inheritance through **Mixins**, **Implicit Interfaces**, and **Extension Methods**.

---

## B. Technical Explanation

### 1. Implicit Interfaces
Every class in Dart implicitly defines an interface containing all its instance fields and methods. Any class can implement another class using `implements`.

### 2. Mixins (`mixin` and `with`)
Mixins allow code reuse across multiple class hierarchies without single-inheritance limitations. Use the `on` keyword to constrain which superclasses can apply the mixin.

### 3. Extension Methods (`extension on`)
Extension methods allow developers to add new methods, getters, and setters to existing third-party or core libraries (such as `String`, `BuildContext`, `DateTime`) without modifying their source code or subclassing.

---

## C. Syntax & Code Examples

```dart
// Extension Method Example on String
extension StringUtils on String {
  bool get isValidEmail {
    return RegExp(r'^[\w-\.]+@([\w-]+\.)+[\w-]{2,4}$').hasMatch(this);
  }

  String get capitalize {
    if (isEmpty) return this;
    return '${this[0].toUpperCase()}${substring(1)}';
  }
}

// Mixin Example
mixin LoggerMixin {
  void logInfo(String message) {
    print('[INFO ${DateTime.now()}]: $message');
  }
}

class PatientRepository with LoggerMixin {
  void fetchPatientRecords() {
    logInfo('Fetching patient medical records from server...');
  }
}

void main() {
  print('user@email.com'.isValidEmail); // true
  print('flutter'.capitalize); // Flutter

  final repo = PatientRepository();
  repo.fetchPatientRecords();
}
```

---

## D. Practical Exercises
1. Write an `extension` on `DateTime` providing a getter `formattedDate` (`DD/MM/YYYY`).
2. Create a `ValidatorMixin` with validation methods for password strength and pass it into a Form controller.

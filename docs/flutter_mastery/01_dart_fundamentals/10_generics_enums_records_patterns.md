# Lesson 10: Generics, Enhanced Enums, Records, and Patterns (Dart 3)

## A. Topic Introduction
Dart 3 introduced major features including **Records**, **Patterns**, and **Pattern Matching** via `switch` expressions, alongside **Enhanced Enums** and **Generics**.

---

## B. Technical Explanation

### 1. Records (Dart 3)
Records are anonymous, immutable, aggregate types. They allow bundling multiple values together without defining a formal class.

### 2. Enhanced Enums
Enums in Dart can have fields, constructors, getters, and implement interfaces.

### 3. Patterns & Switch Expressions
Patterns allow destructuring and matching values against shapes, types, or record structures cleanly.

---

## C. Syntax & Code Examples

```dart
// Enhanced Enum with fields
enum ApiStatus {
  initial(code: 0, message: 'Not started'),
  loading(code: 100, message: 'In progress'),
  success(code: 200, message: 'Data loaded'),
  error(code: 500, message: 'Server failed');

  final int code;
  final String message;

  const ApiStatus({required this.code, required this.message});
}

// Generics Class for API Result Wrapping
sealed class Result<T> {}
class Success<T> extends Result<T> { final T data; Success(this.data); }
class Failure<T> extends Result<T> { final String error; Failure(this.error); }

// Functions Returning Multiple Values via Records
(String name, int age) getUserData() {
  return ('Alex', 29);
}

void main() {
  // Destructuring Record with Pattern Matching
  final (name, age) = getUserData();
  print('User: $name | Age: $age');

  // Switch Expression with Pattern Matching on Sealed Class
  Result<String> response = Success('Patient record loaded');

  final message = switch (response) {
    Success(data: final d) => 'SUCCESS: $d',
    Failure(error: final e) => 'ERROR: $e',
  };

  print(message);
}
```

---

## D. Practical Exercises
1. Write a function returning a Record containing `(double min, double max, double average)` from a List of numbers.
2. Refactor an API error response state handler using `sealed class` and a Dart 3 `switch` expression.

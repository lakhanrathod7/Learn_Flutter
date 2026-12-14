# Lesson 03: Extension Types (Dart 3), Callable Classes, and Functional Programming

## A. Topic Introduction
Dart 3 introduced **Extension Types**, a zero-cost abstraction mechanism that wraps an underlying type at compile-time without allocating wrapper objects in heap memory. This lesson also covers **Callable Classes** (`call()` method) and higher-order functional constructs.

---

## B. Technical Explanation

### 1. Extension Types (`extension type`)
Unlike regular classes or extension methods, an extension type introduces a new static compile-time type wrapping an existing representation type. At runtime, the wrapper completely disappears, incurring **zero heap allocation overhead**.

### 2. Callable Classes (`call()`)
Any Dart class that implements a method named `call()` can be invoked directly as if it were a standard function (`instance()`).

---

## C. Syntax & Code Examples

```dart
// 1. Extension Type (Zero-cost compile-time wrapper)
extension type IdNumber(int id) {
  bool get isValid => id > 0;
  void printId() => print('ID: $id');
}

// 2. Callable Class Example (Useful for Use Cases in Clean Architecture)
class AuthenticateUserUseCase {
  Future<bool> call(String username, String password) async {
    print('Authenticating $username...');
    return username == 'admin' && password == 'secret';
  }
}

void main() async {
  // Extension type usage
  final userId = IdNumber(105);
  print(userId.isValid); // true
  // At runtime, userId is compiled directly to primitive integer 105!

  // Callable class usage
  final authUseCase = AuthenticateUserUseCase();
  final isSuccess = await authUseCase('admin', 'secret'); // Invokes call() directly!
  print('Auth Result: $isSuccess');
}
```

---

## D. Practical Exercises
1. Define an `extension type` wrapping `String` to represent a `SanitizedEmail` with custom domain validation getters.
2. Implement a Clean Architecture Use Case class for `FetchPatientRecords` using a callable class structure.

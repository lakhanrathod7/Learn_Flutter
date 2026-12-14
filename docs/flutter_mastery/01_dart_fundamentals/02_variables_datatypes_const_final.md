# Lesson 02: Variables, Data Types, `var`, `final`, and `const`

## A. Topic Introduction
Variables in Dart store references to objects in heap memory. Dart is a strongly-typed language, meaning every value has a concrete type verified at compile-time.

- **Why does variable immutability matter?**
  In Flutter, state mutation control is crucial. Using `final` and `const` prevents unintended side effects, reduces memory allocation, and allows Flutter to skip unnecessary widget rebuilds.

---

## B. Real-World Analogy
- `var`: A whiteboard where you write a value, and can wipe it clean to write a new value later (as long as it's the same type of value).
- `final`: A printed paper document. Once printed at runtime (e.g. receipt generated when user clicks buy), the text cannot be altered.
- `const`: A stone carving chiseled before the building opens. The text is permanently fixed at construction (compile-time) and can never change.

---

## C. Technical Explanation

### 1. Core Data Types in Dart
- `int`: 64-bit integer numbers (e.g., `42`).
- `double`: 64-bit double-precision floating-point numbers (e.g., `3.14159`).
- `num`: Supertype of both `int` and `double`.
- `String`: UTF-16 code unit sequences (e.g., `'Flutter'`).
- `bool`: Boolean literals (`true` or `false`).
- `Object`: The root non-nullable class of the Dart type hierarchy.
- `dynamic`: Disables static type checking at compile-time. Avoid in production!

### 2. `var` vs `final` vs `const`
| Keyword | Type Inference | Reassignable? | Evaluation Time | Canonicalized in Memory? |
| :--- | :--- | :--- | :--- | :--- |
| `var` | Inferred automatically | ✅ Yes | Runtime | ❌ No |
| `final` | Inferred or Explicit | ❌ No (Single assignment) | Runtime | ❌ No |
| `const` | Inferred or Explicit | ❌ No | Compile-Time | ✅ Yes (Shared memory address) |

---

## D. Internal Working & Canonicalization
When you declare a `const` object in Dart (such as `const EdgeInsets.all(16.0)` or `const Text('Hello')`), the Dart compiler performs **object canonicalization**.

```dart
final a = const [1, 2, 3];
final b = const [1, 2, 3];

print(identical(a, b)); // Output: true! Both points to the EXACT same memory location.
```
Instead of allocating two separate List instances in heap memory, Dart reuses the single existing canonical instance created at compile-time.

---

## E. Syntax & Code Examples

```dart
void main() {
  // Type inference with var
  var appName = 'Flutter Master App'; // Inferred as String
  
  // Explicit type declaration
  int userAge = 25;
  double accountBalance = 1500.50;
  bool isActive = true;

  // Runtime immutable reference (final)
  final DateTime loginTime = DateTime.now(); // Value known ONLY at runtime

  // Compile-time constant (const)
  const double pi = 3.1415926535;
  const List<int> fixedScores = [100, 95, 90];

  print('$appName logged in at $loginTime');
}
```

---

## F. Common Mistakes & Anti-Patterns

### ❌ BAD: Overusing `dynamic`
```dart
dynamic data = 'Hello';
data = 42;
data.someNonExistentMethod(); // Compiles fine, but CRASHES at runtime! (NoSuchMethodError)
```

### ✅ GOOD: Using Strong Static Types or Generics
```dart
Object data = 'Hello';
if (data is String) {
  print(data.length); // Safe type promotion!
}
```

---

## G. Interview Preparation

### Beginner Level
**Q: What is the difference between `final` and `const` in Dart?**
*Answer*: `final` variables are initialized once at runtime (e.g. fetching current time or API response). `const` variables are compile-time constants whose values must be known before runtime. `const` objects are canonicalized in memory.

---

## H. Practical Exercises
1. Declare a variable storing current `DateTime.now()` using `final` and explain why `const` causes a compilation error.
2. Verify object canonicalization by creating two identical `const` sets and checking `identical(setA, setB)`.

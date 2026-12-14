# Lesson 03: Operators, Conditions, Control Flow, and Loops

## A. Topic Introduction
Control flow structures determine the execution path of a Dart application based on logical conditions, iteration demands, and expressions.

---

## B. Technical Explanation

### 1. Key Dart Operators
- **Arithmetic**: `+`, `-`, `*`, `/` (double division), `~/` (integer division), `%` (modulo).
- **Type Test Operators**: `is` (is type), `is!` (is not type), `as` (typecast).
- **Null-Aware Operators**:
  - `??` (If Null operator: `a ?? b` evaluates to `b` if `a` is null).
  - `??=` (Null-aware assignment: `a ??= b` assigns `b` only if `a` is null).
  - `?.` (Null-aware access: `user?.profile?.name`).
  - `!` (Null assertion operator: forces non-null, use cautiously!).
- **Cascade Notation (`..` and `?..`)**: Chain multiple calls on the same object sequence.

---

## C. Syntax & Code Examples

```dart
class UserProfile {
  String? name;
  int age = 0;

  void setName(String newName) => name = newName;
  void setAge(int newAge) => age = newAge;
}

void main() {
  // Cascade Notation Example
  final user = UserProfile()
    ..setName('Mentor')
    ..setAge(28);

  // Null-Aware Operator Example
  String? incomingName;
  String displayName = incomingName ?? 'Guest User';

  // Loops & Collections iteration
  final numbers = [10, 20, 30, 40];
  for (final n in numbers) {
    if (n > 25) {
      print('High score: $n');
    }
  }
}
```

---

## D. Common Mistakes & Anti-Patterns

### ❌ BAD: Misusing the Null Assertion Operator `!`
```dart
String? nullableTitle;
print(nullableTitle!.length); // Throws TypeError at runtime if nullableTitle is null!
```

### ✅ GOOD: Safe Handling with Null-Aware Operator `??` or Pattern Matching
```dart
String? nullableTitle;
print(nullableTitle?.length ?? 0); // Completely safe!
```

---

## E. Practical Exercises
1. Write a function that takes a nullable list of numbers and returns the sum of even numbers using `for-in` and null-aware checks.
2. Refactor object property assignment using Cascade notation (`..`).

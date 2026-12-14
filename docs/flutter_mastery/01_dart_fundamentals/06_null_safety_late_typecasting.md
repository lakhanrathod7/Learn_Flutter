# Lesson 06: Sound Null Safety, `late` Keyword, Type Casting, and Exception Handling

## A. Topic Introduction
Dart introduced **Sound Null Safety** in Dart 2.12. In a sound null-safe language, types are non-nullable by default. This eliminates runtime `NullPointerExceptions` (often referred to as computer science's "billion-dollar mistake").

---

## B. Technical Explanation

### 1. Non-Nullable vs Nullable Types
- Non-nullable: `String name = 'User';` (Cannot be assigned `null`).
- Nullable: `String? name;` (Can hold a `String` or `null`).

### 2. The `late` Keyword
The `late` keyword has two primary purposes:
1. **Lazy Initialization**: The variable is initialized only when it is accessed for the first time.
2. **Late Non-Nullable Variable**: Tells the compiler: "I guarantee this variable will be initialized before I access it."

⚠️ *Caution*: Accessing an uninitialized `late` variable throws a `LateInitializationError` at runtime!

### 3. Exception Handling: `try`, `catch`, `on`, `finally`, `rethrow`
- `on ExceptionType`: Catches specific types of exceptions.
- `catch (e, stackTrace)`: Captures the exception object and stack trace.
- `finally`: Executes cleanup code regardless of success or failure.

---

## C. Syntax & Code Examples

```dart
class NetworkService {
  // Lazy late variable initialization
  late final String apiEndpoint = _computeEndpoint();

  String _computeEndpoint() {
    print('Computing heavy API endpoint...');
    return 'https://api.healthapp.com/v1';
  }

  void fetchData() {
    try {
      // Simulating error
      throw FormatException('Invalid JSON response');
    } on FormatException catch (e, stack) {
      print('Format error encountered: ${e.message}');
      print('Stack trace: $stack');
    } catch (e) {
      print('Generic error: $e');
    } finally {
      print('Closing network socket connections.');
    }
  }
}

void main() {
  final service = NetworkService();
  // apiEndpoint is NOT computed until accessed right here!
  print(service.apiEndpoint);
  service.fetchData();
}
```

---

## D. Practical Exercises
1. Refactor unsafe nullable variable access using pattern matching or null-aware assignment.
2. Write a function with `try-on-catch-finally` that safely parses a String to an int (`int.parse`).

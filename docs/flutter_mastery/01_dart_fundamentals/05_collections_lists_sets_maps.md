# Lesson 05: Collections — Lists, Sets, Maps, Collection If/For, and Spread Operators

## A. Topic Introduction
Collections store groups of objects. Dart provides built-in support for Lists (ordered arrays), Sets (unordered unique items), and Maps (key-value pairs).

---

## B. Technical Explanation

### 1. Core Collection Types
- **List `<T>`**: Index-based ordered collection. Can allow duplicates.
- **Set `<T>`**: Collection of unique items. Operations like `contains()` run in $O(1)$ time hash lookup.
- **Map `<K, V>`**: Key-value pairs where keys must be unique.

### 2. Collection Operators
- **Spread Operator (`...` and `...?`)**: Expands items of one collection into another.
- **Collection `if`**: Conditionally includes elements inside collection literals.
- **Collection `for`**: Iterates over elements directly inside collection declaration literals.

---

## C. Syntax & Code Examples

```dart
void main() {
  bool isUserLoggedIn = true;
  List<String>? optionalPermissions = ['READ_LOGS', 'EXPORTS'];

  // Advanced Collection Literal with Collection If, For & Spread
  final navItems = [
    'Home',
    'Settings',
    if (isUserLoggedIn) 'Profile',
    if (isUserLoggedIn) 'Dashboard',
    for (int i = 1; i <= 3; i++) 'Custom Tab $i',
    ...?optionalPermissions, // Safe spread of nullable list
  ];

  print(navItems);

  // Set for Uniqueness
  final Set<int> uniqueIds = {101, 102, 103, 101}; // 101 is deduplicated
  print(uniqueIds.length); // 3

  // Map Key-Value
  final Map<String, dynamic> userJson = {
    'id': 'USR-001',
    'role': 'ADMIN',
    'active': true,
  };
}
```

---

## D. Practical Exercises
1. Build a list of bottom navigation bar tabs dynamically using Collection `if` based on user roles (`ADMIN`, `PATIENT`, `DOCTOR`).
2. Deduplicate a List of user emails using a `Set`.

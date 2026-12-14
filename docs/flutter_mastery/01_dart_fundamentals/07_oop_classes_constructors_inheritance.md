# Lesson 07: OOP — Classes, Constructors, Named Constructors, and Inheritance

## A. Topic Introduction
Dart is a pure object-oriented language where every value is an instance of a class derived from `Object`.

---

## B. Technical Explanation

### 1. Constructors in Dart
- **Generative Constructor**: Standard constructor creating a new instance.
- **Initializer List**: Initializes instance fields before the constructor body runs.
- **Named Constructor**: Provides explicit named entry points for instantiating classes (`User.fromJson(...)`).
- **Redirecting Constructor**: Redirects to another constructor in the same class.
- **Factory Constructor**: Does not always create a new instance; can return cached instances or instances of subclasses.

---

## C. Syntax & Code Examples

```dart
class User {
  final String id;
  final String name;
  final String email;

  // Generative constructor with initializing formal parameters
  User({
    required this.id,
    required this.name,
    required this.email,
  });

  // Named Factory Constructor for API JSON parsing
  factory User.fromJson(Map<String, dynamic> json) {
    return User(
      id: json['id'] as String,
      name: json['name'] as String,
      email: json['email'] as String,
    );
  }

  // Named constructor for Anonymous user
  User.anonymous()
      : id = 'GUEST-000',
        name = 'Guest User',
        email = 'guest@domain.com';
}

// Inheritance Example
class AdminUser extends User {
  final List<String> permissions;

  AdminUser({
    required super.id,
    required super.name,
    required super.email,
    required this.permissions,
  });
}
```

---

## D. Practical Exercises
1. Implement a `User.fromJson()` factory constructor with fallback defaults for missing JSON keys.
2. Create a subclass `Patient` extending `User` with additional health-record fields.

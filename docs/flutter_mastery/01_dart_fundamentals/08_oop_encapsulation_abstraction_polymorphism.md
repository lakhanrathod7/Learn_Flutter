# Lesson 08: OOP — Encapsulation, Abstraction, and Polymorphism

## A. Topic Introduction
The four pillars of Object-Oriented Programming (OOP) enable developers to write modular, reusable, and secure codebase architecture.

---

## B. Technical Explanation

### 1. Encapsulation in Dart
Dart does not have `private`, `protected`, or `public` keywords. Privacy in Dart is enforced at the **library level** (the `.dart` file level) using an underscore prefix (`_`). Variables or methods starting with `_` are invisible outside their library file.

### 2. Abstraction & Polymorphism
- **Abstraction**: Hiding complex internal implementation details behind abstract interfaces.
- **Polymorphism**: The ability of different subclass objects to respond to the same method invocation in their own unique way via `@override`.

---

## C. Syntax & Code Examples

```dart
// Abstract class (Abstraction)
abstract class PaymentProcessor {
  Future<bool> processPayment(double amount);
}

// Polymorphism Implementation 1
class StripePaymentProcessor implements PaymentProcessor {
  @override
  Future<bool> processPayment(double amount) async {
    print('Processing \$${amount} via Stripe API...');
    return true;
  }
}

// Polymorphism Implementation 2
class RazorpayProcessor implements PaymentProcessor {
  @override
  Future<bool> processPayment(double amount) async {
    print('Processing \$${amount} via Razorpay API...');
    return true;
  }
}

// Library-level Encapsulation Example
class BankAccount {
  double _balance = 0.0; // Private to this file library

  double get balance => _balance;

  void deposit(double amount) {
    if (amount > 0) {
      _balance += amount;
    }
  }
}
```

---

## D. Practical Exercises
1. Write an abstract `AuthRepository` class with `login()` and `logout()`. Create `FirebaseAuthRepository` implementing it.
2. Demonstrate encapsulation by protecting a list of private medical logs with getter accessors.

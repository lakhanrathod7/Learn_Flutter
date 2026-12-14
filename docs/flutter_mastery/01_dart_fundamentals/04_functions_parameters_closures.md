# Lesson 04: Functions, Parameters, Arrow Syntax & Closures

## A. Topic Introduction
Functions are first-class objects in Dart. This means functions can be assigned to variables, passed as arguments to other functions, and returned from functions.

---

## B. Technical Explanation

### 1. Parameter Types in Dart
- **Positional Required Parameters**: Must be passed in exact declaration order.
- **Optional Positional Parameters `[]`**: Wrapped in square brackets, order-dependent.
- **Named Parameters `{}`**: Wrapped in curly braces, passed by explicit name. Mandatory in Flutter widget constructors! Use `required` for non-nullable mandatory named arguments.

### 2. Closures
A **closure** is a function object that has access to variables in its lexical scope, even when the function is executed outside its original scope.

---

## C. Syntax & Code Examples

```dart
// Named parameters with default values (Flutter style)
void buildButton({
  required String label,
  required VoidCallback onPressed,
  double elevation = 2.0,
}) {
  print('Building button: $label with elevation $elevation');
  onPressed();
}

// Arrow Syntax (Expression functions)
int multiply(int a, int b) => a * b;

// Closure Example
Function makeAdder(int addBy) {
  return (int number) => number + addBy; // Retains addBy reference!
}

void main() {
  final addFive = makeAdder(5);
  print(addFive(10)); // Output: 15

  buildButton(
    label: 'Submit',
    onPressed: () => print('Button Clicked!'),
  );
}
```

---

## D. Practical Exercises
1. Write a function `createCounter()` returning a closure that increments and returns a private count variable every time it is called.
2. Convert positional parameter function into a clean named-parameter function with default values.

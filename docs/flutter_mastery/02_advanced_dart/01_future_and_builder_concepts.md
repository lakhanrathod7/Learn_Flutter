# Lesson 01: Advanced Futures, Completers, `Future.wait`, and `FutureBuilder` Mechanics

## A. Topic Introduction
Asynchronous operations form the foundation of responsive mobile applications. Beyond basic `async/await`, senior developers must master low-level asynchronous primitives like **Completer**, parallel future execution with **`Future.wait`**, error bubbling in futures, and how Flutter's **`FutureBuilder`** widget manages state transitions internally.

---

## B. Real-World Analogy
Imagine ordering food at a restaurant counter:
- **`Future`**: A digital buzzer given to you when you order. It promises to buzz when your food is ready.
- **`Completer`**: The kitchen staff holding the trigger button. When the cook finishes preparing the dish, they press the trigger to complete the buzzer's promise manually.
- **`Future.wait`**: A group order where 3 friends order from different stalls. The table only eats when ALL 3 buzzers have gone off simultaneously.

---

## C. Technical Explanation

### 1. The `Completer<T>` Class
A `Completer` is a low-level object that produces a `Future` and gives you explicit programmatic control to resolve (`complete(value)`) or reject (`completeError(error)`) that Future at a later time outside standard `async` block bounds.

### 2. Parallel Processing with `Future.wait`
`Future.wait([future1, future2, future3])` executes multiple asynchronous operations in parallel and returns a single Future containing a list of all resolved values in exact array order.
- By default, if any single Future in `Future.wait` fails, the entire `Future.wait` fails immediately unless `eagerError: false` is configured.

---

## D. Internal Working of `FutureBuilder`

When a `FutureBuilder` is placed in a widget tree:
1. `initState()` subscribes to the provided `Future`.
2. The widget renders initially with `ConnectionState.waiting` (or `none`).
3. When the `Future` completes, `FutureBuilder` calls `setState()`, updating `AsyncSnapshot` with `ConnectionState.done` and holding either `.data` or `.error`.

⚠️ **Crucial Senior Warning**: If you create a new `Future` directly inside the `build()` method of a `StatefulWidget` (e.g. `future: api.getData()`), EVERY TIME the widget rebuilds, a brand-new Future is instantiated, triggering unnecessary network requests! Always initialize Futures in `initState()` or a State Management Controller.

---

## E. Syntax & Code Examples

### 1. Manual Asynchronous Bridge using `Completer`
```dart
import 'dart:async';

class SocketBridge {
  final Completer<String> _authCompleter = Completer<String>();

  // Expose the Future to callers
  Future<String> get onAuthenticated => _authCompleter.future;

  // Called when raw socket packet arrives
  void handleIncomingPacket(String payload) {
    if (payload.startsWith('AUTH_SUCCESS:')) {
      final token = payload.split(':')[1];
      _authCompleter.complete(token); // Complete the Future manually!
    } else if (payload.startsWith('AUTH_ERR')) {
      _authCompleter.completeError(Exception('Authentication failed'));
    }
  }
}
```

### 2. Parallel API Execution with `Future.wait`
```dart
Future<Map<String, dynamic>> loadDashboardData() async {
  final results = await Future.wait([
    fetchUserProfile(),  // Index 0
    fetchNotifications(),// Index 1
    fetchSystemStats(),  // Index 2
  ]);

  return {
    'profile': results[0],
    'notifications': results[1],
    'stats': results[2],
  };
}

Future<String> fetchUserProfile() async => Future.delayed(Duration(seconds: 1), () => 'User Profile');
Future<int> fetchNotifications() async => Future.delayed(Duration(milliseconds: 500), () => 5);
Future<bool> fetchSystemStats() async => Future.delayed(Duration(seconds: 1), () => true);
```

---

## F. Visual Execution Flow: `Future.wait` Parallel Execution

```
Thread Starts ──► [ Future.wait Initiated ]
                      │
                      ├──► fetchUserProfile()   [==== 1.0s ====] ──┐
                      ├──► fetchNotifications() [== 0.5s ==]    ──┼──► [ Aggregated Result Returned ]
                      └──► fetchSystemStats()   [==== 1.0s ====] ──┘
```

Total elapsed time: ~1.0 second (instead of 2.5 seconds sequential)!

---

## G. Common Mistakes & Anti-Patterns

### ❌ BAD: Re-instantiating Futures inside `build()` method
```dart
class BadDashboard extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return FutureBuilder(
      future: fetchUserProfile(), // BAD! Re-triggers network request on EVERY widget rebuild!
      builder: (context, snapshot) { ... },
    );
  }
}
```

### ✅ GOOD: Storing Future instance in State
```dart
class GoodDashboard extends StatefulWidget {
  @override
  State<GoodDashboard> createState() => _GoodDashboardState();
}

class _GoodDashboardState extends State<GoodDashboard> {
  late final Future<String> _userFuture;

  @override
  void initState() {
    super.initState();
    _userFuture = fetchUserProfile(); // GOOD: Instantiated EXACTLY ONCE!
  }

  @override
  Widget build(BuildContext context) {
    return FutureBuilder<String>(
      future: _userFuture,
      builder: (context, snapshot) {
        if (snapshot.connectionState == ConnectionState.waiting) {
          return CircularProgressIndicator();
        }
        return Text(snapshot.data ?? 'No data');
      },
    );
  }
}
```

---

## H. Interview Preparation

### Advanced Level
**Q: When should you use a `Completer` instead of an `async` function?**
*Answer*: Use a `Completer` when bridging callback-based legacy APIs, event listeners, or raw WebSockets into a clean `Future`-based interface where the resolution happens asynchronously outside the scope of the initiating function body.

---

## I. Practical Exercises
1. Refactor sequential `await` network calls into a parallel `Future.wait` block.
2. Implement a `Completer` that times out after 3 seconds if not completed manually.

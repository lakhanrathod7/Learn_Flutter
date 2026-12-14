# Lesson 11: Async Programming — Futures, Streams, Isolates, and Event Loop Mechanics

## A. Topic Introduction
Asynchronous operations enable Dart applications to perform I/O tasks (such as network API requests, disk reads/writes, or database queries) without freezing the main thread or causing dropped frames in the user interface.

---

## B. Technical Explanation

### 1. The Dart Event Loop
Dart runs on a single-threaded execution model backed by two queues:
1. **Microtask Queue**: High-priority internal tasks (e.g., scheduleMicrotask). Always emptied completely before checking the Event Queue.
2. **Event Queue**: External asynchronous events (e.g., I/O, Timers, UI gestures, Futures).

```
   [ Execute Synchronous Code ]
                │
                ▼
   Is Microtask Queue Empty? ───► No ───► [ Process Next Microtask ]
                │
               Yes
                ▼
     Is Event Queue Empty?  ───► No ───► [ Process Next Event ]
```

### 2. Futures (`Future<T>`)
A `Future` represents a potential value or error that will be available in the future.
- `async` / `await`: Syntactic sugar making asynchronous code read like synchronous code.

### 3. Streams (`Stream<T>`)
A `Stream` is a continuous sequence of asynchronous events over time.
- Single-subscription streams: Can only be listened to once.
- Broadcast streams: Can have multiple listeners simultaneously (`StreamController.broadcast()`).

### 4. Isolates
When heavy computational algorithms (like image processing, parsing 50,000 JSON items, or encryption) exceed 16ms, running them on the main event loop causes frame drops ("jank"). **Isolates** create separate memory spaces and threads.

---

## C. Syntax & Code Examples

```dart
import 'dart:async';
import 'dart:isolate';

// 1. Future API Call
Future<String> fetchPatientName() async {
  await Future.delayed(Duration(seconds: 1));
  return 'John Doe';
}

// 2. Stream Data Producer
Stream<int> countSeconds() async* {
  for (int i = 1; i <= 3; i++) {
    await Future.delayed(Duration(seconds: 1));
    yield i;
  }
}

// 3. Heavy Computation on Background Isolate
int _heavyFibonacci(int n) {
  if (n <= 1) return n;
  return _heavyFibonacci(n - 1) + _heavyFibonacci(n - 2);
}

void main() async {
  print('1. Main Start');

  // Future demo
  final name = await fetchPatientName();
  print('2. Received Patient Name: $name');

  // Stream demo
  await for (final second in countSeconds()) {
    print('3. Tick: $second sec');
  }

  // Isolate demo
  final fibResult = await Isolate.run(() => _heavyFibonacci(40));
  print('4. Isolate Fibonacci Result: $fibResult');

  print('5. Main End');
}
```

---

## D. Common Mistakes & Anti-Patterns

### ❌ BAD: Forgetting `await` or Exception Handling in Futures
```dart
void loadData() {
  fetchPatientName(); // Floating Future! Unhandled exceptions will cause silent failures!
}
```

### ✅ GOOD: Proper Error Handling with `try-catch`
```dart
Future<void> loadData() async {
  try {
    final name = await fetchPatientName();
    print(name);
  } catch (e) {
    print('Error loading patient: $e');
  }
}
```

---

## E. Interview Preparation

### Advanced Level
**Q: What is the difference between Dart Isolates and traditional threads in OS?**
*Answer*: Traditional OS threads share the same memory space, requiring mutexes and locks to prevent race conditions. Dart Isolates run on separate single-threaded event loops with private memory heaps. Isolates do NOT share memory; they communicate exclusively via message passing using `SendPort` and `ReceivePort` (or `Isolate.run`), eliminating race conditions by design.

---

## F. Practical Exercises
1. Trace and write down the exact printed execution order of synchronous code, `scheduleMicrotask`, `Future.value()`, and `Future.delayed()`.
2. Implement a broadcast `StreamController` that emits live battery level updates to 2 listeners.

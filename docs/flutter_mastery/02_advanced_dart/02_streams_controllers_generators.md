# Lesson 02: Streams, StreamControllers, Reactive Transformers, and Async Generators

## A. Topic Introduction
A **Stream** is an asynchronous pipeline delivering a sequence of data over time. Streams power reactive programming in Flutter, undergirding state management solutions like BLoC, RxDart, and WebSockets.

---

## B. Technical Explanation

### 1. Types of Streams
- **Single-Subscription Stream**: Allows only one listener. Attempting to attach a second listener throws a `StateError`. Used for file reading, single API responses, or sequence transfers.
- **Broadcast Stream**: Allows multiple simultaneous listeners (`StreamController.broadcast()`). Used for global UI state events, location updates, or network status changes.

### 2. Async Generators (`async*` and `yield`)
Functions marked with `async*` return a `Stream<T>` and produce values asynchronously using the `yield` keyword (or `yield*` to delegate to another stream).

---

## C. Syntax & Code Examples

```dart
import 'dart:async';

// 1. Asynchronous Generator Function
Stream<int> countUpTo(int max) async* {
  for (int i = 1; i <= max; i++) {
    await Future.delayed(Duration(milliseconds: 500));
    yield i; // Emit next stream value
  }
}

// 2. Broadcast StreamController Implementation
class LiveChatRoom {
  final _messageController = StreamController<String>.broadcast();

  // Expose stream
  Stream<String> get messageStream => _messageController.stream;

  void sendMessage(String text) {
    _messageController.sink.add(text); // Push to sink
  }

  void dispose() {
    _messageController.close(); // Clean up memory!
  }
}

void main() async {
  final chat = LiveChatRoom();

  // Listener 1
  chat.messageStream.listen((msg) => print('UI Listener 1: $msg'));
  // Listener 2
  chat.messageStream.listen((msg) => print('Analytics Listener 2: $msg'));

  chat.sendMessage('Hello Members!');
  
  // Consuming Async Generator
  await for (final value in countUpTo(3)) {
    print('Generator yielded: $value');
  }
}
```

---

## D. Common Mistakes & Memory Leaks

### ❌ BAD: Forgetting to close `StreamController`
Leaving a `StreamController` unclosed when a widget is disposed causes **Memory Leaks** because stream subscriptions hold references to enclosing classes in heap memory!

### ✅ GOOD: Always closing StreamControllers in `dispose()`
```dart
@override
void dispose() {
  _streamController.close(); // Crucial memory cleanup!
  super.dispose();
}
```

---

## E. Interview Preparation

### Advanced Level
**Q: What is the difference between `yield` and `yield*` in Dart stream generators?**
*Answer*: `yield` emits a single value to the output stream. `yield*` delegates emission to an entire sub-stream or stream generator, piping all its values directly.

---

## F. Practical Exercises
1. Build a countdown timer stream generator (`async*`) that yields seconds remaining down to 0.
2. Implement a `StreamTransformer` that filters out duplicate consecutive items from a stream.

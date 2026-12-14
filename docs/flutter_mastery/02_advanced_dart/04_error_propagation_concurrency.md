# Lesson 04: Error Propagation, Isolate Communication, Microtasks, and Event Queues

## A. Topic Introduction
Mastering asynchronous error propagation, microtask scheduling, and bi-directional multi-threaded **Isolate communication** is essential for maintaining UI responsiveness and fault tolerance in enterprise applications.

---

## B. Technical Explanation

### 1. Microtask vs Event Queue Timing
- **Microtask Queue**: Internal synchronous scheduling queue (`scheduleMicrotask`). Always completely drained before the event loop processes any UI event or timer.
- **Event Queue**: External events, Timers, I/O operations, and Future callbacks.

### 2. Bi-directional Isolate Communication (`SendPort` & `ReceivePort`)
For long-running background tasks (like continuous background Bluetooth sync or video transcoding), simple `Isolate.run()` is insufficient. Bi-directional isolates communicate continuously via `SendPort` and `ReceivePort` channels.

---

## C. Syntax & Code Examples

```dart
import 'dart:async';
import 'dart:isolate';

// Background Isolate Entry Point
void backgroundWorker(SendPort mainSendPort) {
  final isolateReceivePort = ReceivePort();
  // Send back the worker's SendPort to main isolate
  mainSendPort.send(isolateReceivePort.sendPort);

  isolateReceivePort.listen((message) {
    print('Isolate Worker received: $message');
    if (message is String) {
      final processed = message.toUpperCase();
      mainSendPort.send('PROCESSED: $processed');
    }
  });
}

void main() async {
  // Microtask vs Event Execution Order Check
  scheduleMicrotask(() => print('Microtask 1'));
  Future(() => print('Event 1'));
  scheduleMicrotask(() => print('Microtask 2'));
  print('Synchronous Main Execution');

  // Bi-directional Isolate Communication Setup
  final mainReceivePort = ReceivePort();
  await Isolate.spawn(backgroundWorker, mainReceivePort.sendPort);

  late SendPort workerSendPort;

  mainReceivePort.listen((data) {
    if (data is SendPort) {
      workerSendPort = data;
      workerSendPort.send('hello background thread!');
    } else {
      print('Main thread received response: $data');
    }
  });
}
```

---

## D. Practical Exercises
1. Predict the exact execution output order for a mix of `print`, `scheduleMicrotask`, `Future.value`, and `Future.delayed`.
2. Implement a long-lived background isolate processing a continuous stream of incoming log strings via `ReceivePort`.

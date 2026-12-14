# Module 01: Dart Fundamentals — Interview Question Bank

---

## 🟢 Beginner Questions

### Q1: What is Dart, and why did Flutter select Dart over JavaScript or C++?
- **Core Answer**: Dart is a client-optimized, strongly typed language created by Google. Flutter chose Dart because it provides dual compilation modes: JIT for dynamic fast Hot Reload during development, and AOT to compile directly into native machine code for production binaries without needing a bridge.
- **Follow-up Q**: Does React Native compile to native code without a bridge?
- **Pitch**: "Dart gives Flutter developers the best of both worlds: dynamic developer velocity during debug via JIT compilation and native ARM64 performance in production binaries via AOT compilation."

### Q2: What is the difference between `final` and `const`?
- **Core Answer**: `final` variables are runtime immutable single-assignment values (e.g. current timestamp or API response). `const` variables are compile-time constants known before runtime. `const` objects are canonicalized in heap memory.
- **Follow-up Q**: Can a class constructor be marked `const` if one of its fields is not `final`? (Answer: No, all instance fields of a `const` constructor class MUST be `final`).

---

## 🟡 Intermediate Questions

### Q3: How does Dart handle Null Safety, and what is Sound Null Safety?
- **Core Answer**: Sound Null Safety means types are non-nullable by default. If a variable is declared as `String`, the type system guarantees it can never be `null` at runtime. Soundness means this constraint is enforced at both compile-time and runtime.
- **Follow-up Q**: What is the risk of using the null assertion operator `!`?

### Q4: Explain Mixins in Dart and how they differ from interfaces and inheritance.
- **Core Answer**: Mixins allow reusing code across multiple class hierarchies without single-inheritance limits using the `with` keyword. Interfaces enforce method signatures (`implements`), while inheritance establishes an "is-a" relationship (`extends`).

---

## 🔴 Advanced & Architecture Questions

### Q5: Explain the Dart Event Loop and how Microtasks differ from Events.
- **Core Answer**: Dart is single-threaded and driven by an Event Loop containing two queues: Microtask Queue and Event Queue. Microtasks handle high-priority internal state cleanups and run to total completion before the Event loop touches any item in the Event Queue (such as Timers, I/O, or Touch events).

### Q6: How do Isolates achieve thread-safe concurrency without mutexes or locks?
- **Core Answer**: Each Isolate has its own independent single-threaded event loop and private heap memory. Because Isolates do NOT share memory space, race conditions are impossible by design. Data is passed between Isolates exclusively via message passing (`SendPort`/`ReceivePort` or `Isolate.run`).

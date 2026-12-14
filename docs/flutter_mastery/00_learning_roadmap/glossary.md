# Technical Glossary — Dart & Flutter Engineering

This document serves as the master index for technical terms, memory models, compiler flags, architectural acronyms, and runtime concepts encountered throughout the program.

---

## 🔤 A
- **AOT (Ahead-Of-Time Compilation)**: Dart compiler mode that converts Dart code directly into native machine architecture instructions (ARM64, x86_64) prior to application execution. Used for Release builds to achieve optimal startup speed and execution performance.
- **App Lifecycle**: The series of states a mobile application passes through from initiation to destruction (`resumed`, `inactive`, `paused`, `detached`).
- **ASLR (Address Space Layout Randomization)**: Security memory protection mechanism supported in native binary builds.

## 🔤 B
- **BuildContext**: The locator object that gives a widget handle to its location in the Element tree hierarchy. Used by widgets to look up inherited widgets (`Theme.of`, `MediaQuery.of`) and obtain render bounds.

## 🔤 C
- **Canvaskit**: WebAssembly-based Skia renderer used by Flutter Web for high-fidelity canvas rendering.
- **Completer**: A low-level Dart object that produces a `Future` and allows manual completion with a value or error at a later time.
- **Const**: Compile-time constant modifier in Dart. Objects marked with `const` are canonicalized in memory by the Dart runtime so that identical `const` instances share a single memory address.

## 🔤 D
- **Dart VM**: The execution environment for Dart code featuring JIT compilation, garbage collection, and isolate management.
- **Dead Code Elimination (Tree Shaking)**: Optimization process during Release compilation that removes unused code and resources from the final binary.
- **DidUpdateWidget**: Lifecycle method called on a `State` object whenever the parent widget rebuilds and passes a new widget configuration with the same `runtimeType` and `Key`.

## 🔤 E
- **Element**: An instantiated node in the Element tree that binds a immutable `Widget` configuration to a mutable state or `RenderObject`.
- **Event Loop**: The single-threaded execution queue model in Dart that processes Microtasks queue first, followed by Event queue items (timers, tap events, I/O responses).
- **Extension Types**: Zero-cost inline wrappers in Dart 3 that wrap existing types at compile-time without heap allocation overhead.

## 🔤 F
- **Final**: Runtime single-assignment variable modifier. Can only be set once after initialization.
- **Future**: An object representing a delayed computation or eventual asynchronous result (either success value or error).

## 🔤 G
- **Garbage Collection (GC)**: The memory cleanup process in the Dart VM operating via Generational GC (Young Space / Scavenger for fast transient widget disposal, and Old Space / Mark-Sweep for long-lived objects).

## 🔤 I
- **Impeller**: Flutter's modern rendering engine designed from scratch to replace Skia. Eliminates runtime shader compilation jank by precompiling shaders at Flutter build time.
- **Isolate**: Dart's model for concurrency. Each isolate has its own isolated single-threaded event loop and private memory heap. Isolates do not share memory; they communicate exclusively via message passing (`SendPort` and `ReceivePort`).

## 🔤 J
- **JIT (Just-In-Time Compilation)**: Dart compiler mode that compiles Dart code dynamically at runtime inside the Dart VM. Supports dynamic profiling, hot reload, and hot restart during Debug builds.

## 🔤 M
- **Microtask Queue**: A high-priority queue in the Dart Event Loop executed before any item in the regular Event queue. Used for quick synchronous state cleanup.
- **Mixin**: A class capability in Dart that allows code reuse across multiple class hierarchies without requiring classical inheritance.

## 🔤 R
- **RenderObject**: The object in the Render tree responsible for sizing, layout constraints (`Constraints go down, Sizes go up`), painting pixels onto the canvas, and handling hit testing.

## 🔤 S
- **Sliver**: A portion of a scrollable area that implements custom scrolling mechanics and lazy item layout.
- **Stream**: A sequence of asynchronous events (data items or errors) delivered over time.

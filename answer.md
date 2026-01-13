# Node.js Internals – Theory

## Node.js Architecture

- Node.js follows a single-threaded, event-driven architecture.
- It uses an event loop to handle multiple client requests without creating a new thread for each request.
- Non-blocking I/O allows Node.js to perform tasks like file reading or network calls asynchronously.
- Heavy or blocking operations are delegated to background threads handled by libuv.
- This architecture makes Node.js lightweight, fast, and suitable for scalable applications.

## JavaScript Engine (V8)

- V8 is the JavaScript engine developed by Google and used by Node.js.
- It converts JavaScript code into machine code that the system can execute.
- V8 uses Just-In-Time (JIT) compilation to improve performance.
- It handles memory management using garbage collection.
- V8 executes JavaScript code but does not handle APIs like file system or networking.


## Node.js Core APIs

- Node.js Core APIs are built-in modules provided by Node.js.
- These APIs allow interaction with the operating system.
- Examples include file system access, networking, streams, and timers.
- Core APIs are written partly in JavaScript and partly in C/C++.
- They use native bindings to communicate with low-level system resources.


## Native Bindings

- Native bindings act as a bridge between JavaScript code and C/C++ code.
- They allow Node.js Core APIs to access low-level system features.
- Native bindings connect JavaScript functions to libuv and OS-level operations.
- This enables high performance while still allowing developers to write JavaScript.


## Event Loop

- The event loop is the core mechanism that allows Node.js to handle asynchronous operations.
- It continuously checks for completed tasks and executes their callbacks.
- The event loop runs on a single thread.
- It prevents blocking by offloading expensive tasks to the background.
- The event loop works closely with libuv to manage task execution.


## libuv

### What is libuv?

- libuv is a C library used by Node.js for handling asynchronous operations.
- It provides the event loop and manages non-blocking I/O.
- libuv works across different operating systems, providing a common interface.
- It handles tasks like file system access, networking, and timers.

### Why Node.js needs libuv

- Node.js is single-threaded and cannot perform blocking operations directly.
- libuv allows Node.js to perform asynchronous, non-blocking I/O efficiently.
- It manages multiple operations simultaneously without blocking the main thread.
- Without libuv, Node.js would not be able to handle high concurrency effectively.


### Responsibilities of libuv

- Managing the event loop and scheduling callbacks.
- Handling asynchronous file system operations.
- Managing networking operations (TCP, UDP, DNS).
- Providing a thread pool for expensive or blocking tasks.
- Handling timers, signals, and child processes.
- Offering a cross-platform abstraction for OS-level operations.


## Thread Pool

### What is a thread pool?

- A thread pool is a collection of background threads used to perform tasks asynchronously.
- It allows multiple blocking operations to run without stopping the main event loop.
- Threads in the pool can handle tasks like file I/O, DNS lookups, and compression.


### Why Node.js uses a thread pool

- Node.js is single-threaded, so blocking operations could freeze the main thread.
- The thread pool offloads these operations to avoid blocking the event loop.
- It helps Node.js maintain high performance and scalability.


### Operations handled by the thread pool

- File system operations (read/write)
- DNS lookups
- Compression tasks (e.g., zlib)
- Some crypto operations


## Worker Threads

### What are worker threads?

- Worker threads are separate threads in Node.js that can execute JavaScript code.
- They allow running CPU-intensive tasks without blocking the main thread.
- Each worker thread has its own event loop and memory, independent of the main thread.


### Why are worker threads needed?

- Node.js is single-threaded, so CPU-heavy tasks can block the event loop.
- Worker threads allow parallel execution of heavy computations.
- They improve performance for tasks like image processing or complex calculations.


### Difference between thread pool and worker threads

- Thread pool:
  - Managed by libuv.
  - Used for asynchronous, mostly I/O-bound tasks.
  - Limited in number (usually 4 threads by default).
- Worker threads:
  - Created by the developer as needed.
  - Used for CPU-bound tasks.
  - Each worker thread runs JavaScript independently.


## Event Loop Queues

### Macro Task Queue

- Also called the **task queue**.
- Holds callbacks from I/O operations, timers (`setTimeout`, `setInterval`), and setImmediate.
- Executed one by one in the event loop after the current executing code finishes.

### Micro Task Queue

- Also called the **job queue** or **nextTick queue**.
- Holds promises (`.then`, `.catch`) and `process.nextTick` callbacks.
- Has higher priority than macro tasks and executes before the next event loop tick.

### Execution Priority

- Micro tasks are executed **before** macro tasks in each loop iteration.
- This ensures promises and immediate jobs finish quickly even if there are many macro tasks.

### Examples of tasks in each queue

- Macro Task Queue:
  - `setTimeout`
  - `setInterval`
  - `setImmediate`
  - I/O callbacks (e.g., reading a file)
- Micro Task Queue:
  - `Promise.then` / `catch` / `finally`
  - `process.nextTick`
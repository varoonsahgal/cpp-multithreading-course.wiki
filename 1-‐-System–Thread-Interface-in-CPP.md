

# System–Thread Interface in C++

# Pre-req reading

Read here before reading this: https://github.com/varoonsahgal/cpp-multithreading-course/wiki/.5-%E2%80%90-System-Threads-and-CPP


## 1. Standard C++ Threads vs System Threads

* `std::thread` in C++ is built on top of the system’s native thread implementation.
* Sometimes you need features not included in the C++ standard (because the standard must run on all platforms, even limited ones).
* Examples of system-level features not exposed directly in C++:

  * **Thread priority** – request more or less CPU time for a thread.
  * **Thread affinity** – “pin” a thread to always run on the same CPU core.

    * This avoids costly context switching.
    * Example: finance apps often dedicate one thread per stock ticker, pinned to a specific core.

---

## 2. Native Handles

* Every system thread has an internal **handle** (like an ID card).
* It’s **opaque** → you don’t know what it points to, and you don’t need to.
* You can access it in C++ with `thread.native_handle()`.

  * Before thread finishes → handle is valid.
  * After thread completes → handle becomes null.
* Implementation differs by system (e.g., looks like pointers or indexes in MinGW).

---

## 3. Thread Identifiers

* Each execution thread also has a **thread identifier (ID)**.
* Unique while the thread is alive, but IDs can be **reused** once a thread ends.
* Accessing IDs:

  * `thread.get_id()` → ID of a specific `std::thread` object.
  * `this_thread::get_id()` → ID of the *current* thread.
* Use case:

  * Store threads in containers (e.g., a map keyed by ID).
  * Compare IDs to see if two objects refer to the same execution thread.

---

## 4. Sleeping Threads

* Modern C++ (since C++11) provides a way to pause a thread.
* Function: `this_thread::sleep_for(duration)`.

  * Example: `this_thread::sleep_for(2s);` (C++14 or later, using literals).
* Key points:

  * Only makes the **current thread** sleep. You can’t put other threads to sleep.
  * Actual sleep time may be longer (the OS decides when to resume).
  * Works even in single-threaded programs (i.e., `main()` thread).
* Needs `#include <thread>` and `#include <chrono>`.

---

## 5. Example: Hello, Thread!

* A simple program that creates a thread to print `"Hello"`.
* If we add `sleep_for(2s)`, the thread waits two seconds before printing.
* Output order shows:

  * `"hello"` comes from the child thread.
  * `"goodbye"` comes from the main thread.

---

# 🔑 Key Takeaways

* C++ threads wrap **system threads**, but system APIs may expose extra controls (priority, affinity).
* **Native handles** = system’s internal reference to a thread.
* **Thread IDs** = unique identifiers (can be reused after thread ends).
* `this_thread::sleep_for()` lets the current thread pause execution.
* Always `join()` threads to avoid abrupt program termination.

---


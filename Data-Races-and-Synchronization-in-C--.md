

# 📝 Data Races and Synchronization in C++

---

## What is a Data Race?

* A **data race** occurs when:

  1. Two or more threads access the same memory location **at the same time**.
  2. At least **one of the threads modifies** that memory.
  3. The accesses are not properly **synchronized**.
* Data races lead to **undefined behavior** (crashes, corrupted data, incorrect results).

---

## Synchronization Strategies

1. **External Synchronization**

   * The *caller* of a function is responsible for locking.
   * Example: Before using a **shared `std::vector`**, the program locks a global mutex.
   * Every thread that calls a member function must remember to lock/unlock.

2. **Internal Synchronization**

   * The *class itself* takes responsibility for preventing data races.
   * A **mutex is included as a private data member**.
   * Each member function locks before accessing shared data, and unlocks afterward.
   * Safer for users of the class: no need to remember locking externally.

---

## Example: Protecting a Shared Vector

* Imagine multiple threads push elements into the same `std::vector`.
* Without synchronization:

  * One thread may **resize/reallocate** while another is reading.
  * Reader thread might access memory that no longer exists → **undefined behavior**.
* With synchronization:

  * Mutex ensures only one thread at a time can modify or read.
  * Prevents races between **push\_back()** and **display()**.

---

## Key Lesson: Readers Also Need Locks

* Not just writers — **readers must be synchronized too**.
* Example: If one thread reads while another resizes, the reader may see invalid memory.
* **Rule of thumb:** If multiple threads share data (readers *and* writers), always synchronize.

---

## Quick Summary

* **Data race** = concurrent access to shared memory (with at least one write) + no synchronization.
* **External synchronization**: caller locks before using a shared object.
* **Internal synchronization**: class has its own mutex and manages locking.
* **Both readers and writers must be synchronized** to prevent undefined behavior.

---

⚡ **Takeaway:**
When designing multithreaded code, always ask:
👉 “Could two threads access this memory at the same time?”
If yes, use a mutex (or another synchronization primitive).

---

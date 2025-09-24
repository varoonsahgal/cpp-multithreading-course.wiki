
### 📝 Real-World Example: Logging to a File

* In many C++ applications (servers, games, embedded systems), you have multiple threads doing different work:

  * One thread handles **network requests**.
  * Another thread handles **computations**.
  * Another thread might be monitoring the **system state**.
* All of them need to **write log messages** to the same log file for debugging or auditing.

---

#### 🚨 Without a Critical Section

* Thread A writes:

  ```
  [ThreadA] User login successful
  ```
* Thread B writes at the same time:

  ```
  [ThreadB] Balance updated
  ```
* Without synchronization, the log might get garbled:

  ```
  [ThreadA] User login su[ThreadB] Balance updatedccessful
  ```
* The log becomes unreadable and debugging is nearly impossible.

---

#### With a Critical Section

* The log writing function is marked as a **critical section**.
* Only one thread at a time can open the file, write its full message, and then close/release it.
* Result:

  ```
  [ThreadA] User login successful
  [ThreadB] Balance updated
  ```
* Clean, consistent logs.

---

This is a **classic C++ scenario**:

* Logging libraries (like spdlog, log4cxx, or even custom ones) internally use **mutexes** to protect file writes.

---

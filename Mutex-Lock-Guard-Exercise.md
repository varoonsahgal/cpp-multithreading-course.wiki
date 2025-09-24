First read the details here:

https://github.com/varoonsahgal/cpp-multithreading-course/wiki/Safer-Mutex-Management

Then do the exercise:

Rewrite the unscramble program

• Instead of locking and unlocking a mutex directly, use std::lock_guard
• Add a sleep statement at the end of the loop
• Do you notice anything unusual?
• Why might this be the case?
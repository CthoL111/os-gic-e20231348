# Class Activity 4 — Shared File API

- **Student Name:** Yan Chanthol
- **Student ID:** e20231348
- **Partner Name:** PARTNER_NAME
- **Partner Student ID:** PARTNER_ID
- **Server Machine Owner:** Yan Chanthol
- **Server IP Address:** 192.168.71.175

---

## Task 1: C++ Before Mutex

![C++ before mutex](screenshots/cpp_before_mutex.png)

- Expected score after 20 total client requests: 20
- Actual score: 2
- What happened: The server makes one thread per client, and the threads share the file with no lock. Many threads read the same old score before any wrote the new one, so they all wrote the same value. 18 updates were lost.

---

## Task 2: C++ After Mutex

![C++ after mutex](screenshots/cpp_after_mutex.png)

- Expected score after 20 total client requests: 20
- Actual score: 20
- What changed after adding mutex: std::lock_guard makes the read, sleep, increment and write run as one step, one thread at a time, so no update is lost.

---

## Task 3: Java Before Synchronized

![Java before synchronized](screenshots/java_before_synchronized.png)

- Expected score after 20 total client requests: 20
- Actual score: JAVA_BEFORE
- What happened: The same race as in C++. Several threads read the same score and overwrote each other's result.

---

## Task 4: Java After Synchronized

![Java after synchronized](screenshots/java_after_synchronized.png)

- Expected score after 20 total client requests: 20
- Actual score: 20
- What changed after adding synchronized: Only one thread at a time can run updateScore, so the read, increment and write cannot overlap.

---

## Questions

1. Clients should send requests to the server so that only one program touches the file. The server controls the rules and can synchronize all updates in one place. If every client wrote the file directly, many unrelated programs could overwrite each other.
2. The server creates one thread per client, so several threads can run the update at the same time. Each reads the file, waits 200 ms, then writes score+1. Without a lock they read the same old value, and the last write overwrites the others.
3. std::lock_guard<std::mutex> protects the critical section in update_score: reading the file, incrementing and writing it back. It locks when created and unlocks automatically when the function ends.
4. synchronized on the static method updateScore protects the same critical section. Only one thread at a time can hold the class lock and run the read-modify-write.
5. Each request adds 1. Student A sends 10 and Student B sends 10, so there are 20 requests, and 0 + 20 = 20 if no update is lost.
6. Two separate servers would each have their own lock, and neither lock stops the other server. Both could read the same old value and overwrite each other, causing lost updates or corrupted data. A lock only protects threads inside one process, so a single server or a file lock is needed.

---

## Reflection

Both languages fix the race with the same idea: make the read-modify-write one critical section that only one thread can enter. C++ uses an explicit std::mutex with lock_guard, which unlocks automatically when it leaves scope. Java uses the synchronized keyword on the method, so the lock is built into the language. This activity showed that a run can look fine by luck without protection, and that the lock must cover the whole read-modify-write, not just the write.

# Class Activity 3 — Socket Communication & Multithreading

- **Student Name:** Yan Chanthol
- **Student ID:** e20231348
- **Date:** 12/16/2026

---

## Task 1: TCP Socket Communication (C)

### Compilation & Execution

![Socket exchange](screenshots/task1_socket_exchange.png)

Output files: `task1_socket/result_socket.txt`, `task1_socket/command_used_socket.txt`.

### Answers

1. **Role of `bind()` / Why client doesn't call it:**
   > bind() attaches the server socket to an address (IP and port), so clients know where to connect. The client does not need a fixed port: connect() lets the OS choose a free temporary port for it.

2. **What `accept()` returns:**
   > A new file descriptor for that one connected client. The original server socket only listens and keeps accepting new connections, while the new descriptor is used to read and write with that client.

3. **Starting client before server:**
   > The client fails with `connect: Connection refused`, because no process is listening on port 8080 yet.

4. **What `htons()` does:**
   > It converts a 16-bit port number from host byte order to network byte order (big-endian). It is needed because different machines store numbers in different orders (little-endian or big-endian), and the network needs one standard order.

5. **Socket call sequence diagram:**
    SERVER                                CLIENT
    ------                                ------
    socket()                              socket()
       |                                     |
    bind()                                   |
       |                                     |
    listen()                                 |
       |                                     |
    accept()  <---- TCP handshake ----   connect()
       |                                     |
    read()    <-------- data ----------   send()
       |                                     |
    send()    --------- data -------->   read()
       |                                     |
    close()                               close()


---

## Task 2: POSIX Threads (C)

### Output — Without Mutex (Race Condition)

![Threads output](screenshots/task2_threads_output.png)

### Output — With Mutex (Correct)

The same screenshot shows `threads_mutex` printing `Actual counter value: 400000` and `Counter is correct!`.

Output files: `task2_threads/result_threads.txt`, `task2_threads/result_threads_mutex.txt`, `task2_threads/command_used_threads.txt`.

### Answers

1. **What is a race condition?**
   > A race condition is a bug where the result depends on the timing of threads that use shared data at the same time. shared_counter++ is really 3 steps: read, add, write. Two threads can read the same value, so one increment is lost. This is why the counter was below 400000 in threads.c.

2. **What does `pthread_mutex_lock()` do?**
   > It lets only one thread at a time enter the critical section (the shared_counter++ line). The other threads wait until pthread_mutex_unlock(). So no increment is lost, and the counter was 400000 every time.

3. **Removing `pthread_join()`:**
   > I removed pthread_join() and ran the program. Main did not wait for the threads. It printed "All threads completed" at once, and the threads never printed "done". The counter was 15911 instead of 400000. When main ends, the whole process ends, so the threads are stopped before they finish. pthread_join() makes main wait for each thread.

4. **Thread vs Process:**
   > A process has its own address space. Threads in the same process share code, global data, heap and open files. Each thread has its own stack, registers and program counter.

---

## Task 3: Java Multithreading

### ThreadDemo Output

![Java threading](screenshots/task3_java_output.png)

### RunnableDemo Output

Alpha-style output: Download, Process and Upload each ran 3 steps, interleaved. See `task3_java/result_runnable_demo.txt` and the screenshot above.

### PoolDemo Output

Only `pool-1-thread-1` and `pool-1-thread-2` ran the 6 tasks, 2 at a time. See `task3_java/result_pool_demo.txt` and the screenshot above.

Output files: `result_thread_demo.txt`, `result_runnable_demo.txt`, `result_pool_demo.txt`, `command_used_java.txt`.

### Answers

1. **Thread vs Runnable:**
   > Extending Thread ties the task to the Thread class, and Java allows only one parent class. Implementing Runnable keeps the task separate from the thread, lets the class extend another class, and works with thread pools. I prefer Runnable in most cases. Extending Thread is fine for a very small, simple program.

2. **Pool size limiting concurrency:**
   > newFixedThreadPool(2) has only 2 worker threads. The other 4 tasks wait in a queue until a thread is free. In my output, tasks 3 and 4 started only after tasks 1 and 2 finished.

3. **thread.join() in Java:**
   > join() makes the calling thread wait until that thread finishes. If I remove it from ThreadDemo, main can print "all threads finished" before Alpha, Beta and Gamma end.

4. **ExecutorService advantages:**
   > It reuses a fixed number of threads, so it does not create a new thread for every task. This saves memory and time, limits the load, queues extra work, and makes shutdown and results easier to manage.

---

## Task 4: Observing Threads

### Linux — `ps -eLf` Output

See `task2_threads/result_observe_linux.txt`. The program `threads_observe` showed 5 rows (the main thread and 4 workers) with the same PID (784586) and different LWP values.

### Linux — htop Thread View

![htop threads](screenshots/task4_htop_threads.png)

In htop, the CPU column is the PROCESSOR column (the core a thread last ran on).

### Linux — htop Kernel Threads (tree view, `kthreadd`)

![htop kernel threads](screenshots/task4_htop_kernel_threads.png)

### Linux — Kernel Threads (commands)

![kernel threads](screenshots/task4_kernel_threads.png)

### Windows — Task Manager

![Task Manager threads](screenshots/task4_taskmanager_threads.png)

### Answers

1. **LWP column meaning:**
   > LWP (Light Weight Process) is the kernel's ID for each thread. Every thread has its own LWP, but all threads of one process share the same PID.

2. **/proc/PID/task/ count:**
   > I found 5 entries in /proc/784586/task/. This matches the 4 worker threads plus the main thread.

3. **Extra Java threads:**
   > In Task Manager, java.exe showed JAVA_THREADS threads. The JVM creates its own threads, such as the garbage collector, the JIT compiler threads, the signal dispatcher and the reference handler, so there are more than the 3 I created.

4. **Linux vs Windows thread viewing:**
   > Linux (ps -L, /proc, htop) shows every thread with its ID, core and state, so it gives more detail. Task Manager mostly shows only the number of threads for each process.

5. **kthreadd and three kernel threads:**
   > kthreadd is the kernel thread that creates other kernel threads. Its PID is 2. Three kernel threads I found: KT1, KT2 and KT3. I can tell they are kernel threads because their parent PID is 2 (they are children of kthreadd) and ps -ef writes their names in square brackets.

6. **TID equal to PID, NLWP and cores:**
   > The main thread has the thread ID equal to the PID (784586). NLWP is 5. My threads ran on cores 6, 0, 7, 4 and 3.

7. **`H` and `K` in htop:**
   > H shows or hides user threads, one row for each thread. K shows or hides kernel threads. Without H I see only one row for each process. Without K I do not see the kernel's own threads.

---

## Reflection

Sockets showed me that two separate processes can exchange data through the OS with a fixed order of calls. Threads showed me that sharing memory is fast but needs a lock: without the mutex the counter was wrong, and with it the counter was always correct. Seeing the same threads in ps, /proc and htop showed me that each thread is a real kernel task. This helps me decide where to use locks and how many threads to create.

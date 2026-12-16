# Lab 5: Threads, Kernel Workers & Process Signals

Student ID: e20231348
Account: gic-yan-chanthol
Personal values: id_a = 3, id_b = 7, steps_a = 4, steps_b = 3

## 1. Guided: one worker

- The worker writes the result: `*result = 6 * 7;`
- Main waits for the worker: `rc = pthread_join(thread, NULL);`
- Main reads the result: `printf("result=%d\n", result);`

Creating a thread alone does not tell main when the result is ready; only `pthread_join` does. A join does not stop two workers from racing on one shared counter, because it only waits for completion. Mutual exclusion needs a lock.

## 2. Core 1: two workers

I replaced the two TODO lines with a `pthread_join` for each worker, each return code checked with `rc = pthread_join(...)`, followed by the report line using `a.result` and `b.result`.

Output:

    worker 3 finished
    worker 7 finished
    A result=12 B result=21

A = 3 x 4 = 12 and B = 7 x 3 = 21.

- The report line comes after both joins. Before the joins the workers may not have finished, so `a.result` and `b.result` could be incomplete.
- The order of the two `finished` lines does not matter, because either worker may finish first. What matters is that both lines come before the report line: the joins guarantee both workers are done before main prints.
- `trace.csv` shows two workers that read and then write one shared value. A join after the work would not stop the overlap. Both can read the same old value, so one update is lost (a race condition).

## 3. Core 2: test and change

`evidence/normal.txt` holds the normal run with `exit=0`.

For the changed case I copied the program to `threads/changed.c` and changed only the `struct job a = ...` line in `main` to A = 0 steps and B = 1 step. Prediction: A = 0 and B = 7. Observation, saved in `evidence/changed.txt`:

    A result=0 B result=7
    exit=0

A worker with zero steps still needs a join.

- Reading `a.result` is safe after the join, because the join guarantees the worker has finished and its writes are visible to main.
- The 20 ms delay is not a lock. It only makes problems easier to see and guarantees no order.
- If both workers updated one shared field, the joins would not be enough. A mutex or an atomic update would be needed, because completion and mutual exclusion are two different problems.

## 4. Plus and Challenge

My answers are in `evidence/plus.txt`. Summary:

- Without the join of worker B, main may read B's result before the worker has finished, so it can print less than 21. It prints 21 only when the worker happens to finish first.
- In `trace.csv`, both workers read 0, add 1 and write back, so the final value is 1, not 2. The problem is the second read happening before the first write: one update is lost.
- A program that prints the right numbers several times does not prove it has no race. A run can pass by luck.

## 5. Prediction vs observation

My prediction was saved with `oslab predict lab5` before the experiment. Observation: A = 12 and B = 21, and the report line must come after both joins. Correction / what I learned: [write whether your prediction was right or wrong and what you corrected]

## 6. Live checkpoint
Main must join every worker before reading its result, because join guarantees
that the worker has finished. Correct output without a join is only timing luck.

## 7. Files submitted

    lab5/
    ├── README.md
    ├── two_workers.c
    └── evidence/
        ├── normal.txt
        ├── changed.txt
        └── plus.txt

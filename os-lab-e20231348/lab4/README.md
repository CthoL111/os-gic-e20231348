# Lab 4: Linux I/O Redirection and Pipelines

Student ID: e20231348
Account: gic-yan-chanthol
Personal values: status = `shipped`, other = `done`

## 1. Core 1: select, extract and count

Commands used (also in `evidence/commands.txt`):

    grep '^shipped,' data/events.csv | tee evidence/selected.txt
    grep '^shipped,' data/events.csv | cut -d, -f2 | tee evidence/fields.txt
    grep '^shipped,' data/events.csv | wc -l > evidence/normal.txt

What changed between stages:
- Stage 1, `grep '^shipped,'`, reads the whole file and keeps only lines whose first field is exactly `shipped`. Result: `shipped,7`, `shipped,5`, `shipped,9`. The look-alike `shipped-late,62` is dropped because `^shipped,` includes the comma.
- Stage 2, `cut -d, -f2`, receives those 3 rows on stdin and outputs only field 2: `7`, `5`, `9`.
- Stage 3, `wc -l`, receives the 3 selected rows and outputs the number of lines: `3`.

`wc -l` counts records, it does not add quantities. The answer is 3, not 7+5+9 = 21.

## 2. Core 2: changed inputs and missing file

Commands used:

    printf 'status,count\ndone,2\n' > data/no-match.csv
    cp -- data/events.csv data/changed.csv
    printf 'shipped,7\nshipped-late,99\n' >> data/changed.csv
    grep '^shipped,' data/no-match.csv | wc -l > evidence/edge.txt
    grep '^shipped,' data/changed.csv | wc -l >> evidence/edge.txt
    cat data/missing.csv > evidence/stdout.txt 2> evidence/stderr.txt
    echo $? > evidence/status.txt

Results:
- `evidence/edge.txt` holds `0` then `4`.
- `evidence/stdout.txt` is empty.
- `evidence/stderr.txt` holds `cat: data/missing.csv: No such file or directory`.
- `evidence/status.txt` holds `1` (nonzero).

Which test catches what:
- Prefix matching: the `changed.csv` test. It contains `shipped-late,99`. If the pattern were `^shipped` without the comma, the look-alike rows would be counted and the result would be 6 instead of 4. The exact pattern `^shipped,` gives 4.
- Counting quantities instead of records: the same test. The added row has quantity 7, but it adds only one record, so the count goes from 3 to 4. If quantities were summed, the result would be 28 instead of 4.
- Discarding earlier results with `>`: `edge.txt`. The first command uses `>` to create the file and the second uses `>>` to append. If the second used `>`, the file would hold only `4` and the `0` would be lost. The file holds both `0` and `4`, so the earlier result was preserved.

## 3. Streams, tee and the Challenge

Command:

    cat data/events.csv data/missing.csv 2>&1 | tee evidence/challenge.txt

- `2>&1` sends stderr (stream 2) to the same place as stdout (stream 1). It must come before the pipe, so the error message enters the pipe and `tee` can both display and save it.
- `cat ... | tee ...` alone does not save the diagnostic because a pipe carries only stdout. The error goes to stderr, so it appears on the screen but never reaches `tee` or the file.
- I proved the missing-file message used stderr with `2> evidence/stderr.txt`: the message went into the file and `evidence/stdout.txt` stayed empty.

## 4. Demonstration: a pipeline can print 0 with an input failure

    cat data/missing.csv | wc -l
    echo $?

The error message appears, `wc -l` prints `0`, and `echo $?` prints `0`. A pipeline reports the exit status of its last command. `wc` succeeded, so the status is 0 even though `cat` failed to read the input. A successful last stage does not prove the input was read successfully.

## 5. Plus: a no-match status

    grep '^shipped,' data/no-match.csv
    echo $?

Observation: no row is printed and the status is `1`. For `grep`, status 1 means "no matching line", which is a normal result. It is different from the missing-file case, where `cat` printed a diagnostic on stderr and returned status 1 for an error. "No matching record" does not mean "file missing". The file existed and was read correctly; it simply had no `shipped` row.

## 6. Prediction vs observation

My prediction (made before running the commands):
- First selected quantity: [write your prediction here]
- Matching-record count: [write your prediction here]
- Error stream: [write your prediction here]

Observation:
- First selected quantity: 7
- Matching-record count: 3
- Error stream: nothing for the normal input; `cat: data/missing.csv: No such file or directory` for the missing file.

Correction / what I learned: [write whether your prediction was right or wrong and what you corrected]

## 7. Live checkpoint

- Answers submitted through `oslab checkpoint lab4`.
- Fresh selection saved in `evidence/checkpoint-selected.txt`, using a pipeline with my status `shipped` and an exact first-field match.
- Count saved in `checkpoint.txt` using `wc -l`.
- Explanation: [write one or two sentences about your checkpoint pipeline and why the count is the number of rows, not a sum]

## 8. Files submitted

    lab4/
    ├── README.md
    ├── checkpoint.txt
    └── evidence/
        ├── commands.txt
        ├── selected.txt
        ├── fields.txt
        ├── normal.txt
        ├── edge.txt
        ├── stdout.txt
        ├── stderr.txt
        ├── status.txt
        └── checkpoint-selected.txt

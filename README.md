# CPU Scheduling Simulator

A C++ program that simulates how an operating system shares one CPU between processes. Give it a list of processes, and it draws a timeline or prints statistics for eight scheduling policies.

A course project by [Zeyad Zakaria](https://github.com/ZeyadZakaria01) and [Eyad Salama](https://github.com/iZarrios).

## Example

Five processes, first come first served. `*` means running and `.` means waiting:

```text
FCFS  0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 
------------------------------------------------
A     |*|*|*| | | | | | | | | | | | | | | | | | 
B     | | |.|*|*|*|*|*|*| | | | | | | | | | | | 
C     | | | | |.|.|.|.|.|*|*|*|*| | | | | | | | 
D     | | | | | | |.|.|.|.|.|.|.|*|*|*|*|*| | | 
E     | | | | | | | | |.|.|.|.|.|.|.|.|.|.|*|*| 
------------------------------------------------
```

## Policies

| Number | Policy |
|---|---|
| `1` | First come, first served (FCFS) |
| `2-q` | Round robin (RR) with time slice `q`, for example `2-4` |
| `3` | Shortest process next (SPN) |
| `4` | Shortest remaining time (SRT) |
| `5` | Highest response ratio next (HRRN) |
| `6` | Feedback, time slice of 1 (FB-1) |
| `7` | Feedback, time slice doubles at each level (FB-2i) |
| `8-q` | Aging with time slice `q` |

## Build and run

You need `g++`, `make` and CMake 3.16 or later.

```bash
git clone https://github.com/ZeyadZakaria01/cpu-scheduling.git
cd cpu-scheduling
cmake -S . -B build
cmake --build build
./build/scheduler < testcases/01a-input.txt
```

The program reads from standard input, so the `<` is required.

## Input format

```text
trace
1
20
5
A,0,3
B,2,6
C,4,4
D,6,5
E,8,2
```

| Line | Meaning |
|---|---|
| 1 | `trace` for a timeline, or `stats` for finish, turnaround and normalized turnaround times |
| 2 | One or more policies, separated by commas, such as `1,2-4,5` |
| 3 | End time. Except for aging, set it to the total of all service times |
| 4 | Number of processes |
| 5 onwards | Name (one letter), arrival time, service time |

For aging, the third value of a process is its starting priority instead of its service time.

## Tests

This compares the output with all 36 expected results, and prints a line only for a failure:

```bash
for f in testcases/*-input.txt lab4-new-testcases/*-input.txt; do
  ./build/scheduler < "$f" | diff -q - "${f/input/output}" > /dev/null || echo "FAIL $f"
done
```

All 36 pass.

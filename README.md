# Scheduling Analysis

A study of the 4.4BSD scheduler, plus a system-call profiler used to plot the CPU and I/O bursts of three kinds of program.

## 🎓 About

CS3104 (Operating Systems) practical P2, "An analysis of schedulers", University of St Andrews, autumn 2021. Individual work. The brief is in [`guidelines/P2-Scheduling Analysis.pdf`](./guidelines/P2-Scheduling%20Analysis.pdf).

## 📚 BSD scheduler summary

The report covers the traditional 4.4BSD scheduler (NetBSD source used as the example):

* **Multilevel feedback queues**: processes move between queues as their behaviour changes, favouring interactive, short-running work over CPU-bound work. Queues are round-robin with a 100 ms quantum.
* **Priority**: `p_usrpri = PUSER + (p_estcpu / 4) + 2 * p_nice`, recalculated every four clock ticks while running. `p_estcpu` decays once per second.
* **Run queues**: 32 queues, each covering four of the 128 priorities, with a `whichqs` bitmap marking the non-empty ones. `cpuswitch()` picks the first process of the highest non-empty queue.
* **Pre-emption**: a user process pre-empts when a higher priority one becomes runnable; kernel-mode pre-emption is not supported. The design targets uniprocessors.

## 🔬 Profiling

[`code/profile.c`](./code/profile.c) runs a program under `ptrace` and prints the start and end time of every system call, which gives a CSV of I/O bursts (gaps between them are CPU bursts). Three test programs show different behaviours:

| Profile | Program | Idea |
| --- | --- | --- |
| CPU-bound | `code/cpudriven/GenPrime.c` (also `Ackermann.c`) | Unoptimised prime generation: no system calls, one long CPU burst |
| I/O-bound | `code/iodriven/CountChar.c` | Counts characters in many text files, made with `gentxt.py` |
| Mixed | `code/cpu&iodriven/WritePrime.c` | Generates primes and writes them to a file |

Each folder has its `bursts.csv`. [`code/graph.py`](./code/graph.py) (matplotlib) turns them into burst charts and a schedule chart. The report chose primes over Ackermann because its run time is easier to control.

## 📊 Results

![CPU bursts](./report/Part2-CPUBursts.png)

Share of time spent in system calls:

![CPU-driven](./report/CPUTimeDist.png) ![I/O-driven](./report/IOTimeDist.png) ![CPU and I/O driven](./report/CPU&IOTimeDist.png)

Simulated schedule of the three profiles. Since no burst exceeds 100 ms, the result is effectively first come, first served:

![Schedule](./report/Scheduled.png)

## 🚀 Run it

`profile.c` is Linux x86-64 only (it uses `ptrace` and `struct user_regs_struct`; it does not compile on macOS). These steps come from the source and were not run on Linux here.

```bash
cd code
gcc profile.c -o profile
gcc cpudriven/GenPrime.c -o GenPrime
./profile ./GenPrime > cpudriven/bursts.csv   # time window is set by START_TIME/END_TIME in profile.c
pip install matplotlib
python3 graph.py
```

`graph.py` reads the three `bursts.csv` files and opens plot windows. Its pie-chart code is commented out.

## 📄 Report

[`report/report.pdf`](./report/report.pdf) (sources: `report/report.org`, `report/report.tex`, `Part1.org`, `Part2.org`).

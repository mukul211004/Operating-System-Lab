# Operating Systems Lab Practicals (CEC301 / CSC301)

**Name:** Mukul Singh Rauthan  
**Roll No.:** 2472164  
**Course:** B.Tech — Third Year (Operating Systems)  
**Language:** C  

## Overview

This repository contains the complete Operating Systems practical file and individual C implementations covering Linux system calls, multithreading, CPU scheduling, process synchronization, deadlock avoidance, memory management, page replacement, disk scheduling, and file allocation.

## List of Programs

| S.No. | Program Title | C Source | Practical PDF |
| :---: | :--- | :--- | :--- |
| 0 | Cover Page & Index | — | [00\_Cover\_and\_List\_of\_Programs.pdf](https://www.google.com/search?q=./00_Cover_and_List_of_Programs.pdf) |
| 1 | Introduction to Linux System Calls (`fork()`, `exec()`, `wait()`) | [Program\_01\_fork\_exec.c](https://www.google.com/search?q=./Program_01_fork_exec.c) | [Program\_01\_Linux\_System\_Calls.pdf](https://www.google.com/search?q=./Program_01_Linux_System_Calls.pdf) |
| 2 | Thread Creation & Management using POSIX Threads (`pthreads`) | [Program\_02\_thread\_sum.c](https://www.google.com/search?q=./Program_02_thread_sum.c) | [Program\_02\_POSIX\_Threads.pdf](https://www.google.com/search?q=./Program_02_POSIX_Threads.pdf) |
| 3 | CPU Scheduling Algorithms — FCFS, SJF, Priority & Round Robin | [Program\_03\_scheduling.c](https://www.google.com/search?q=./Program_03_scheduling.c) | [Program\_03\_CPU\_Scheduling.pdf](https://www.google.com/search?q=./Program_03_CPU_Scheduling.pdf) |
| 4 | Process Synchronization — Producer-Consumer Problem | [Program\_04\_producer\_consumer.c](https://www.google.com/search?q=./Program_04_producer_consumer.c) | [Program\_04\_Producer\_Consumer.pdf](https://www.google.com/search?q=./Program_04_Producer_Consumer.pdf) |
| 5 | Process Synchronization — Readers-Writers Problem | [Program\_05\_readers\_writers.c](https://www.google.com/search?q=./Program_05_readers_writers.c) | [Program\_05\_Readers\_Writers.pdf](https://www.google.com/search?q=./Program_05_Readers_Writers.pdf) |
| 6 | Dining Philosophers Problem using Semaphores | [Program\_06\_dining\_philosophers.c](https://www.google.com/search?q=./Program_06_dining_philosophers.c) | [Program\_06\_Dining\_Philosophers.pdf](https://www.google.com/search?q=./Program_06_Dining_Philosophers.pdf) |
| 7 | Deadlock Avoidance using Banker's Algorithm | [Program\_07\_bankers.c](https://www.google.com/search?q=./Program_07_bankers.c) | [Program\_07\_Bankers\_Algorithm.pdf](https://www.google.com/search?q=./Program_07_Bankers_Algorithm.pdf) |
| 8 | Contiguous Memory Allocation — First Fit, Best Fit & Worst Fit | [Program\_08\_memory\_allocation.c](https://www.google.com/search?q=./Program_08_memory_allocation.c) | [Program\_08\_Contiguous\_Memory\_Allocation.pdf](https://www.google.com/search?q=./Program_08_Contiguous_Memory_Allocation.pdf) |
| 9 | Page Replacement Algorithms — FIFO, LRU & Optimal | [Program\_09\_page\_replacement.c](https://www.google.com/search?q=./Program_09_page_replacement.c) | [Program\_09\_Page\_Replacement.pdf](https://www.google.com/search?q=./Program_09_Page_Replacement.pdf) |
| 10 | Disk Scheduling Algorithms — FCFS, SSTF, SCAN & C-SCAN | [Program\_10\_disk\_scheduling.c](https://www.google.com/search?q=./Program_10_disk_scheduling.c) | [Program\_10\_Disk\_Scheduling.pdf](https://www.google.com/search?q=./Program_10_Disk_Scheduling.pdf) |
| 11 | File Allocation Methods — Contiguous, Linked & Indexed | [Program\_11\_file\_allocation.c](https://www.google.com/search?q=./Program_11_file_allocation.c) | [Program\_11\_File\_Allocation.pdf](https://www.google.com/search?q=./Program_11_File_Allocation.pdf) |

## How to Compile & Run

```bash
# Standard programs
gcc Program_01_fork_exec.c -o fork_exec && ./fork_exec

# Programs using POSIX threads or semaphores (Programs 2, 4, 5, 6)
gcc Program_02_thread_sum.c -o thread_sum -lpthread && ./thread_sum
```

<img width="1911" height="1084" alt="image" src="https://github.com/user-attachments/assets/e5fd4dae-ea4e-47ec-ba70-8fad7248a2a3" />


# Atom x5-Z8350 LatencyMon Standalone Verification Log

* **Test Condition:** Pure Battery Power (AC Adapter Unplugged), Windows 10 Pro 1909 (Build 18363 x64)
* **Duration:** `00:01:02` (All Processors)
* **Verification Status:** Passed (Suitable for real-time audio and low-latency tasks without dropouts)

## Key Metrics Summary

| Metric | Measured Value | Driver / Note |
| :--- | :--- | :--- |
| **Highest Interrupt to Process Latency** | `570.0 µs` | Pure battery C-state wake-up peak |
| **Average Interrupt to Process Latency** | `18.100371 µs` | — |
| **Highest Interrupt to DPC Latency** | `561.40 µs` | — |
| **Average Interrupt to DPC Latency** | `4.847433 µs` | — |
| **Highest ISR Execution Time** | `54.7250 µs` | `hal.dll` (Microsoft Corporation) |
| **Highest DPC Execution Time** | `581.53750 µs` | `hal.dll` (Microsoft Corporation) |
| **Total Hard Pagefaults** | `0` | 1969 MB RAM (Zero disk swap) |

---

## Raw LatencyMon Log

```text
_________________________________________________________________________________________
CONCLUSION
_________________________________________________________________________________________
Your system appears to be suitable for handling real-time audio and other tasks without dropouts.
LatencyMon has been analyzing your system for  00:01:02  (hh:mm:ss) on all processors.


_________________________________________________________________________________________
SYSTEM INFORMATION
_________________________________________________________________________________________
Computer name:                                        [REDACTED]
OS version:                                           Windows 10, 10.0, version 1909, build: 18363 (x64)
Hardware:                                             [REDACTED]
BIOS:                                                 [REDACTED]
CPU:                                                  GenuineIntel Intel(R) Atom(TM) x5-Z8350 CPU @ 1.44GHz
Logical processors:                                   4
Processor cores:                                      4
Physical processors:                                  1
Processor groups:                                     1
RAM:                                                  1969 MB total


_________________________________________________________________________________________
CPU SPEED
_________________________________________________________________________________________
Reported CPU speed (WMI):                             1441 MHz
Reported CPU speed (registry):                        1440 MHz

Note: reported execution times may be calculated based on a fixed reported CPU speed.
Disable variable speed settings like Intel Speed Step and AMD Cool N Quiet in the BIOS setup for more accurate results.


_________________________________________________________________________________________
MEASURED INTERRUPT TO USER PROCESS LATENCIES
_________________________________________________________________________________________
The interrupt to process latency reflects the measured interval that a usermode process needed to respond to a hardware request from the moment the interrupt service routine started execution. This includes the scheduling and execution of a DPC routine, the signaling of an event and the waking up of a usermode thread from an idle wait state in response to that event.

Highest measured interrupt to process latency (µs):   570.0
Average measured interrupt to process latency (µs):   18.100371

Highest measured interrupt to DPC latency (µs):       561.40
Average measured interrupt to DPC latency (µs):       4.847433


_________________________________________________________________________________________
REPORTED ISRs
_________________________________________________________________________________________
Interrupt service routines are routines installed by the OS and device drivers that execute in response to a hardware interrupt signal.

Highest ISR routine execution time (µs):              54.7250
Driver with highest ISR routine execution time:       hal.dll - Hardware Abstraction Layer DLL, Microsoft Corporation

Highest reported total ISR routine time (%):          0.017159
Driver with highest ISR total time:                   sdbus.sys - SecureDigital Bus Driver, Microsoft Corporation

Total time spent in ISRs (%)                          0.019090

ISR count (execution time <250 µs):                   7446
ISR count (execution time 250-500 µs):                0
ISR count (execution time 500-1000 µs):               0
ISR count (execution time 1000-2000 µs):              0
ISR count (execution time 2000-4000 µs):              0
ISR count (execution time >=4000 µs):                 0


_________________________________________________________________________________________
REPORTED DPCs
_________________________________________________________________________________________
DPC routines are part of the interrupt servicing dispatch mechanism and disable the possibility for a process to utilize the CPU while it is interrupted until the DPC has finished execution.

Highest DPC routine execution time (µs):              581.53750
Driver with highest DPC routine execution time:       hal.dll - Hardware Abstraction Layer DLL, Microsoft Corporation

Highest reported total DPC routine time (%):          0.073491
Driver with highest DPC total execution time:         sdbus.sys - SecureDigital Bus Driver, Microsoft Corporation

Total time spent in DPCs (%)                          0.184625

DPC count (execution time <250 µs):                   39916
DPC count (execution time 250-500 µs):                0
DPC count (execution time 500-10000 µs):              3
DPC count (execution time 1000-2000 µs):              0
DPC count (execution time 2000-4000 µs):              0
DPC count (execution time >=4000 µs):                 0


_________________________________________________________________________________________
REPORTED HARD PAGEFAULTS
_________________________________________________________________________________________
Hard pagefaults are events that get triggered by making use of virtual memory that is not resident in RAM but backed by a memory mapped file on disk. The process of resolving the hard pagefault requires reading in the memory from disk while the process is interrupted and blocked from execution.

Process with highest pagefault count:                 none

Total number of hard pagefaults                       0
Hard pagefault count of hardest hit process:          0
Number of processes hit:                              0


_________________________________________________________________________________________
PER CPU DATA
_________________________________________________________________________________________
CPU 0 Interrupt cycle time (s):                       1.742773
CPU 0 ISR highest execution time (µs):                54.7250
CPU 0 ISR total execution time (s):                   0.047390
CPU 0 ISR count:                                      7446
CPU 0 DPC highest execution time (µs):                581.53750
CPU 0 DPC total execution time (s):                   0.433937
CPU 0 DPC count:                                      38885
_________________________________________________________________________________________
CPU 1 Interrupt cycle time (s):                       0.284656
CPU 1 ISR highest execution time (µs):                0.0
CPU 1 ISR total execution time (s):                   0.0
CPU 1 ISR count:                                      0
CPU 1 DPC highest execution time (µs):                518.66250
CPU 1 DPC total execution time (s):                   0.019793
CPU 1 DPC count:                                      824
_________________________________________________________________________________________
CPU 2 Interrupt cycle time (s):                       0.189896
CPU 2 ISR highest execution time (µs):                0.0
CPU 2 ISR total execution time (s):                   0.0
CPU 2 ISR count:                                      0
CPU 2 DPC highest execution time (µs):                111.26250
CPU 2 DPC total execution time (s):                   0.003802
CPU 2 DPC count:                                      172
_________________________________________________________________________________________
CPU 3 Interrupt cycle time (s):                       0.137192
CPU 3 ISR highest execution time (µs):                0.0
CPU 3 ISR total execution time (s):                   0.0
CPU 3 ISR count:                                      0
CPU 3 DPC highest execution time (µs):                93.6750
CPU 3 DPC total execution time (s):                   0.000803
CPU 3 DPC count:                                      38
_________________________________________________________________________________________
```

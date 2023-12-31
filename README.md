# Operating Systems — Process Scheduling

Java implementation of multiple CPU scheduling algorithms.

**Algorithms implemented:**
| Algorithm | Class |
|-----------|-------|
| Shortest Job First (SJF) | `SJFScheduling.java` |
| Shortest Remaining Time First (SRTF) | `SRTFScheduling.java` |
| Adaptive Gain Scheduling (AG) | `AGScheduling.java` |
| Priority Scheduling | `PriorityScheduling.java` |

All algorithms share a common `SchedulingStrategy` interface and are managed by `SchedulingManager`.

## Run
```bash
javac src/*.java && java Main
```

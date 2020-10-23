**FIFO**
---
The first scheduling methodology we are going to implement is First In First Out.





**SJF**
---
The second scheduling methodology we are going to implement is Shortest Job First. This scheduling works by assigning higher priority to processes with lower total service time. This means that the process in the ready queue with the lowest total service time is the one with the highest priority and is the process that will be put onto the CPU to execute. This scheduling algorithm is non-preemptive, meaning that the process that is executing on the CPU will continue running until it is completed or enters a waiting state. The process won't be interrupted and removed from the CPU for any other process, even if a process with a lower total service time enters the ready queue. Additionally, if two processes in the ready queue have the same service time their priorities will be assigned either randomly or will be assigned chronologically by a certain metric such as process ID.

**Justification**
We chose to implement SJF because 

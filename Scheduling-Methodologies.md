**FIFO**
---
The first scheduling methodology that we have chosen to implement is FIFO which stands for First-in, First-out. This scheduling methodology gives the higher priority to the process that shows up in the system first, if all of the processes show up at the same time then the first one can be picked at random. The process with the highest priority is then placed on the ready queue for the CPU to execute. Like SJF FIFO is also non-preemptive which means that once the process is placed on the ready queue it runs until it is completed or put into waiting.

**Justification**

We chose to implement FIFO as we wanted to see what a baseline would be for comparing our different scheduling methodologies. FIFO is definitely one of the more simplistic methodologies and we think that it would be interesting to see just how much things like the total turnaround time will change and in what situations each methodology might have the advantage over the other

**SJF**
---
The second scheduling methodology we are going to implement is Shortest Job First. This scheduling works by assigning higher priority to processes with lower total service time. This means that the process in the ready queue with the lowest total service time is the one with the highest priority and is the process that will be put onto the CPU to execute. This scheduling algorithm is non-preemptive, meaning that the process that is executing on the CPU will continue running until it is completed or enters a waiting state. The process won't be interrupted and removed from the CPU for any other process, even if a process with a lower total service time enters the ready queue. Additionally, if two processes in the ready queue have the same service time their priorities will be assigned either randomly or will be assigned chronologically by a certain metric such as process ID.

**Justification**

We chose to implement SJF because we want to compare it to FIFO to see how much time time difference when scheduling the process in the order they arrive versus choosing the process that has the shortest service time. We anticipate for SJF to have a much quicker total turnaround time but it will be interesting to see the exact amount of time that is saved. 
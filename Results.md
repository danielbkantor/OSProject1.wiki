![FIFOScenario1](https://user-images.githubusercontent.com/9440176/97818252-8304a780-1c6f-11eb-95ac-b843d98e6635.png)

This our graph showing the service times versus execution order for FIFO Scenario 1, 3 & 4. As you can see in this graph, the processes are ordered from smallest process ID(first generated) until largest process ID(last generated), functioning exactly how FIFO should work. The service time's are all random, with no order among each process as FIFO has no sorting for process times. 

![FIFOScenario1Mem](https://user-images.githubusercontent.com/9440176/97819261-6a978b80-1c75-11eb-87ea-0b8515e18b5a.png)

This graph shows the memory requirements that each process had for FIFO Scenario 1, 3 & 4 in the order they were executed. These memory requirements were also randomly generated and were not sorted and that is why there is no order of memory requirements shown on the graph. 

![SJFScen1](https://user-images.githubusercontent.com/9440176/97820727-7dae5980-1c7d-11eb-9e71-a1e61d277931.png)

This is the graph that shows service time vs execution order for SJF Scenario 1, 3 & 4. It functions exactly like expected. Ordering of the process execution is not done by ID number, it is done by the order from smallest to largest service time. This is why the line of the graph appears somewhat linear, not a random mess like the same graph done for FIFO Scenario 1

![Picture4](https://user-images.githubusercontent.com/9440176/97823377-cc142600-1c86-11eb-9b0b-09c335f2e51c.png)

This graph shows the memory requirements that each process had for SJF Scenarios 1, 3 & 4 in the order they were executed. These memory requirements were also randomly generated and were not sorted and that is why there is no order of memory requirements shown on the graph. 

**Other Process Facts**

We used the same seed value for each scenario resulting in:

Average Service Time: 478,459,713,482

Average Memory Requirements: 3.9GB


Scenario 1 
---
**FIFO**

Total Turnaround Time: 4,962,491,643,393 cycles

Average Turnaround Time: 2,429,409,088,634 cycles

Average Wait Time: 1,950,949,375,152 cycles


Seed Value: 1

**SJF**

Total Turnaround Time: 4,883,973,080,727 cycles

Average Turnaround Time: 1,854,588,129,908

Average Wait Time: 1,376,128,416,426 cycles


Seed Value: 1

**Interesting to Note:** 

As we predicted, SJF has a a lower total turnaround time. SJF ran 78,518,562,666 cycles faster when compared to FIFO. This also applies to average turnaround time and average wait time with SJF also being quicker on those metrics. 

Scenario 2
---
**Unfortunately, we were unable to get Scenario 2 to function properly to get result. It seemingly would get stuck in a loop somewhere and would crash. We could not find the source of this issue in time for the project to be submitted**

**FIFO**

Total Turnaround Time:

Average Turnaround Time:

Seed Value: 1


**SJF**

Total Turnaround Time:

Average Turnaround Time:

Seed Value: 1

Scenario 3
---
**FIFO**

Total Turnaround Time: 6,918,181,054,483 cycles

Average Turnaround Time: 2,584,159,582,126 cycles

Average Wait Time: 2,105,699,868,643 cycles


Seed Value: 1

**SJF**

Total Turnaround Time: 7,172,943,895,573 cycles

Average Turnaround Time: 2,004,468,997,732 cycles

Average Wait Time: 1,526,009,284,250 cycles

**Interesting to Note**

In this scenario FIFO actually completed in a shorter number of cycles than FIFO did. At the same time, the average turnaround time and average wait time of SJF were lower. We believe the average turnaround time and wait time are lower because SJF schedules processes with shorter service times to go first, resulting in lower average wait time and turnaround time. However, we believe the total turnaround time was higher because SJF assigns processes to the processor in order of service time. So all the long processes will be towards the end of the queue, since scenario 3 requires two of the processes to function at 2GHz, the processes assigned to these processors will require longer to complete compared to ones on a faster processor. So a process assigned to the 2GHz processor will be less efficient, making other processes wait longer, causing the total turnaround time to be higher. This is less of an issue with FIFO where the process service times are arranged in any order so the large processes won't necessarily be on the end running on a slower processor. However, you can still see the effects of the two slow processors when you compare the total turnaround times of scenario 1 versus the total turnaround times of scenario 3

Seed Value: 1

Scenario 4
---
**FIFO**

Total Turnaround Time: 4,972,388,539,287 cycles

Average Turnaround Time: 2,429,409,088,634 cycles

Average Wait Time: 1,950,949,375,152 cycles

Seed Value: 1

**SJF**

Total Turnaround Time:  4,883,973,080,727 cycles

Average Turnaround Time: 1,854,588,129,908

Average Wait Time: 1,376,128,416,426 cycles

Seed Value: 1

**Interesting to Note**

This scenario, for both algorithms work functionality exactly the same as using FIFO on scenario 1. This is because we are unable to sort the processes and have to schedule them as they arrive. Since neither of our algorithms are preemptive this results in both algorithms producing a FIFO result where you schedule processes as they were generated from process 1 until process 40.
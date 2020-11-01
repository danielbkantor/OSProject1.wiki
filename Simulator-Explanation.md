**createProcess.cpp**
---
This is the file that is responsible for setting up the menus for users to choose the scenario and scheduling algorithm they want to run. It then is responsible for asking the user to select a seed value. Once these 3 selections are done it will use a branch of if statements to select the correct scenario and scheduling algorithm to run. It will then create either a queue for the FIFO algorithm or a priority queue for the SJF algorithm. Once that is done, a for loop is used to generate 40 random processes using the chosen seed. This seed generates random service times between 1 million and 1 billion. It also generates random service times between 1 and 8. Additionally, each process is assigned a process ID between 1 and 40. These processes are pushed into either the priority queue or the regular queue using structs in order to store multiple variables in a single queue entry. Once the process generation is done createProcess.cpp will call the method in the FIFO or SJF file responsible for executing the processes. By calling this method, the contents of the queue are passed as a parameter, as well as the speed and memory capacity constraints.

**FIFO.cpp and SJF.cpp**
---
These two .cpp files are very similar in functionality, with the only major difference being that FIFO.cpp uses queues to schedule its processes on the processors while SJF.cpp uses a priority queue to schedule its processes. A priority queue is used for SJF in order to order the processes from smallest to largest service times. 

**struct.h**
---

**processor(1,2,3,4).cpp**
---


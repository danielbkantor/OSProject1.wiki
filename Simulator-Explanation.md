**createProcess.cpp**
---
This is the file that is responsible for setting up the menus for users to choose the scenario and scheduling algorithm they want to run. It then is responsible for asking the user to select a seed value. Once these 3 selections are done it will use a branch of if statements to select the correct scenario and scheduling algorithm to run. It will then create either a queue for the FIFO algorithm or a priority queue for the SJF algorithm. Once that is done, a for loop is used to generate 40 random processes using the chosen seed. These processes are pushed into either the priority queue or the regular queue. Once the process generation is done createProcess.cpp will call the method in the FIFO or SJF file responsible for executing the processes. By calling this method, the contents of the queue are passed as a parameter, as well as the speed and memory capacity constraints.

**FIFO.cpp**
---

**SJF.cpp**
---

**struct.h**
---

**processor(1,2,3,4).cpp**
---


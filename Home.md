**Group** 
---
Daniel Kantor

Derek Levine


**Page Links**
---
[Scheduling Methodologies ](https://github.com/danielbkantor/OSProject1/wiki/Scheduling-Methodologies)

[Results](https://github.com/danielbkantor/OSProject1/wiki/Results)

[Simulator Explanation](https://github.com/danielbkantor/OSProject1/wiki/Simulator-Explanation)

**Summary**
---
This project is attempting to create a simulation of a CPU scheduler. It assigns 40 different processes that are of random service times and memory requirements to one of four processors. These random processes will be created by a user specified seed value that generates the random numbers for the service time and memory requirements. The project has four different scenarios with the four processors having differing speeds and memory capacity in each scenario. The user will be able to choose which scenario they wish to run and within that they will choose to run through one of two different scheduling methodologies that we have implemented, our chosen ones are First In First Out (FIFO) and Shortest Job First (SJF). We will keep track of several data points for each scenario and they will be output at the end of scenario execution. These data point are:
* The total turnaround time for the system
* The average wait time
* The list of processes in the order they were processed, for each process we will keep track of 
     1. ID number
     1. Service time
     1. Memory requirements
     1. Wait time
     1. Turnaround time 
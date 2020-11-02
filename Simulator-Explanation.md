**createProcess.cpp**
---
This is the file that is responsible for setting up the menus for users to choose the scenario and scheduling algorithm they want to run. It then is responsible for asking the user to select a seed value. Once these 3 selections are done it will use a branch of if statements to select the correct scenario and scheduling algorithm to run. It will then create either a queue for the FIFO algorithm or a priority queue for the SJF algorithm. Once that is done, a for loop is used to generate 40 random processes using the chosen seed. This seed generates random service times between 1 million and 1 billion. It also generates random service times between 1 and 8. Additionally, each process is assigned a process ID between 1 and 40. These processes are pushed into either the priority queue or the regular queue using structs in order to store multiple variables in a single queue entry. Once the process generation is done createProcess.cpp will call the method in the FIFO or SJF file responsible for executing the processes. By calling this method, the contents of the queue are passed as a parameter, as well as the speed and memory capacity constraints.

**FIFO.cpp and SJF.cpp**
---
These two .cpp files are very similar in functionality, with the only major difference being that FIFO.cpp uses queues to schedule its processes on the processors while SJF.cpp uses a priority queue to schedule its processes. A priority queue is used for SJF in order to order the processes from smallest to largest service times. 

**struct.h**
---
This is where all the structs used in this project are defined. Structs are a way of storing multiple variables in a single block of memory. We use structs in order to store in 3 different situations throughout our project

The first struct we use is called data, which looks like this: 
````
struct data{ 
    data(long sp, long r, int p) : speed(sp), remainingServiceTime(r), processID(p){}
    long speed;
    long remainingServiceTime;
    long processID;
};
````
We use this struct to store the speed that the process is executing on its assigned processor, how much service time the process has left after it has gone through its cycles to allow another process to run on another processor, and the process ID of the process. The values in this struct are received by our processor classes and is returned back to the scheduling class to be called again until the process finishes.

The second struct we use is called node, which looks like this: 
````
struct node{
    node(long s, int m, int i) : serviceTime(s), memorySize(m), processID(i){}
    long serviceTime;
    int memorySize;
    int processID;
};
````

This struct is used to store in the queue that we use for the FIFO scheduling algorithm. It stores the service time that was generated, the amount of memory the process requires, and the process ID of the process. We store the nodes in the queue created when the process is created. We can access each value in the struct by either looking at the one stored at the front of the queue or other we can look at other structs values by popping the first node off of the queue, making another node the first in the queue.

Lastly, the third struct we use is called priorityNode, which like this:
````
struct priorityNode{
    priorityNode(long s, int m, int i) : serviceTime(s), memorySize(m), processID(i){}
    long serviceTime;
    int memorySize;
    int processID;

    bool operator<(const priorityNode& compare) const{
        return serviceTime > compare.serviceTime;
    }
};
````
This struct is used to be in stored in the priority queue that we use for the SJF scheduling algorithm. It stores the randomly generated service times and memory sizes of the processes as well as the process ID's. There is also a bool operator pat of the struct that is used to compare the service times in order to order the priority queue from smallest to largest service time. 



**processor(1,2,3,4).cpp**
---
All of our processors functioned exactly the same.
````
data processor#(long speed, long sTime, int processID, long serviceTime){
    if(sTime > speed * 1000000000){
        sTime = sTime - (speed * 1000000000);
        return data(speed, sTime, processID,  serviceTime);     
    }
    else{    
        return data(speed, 0, processID, serviceTime);
    }
}
````
The processor would receive the speed it was supposed to function at, how much service time it had remaining, the ID of the process it was running and the original service time that the process began with. It would then check if the remaining cycles on the process was greater then the amount of the cycles per second the processor runs at. If the remaining cycles was greater it would subtract the amount of the cycles per second the processor ran at and then returned that value so it could be run again. If the remaining cycles was less than the cycles per second the processor runs at then the process would be over after its execution so it would return 0 cycles remaining to where it was called. 


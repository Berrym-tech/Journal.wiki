Max Berry
System fundamentals
2/18/2021

## **Memory Management**

_Partitioning-_ Divides the memory into multiple sections. Operating systems do this to be able to multitask and helps to allow for multiprogramming. 

_Fixed Partitioning-_ Physical memory is split into portions.

_Variable Partitioning-_ Helps address the issue of internal fragmentation.

_Virtual Memory-_ gives an application program the impression that it has contiguous working memory (an address space) while in fact it may
be physically fragmented and may even overflow onto disk storage.

_Paging-_ physical memory is divided into equal size page frames and the program is divided into equal sized pages.

### **Memory Management Requirements**

_Relocation-_ programs not loaded into a fixed point in memory but may reside in various areas.

_Protection-_ each process should be protected against unwanted interference by other processes either accidentally or intentionally. Basically it protects from program integration.

_Sharing-_ Protection mechanisms must be flexible enough to allow a number of processes to access the same area of memory.

_Contiguous Organization_- Programs are normally organized into sequential modules some of which are non-modifiable and some of which contain data that may be modified.

_Non-Contiguous Organization-_ Computer memory is organized into varying locations based on need vs. available space.

### **Segmentation**

Most common way for memory to be protected. A segment has a set length to it and a set amount of permissions that allow it to only access or do certain things or commands.

## **Process Management**

**_The Concept of Process_**
Process Execution, Activity, Procedures and units

**_Process Management_**
Operating system keeps track of every single process that the computer will run.

**_Process States_**

_Executing-_ The process is currently running and has control of a CPU.

_Waiting-_ The process is currently able to run, but must wait until a CPU becomes available.

_Blocked-_ The process is currently waiting on I/O, either for input to arrive or output to be sent.

_Suspended-_ The process is currently able to run, but for some reason the OS has not placed the process on the ready queue.

_Ready-_The process is in memory, and will execute given CPU time.

_**Implementation of Processes**_
Contains the Process table. This table will contain an array of structures. Contains everything about the process that will allow the process to actually run.

_**Threads**_
They basically are just little independent parts of a program that will make up the program. One major use for threads is that it tends to make sharing more effective and efficient.

_**Process Scheduling**_
Every computer resource is scheduled before it is used. A CPU’s scheduling is vital for the computer to work efficiently or even at all.

_**Scheduling Objectives**_
All this scheduling is for your system to improve overall.

_Maximize Throughput-_ Scheduling should attempt to service the largest possible number of processes per unit time.

_Be Predictable-_ A given job should utilize the same amount of time and should cost the same regardless of the load on the system.

_Minimize Overhead-_ Scheduling should minimize the wasted resources overhead.

_Balance Resource Use-_ The scheduling mechanisms should keep the resources of the system busy.Processes that will use under utilized resources should be favored.

_Achieve a Balance Between Response and Utilization-_ The best way to guarantee good response times is to have sufficient resources available whenever they are needed.

_Avoid Indefinite Postponement-_ It would be fair if all processes are treated the same, and no process can suffer postponement.

_Enforce Priorities-_ In environments in which processes are given priorities, the scheduling mechanism should favor the higher-priority processes.

_Give Preference to Processes Holding Key Resources-_ Even though a low priority process may be holding a key resource, the process may be in demand by high priority processes.

_Degrade Gracefully Under Heavy Loads-_ A scheduling mechanism should not collapse under heavy system load.

## **Memory Overview**
There are 2 types of memory RAM (random access memory) and ROM (read only memory). RAM is divided into 2 parts, Dynamic RAM and Static RAM. Most memory stored in a motherboard is Dynamic RAM. Static RAM is also known as Cache Memory.

### **Planning a Memory Installation**
DDR is Double Data Rate. Then you have DDR2, DDR3, DDR3l, DDR4 & DDR4l. These are all types of memory modules.

### **Windows Disk Caching**
Virtual Memory acts like RAM. A paging file is a block of hard drive space that applications use like RAM.

### **Monitoring Memory Usage in Windows**
Performance utility in windows Task Manager. Field, Total Physical Memory, Cached Physical Memory, Available Physical Memory, Free Physical Memory, Paged Kernel Memory, Nonpaged Kernel Memory, Handles, Threads, Processes, Up Time & Commit (GB) are all Windows 7 Task Manager Tabs.

### **Flash Memory**
Stores Data even when the computer is off. Solid- State Memory.

## **Questions**

_**Based on the number of applications you typically run and the amount of physical RAM on your system, do you think your personal computer should use a larger or smaller page file?**_

I believe that my computer should use a smaller page file because it does not have that much ram at all.

_**Have you ever had issues with a program using excessive amounts of memory or disk space and slowing down your computer? If so, how did you identify and solve the problem?**_

I have always had some issues with programs running too much memory or disk space. The way I fixed this problem was to either lower the quality of those programs or stop some programs that were running in the background using a task manager.
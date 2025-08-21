# Introduction


## Responsiveness - Concurrency
Can be achieved by using multiple threads, with a separate thread for each task. Or by a single thread that switches between tasks. 
This multitasking is called concurrency. Responsiveness is critical in user interfaces for example.
![concurrency.png](images/concurrency.png)

## Performance - Parallelism
We can create the illusion of multiple tasks executing in parallel using just a single core.
However, with multiple cores we can truly run tasks completely in parallel.
![parallelism.png](images/parallelism.png)

### Impact:
* Completing a task much faster
* Finish more work in the same amount of time
* Fewer expenses on infrastructure (fewer machines, less money for hardware)
``
# Operating System Fundamentals
The operating system provides an abstraction for us as users to interact with the hardware of the computer - the hard disk, 
memory and CPU. When a user runs an application, the operating system loads that from the disk and puts it into the memory. 
That instance is often called a process or the context of an application. 
Each process is completely isolated from any other process that runs on the system.
![os layout.png](images/os%20layout.png)

- PID - Process ID
- Files that the application opens for reading and writing.
- The code that contains the instructions that will be executed on the CPU
- The Heap that contains all the data that our application needs 
- At least one thread called the main thread - each thread contains a stack and an instruction pointer. 
But all the rest of the components of the process are shared by all threads.
- Stack - a region in memory, where local variables are stored, and passed into functions.
- Instruction Pointer - that address of the next instruction to execute.


## Context Switch
Each instance of an application runs on a separate process and normally there are way more processes than cores. 
Each process can have one or more threads and these threads are competing with each other to get time on the CPU. 
So the operating system will have to switch between threads to get these tasks done.
![context-switch.png](images/context-switch.png)


A context switch is the act of:
1. Stop thread 1
2. Schedule thread 1 out
3. Schedule thread 2 in
4. Start thread 2

Context switches are not cheap, and are the price of multitasking/concurrency. 
Each thread consumes resources in the CPU and memory.
When we switch to a different thread we store data for one thread and restore that data for another.
Too many threads can lead to thrashing, which means spending more time managing and scheduling the threads, then them doing real productive work.
Threads consume less resources than a process.
Context switching between threads from the same process is cheaper than context switching between different processes.

## Thread Scheduling
The operating system divides the CPU time in moderately sized Epocs. 
In each Epoch, the operating system gives a different time slice to each thread. 
And threads don’t necessarily need to finish their task during the Epoch.

![time slice.png](images/time%20slice.png)
The decision on how the allocate the CPU time in each Epoch, is based on a dynamic priority, allocated to each thread.

![dynamic priority.png](images/dynamic%20priority.png)
- Static Priority is set by the developer programmatically.
- Bonus is adjusted by the operating system in every epoch, for each thread.

* Using Dynamic Priority, the OS will give preference for Interactive threads (such as User Interface threads).
* The OS will give preference to threads that did not complete in the last epochs, or did not get enough time to run - preventing Starvation. 

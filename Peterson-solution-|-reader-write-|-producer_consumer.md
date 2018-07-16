# Peterson Solution
Any solution to the critical section problem must satisfy three requirements:

* **Mutual Exclusion :** If a process is executing in its critical section, then no other process is allowed to execute in the critical section.
* **Progress :** If no process is in the critical section, then no other process from outside can block it from entering the critical section.
* **Bounded Waiting :** A bound must exist on the number of times that other processes are allowed to enter their critical sections after a process has made a request to enter its critical section and before that request is granted.

_**Peterson’s Solution is a classical software based solution to the critical section problem.**_
![](https://github.com/shvmshukla/technical_articles/blob/master/peterson_solution.png)

# Reader Writer Problem

Consider a situation where we have a file shared between many people.

* If one of the people tries editing the file, no other person should be reading or writing at the same time, otherwise changes will not be visible to him/her.
* However if some person is reading the file, then others may read it at the same time.
* Precisely in OS we call this situation as the readers-writers problem


![](https://github.com/shvmshukla/technical_articles/blob/master/reader_writer.png)

# Producer Consumer problem

In computing, the producer–consumer problem (also known as the bounded-buffer problem) is a classic example of a multi-process synchronization problem. The problem describes two processes, the producer and the consumer, which share a common, fixed-size buffer used as a queue.

* The producer’s job is to generate data, put it into the buffer, and start again.
* At the same time, the consumer is consuming the data (i.e. removing it from the buffer), one piece at a time.

**Problem**
To make sure that the producer won’t try to add data into the buffer if it’s full and that the consumer won’t try to remove data from an empty buffer.


![](https://github.com/shvmshukla/technical_articles/blob/master/producer_consumer.jpeg)


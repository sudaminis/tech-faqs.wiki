## concurrency
* What is mutual exclusion?
> Preventing a shared resource from being seen in an inconsistent state by other thread(s) while its being modified by one thread. 
Shared resource is called a `critical section` of code. It is a data object which two or more concurrent threads are trying to modify.
* Which concurrent operations are permitted under the concept of mutual exclusion?
> Two concurrent reads are permitted.
* Which concurrent operations are prevented under the concept of mutual exclusion?
> No two concurrent writes are permitted.
> No concurrent read and write operations are permitted where one thread is writing and another is reading.

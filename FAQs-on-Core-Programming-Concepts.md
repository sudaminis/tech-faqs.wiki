## concurrency
* What is mutual exclusion?
> Preventing a shared resource from being seen in an inconsistent state by other thread(s) while its being modified by one thread. 
Shared resource is called a `critical section` of code. It is a data object which two or more concurrent threads are trying to modify.
* Which concurrent operations are permitted under the concept of mutual exclusion?
> Two concurrent reads are permitted.
* Which concurrent operations are prevented under the concept of mutual exclusion?
> No two concurrent writes are permitted.
> No concurrent read and write operations are permitted where one thread is writing and another is reading.
* What is liveness failure?
> When two threads are waiting on each other and the program fails to make progress.
* Examples of liveness failure?
> Deadlock, starvation, livelock.
* When can you use volatile keyword?
> Volatile can be used as an alternative to synchronization when mutual exclusion is not needed, only inter thread communication is required.
* What guarantees does volatile provide?
> It guarantees that any read of a volatile variable will always see the most recently written value. A write happens before a read.
* What is atomic variable?
> java.util.concurrent.atomic package provides lock-free, thread-safe read/write of single variables. This can be used without synchronization and without declaring the field as volatile.


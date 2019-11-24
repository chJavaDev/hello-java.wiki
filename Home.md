Welcome to the hello-java wiki!
# volatile vs atomic ? Parallelism vs Concurrency?
## Concurrency

### volatile long/int/boolean etc

category: visibility

scenarios: flags e.g. one setter, others mainly read flags to make decisions


### atomic  AtomicInteger etc

category: atomic set and compare etc

scenarios: counters, where multiple threads would take and update value. 

E.g. integerA++ is not atomic, its implemented as get and set underlying. AtomicInteger.getAndSet is atomic 
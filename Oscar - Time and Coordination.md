# Oscar - Time and Coordination
*Created:* 22-11-2022 13:52 

---
A common limitation in distributed systems is the lack of a global clock
- Each machine has its own local clock
- they are not synchronized

The problem of not having a global clock is the issue of not having synchronization
- As well as latency

**Important keywords:**
- Shared memory
- Logical clocks
- Vector clocks


The main problem here is time synchronization.
- This is due to not having some type of global clock
- Local clocks cause latency and unsynchronized stuff
- How do we solve this in the course?
	- Logical clocks
	- Vector clocks
	- More?..


**Logical clocks**
- I think the idea here is that the actions handled, or the messages, has to occur in a logical order
	- This means for example that event A has to happen before Event B, etc.
- This way the clock is based on the order of events, rather than the real time of the event
- I also think that the logical clock is based on a set of rules


**Vector clocks**
- Send more information
	- When you have a total order of processes, then the events of processdes will always be ordered


**Why choose one over the other?**

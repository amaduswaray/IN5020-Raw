# Time and Coordination in Distributed Systems
*Created:* 22-11-2022 13:50
[Lecture Slides]()
**Type:** #Exams

[[Oscar - Time and Coordination]]
[[Haakon - Time and coordination]]


---

## The Main idea

The main idea of time and coordination in a distributed system is to *synchronize* the time and the clocks.


## The motivation

The motivation then, just like the main idea, is to synchronize the distributed system and its clocks.

So what is the main problem?

## The main problem and challenge

The main problem and challenge is that the time in distributed systems is horrible:
- Basically, our world is asynchronous
	- Each entity or process has its own pace and clocks
	- Clocks are iherently unsynchronised
		- Perfect synchronization is therefore impossible in theory
		- An example of clocks not being in synch is that my computer might run a few seconds ahead of your computer in real-time
- The synchronization gets worse as the scale increases.

**Time in distributed systems**

The time in distributed systems is used for *real-time synchronization*, as well as keeping a *relative order of events.*

In distributed systems we also have something called *logical time*:
- This is something that attempts to capture dependencies due to message exchange and local process ordering


Before going to the solutions studied in this course, we must understand a few concepts


### Concepts in Time:

This sub-section is just to illustrate the concepts we need to understand in order to understand the solutions, such as:
- Happened before relation
- Local events
- Global histories and cuts
- Global state


**Happened before relation**

This is a simple concept to decide, or note that a an event x happned before an event y.

It has three conditions:

- Condition 1
	- If there exists a process p where x happened before y at proess p, then x happened before y

- Condition 2:
	- For each message m, the sending of message m happened before the receival of messsage m

- Condition 3:
	- if x, y and z are events sich that x happened before y, and y happened before z, then x happened before z


Illlustration:
![[Pasted image 20221126154758.png]]

**Local events and state**

Each process has a history h.
- The history h is modelled as a sequence of evnts and corresponding states


**Global histories and cuts**

The *global history* is simply a collection of local histories.
- Where we have one local history from each process

The *cut* is the union of prefixes of process histories
- A cut might be consistent or not

A cut is *consistent* if and event e is in the cut, and if an event f happened before e, then f is also in the cut.
- When reasoning about system execution, we are only interested in consistent cuts.

**Global state**
The global stat is simply the collection of all states
- Again here is one state for each process.



## The solution studied in the course

The two main solutions studied in this course are *Logical clocks* and *Vector clocks*
- The way distributed systems solve the problem of synchronization is by the use of clocks
	- And these are the main two clock types

The course also introduces several algorithms to solve the problem:
- The snapshot algorithm
- Central server algorithm
- Ring-based algorithm
- Ricart and Agrawala algorithm
- The "Bully" algorithm

There are also some other problems that occur, and the solutions are also studied in this course.


### Logical Clocks

In logical times we are simply interested in how many events have occured.
- We can think of logical clocks as a clock that makes the order of which an event happened
	- For example, if event a happened before event b, then it should have a smaller timestamp than event b.

**How it works:**

Logical clocks says that each process $p$ maintains its own logical clock $C_p$ 

$C_p(a)$ is the timestamp of event a at pricess p.

Here we also have a set of rules:

- Rule 1:
	- $C_p$ is incremented by 1 before each event is issued at process $p$

- Rule 2:
	- When a process $p$ sends a message $m$, it piggiybacks $C_p$ on $m$ 
	- When $(m,t)$ is received by $q,q$, it computes $C_q := max(C_q, t)$ and applies Rule 1 before timestamping the event $rcv(m)$

Illustration:
![[Pasted image 20221126163630.png]]

The problem here is that we only know that if event x happened before event y, then the timestamp of x will also be lower than the timestamp of y.
- However, if the timestamp of x  is lower than the timestamp of y, then it might be that these are concurrent events
	- And not neccesarrily that event x happened before y.
	- Example from the illustration:
		- Event a happened before e at process 1,
		- however they were both the first events at their procrsses, and therefore they have the same timestamp
			- Even if a happened before e

That is where vector clocks come in




### Vector Clocks

Vector clock is the same as logical clocks, however it has a few extra steps.

**How it works**

Vector clocks start off with an assumption that we have N processes with IDs that are totally ordered.
- Each process $p$ maintains its own vector clock $v_p$  with a size of $N$
	- The vector clock is then a set of the time stamp from each process 0 up to $N$

- $V_p(a)$ : This is the timestamp of event a at provress P

Vector clocks also has a set of rules, which is how the "algorithm works"

- Rule 1: $V_P[j]$ is initially 0 for all j
	- where j represents the the process

- Rule 2: $p$ sets $V_p[p] := V_p[p]+1$ before timestamping each event

- Rule 3: When $p$ sends a message $m$, it piggybacks $V_p$ on $m$

- Rule 4: When $(m, t)$ is received by $q,q$, it computes $V_q[j] : = max(V_q[j], t[j])$ for all j and applies rule 3

Illustration:
![[Pasted image 20221126162731.png]]


### Vector vs Logical
The main difference between vector and logical clocks is that in vecor clocks, each process has the timestamp of the other processes.
- This allows us to tell if an event happened before another event by the timestamp


### The Snapshot protocol

The snapshot protocol starts off with the *snapshot problem* which is that it finds a consistent global state that may have occured


**Assumptions for the snapshot algorithm**
- No process or network link fails
- Network links preserve FIFO
- Full network: each pair of pricrsses are connected by two network links, one in each direction

**Procedure**
- P logs its own state
- P sends a marfker over all outgoing links
- P starts to log incoming messaes on all input channels

When P receives a marker over channel C:
- If P has not recorded its state
	- P records it statr
	- P forwards the marker over all output channels
	- P sets the state of c to the empty seet
	- P starts to record incoming messages on all other input channels
- Else
	- P record the state of c:
		- All the messages that have been received on c sincer P recorderd its own state, which are said to be in stransition over the channel

END



This protocol is correct and consistent


### Distributed consensus

This is the concept of that nodes in a distributed system has to come to an agreement(consensus) of something.

The agreement problems are as follows:
- Reliable multicast
- Group membership
- Leader electon
- Distributed locking
- Mutial exclusion
- Distributed transactions
- Coordinated resource allocation


**Reliable broadcast**

Reliable broadcast works by having one sender that sends a single message

In order to terminate, every non-faulty process delivers a message

The agreement is done by having no two non-faukty processes deliver different messages.

It has validity by having no spurious messages

And itg ets integrity by delivering themessage if the sender is non-faulty.

**Group membership**

### Distributed mutual exclusion

In distributed systems, there is a problem for mutual exclusion

- It is impossible to sokve if at least a third of all processdes are malicious

- It is also impossible to solve in asynchronous systems where pricesses can fail

The problem comes down to three things

- **Safety**
	- At most, one procrss can be in a critical section at a time

- **Liveness**
	- Each request to enter oexit the critical section eventually succeeds
		- As long as the process that executes in the critical section eventually requests to leave it

- **Ordering**
	- Entrance to the CS must obserce the "happened before" relation

![[Pasted image 20221126215525.png]]

With this we have introduced 3 algorithms:
- central server algorithm
- Ring based algorithm
- Ricart, agrawala




#### Central server Algorithm

The idea of the central server algorithm is that we have a central server that grants entrance to the critical section

**Protocol:**
- enter() - enter critical section and blocks if nescessary
- exit() - leaves critical section, and other processes can now enter
![[Pasted image 20221126212805.png]]



**Evaluation**
- The main server can fail, which compromises *safety*

#### Ring based algorithm
This is an algorithm that has a token rotating in one direction.
- A process an enter the critical section when it has the token
- When a process that has not requested to enter receives a token, it passes the token on.

**Evaluation**
- The benifit is that we dont have a central bottleneck
	- Thus redundtant messages are sent if no process attempts to enter the critical section
- The downside is that a process might have to wait for a long time for a token
	- This is because the token gets passed in a ring

- Another downside is the ordering
	- The order of which a process gets the token requires another mechanism

- Lastly, the fault tolorance is bad if a node crashes
	- Then we have to repair the ring


#### Ricart and Agrawala

The basic idea of this algorithm is that a process that wishes to enter a critical section has to multicast a message toi all the procersses.
- A priocess can enter the critical section when it gets an ack from all the processes

With this, we get a few **Assumptions:**
- We assume that processes know each others addresses
- Every message sent will eventually be delivered

**Properties:**
- Each process maintains a logical clock
- Tinestanmps include e process ID
- Each pricrds maintaints its state with rights to token possesion
	- the states are $RELEASED, WANTED, HELD$


**Procedure:**

![[Pasted image 20221126220443.png]]

**Evaluation:**
- In tnis case, safety, liveness and ordering is satisfied
	- However we get som shortcomings which are as follows:
		- Its not resilient to process crashes
		- Many messages are also sent in order to enter critical section

In general, the distributed mutual exclusion algorithms have littlee resilience to failures



### Distributed leader election

Generally, in many distributed algorithims, one of the participating processes will play the rle of a central coordinator.
- This is basically the coordinator of the distributed transactioons

If a coordinator fails, one of the raimaining processes can be elected to take over the central role
- We have some algorithms for this

The main requirements are simply safety and liveness.

#### The bully algorithm

**Prerequisites:**
- The processes know each other identitities and addresses
- Process identifiers are totally ordered up
- The algorithm selects the process with the biggest identifier

**Message types:**
- Election
- answer
- Coordinator


**Election procedure:**
![[Pasted image 20221126222515.png]]

![[Pasted image 20221126222531.png]]

**Illustration**
![[Pasted image 20221126222552.png]]


**Evaluation**
Not too efficient when the process with the lowest ID detects that the coordinator has failed.

#### Ring based algorithm
![[Pasted image 20221126222946.png]]

## Reason about the solution

### Advantages

### Disadvantages

### Other solutions

## The Limitations

### Examples of when the solutions doesn't work


### Exercises from the group session

**What is the advantage of vector clocks over logical clocks?**
- Both take into consideration of logical time
- However, vector clocks has a track of each processes logical time, and not justs itselfs
- With this, it makes the fact that if a vector time stamp is lowe for one process, then we know for certain that that process happened before

**WHat is consistent cut**
- A cut is simply a union of prefixes of the histories of processes
- A cut is consistent if an proccess e happened before f, and f is in the cut, then e also has to be in the cut


**What is the ordering property in the mutual exclusion problem and how do the differrent algorithms handle it?**

The ordering property in the mutual exclusion problem is simply the fact we need an order for when the processes can retrieve something from a critical state

Central server algorithm:
- This algorithm has a central server that decides when a priocess can enter a critical section
- The downside is that the server is a bottleneck

Ring based algorithm:
- This has the processes queed in a ring, and it passes a token around
- When a process has the token, then it is allowed to enter the critical state

Ricart and agwara:
- In this algorith, a process has to multicast a message in order to get access to the criticl state


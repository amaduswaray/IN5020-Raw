# Paxos and Distributed Transactions
*Created:* 22-11-2022 16:01
[Lecture Slides]()
**Type:** #Exams

[Computerphile video](https://www.youtube.com/watch?v=s8JqcZtvnsM)
[Article](https://medium.com/designing-distributed-systems/paxos-a-distributed-consensus-algorithm-41946d5d7d9)

[[Oscar - Paxos]]


---

## The main idea

### Paxos
The main idea is to get computers/nodes in a distributed network, that can *communicate*, to agree on something.

A good analogy is as follows:
- Imagine a group of friends wanting to go somewhere to eat.
- In order to decide the place, everyone in the group(or the majority) must agree on that place, for that place to be the chosen one

Paxos has the same idea, stating that for an action to happen, all(or the majority) of the servers in the system must agree.

## The motivation

### Paxos

The main goal and objective of Paxos is to maintain the same ordering of commands among multiple replicas so that all the replicas eventually converge to the same value.
- This is similar to the case where multiple cars following the same direction arrive at the same final destination


Continuing we can go further into Paxos actually works

Paxos consists of *5 roles*

- **Client**
	- This is the role that issues the request to the paxos system
	- It could be a person requesting a bank deposit
		- Or for instance, a node implementing Bigtable
		- A request could be to get a lock on a distributed file

- **Proposer**
	- This part accepts the client request and publiceses and advocates the state change to the other processes
		- If a node in the system gets a request from the client, then that node will issue itself as the leader
	- There may be single or multiple proposers in different implementations

- **Acceptor**
	- These are the other nodes that will get issued by the proposer
	- They execute the agreement and records the state change once the agreement is achieved

- **Learner**
	- Once a client request has been agreed upon by the acceptors, the learner may take action
		- This is simply to improve the availability of processing
		- Lets say the proposer dies in the processing, but the state was agreed upon.
			- Then the learner can take action and give the client a response

- **Leader**
	- The Paxos system requires a distinguished proposer to make progress
	- The proposer which got issued by the client is the one that will be the leader of that state change


This is how a typical work flow in paxos can look like:
![[Pasted image 20221124182623.png]]

![[Pasted image 20221124182639.png]]



In this course we also get i introduced to two versions of paxos.
- Basic paxos
- Multi-paxos


#### Basic Paxos

**The first stab**
- For basic paxos, the first stab has one decision only
- Then the proposer sends a *prepare* messages with the proposed value to the acceptors
- The acceptors confirm its reception(*promise*)
- The proposer then asks the acceptors to accept
- Lastly the acceptors respond, indicating that they have accepted the value
	- The accepted respons is sent to the proposer as well as to each leaerner
	- The learner act as a secondary storage mechanism

Illustration:
![[Pasted image 20221124183527.png]]


The first stab has a serious problem:
- If we have two proposers trying to issue a promise from the acceptors
- The protocol or the client request will be rejected due to a server receiving a higher value
- Example:![[Pasted image 20221124184637.png]]






## The main problem and challenge

### Paxos
One of the main problems and challenges is the one mentioned in the motivation section

This is the case for **basic Paxos** where the protocol is blocked when having multiple proposers.

The course introduces *changes to the protocol*, however this caused another problem:
- The change was that the proposals gets sent with timestamps
- If they go along with the second proposal that gets sent, then both proposals are accepted
	- Otherwise, the protocol is blocked

Another problem is also the failure of a proposer.
- We already mentioned the role of the learner
	- However for the basic paxos, if a proposer fails
	- Then the client wont receive the respond and the fact that their request has been accepted

We will get more into these solutions in the next stage

Another problem introuced is also *dueling proposers*:
- This is the notion that when we have the timestamp protocol in our paxos, different proposers will duel each other
- It works like this:
	- If a proposal gets ignored due to having a lower timestamp, then the proposer will timeout and try again with a new and higher timestamp
	- This higher timetamp might cause the other proposers proposals to be ignored
	- And the other proposer will do the same, and this can go in a forever loop

![[Pasted image 20221124192322.png]]@

## The solution studied in the course

### Paxos

The main solutions studied in the course comes when we look at the *basic version of paxos*.
- This is simply the case of having a proposer send proposals to the acceptors, etc
- The problem herre occured when we had two proposers, and the protocal got blocked

The *first solution* we study in this course is introducing **changes to the protocol:**
- In order to *manage the failure* of a proposer, we need to monitor active proposers for failures and establish additional proposers if a current one fails
- In order to manage the occurrence of *multiple proposers*, proposals are indexed by an increasing sequence N
	- We also introduce a timestamp T defined like this: T={N, id}
		- The system will use the same T in the prepare and subsequent Accept


- Another change to the protocol is that we *replace Confirm with Promise*
	- In basic paxos, an acceptor will simply confirm a proposal
		- with this change, an acceptor has to promise that the proposal is confirmed
	- If T in the prepare is lower or equals to any timestamp previously received by the acceptor from any proposer, then the proposer ignores the proposal
	- Otherwise, it returns a promise to ignore all future proposals with timestamps lower or equals to T

- With these changes, the acceptors can give a promise to multiple proposals, with increasing timestamps
	- Allowing the system to manage the occurrence of multople proposals

![[Pasted image 20221124191559.png]]



Later we also get introduced to **more changes to the protocol:**
- The promising message includes the most recent value that was accepted(or null if there wasn't a previously accepted value)
	- This allows proposers to keep track of the previous accepts


- If there were no previous accepts, a proposer includes its own wish(i.e. value) in the accept
- Otherwse, it has to use a previoiusly accepted value

- Acceptors perform the same timestamp check when accepting as when primising
- They may accept(not only promise) multiple proposals
	- However, all accepted proposals will have the same value


**Failure of an acceptor:**
- An acceptor might fail during the process, and this has to be managed

- The protocol as described above blocks
- The idea to the solution is to collect responses from a quorum of acceptors
	- Both promise and Accepted
	- In the case of a majority quorum, it tolorates failure of many minority of acceptors
	- The proposer can send to all and wait for a quorum, or send to a quorum only and wait for all the quorum members

- Results in the possibility of two different values being accepted
	- But only one value can be accepted by a quorum
	- Thus the learners can act when they hear the same value from a quorum.


This leads us to the final solution which is the **complete protocol**
- The idea here is that the prootocol proceeds over several rounds
	- Basically does the basic paxos for multiple iterations
- A succesful round has 2 phases
	- Prepare/promise phase
	- Accept request/accepted phase


**Phase 1**
- Phase one starts with the *prepare part*
	- A proposer selects a quorum of acceptors
	- It sends a prepare message to the selected quorum
	- The message contains the timestamp T={T, id}
		- N greater than any previous sequence number used by this proposer
			- Or else it gets ignored

- Then it has the *promise part*
	- If T is lower or equals to any timestamp previously reveibed by the accceptor from any proposer, the acceptor ignores the proposal
	- Otherwise it returns a promise to ignore all future timestamps lower or equals to T
		- If the acceptor accepted the proposal in the past, the promise message must include the corresponding timestamp and accepted value

**Phase 2**
- Phase two starts with an *accept request*
	- The proposer waits for a promise messagee from all the quorum nodes
	- It selects a value to be ccepted
		- If none of the other promise messages contains a previously accepted value, then the proposer may choose any value
		- Otherwise, the proposer finds the promise message with the highest timestampmand chooses the value in that messae

	- It selects a quorum of acceptors and sends the request with the chosen value and same T as in Phase 1a to the selected quorum

- The other part is *accepted*
	- An acceptor accepts an accept request with timestamp T, if and only if it has not promised to any preparer with timestamp greater than T
	- Sent to the proposer and every learner
	- Otherwisem ignore the request


When a *learner* gets accepted with the same value from a quorum, it acts.



## Transactions

The basic idea of a distributed transaction is that a client invokes some operation. These transaction has to have some services

#### Transactional service
- This offers access to resources via transactions
- The Operations of traansactional service looks like this:
	- OpenTransaction() -> TransID
	- CloseTransaction(transId) ->{commit, abbort}
	- AbortTransaction(TransId) -> {}


#### Completing a transaction:
- Commit point for transaction T
	- All operations 


### Component roles in distributed transactions:
- Transactional client
- Transactional Server
- Coordinator

#### Coordinator
- This plays a key role in managing the transactions
- The components that handles begin/commit/abort operations
- Allocates gloally unique transaction identifiers
- Includes new servers in the transaction and monitors all the participants
- Typical implementation is s follows:
	- The first server that the client contacts becomes the coordinator for the transaction


#### Transactional server
- This serves as a proxy for each resource that is accrssed of modified under transactional control
- The transactional server must know its coordinator
	- Via a parameter in the AddServer operation

- The transactional server will also register its participation in the transaction via the coordinator

- They must implement a commitment protocol
	- Such as 2PC

#### Transactional Client


- This part only sees the transaction trough the coordinator
	- It invokes operations at the cordinator
		- Open
		- Close
		- Abort

- The implementation of the transaction protocol is transparent for the client

Example:


### The non-blocking atomic commit problem
- This occurs when we have multiple autonomous distrobuted servers
- Prior to commiting the transaction, all the transactional servers must veritfy that they can locally perform a commiut
- If any server cannot perform commit, then all the servers must perfrom abort

**Formal**:
- We have a unoform agreement where all processes that decide, decide on the same value
	- And decisions are not reversible
- We also need validity, which means that a commit can only be reached if all processes cote for commit
- Non tiviality
	- If all voted commit and there are no failurs, then the decision must be commit
- Termination
	- If after some time there are no more failures, then eventually all live pricesses decide



### Two phase Commit protocol(2PC)
This is a protocol that has two phases:
- Agreement
- Execution

**Phase 1**
- 


## Reason about the solution

###  Advantages

### Disadvantages

### Other solutions

## The Limitations

### Paxos
- If there are two leaders, then these two would conflict and try to invoke their action
	- This could go on forever
- Same case if we get 2 prosers that each proposed a commit with a given number that failed
	- They would both try a commit with a higher number, and if that failed again, then the proposers would never converge.

### Examples of when the solutions doesn't work


### Exercises from group session

 **Describe the two phases in paxos**
 - Phase one is prepare and promise
	 - The proposer prepares a proposal to a quorom of acceptors
	 - The acceptors promise that theu will ignore every new proposal with a lower timestamp
- Phase two is the accept reuest and accepted
	- The proposer sends the accept request to the acceptors
	- The acceptor accepts it

**Why do paxos use promise message in phase 1b instead of directly accepting the request**
- This is to ensure that the paxos protocol will be running even if the proposer failed
- If the acceptor accepts it direcly, then it has to wait for the proposer to send the accept message.
- If the proposer fails, then that protocol will be blocked




**Distributed transactions - How does the two phase commit protocol ensure atomicity?**
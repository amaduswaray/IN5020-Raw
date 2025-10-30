# Communication Paradigms
*Created:* 22-11-2022 17:02
[Lecture Slides]()
**Type:** #Exams

[[Theo - Comminication Paradigms]]
[Article](https://ieeexplore.ieee.org/document/5339464)

---

## The main idea
The main idea of the communication paradigms is to lay out a method that the machines in this distributed system communicate.

In this course we get introduced to 4 different communication paradigms:
- Raw sockets
- RPC(Remote procedure call)
- MOM
- Pub-sub



## The motivation

Communication simply means that two entities can transfer data between each other
- Or in some way talk to each other


Communication comes with a set of **properties**
- Addressong scheme and space decoupling
- And it needs a persistence level
	- Fully persistent
	- Fully transient
	- Intermediate
- Commonication also have to keep a level of syncrhony
	- Fully aynchronous
	- Fully asynchronous
	- Intermediate
		- Middleware-level sync
		- Man in the middle
		- others
- Lastly, there is a need for time decoupling



## The main problem and challenge

The main problem with communication paradigms would simply be to satisfy these properties.
- Different algorithms, and methods have different ways of solving said problems, and those solutions will be discussed in the solution section


The communication paradigms introdoced in this course are:
- Remote procedure call
	- Here hwe have object based DS(with corba and java rmi)
	- And erlier we used to habe data based rpc

- Message-oriented communication
- Stream oriented communication
- Software based distributed shared memory(DSM)

Multicasting is also a problem, as it makes communication abstractions even more complicated.

## The solution studied in the course

The solutions studied in this course are as mentioned above.

### Message-oriented comunication paradigms:

Here are some examples of message oriented communication paradigms:
- Raw socket programming
- Message-passing interface(MPI)
- Message oriented middleware(MOM)
- Publish-subscribe communication

##### Raw socket programming
- The idea of raw socket programming is that it addresses the processes, or it has an IP address addressing scheme
- In addition to this, it has *no time decoupling*
- It is also *transient*
- It is mainly used for building higher-level abstractions


##### Message-programming interface
- This method has an addressing scheme that has a group of nodes assigned to logical addresses
- It is not designe to cope with failures
	- So failures causes problems
- It is also *transient*, however that is with *no time decoupling*
- The messages here are data oriented
- This one is mainly used for parallel computation in fast networks.

##### Message oriented middleware
- The addressing scheme here is that we have a logical queue name
- This one is presistant
- And it also has full time decoupling


![[Pasted image 20221127153904.png]]

**Routing in MOM**
- The way we route in MOM is by handling the queue name to address tranlation
- The message brokers perform inter-domain routing with format conversion

![[Pasted image 20221127154108.png]]

**Application and implementations**
- The implementations of MOM is Vmeare rabbitMQ, IBM MQ and oraxcle AQ
- The E-mail application is also an implementation of MOM
- Workflow and other collaborative apps
- As well as federated information systems



##### Publish-subscribe communicaition
![[Pasted image 20221127154450.png]]

The idea of this method is that we have a set of publishers that can publish stuff to a pub-sub servish
- The subscribers will then receive notificcations of the published objects.

**Properties:**
- The addressing shceme here is through content
- This may be transient or persistent
	- If it is persistent, then it may provide time decoupling
- The pub-sub matching service is frequently implemented by a number of dedicated servers
	- These seervers are called message brokers
	- They might be within a datacenter across datacenters
	- A subscriber connects to one of the brokers
	- This broker becomes responsible for matching and delivery of notifications to that subscriber


**Pub-sub applications:**
- Event based business processes
- News distribution
- Delivery of financial data
- Inrusion detecction and other application of distributed data mining
- Online games
- many others

**Subscription semantics**
- Topic bases pub sub
	- Stuff are oublished based on topics

- Type based pub sub
	- Generalization of the topics

- Content based pub sub:
	- Universally known as list of event attributes
	- Event represented as a set of attribute values
	- Subscription is a cuboid in the event space

![[Pasted image 20221127155501.png]]

**Content based routing:**
![[Pasted image 20221127155705.png]]

### Message-orinted comminication paradigms summary:

| Abstraction | Space decoupling | Time Decoupling | Persistence |
| ----------- | ---------------- | --------------- | ----------- |
| Raw sockets | No/Partial       | No              | No          |
| RPC         | no/Partial       | No              | No          |
| MOM         | Partial          | Yes             | Yes         |
| Pub-Sub     | Full             | Possible        | Possible    |
|             |                  |                 |             |


### Multicast and its effext on communication abstraction

- This can appear as an element in many paradigms or can be considered as a paradigm by itself
- It makes complicated communication abstractions even more complicated
	- The addressing scheme becomes even more important
	- Reliability issues become more involved
	- Message orderings is needed
	- Atomicity is also needed

### The challenges of supposrting multicast communication

-  There are no standardized transport protocols to rely on
	- Not even IP-multicst, because it is not always available

There are different approaches to these challenges:
- *Emulate multicast by unicast*
- *Overlay-based multicast*
- *Epidemic or gossip-based dissemination*

These all result in different paradigms


#### Overlay-based multicast
- The idea here is to organize the destination nodes(of the messages) in a logical applocation-level network grapg(overlay)
- It spreades the messsages using overlay links
- It also monitors the links and nodes for failures, link quality and communication load
- Incrementally reconstruct upon joins, leaves, overload, link and node failures

**The underlying principles**
- It is possible to achieve both good scalability and low latency at the same time
	- Logarithmic or better fan-out for scalability
	- Shourt routing paths(logarithmic number of hops)
- The small-world phenomenom
	- The overlay topology is induced bu the physical one
	- Adding a single link from each node to a random destinatioj node is enough to create short routing paths

**Multicast overlay types**
- Multicst tre
	- This is the most efficient dissemination
	- Simple routing scheme(flooding)
	- The load is distributed non-evenly
	- Highly vulnerable to failures

- Other overlays(Regular hypervubme regular random graph, rectangular grid)
	- Better load distribution and resilience to failures
	- More complicated routing scheme



#### Epidecmic(or gossip) dissemination:
- The dea here is that we observe how fast epidemics propogate in the absence of treatment
- We use the same principles for the positive purpose of message dissemination
- We have infected, susceptible, and removed nodes
- It is based on membership: Every node maintains a membership of other nodes it can communicate with

**Push**
- The main idea here is that the nodes will send out messages within a certain amount of rounds, to the nodes t can communicate with(membership list)
- The protocol is parameterized by an infection perion t snd fan-out: f
	- When a nodes become infected, it executes t rounds and then becomes removed
	- At each round, it sends the message to f random nodes from its membership list
- The global round k: Every node has executed at least k rounds and at least one node has executed exactly k rounds


Example:
![[Pasted image 20221127165348.png]]


**Pull:**
- The main idea here is that each node goes t rounds and asks the nodes it can communicate with, if they have the message
	- If they du, they pull that message
- Each susceptible node executes an unlimited number of rounds until it becomes infected
- At each round, it contacts f random nodrs from it membership list, checks if one of them is infected(has the message), and then pulls the message
- After t rounds, it becoms removed
- Can be combied with push dissemination to form a push-pull aproach


**Properties**
- It has fault tolorance because there is no need to detect message losses due to link and node failure, and no message retransmissions
- It has probabilistic atomicity(bimodal behavious)
	- Dependingon t and f, the message is likely to be delivered
		- Either to almost all noders
		- or to a negligible portion of nodes

- The propagation is reasonably fast: if it reaches almost all nodes, it does so i O(log N) global rounds on average.

**Push vs pull gossiping**
- **Push approach**
	- This is fast and efficient when a few nodes are infected
	- When a few nodes are succeptible, then it takes a ling time to reach susceptible nodes
		- There is also a lot of unnecessary messages sent

- **Pull approach**
	- This is fast and efficient when most nodes are efficient
		- Because the likelyness that a membership node is infected is higher,
			- Then you can just pull
	- It is wasteful and slow if a few nodes are infected

- **Push-pull approach**
	- This has fast propagation to all nodes
	- However, it is wasteful when whatever portion of nodes are infected

**Rumor spreading**
- This is push based
- During A non constant number of rounds: whenever a node pushes to an already infected node, it becomes removed with a probability p
- Communication-efficient, but it has slower dissemination


##### Membership properties

- Each node has a membership list of size L
	- Infeasibility of full membership in large-scale systems
	- A fundamental tradeoff is that smaller membership list scales better, but may limit dissemination
		- It has a risk of partitioning the set of nodes

- Uniformity: Partial list are uniform samokes
- Adaptivity: ideally, L should be adapted to N
- Bootstrapping: Membership initialization

##### Applications of gossiping
- Characterization
- Failure detection
- Data aggregation
- Resource discovery and monitoring
- Update propagation for data caching
- Experimental: Content search, file sharing


#### Overlay vs Gossip based multicast

- **overlay based muslticast**
	- Efficient propagation 
	- 100% delivery guarantee in the absence of churn(dying nodes)
	- Costly and complex reconfiguration upon churn
		- Because we have to fix the overlay

- Gossip-Based multicast:
	- Many unnescesary messages may be sent
		- This is because you alwayss push, or you always pull
	- May not reach 100% of the nodes even in a completely stable environment
		- Dependent on t and f, and the fanout might reach the same nodes in multiple iterations
	- Very resilient to all kinds of churn

## Reason about the solution

###  Advantages

### Disadvantages

### Other solutions

## The Limitations

### Examples of when the solutions doesn't work


### Exercices from the group session

**What is the difference between transient and persistant storage in communication paradigm?s**
- Transient storage measn that the messages are not stored in an intermediate-term storage
	- It doesnt provide time decoupling
	- Examples are sockets and MPI

- Persistent storage means that the messages are stored in middlewares(or some permanent storage)
	- It enables time decoupling
	- Examples are Message oriented middleware and pub-sub system

**What is the responsibility of the message brokers in the message oriented middleware paradigm?**
- The first responsiility is to handle semantics concersions
	- The brokers convert messages so that they can  be understood by the destination application

- The second responsibility is acting as a matching process
	- In publish subscribe systems, the publishers might be publishing on certain topic X and the subscribers that are interested in X can be matched with the corresponding publisher


**What are the different states of the nodes in an epidemic protocol?**
- Infected
	- It has the data, and is willing to spread the data to other nodes
- Suscpetcible
	- The node hasnt seen the data yet
- Removed
	- The node has seen the data, and is not willing to spread to other nodes


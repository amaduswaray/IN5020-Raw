# Replication in Distributed Systems
*Created:* 21-11-2022 11:48
[Lecture Slides](https://www.uio.no/studier/emner/matnat/ifi/IN5020/h22/pensumliste/replication.pdf)
[Geeks for Geeks article](https://www.geeksforgeeks.org/what-is-replication-in-distributed-system/)
**Type:** #Exams

[[Haakon - Replication]]



---
## The Main Idea

The main idea of replication is fairly simple.

*Replication* simply means that we *keep several copies* of data in different places.

This is because data can be stored on many different computers in a distributed system.
- Therefore we need to make sure that the data is readily available to the users

This is how a simple *replication architecture* looks:
![[Pasted image 20221121120118.png]]
- Here we have multiple clients that wants to access data from a server
- If a server holds data that is not on another server(for example the one a client is binded to)
	- Then the server should have a replication of that data so that the client can access it


## The motivation

The are *multiple* reasons as to why we want to replicate data.

One of the reasons is **Better performance:**
- Multiple servers offer the same service
	- Like parallel processing of client requests
		- This means that the clients are handled on a thread
- We also gain better performance through *Geographical distribution*
	- If we can create copies of data/objects that are *physically closer* to the clients.
		- This means that the client is binded to a server that is closer
	- Then we'll have smaller *network delays*, and possibly *reduced network traffic*


Another reason is **Better availability**:
- We can have a continuous operation despite failures of individual components
- For many services, it is important that availability with acceptable response time approaches 100%, despite that:
	- Server processes may fail
	- Parts of the network may fail
	- Data may get corrupted

- Here is an example
	- With a 5% chance of a server failure within a given period, two independent servers give 99.75% availability.

## The main problem and challenge

In the course, we are introduced to a couple of challenges of replication.

In this part, I'm assuming that we are looking at the main challenge of replication, and not the main problems that *replication solves*.
- If that were the case, then these or the following problems
	-  Regularly distributed systems *without replications* lack:
		- Performance
		- Scalability
		- System availability

Moving on, we'll tackle the main **challenges:**


The first challenge is **Complex mechanisms**
- The mechanisms of replication become complex du to:
	- The placement of replicas
		- And the search for them
	- The propagation of data among the replicas
	- Consistency Maintenance
		- It's hard to maintain consistency
		- Often a lack of consistency
	- Monitoring and failover mechanisms.

The issue here is that some of this complexity is also *exposed to the clients*
- It's impossible to achieve complete replication transparency


## The solution studied in the 

Before we go in-depth into the solutions of the challenges, we must first know about the three different forms of replication:
- Active Replication
- Passive Replication(primary-backup Replication)
- Quorum-based replication

#### Active Replication

The *main idea* here is that every replica sees the same set of update update messages(from the client) in the same order, and will process them in that order.
- The request if the client goes to *all the replicas*
- Every replica has to receive the client request in the *same order*
	- Or else the system will get inconsistent.
- Because each replica processes the same request in the same sequence, then we don't have to coordinate
- Lastly, all the replicas respond to the client's request


#### Passive Replication

The *main idea* here is that we have *one server* that plays a special *primary role*.
- This server will perform all the updates
- It may propogate them to backup replicas
	- Eagerly or lazily
- It also maintains the most updated state


This is how it works:
- The client's request goes to the *primary replica*.
- The primary replica informs all other backup replicas about any modifications done.
- The client gets the response from the primary replica
- After the procedure, the primary replica will send some signal to the backup replicas to let them know that it is working perfectly fine
	- In case of failure of a primary replica, a backup replica becomes the primary replica.





#### Quorum-based replication

The *main idea* here is that a query is sent to a majority of the replicas.
- The replies will include both versions and values
- A client picks a reply with the highest version
	- The replica that sent that reply is guaranteed to be the most updated one

An update is also performed on the majority of the replicas.


### The solutions

How do we solve the problems of **the placement of replicas:**

- This is done by having these versions:
	- Permanent replicas
		- Where we either have many *clusters of servers*, which are the permanent replicas
		- Or *geographically dispersed CDS servers*, 
	- Server-Initiated caches
		- This tackles the placement of the *hosting servers*
		- As well as the *placement of caches*
	- Client-initiated caches
		- This has enterprise proxies or web browser caches


How do we solve the **propagation of updates among the replicas**

- Here we are introduced to two forms of propagation:
	- Push-based propagation
	- Pull-based propagation

- *Push-Based*
	- This is when a replica pushes(sends) the updates to the others
	- It may push the new data or parameters of the update operation

- *Pull-based*
	- This form is when a replica requests another replica to send the newest data it has

**Comparing Push- and Pull-based propagation**
| Issue                 | Push-Based                         | Pull-Based                     |
| --------------------- | ---------------------------------- | ------------------------------ |
| State at the server   | Has a list of the client caches    | Has a server to pull data from |
| Messages sent         | It updates the  others             | It pulls, then updates itself  |
| Freshness of replicas | Eager propagation(explained later) | By demand(when it last pulled) |
- Pushing updates reduces traffic
	- This is because an update is done once from a single replica
		- Rather than having many replicas that are requesting updates
- However, Pushing requires more processing power on each replica
	- Because they need the power to push to all other replicas
- It also requires deterministic operations


How do we **Maintain Consistency:**

- Firstly we need to define consistency
	- This is simply a contract between the client developer and the provider of the replicated service
		- Simply put, the provider makes sure that the data will be updated according to some criteria.
- Ideally, if consistency was perfect then the system's behavior would be indistinguishable from a non-replicated system.

- A solution introduced in this course is *Sequential consistency*
	- This is defined as: for each possible global history produced by a system execution, there should exist a linearization that fulfills the specification of each object



## Reason about the solution

The reasoning here will primarily come from the different types of replication, and the advantages, disadvantages, and limitations that they have.

###  Advantages

We can start by looking at **Active Replication**
- The benefit here is that every server is able to respond to the client's requests
	- With updated data as well
- It's also transparent
	- The client does not know of the mechanisms, due to all servers responding to the client's request
- Immediate Fail-over
	- If a node fails, then it could easily be handled by another replica

Next, we have **Passive replication**
- It reduces resource consumption
	- In this case,  every server is  not being updated and responding to the client's requests
	- Imagine a system with many replicas, this could cause an overload
		- In addition, there is a lot of memory needed
- The time complexity is also less because we won't have to update all the nodes



### Disadvantages

Again we can start by looking at **Active Replication**:
- The first disadvantage is the waste of resources
	- It consumes a lot of resources due to many replicas doing the same thing
		- Answering the client's requests
	- It can only propagate updates and not data
		- Wich requires determinism
	- The time complexity increases with the increase in replicas
		- If one replica changes, they all will


Next, we have **Passive Replication**
- It has less transparency
	- If the failure occurs, then the response time is delayed
		- This is because we need to start the backup and give the response

### Other solutions
- In this case, the solutions presented are the known methods of replicating in distributed systems

However, for passive replication, we have *warm backups*
- This is when the backup server is alive, so we won't need to start up the backup when the primary fails.

We also have *hot-standy*
- Here the backup is also alive, and it is constantly updated about the state of the primary


## The Limitations

### Examples of when the solutions doesn't work

### Exercises from the group session

**What are the advantages of replication?**
- The main advantages of replication is that it gives us better performance and better availability
	- This is because the servers has replicas of data and objects, that can be sent to the clients when needed.
	- This makes the resourses more available, and also faster to access
- Another advantage is the fault tolerance
	- If a node or service fails, it can be handled by the replicas



**What are the different mechanisms to propogate updates between replica?**
- The two different ways are pull-based and push-based

- Push based is when a replica sends, or pushes, it updates to the replicas
- While pull based is when a replica requests an update from another replica

- We also have an hybrid approach
	- Here the replicas can recieve notifications about an update in a push based manner
	- Then the replicas pull the updates from the replica.


**What are the different replication schemes?**
- Here we have three different scheemes we've been introduced to

- The first one is active replication, which has all the replications reply to a clients requests
- Then theres passive, which has a primary replication that manages the requests from the client. and sends the updates to the rest of the replicas

- The last one is quorum based
	- This is when a set of replicas are designates as a weite quorum, and a set of replicas are designated as a read qourum
	- Clients send request to write qourum, and receive reply from read qourum
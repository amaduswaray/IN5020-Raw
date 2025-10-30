# Peer-to-Peer Systems
*Created:* 22-11-2022 15:09
[Lecture Slides]()
**Type:** #Exams

[[Haakon - P2P]]

---

## The motivation

## The main problem and challenge

## The solution studied in the course

## Reason about the solution

###  Advantages

### Disadvantages

### Other solutions

## The Limitations

### Examples of when the solutions doesn't work

# Last minute ditch

A peer to peer system is one of the architectual models of DS

the idea here is that we have nodes in a network. These nodes both work as clients and server, which means that they can request resources, as well as responding with resources

The main motivation is to solve the bottleneck we must pay when we have a centralized design
- Like with a server

The goals here is to have the resources in the system distributed across  the  nodes, an that some nodes can reach other nodes
- We must route in order to get these resources
- The resourcrs hare identified by GUID


P2P also have a set with functional and non functional requirements:

**Functional requirements**
- Make it possible to locate and comunicate with all available resources

**Non functional**
- Global mscalability
- Coping with churn



**Routing overlay**
- This is is an application-level algoruthm that locates nodes and stored data objects

Every node and object receives a 128 bit GUID, with this guid we can route



#### Questions:

**What is the key problem in P2P**
- The key problems are:
	- Placement of data objects across many hosts
	- Lookup of data objects
	- Challenges:
		- Naming
		- Routing table
		- Handlig the node churn

**Discuss the functional and non functional requirements for P2P middleware?**

Functional:
- Locare and communicate with nodes
- add or remove nodes/resources
- Simple API for the resources


Non-Functional
- Scalability
- load balancing
- optimization of local interactions
- Handling node churn
- Secuity, anontmity

# Object-Based Distributed systems
*Created:* 19-11-2022 16:35
[Lecture Slides](https://www.uio.no/studier/emner/matnat/ifi/IN5020/h22/pensumliste/2022-09-05-distributedobjects.pdf)
[More links](https://research.iaun.ac.ir/pd/faramarz_safiold/pdfs/HomeWork_3403.pdf)
**Type:** #Exams

[[Oscar- Object-based]]


---

## The Main idea:

The main idea of object-based distributed systems is the notion that an object plays a key role in establishing distribution transparency. In principle, everything is treated as an object!

This is a key concept. The clients are offered services and resources from objects that they can invoke.
	- A good example of such a transaction is a client receiving a method/or an object fro a server.
		- The client can invoke that method, and the method would run on the server, however, it will be processed by the client.

An important concept to understand is then the concept of *Distributed Objects*

**Distributed Objects:**
- Distributed objects are simply the objects distributed across the systems, and the objects that get their methods invoked.

- They are an important paradigm because it's relatively easy to hide distribution aspects behind an object's *interface*
	- Meaning the methods that are set to be invoked can easily be pre-defined, or defined in a way that makes it easier for distribution
	- The methods are made available through these interfaces

* An important thing to understand is that there is no "legal" way a process can access or manipulate the state of an object, other than invoking the methods made available to it via the object's interface

* It is key to understand the *separation* between the *interfaces*, and the *object* that are implementing these interfaces
	* This is very crucial for distributed systems
* A strict separation allows us to place an interface on one machine,
	* While the object itself resides on another machine
	* An example of this is from Assignment 1 in this course, where the client could retrieve a stub, and invoke methods from the interface
		* However, the object that implemented the interface was on the server side.


Here is a simple drawing of how we can look at distributed objects:
	![[Pasted image 20221119170925.png]]
- Here we can see a *Client machine*, as well as a *server machine*
	- They each host the client, and the server
	- The *Client* has access to an implementation of the interface(which is the same interface that the object in the server has)
		- This is called the proxy
		- The client then proceeds to invoke that method, and the Proxy will communicate that to the server machine
			- The *Proxy* is simply the client-side stub
	-  The *Server* has the object that has implemented the interface
	- As well as the skeleton(server-side stub), which receives the invocation from the proxy, and then proceeds to invoke the methods on the object


*Characteristics of the distributed objects:*
- A characteristic of most distributed objects is that their *State is not distributed*
	- It resides on a single machine
		- However, in a general distributed object, the state may reside physically across multiple machines
		- But this distribution is also hidden from the clients behind the interfaces.

**Last notes of the general idea**
The end notes are as follows:

- Distributed objects have a *remote interface* for controlling access to its methods and attributes
	- This *remote interface* is accessed from other objects in other processes located on the same or other machines
	- They are also declared via IDL(*interface definition language*)

- Invoking a method from a remote object is called *Remote method invocation*(RMI)
	- This is a call from an object in one process to an object in a nother process
		- Again being on the same or separate machines


## The motivation

With the main idea of how an Object-Based distributed system works, and how distributed objects operate, we can get into *the motivation*.

**Ideally:** The motivation  is simply to make a remote call loom as a *local call*

**Local call**
- *Local procedure calls* are basically procedure calls that operate on a local client-server architecture
	- This means that the invocation is done locally on a singular machine


So with *object-based* distributed systems, we wish to make the *remote procedure calls* look like *local procedure calls*.
- Or in other words, achieving access transparency
	- And the distributed objects play a key role in this


## The main problem and challenge

After discussing the motivation, we can see that the main problem resides in the Local Procedure Call, and the limitation it has for distributed systems.
- For example, it being run on a single machine


Many distributed systems are based on an explicit *message exchange between processes*

**The main challenge**
- With that being said, I would assume that the main challenge, or the problem we are solving is this message exchange between the processes
- There are many ways of doing this, and the first method introduced is the Object-based version*

The *main idea* is explained above, however, it solves this.

## The solution studied in the course

The main solution to this problem is *object-based* distributed systems.

The *Main idea* is that we have distributed ojects that has implemented an interface.
- These interfaces are accessible to different machines, and they can invoke the methods of the object through it.

In this course, we've looked at two different frameworks that implement an object-based distributed system, *CORBA* and *Java RMI*
- These are two *Middleware services*

Before looking at these frameworks, we can look at how the solution works.

We've already explained *Distributed objects*, but there are two more concepts that are essential to understand for this solution
1. Remote Method Invocation
2. Object Server


#### Remote Method Invocation(RMI)

**The basic Idea**
- The basic idea of RMI is to be able to invoke a method of an object in one process, from another process
	- These processes can be on the same or separate machines
- The fact that it's done from different processes is the thing that makes it *remote*

**The procedure**
RMI has a simple procedure which is as follows:

1. A client can *request the execution* of a method of a distributed, remote object
2. Remote methods are *invoked by sending a message* to the remote object
3. The remote object is identified and located using the *remote object reference*(ROR)
4. Clients must be able to *handle exceptions* that the method can raise.



**The Implementation:**
When implementing RMI, we should be able to do three main tasks

1. *Interface processing*
	1. This means that we should be able to integrate the mechanisms of RMI into the programming language we're using
2. *Communication*
	1. There should be a way to exchange messages
	2. A request-reply protocol that gives us a reply when given a request
3. *Object location, binding, and activation*
	1. We should be able to locate the server that hosts the remote object
	2. We should also be able to bind to that server
	3. Lastly we should be able to activate an object implementation of the interface



##### The architecture and roles:

When talking about the RMI architecture and roles, we simply mean the components, and what they do.

We can start by looking at the *RMI Interface processing:*

![[Pasted image 20221119185251.png]]
- Here we can see the components that the Server and the Client has
- The most important components are the *proxy* and the *skeleton*


**Client proxy**

Every client has a local *proxy* object for each remote object
- The proxy also holds the *remote object reference*, and its a stand in for the remote object

The client proxy also has the same interface as the remote object.
- So when the client invokes the method on the proxy, the proxy can communicate this to the server(which hosts the remote object)

The proxy is the part that transmits *request-messages* to the server and receives *response messages
- It performs *marshalling* of requests and *unmarshalling* of responses


**Dispatcher**

This is a component that is located within the *server*
- A server has one dispatcher for each class representing a remote object.

The dispatcher simply receives *request-messages* and uses the *method id* in the message to select the correct method in the *skeleton*
- It passes on the message so that the skeleton invokes the correct message on the remote object.

**Skeleton**

Each class that represents a *remote object* has a skeleton that provides the methods of the remote interface.
- It also unmarshals the arguments in the request message
- 
- and invokes the corresponding method in the remote object






#### Object Server

The object server is simply the *server* and it is designed to *host* all the distributed objects
- As well as providing the means to *invoke local* objects, based on requests from remote clients


*Object invocation* simply means that the object server needs to know which *code* to execute, which *data* it should operate, and whether it should start *a separate thread* to take care of the invocation.


**Activation Policies**

The object server has a couple of *activation policies*

- **Transient objects**
	- This is a policy that sauce that the server will create an object at the first invocation request, ad then it will destroy the object when no clients are bount to it anymore
		- Advantage: The object only uses the server's resources it really needs
		- Drawbacks: It takes time to make an invocation
			- Because an object has to be created first
	- An *alternative* policy is creating all transient objects during server initialization, at the const of consuming resources even when no client uses the object


* **Data and Code Sharing**
	* This policy says that the object server should not share code or data, for example for security reasons

- **Policies with respect to threading**
	- Single thread
	- Several threads, one for each of its objects
		- How to assign threads to objects and requests? One thread per object? One per request?


**Object Adapter/Wrapper**

## CORBA
here it is important to know about the orb(Object request broker)
- This is the part that has the idl and repositories to manage systems across of languages

## Reason about the solution

###  Advantages

The advantages of object-based distributed systems is as follows:

- Everything is considered an object
	- So everything can run using object-oriented principles

- The things which are considered as objects have a fixed state of properties
	- The properties remain unchanged for the objects(transparency)

- The entire system is considered a collection of objects in which different things which are considered as objects constitute the entire system

- Every object in the system is treated as an abstract entity

- One of the activation policies was *transient objects*, which had the advantage that an object uses the server's resources it really needs.
	- So it won't be wasteful of resources

### Disadvantages
...

### Other solutions
The other solution in this case would be the other version of distributed systems.

This includes *component-based-* and *we-based*

## The Limitations
- Managing requests

Object-oriented Middleware also has the following issues:
- *Implicit dependencies:*
	- This means that it's not clear what dependencies an object have on other objects
- *Interaction with the middleware*
	- Many low-level details
- *Lack of separation of distributed concerns*
	- Security, transactions, coordination etc
- *No support for deployment

For example in CORBA and Java-RMI:
- How do we deploy the components of my application?
- Which services will be available on a given host?
- Who activates my objects?
- Who manages the life-cycle of my objects?

## Questions from the group session:

**What is the purpose of stub in the Remote Procedural call(RPC) paradigm?**

- The stub is a component that is located in both the server and client
	- Or as we should say, the different processes

- The stub's primary role is to marshal and unmarshal the different request and replies for the server and the client
- Its the main comoponent that takes care of the communication between the client and the server

**Why do we need an Interface Definition Language(IDL)?**
- The interrface is what allows us to access the methods of the remote object
	- A key aspect is to be able to access an remote object, independent of the programming language

- So having a interface definition language allows us to communicate between servers and clients in different languages.

Some common IDLs:
- OMG IDL - used in cobra
- Apache thrift - developed at facebook
- Protocol buffer - Google's IDL

**What are the similarities between RPC and RMI?**
- **Similarities:**
	- Both support programming interfaces
	- Both typically constructed on top of request-reply protocols
	- Both offer a similar level of transparency

- **Differences:**
	- RMI takes advantage of object-oriented programming
	- RMI enables richer parameter semantics
	- 


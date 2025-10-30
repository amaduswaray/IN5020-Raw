# Mobile and Ubiquitous Computing
*Created:* 22-11-2022 16:20
[Lecture Slides]()
**Type:** #Exams

[[Haakon - Mobile]]
[[Theo - Mobile]]

[Article](https://www.ekascloud.com/our-blog/what-is-mobile-computing-ubiquitous-computing-and-pervasive-computing/2957)


---

## The main idea

The main idea of mobile and ubiquitous computing that we want to take advantage of that we have computers every were.
- We have all these mobile devices, and everything is connected
- We want these computers to interact, and be in use at all time



## The motivation

The motivation for this comes from the term ubiquitous. We wish for computers to be everywhere, and we want them to interact with each other.


Here are some fields and subfields:
- Mobile computing
- Ubiquitous computing
- Wearable computing
- Context-aware computing


## The main problem and challenge

The main problem with mobile and ubiquitous computing is found in *volatile systems*. 
- This is a common systm model for modile and ubiquitous computong
- Changes and failures are considered common rather than exceptional
- Forms of volatility
	- *Failures* of devices and communication links
	- *Changes* in the characteristics of communication such as bandwidth
	- The *creation and destruction of associations* - logical communication relations - between software components resident on the devices

The course doesn't necessarily describe solutions to this problem, as its a part of ubiquitous systems.
- Rather, we take a look at modeling elements which uses the volatile system model



## The solution studied in the course

The solutions studied in this course are as follows:
- Smart spaces
- Device model
- Volatile connectivity
- Spontaneous interoperation

These are all examples of modeling elements


### Smart spaces

Smart spaces are *environments* within where volatile systems subsist.
- It is basically a physical room with embended servics
	- The services are provided only, or principally within that space

- Movements or "apperance" or "disappearance" in a smart space:
	- Physical mobility
	- Logical mobility
	- Service/device appearance
	- Service/device disappearancr

An example of this is a smart home system.
- Another example is a virtual assistant(like alexa)

### Device model
The idea of the device models is that we have indivudual devices, that are able to interact with each other.

The pros and cons come from the pros and cons of the devices.

- Limited energy
	- Devices typically use batteries, an they require energy-preserving algorithms

- Resource constrains
	- Devices are relative resource poor(CPU, Memory,..)
	- It causes an algorithmic challenge

- Sensors and actuators
	- This is required to make a device context-aware

- Examples:
	- Motes
	- Smart phones

![[Pasted image 20221127192842.png]]

### Volatile Connectivity

This concept is simply the variation between different technologies(bluetooth, wifi, etc)
- Bandwitdh, latency
- Energy costs
- FInancial costs to communicate.

*Disconnection* is more likely in wireless networks
- It requires multi-hop routing

It also has variable bandwidth and latency
- Packet loss to due weak signals
- Signal strength varies
- Difficult to determine timeout values in higher layer protocols due to varying conditions

### Spontaneous interoperation

In volatile systems, components routinely change the set of componetns they communicate with.
- They take atvantage of the possibility to communicate with local componetns in a smart space or a device may want to offer services to clients in its local environment


- **Association:** A logical relationship formed when at least one of a given pair of components comminicates with the other over some well-defined period of time

- **Interoperation:** Interaction during an association

- **Spontaneous interoperation:** Interoperation that is not planned or designed in

![[Pasted image 20221127195808.png]]


### Entering a smart space

A *requirement* for when a device appears in a smart space is that the device has to bootstrap itself
- This means that it establishes associations between the components on the device and the services in the smart space


This causes a problem called the **association problem:**
- This problem is simply about which components in  the space that the device should interoperate
- How do we constrain theb scope to the services in the smart space
- We have something called the *boundady principle*:
	- Smart spaces need to have system boundaries that correspond accurately to meaningful spaces as they are normally defined

### Discovery services

A discovery service is a service that is used to register and look up services in a smart space

**Requirements to discovery services for a smart space**
- Service attributes is determined at runtime(this is hard)
- Service discovery must be possible in a smart space without pre-existing infrastructore to host a service discovery service
- Registered services may spontaneously disappear
- The protocols used for accessing the directory need to be sensitive to the energy and bandwidth they consume

Interface:

![[Pasted image 20221127202804.png]]


**Design choices**
- One design choice to make is wherer to have a *server* or *serverless* directory

Directory server:
- In this case, the clients issue a multicast-request to locate the server
	- Not all smart spaces have facilities for the server implementations

Serverless discovery:
- In this case the participating devices collaborate to implement a distributed discovery servicr
- Here we have two models
	- **Push model:**
		- Servers multicst their descriptions regularly, and clients run their queries against them
	- **Pull model**
		- The clients multicass their requests and devices prividing matching services, respond
	- Both approaches are relatively resource demanding in their pure form


### Interoperation

This part tackles the question: How can components that want to assiciate determine what protocol they can use to communicate


The main problem is *incompatibility between software interfaces*

In this course we have two approaches:
- Adapt an interface to each other(*interface adaption*)
	- This is difficult however
- Constrain interfaces to be identical in syntax across as wide a class of components possible
	- Example: unix pipes
	- Example: the set of methods defined in HTTP
	- Such systems are called *data oriented*


#### Data-oriented programming models

Here are some examples of data oriented programming models that have been used for volatile systems:
- Event systems(pub/sub)
- Tuple spaces
- Direct device interoperation



##### Principle of publish-subscribe
![[Pasted image 20221127204918.png]]

##### Example of tuple space: JavaSpaces

![[Pasted image 20221127205219.png]]


### Integration with the physical world
- RFID
- WSNS



## Reason about the solution

###  Advantages

### Disadvantages

### Other solutions

## The Limitations

### Examples of when the solutions doesn't work


## Exercices from group session

**What is a volatile system? List the main types of changes that occur in a ubiquious system**
- A volatile system is a system wher changes are considered common, rather than exceptional

Changes that occur:
- devices may fail
- Users may bring devices in and out of the system
- the state of the connectivity may change


**What is a discovery service and describe the two ways of implementing a discovery service**
- A discovery service is a service that is used to lookup services in the system
- The two ways are server and serveless, where server has a server that looks up
- While serverless uses the devices in order to find the services in the system
	- The devices collaborate


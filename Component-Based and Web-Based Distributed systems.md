# Component-Based and Web-Based Distributed systems
*Created:* 20-11-2022 15:40
[Lecture Slides](https://www.uio.no/studier/emner/matnat/ifi/IN5020/h22/pensumliste/2022-09-12-componentsandws.pdf)
[Component-Based Article](https://link.springer.com/content/pdf/10.1007/978-3-642-35864-7_8.pdf)
[Web-Based slides](https://research.iaun.ac.ir/pd/faramarz_safiold/pdfs/HomeWork_3253)
**Type:** #Exams

---

*For this section, we'll have to distinguish between component-based and web-based*

## The Main idea

### Component-Based

The Main idea of a *component-based* distributed system that our software system consists of components.
- These components are meant to be *re-used*, rather than being objects that are meant to re-invent the wheel.

In order to fully understand this concept, we must understand what a *component* is.

**Component:**

A component is si
mply a part of anything that is made:
- This could be an object
- Software
- etc.

In our context, our components are a part of a *System*.
- This means that we can consider the following as a component of a software system:
	- Instructions
	- Sub-routines
	- Procedures
	- tasks
	- Modules
	- Object
	- Classes
	- Software packages
	- Processes
	- Sub-systems
	- And more

### Web-Based
The main idea of web-based systems is a simple request-respons protocol
- The Client requests from a web-server
- And the web server response

This request-response is done via a Hypertrext Transfer Protocol(HTTP)



## The motivation

### Component-Based

For component-based distributed systems, we are introduced to *three main goals*:
- *Conquering Complexity*
	- This means the increase in software size
- *Managing change*
- *Software reuse*

To put this in a more direct way, we can say that the *Component based approach* is designed to construct a software system that uses reusable software components.
- The components must *interact* with each other in a system architecture.
- The interaction between these independent components, to achieve their goal is based on these some  properties:
	- Specified services
	- Fully exploit context dependencies
	- Interactive interfaces
	- Independent deployment
	- Communication protocols




### Web-Based
...
## The main problem and challenge

### Component-based
*Distributed applications* require components of the same of different applications on different machines in order to interact.
- Especially when the client and component reside on different machines

Generally, the main problem and challenge is the middleware at which these systems are distributing their objects.
- This is mostly the same for most distributed systems, where we wish to achieve:
	- Transparency
	- And more



### Web-based

The way web-based solves this is by using *Web services.*

Before we go into that, we must first understand the concept of *URIs(Uniform Resource Identifier*


##### URI

A URI is simply a string of characters that are used to identify a resource on a computer network.
- We have two versions, *URL* and *URN*

**URL**
- The URL is the simplest form of URI
	- It is based on DNS names
	- It is also partly location-dependent

**URN**
- The URN stands for Uniform Resource names, and it is location independent
	- However, they are more prone to name clashes
	- They are also dependent on Directory Service




##### Web services

Web services are simply services on the web

- They allow an application-specific client to communicatr with a service over a functionality-specifiv API
- They also allow a client program in an organisatio to communicate with a server program in another



## The solution studied in the course

## Component-based

One of the solutions studied in this course is *Component-based* distributed systems

Component-based distributed systems has *three basic design systems*.

The *first* one is the **Component Model:**

- The *Component model* is the basic model of how this system is designed

- We can start off with the *interface:*
	- The interface consists of a set of *provided methods*
	- As well as the *Events*
- The components implements this interface

- Then we can proceed to the *Component*
	- This consists of the:
		- *Provided methods*
		- *Events*
			- Which are implemented from the interface
	- As well as:
		- *Required methods*
		- *propeeties*

A drawn model can look like this:
![[Pasted image 20221120164700.png]]

The binding of the provided and required interfaces reflects the direction of method calls(and not the direction of data flow)
- The required interface is a set of method calls a component potentially may issue

When the binding can be made across address spaces and computers, then it means he have *support for distribution*


The *second* design concept is **Connection Models and Composition**:

- This concept *integrates* componetns to generate a *new componrnt* with pre-defined composition operatiors

- Composition is the fundamental methid for construction, extension and reuse of components.

An **Important note** is that the way components *innherite elements from another component* is note quite the same as *innheretance* in object-oriented models
- The main difference is that for components, we have 2 ways we can inherit.
	- *Method-based*
		- This is the composition of componets, and it innherits is methods
	- *Event based*
		- Thus is when the component innherits ts events(as the methods)



The *third* concept is **Deployment Models**:
- This is simply the process and activities for component installation and any necessary configuration
	- For example, EJB produces a XML-based descriptor


Here are some features you must have when **Designign a Component Platform:**

- A *Component platform* must have:
	- The underlying foundation to construct, assemble, deploy and manage componrnts
	- In addition it has to define the rules for deployement, composition and activation of components
- In order to deploy components, the component platform must have a standardized archive format that packages component code and meta-data

- The *three design concepts* must also be a part of the platform
	- Component model, connection model, and deployment model

	Lastly, the component platform is designed as a set of contractually specified interfaces
	- *Contracts* agreed between components and a component platform
		- The platform has contractsd as the key design element

**What is  a contract?**
- A contract is a set of *provided interfaces*, and a set of *required interfaces*
	- Provided interfaces are simply provided interfaces, where *some* might be required to be implemented by the platform
	- Required interfaces *must* be offored by other componets available on the platform.

#### Component-based Middleware

The component-based middleware has a goal to realize *implicit middleware*

**Implicit middleware:**
- This is a middleware that has better support for "seperation of concerns"
- The basic idea here is that we want to change the services offered by the middleware, without having to change the application code
- This gets seperated by having an API for the different services, which is requested from the *request interceptor*

![[Pasted image 20221120173210.png]]

The Component based middleware has the distributed components, plus a *container*

**Container**
- A container is a frame that holds everything
	- This includes the APIs and the services
		- Such as life cycle management, system services, security
- The container is also responsible for dynamic deployment and activation of new components,



#### The solution quickly summarized
To conclude this, component-based systems attempt to gain reusability, manage change, as well as conquering complexity by introducing these components which are held within a platform.

This platform has the required and provided interfaces in which the components are implemented, allowing us to reuse components, or create new ones based on old  concepts(components)




## Reason about the solution

###  Advantages

#### Component-based
For component-based distributed systems, we are able to achieve *high-level* reuse of the components
- Making them available for more systems

In addition to this, it has more support for high-level services, such as security and transactions.
- This is because of the middleware which separates the application code from these services.
	- We're able to access the services without having to change the application code

### Disadvantages

#### Component-based
....


### Other solutions

The other solutions again would be the other distributed system models, like object-based.

## The Limitations

### Component-based
...

### Examples of when the solutions don't work


### Questions from the group session

**What is the issue with object oriented middleware**
- Implicit dependencies
	- The behaviour of the objecs are hidden from the clients
- Interaction with low level
- Lack of seperation of distributed concerns
- No support for deployment

**What is a container and why do we need it?**
The container holds one or more components, and the components deal with the application logic

The cointainers help with the non functial properties by handling the distribudet system aspects


**What is the difference between URL and URN?**
URL is a uniform reasource locator, and it is a type of URI.
- This includes the location of the resource it identifies


URN is uniform resource name, and it is location independend

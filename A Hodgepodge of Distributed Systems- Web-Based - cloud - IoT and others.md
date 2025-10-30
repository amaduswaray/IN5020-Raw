# A Hodgepodge of Distributed Systems- Web-Based - cloud - IoT and others
*Created:* 22-11-2022 13:34
[Lecture Slides](https://www.uio.no/studier/emner/matnat/ifi/IN5020/h22/pensumliste/web-applications.pdf)
**Type:** #Exams

[[Theo - Hedgepodge]]


---

## The main idea
The main idea of this part is to learn about the different collections of applied distributed systems.

This part attempts to talk about web-based systems, cloud systems, IoT systems, and others.

## The motivation

Since these are examples of applied distributed systems, and ifrastructure, the motivation would be the geneeral motivation of distributed systems which is:
- Resource sharing
- Distribution transparency
- openess
- Scalability
- and more

The way the different systems do this, is what we'll get into here.


## Web Based Systems

We have two main flavors of web based systems which are:
- Browser server WWW application
	- This is geared towards human interaction, and is not suitable for automation

- Web service middleware
	- This is a generic extension of the WWW application
	- The web servers announce and provicde servocrs
	- The server can be a client of another service

The **Commnicating entities** are as follows:
- Client
- Proxy
- Web server

![[Pasted image 20221128115812.png]]

The proxy in this case has the following functions:
- Protocol translation and conversion
- Acting as a firewall
- Filtering requests and responses
- Logging
- Compression
- Caching

When it comes to the client side caching, then its not as effective for dynamic contents. However, we have these methods for the client side caching in the proxy:
- Hierarchical proxy caching
- Cooperative proxy caching


**Hirericica proxy caching**
- The idea here is that the proxies in the systems are devided into some hirachical order
	- The client asks the first proxy, the data is not there, then the proxy asks the next proxy
	- If its not in the proxies, then we forward the request to the web server

![[Pasted image 20221128122914.png]]
- Hierarchical is commonly deployed troughout the world
- It reduces latency and traffic for popular documents
- It increases latency for othe rdocuments
- Higher level proxies require a lot of storage space



**Cooperative proxy caching**
- The idea here is that the client requests from a procy
	- If its not there, then the proxy asks all of its neighbouring proxues
	- If its not there, then we forward the request to the web server

![[Pasted image 20221128123226.png]]

- This one is deployed on a per-organization basis
- It can also be combined with hierarchical caches

### Simple server-side backend
![[Pasted image 20221128125235.png]]
- The idea here is that the client sends a request to the proxy
- And we also have a request dispatcher which gets the request from the proxy
- This dispatcher sends the requests to the web server

### Content distribution network(CDN)
- This is the concept of the placement of data/object replicas

- The CDN also has consistency enforcement
- Lastly it redirects the requests of clients




## Cloud computing
- The definition of cloud is simply pay-per-use services that offer on-demand computation, network and storage capacity

In this course we also have three classes of cloud:
- Infrastructure as a Service
- Plattform as a service
- Software as a service

![[Pasted image 20221128131349.png]]


#### IaaS:
- Infrastructure as a service offer virtualized sresoirces(computation, storage, and communication) on demand
- We have several choices of OS and a customzed software stack
- For example amazon EC2 offers Virtual machines with a software stack customizable like an ordinary server


#### PaaS:
- Platforms as a service offer an environment to create and deploy applications
- There is no need to know low level technical configuration, like the number of priocrssors or amount of memory
- It also offors multple programming models and specialized services, like for example data acces and authentication

#### SaaS
- Software as a service applications reside on top of the cloud stack
- It is accessed by end users through web portals
- Desktop apps such as word processing as a service in the web


### Characteristics:

There are 5 essential chaacteristics of clouds

- **On demand self service**
	- This means that the consumers expet on demand, nearly instant and unilateral access to resource

- **Elaaticity**
	- The users expect clouds to rapidly provide resources in any quantity at any time

- **Resource pooling**
	- The physical and virtyal resources are dynamically assigned and reasigned according to consumer demand


- **Measured Service**
	- Measuring the usage of cloud resources for each individual consumer through its metering capabilities

- **Broad network access**
	- Supporting a range of devices, transport protocols, interfacrs and security technologies for accrssing cloud services


## Internet of Things

The definition of IoT is that the worldwide network of interconnected objects are uniquely addressable based in standart communication protocols

#### Characteristics of IoT

- **Interoperable communication protocols**
	- IoT devices support a number of interoperable communication protocols, aand they communicate with other devices

- **Unique identity**
	- Each IoT device has a unice identity and a unique identifier

- **Integrated into information Network**
	- IoT devices are integrated into the information network to communicate ad exchange data with other devices and systems

- **Self adapting**
	- The capability to dynamically adapt with the changing contexts: Operating conditions, iusers contexts, or sensed environment

#### Physical design of IoT
This simpy refers to the physical devices in IOt, such as wearable sensors, smart watches, cars, etc


### Protocols
![[Pasted image 20221128133409.png]]


### Logical design of IoT

- **IoT functional Blocks**
	- They provide the system with the capabilities for identification, sensing, actuation, communication, services, management, security, application

- **IoT Communication Models**
	- Request-response, publish/subscribe, push-pull, exclusive pair

- **IoT Communication APIs**
	- REST - based communication APIs
	- WebSocket - based Communication APIs


### Main components of IoT

- **Device**
	- The device is used for allowing identification, remote sensing, actuating and remote monitoring capabilities

- **Resource**
	- These are software components on the IoT device for accesing, processing and storing sensor information, or controlling actuators connected to the device

- **Controller Service**
	- Ths sends the data from the device to the webb service
	- It receives commands from the application controlling the device

- **Database**
	- Either local or in the cloud to store IoT-generated data


- **Web Service**
	- This serves as a link between the IoT device, application, database and analysis components

- **Analysis component**
	- This has the role of analyzinf IoT data and generating results

- **Application**
	- This is an interfacce between users and the IoT system to control and monitor its various aspects






## The main problem and challenge

## The solution studied in the course

## Reason about the solution

###  Advantages

### Disadvantages

### Other solutions

## The Limitations

### Examples of when the solutions doesn't work

## Exercises from the group session

# Distributed Multimedia Systems
*Created:* 22-11-2022 15:11
[Lecture Slides]()
**Type:** #Exams
**Level:** #Low
[DMS-Article](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=611116)

[[Theo - Multimedia]]


---

## The Main idea

A distributed multimedia system is simply an integrated *communication*, *computing*, and *information* system that enables the processing, management, delivery and presentation of *synchronized* multimedia information with quality-of-service guarantees.


The multimedia information may include *discrete* media data, such as:
- Text
- data
- Images

It may also include *continuous* media data, such as:
- Video
- Audio

The focus of this course is the **continuous media data**



## The motivation

A distributed multimedia system has the ability to *enhance human communications* by exploiting both visual and aural senses.

It also provides a very good *flexibility* in both work and entertainment.
- It allows one to collaborate and communicates with remote participants
- View movies on demand
- Access on-line digital libraries from the desktop, and so forth.

So simply put, we can say that the main goal of a distributed multimedia system is to share these multimedia systems across users.
- And we wish to do this in a good way.


## The main problem and challenge

The main problem and challenge come from the *requirements* of a DMS(distributed multimedia system), and how we wish to implement those.

So to start off, we can talk about these requirements.

### The requirements:

The key requirements are simply that our DMS needs a good way to *represent* the media in distributed systems
- We also need a good way of *synchronizing* the media
- Lastly, we need to specify and dynamically change the *quality of service* of the transmission of continuous media.


#### Represent
- When talking about representing the data, then we are mainly looking at the *programming models*, as well as the *representation*

The question then becomes, what are these **programming models?**
- The programming model is simply the model we wish to use when programming the system
	- Examples of this is RMI: Request - Response model
	- The other example is *Stream*
		- This is where a continuous amount of data units gets transferred
			- This can not be interrupted
			- Includes some timing constraints between the data units


The next question is then what is **Representation?**
- This simply says that the *temporal relationship* between data items of the stream must be preserved
- Examples
	- *Audio* has a built-up series of audio samples representing amplitudes
		- These series must be played back at the same rate as it was sampled
	- *Motion* is built up of a series of images
		- These must be displayed at a uniform spacing in time


#### Quality of service

This requirement is simply that the quality of the service provided must be preserved, or at least the same amongst users.
- An example is that if something is streaming live, it wont be far behind(no delay)
- Or for example streaming a movie without any interruptions


#### Syncronyzation:

This requirement is simply that the media that is being distributed should be synchronized amongst the users/clients.
- An example here is that if two people are streaming the same movie, the same movie should be displayed
- Another example is with the live stream, a user should not be far ahead of another user






## The solution studied in the course

This course introduces some solutions to these requirements. And an important requirement is synchronization.

### Synchronization

Synchronization comes in many different forms:

- **Intra media**
	- This is when we maintain a uniform time spacing of a single continious media stream

- **Inter media**
	- This is when we have syncrhonization between several stream
		- For example lip synchronization between video and audio streams
		- Synch of video and text streams(subtitles)

- **Distributed State**
	- If a user stops a video operation, then it should be observed by all within 500ms

- **External**
	-  This is a Synchronization of time-based streams with data in other formats
		- For example in conferencing and cooperative applications:
			- Animations
			- Slides
			- Whiteboards
			- Shared documents
			- and more


The *synchronization mechanisms* can also be distributed
- The receiving side of a complex stream needs to know how to do the synchronization
- A common practice is to *multiplex substreams* into one stream when it is a single source
- Synchronizing independent substreams at receiving side can be extremely difficult as delay may very unpredictably between different channels.


#### Synchronization Mechanisms

In the course we get introduced to two principles of synchronization mechanisms:
- The principle of Explicit synchronization
- The principle synchronization as supported by high-level interfaces

**Explicit synchronization
- In this principle, the application is the part that has an explicit procedure that reads the incoming stream and synchronizes the audio and video data units

![[Pasted image 20221124140350.png]]


**Syncrhonization by high level interfaces**
- In this principle, the incoming stream gets handled by a middleware layer
- The multimedia control and the synchronization is a part of the middleware

![[Pasted image 20221124140716.png]]






Another important requirement would be the representation.

### Representation

The representation part is mentioned in the challenges, however a quick overview is as follows

Representation is how we want to represent the media. 
For continuous media we often have a built-up series of either audio
samples(audio) or images(frames)




Lastly, we have the most important requirement, which is the Quality of service.

### Quality of Service

The quality of service is a non-functional specification that ells us how the function should preform.

When talking about the functions, these are derived from the IDL(interface definition language).
- The IDL is a functional specification that tells us what can or should be done

You can look at the quality of service as an abstract specification  of the non-functional requirements to a service


The QoS management is the *monitoring* and *control* of a system to ensure that it fulfills the required QoS:

The **QoS Management** is an essential part due to the fact that there are resources that need to be managed in a DMS.

**Question of resource management**
- The QoS guarantees that recources are allocated ans schedualed to multimedia applications under timeliness requirements
- There is a need for a QoS-driven resource management when resources are shared between several applications and some of these have deadlines
- The resourcer management are mechanisms that ensures that such guarentees are met


**QoS Management**
QoS aware applications  require QoS management.
This is simply a set of these features:
- QoS Specification
- QoS parameter translation and distribution
- QoS negotiation
- Admission control/reservation
- QoS monitoring
- QoS renegotiation/resource adaptation/QoS adaptation
- Resource deallocation

The QoS management relies on the QoS models.
- This is mainly for describing QoS requirements and QoS parameters


The QoS also has models for **Streaming media.**
- This is usualy expressed as a set of QoS dimensions and categories


A **QoS dimension** is an aspect of the QoS that can be measured on a stream.
- For example delay, throughput, ..


A **QoS category** is a group of QoS dimensions that represents a type of user of application requirements.
- An example is QML
```Java
type Performance = contract {
	delay: decreasing numeric msec;
	throughput: increasing numeric mb/sec;
}:
```


**QoS Categories for streaming**

| QoS Categories | Examples of QoS-dimensions for stream interaction |
| -------------- | ------------------------------------------------- |
| Timeliness     | End-to-end delay, max allowed jitter              |
| Volume         | Observed throughput as frames per second          |
| Reliability    | % frame loss, bit error per frame                 |
|                |                                                   |


The next step for a **QoS-driven Resource managemnet** is as follows:
- The translation of application-level QoS requirements to lower level resources needs to be communicated to **resource managers**

- **Resource manager**
	- The resource manager is the part that performs the admission control and scheduling
	- It schedules the multimedia tasks such that the resources are available when there is a need for them

- **Resources**
	- A resource could be anything such as:
		- CPU
		- Network adapter
		- buffer
		- communication bandwodth
		- dis
		- and more
		- These are what we called shared resources
	- Exclusive resources are as follows:
		- Camera
		- Speaker
		- Special hardware units


Another important part of the QoS is the **Negotiation and admission control:**
- The negotiation and admission control ensures that guarantees can be met

The structure is like this

![[Pasted image 20221124145540.png]]

Lets go further into the role of the **Admission control**:
- The QoS values must be mapped to resource requirements
- The admission test for:
	- Schedulabulity
		- This asks if the CPI slots can be assigned to tasks such that all tasks recieve sufficient slots
	- Buffer space
		- For example encoding/decoding, jitter removal, buffer.
	- Bandwidth
		- For example a MPEG1 stream with VCR quality generates about 1.5 Mbps
	- Availability/capabilities of devices.


Now that we know the role of the admission control, we can move on to the **Resource allocation strategies:**

- The resource allocation strategies are made according to the types of service we have.
	- Different services may have different policies

- The way we allocate can be deviden into three ways:
	- Pessimistic allocation
	- Optimistic allocation
	- No reservation


- **Pessimistic allocation**
	- This consideres the worst case when reserving resoiurces
	- However, it has a guerenteed deterministic quality of service
	- Lastly it has an under utilization of resourcrs

- **Optimistic allocation**
	- This consideres the average case when reserving resources
	- Statistically guarenteed quality of service
		- Because its based on averages and statistics

- **No reservation**
	- This just gives the best effort for managing resoures




#### Scheduling periodic tasks

In the end systems, we often have to manage the CPU.
- This simply means that we have to make the CPU available for all multimedia applications when needed
- It has real time requirements, which means that the os must use real time scheduling
- A observation we have is that time critival operations in multimedia applications are often periodic

- Some common assumptions are as follows:
	- Procesing of continous media data must occur in exat pre-determined, periodic intervals
	- Operations on these data occur again andf again, and must be completed by certain deadlines

- This causes a problem for scheduling.
	- This probles is the ability to find a feasable schedule that allows allt ime critical continous media tasks to reach their deadlines

With that we have introducd two algorithms for scheduling periodic tasks:
- Earliest deadline first(EDF)
- Rate Monotonic(RM)


- **Earliest deadline first**
	- The deadline is associated with each work item
	- The tasks with the earliest deadline have the highest priority
	- This algorithm is proven to be optimal for allocating a single resource based on timing criteria
	- It is also a dynamyc and optimal algoruthm
		- By arrival of a new task, we must calculate a new priority order

- **Rate monotonic**
	- The tasks with the shortest period have the highest priority
	- This algotithm is optimal for periodic tasks

- Deadline violations
	- This aborts tasks that can not reach their deadlines
	- Application specific handling by suitable language mechanisms








## Reason about the solution

###  Advantages

### Disadvantages

### Other solutions

## The Limitations

### Examples of when the solutions doesn't work


### Questions from the group session

**What is the difference between discrete media and continuous media?**
- Discrete is stable, like text and documents

Continous is flowing, like stream, like audio and and video


**What are the primary parameters in a Quality of Service Negotiation?**
- Bandwidht
	- At which rate the data flows through the multimedia system
- Latency
	- The time required for an individual data element to move through a stream from the source to the destination
- Loss rate:
	- The rate at which the data is dropped


**What is the difference between scaling and filtering?**

- Saling
	- This is performed at the source of the stream
	- A scaling system consists of monitor process at the taerget scaler process at the soiurce. The monitor wil send scale down message to the scaler if it observes delay

Filtering:
- It applies scaling at each relevant node on the path frim the source to the target


## Clients and Servers (Processing)

Dictionary:
- FSM: Finite State Machine
- Preemption: Preemption is the act of temporarily interrupting a task being carried out by a computer system with the intention of resuming the task at a later time. 
- IPC: Interprocess communication
- MMU: Memory Management Unit
- TLB: Translation Lookaside Buffer

Most distributed applications have a **client-server** architecture.
How does a client find a server?

1. Hardcoded
2. Program arguments
3. Configuration file
4. Via broadcast, multicast
5. Via naming server

### Client-side software for distribution transparency
- Besides the user interface and other application-related software, client software comprises components for achieving distribution transparency. Ideally, a client should not be aware that it is communicating with remote processes. In contrast, distribution is often less transparent to servers for reasons of performance and correctness.
- Access transparency is generally handled through the generation of a **client stub**.
- There are different ways to handle **location**, **migration**, and **relocation** transparency. Using a convenient **naming system** is crucial. In many cases, cooperation with client-side software is also important. For example, when a client is already bound to a server, the client can be directly informed when the server changes location.
- Distributed systems can implement **replication transparency** by means of client-side solutions. For example, imagine a distributed system with replicated servers. Such replication can be achieved by **forwarding a request to each replica**. Client-side software can transparently collect all responses and pass a single response to the client application.
- Regarding **failure transparency**, masking communication failures with a server is typically done through client middleware which can be configured to repeatedly attempt to connect to a server, or perhaps try another server after several attempts. There are even situations in which the client middleware returns data it had cached during a previous session.




### Concurrency

#### Overview

Multithreading is useful in the context of large applications. Such applications are often developed as a collection of cooperating programs, each to be executed by a separate process. Cooperation between programs is implemented by means of **interprocess communication (IPC)** mechanisms. For Unix systems, these mechanisms typically include (named) pipes, message queues, and shared memory segments.

Because IPC requires kernel intervention, a process will generally first have to switch from user mode to kernel mode. This requires changing the memory map in the MMU, as well as flushing the TLB. Within the kernel, a process **context switch** takes place.

Instead of using processes, an application can also be constructed such that different parts are executed by separate threads. Communication between those parts is entirely dealt with by using shared data. Thread switching can sometimes be done entirely in user space, although in some implementations, the kernel is aware of threads and schedules them. The effect can be a dramatic improvement in performance.

#### Thread Implementation

A **user-level thread** library has a number of advantages. 
First, it is cheap to create and destroy threads. Because all thread administration is kept in the user’s address space, the price of creating a thread is primarily determined by the cost for allocating memory to set up a thread stack. Analogously, destroying a thread mainly involves freeing memory for the stack, which is no longer used. Both operations are cheap.
A second advantage of user-level threads is that switching thread context can often be done in just a few instructions. Basically, only the values of the CPU registers need to be stored and subsequently reloaded with the previously stored values of the thread to which it is being switched.

A major drawback of user-level threads comes from deploying the **many-to-one** threading model: multiple threads are mapped to a single schedulable entity. As a consequence, the invocation of a blocking system call will immediately block the entire process.

These problems can be mostly circumvented by implementing threads operating system’s **kernel-level threads**, leading to what is known as the **one-to-one threading model** in which every thread is a schedulable entity. The price to pay is that every thread operation (creation, deletion, synchronization, etc.), will have to be carried out by the kernel, requiring a system call. Switching thread contexts may now become as expensive as switching process contexts.

#### Threads in distributed systems

##### Multithreaded Clients

The usual way to hide communication latencies is to initiate communication and immediately proceed with something else. A typical example where this happens is in Web browsers. Developing the browser as a multithreaded client simplifies matters considerably. As soon as the main HTML file has been fetched, separate threads can be activated to take care of fetching the other parts. Each thread sets up a separate connection to the server and pulls in the data. Setting up a connection and reading data from the server can be programmed using the standard (blocking) system calls, assuming that a blocking call does not suspend the entire process.

There is another important benefit to using multithreaded Web browsers in which several connections can be opened simultaneously.

##### Multithreaded Servers

Although there are important benefits to multithreaded clients, the main use of multithreading in distributed systems is found at the server side.

- Multithreaded server
One possible architecture is to have a dispatcher thread, that reads incoming requests. After examining the request, the server chooses an idle (i.e., blocked) worker thread and hands it the request.
The worker proceeds by performing a blocking read on the local file system, which may cause the thread to be suspended until the data are fetched from
disk. If the thread is suspended, another thread is selected to be executed.

- Single-threaded server 
The main loop of the server gets a request, examines it, and carries it out to completion before getting the next one. While waiting for the disk, the server is idle and does not process any other requests.

- Single-threaded Finite State Machine (Event-Based concurrency)
When a request comes in, the one and only thread examines it. If it can be satisfied from the in-memory cache, fine, but if not, the thread must access the disk. However, instead of issuing a blocking disk operation, the thread schedules an **asynchronous** (i.e., nonblocking) disk operation for which it will be later interrupted by the operating system. To make this work, the thread will **record the status of the request** and continues to see if there were any other incoming requests that require its attention. It needs to keep a **finite state machine** for each request.
Once a pending disk operation has been completed, the operating system will notify the thread, who will then, in due time, look up the status of the associated request and continue processing it. Eventually, a response will be sent to the originating client, again using a **nonblocking call** to send a message over the network.


| Model | Characteristics |
| -------- | -------- |
| Multithreading | Parallelism. Can use blocking system calls |
| Single-threaded process | No parallelism. Uses blocking system calls |
| Finite-state machine | Parallelism. Needs to use nonblocking system calls |


### Virtualization

Virtualization allows emulating the behavior of a different system.
One of the most important reasons for introducing virtualization back in the 1970s was to allow legacy software to run on expensive mainframe hardware.
To understand the differences in virtualization, it is important to realize that computer systems generally offer interfaces at three different levels:

1. An interface between the hardware and software, referred to as the **instruction set architecture (ISA)**, forming the set of machine instructions.
2. An interface consisting of **system calls** as offered by an operating system.
3. An interface consisting of library calls, generally forming what is known as an **application programming interface (API)**.

The essence of virtualization is to mimic the behavior of these interfaces.

- **Process Virtual Machine** Each VM provides an instruction set and a run-time to support the execution of a single application. Example: Java Virtual Machine.
- **Virtual Machine Monitor** Each VM provides an instruction set and a run-time that allows the concurrent and independent execution of multiples OSs. Example: VMware, Xen, VirtualBox.

Virtual machines are becoming increasingly important in the context of reliability and security for (distributed) systems. As they allow for the isolation of a complete application and its environment, a failure caused by an error or security attack need no longer affect a complete machine. In addition, as we also mentioned before, portability is greatly improved as virtual machines provide a further decoupling between hardware and software, allowing a complete environment to be moved from one machine to another.

### Servers - general issues

#### Contacting a server
Clients send requests to an endpoint, also called a port, at the machine where the server is running. Each server listens to a specific endpoint. How do clients know the endpoint of a service? One approach is to globally assign endpoints for well-known services.
These endpoints have been assigned by the Internet Assigned Numbers Authority (IANA).
With assigned endpoints, the client needs to find only the network address of the machine where the server is running. Name services can be used for that purpose.

There are many services that do not require a preassigned endpoint. One solution is to have a special daemon running on each machine that runs servers. The daemon keeps track of the current endpoint of each service implemented by a co-located server. The daemon itself listens to a well-known endpoint. A client will first contact the daemon, request the endpoint, and then contact the specific server,

#### Interrupting a server
Another issue that needs to be taken into account when designing a server is whether and how a server can be interrupted. For example, consider a user who has just decided to upload a huge file to an FTP server. Then, suddenly realizing that it is the wrong file, he wants to interrupt the server to cancel further data transmission.
One approach is for the user to abruptly exit the client application.
A much better approach for handling communication interrupts is to develop the client and server such that it is possible to send **out-of-band** data, which is data that is to be processed by the server before any other data from that client.

#### Stateless versus stateful servers
A **stateless server** does not keep information on the state of its clients, and can change its own state without having to inform any client. A Web server, for example, is stateless.
Note that in many stateless designs, the server actually does maintain information on its clients, but crucial is the fact that if this information is lost, it will not lead to a disruption of the service offered by the server. For example, a Web server generally logs all client requests.
A particular form of a **stateless** design is where the server maintains what is known as **soft state**. In this case, the server promises to maintain state on behalf of the client, but only for a limited time.

In contrast, a **stateful server** generally maintains persistent information on its clients. This means that the information needs to be explicitly deleted by the server. A typical example is a file server that allows a client to keep a local copy of a file, even for performing update operations. Such a server would maintain a table containing (client, file) entries.
The last approach can improve the performance of read and write operations as perceived by the client. Performance improvement over stateless servers is often an important benefit of stateful designs. However, if the server crashes, it needs to recover its entire state as it was just before the crash.

### Server clusters

Simply put, a server cluster is nothing else but a collection of machines connected through a network, where each machine runs one or more servers.

### Security

**Challenge** - Servers execute with privileges that their clients usually do not have.

**Solution** - Servers must:
- authenticate clients: ensure that a client is who it claims to be;
- control access to resources: ensure that a client has the necessary permissions to execute the operation it requested.

A related requirement is data **confidentiality** - need to encrypt data transmitted over the network.

Traditionally, **code migration** in distributed systems took place in the form of process migration in which an entire process was moved from one node to another. The basic idea is that overall system performance can be improved if processes are moved from heavily loaded to lightly loaded machines.
However, if code can move between different machines, it becomes possible to dynamically configure distributed systems. The client may want to dynamically download client software to talk to servers.
Blindly trusting that the downloaded code implements only the advertised interface while accessing your unprotected hard disk and does not send the juiciest parts to heaven-knows-who may not always be such a good idea. Fortunately, it is well understood how to protect the client against malicious, downloaded code.

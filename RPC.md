## RPC - Remote Procedure Call
The idea behind RPC is to make a remote procedure call look as much as possible like a local one. In other words, we want RPC to be transparent.

While the basic idea sounds simple and elegant, subtle problems exist. To start with, because the calling and called procedures run on different machines, they execute in different address spaces, which causes complications. Parameters and results also have to be passed, which can be complicated, especially if the machines are not identical. Finally, either or both machines can crash and each of the possible failures causes different problems. Still, most of these can be dealt with, and RPC is a widely-used technique that underlies many distributed systems.


A **client stub** is offered to the calling client. It packs the parameters into a message and requests that message to be sent to the server. Following the call to send, the client stub calls receive, blocking itself until the reply comes back.

When the message arrives at the server, the server’s operating system passes it to a **server stub**. A server stub is the server-side equivalent of a client stub: it is a piece of code that transforms requests coming in over the network into local procedure calls. Typically the server stub will have called receive and be blocked waiting for incoming messages. The server stub unpacks the parameters from the message and then calls the server procedure in the usual way. From the server’s point of view, it is as though it is being called directly by the client. The server performs its work and then returns the result to the caller (in this case the server stub) in the usual way.

When the server stub gets control back after the call has completed, it packs the result in a message and calls send to return it to the client. After that, the server stub usually does a call to receive again, to wait for the next incoming request.

When the result message arrives at the client’s machine, the operating system passes it through the receive operation, which had been called previously, to the client stub, and the client process is subsequently unblocked.
The **client stub** inspects the message, unpacks the result, copies it to its caller, and returns in the usual way. When the caller gets control, it has **no idea that the work was done remotely** at another machine.

### Parameter Passing
Packing parameters into a message is called **parameter marshaling**.
We need to handle the case that the placement of bytes in memory may differ between machine architectures.
The former is accomplished by using machine-dependent routines that transform data to and from machine and network-independent formats.
Marshaling and unmarshaling is all about this transformation to neutral formats and forms an essential part of remote procedure calls.

We now come to a difficult **problem**: How are pointers, or in general, references passed? 
One solution is just to **forbid pointers** and **reference parameters** in general. 
However, these are so important that this solution is **highly undesirable**. In fact, it is often not necessary either. First, reference parameters are often used with fixed-sized data types, such as static arrays, or with dynamic data types for which it is easy to compute their size at runtime, such as strings or dynamic arrays. In such cases, we can simply copy the entire data structure to which the parameter is referring, effectively replacing the copy-by-reference mechanism by copy-by-value/restore. Although this is semantically not always identical, it frequently is good enough. An obvious optimization is that when the client stub knows the referred data will be only read, there is no need to copy it back when the call has finished. **Copy-by-value is thus good enough**.

### RPC-Based Application Support

It is clear that hiding a remote procedure call requires that the caller and the callee agree on the format of the messages they exchange and that they follow the same steps when it comes to, for example, passing complex data structures. In other words, both sides in an RPC should follow the same protocol or the RPC will not work correctly.

Defining the message format is one aspect of an RPC protocol, but it is not sufficient. What we also need is the client and the server to agree on the representation of simple data structures, such as integers, characters, Booleans, etc. For example, the protocol could prescribe that integers are represented in two’s complement, characters in 16-bit Unicode, and floats in the IEEE standard #754 format, with everything stored in little endian. With this additional information, messages can be unambiguously interpreted.

The caller and callee need now to agree on the actual exchange of messages. For example, it may be decided to use a connection-oriented transport service such as TCP/IP. An alternative is to use an unreliable datagram service and let the client and server implement an error control scheme as part of the RPC protocol.

### Language Support
We can also embed remote procedure calling into a language itself. The main benefit is that application development often becomes much simpler. Also, reaching a high degree of access transparency is often simpler as many issues related to parameter passing can be circumvented altogether.

A well-known example in which remote procedure call is fully embedded is Java, where an RPC is referred to as a **r**emote **m**ethod **i**nvocation (**RMI**).

### Asynchronous RPC

To support situations in which there is simply no result to return to the client, RPC systems may provide facilities for what are called asynchronous RPCs.

With asynchronous RPCs, the server, in principle, immediately sends a reply back to the client the moment the RPC request is received, after which it locally calls the requested procedure. The reply acts as an acknowledgment to the client that the server is going to process the RPC. The client will continue without further blocking as soon as it has received the server’s acknowledgment.

Asynchronous RPCs can also be useful when a reply will be returned but the client is not prepared to wait for it and do nothing in the meantime. A typical case is when a client needs to contact several servers independently. In that case, it can send the call requests one after the other, effectively establishing that the servers operate more or less in parallel. After all call requests have been sent, the client can start waiting for the various results to be returned. In cases such as these, it makes sense to organize the communication between the client and server through an asynchronous RPC combined with a **callback**. In this scheme, also referred to as **deferred synchronous RPC**, the client first calls the server, waits for the acceptance, and continues. When the results become available, the server sends a response message that leads to a callback at the client’s side. A straightforward implementation is to spawn a separate thread and let it block on the occurrence of the event while the main process continues. When the event occurs, the thread is unblocked and calls the function.

In the case of **deferred synchronous RPC**, the client may **poll** the server to see whether the results are available yet, instead of letting the server calling back the client.

In **one-way RPCs** the client does not wait for an acknowledgment of the server. The problem with this approach is that when reliability is not guaranteed, the client cannot know for sure whether or not its request will be processed.

### Multicast RPC
Adopting the **one-way RPCs**, a **multicast RPC** boils down to sending an RPC request to a group of servers.

There are several issues that we need to consider. 

First, as before, the client application may be unaware of the fact that an RPC is actually being forwarded to more than one server.

Second, we need to consider what to do with the responses. In particular, will the client proceed after all responses have been received, or wait just for one? It all depends. When the server has been replicated for fault tolerance, we may decide to wait for just the first response, or perhaps until a majority of the servers returns the same result. On the other hand, if the servers have been replicated to do the same work but on different parts of the input, their results may need to be merged before the client can continue. Again, such matters can be hidden in the client-side stub, yet the application developer will, at the very least, have to specify the purpose of the multicast RPC.


### RPC semantics in the presence of failures
The goal of RPC is to hide communication by making remote procedure calls look just like local ones.
The problem comes about when errors occur. It is then that the differences between local and remote calls are not always easy to mask. Let us distinguish between five different classes of failures that can occur in RPC systems, as follows:

1. The client is unable to locate the server.
2. The request message from the client to the server is lost.
3. The server crashes after receiving a request.
4. The reply message from the server to the client is lost.
5. The client crashes after sending a request.

Each of these categories poses different problems and requires different solutions.

#### 1. Client cannot locate the server
To start with, it can happen that the client cannot locate a suitable server. All servers might be down or the client is compiled using a particular version of the client stub different from the server. When the client is eventually run, the binder will be unable to match it up with a server and will report failure. One possible solution is to have the error raise an **exception**. 
This approach has drawbacks. To start with, not every language has exceptions or signals. Another point is that having to write an exception or signal handler destroys the transparency we have been trying to achieve.

#### 2. The request message from the client to the server is lost
This is the easiest one to deal with: just have the operating system or client stub **start a timer** when sending the request. If the timer expires before a reply or acknowledgment comes back, the message is sent again.
If the message **was truly lost**, the server will not be able to tell the difference between the retransmission and the original, and everything will work fine.
If the request **was not lost**, the only thing we need to do is let the server be able to detect it is dealing with a retransmission. Unfortunately, doing so is not so simple.

#### 3. Server Crashes
Three schools of thought exist on what to do here.

---

##### 1. At-least-once semantics
Wait until the server reboots (or let the client’s middleware transparently rebind to a new server) and try the operation again. The idea is to keep trying until a reply has been received, then give it to the client. This technique guarantees that the RPC has been carried out at least one time, but possibly more.

##### 2. At-most-once semantics
The second philosophy gives up immediately and reports back failure. This approach guarantees that the RPC has been carried out at most one time, but possibly not at all.

##### 3. Guarantee nothing
The third philosophy is to guarantee nothing. When a server crashes, the client gets no help and no promises about what happened. The RPC may have been carried out anywhere from zero to a large number of times. The main virtue of this scheme is that it is easy to implement.

---

None of these are terribly attractive. What one would like is **exactly-once semantics**, but in general, there is no way to arrange this.


#### 4. Lost Reply Messages
Lost replies can also be difficult to deal with. The obvious solution is just to rely on a timer again that has been set by the client’s operating system. If no reply is forthcoming within a reasonable period, just send the request once more. The trouble with this solution is that the client is not really sure why there was no answer. Did the request or reply get lost, or is the server merely slow? It may make a difference.
In particular, **idempotent**  operations can safely be repeated as often as necessary with no damage being done.
The same can not be said for **non-idempotent** operations, such as transferring money.

Another method is to have the client assign each request a sequence number. By having the server keep track of the most recently received sequence number from each client that is using it, the server can tell the difference between an original request and a retransmission and can refuse to carry out any request a second time. However, the server will still have to send a response to the client.
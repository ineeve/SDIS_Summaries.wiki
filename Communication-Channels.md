## COMMUNICATION CHANNELS

### Message-based communication
A distributed system is a collection of distinct processes spatially separated which communicate via messages. The transport of the message is performed by a network. The network can be abstracted as a communication channel.
#### Fallacies of Distributed Computing:
- The network is reliable
- Latency is 0 (latency is limited by physics)
- Bandwith is infinite. (bandwidth at least can be upgraded if money exists)
- The network is secure. (hackers are all around)
- The topology does not change.
- There is 1 administrator. (There is a single administrator in which you can trust and that can solve your problems.)
- Transport cost is zero.
- The network is homogeneous. (It is not homogeneous because there are multiple ways to connect to the network (ethernet, wifi, etc)).

### Channel Properties
- Connection-based vs connectionless
- Reliable vs unreliable
- Ensures order
- Message-based vs Stream-based
- With or without flow control
- Number of ends of the channel

#### Connection-Based Channels
The processes must set up the channel before exchanging data.

#### Connectionless Channels
The processes need not set up the channel. They can exchange data immediately.

#### Reliability
 A channel is reliable if it can ensure that the data is delivered to the respective destination (under some assumptions). If not, the processes are notified.

When using an unreliable channel, it is up to the processes to detect loss of messages and proceed as required by the application.

#### Ensure order
If the channel ensures order, data is delivered in the order in which it was sent.

If the channel is unordered and it is important to preserve order, it is up to the application to reorder it.

#### Communication abstraction
Message (datagram) - the channel supports the transport of messages - sequences of bits processed atomically.
Stream - the channel does not support messages. It works as a pipe for a sequence of bytes.

#### Flow Control
Prevents fast senders from overflowing slow recipients.

#### Number of ends
- **Unicast** or **"point-to-point"**: only 2 ends;
- **Broadcast**: all nodes in the "network";
- **Multicast**: subset of nodes in the network;

#### Identification
How to identify an endpoint on the Internet?
By a pair of identifiers: (**IP Address**,**Port Number**)


### Internet Protocols
| Property             | UDP      | TCP    |
|----------------------|----------|--------|
| Abstraction          | Datagram | Stream |
| Connection-Based     | N        | Y      |
| Reliability          | N        | Y      |
| Order                | N        | Y      |
| Flow Control         | N        | Y      |
| Number of recipients | Multiple | 1      |

**UDP** Observations - 
Uses UDP datagrams, which are delivered atomically. 
Datagrams have a maximum size of 65535 bytes. 
As it is connectionless, allows a process to start transmitting data immediately; 
UDP datagrams may be lost or even duplicated.
UDP has no flow control.
**TCP** Observations -
Uses **stream** channels (bidirectional). 
If it is essential to preserve message boundaries, it is up to the application to implement it. This can be done by using a set of characters as delimiters.
TCP supports only the communication between two endpoints.
Unlike UDP, TCP channels on the same computer may have the same port number.

### Multimedia Applications

- Streaming Stored audio and video
- Streaming Live audio and video
- Real-time interactive video

#### Requirements
- **Bandwith**: do not tolerate large variations
- **Packet delay**: and also its jitter (variation) are particularly critical
- **Packet loss**: not that stringent

#### Internet Protocols and Multimedia Applications
The Internet does not provide any guarantees, especially regarding packet-loss rate, bandwidth, packet delay and its jitter.
**RT** - Real Time

##### Tricks people play

**Bandwith**

- use compression

**Delay**

- For non-RT applications use buffering
- For RT applications use also forward error correction (FEC)

**Delay jitter**

- Engineer a delay (may be fixed or adaptive)

**Packet loss**

- Streaming apps can use plain TCP, as long as the buffers are large enough.
- RT apps: use FEC; Rely on the end-to-end argument.

##### End-to-End Argument (1980)
This is a design principle: if you have to implement a function **end-to-end** don't implement it on the lower layers unless there is a compelling performance enhancement.

#### Algorithm for choosing UDP vs TCP (Dave Andersen's Algorithm)

1. Do you need everything TCP provides?

- If yes, you are done.

2. If not, can you pay the cost?

- If yes, you are done.

3. If not, use UDP!

- Implement what you need on top of UDP
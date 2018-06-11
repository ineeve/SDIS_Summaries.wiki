## MULTICAST COMMUNICATION

**Topics:** Multicast, Application-Level Multicast, Epidemic Algorithms

### Multicast Communication
1. Is communication via a channel with n receivers
2. On broadcast networks (WLANs or LANs) can be done more efficiently by using broadcast communication provided by the MAC layer. "The **M**edia **A**ccess **C**ontrol Layer is one of two sublayers that make up the Data Link Layer of the OSI model. The MAC layer is responsible for moving data packets to and from one Network Interface Card (NIC) to another across a shared channel.
3. On point-to-point networks can be implemented by: 

- *n* single-ended channels, if only one sender
- *n* * *m* single-ended channels, if *m* senders.

4. But:
 
- The sender has to know each of the receivers.
- The sender has to send *n* separate messages

5. More efficient implementations can be done at:

- **Network Layer** - IP Multicast;
- **Application** - Application Level Multicasting (by means of overlay networks built on top of the internet);

#### Multicast on Point-to-Point Networks

**Question:** How can you **broadcast** efficiently on a point-to-point network?

- **Answer:** Use a spanning tree that includes all nodes of the network.

**Question:** How can you **multicast** efficiently on a point-to-point network?

- **Answer:** Use a spanning tree that includes the sender, the *n* receivers and the nodes between them. 

#### IP Multicast: LAB2

The sender must use an IP multicast address rather than the IP address of a host.
The routers forward the packets along the spanning tree so that all group members receive the datagram.

A receiver:
- Must subscribe the multicast group before receiving

- Should unsubscribe the multicast group when it does not wish to receive more messages to that group.

#### Alternatives to IP multicast

All of them use an **overlay network** whose nodes are the multicast group members and whose edges are virtual links between the nodes.
1. Application-Level Multicast
- Build a spanning tree on the overlay network.
- A node that wants to send to the multicast group sends the message to the root of the tree.
- The message is then multicasted, by using unicast communication along the three branches, from the root towards the leaves.

2. Epidemic Protocols
- Use **limited flooding**, rather than a spanning tree, on the overlay network;
- By exchanging messages with some neighbors, a message eventually spreads to all nodes in the network.

### Application-Level Multicast

#### Example: Switch Trees

Switch-trees are peer-to-peer algorithms for building and improving end-host multicast trees. Nodes switch parents to reduce tree cost or lower source-member latency. A node switches parents by disconnecting from its parent and reconnecting to a new parent. If the new parent is well chosen, the performance of the tree is improved overall. We look at the performance of switch-trees using the following metrics: cost, latency, link stress and the number of switches. 

**Dictionary**
- Link stress: how many times is a physical link crossed by a message on its multicast.
- Link stretch or Relative Delay Penalty: Ratio of the distances between two nodes on the overlay network and on the physical network.

**Problem**: The implementation of optimal algorithms such as shortest-path-tree (SPF) or minimum-spanning-trees (MST) is not practical.

- The maximum degree of the tree nodes may easily exceed the capacity of the nodes;
- The MST algorithm is complex;

**Idea**: Incrementally change the topology of the multicast tree:

- Taking into account resource constraints;
- But improving some performance metric, e.g. the cost;

**Limitation**: Assumes that the multicast tree has been previously created

- When a node joins the tree it becomes a child of the root;

- In principle, a node may switch its parent to any node that is not in the subtree of which it is the root.

- By imposing restrictions on the candidates for the new parent, we can obtain different protocols: switch-sibling, switch-one-hop, switch-two-hop, switch-any.

### Epidemic Algorithms

**Gossip-based data dissemination**
An important technique for disseminating information is to rely on epidemic behavior, also referred to as gossiping. Have been developed to spread information in very large-scale distributed systems. The main goal of these epidemic protocols is to rapidly propagate information among a large collection of nodes using only local information. In other words, there is no central component by which information dissemination is coordinated.

##### Information dissemination models
A popular propagation model is that of **anti-entropy**. In this model, a node P picks another node Q at random, and subsequently exchanges updates with Q. There are three approaches to exchanging updates:

1. P only pulls in new updates from Q
2. P only pushes its own updates to Q
3. P and Q send updates to each other (i.e., a push-pull approach)

When it comes to rapidly spread updates, only pushing updates turns out to be a bad choice. Intuitively, this can be understood as follows. First, note that in a pure push-based approach, updates can be propagated only by infected nodes. However, if many nodes are infected, the probability of each one selecting a susceptible node is relatively small. Consequently, chances are that a particular node remains susceptible for a long period simply because it is not selected by an infected node.

In contrast, the pull-based approach works much better when many nodes are infected. In that case, spreading updates is essentially triggered by susceptible nodes. Chances are big that such a node will contact an infected one to subsequently pull in the updates and become infected as well. If only a single node is infected, updates will rapidly spread across all nodes using either form of anti-entropy, although push-pull remains the best strategy.

Epidemic protocols have proven to be very simple and extremely robust. Apart from merely spreading messages, epidemic protocols can also be efficiently deployed for aggregating information across a large distributed system.

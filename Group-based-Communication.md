## Group based communication

### Dynamic Group Communication 
Relies on two services:
1. Group Membership - which provides information on which processes belong to the group;
2. Group Communication - which provides a mechanism of group messaging services (reliable multicast);

#### Group membership
Outputs a **view** of the group - set of processes. Each view has an identifier.

Types of group memberships:
- Primary type: At any time there is at most 1 view.ensures that the views are totally ordered. One of the views should have a majority of the processes.
- Partitionable: Allows the existence of more than one views at any time.

### Reliable broadcast
A message is **received** by a message-handling component, which, in turn, **delivers** a message to the component containing the core functionality of a group member.
- Reliable communication in the presence of faulty processes exists when it can be guaranteed that a message is received and subsequently delivered by all nonfaulty group members.
- Reliable communication when processes are assumed to operate correctly: 

A **simple solution** to reach reliable group communication: 
The sending process assigns a sequence number to each message it multicasts and stores the message locally in a history buffer. The sender keeps the message
in its history buffer until each receiver has returned an acknowledgment. A receiver can suspect it is missing a message m with sequence number s when it has received messages with sequence numbers higher than expected. In that case, it returns a negative acknowledgment to the sender, requesting for a retransmission of m.
**Problem** - The problem of the previous solution is scalability. With many receivers, the sender may be swamped with such feedback messages, which is also referred to as a **feedback implosion**.
One improvement to the problem of a feedback implosion is not to have receivers acknowledge the receipt of a message. Instead, a receiver returns a feedback message only to inform the sender it is missing a message. This creates another problem because by returning only negative acknowledgments, the sender is forced to keep all the messages in its history buffer forever.

### Primary Backup Replication
Primary Backup Replication aka passive replication is the opposite of State Machine Replication aka active replication.
One of the servers is designated as primary while others are backups.
Clients send requests to primary server only.
Primary server executes the requests, updates the state of backups and responds to clients (after receive acknowledges from the majority of backups).
If the primary server fails, a **failover** occurs and one of the backup servers becomes the primary server.

It must ensure **update delivery atomicity**.

When a server recovers from a failure, it should use a **state transfer** protocol to bring the state of backup.
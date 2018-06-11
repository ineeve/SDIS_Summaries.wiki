## Replication - Consistency Models
Let SMR be State Machine Replication
Let PBR be Primary Backup Replication

Replication is the use of multiple copies of data or services.
It is done for:
1. Availability
2. Reliability
3. Performance/Scalability - By sharing the load among different replicas.

SMR with Paxos and PBR are targeted for **fault tolerance**, not performance. They ensure the **sequential consistency model**.

A consistency model is a contract between the developers and the users of a system specifying:
1. the result of the system operations in the presence of replication
2. the rules the users must follow when accessing the system

### Weak Consistency: Rationale
Weakly consistency models strive to:
- Improve scalability and availability
- While providing a set of guarantees that are useful for their users

### Causal Consistency 
Causal consistency is a consistency model that ensures that operations are applied in causal order
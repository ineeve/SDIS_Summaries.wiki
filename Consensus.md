## CONSENSUS

Definition:
Consider a set of processes
1. Each process starts with an input from a set V
2. The goal is that each process chooses a value in V
3. If a process chooses a value v, that decision is irreversible
4. The values chosen by each process must satisfy the following assertions
**Agreement** Only a single value can be chosen by all processes
**Validity** If all processes have the same input value v, no value different from v can be chosen
**Termination** In any failure free execution, eventually all processes chose a value

### SOLUTIONS
The FLP(Fischer, Lynch, and Patterson) result does not state that consensus can never be reached: merely that under the model's assumptions, no algorithm can always reach consensus in bounded time.
#### Synod Algorithm
Assumptions: Processes are async, may fail and recover, have stable storage. Messages delays are unbound, may be lost or duplicated, are not corrupted.

**Proposal** - is a pair (n,v) where n is a proposal identifier and v is some value in set V.

**ROLES**
Proposer - Send proposals to the acceptors.
Acceptor - Accept the proposals.
Learner - Learns the chosen values.

#### Paxos - An implementation of the synod algorithm

Each process plays all 3 roles (proposer, acceptor, learner).
The algorithm chooses a leader which plays the role of **distinguished proposer** and * distinguished learner.
To guarantee progress, a distinguished proposer must be selected as the only one to try issuing proposals. 
Each process has stable storage containing:
- The largest number of any PREPARE to which it responded.
- The highest-numbered proposal it has accepted.
- The highest-numbered proposal it has tried to issue.

The uniqueness of proposal numbers is ensured by using a pair (local_counter, proposer_id).
The mechanism for guaranteeing that no two proposals are ever issued with the same number:
- Different proposers choose their numbers from disjoint sets of numbers, so two different proposers never issue a proposal with the same number. Each proposer remembers (in stable storage) the highest-numbered proposal it has tried to issue and begins phase 1 with a higher proposal number than any it has already used.

[Paxos explained by computerphile](https://www.youtube.com/watch?v=s8JqcZtvnsM)

[Original Paper](http://lamport.azurewebsites.net/pubs/paxos-simple.pdf) - 20min read

### State Machine Replication
Is a generic approach to develop a fault-tolerant system.
1. Design a service as a deterministic state machine
2. Replicate that state machine in different nodes
3. Set all replicas to the same initial state
4. Execute the same sequence of operations in all SM replicas

### Paxos and State Machines
To guarantee that all servers execute the same sequence of state machine commands, we implement a sequence of separate instances of the Paxos consensus algorithm, the value chosen by the i<sup>th</sup> instance being the i<sup>th</sup> state machine command in the sequence. In other words, each Paxos instance is used to reach consensus on a single command.

In normal operation, a single server is elected to be the leader, which acts as the distinguished proposer (the only one that tries to issue proposals)
in all instances of the consensus algorithm. Clients send commands to the leader, who decides where in the sequence each command should appear. If the leader decides that a certain client command should be the 135th command, it tries to have that command chosen as the value of the 135th instance of the consensus algorithm. It will usually succeed. It might fail because of failures, or because another server also believes itself to be the
leader and has a different idea of what the 135th command should be. But the consensus algorithm ensures that at most one command can be chosen as the 135th one.

Since a failure of the leader and election of a new one should be rare events, the effective cost of executing a state machine command—that is, of
achieving consensus on the command/value—is the cost of executing only phase 2 of the consensus algorithm. It can be shown that phase 2 of the Paxos consensus algorithm has the minimum possible cost of any algorithm for reaching agreement in the presence of faults [2]. Hence, the Paxos algorithm
is essentially optimal.
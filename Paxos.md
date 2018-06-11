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
## ELECTIONS

**Safety Property**:
- Safety property states that something (bad) will not happen.
- Once an execution violates a safety property, there is nothing that can be done to fix that.

**Liveness Property**:
- States that something (good) must happen.

### Algorithms

#### Bully Algorithm
A node wishing to become a leader:
- Looks around to ensure stronger nodes are not up
- If does not see any, it:
1. imposes itself as the leader;
2. brags about it.

#### Invitation Algorithm

Rather than imposing itself as a leader, a node wishing to become a coordinator invites others to join in a group where it is the coordinator
- Initially, each node creates a singleton group, of which it is the coordinator
- Periodically, coordinators try to merge their group with other groups in order to form larger groups
## ATOMIC COMMIT

How to ensure that a set of operations executed in different processors:
- either are all executed (all committed)?
- or none of them is executed (all aborted)?


### Solutions

#### Two-Phase Commit
Assumptions: Stable Storage
**Coordinator**: there is only one coordinator process, at any time instant.
**Participant**: every process that performs an operation is a participant. The coordinator may also be a Participant.

The main problem with this protocol is that it may require participants to block.

#### Three-Phase Commit (not used in the real world)
Add a phase between the last two.
Adds a precommit state

### Stable Storage
How to ensure that data survives disk failure?
Solution: raid-1 (duplicate data in a second disk).

If the checksums of both disks are not valid, then data has been lost, i.e. we have a **catastrophic-failure**.
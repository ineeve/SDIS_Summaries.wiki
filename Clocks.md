## CLOCKS

### Lamport's Logical Clocks
To synchronize logical clocks, Lamport defined a relation called **happens-before**. The expression a → b is read “event a happens before event b” and means that all processes agree that first event a occurs, then afterward, event b occurs. The happens-before relation can be observed directly in two situations:
1. If a and b are events in the same process, and a occurs before b, then a → b is true.
2. If a is the event of a message being sent by one process, and b is the event of the message being received by another process, then a → b is also true. A message cannot be received before it is sent, or even at the same time it is sent, since it takes a finite, nonzero amount of time to arrive.

Happens-before is a **transitive** relation, so if a → b and b → c, then a → c.
If a and b are two events within the same process and a occurs before b, then C ( a ) < C ( b ), being C a time value.

In addition, the clock time, C, must always go forward (increasing), never backward (decreasing). Corrections to time can be made by adding a positive value, never by subtracting one.
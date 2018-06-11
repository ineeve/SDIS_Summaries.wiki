## NAMES

### Names, Identifiers, and Addresses
A name in a distributed system is a string of bits or characters that is used to refer to an entity. An entity in a distributed system can be practically anything. Typical examples include resources such as hosts, printers, disks, and files.
To operate on an entity, it is necessary to access it, for which we need an **access point**. An access point is yet another, but special, kind of entity in a distributed system. The name of an access point is called an **address**.

A true identifier is a name that has the following properties:
1. An identifier refers to at most one entity.
2. Each entity is referred to by at most one identifier.
3. An identifier always refers to the same entity (i.e., it is never reused).

Another important type of name is that which is tailored to be used by humans, also referred to as **human-friendly names**.

In principle, a naming system maintains a name-to-address binding which in its simplest form is just a table of (name, address) pairs. However, in distributed systems that span large networks and for which many resources need to be named, a centralized table is not going to work.

**Flat names** may require solutions such as those for distributed hash tables. **Structured names** can be efficiently resolved using hierarchical solutions.

### Structured Naming

Flat names are good for machines, but are generally not very convenient for humans to use. As an alternative, naming systems generally support structured names that are composed of simple, human-readable names.

#### Namespaces
Namespaces for structured names can be represented as a labeled, directed graph with two types of nodes. A **leaf node** represents a named entity and has
the property that it has no outgoing edges. In contrast to a leaf node, a **directory node** has a number of outgoing edges, each labeled with a name.

#### Name Resolution
The process of looking up a name is called **name resolution**.
Name resolution can take place only if we know how and where to start. Knowing how and where to start name resolution is generally referred to as a **closure mechanism**.

##### Implementation
Threre a 3 name resolution strategies: Iterative, Recursive, Transitive.

![Name Resolution Strategies](https://i.imgur.com/WmSfYGo.png)

- In iterative name resolution, a name resolver hands over the complete name to the root name server. It is assumed that the address where the root server can be contacted is well known. The root server will resolve the path name as far as it can, and return the result to the client. At that point, the client passes the remaining path name to the server retrieved in the last query. The process is done iteratively until the remaining path name is empty.

- In recursive name resolution, instead of returning each intermediate result back to the client’s name resolver, a name server passes the result to the next name server it finds.

- Transitive name resolution is rarely used.

The main **drawback** of recursive name resolution is that it puts a higher performance demand on each name server. This additional burden is generally so high that name servers in the global layer of a namespace support only iterative name resolution.

There are two important **advantages** to recursive name resolution. The first advantage is that caching results is more effective compared to iterative name resolution. The second advantage is that communication costs may be reduced.

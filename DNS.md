## DNS

One of the largest distributed naming services in use today is the Internet Domain Name System (DNS). DNS is primarily used for looking up IP addresses of hosts and mail servers.

### The DNS namespace
The DNS namespace is hierarchically organized as a rooted tree.
For availability reasons, data stored in a DNS server should be replicated at least in another server.

A node holds a collection of **resource records**.
There are different types of resource records. The most important types of resource records are in the table below: 

| Type | Refers to | Description |
| --- | --- | --- |
| SOA | Zone | Holds info on the represented zone |
| A | Host | IP address of host this node represents | 
| MX | Domain | Mail server to handle mail for this node |
| SRV | Domain | Server handling a specific service |
| NS | Zone | Name server for the represented zone |
| CNAME | Node | Symbolic link |
| PTR | Host | Canonical name of a host |
| HINFO | Host | Info on this host |
| TXT | Any kind | Any info considered useful |

Resource records have a **time-to-live** (**TTL**)

#### Implementation Details
DNS uses **iterative name resolution**.

Each zone is implemented by a name server, which is virtually always replicated for availability. Updates for a zone are normally handled by the primary name server. Updates take place by modifying the DNS database local to the primary server. Secondary name servers do not access the database directly, but, instead, request the primary server to transfer its content. The latter is called a **zone transfer** in DNS terminology.

A DNS database is implemented as a (small) collection of files, of which the most important one contains all the resource records for all the nodes in a particular zone.

There are 13 logical root name servers specified, with logical names in the form letter.root-servers.net, where letter ranges from "a" to "m".

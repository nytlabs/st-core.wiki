# Blocks, Connections, and Messages

`stcore` consists of _blocks_ and _connections_. `stcore` works by passing messages between blocks along connections. A _message_ can be anything that is valid JSON: 
* numbers: `4.2`
* strings: `foo`
* booleans: `true`
* arrays: `['a','b','c']`
* objects: `{"hello":"world", "weight":6.4}`

A block performs a single operation on its inbound messages. This might be something as simple as a sum, or something more complex like performing an HTTP GET request based on the inbound message.

A block has a set of inbound routes and a set of outbound routes. Data flows from outbound routes and to inbound routes. Each inbound route has a _path_ which defines how data should be extracted from an inbound message. Paths are written using a simple accessor language called [go-fetch](https://github.com/nikhan/go-fetch). Each inbound route has an optional _value_ which sets that route to a constant value. 

# Sources

`stcore` can also control access to a set of _sources_. Sources represent external entities like stores or streams. For example, a source can be used to maintain state in a number of different ways, including single values, key-value stores, and priority queues. They also provide inbound or outbound access to streaming mechanisms like websockets, streaming http, or queueing systems.

Each source has a set of associated blocks that provide access to that source. For example the key-value store has, associated with it, get and set blocks that read and write to the source respectively. 

# Block Rules

Each block operates on the messages it receives following a set of simple rules:
* a block does not accept new messages until it has processed its current messages.
* a block does not process its current messages until all its inbound routes are satisfied.
* any source accessed by the composed block is locked until that block has completely finished processing

# Composing

`stcore` consists of a limited set of basic building blocks that can be used to create new blocks that perform more complex operations. By composing a new block using the base `stcore` blocks, you are able to create new [first-class](http://en.wikipedia.org/wiki/First-class_citizen) blocks that operate as a single block that obey the block rules above.

The third block rule allows the user to create complex atomic operations against a store. For example, a key-value get operation followed by a key-value set operation can be made into a single atomic operation, allowing for complex systems to be designed whilst retaining complete control of shared memory. 

In addition, messages entering the composed block generate [promises](http://en.wikipedia.org/wiki/Futures_and_promises) that are resolved before exiting the block. This allows the user to design systems to manage asynchronous operations with external resources. For example, outside of a composition if a block polls an HTTP API that introduces network lag, the API would have to return its result before the next poll can occur in order to satisfy the basic block rules. Hence, for every message, `stcore` would have to wait for the network lag before proceeding. Inside a composition, the poll would return a promise that would progress through downstream blocks immediately. The promise must resolve before being emitted from the composed block, meaning that the block only suffers an initial one-time lag from the HTTP API rather than a per-message lag. 

# Grouping

`stcore` allows for groups of blocks to be collected together and labelled. Unlike composition, this has no effect on the operation of the collection of blocks, but does allow for labelling, re-use, and sharing of useful patterns. 

The grouping mechanism in `stcore` maintains a tree structure. All elements of a pattern live either in the top-level root group or in a lower level group. This means that the grouping mechanism can also be used by front-end clients to implement user sessions, or a Matryoshka-doll like inspection of system elements. This allows the user to control the classic "hairball" problem [typically associated with visual languages](http://blog.davor.se/blog/2012/09/09/Visual-programming/), as components can be neatly packed into groups and explored separately. 
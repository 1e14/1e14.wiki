Function Graph
--------------

The *function graph* is a directed, acyclic 'network of functions', in which small bundles of functions (nodes) pass data to other bundles of functions through connections established between them.

Function graphs bear resemblance to [flow-based programming](https://en.wikipedia.org/wiki/Flow-based_programming) (FBP) to the extent that we focus on data flow rather than control flow, and asynchronicity, but differs re. data lifecycle and ownership.

Ports
-----

Functions in such bundles are referred to as *input ports* of the node. Apart from input ports, the node also has a set of slots, referenced as *output ports*, each of which may have an arbitrary number of functions assigned to them.

> A function graph node has no other responsibility than to receive inputs through its input ports, process them, and eventually emit results through its output ports. 

Connections are established by assigning input ports to output ports.

> As input ports are plain JavaScript functions, input ports may be passed around as functions, and regular functions, like `console.log`, connected to outputs of nodes.

Tags
----

In 1e14, each call to an input port can be marked with an *tag*, which can be used for identifying individual impulses, as well as synchronizing inputs from multiple ports. (See `Syncer` in `1e14-flow`.)
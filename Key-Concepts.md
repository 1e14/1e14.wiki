Function Graph
--------------

The *function graph* is a 'network of functions', in which small bundles of functions (nodes) pass data to other bundles of functions through connections established between them.

### Ports

Functions in such bundles are referred to as *input ports* of the node. Apart from input ports, the node also has a set of slots, referenced as *output ports*, each of which may have an arbitrary number of functions assigned to them.

Connections are established by assigning input ports to output ports.

As input ports are plain JavaScript functions, input ports may be passed around as functions, and regular functions, like `console.log`, connected to outputs of nodes.

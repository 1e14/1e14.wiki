Nodes are rarely created by invoking `createNode()` directly, as one would have to supply types (for TypeScript), output port names, and the function `createInPorts()` on each call. Instead, `createNode()` usually gets wrapped 
inside a factory function which has these already bundled.

```javascript
import {createNode} from "1e14";
function createForwarder() {
    return createNode(["d_out"], (outputs) => ({
      d_in: (value, tag) => outputs.d_out(value, tag)
    }));
}
```

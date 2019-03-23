Usage: `createGate<V>(open?: boolean)`

Module: [1e14-flow](https://www.npmjs.com/package/1e14-flow)

Type: `Gate<V>`

Input ports:
* `all`: `{d_val: V, st_open: boolean}`
* `d_val`: `V`
* `st_open`: `boolean`

Output ports:
* `d_val`: `V`

Forwards input value when gate is open. Operates in either independent or joined input mode.

```typescript
import {connect} from "1e14";
import {createGate} from "1e14-flow";
const gate = createGate(false);
connect(gate.o.d_val, console.log);
gate.i.d_val("a"); // doesn't log 
gate.i.st_open(true);
gate.i.d_val("b"); // logs: "b"
```
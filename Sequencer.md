Usage: `createSequencer<V>()`

Module: [1e14-async](https://www.npmjs.com/package/1e14-async)

Type: `Sequencer<V>`

Input ports:
* `d_val`: `V`
* `r_tag`: `any`

Output ports:
* `d_val`: `V`

Forwards input values in an order that matches the reference input.

```typescript
import {connect} from "1e14";
import {createSequencer} from "1e14-async";
const sequencer = createSequencer();
connect(sequencer.o.d_val, console.log);
sequencer.i.d_val("a", 2); // doesn't log
sequencer.i.r_tag(null, 1);
sequencer.i.r_tag(null, 2);
sequencer.i.d_val("b", 1); // logs: "b" 1, "a" 2
```
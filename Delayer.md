Usage: `createDelayer<V>(ms: number)`

Module: [1e14-time](https://www.npmjs.com/package/1e14-time)

Type: `Delayer<V>`

Input ports:
* `d_val`: `V`

Output ports:
* `d_val`: `V`

Forwards input value with the specified delay.

```typescript
import {connect} from "1e14";
import {createDelayer} from "1e14-time";
const delayer = createDelayer(1000);
connect(delayer.o.d_val, console.log);
delayer.i.d_val("a"); // logs after 1 second: "a"
```
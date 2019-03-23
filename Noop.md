Usage: `createNoop<V>()`

Module: [1e14](https://www.npmjs.com/package/1e14)

Type: `Noop<V>`

Input ports:
* `d_val`: `V`

Output ports:
* `d_val`: `V`

Forwards input value unconditionally.

`Noop` is included in the core `1e14` module as it is instrumental to building composite nodes, in which it often serves as a junction for inputs.

```typescript
import {connect, createNoop} from "1e14";
const noop = createNoop();
connect(noop.o.d_val, console.log);
noop.i.d_val(5);
// logs: 5
```
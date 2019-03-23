Usage: `createMuxer<T>(fields: Array<keyof T>)`

Module: [1e14-mux](https://www.npmjs.com/package/1e14-mux)

Type: `Muxer<T>`

Input ports: `T` (user defined)

Output ports:
* `d_mux`: `{field: keyof T; value: T[keyof T];}`

Multiplexes input value. Forwards values from multiple input ports, multiplexed, to a single output port.

```typescript
import {connect} from "1e14";
import {createMuxer} from "1e14-mux";
const muxer = createMuxer(["foo", "bar"]);
connect(muxer.o.d_mux, console.log);
muxer.i.foo("a"); // logs: {field: "foo", value: "a"}
```
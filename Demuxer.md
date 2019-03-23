Usage: `createDemuxer<T>(fields: Array<keyof T>)`

Module: [1e14-mux](https://www.npmjs.com/package/1e14-mux)

Type: `Demuxer<T>`

Input ports:
* `d_mux`: `{field: keyof T; value: T[keyof T];}`

Output ports: `T` (user defined)

De-multiplexes input value. Forwards input values from a single input port, demultiplexed,  to multiple output ports.

```typescript
import {connect} from "1e14";
import {createDemuxer} from "1e14-mux";
const demuxer = createDemuxer(["foo", "bar"]);
connect(demuxer.o.foo, console.log);
demuxer.i.d_mux({field: "foo", value: "a"}); // logs: "a"
```
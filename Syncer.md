Usage: `createSyncer<T>(fields: Array<keyof T>)`

Module: [1e14-flow](https://www.npmjs.com/package/1e14-flow)

Type: `Syncer<T>`

Input ports: `T` (user specified)

Output ports:
* `all`: `T` (user specified)

Synchronizes input values with the same tag from all input ports and emits the synced value on a single output port.

```typescript
import {connect} from "1e14";
import {createSyncer} from "1e14-flow";
const syncer = createSyncer(["foo", "bar"]);
connect(syncer.o.all, console.log);
syncer.i.foo("a", "2"); // doesn't log
syncer.i.foo("b", "1"); // doesn't log
syncer.i.bar("c", "2"); // logs: {foo: "a", bar: "c"} 2
```
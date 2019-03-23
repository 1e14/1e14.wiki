Usage: `createMerger<T>(fields: Array<keyof T>)`

Module: [1e14-flow](https://www.npmjs.com/package/1e14-flow)

Type: `Merger<T>`

Input ports: `T` (user specified)

Output ports:
* `all`: `T` (user specified)

Merges last input values from all ports and emits merged values on a single output port.

```typescript
import {connect} from "1e14";
import {createMerger} from "1e14-flow";
const merger = createMerger(["foo", "bar"]);
connect(merger.o.all, console.log);
merger.i.foo("a"); // logs: {foo: "a"}
merger.i.foo("b"); // logs: {foo: "b"}
merger.i.bar("c"); // logs: {foo: "b", bar: "c"}
```
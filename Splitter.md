Usage: `createSplitter<T>(fields: Array<keyof T>)`

Module: [1e14-flow](https://www.npmjs.com/package/1e14-flow)

Type: `Splitter<T>`

Input ports:
* `all`: `T` (user specified)

Output ports: `T` (user specified)

Splits input into its properties and emits the split value on independent output ports.

```typescript
import {connect} from "1e14";
import {createSplitter} from "1e14-flow";
const splitter = createSplitter(["foo", "bar"]);
connect(splitter.o.foo, console.log);
connect(splitter.o.bar, console.log);
splitter.i.all({foo: "a", bar: "b"}); // logs: "a", "b"
```
Usage: `createMapper<I, O>(cb: (value: I, tag?: Tag) => O)`

Module: [1e14-fp](https://www.npmjs.com/package/1e14-fp)

Type: `Mapper<I, O>`

Input ports:
* `d_val`: `I`

Output ports:
* `d_val`: `O`

Maps input value according to mapper callback.

```typescript
import {connect} from "1e14";
import {createMapper} from "1e14-fp";
const mapper = createMapper(next => 2 * next);
connect(mapper.o.d_val, console.log);
mapper.i.d_val(5); // logs: 10
```
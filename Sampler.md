Usage: `createSampler<V>()`

Module: [1e14-async](https://www.npmjs.com/package/1e14-async)

Type: `Sampler<V>`

Input ports:
* `d_val`: `V`
* `ev_smp`: `any`

Output ports:
* `d_val`: `V`

Forwards last input value on receiving a sampling signal.

```typescript
import {connect} from "1e14";
import {createSampler} from "1e14-async";
const sampler = createSampler();
connect(sampler.o.d_val, console.log);
sampler.i.d_val(5);
sampler.i.d_val(3);
sampler.i.ev_smp(); // logs: 3
```
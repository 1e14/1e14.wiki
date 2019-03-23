What is 1e14?
-------------

**1e14** is a minimal API for building *function graphs*.

(pronounced: "one-e-fourteen" or "lela")

> *1e14 = 100,000,000,000,000 = hundred trillion = approx. number of synapses in the human brain*

With 1e14, you build programs as graphs. Sharing certain features with [flow-based programming](https://en.wikipedia.org/wiki/Flow-based_programming) and [dataflow programming](https://en.wikipedia.org/wiki/Dataflow_programming), 1e14 focuses on the path of data through the program rather than on control flow.

As a result, 1e14 lends itself very well to asynchronicity, distributed computing, and [visual programming](https://en.wikipedia.org/wiki/Visual_programming_language). In fact, one of the main motivating factors behind 1e14 was to serve as a basis for a [low-code development platform](https://en.wikipedia.org/wiki/Low-code_development_platform).

Getting Started
---------------

First, grab the npm package:

`npm i 1e14`

After that, a *hello world* program which logs "Hello World!" to the console would look like this: (Node.js)

```typescript
import {connect, createNoop} from "1e14";
const noop = createNoop();
connect(noop.o.d_val, console.log);
noop.i.d_val("Hello World!");
```

For further features and examples check out the API reference.

Language
--------

1e14 is written in TypeScript. Examples throughout this wiki are also in TypeScript. 

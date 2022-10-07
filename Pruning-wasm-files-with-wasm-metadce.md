The `wasm-metadce` tool can be used to remove parts of wasm files in a flexible way that depends on how the module is used. You can describe entities outside of the module and how they refer to parts of the module, and then `wasm-metadce` will perform dead code elimination on the entire graph of both the wasm and the outside. By considering the entire graph, it can even clean up cycles that span both the wasm and the outside.

## Example: Pruning exports

To define the outside, you write a JSON-like file such as this:

```json
[ 
  { 
    "name": "outside", 
    "reaches": ["export-foo"], 
    "root": true 
  }, 
  { 
    "name": "export-foo", 
    "export": "foo" 
  }, 
] 
```
This declares something with the name `outside`. That thing is a root, which means `wasm-metadce` will never remove it. And it refers to `export-foo`, which is then declared as the export of `foo` from the wasm module. You can then run

```
bin/wasm-metadce input.wasm --graph-file graph.json -o output.wasm
```

That will load the `input.wasm`, run DCE, and then write the output. What will happen during the DCE is that there is a single root, `outside`, which refers to the export `foo`, and as a result we will keep that wasm export alive and anything it can refer to. All other exports and all other code not referred to will be removed from the wasm file. For example, if you started with this file:

```wat
(module
  (func $foo (export "foo")
    (call $bar)
  )

  (func $bar)

  (func $quux (export "quux")
    (call $later)
  )

  (func $later)
)
```

Then `wasm-metadce` will emit this:

```wat
(module
  (func $foo (export "foo")
    (call $bar)
  )

  (func $bar)
)
```

Only the export we wanted remains, and only things it refers to.
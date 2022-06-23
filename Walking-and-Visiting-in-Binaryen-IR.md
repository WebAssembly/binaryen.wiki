Most passes and operations in Binaryen do some kind of traversal of the IR. There are two main forms of that:

* A "visit", which calls the appropriate visitor (e.g., `visitDrop` for a `Drop` instruction) for the expression, and nothing else.
* A "walk", which visits not just the expression but all its children as well.

The core traversals are implemented in [`wasm-traversal.h`](https://github.com/WebAssembly/binaryen/blob/main/src/wasm-traversal.h), which includes

* `Visitor`
* `OverriddenVisitor` - as `Visitor`, but forces all possible `visit*` methods to be defined at compile time, so you can't forget any. This makes sense for an operation that logically must be handled in all expressions, as opposed to an optional optimization.
* `UnifiedExpressionVisitor` - calls a single `visitExpression` instead of separate `visit*` methods for each expression type.
* `PostWalker` - does a post-order traversal, that is, visits children before the parent.
* `ControlFlowWalker` - as `PostWalker` but also maintains a stack of control flow structures.
* `ExpressionStackWalker` is `ControlFlowWalker` but the stack contains not just control flow structures but all parents.

Some advanced walks are:

* `LinearExecutionWalker` - calls `doNoteNonLinear` on a control flow split or merge. This is useful for writing simple optimizations that work in spans of linear control flow and want to work in linear time.
* `CFGWalker` - constructs a full control flow graph during the walk. You can adjust what information is saved in each basic block while walking. After the walk you have the full CFG and can operate on that.
* `LivenessWalker` - a `CFGWalker` that computes liveness information for locals in each basic block.
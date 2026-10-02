All the `wasm-opt` flags are documented in `--help`, of course, but maybe it's not obvious which of the various flags are more important and worth trying first. This page has suggestions for that.

There is also a **special page for [Wasm GC](https://github.com/WebAssembly/binaryen/wiki/GC-Optimization-Guidebook)**, which has many more considerations.

# Intrinsics

Binaryen adds some annotations, similar to the wasm [branch hinting](https://github.com/WebAssembly/branch-hinting/blob/main/proposals/branch-hinting/Overview.md) and [compilation hints](https://github.com/WebAssembly/compilation-hints/blob/main/proposals/compilation-hints/Overview.md) proposals, but focused on the toolchain - these may change semantics, and are not relevant for VMs.

## `@binaryen.removable.if.unused`

[`@binaryen.removable.if.unused`](https://github.com/WebAssembly/binaryen/pull/8268) marks a call (or all calls to a function, if the function is marked) as removable, if its return value is unused (dropped). The call *cannot* be moved around, even if dropped - it may interact with other code - but if it is dropped, then the optimizer can assume whatever effects it has are ok to remove.

Examples:

```wat
;; This drop+call can be removed.
(drop
  (@binaryen.removable.if.unused)
  (call $foo)
)

;; This *cannot* be removed, as the result is used.
(return
  (@binaryen.removable.if.unused)
  (call $foo)
)
```

## `@binaryen.idempotent`

[`@binaryen.idempotent`](https://github.com/WebAssembly/binaryen/pull/8354) marks a function as doing nothing on subsequent calls. An initial call may have effects, but if called again with the same parameters, the later call will not, and if a value is returned, it will be the same as returned earlier (for the same parameters).

Examples:

```wat
(call $idem)
(call $foo)
(call $idem)

=>

(call $idem)
(call $foo)
;; second call is optimized away
```

Note that we optimize even though effects appear in the middle (the `$foo` call in the example). This lets us do more than [related concepts in C](https://en.cppreference.com/w/c/language/attributes/reproducible.html#Idempotent), where the state of the program matters. Here the only state we care about is what is passed in via parameters (so if there is global state that is important for you, you can pass it in that way). The C formulation is really only able to optimize two adjacent calls, while we want to optimize a more general pattern of things like Java class constructors, where no amount of effects in between two such calls makes any difference.

## `@binaryen.noreturn`

[`@binaryen.noreturn`](https://github.com/WebAssembly/binaryen/pull/9189) marks a function as not returning, that is, it will trap, or throw an exception, or infinite loop, but it will never return control flow to the caller in the normal way. The optimizer will add `unreachable` instructions after calls to such functions, which helps remove dead code after the calls (similar to what LLVM does).

Example:

```wat
(@binaryen.noreturn)
(func $never-returns
  ;; ..code..
)

(func $caller
  (call $never-returns)
)

=>

(func $caller
  (call $never-returns)
  (unreachable)          ;; this was added
)

```

## `@binaryen.js.called`

[`@binaryen.js.called`](https://github.com/WebAssembly/binaryen/pull/8324) marks a function as called from JavaScript. This is useful in closed world, where even functions taken by reference are assumed to only be called inside the module - this annotation lets you mark the functions that are called from outside, so the optimizer understands that. Concretely,

* A function marked with this, that has a reference taken, might be optimized, but only in ways that do not affect calls from JS. JS does not need rec group type identity to match up (only wasm would, and in closed world, we assume no external wasm interacts). All JS requires is that the signature be compatible (params and results).
* A function marked with this, that does *not* have a reference taken, will still be optimized out. That is, this marks the function as possibly being called by JS, but if no reference exists then that is impossible, and we don't want to be unable to clean up such dead code.

Example:

```wat
(@binaryen.js.called)
(func $js.called.unreferred
  ..code in function..
)
```

The `--mark-js-called` pass can help here. It adds this annotation on functions that are referred to by [configureAll](https://github.com/WebAssembly/custom-descriptors/blob/main/proposals/custom-descriptors/Overview.md#configuration-api), which may be called from JS (i.e., that pass avoids the need to manually annotate configureAll-referenced functions)

## `@binaryen.inline`

[`@binaryen.inline`](https://github.com/WebAssembly/binaryen/pull/8820) indicates whether a function should be inlined. This has the same values (0 is never inline, 127 is always inline) as the inlining hints in the wasm [compilation hints proposal](https://github.com/WebAssembly/compilation-hints/blob/main/proposals/compilation-hints/Overview.md). That proposal is for VMs, while `@binaryen.inline` is for toolchains - the distinction is because sometimes you want one and not the other. For example, more inlining at compile time increases code size, so in some cases it may make sense to inline only in VMs, to reduce the download size; but in other cases inlining at compile time ends up unlocking more optimizations, so this must be done carefully.

## Cleaning up annotations

You should remove these annotations after the optimizer no longer needs them - there is no reason to ship them in the final wasm, as VMs do not look at them. To remove them, run the `--strip-toolchain-annotations` pass. For example, to do so at the end of a long pipeline, you might have

```
wasm-opt input.wasm -o output.wasm -O3 --gufa -O3 --strip-toolchain-annotations
```

# Low memory unused

`--low-memory-unused` is a flag (not a pass) which means "addresses below 1024 are unused", which avoids load/store ptr overflows in situations that prevent certain optimizations. Specifically it can fold added constants into load/store offsets, which are smaller and more efficient.

You need to tell wasm-ld not to use address 1024 or below for globals (`emcc` does it automatically) for that to be safe.

# GUFA

`--gufa` is a new pass that is not on by default yet, so you need to run it manually. It infers constant values in a whole-program manner, looking at everything at once (this becomes more powerful with `--closed-world`, but is useful even without that flag). It mostly helps wasm GC by inferring exact types and such, but it can also infer function results on wasm MVP that then lead to more benefits.

* There is also `--type-refining-gufa` which is a GUFA-powered version of the TypeRefining pass, which refines struct fields. GUFA's whole-program analysis can find more opportunities than normal `--type-refining`, but the normal version is fast enough to run by default, and tends to find 99% of them.

# ReReloop

`--flatten --rereloop -Oz -Oz`

Flattening the IR is necessary for running "re-reloop" which completely rewrites the control flow graph. That's sometimes slow and so it's not on by default. But sometimes it helps by a few %.

`-Oz` twice is useful after it, as flattening the IR requires additional work to clean up. One way to think about this is that `wasm-opt`'s default pipeline has been tuned on optimized LLVM output, and so if you give it something less optimized it might take more than one cycle of the pipeline. And the IR after flattening is less optimized than LLVM's optimized form, so it takes more work.

# Traps Never Happen

`-tnh` is a flag that means "assume traps never happen" which lets the optimizer remove code on paths leading to traps (since it is allowed to assume they never happen in practice when the program runs).

That can interferes with things like crash reporting, if you save info right before crashing. And it will remove runtime asserts in the form of "if error, trap". But if you can live without those it can help. For example, if we assume traps never happen then we can move a load into an if arm and sometimes not run it (but if it trapped, we couldn't change the observable behavior of the trap).

# Converge

`--converge` runs all the opts you told it to in a loop while the file keeps shrinking. That is, `--converge -Oz` will keep running all the passes in `-Oz` until we reach a fixed point.

Usually the benefit of such additional cycles is limited, but sometimes it matters quite a lot, especially in larger programs.

# Global effects

Most passes look at a single function at a time, and when they see any call of another function they assume it can have arbitrary effects. Computing global effects lets the optimizer do better, by computing each function's effects and then using that. For example, if a function just returns an integer then it does not have any effects, and the optimizer will be able to move a `local.set` past such a call.

To do this, use something like the following:

```
wasm-opt --generate-global-effects -O3
```

`--generate-global-effects` computes the effects, which will then be used in later passes.

This can be especially useful when optimizing for size, as in that case less inlining happens, leaving more calls, and the more we know about those calls, the better we can do.

These effects are not automatically recomputed. That is, `--generate-global-effects --A --B` will compute global effects once and then use them in both A and B, even if A decreased the effects of some function, which could have helped B. To compute effect info from scratch so it is maximally precise, add another invocation of it, `--generate-global-effects --A --generate-global-effects --B`.

Note that the logic assumes that optimization passes normally only *decrease* effects. That is what makes it ok to not automatically recompute effects during and after each pass. As normal optimization passes keep the behavior of the code identical, that means that no effects are added (but perhaps some might be removed, e.g. if they were in code we realize is dead). Some special passes can add effects, for example if they add instrumentation, and Binaryen will automatically discard global effect info when such a pass is run. (If you write such a custom pass yourself, you will need to mark it as `addsEffects`.)

# Customizing the pipeline using pass skipping

`--skip-pass=foo` will skip the pass `foo` in the optimizer's normal pipeline. For example,

```
wasm-opt -O3 --skip-pass=coalesce-locals
```

will skip `coalesce-locals`, which normally is run at least once in `-O3`.

In general this should not be needed as the normal optimization pipeline does the right thing. But in some cases it can be useful to skip specific passes, for example, imagine that you want to optimize but not coalesce locals, perhaps because you will run some analysis or custom operation on them later, then skipping `coalesce-locals` as just shown might help.

# Partial inlining

Sometimes it does not make sense to inline an entire function, but inlining part of it can still help. Imagine that a function looks like this:
```js
function foo(x) {
  if (!x) return;
  // ..lots of heavy work..
}
```
If that early return is hit often then it might be useful to inline that `if`, but not the rest of the work. That is, callers can do the check in-line, and only call the heavy work section if needed:
```js
foo(x);

// partial inlining =>

if (x) {
  foo_heavy_work(x);
}
```
To enable this, use the partial inlining flag:
```
wasm-opt --partial-inlining-ifs=1 [..]
```

The number is the number of ifs to potentially inline (a sequence of them can also be handled and not just a single one; values in the range of `1-4` might be worth experimenting with).

# Monomorphization

Binaryen can monomorphize functions based on their calls, that is, if a function has two callers it can create two duplicate functions, one for each caller. If each caller passes in a constant or a refined type, for example, then we can then specialize each of the new functions accordingly. This type of optimization happens automatically when inlining, since the passed values then get combined with the inlined code, and optimized together, while monomorphization combines the information about the call (the "call context") with the called code *without* inlining. It is therefore capable of finding opportunities where a call can be optimized even when inlining heuristics do not kick in.

Monomorphization will actually run the optimizer on the combined call context code + called code and see if we benefit from optimizing them together. Only if we benefit enough will we monomorphize.

For example, imagine that a function computes some complex mathematical value that depends on the inputs. Given certain inputs, perhaps we can compute that value at compile time. That would happen if we inline, or monomorphization can discover such opportunities where inlining misses them.

To monomorphize, use
```
wasm-opt --monomorphize
```

Note that you should run the full optimization pipeline after monomorphization as it can reduce the code size cost (by re-merging functions, applying inlining in new places, etc), and it can propagate the benefits of monomorphization onward. For example, a sequence you might try is to optimize both before and after:

```
wasm-opt -O3 --monomorphize -O3
```

By default monomorphization only operates where we see a very large benefit. You can adjust that with a flag:

```
wasm-opt --monomorphize --pass-arg=monomorphize-min-benefit@75
```

The minimum benefit is how much benefit we need to see for us to decide to optimize. "75" in this example means "75% benefit", so if monomorphization sees it removes 75% of the cost of the called code, it will optimize. That is, high values like 75% will monomorphize only when we see very significant benefits. There is a tradeoff here, as more monomorphization will increase code size, so it is worth experimenting with different values.
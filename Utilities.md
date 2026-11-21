# Utilities

Verification, intrinsics, attributes, linking, bitcode, IR parsing and build configuration.

## Verification

```js
if (llvm.verifyFunction(fn)) { /* fn is broken */ }
if (llvm.verifyModule(mod)) { /* mod is broken */ }
```

Both return **`true` when the IR is invalid** and print the reason to stderr, for example:

```
Instruction has a name, but provides a void value!
  %r = call void @log()
```

Verify before optimizing or emitting code. Invalid IR can crash LLVM inside the pass manager or the backend, and that takes the whole Node.js process down with it.

## Intrinsics

Intrinsics are functions built into LLVM, named `llvm.*`. Get a declaration with `Intrinsic.getDeclaration`, then call it like any other function. *Overloaded* intrinsics need the types they are specialized for:

```js
// declare double @llvm.sqrt.f64(double)
const sqrt = llvm.Intrinsic.getDeclaration(mod, llvm.Intrinsic.sqrt, [builder.getDoubleTy()]);
const root = builder.CreateCall(sqrt, [x], 'root');

// declare void @llvm.memcpy.p0.p0.i64(ptr, ptr, i64, i1)
const memcpy = llvm.Intrinsic.getDeclaration(mod, llvm.Intrinsic.memcpy, [
    builder.getPtrTy(),     // dest
    builder.getPtrTy(),     // src
    builder.getInt64Ty(),   // length
]);
builder.CreateCall(memcpy, [dest, src, builder.getInt64(100), builder.getFalse() /* isVolatile */]);

// declare void @llvm.trap(), which isn't overloaded
const trap = llvm.Intrinsic.getDeclaration(mod, llvm.Intrinsic.trap);
```

### Example: checked addition

```js
// declare { i32, i1 } @llvm.sadd.with.overflow.i32(i32, i32)
const sadd = llvm.Intrinsic.getDeclaration(mod, llvm.Intrinsic.sadd_with_overflow, [builder.getInt32Ty()]);

const res = builder.CreateCall(sadd, [a, b], 'res');
const sum = builder.CreateExtractValue(res, [0], 'sum');
const overflow = builder.CreateExtractValue(res, [1], 'overflow');
builder.CreateCondBr(overflow, overflowBB, okBB);

builder.SetInsertPoint(overflowBB);
builder.CreateCall(llvm.Intrinsic.getDeclaration(mod, llvm.Intrinsic.trap));
builder.CreateUnreachable();
```

### Commonly used intrinsics

The constant names use `_` where the IR name has `.`: `llvm.Intrinsic.sadd_with_overflow` is `llvm.sadd.with.overflow`. About 300 intrinsics are available; see `llvm.Intrinsic` in the typings for the full list.

| Group | Constants |
|---|---|
| Memory | `memcpy`, `memmove`, `memset`, `memcpy_inline`, `lifetime_start`, `lifetime_end` |
| Math (overloaded on the float type) | `sqrt`, `sin`, `cos`, `pow`, `powi`, `exp`, `exp2`, `log`, `log2`, `log10`, `fabs`, `floor`, `ceil`, `trunc`, `round`, `rint`, `nearbyint`, `copysign`, `fma`, `fmuladd`, `minnum`, `maxnum`, `minimum`, `maximum` |
| Integer (overloaded on the integer type) | `abs`, `smax`, `smin`, `umax`, `umin`, `ctpop`, `ctlz`, `cttz`, `bswap`, `bitreverse`, `fshl`, `fshr` |
| Overflow checks (return `{ iN, i1 }`) | `sadd_with_overflow`, `uadd_with_overflow`, `ssub_with_overflow`, `usub_with_overflow`, `smul_with_overflow`, `umul_with_overflow` |
| Saturating arithmetic | `sadd_sat`, `uadd_sat`, `ssub_sat`, `usub_sat` |
| Optimizer hints | `assume`, `expect`, `invariant_start`, `invariant_end`, `launder_invariant_group`, `strip_invariant_group` |
| Stack | `stacksave`, `stackrestore`, `stackprotector` |
| Misc | `trap`, `debugtrap`, `donothing`, `returnaddress`, `frameaddress`, `prefetch`, `vscale` |

`ctlz` and `cttz` take a second `i1` argument ("is zero poison"), and `abs` takes one too ("is INT_MIN poison").

Don't call `dbg_declare`/`dbg_value` directly; use `DIBuilder` (see [Debug Info](Debug-Info)). `llvm.Intrinsic.dbg_addr` no longer exists in LLVM; older typings still list it.

## Attributes

Attributes give the optimizer and code generator extra facts about functions, parameters and return values.

```js
fn.addFnAttr(llvm.Attribute.AttrKind.NoUnwind);        // function attribute
fn.addFnAttr(llvm.Attribute.AttrKind.NoInline);
fn.addParamAttr(0, llvm.Attribute.AttrKind.NoAlias);   // first parameter (0-based)
fn.addParamAttr(0, llvm.Attribute.AttrKind.NonNull);
fn.addRetAttr(llvm.Attribute.AttrKind.NoUndef);        // return value

// String attributes, as used by clang
fn.addFnAttr(llvm.Attribute.get(context, 'frame-pointer', 'all'));
fn.addFnAttr(llvm.Attribute.get(context, 'target-cpu', 'x86-64-v3'));
```

Attributes must be valid where you put them. Otherwise `verifyModule` fails:

- **Function only:** `AlwaysInline`, `NoInline`, `InlineHint`, `NoReturn`, `NoUnwind`, `WillReturn`, `Cold`, `Hot`, `MinSize`, `OptimizeForSize`, `OptimizeNone` (needs `NoInline` too), `Naked`, `NoRecurse`, `MustProgress`, `UWTable`, `StackProtect*`, `Sanitize*`
- **Parameter / return only:** `NoAlias`, `NonNull`, `NoUndef`, `ZExt`, `SExt`, `InReg`, `Returned` (parameter only)
- **No longer valid on functions:** `ReadNone`, `ReadOnly`, `WriteOnly`, `ArgMemOnly`, `InaccessibleMemOnly` and `InaccessibleMemOrArgMemOnly`. Since LLVM 16 a function's memory behavior is the `memory(...)` attribute, which the bindings can't create. `fn.addFnAttr(llvm.Attribute.AttrKind.ReadNone)` gives `Attribute 'readnone' does not apply to functions!`. These kinds still work on **parameters**, for example `fn.addParamAttr(0, llvm.Attribute.AttrKind.ReadOnly)`.

Attributes that carry a value are created with `Attribute.get`. The value must match the kind:

```js
// Integer attributes: Alignment, Dereferenceable, DereferenceableOrNull, StackAlignment, ...
fn.addParamAttr(0, llvm.Attribute.get(context, llvm.Attribute.AttrKind.Alignment, 16));
fn.addParamAttr(0, llvm.Attribute.get(context, llvm.Attribute.AttrKind.Dereferenceable, 8));

// Type attributes: ByVal, ByRef, StructRet, ElementType, InAlloca, Preallocated
fn.addParamAttr(1, llvm.Attribute.get(context, llvm.Attribute.AttrKind.ByVal, pairType));
// declare void @f(ptr align 16 dereferenceable(8), ptr byval(%Pair))
```

If the value doesn't match the kind (for example, a type for `InReg` or no value for `Alignment`), `Attribute.get` throws `The attribute kind parameter is invalid`. Don't pass integer or type kinds as bare numbers to `addFnAttr`/`addParamAttr`; always go through `Attribute.get`.

> **10.0.1 and earlier:** integer and type attributes can't be created; `Attribute.get` throws for them. Only flag and string attributes work.

## Linking modules

```js
// Copy everything from src into dest. Returns true on FAILURE.
if (llvm.Linker.linkModules(dest, src)) {
    throw new Error('Linking failed');
}
```

The source module is consumed by linking: don't use `src` afterwards. Both modules must belong to the same `LLVMContext`.

You can also create a linker once and link several modules into the same destination:

```js
const linker = new llvm.Linker(dest);
for (const src of modules) {
    if (linker.linkInModule(src)) {
        throw new Error('Linking failed');
    }
}
```

In 10.0.1 and earlier, `linkInModule` always throws `Linker.linkInModule needs to be called with (src: Module)`. On those versions, use the static `linkModules`.

## Bitcode

```js
llvm.WriteBitcodeToFile(mod, 'out.bc');
```

`.bc` files can be run with `lli`, optimized with `opt`, compiled with `llc`, or linked with `clang out.bc -o program`.

## Parsing IR

```js
const diag = new llvm.SMDiagnostic();
const parsed = llvm.parseIRFile('input.ll', diag, context);   // .ll or .bc
if (parsed === null) {
    throw new Error('Could not parse input.ll');   // the details were printed to stderr
}
parsed.getFunction('main');
```

If the file is missing or isn't valid IR, `parseIRFile` prints the diagnostic to stderr (for example `parseIRFile: input.ll:3:5: error: expected instruction opcode`) and returns `null`.

> **Warning, 10.0.1 and earlier:** on failure, `parseIRFile` returns an empty `Module` object instead of `null`, and calling any method on it crashes the Node.js process (segmentation fault). On those versions, make sure the file exists and contains valid IR before parsing, for example by checking it with `llvm-as` first.

## Build configuration

```js
llvm.config.LLVM_VERSION_STRING;          // '23.1.6'
llvm.config.LLVM_VERSION_MAJOR;           // 23
llvm.config.LLVM_VERSION_MINOR;           // 1
llvm.config.LLVM_VERSION_PATCH;           // 6
llvm.config.LLVM_DEFAULT_TARGET_TRIPLE;   // e.g. 'x86_64-pc-linux-gnu'
llvm.config.LLVM_HOST_TRIPLE;
llvm.config.LLVM_ON_UNIX;                 // 1 on Unix-like systems, 0 on Windows
```

## Next steps

- [Code Generation](Code-Generation): compile to native code
- [Troubleshooting](Troubleshooting): common errors
- [LLVM intrinsics reference](https://llvm.org/docs/LangRef.html#intrinsic-functions)
- [LLVM attributes reference](https://llvm.org/docs/LangRef.html#function-attributes)

# Instructions

Instructions are created with `IRBuilder` at its current insertion point (see [Core Classes](Core-Classes#irbuilder)). Every `Create*` method that produces a value takes an optional **`name`** as its last argument, which becomes the `%name` in the IR. Use it: you can't rename instructions afterwards.

On this page, `a` and `b` are values of a matching type, and `i32 = builder.getInt32Ty()`.

## Terminators

Every basic block must end with exactly one terminator.

```js
builder.CreateRet(value);                     // ret i32 %value
builder.CreateRetVoid();                      // ret void
builder.CreateBr(targetBB);                   // br label %target
builder.CreateCondBr(cond, thenBB, elseBB);   // cond must be i1
builder.CreateUnreachable();                  // unreachable
```

### Switch

```js
const sw = builder.CreateSwitch(value, defaultBB, 2);   // 2 = expected number of cases (a hint)
sw.addCase(builder.getInt32(1), oneBB);
sw.addCase(builder.getInt32(2), twoBB);
```

### Indirect branch

```js
const ibr = builder.CreateIndirectBr(address, 2);
```

The bindings can't create `blockaddress` constants or add destinations to an `indirectbr`, so its use is limited.

## Arithmetic

| Integer | Floating point | Operation |
|---|---|---|
| `CreateAdd`, `CreateNSWAdd`, `CreateNUWAdd` | `CreateFAdd` | `a + b` |
| `CreateSub`, `CreateNSWSub`, `CreateNUWSub` | `CreateFSub` | `a - b` |
| `CreateMul`, `CreateNSWMul`, `CreateNUWMul` | `CreateFMul` | `a * b` |
| `CreateSDiv`, `CreateExactSDiv` | `CreateFDiv` | `a / b` (signed) |
| `CreateUDiv`, `CreateExactUDiv` | | `a / b` (unsigned) |
| `CreateSRem` | `CreateFRem` | `a % b` (signed) |
| `CreateURem` | | `a % b` (unsigned) |
| `CreateNeg`, `CreateNSWNeg` | `CreateFNeg` | `-a` |

```js
const sum = builder.CreateAdd(a, b, 'sum');
const avg = builder.CreateFDiv(x, llvm.ConstantFP.get(builder.getDoubleTy(), 2), 'avg');
```

- `NSW`/`NUW` ("no signed/unsigned wrap") tell the optimizer that overflow can't happen. If it does happen anyway, the result is poison.
- `Exact` division means the division has no remainder.
- Integer division by zero is undefined behavior. Add a check if your language defines it.

## Bitwise operations

```js
builder.CreateAnd(a, b);   // a & b
builder.CreateOr(a, b);    // a | b
builder.CreateXor(a, b);   // a ^ b
builder.CreateNot(a);      // ~a  (xor with -1)
builder.CreateShl(a, b);   // a << b
builder.CreateLShr(a, b);  // a >>> b  (logical: fills with zeros)
builder.CreateAShr(a, b);  // a >> b   (arithmetic: keeps the sign)
```

## Comparisons

All comparisons return an `i1`.

| Integer | Meaning | Float, ordered | Float, unordered |
|---|---|---|---|
| `CreateICmpEQ` | `==` | `CreateFCmpOEQ` | `CreateFCmpUEQ` |
| `CreateICmpNE` | `!=` | `CreateFCmpONE` | `CreateFCmpUNE` |
| `CreateICmpSLT` / `CreateICmpULT` | `<` | `CreateFCmpOLT` | `CreateFCmpULT` |
| `CreateICmpSLE` / `CreateICmpULE` | `<=` | `CreateFCmpOLE` | `CreateFCmpULE` |
| `CreateICmpSGT` / `CreateICmpUGT` | `>` | `CreateFCmpOGT` | `CreateFCmpUGT` |
| `CreateICmpSGE` / `CreateICmpUGE` | `>=` | `CreateFCmpOGE` | `CreateFCmpUGE` |

`S`/`U` choose signed or unsigned integer comparison. *Ordered* float comparisons are false if either operand is NaN, and *unordered* ones are true in that case. JavaScript's `!=` on numbers behaves like `CreateFCmpUNE`, and the other JavaScript comparisons behave like the ordered versions.

The `icmp` instruction returned by these methods is an `ICmpInst`, which has `getSameSign()`/`setSameSign(bool)` for the `samesign` flag.

Pointer checks:

```js
builder.CreateIsNull(p);      // p == null
builder.CreateIsNotNull(p);   // p != null
builder.CreatePtrDiff(i32, p, q);  // (p - q) / sizeof(i32), as i64
```

## Memory

```js
// Stack slot: %x = alloca i32
const x = builder.CreateAlloca(i32, null, 'x');

// Array of 10 on the stack: alloca i32, i32 10
const buf = builder.CreateAlloca(i32, builder.getInt32(10), 'buf');

builder.CreateStore(builder.getInt32(42), x);   // store i32 42, ptr %x
const v = builder.CreateLoad(i32, x, 'v');      // %v = load i32, ptr %x
```

Pointers are opaque, so `CreateLoad` and `CreateGEP` always take the element type. Put allocas in the function's entry block so that the optimizer can promote them to registers.

`AllocaInst.getAllocatedType()` returns the allocated type. `StoreInst` has `getValueOperand()`, `getPointerOperand()` and `getPointerOperandType()`.

### GetElementPtr (address arithmetic)

`GEP` computes an address and never touches memory. The first index steps over the pointer itself, as if it pointed to an array. The following indices go into the aggregate.

```js
// &array[i]                       (array: ptr to i32 elements)
const elem = builder.CreateInBoundsGEP(i32, array, [i], 'elem');

// &point->y                       (field 1 of %Point = { i32, i32 })
const y = builder.CreateInBoundsGEP(pointType, p, [builder.getInt32(0), builder.getInt32(1)], 'y');

// &points[3].y
const y3 = builder.CreateInBoundsGEP(pointType, points, [builder.getInt32(3), builder.getInt32(1)], 'y3');
```

Struct field indices must be `i32` constants. A single index can be passed without an array: `CreateGEP(i32, p, idx)`.

`CreateInBoundsGEP` adds `inbounds`, a promise that the address stays inside the allocated object. It doesn't check anything at run time: if the promise is broken, the result is poison. Use `CreateGEP` if you can't guarantee it. The optional fifth argument of `CreateInBoundsGEP` adds the `nuw` flag.

## Casts

```js
builder.CreateTrunc(v, builder.getInt8Ty());    // i32 -> i8
builder.CreateZExt(v, builder.getInt64Ty());    // i32 -> i64, zero fill
builder.CreateSExt(v, builder.getInt64Ty());    // i32 -> i64, sign fill

builder.CreateFPTrunc(d, builder.getFloatTy()); // double -> float
builder.CreateFPExt(f, builder.getDoubleTy());  // float -> double

builder.CreateFPToSI(d, i32);                   // double -> signed int
builder.CreateFPToUI(d, i32);                   // double -> unsigned int
builder.CreateSIToFP(v, builder.getDoubleTy()); // signed int -> double
builder.CreateUIToFP(v, builder.getDoubleTy()); // unsigned int -> double

builder.CreatePtrToInt(p, builder.getInt64Ty());
builder.CreateIntToPtr(n, builder.getPtrTy());
builder.CreateBitCast(v, builder.getFloatTy()); // same size, reinterpret bits (i32 <-> float)
builder.CreateAddrSpaceCast(p, builder.getPtrTy(1));
```

`BitCast` can't convert between pointers and integers. Use `PtrToInt`/`IntToPtr` for that.

Helpers that pick the right cast for you:

| Method | Does |
|---|---|
| `CreateIntCast(v, type, isSigned)` | `trunc`, `sext`/`zext`, or nothing |
| `CreateZExtOrTrunc` / `CreateSExtOrTrunc` | Extend or truncate to the target width |
| `CreateZExtOrBitCast` / `CreateSExtOrBitCast` / `CreateTruncOrBitCast` | Extend/truncate, or bitcast if the width already matches |
| `CreateFPCast(v, type)` | `fpext`, `fptrunc`, or nothing |
| `CreatePointerCast(v, type)` | `ptrtoint` or `addrspacecast` as needed |
| `CreatePointerBitCastOrAddrSpaceCast(v, type)` | `addrspacecast` if the address spaces differ |
| `CreateBitOrPointerCast(v, type)` | `bitcast`, `ptrtoint` or `inttoptr` |

## Aggregates as values

`extractvalue` and `insertvalue` work on struct or array *values* (SSA registers), not on memory.

```js
const x = builder.CreateExtractValue(pair, [0], 'x');       // pair.0
const inner = builder.CreateExtractValue(nested, [1, 2]);   // nested.1.2
const updated = builder.CreateInsertValue(pair, newX, [0]); // copy of pair with field 0 replaced
```

Building a struct value from scratch:

```js
let point = llvm.UndefValue.get(pointType);
point = builder.CreateInsertValue(point, xValue, [0]);
point = builder.CreateInsertValue(point, yValue, [1]);
```

## PHI and select

```js
// The value depends on the predecessor block
const phi = builder.CreatePHI(i32, 2, 'result');   // 2 = expected number of incoming values
phi.addIncoming(valueFromThen, thenBB);
phi.addIncoming(valueFromElse, elseBB);

// cond ? a : b, without branching
const max = builder.CreateSelect(builder.CreateICmpSGT(a, b), a, b, 'max');
```

`phi` instructions must come first in their block. Pass the block that *branches into* the phi's block, which isn't always the block where the value was computed.

`SelectInst` has `getCondition()`, `getTrueValue()`, `getFalseValue()` and the matching setters.

## Calls

```js
// A Function from this module
builder.CreateCall(fn, [a, b], 'r');
builder.CreateCall(fn);                       // no arguments

// A FunctionCallee from getOrInsertFunction (external declarations)
const printfType = llvm.FunctionType.get(i32, [builder.getPtrTy()], true);
const printf = mod.getOrInsertFunction('printf', printfType);
builder.CreateCall(printf, [builder.CreateGlobalString('%d\n'), value]);

// An explicit function type plus any callee value (indirect call through a pointer)
builder.CreateCall(fnType, fnPointer, [a, b], 'r');
```

Don't give a name to calls that return `void`. LLVM rejects a named `void` value.

## Exception handling

`invoke` calls a function that may unwind, and continues either at a normal destination or at a landing pad. The function using `invoke` needs a personality function.

```js
// declare i32 @__gxx_personality_v0(...)
const personality = mod.getOrInsertFunction('__gxx_personality_v0', llvm.FunctionType.get(i32, true));
fn.setPersonalityFn(personality.getCallee());

builder.CreateInvoke(mayThrow, okBB, lpadBB, [], 'r');

builder.SetInsertPoint(lpadBB);
const lpType = llvm.StructType.get(context, [builder.getPtrTy(), i32]);  // { ptr, i32 }
const lp = builder.CreateLandingPad(lpType, 0, 'lp');
lp.setCleanup(true);              // or lp.addClause(typeInfoConstant)
builder.CreateResume(lp);         // keep unwinding
```

`setPersonalityFn` takes a `Constant`. Pass `callee.getCallee()` for a `FunctionCallee`, or the `Function` itself.

## Atomics

```js
// atomicrmw add ptr %p, i32 1 seq_cst, align 4
builder.CreateAtomicRMW(
    llvm.AtomicRMWInst.BinOp.Add,
    p,
    builder.getInt32(1),
    4,                                          // alignment in bytes
    llvm.AtomicOrdering.SequentiallyConsistent
);
```

`llvm.AtomicRMWInst.BinOp` contains `Xchg`, `Add`, `Sub`, `And`, `Nand`, `Or`, `Xor`, `Max`, `Min`, `UMax`, `UMin`, `FAdd`, `FSub`, `FMax`, `FMin`, `FMaximum` and `FMinimum`.

`llvm.AtomicOrdering` contains `NotAtomic`, `Unordered`, `Monotonic`, `Acquire`, `Release`, `AcquireRelease` and `SequentiallyConsistent`.

There are no builder methods for `cmpxchg`, `fence` or atomic loads and stores yet.

## Freeze

```js
builder.CreateFreeze(v);   // turns poison/undef into an arbitrary but fixed value
```

## Next steps

- [Values & Constants](Values-Constants): operands for these instructions
- [Code Generation](Code-Generation): compile the result
- [Debug Info](Debug-Info): attach source locations to instructions

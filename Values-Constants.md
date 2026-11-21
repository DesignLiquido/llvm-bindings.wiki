# Values & Constants

Everything that can be an operand is a `Value`: function arguments, instruction results, constants, globals, functions and basic blocks.

```
Value
├── Argument
├── BasicBlock
└── User
    ├── Instruction          (AllocaInst, LoadInst, CallInst, PHINode, ...)
    └── Constant
        ├── ConstantInt, ConstantFP
        ├── ConstantArray, ConstantStruct, ConstantDataArray
        ├── ConstantPointerNull, UndefValue, ConstantExpr
        └── GlobalValue
            └── GlobalObject
                ├── GlobalVariable
                └── Function
```

## Value

`Value` declares `getType`, `hasName`, `getName`, `setName`, `deleteValue`, `replaceAllUsesWith`, `use_empty` and `user_empty`. Because of the [inheritance limitation](Core-Classes), only `getType()` works on most objects: almost every class re-declares it. The others throw `TypeError: Illegal invocation` on instructions, constants and functions. In practice:

- **Name values when you create them.** Every `Create*` method takes an optional `name` as its last argument: `builder.CreateAdd(a, b, 'sum')` gives `%sum`.
- **Name arguments with `setName`.** `Argument` re-declares it: `fn.getArg(0).setName('x')`.
- **Keep your own maps** (for example, variable name to `alloca`) instead of reading names back from LLVM.

```js
const sum = builder.CreateAdd(a, b, 'sum');
sum.getType().isIntegerTy(32);   // true
```

When both operands are constants, `IRBuilder` folds the operation, so `builder.CreateAdd(builder.getInt32(2), builder.getInt32(3))` returns the `ConstantInt` 5 and emits no instruction.

## Constant

```js
llvm.Constant.getNullValue(type);     // 0, 0.0, null, or zeroinitializer for aggregates
llvm.Constant.getAllOnesValue(type);  // -1 for integers (all bits set)
```

`getNullValue` is the simplest way to zero-initialize a global of any type, structs and arrays included.

## ConstantInt

```js
const i32 = builder.getInt32Ty();

const a = llvm.ConstantInt.get(i32, 42);
const b = llvm.ConstantInt.get(i32, -10, true);              // isSigned = true
const c = llvm.ConstantInt.get(i32, new llvm.APInt(32, 42));
const d = llvm.ConstantInt.get(context, new llvm.APInt(64, 9007199254740993n)); // i64 from a BigInt

const yes = llvm.ConstantInt.getTrue(context);   // i1 true
const no = llvm.ConstantInt.getFalse(context);   // i1 false

// Shortcuts through IRBuilder
builder.getInt1(true);
builder.getInt8(7);
builder.getInt16(1000);
builder.getInt32(42);
builder.getInt64(42);
builder.getIntN(24, 100);   // i24 100
```

JavaScript numbers are exact only up to `Number.MAX_SAFE_INTEGER` (2^53 − 1). For larger 64-bit values, pass a `BigInt` through `APInt`.

## ConstantFP

```js
const f64 = builder.getDoubleTy();

llvm.ConstantFP.get(f64, 3.14);
llvm.ConstantFP.get(builder.getFloatTy(), '1.5');        // parsed from a string
llvm.ConstantFP.get(f64, new llvm.APFloat(2.71));
llvm.ConstantFP.get(context, new llvm.APFloat(2.71));   // double
llvm.ConstantFP.getNaN(f64);
```

## Aggregate constants

```js
const i32 = builder.getInt32Ty();
const f64 = builder.getDoubleTy();

// [3 x i32] [i32 1, i32 2, i32 3]
const arrType = llvm.ArrayType.get(i32, 3);
const arr = llvm.ConstantArray.get(arrType, [builder.getInt32(1), builder.getInt32(2), builder.getInt32(3)]);

// %S { i32 42, double 3.14 }
const structType = llvm.StructType.create(context, [i32, f64], 'S');
const s = llvm.ConstantStruct.get(structType, [builder.getInt32(42), llvm.ConstantFP.get(f64, 3.14)]);

// c"Hello\00"  ([6 x i8]); pass false as the third argument to leave out the terminating zero
const str = llvm.ConstantDataArray.getString(context, 'Hello');
```

`llvm.ConstantDataArray.get(context, numbers)` always creates an **`i64`** array (`[N x i64]`). For other element types, use `ConstantArray.get` with constants of the type you need.

## Other constants

```js
llvm.ConstantPointerNull.get(builder.getPtrTy());               // ptr null
llvm.UndefValue.get(builder.getInt32Ty());                      // i32 undef
llvm.ConstantExpr.getBitCast(builder.getInt32(1), builder.getFloatTy()); // reinterpret bits
```

## APInt and APFloat

```js
new llvm.APInt(32, 42);            // unsigned
new llvm.APInt(64, -10, true);     // signed
new llvm.APInt(64, 2n ** 63n);     // BigInt

new llvm.APFloat(3.14);            // double precision
```

A `BigInt` passed to `APInt` must fit in 64 bits. Larger values throw `BigInt value does not fit in a 64-bit unsigned integer`, even when `numBits` is 128.

## Global variables

```js
// @counter = global i32 0
const counter = new llvm.GlobalVariable(
    mod,
    builder.getInt32Ty(),
    false,                                         // isConstant
    llvm.GlobalValue.LinkageTypes.ExternalLinkage,
    builder.getInt32(0),                           // initializer
    'counter'
);

// @table = internal constant [3 x i32] [i32 1, i32 2, i32 3]
const arrType = llvm.ArrayType.get(builder.getInt32Ty(), 3);
const table = new llvm.GlobalVariable(
    mod, arrType, true, llvm.GlobalValue.LinkageTypes.InternalLinkage,
    llvm.ConstantArray.get(arrType, [builder.getInt32(1), builder.getInt32(2), builder.getInt32(3)]),
    'table'
);

// @errno_like = external global i32   (declared here, defined elsewhere)
new llvm.GlobalVariable(mod, builder.getInt32Ty(), false, llvm.GlobalValue.LinkageTypes.ExternalLinkage, null, 'errno_like');
```

Always pass the module as the first argument. The constructor without a module creates a global that belongs to no module and never shows up in the output.

A global is a pointer. To read it, load through it with its value type:

```js
const value = builder.CreateLoad(builder.getInt32Ty(), counter, 'counter.val');
builder.CreateStore(builder.CreateAdd(value, builder.getInt32(1)), counter);
```

| Method | Description |
|---|---|
| `getType()` | Always `ptr` |
| `getValueType()` | Type of the stored value |
| `setInitializer(constant \| null)` | Set or remove the initializer |
| `removeFromParent()` / `eraseFromParent()` | Detach from the module / detach and delete |
| `addDebugInfo(diGlobalVarExpr)` | Attach debug info, see [Debug Info](Debug-Info) |

`mod.getGlobalVariable(name)` only finds globals with external linkage. Pass `true` as the second argument to include internal and private ones: `mod.getGlobalVariable('table', true)`.

## Global strings

```js
// @greeting = private unnamed_addr constant [6 x i8] c"Hello\00"
const greeting = builder.CreateGlobalString('Hello', 'greeting', 0, mod);
```

The result is a `GlobalVariable`, so it is already a `ptr` and can be passed straight to functions like `puts` or `printf`. `CreateGlobalStringPtr` does the same thing and is kept for older code. Both need an insertion point, or the module as the fourth argument.

## Example: constant struct with a nested array

```js
// @data = private constant %Record { i32 42, [3 x double] [1.1, 2.2, 3.3] }
const f64 = builder.getDoubleTy();
const arrType = llvm.ArrayType.get(f64, 3);
const recordType = llvm.StructType.create(context, [builder.getInt32Ty(), arrType], 'Record');

const init = llvm.ConstantStruct.get(recordType, [
    builder.getInt32(42),
    llvm.ConstantArray.get(arrType, [1.1, 2.2, 3.3].map((x) => llvm.ConstantFP.get(f64, x))),
]);

new llvm.GlobalVariable(mod, recordType, true, llvm.GlobalValue.LinkageTypes.PrivateLinkage, init, 'data');
```

## Next steps

- [Instructions](Instructions): computing values at run time
- [Types](Types): the types used above

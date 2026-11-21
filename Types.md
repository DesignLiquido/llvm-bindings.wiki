# Types

Every LLVM value has a type. Types are owned by an `LLVMContext` and are unique within it: asking twice for `i32` returns the same type.

```
Type
├── IntegerType      i1, i8, i32, i64, iN
├── (floating point) half, bfloat, float, double, x86_fp80, fp128, ppc_fp128
├── PointerType      ptr, ptr addrspace(N)
├── StructType       { i32, double }, %Named
├── ArrayType        [10 x i32]
├── VectorType       <4 x float>
├── FunctionType     i32 (i32, ptr)
└── (other)          void, label, metadata, token
```

## Integer types

```js
const i1 = llvm.Type.getInt1Ty(context);      // booleans
const i8 = llvm.Type.getInt8Ty(context);
const i16 = llvm.Type.getInt16Ty(context);
const i32 = llvm.Type.getInt32Ty(context);
const i64 = llvm.Type.getInt64Ty(context);
const i128 = llvm.Type.getInt128Ty(context);
const i256 = llvm.Type.getIntNTy(context, 256); // any width
const i24 = llvm.IntegerType.get(context, 24);  // same as getIntNTy

const alsoI32 = builder.getInt32Ty();          // shortcut through IRBuilder
```

LLVM integers have no sign. Signedness is chosen by the instruction (`sdiv` or `udiv`, `icmp slt` or `icmp ult`, `sext` or `zext`).

To check the width, use `isIntegerTy(bits)`. `IntegerType` has no `getBitWidth()`:

```js
i32.isIntegerTy();    // true
i32.isIntegerTy(32);  // true
i32.isIntegerTy(64);  // false
```

## Floating-point types

```js
llvm.Type.getHalfTy(context);      // half      (16-bit IEEE)
llvm.Type.getBFloatTy(context);    // bfloat    (16-bit brain float)
llvm.Type.getFloatTy(context);     // float     (32-bit IEEE)
llvm.Type.getDoubleTy(context);    // double    (64-bit IEEE)
llvm.Type.getX86_FP80Ty(context);  // x86_fp80  (x87 80-bit)
llvm.Type.getFP128Ty(context);     // fp128     (128-bit IEEE)
llvm.Type.getPPC_FP128Ty(context); // ppc_fp128 (PowerPC double-double)
```

## Other primitive types

```js
llvm.Type.getVoidTy(context);      // return type of procedures
llvm.Type.getLabelTy(context);     // type of basic blocks
llvm.Type.getMetadataTy(context);
llvm.Type.getTokenTy(context);
```

## Pointer types

Since LLVM 18 all pointers are **opaque**: a pointer is just `ptr` and doesn't record what it points to. Instructions that read memory take the element type explicitly, for example `CreateLoad(i32, p)` and `CreateGEP(structTy, p, ...)`.

```js
const ptr = llvm.PointerType.get(context, 0);      // ptr
const ptrAS1 = llvm.PointerType.get(context, 1);   // ptr addrspace(1)
const same = llvm.PointerType.getUnqual(context);  // ptr (address space 0)
const viaBuilder = builder.getPtrTy();             // ptr

ptr.isPointerTy();  // true
ptr.isOpaque();     // always true
```

Older helpers such as `llvm.Type.getInt8PtrTy(context)`, `getInt32PtrTy`, `type.getPointerTo()` and `builder.getInt8PtrTy()` still exist and all return the same opaque `ptr`. The typed-pointer APIs (`PointerType.get(elementType, ...)`, `getNonOpaquePointerElementType()`) no longer exist.

## Struct types

```js
const i32 = builder.getInt32Ty();
const f64 = builder.getDoubleTy();

// Named struct with a body:  %Point = type { i32, i32 }
const point = llvm.StructType.create(context, [i32, i32], 'Point');

// Packed struct (no padding):  %Packed = type <{ i8, i32 }>
const packed = llvm.StructType.create(context, [builder.getInt8Ty(), i32], 'Packed', true);

// Opaque struct first, body later (for recursive types such as linked lists)
const node = llvm.StructType.create(context, 'Node');
node.setBody([i32, builder.getPtrTy()]);

// Literal (anonymous) struct:  { i32, double }
const pair = llvm.StructType.get(context, [i32, f64]);
```

| Method | Description |
|---|---|
| `StructType.create(context, name)` | Named opaque struct, with no body yet |
| `StructType.create(context, elements, name, isPacked?)` | Named struct with a body |
| `StructType.get(context, elements?)` | Literal struct, unique by its contents |
| `setBody(elements)` | Set the fields of an opaque struct |
| `setName(name)`, `getName()`, `hasName()` | Name handling (literal structs have no name) |
| `isOpaque()` | `true` while no body has been set |
| `isPacked()` | `true` for packed structs |
| `isLiteral()` | `true` for structs from `StructType.get` |
| `getPointerTo(addrSpace?)` | `ptr` |

## Array types

```js
const arr = llvm.ArrayType.get(builder.getInt32Ty(), 10);  // [10 x i32]

arr.getNumElements();                            // 10
arr.getElementType();                            // i32
llvm.ArrayType.isValidElementType(builder.getInt32Ty()); // true
```

## Vector types

`VectorType` exists so that vector values can be wrapped, but there is no factory method for it yet. You can't create `<4 x float>` directly from JavaScript.

## Function types

```js
const i32 = builder.getInt32Ty();

// i32 (i32, i32)
const binary = llvm.FunctionType.get(i32, [i32, i32], false);

// i32 (ptr, ...)   like printf
const variadic = llvm.FunctionType.get(i32, [builder.getPtrTy()], true);

// void ()
const noArgs = llvm.FunctionType.get(builder.getVoidTy(), false);
```

## Inspecting types

`Type` offers many queries, but only objects that are plain `Type` (from `getFloatTy`, `getDoubleTy`, `getVoidTy` and so on) can call all of them. Subclass objects only have the methods they define themselves; see the [note on inheritance](Core-Classes). For example, `IntegerType` only has `isIntegerTy`, `isStructTy`, `isVoidTy` and `getTypeID`.

**`getTypeID()` works on every type**, so it is the safest way to branch on a type:

```js
function describe(type) {
    switch (type.getTypeID()) {
        case llvm.Type.TypeID.IntegerTyID: return 'integer';
        case llvm.Type.TypeID.FloatTyID:
        case llvm.Type.TypeID.DoubleTyID:  return 'floating point';
        case llvm.Type.TypeID.PointerTyID: return 'pointer';
        case llvm.Type.TypeID.StructTyID:  return 'struct';
        case llvm.Type.TypeID.ArrayTyID:   return 'array';
        case llvm.Type.TypeID.FunctionTyID: return 'function';
        case llvm.Type.TypeID.VoidTyID:    return 'void';
        default: return 'other';
    }
}
```

`llvm.Type.TypeID` contains `HalfTyID`, `BFloatTyID`, `FloatTyID`, `DoubleTyID`, `X86_FP80TyID`, `FP128TyID`, `PPC_FP128TyID`, `VoidTyID`, `LabelTyID`, `MetadataTyID`, `TokenTyID`, `IntegerTyID`, `FunctionTyID`, `PointerTyID`, `StructTyID`, `ArrayTyID`, `FixedVectorTyID` and `ScalableVectorTyID`.

Queries available on a plain `Type`:

| Category | Methods |
|---|---|
| Kind | `isVoidTy`, `isIntegerTy(bits?)`, `isFloatingPointTy`, `isPointerTy`, `isStructTy`, `isArrayTy`, `isVectorTy`, `isFunctionTy`, `isLabelTy`, `isMetadataTy`, `isTokenTy` |
| Float kind | `isHalfTy`, `isBFloatTy`, `isFloatTy`, `isDoubleTy`, `isX86_FP80Ty`, `isFP128Ty`, `isPPC_FP128Ty` |
| Properties | `isFirstClassType`, `isSingleValueType`, `isAggregateType`, `isEmptyTy`, `getPrimitiveSizeInBits` |

To compare two types, use `llvm.Type.isSameType(a, b)`. Because types are unique within a context, this is an identity check.

## DataLayout

A `DataLayout` describes the sizes and alignments used by a target. Get the right one from the target machine (`targetMachine.createDataLayout()`, see [Code Generation](Code-Generation)) or build it from a string:

```js
const dl = new llvm.DataLayout('e-m:e-p270:32:32-p271:32:32-p272:64:64-i64:64-i128:128-f80:128-n8:16:32:64-S128');

dl.getTypeAllocSize(builder.getInt32Ty());   // 4
dl.getStringRepresentation();                // the string above
mod.setDataLayout(dl);
```

`getTypeAllocSize` works for every type, including structs, so it is also the way to get the size of an `IntegerType` or `StructType`.

Common parts of a layout string:

| Part | Meaning |
|---|---|
| `e` / `E` | Little-endian / big-endian |
| `m:e` | ELF name mangling (`m:o` for Mach-O, `m:w` for Windows COFF) |
| `p:64:64` | Pointer size and alignment in bits |
| `i64:64` | 64-bit integers are 64-bit aligned |
| `f80:128` | `x86_fp80` is 128-bit aligned |
| `n8:16:32:64` | Native integer widths |
| `S128` | Natural stack alignment of 128 bits |

The full grammar is in the [LLVM Language Reference](https://llvm.org/docs/LangRef.html#data-layout).

## Example: nested aggregate

```js
// %Outer = type { i32, %Inner, [256 x i8] }
// %Inner = type { double, i32 }
const inner = llvm.StructType.create(context, [builder.getDoubleTy(), builder.getInt32Ty()], 'Inner');
const buffer = llvm.ArrayType.get(builder.getInt8Ty(), 256);
const outer = llvm.StructType.create(context, [builder.getInt32Ty(), inner, buffer], 'Outer');

const dl = new llvm.DataLayout('e-m:e-p270:32:32-p271:32:32-p272:64:64-i64:64-i128:128-f80:128-n8:16:32:64-S128');
console.log(dl.getTypeAllocSize(outer));  // 280
```

## Next steps

- [Values & Constants](Values-Constants): creating values of these types
- [Instructions](Instructions): load, store, GEP and casts

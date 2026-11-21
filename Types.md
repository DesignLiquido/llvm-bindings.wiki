# Types

LLVM's type system represents the data types used in your code.

## Type Hierarchy

`
Type
├── Void
├── Integer
├── Float
├── Pointer
├── Struct
├── Array
├── Vector
└── Function
`

## Primitive Types

### Integer Types

`javascript
// Create integer types
const i1 = llvm.Type.getInt1Ty(context);      // 1-bit integer (boolean)
const i8 = llvm.Type.getInt8Ty(context);      // 8-bit integer
const i16 = llvm.Type.getInt16Ty(context);    // 16-bit integer
const i32 = llvm.Type.getInt32Ty(context);    // 32-bit integer
const i64 = llvm.Type.getInt64Ty(context);    // 64-bit integer
const i128 = llvm.Type.getInt128Ty(context);  // 128-bit integer

// Create arbitrary width integer
const i256 = llvm.Type.getIntNTy(context, 256);

// Or using IRBuilder
const i32 = builder.getInt32Ty();
`

### Floating Point Types

`javascript
const halfTy = llvm.Type.getHalfTy(context);       // half (16-bit)
const bfloatTy = llvm.Type.getBFloatTy(context);   // bfloat
const floatTy = llvm.Type.getFloatTy(context);     // float (32-bit)
const doubleTy = llvm.Type.getDoubleTy(context);   // double (64-bit)
const x86_fp80Ty = llvm.Type.getX86_FP80Ty(context); // x87 80-bit
const fp128Ty = llvm.Type.getFP128Ty(context);     // 128-bit FP
`

### Other Primitive Types

`javascript
const voidTy = llvm.Type.getVoidTy(context);
const labelTy = llvm.Type.getLabelTy(context);
const metadataTy = llvm.Type.getMetadataTy(context);
const tokenTy = llvm.Type.getTokenTy(context);
`

## Pointer Type

Represents a memory address (opaque in LLVM 15+).

`javascript
// Create opaque pointer
const ptr = llvm.PointerType.get(context, 0);
const unqualPtr = llvm.PointerType.getUnqual(context);

// Or via convenience methods on Type
const ptr = llvm.Type.getInt8PtrTy(context);
const ptr = builder.getPtrTy();

// Check if type is pointer
if (type.isPointerTy()) {
    console.log('Type is a pointer');
}
`

**Opaque Pointers (LLVM 15+):**

Opaque pointers in LLVM 15+ don't carry element type information:

`javascript
const ptr = llvm.PointerType.get(context, 0);  // Address space 0
console.log(ptr.isOpaque());                   // true
`

**Compatibility:**

For typed-pointer code (pre-LLVM 15), use compatibility helpers:

`javascript
// These still work and return opaque pointers
const ptr = llvm.PointerType.getUnqual(context);
const ptr = llvm.Type.getInt8PtrTy(context);
`

## Integer Type

Represents a fixed-width integer.

`javascript
// Create IntegerType
const i32 = llvm.IntegerType.get(context, 32);

// Get bit width
const bits = i32.isIntegerTy();  // Returns 32
`

## Struct Type

Represents an aggregate type combining multiple fields.

`javascript
// Create named struct (initially empty)
const myStruct = llvm.StructType.create(context, 'MyStruct');

// Create struct with fields
const pointStruct = llvm.StructType.create(
    context,
    [
        llvm.Type.getInt32Ty(context),    // x
        llvm.Type.getInt32Ty(context)     // y
    ],
    'Point'
);

// Create packed struct (no padding between fields)
const packed = llvm.StructType.create(
    context,
    [
        llvm.Type.getInt8Ty(context),
        llvm.Type.getInt32Ty(context)
    ],
    'PackedData',
    true  // isPacked
);

// Set body later
const fwdDeclare = llvm.StructType.create(context, 'Forward');
fwdDeclare.setBody([
    llvm.Type.getInt32Ty(context),
    llvm.Type.getFloatTy(context)
]);

// Query struct properties
console.log(pointStruct.getName());        // 'Point'
console.log(pointStruct.isOpaque());       // false
console.log(pointStruct.isPacked());       // false
console.log(pointStruct.isLiteral());      // false
`

**Struct Methods:**

| Method | Description |
|--------|-------------|
| create(context, name) | Create empty struct |
| create(context, fields, name, packed) | Create with fields |
| get(context) | Get literal struct |
| setBody(fields) | Set struct fields |
| setName(name) | Set struct name |
| getName() | Get struct name |
| hasName() | Check if named |
| isOpaque() | Check if opaque (no body) |
| isPacked() | Check if packed |
| isLiteral() | Check if literal |

## Array Type

Represents a fixed-size array.

`javascript
// Create array: [10 x i32]
const arrayType = llvm.ArrayType.get(
    llvm.Type.getInt32Ty(context),
    10
);

// Query array type
console.log(arrayType.getNumElements());   // 10
console.log(arrayType.getElementType());   // i32
`

## Vector Type

Represents a SIMD vector.

`javascript
// Vector types are typically created as:
// <4 x float> (4 32-bit floats)
// <8 x i32> (8 32-bit integers)

// Most commonly used through constants
// Vector operations are supported through IRBuilder instructions
`

## Function Type

Represents a function signature.

`javascript
// Create function type: i32 func(i32, i32)
const returnType = llvm.Type.getInt32Ty(context);
const paramTypes = [
    llvm.Type.getInt32Ty(context),
    llvm.Type.getInt32Ty(context)
];
const funcType = llvm.FunctionType.get(returnType, paramTypes, false);

// Variadic function: i32 func(i32, ...)
const variadicType = llvm.FunctionType.get(returnType, paramTypes, true);

// No parameters: void func()
const noParamType = llvm.FunctionType.get(
    llvm.Type.getVoidTy(context),
    [],
    false
);
`

## Type Queries

**Type Identification Methods:**

`javascript
// Check type category
type.isVoidTy()           // Check if void
type.isIntegerTy()        // Check if any integer
type.isIntegerTy(32)      // Check if i32
type.isFloatingPointTy()  // Check if any float
type.isPointerTy()        // Check if pointer
type.isOpaquePointerTy()  // Check if opaque pointer
type.isStructTy()         // Check if struct
type.isArrayTy()          // Check if array
type.isFunctionTy()       // Check if function
type.isVectorTy()         // Check if vector

// Type properties
type.getTypeID()          // Get type ID
type.getPrimitiveSizeInBits()  // Get size in bits
type.isFirstClassType()   // Can be used as value
type.isAggregateType()    // Is aggregate (struct/array)
`

**Type ID Constants:**

`javascript
llvm.Type.TypeID.VoidTyID
llvm.Type.TypeID.IntegerTyID
llvm.Type.TypeID.FloatTyID
llvm.Type.TypeID.DoubleTyID
llvm.Type.TypeID.PointerTyID
llvm.Type.TypeID.StructTyID
llvm.Type.TypeID.ArrayTyID
llvm.Type.TypeID.FunctionTyID
llvm.Type.TypeID.FixedVectorTyID
llvm.Type.TypeID.ScalableVectorTyID
// ... and more
`

## Type Comparisons

`javascript
// Check if two types are the same
if (llvm.Type.isSameType(type1, type2)) {
    console.log('Types are identical');
}
`

## DataLayout

Describes how data types are laid out in memory.

`javascript
const layout = new llvm.DataLayout(
    'e-m:e-i64:64-f80:128-n8:16:32:64-S128'
);

// Get type size
const i32Size = layout.getTypeAllocSize(llvm.Type.getInt32Ty(context));
console.log(i32Size);  // 4 bytes

// String representation
console.log(layout.getStringRepresentation());
`

**DataLayout String Format:**

- e - little endian
- E - big endian
- m:e - name mangling (ELF)
- i64:64 - 64-bit integers aligned to 64 bits
- 80:128 - 80-bit floats aligned to 128 bits
- 
8:16:32:64 - native integer widths
- S128 - stack alignment

## Example: Complex Type Definition

`javascript
// Define: { i32, { double, i32 }, i8[256] }
const innerStruct = llvm.StructType.create(
    context,
    [
        llvm.Type.getDoubleTy(context),
        llvm.Type.getInt32Ty(context)
    ],
    'Inner'
);

const arrayType = llvm.ArrayType.get(
    llvm.Type.getInt8Ty(context),
    256
);

const outerStruct = llvm.StructType.create(
    context,
    [
        llvm.Type.getInt32Ty(context),
        innerStruct,
        arrayType
    ],
    'Outer'
);

// Get size
const dataLayout = new llvm.DataLayout('e-m:e-i64:64-f80:128-n8:16:32:64-S128');
const size = dataLayout.getTypeAllocSize(outerStruct);
console.log('Size of Outer struct:', size, 'bytes');
`

## Next Steps

- Learn about [Values & Constants](Values-Constants) to work with typed values
- Review [Instructions](Instructions) for type usage in instructions
- Check [Core Classes](Core-Classes) for more context on types

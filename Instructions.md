# Instructions

Instructions are the atomic operations in LLVM IR. They are created through the IRBuilder.

## Terminator Instructions

Terminators end a basic block and control flow to other blocks.

### Return

`javascript
// Return void
builder.CreateRetVoid();

// Return value
const result = builder.getInt32(42);
builder.CreateRet(result);
`

### Branch

Unconditional and conditional branches:

`javascript
// Unconditional branch
builder.CreateBr(targetBB);

// Conditional branch
const condition = builder.CreateICmpEQ(a, b);
builder.CreateCondBr(condition, thenBB, elseBB);
`

### Switch

Multi-way branch:

`javascript
const switchInst = builder.CreateSwitch(value, defaultBB, numCases);
switchInst.addCase(llvm.ConstantInt.get(i32, 1), case1BB);
switchInst.addCase(llvm.ConstantInt.get(i32, 2), case2BB);
`

### Invoke

Call a function that may throw:

`javascript
const invokeInst = builder.CreateInvoke(
    function,
    normalDestBB,
    unwindDestBB,
    [arg1, arg2]
);
`

### Unreachable

Mark code as unreachable:

`javascript
builder.CreateUnreachable();
`

## Binary Operations

### Arithmetic

`javascript
// Integer arithmetic
builder.CreateAdd(a, b)         // a + b
builder.CreateNSWAdd(a, b)      // a + b (no signed wrap)
builder.CreateNUWAdd(a, b)      // a + b (no unsigned wrap)
builder.CreateSub(a, b)         // a - b
builder.CreateMul(a, b)         // a * b
builder.CreateSDiv(a, b)        // a / b (signed)
builder.CreateUDiv(a, b)        // a / b (unsigned)
builder.CreateSRem(a, b)        // a % b (signed)
builder.CreateURem(a, b)        // a % b (unsigned)

// Floating point arithmetic
builder.CreateFAdd(a, b)        // a + b (float)
builder.CreateFSub(a, b)        // a - b (float)
builder.CreateFMul(a, b)        // a * b (float)
builder.CreateFDiv(a, b)        // a / b (float)
builder.CreateFRem(a, b)        // a % b (float)
`

### Bitwise Operations

`javascript
builder.CreateAnd(a, b)         // a & b
builder.CreateOr(a, b)          // a | b
builder.CreateXor(a, b)         // a ^ b
builder.CreateShl(a, b)         // a << b
builder.CreateAShr(a, b)        // a >> b (arithmetic)
builder.CreateLShr(a, b)        // a >> b (logical)
builder.CreateNeg(a)            // -a (integer negation)
builder.CreateFNeg(a)           // -a (float negation)
builder.CreateNot(a)            // ~a (bitwise NOT)
`

## Memory Operations

### Allocation

`javascript
// Allocate 1 element
const ptr = builder.CreateAlloca(llvm.Type.getInt32Ty(context));

// Allocate array of 10 elements
const arraySize = builder.getInt32(10);
const arrayPtr = builder.CreateAlloca(llvm.Type.getInt32Ty(context), arraySize);
`

### Load and Store

`javascript
// Store value
const value = builder.getInt32(42);
builder.CreateStore(value, ptr);

// Load value
const loaded = builder.CreateLoad(llvm.Type.getInt32Ty(context), ptr);
`

### Get Element Pointer

Access elements in arrays and structs:

`javascript
// Array access: arr[5]
const index = builder.getInt32(5);
const elemPtr = builder.CreateGEP(elementType, arrPtr, [index]);

// Struct field access: struct.field1
const fieldIdx = builder.getInt32(1);
const fieldPtr = builder.CreateGEP(structType, structPtr, [fieldIdx]);

// Nested access: struct[2].field
const indices = [builder.getInt32(2), builder.getInt32(1)];
const nestedPtr = builder.CreateGEP(structType, basePtr, indices);

// Bounds-checked GEP
const elemPtr = builder.CreateInBoundsGEP(elementType, arrPtr, [index]);
`

## Comparison Operations

### Integer Comparisons

`javascript
builder.CreateICmpEQ(a, b)      // a == b (equal)
builder.CreateICmpNE(a, b)      // a != b (not equal)
builder.CreateICmpSLT(a, b)     // a < b (signed)
builder.CreateICmpSLE(a, b)     // a <= b (signed)
builder.CreateICmpSGT(a, b)     // a > b (signed)
builder.CreateICmpSGE(a, b)     // a >= b (signed)
builder.CreateICmpULT(a, b)     // a < b (unsigned)
builder.CreateICmpULE(a, b)     // a <= b (unsigned)
builder.CreateICmpUGT(a, b)     // a > b (unsigned)
builder.CreateICmpUGE(a, b)     // a >= b (unsigned)
`

### Floating Point Comparisons

`javascript
builder.CreateFCmpOEQ(a, b)     // a == b (ordered)
builder.CreateFCmpONE(a, b)     // a != b (ordered)
builder.CreateFCmpOLT(a, b)     // a < b (ordered)
builder.CreateFCmpOLE(a, b)     // a <= b (ordered)
builder.CreateFCmpOGT(a, b)     // a > b (ordered)
builder.CreateFCmpOGE(a, b)     // a >= b (ordered)
builder.CreateFCmpUEQ(a, b)     // a == b (unordered)
builder.CreateFCmpUNE(a, b)     // a != b (unordered)
builder.CreateFCmpULT(a, b)     // a < b (unordered)
builder.CreateFCmpULE(a, b)     // a <= b (unordered)
builder.CreateFCmpUGT(a, b)     // a > b (unordered)
builder.CreateFCmpUGE(a, b)     // a >= b (unordered)
`

## Cast Operations

### Type Conversions

`javascript
// Integer truncation: i64 -> i32
builder.CreateTrunc(value, destType);

// Zero extension: i32 -> i64
builder.CreateZExt(value, destType);

// Sign extension: i32 -> i64
builder.CreateSExt(value, destType);

// Floating point truncation: double -> float
builder.CreateFPTrunc(value, destType);

// Floating point extension: float -> double
builder.CreateFPExt(value, destType);

// Float to integer
builder.CreateFPToSI(value, destType);    // signed
builder.CreateFPToUI(value, destType);    // unsigned

// Integer to float
builder.CreateSIToFP(value, destType);    // signed
builder.CreateUIToFP(value, destType);    // unsigned

// Pointer conversions
builder.CreateIntToPtr(value, destType);
builder.CreatePtrToInt(value, destType);

// Bitcast (no conversion, same bits different type)
builder.CreateBitCast(value, destType);

// Address space cast
builder.CreateAddrSpaceCast(value, destType);
`

**Convenience Methods:**

`javascript
builder.CreateZExtOrTrunc(value, destType);
builder.CreateSExtOrTrunc(value, destType);
builder.CreateZExtOrBitCast(value, destType);
builder.CreateSExtOrBitCast(value, destType);
builder.CreateTruncOrBitCast(value, destType);
builder.CreatePointerCast(value, destType);
builder.CreateIntCast(value, destType, isSigned);
builder.CreateFPCast(value, destType);
`

## Aggregate Operations

### Extract Value

`javascript
// Extract field from struct: struct.field1
const value = builder.CreateExtractValue(structValue, [1]);

// Extract from nested: struct[2].field
const nested = builder.CreateExtractValue(structValue, [2, 1]);
`

### Insert Value

`javascript
// Insert into struct
const updated = builder.CreateInsertValue(
    structValue,
    newFieldValue,
    [1]  // indices
);

// Insert into nested structure
const updated = builder.CreateInsertValue(
    structValue,
    newValue,
    [2, 1]
);
`

### PHI Nodes

For values that come from multiple paths:

`javascript
const phi = builder.CreatePHI(llvm.Type.getInt32Ty(context), 2);

// Add incoming values from different blocks
phi.addIncoming(value1, block1);
phi.addIncoming(value2, block2);

// Use the phi node
const result = builder.CreateAdd(phi, builder.getInt32(10));
`

## Function Calls

### Direct Calls

`javascript
// Call with no arguments
builder.CreateCall(function);

// Call with arguments
builder.CreateCall(function, [arg1, arg2]);

// Call by function callee
const callee = module.getOrInsertFunction('func_name', funcType);
builder.CreateCall(callee, [arg1, arg2]);
`

### Select Instruction

Conditional value selection:

`javascript
const result = builder.CreateSelect(condition, trueValue, falseValue);
// Equivalent to: condition ? trueValue : falseValue
`

## Atomic Operations

### Atomic RMW

`javascript
const result = builder.CreateAtomicRMW(
    llvm.AtomicRMWInst.BinOp.Add,  // Operation
    ptr,                            // Pointer
    value,                          // Value to operate with
    4,                              // Alignment
    llvm.AtomicOrdering.SequentiallyConsistent
);
`

**Atomic Operations Available:**

`javascript
llvm.AtomicRMWInst.BinOp.Xchg       // Exchange
llvm.AtomicRMWInst.BinOp.Add        // Add
llvm.AtomicRMWInst.BinOp.Sub        // Subtract
llvm.AtomicRMWInst.BinOp.And        // Bitwise AND
llvm.AtomicRMWInst.BinOp.Nand       // Bitwise NAND
llvm.AtomicRMWInst.BinOp.Or         // Bitwise OR
llvm.AtomicRMWInst.BinOp.Xor        // Bitwise XOR
llvm.AtomicRMWInst.BinOp.Max        // Maximum (signed)
llvm.AtomicRMWInst.BinOp.Min        // Minimum (signed)
llvm.AtomicRMWInst.BinOp.UMax       // Maximum (unsigned)
llvm.AtomicRMWInst.BinOp.UMin       // Minimum (unsigned)
llvm.AtomicRMWInst.BinOp.FAdd       // Float Add
llvm.AtomicRMWInst.BinOp.FSub       // Float Subtract
llvm.AtomicRMWInst.BinOp.FMax       // Float Maximum
llvm.AtomicRMWInst.BinOp.FMin       // Float Minimum
`

## Exception Handling

### Landing Pad

Catch exceptions:

`javascript
const landingPad = builder.CreateLandingPad(
    llvm.Type.getInt8PtrTy(context),
    1  // numClauses
);
landingPad.setCleanup(true);
`

## Next Steps

- Learn about [Values & Constants](Values-Constants) for value types
- Review [Core Classes](Core-Classes) for context and builders
- Check [Debug Info](Debug-Info) for adding debugging information

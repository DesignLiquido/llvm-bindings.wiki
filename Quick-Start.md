# Quick Start

This guide shows you how to get started with llvm-bindings through practical examples.

## Installation

`javascript
// Install via npm or yarn
npm install @designliquido/llvm-bindings
// or
yarn add @designliquido/llvm-bindings
`

## Basic Setup

`javascript
import llvm from 'llvm-bindings';

// Create an LLVM context and module
const context = new llvm.LLVMContext();
const module = new llvm.Module('my_module', context);

// Create an IR builder for constructing instructions
const builder = new llvm.IRBuilder(context);
`

## Example 1: Create a Simple Function

Create a function that adds two integers:

`javascript
import llvm from 'llvm-bindings';

const context = new llvm.LLVMContext();
const module = new llvm.Module('add_example', context);
const builder = new llvm.IRBuilder(context);

// Define function signature: i32 add(i32, i32)
const returnType = llvm.Type.getInt32Ty(context);
const paramTypes = [llvm.Type.getInt32Ty(context), llvm.Type.getInt32Ty(context)];
const functionType = llvm.FunctionType.get(returnType, paramTypes, false);

// Create the function
const addFunc = llvm.Function.Create(
    functionType,
    llvm.GlobalValue.LinkageTypes.ExternalLinkage,
    'add',
    module
);

// Create entry basic block
const entryBB = llvm.BasicBlock.Create(context, 'entry', addFunc);
builder.SetInsertPoint(entryBB);

// Get function arguments
const a = addFunc.getArg(0);
const b = addFunc.getArg(1);

// Create add instruction and return
const result = builder.CreateAdd(a, b);
builder.CreateRet(result);

// Verify function
if (llvm.verifyFunction(addFunc)) {
    console.error('Function verification failed');
    process.exit(1);
}

// Print the generated IR
console.log(module.print());
`

Output:
`
; ModuleID = 'add_example'

define i32 @add(i32 %0, i32 %1) {
entry:
  %2 = add i32 %0, %1
  ret i32 %2
}
`

## Example 2: Create a Conditional Branch

`javascript
// Function signature: void conditional(i32)
const voidType = llvm.Type.getVoidTy(context);
const i32Type = llvm.Type.getInt32Ty(context);

const funcType = llvm.FunctionType.get(voidType, [i32Type], false);
const conditionalFunc = llvm.Function.Create(
    funcType,
    llvm.GlobalValue.LinkageTypes.ExternalLinkage,
    'conditional',
    module
);

// Create basic blocks
const entryBB = llvm.BasicBlock.Create(context, 'entry', conditionalFunc);
const trueBB = llvm.BasicBlock.Create(context, 'true_block');
const falseBB = llvm.BasicBlock.Create(context, 'false_block');
const mergeBB = llvm.BasicBlock.Create(context, 'merge_block');

// Add blocks to function
conditionalFunc.addBasicBlock(trueBB);
conditionalFunc.addBasicBlock(falseBB);
conditionalFunc.addBasicBlock(mergeBB);

// Entry block: check if argument > 10
builder.SetInsertPoint(entryBB);
const arg = conditionalFunc.getArg(0);
const condition = builder.CreateICmpSGT(arg, builder.getInt32(10));
builder.CreateCondBr(condition, trueBB, falseBB);

// True block
builder.SetInsertPoint(trueBB);
builder.CreateBr(mergeBB);

// False block
builder.SetInsertPoint(falseBB);
builder.CreateBr(mergeBB);

// Merge block
builder.SetInsertPoint(mergeBB);
builder.CreateRetVoid();

console.log(module.print());
`

## Example 3: Work with Structs

`javascript
// Create a struct type: { i32, double }
const structType = llvm.StructType.create(
    context,
    [llvm.Type.getInt32Ty(context), llvm.Type.getDoubleTy(context)],
    'Point'
);

// Create a function that uses the struct
const funcType = llvm.FunctionType.get(
    llvm.Type.getInt32Ty(context),
    [structType],
    false
);

const func = llvm.Function.Create(
    funcType,
    llvm.GlobalValue.LinkageTypes.ExternalLinkage,
    'get_x',
    module
);

const entryBB = llvm.BasicBlock.Create(context, 'entry', func);
builder.SetInsertPoint(entryBB);

// Extract the first element (x coordinate)
const structArg = func.getArg(0);
const xValue = builder.CreateExtractValue(structArg, [0]);
builder.CreateRet(xValue);
`

## Common Patterns

### Creating Constants

`javascript
// Integer constants
const i32_5 = builder.getInt32(5);
const i64_100 = builder.getInt64(100);
const i1_true = builder.getTrue();
const i1_false = builder.getFalse();

// Floating point constants
const floatConst = llvm.ConstantFP.get(llvm.Type.getFloatTy(context), 3.14);

// Null pointer
const nullPtr = llvm.ConstantPointerNull.get(
    llvm.PointerType.getUnqual(context)
);
`

### Memory Operations

`javascript
// Allocate memory
const ptr = builder.CreateAlloca(llvm.Type.getInt32Ty(context));

// Store value
const value = builder.getInt32(42);
builder.CreateStore(value, ptr);

// Load value
const loaded = builder.CreateLoad(llvm.Type.getInt32Ty(context), ptr);
`

### Type Conversions

`javascript
// Convert i32 to i64 (sign extension)
const i32Val = builder.getInt32(10);
const i64Val = builder.CreateSExt(i32Val, llvm.Type.getInt64Ty(context));

// Convert double to i32
const doubleVal = llvm.ConstantFP.get(llvm.Type.getDoubleTy(context), 3.14);
const intVal = builder.CreateFPToSI(doubleVal, llvm.Type.getInt32Ty(context));

// Bitcast
const ptrVal = llvm.ConstantPointerNull.get(
    llvm.PointerType.getUnqual(context)
);
const bitCasted = builder.CreateBitCast(ptrVal, llvm.Type.getInt64Ty(context));
`

## Verifying Your IR

Always verify your generated IR:

`javascript
// Verify function
if (llvm.verifyFunction(func)) {
    console.error('Function verification failed');
}

// Verify entire module
if (llvm.verifyModule(module)) {
    console.error('Module verification failed');
}
`

## Next Steps

- Explore [Core Classes](Core-Classes) to learn about fundamental APIs
- Check [Instructions](Instructions) for all available IR instructions
- Read about [Code Generation](Code-Generation) to compile your IR to native code
- Review [Debug Info](Debug-Info) to add debugging capabilities

# llvm-bindings Wiki

Welcome to the **llvm-bindings** documentation! This is a Node.js/TypeScript binding for LLVM that enables you to compile code to LLVM IR (Intermediate Representation) and generate machine code for multiple platforms.

## What is llvm-bindings?

**llvm-bindings** is a low-level wrapper around LLVM's C++ API, providing TypeScript/JavaScript developers with the ability to:

- Create and manipulate LLVM modules and functions
- Build intermediate representation (IR) code programmatically
- Generate debug information and metadata
- Optimize code using LLVM's optimization passes
- Compile to various targets (x86, ARM, etc.)
- Build compilers for domain-specific or general-purpose languages

## Quick Start

### Installation

```bash
npm install @designliquido/llvm-bindings
```

or with Yarn:

```bash
yarn add @designliquido/llvm-bindings
```

### Basic Example: Hello World

Here's a simple example that creates a "Hello, World!" function in LLVM:

```typescript
import llvm from '@designliquido/llvm-bindings';

// Create a new LLVM context and module
const context = new llvm.LLVMContext();
const module = new llvm.Module('hello', context);

// Create the main function
const funcType = llvm.FunctionType.get(
  llvm.Type.getInt32Ty(context),
  [],
  false
);
const mainFunc = llvm.Function.Create(funcType, llvm.LinkageTypes.ExternalLinkage, 'main', module);

// Create a basic block and add instructions
const entryBlock = llvm.BasicBlock.Create(context, 'entry', mainFunc);
const builder = new llvm.IRBuilder(entryBlock);

// Return 0
builder.CreateRet(llvm.ConstantInt.get(llvm.Type.getInt32Ty(context), 0));

// Print LLVM IR
module.dump();
```

### Example: Simple Arithmetic Function

Create a function that adds two integers:

```typescript
import llvm from '@designliquido/llvm-bindings';

const context = new llvm.LLVMContext();
const module = new llvm.Module('arithmetic', context);

// Create function: i32 add(i32 a, i32 b)
const i32Type = llvm.Type.getInt32Ty(context);
const funcType = llvm.FunctionType.get(i32Type, [i32Type, i32Type], false);
const addFunc = llvm.Function.Create(
  funcType, 
  llvm.LinkageTypes.ExternalLinkage, 
  'add', 
  module
);

// Create basic block and add instructions
const block = llvm.BasicBlock.Create(context, 'entry', addFunc);
const builder = new llvm.IRBuilder(block);

// Get function arguments
const args = addFunc.arg_begin();
const arg1 = args;
const arg2 = args.getNextNode();

// Add the arguments and return
const result = builder.CreateAdd(arg1, arg2, 'sum');
builder.CreateRet(result);

// Print the generated IR
module.dump();
```

Output:
```llvm
define i32 @add(i32 %0, i32 %1) {
entry:
  %sum = add i32 %0, %1
  ret i32 %sum
}
```

### Example: Working with Arrays and Loops

Create a function that sums an array:

```typescript
import llvm from '@designliquido/llvm-bindings';

const context = new llvm.LLVMContext();
const module = new llvm.Module('arrays', context);

// Create function: i32 sumArray(i32* array, i32 length)
const i32Type = llvm.Type.getInt32Ty(context);
const i32PtrType = llvm.PointerType.get(i32Type, 0);
const funcType = llvm.FunctionType.get(i32Type, [i32PtrType, i32Type], false);
const sumFunc = llvm.Function.Create(
  funcType,
  llvm.LinkageTypes.ExternalLinkage,
  'sumArray',
  module
);

const block = llvm.BasicBlock.Create(context, 'entry', sumFunc);
const builder = new llvm.IRBuilder(block);

// Get arguments
const args = sumFunc.arg_begin();
const arrayPtr = args;
const length = args.getNextNode();

// Create loop blocks
const loopBlock = llvm.BasicBlock.Create(context, 'loop', sumFunc);
const condBlock = llvm.BasicBlock.Create(context, 'condition', sumFunc);
const exitBlock = llvm.BasicBlock.Create(context, 'exit', sumFunc);

// Initialize sum = 0, i = 0
const sumAlloca = builder.CreateAlloca(i32Type, undefined, 'sum');
const iAlloca = builder.CreateAlloca(i32Type, undefined, 'i');

builder.CreateStore(llvm.ConstantInt.get(i32Type, 0), sumAlloca);
builder.CreateStore(llvm.ConstantInt.get(i32Type, 0), iAlloca);
builder.CreateBr(condBlock);

// Condition block: i < length
builder.SetInsertPoint(condBlock);
const i = builder.CreateLoad(i32Type, iAlloca, 'i');
const cond = builder.CreateICmpSLT(i, length, 'cond');
builder.CreateCondBr(cond, loopBlock, exitBlock);

// Loop block: sum += array[i]; i++
builder.SetInsertPoint(loopBlock);
const elemPtr = builder.CreateGEP(i32Type, arrayPtr, [i], 'elem_ptr');
const elem = builder.CreateLoad(i32Type, elemPtr, 'elem');
const sum = builder.CreateLoad(i32Type, sumAlloca, 'sum');
const newSum = builder.CreateAdd(sum, elem, 'new_sum');
builder.CreateStore(newSum, sumAlloca);

const newI = builder.CreateAdd(i, llvm.ConstantInt.get(i32Type, 1), 'new_i');
builder.CreateStore(newI, iAlloca);
builder.CreateBr(condBlock);

// Exit block: return sum
builder.SetInsertPoint(exitBlock);
const finalSum = builder.CreateLoad(i32Type, sumAlloca, 'final_sum');
builder.CreateRet(finalSum);

module.dump();
```

## Real-World Usage

llvm-bindings is used by the **Delégua** programming language compiler to compile Delégua source code to LLVM IR. You can explore the full implementation at https://github.com/DesignLiquido/delegua-llvm to see:

- How to compile complex language constructs to LLVM
- How to handle scoping and variable management
- How to integrate with native functions
- How to generate debug information

## Key Classes

- **[Core-Classes](Core-Classes)** - Module, Function, BasicBlock, IRBuilder
- **[Types](Types)** - Type system and type hierarchy
- **[Values-Constants](Values-Constants)** - Values, constants, and literals
- **[Instructions](Instructions)** - Instruction creation and manipulation

## Documentation Structure

This wiki is organized as follows:

- **[Quick-Start](Quick-Start)** - Getting started guide
- **[Core-Classes](Core-Classes)** - Overview of main LLVM classes
- **[Types](Types)** - LLVM type system
- **[Values-Constants](Values-Constants)** - Working with values and constants
- **[Instructions](Instructions)** - Instruction handling
- **[Code-Generation](Code-Generation)** - Best practices for code generation
- **[API-Documentation](API-Documentation)** - Complete API reference
- **[Debug-Info](Debug-Info)** - Debug metadata handling
- **[Utilities](Utilities)** - Helper functions and utilities

## Resources

- [LLVM Official Documentation](https://llvm.org/docs/)
- [LLVM Language Reference Manual](https://llvm.org/docs/LangRef/)
- [Delégua Programming Language](https://github.com/DesignLiquido/delegua)
- [delegua-llvm Compiler](https://github.com/DesignLiquido/delegua-llvm)

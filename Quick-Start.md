# Quick Start

Every example on this page is a complete program. Copy one into a file and run it with Node.js after [installing](Installation) the package.

All of them follow the same steps:

1. Create an `LLVMContext` and a `Module`.
2. Declare a function with a `FunctionType`.
3. Add `BasicBlock`s and fill them using an `IRBuilder`.
4. Check the result with `verifyModule`, then print or compile it.

> **Verification returns `true` on failure.** `llvm.verifyFunction` and `llvm.verifyModule` follow LLVM's convention: `false` means the IR is valid. The error details are printed to stderr.

## Example 1: Add two integers

```js
import llvm from '@designliquido/llvm-bindings';

const context = new llvm.LLVMContext();
const mod = new llvm.Module('add_example', context);
const builder = new llvm.IRBuilder(context);

// i32 add(i32, i32)
const i32 = builder.getInt32Ty();
const fnType = llvm.FunctionType.get(i32, [i32, i32], false);
const add = llvm.Function.Create(fnType, llvm.Function.LinkageTypes.ExternalLinkage, 'add', mod);

const a = add.getArg(0);
const b = add.getArg(1);
a.setName('a');
b.setName('b');

builder.SetInsertPoint(llvm.BasicBlock.Create(context, 'entry', add));
builder.CreateRet(builder.CreateAdd(a, b, 'sum'));

if (llvm.verifyModule(mod)) {
    throw new Error('Module verification failed');
}
console.log(mod.print());
```

Output:

```llvm
; ModuleID = 'add_example'
source_filename = "add_example"

define i32 @add(i32 %a, i32 %b) {
entry:
  %sum = add i32 %a, %b
  ret i32 %sum
}
```

## Example 2: If/else with a PHI node

`max(a, b)` using a conditional branch. The `phi` instruction picks a value based on which block control came from.

```js
import llvm from '@designliquido/llvm-bindings';

const context = new llvm.LLVMContext();
const mod = new llvm.Module('max_example', context);
const builder = new llvm.IRBuilder(context);

const i32 = builder.getInt32Ty();
const fn = llvm.Function.Create(
    llvm.FunctionType.get(i32, [i32, i32], false),
    llvm.Function.LinkageTypes.ExternalLinkage,
    'max',
    mod
);
const a = fn.getArg(0);
const b = fn.getArg(1);

const entryBB = llvm.BasicBlock.Create(context, 'entry', fn);
const thenBB = llvm.BasicBlock.Create(context, 'a_bigger', fn);
const elseBB = llvm.BasicBlock.Create(context, 'b_bigger', fn);
const mergeBB = llvm.BasicBlock.Create(context, 'merge', fn);

builder.SetInsertPoint(entryBB);
builder.CreateCondBr(builder.CreateICmpSGT(a, b, 'cmp'), thenBB, elseBB);

builder.SetInsertPoint(thenBB);
builder.CreateBr(mergeBB);

builder.SetInsertPoint(elseBB);
builder.CreateBr(mergeBB);

builder.SetInsertPoint(mergeBB);
const phi = builder.CreatePHI(i32, 2, 'result');
phi.addIncoming(a, thenBB);
phi.addIncoming(b, elseBB);
builder.CreateRet(phi);

if (llvm.verifyModule(mod)) {
    throw new Error('Module verification failed');
}
console.log(mod.print());
```

For a simple choice like this one, `builder.CreateSelect(cond, a, b)` gives the same result without extra blocks.

## Example 3: Loop over an array

`i32 sum(ptr array, i32 length)`. Local variables live in stack slots created with `CreateAlloca`. The optimizer (SROA/mem2reg) later turns them into registers, so this is the usual pattern for compiler front-ends.

```js
import llvm from '@designliquido/llvm-bindings';

const context = new llvm.LLVMContext();
const mod = new llvm.Module('sum_example', context);
const builder = new llvm.IRBuilder(context);

const i32 = builder.getInt32Ty();
const ptr = builder.getPtrTy();
const fn = llvm.Function.Create(
    llvm.FunctionType.get(i32, [ptr, i32], false),
    llvm.Function.LinkageTypes.ExternalLinkage,
    'sum',
    mod
);
const array = fn.getArg(0);
const length = fn.getArg(1);

const entryBB = llvm.BasicBlock.Create(context, 'entry', fn);
const condBB = llvm.BasicBlock.Create(context, 'cond', fn);
const bodyBB = llvm.BasicBlock.Create(context, 'body', fn);
const exitBB = llvm.BasicBlock.Create(context, 'exit', fn);

// entry: total = 0; i = 0
builder.SetInsertPoint(entryBB);
const totalPtr = builder.CreateAlloca(i32, null, 'total');
const iPtr = builder.CreateAlloca(i32, null, 'i');
builder.CreateStore(builder.getInt32(0), totalPtr);
builder.CreateStore(builder.getInt32(0), iPtr);
builder.CreateBr(condBB);

// cond: i < length ?
builder.SetInsertPoint(condBB);
const i = builder.CreateLoad(i32, iPtr, 'i.val');
builder.CreateCondBr(builder.CreateICmpSLT(i, length, 'in_range'), bodyBB, exitBB);

// body: total += array[i]; i++
builder.SetInsertPoint(bodyBB);
const elemPtr = builder.CreateInBoundsGEP(i32, array, [i], 'elem.ptr');
const elem = builder.CreateLoad(i32, elemPtr, 'elem');
const total = builder.CreateLoad(i32, totalPtr, 'total.val');
builder.CreateStore(builder.CreateAdd(total, elem, 'total.new'), totalPtr);
builder.CreateStore(builder.CreateAdd(i, builder.getInt32(1), 'i.next'), iPtr);
builder.CreateBr(condBB);

// exit: return total
builder.SetInsertPoint(exitBB);
builder.CreateRet(builder.CreateLoad(i32, totalPtr, 'result'));

if (llvm.verifyModule(mod)) {
    throw new Error('Module verification failed');
}
console.log(mod.print());
```

## Example 4: Structs

Define `%Point = type { i32, i32 }`, then read a field through a pointer.

```js
import llvm from '@designliquido/llvm-bindings';

const context = new llvm.LLVMContext();
const mod = new llvm.Module('struct_example', context);
const builder = new llvm.IRBuilder(context);

const i32 = builder.getInt32Ty();
const pointType = llvm.StructType.create(context, [i32, i32], 'Point');

// i32 get_y(ptr p)  ->  return p->y
const fn = llvm.Function.Create(
    llvm.FunctionType.get(i32, [builder.getPtrTy()], false),
    llvm.Function.LinkageTypes.ExternalLinkage,
    'get_y',
    mod
);
builder.SetInsertPoint(llvm.BasicBlock.Create(context, 'entry', fn));

// The first index steps over the pointer; the second selects field 1.
const yPtr = builder.CreateInBoundsGEP(
    pointType,
    fn.getArg(0),
    [builder.getInt32(0), builder.getInt32(1)],
    'y.ptr'
);
builder.CreateRet(builder.CreateLoad(i32, yPtr, 'y'));

if (llvm.verifyModule(mod)) {
    throw new Error('Module verification failed');
}
console.log(mod.print());
```

For a struct held as a value (not behind a pointer), use `builder.CreateExtractValue(structValue, [1])` instead.

## Example 5: Hello, world

Declare the C function `puts`, create a global string, and call `puts` from `main`.

```js
import llvm from '@designliquido/llvm-bindings';

const context = new llvm.LLVMContext();
const mod = new llvm.Module('hello', context);
const builder = new llvm.IRBuilder(context);

// declare i32 @puts(ptr)
const putsType = llvm.FunctionType.get(builder.getInt32Ty(), [builder.getPtrTy()], false);
const puts = mod.getOrInsertFunction('puts', putsType);

// define i32 @main()
const main = llvm.Function.Create(
    llvm.FunctionType.get(builder.getInt32Ty(), false),
    llvm.Function.LinkageTypes.ExternalLinkage,
    'main',
    mod
);
builder.SetInsertPoint(llvm.BasicBlock.Create(context, 'entry', main));

const message = builder.CreateGlobalString('Hello, world!', 'message', 0, mod);
builder.CreateCall(puts, [message]);
builder.CreateRet(builder.getInt32(0));

if (llvm.verifyModule(mod)) {
    throw new Error('Module verification failed');
}
console.log(mod.print());
```

To make an executable, emit an object file (see [Code Generation](Code-Generation)) and link it with a system linker, for example `clang hello.o -o hello`.

## Next steps

- [Core Classes](Core-Classes): the objects used above, in detail
- [Instructions](Instructions): every `Create*` method
- [Code Generation](Code-Generation): compile the module to an object file
- [Debug Info](Debug-Info): add source-level debugging information

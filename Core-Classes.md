# Core Classes

The core classes are the fundamental building blocks of llvm-bindings.

## LLVMContext

Represents an LLVM compilation context. All LLVM objects (types, constants, instructions) are created within a context.

**Constructor:**
```js
const context = new llvm.LLVMContext();
```

**Key Points:**
- Always create a context first
- Most operations require a context parameter
- You can have multiple contexts for independent compilations

## Module

Represents a compilation unit containing functions, global variables, and metadata.

**Constructor:**
```js
const module = new llvm.Module(moduleID, context);
``` 

**Methods:**

| Method | Description |
|--------|-------------|
| `getModuleIdentifier()` | Get the module's identifier |
| `getName()` | Get the module's name |
| `getDataLayout()` | Get the data layout |
| `getTargetTriple()` | Get the target triple |
| `setModuleIdentifier(id)` | Set the module identifier |
| `setDataLayout(layout)` | Set data layout |
| `setTargetTriple(triple)` | Set target triple |
| `getFunction(name)` | Look up a function by name |
| `getOrInsertFunction(name, type)` | Get or create a function |
| `getGlobalVariable(name)` | Look up a global variable |
| `ddModuleFlag(behavior, key, value)` | Add a module flag |
| `empty()` | Check if module is empty |
| `print()` | Get IR as string |

**Example:**
```js
const module = new llvm.Module('my_program', context);
module.setDataLayout('e-m:e-i64:64-f80:128-n8:16:32:64-S128');
module.setTargetTriple('x86_64-unknown-linux-gnu');
```

## `IRBuilder`

Constructs LLVM IR instructions. It maintains an insertion point and simplifies instruction creation.

**Constructors:**
```js
// Create with context
const builder = new llvm.IRBuilder(context);

// Create at specific block
const builder = new llvm.IRBuilder(basicBlock);

// Create before specific instruction
const builder = new llvm.IRBuilder(instruction);
```

**Insertion Point Management:**

| Method | Description |
|--------|-------------|
| `SetInsertPoint(block)` | Set insertion point to end of block |
| `SetInsertPoint(instruction)` | Set insertion point before instruction |
| `ClearInsertionPoint()` | Clear insertion point |
| `GetInsertBlock()` | Get current insertion block |
| `saveIP()` | Save insertion point |
| `restoreIP(ip)` | Restore saved insertion point |

**Type Creation Methods:**

```js
// Integer types
builder.getInt1Ty()   // i1
builder.getInt8Ty()   // i8
builder.getInt16Ty()  // i16
builder.getInt32Ty()  // i32
builder.getInt64Ty()  // i64
builder.getInt128Ty() // i128

// Floating point types
builder.getHalfTy()     // half
builder.getBFloatTy()   // bfloat
builder.getFloatTy()    // float
builder.getDoubleTy()   // double

// Other types
builder.getVoidTy()     // void
builder.getPtrTy()      // ptr (opaque pointer)
builder.getInt8PtrTy()  // ptr (alias for compatibility)
```

**Constant Creation:**

```js
builder.getInt1(true)
builder.getInt32(42)
builder.getInt64(100)
builder.getTrue()
builder.getFalse()
builder.getInt(apintValue)
```

**Instruction Creation Methods** are covered in the [Instructions](Instructions) guide.

## `Function`

Represents a function in LLVM IR.

**Static Methods:**

```js
const func = llvm.Function.Create(
    functionType,      // FunctionType
    linkage,           // LinkageType (e.g., ExternalLinkage)
    'function_name',   // name
    module             // optional: module to add to
);
```

**Instance Methods:**

| Method | Description |
|--------|-------------|
| `arg_size()` | Get number of arguments |
| `getArg(index)` | Get argument by index |
| `getReturnType()` | Get return type |
| `addBasicBlock(bb)` | Add basic block to function |
| `getEntryBlock()` | Get entry block |
| `getExitBlock()` | Get exit block |
| `insertAfter(where, bb)` | Insert block after another |
| `deleteBody()` | Delete function body |
| `removeFromParent()` | Remove from module |
| `eraseFromParent()` | Delete from module |
| `setCallingConv(cc)` | Set calling convention |
| `getCallingConv()` | Get calling convention |
| `addFnAttr(attr)` | Add function attribute |
| `addParamAttr(argNo, attr)` | Add parameter attribute |
| `addRetAttr(attr)` | Add return value attribute |
| `hasPersonalityFn()` | Check if has personality function |
| `setPersonalityFn(fn)` | Set personality function |

**Example:**
```js
// Create function: i32 add(i32, i32)
const funcType = llvm.FunctionType.get(
    llvm.Type.getInt32Ty(context),
    [llvm.Type.getInt32Ty(context), llvm.Type.getInt32Ty(context)],
    false
);

const func = llvm.Function.Create(
    funcType,
    llvm.GlobalValue.LinkageTypes.ExternalLinkage,
    'add',
    module
);

// Get arguments
const arg0 = func.getArg(0);
const arg1 = func.getArg(1);

// Add entry block and instructions
const entryBB = llvm.BasicBlock.Create(context, 'entry', func);
const builder = new llvm.IRBuilder(entryBB);
const result = builder.CreateAdd(arg0, arg1);
builder.CreateRet(result);
```

## `BasicBlock`

Represents a basic block - a sequence of instructions with a single entry and exit.

**Static Methods:**

```js
const bb = llvm.BasicBlock.Create(
    context,
    'block_name',      // name
    parentFunc,        // optional: function to add to
    insertBefore       // optional: insert before this block
);
```

**Instance Methods:**

| Method | Description |
|--------|-------------|
| `getParent()` | Get parent function |
| `getModule()` | Get parent module |
| `getTerminator()` | Get terminating instruction |
| `getFirstNonPHI()` | Get first non-PHI instruction |
| `insertInto(parent, before)` | Insert into function |
| `removeFromParent()` | Remove from function |
| `eraseFromParent()` | Delete from function |
| `deleteSelf()` | Delete this block |

**Example:**
```js
// Create basic blocks
const entryBB = llvm.BasicBlock.Create(context, 'entry', func);
const loopBB = llvm.BasicBlock.Create(context, 'loop');
const exitBB = llvm.BasicBlock.Create(context, 'exit');

// Add to function
func.addBasicBlock(loopBB);
func.addBasicBlock(exitBB);

// Use with builder
const builder = new llvm.IRBuilder(entryBB);
// ... add instructions ...
```

## `Argument`

Represents a function argument.

**Instance Methods:**

| Method | Description |
|--------|-------------|
| `getParent()` | Get parent function |
| `getArgNo()` | Get argument index |
| `getType()` | Get argument type |
| `setName(name)` | Set argument name |

**Example:**
```js
const arg0 = func.getArg(0);
arg0.setName('x');
const arg1 = func.getArg(1);
arg1.setName('y');
```

## Linkage Types

Control symbol visibility and linking:

```js
llvm.GlobalValue.LinkageTypes.ExternalLinkage      // External symbol
llvm.GlobalValue.LinkageTypes.InternalLinkage      // Internal (static) symbol
llvm.GlobalValue.LinkageTypes.PrivateLinkage       // Private symbol
llvm.GlobalValue.LinkageTypes.WeakAnyLinkage       // Weak symbol (any definition wins)
llvm.GlobalValue.LinkageTypes.WeakODRLinkage       // Weak symbol (all definitions same)
llvm.GlobalValue.LinkageTypes.LinkOnceAnyLinkage   // Link once (any definition)
llvm.GlobalValue.LinkageTypes.LinkOnceODRLinkage   // Link once (all definitions same)
llvm.GlobalValue.LinkageTypes.CommonLinkage        // Common symbol
```

## Next Steps

- Learn about [Types](Types) for type system details
- Check [Instructions](Instructions) for instruction creation
- Review [Values & Constants](Values-Constants) for value types


# Core Classes

These classes are the building blocks of every program that uses llvm-bindings: `LLVMContext`, `Module`, `IRBuilder`, `Function`, `BasicBlock` and `Argument`.

> **Important: inherited methods are not callable.** The class hierarchy in the typings mirrors LLVM's, but a subclass object can only call methods that the bindings define on that class itself. Calling an inherited method throws `TypeError: Illegal invocation`.
>
> ```js
> func.getName();         // TypeError: Illegal invocation (getName is defined on Value)
> i32Type.isFloatTy();    // TypeError: Illegal invocation (isFloatTy is defined on Type)
> ```
>
> The tables on this wiki list only the methods each class really provides. In [`llvm-bindings.d.ts`](https://github.com/DesignLiquido/llvm-bindings/blob/master/llvm-bindings.d.ts), methods marked `// duplicated` are inherited methods that were re-exposed on the subclass, so those are safe to call.

## LLVMContext

Owns all types and constants. Every other object belongs to a context, and objects from different contexts can't be mixed.

```js
const context = new llvm.LLVMContext();
```

Use one context per independent compilation. Several contexts can exist at the same time.

## Module

A compilation unit: functions, global variables and metadata. Corresponds to one `.ll`/`.bc`/`.o` file.

```js
const mod = new llvm.Module('my_program', context);
```

| Method | Description |
|---|---|
| `getModuleIdentifier()` / `setModuleIdentifier(id)` | Module ID (shown as `; ModuleID = ...`) |
| `getName()` | Same as the module identifier |
| `getSourceFileName()` / `setSourceFileName(name)` | `source_filename` in the IR |
| `getDataLayout()` / `getDataLayoutStr()` | Data layout as a `DataLayout` object or a string |
| `setDataLayout(layout)` | Accepts a string or a `DataLayout` |
| `getTargetTriple()` / `setTargetTriple(triple)` | Target triple, for example `x86_64-pc-linux-gnu` |
| `getFunction(name)` | Function with that name, or `null` |
| `getOrInsertFunction(name, fnType)` | Returns a `FunctionCallee`; adds a declaration if the function doesn't exist |
| `getGlobalVariable(name, allowInternal?)` | Global with that name, or `null` |
| `addModuleFlag(behavior, key, value)` | Adds a module flag (`behavior` from `llvm.Module.ModFlagBehavior`) |
| `empty()` | `true` if the module has no functions |
| `print()` | The module as textual IR |

```js
mod.setTargetTriple(llvm.config.LLVM_DEFAULT_TARGET_TRIPLE);
mod.setSourceFileName('main.dg');
```

Before compiling, set the triple and the data layout from your `TargetMachine`. See [Code Generation](Code-Generation).

## IRBuilder

Creates instructions at an *insertion point*, normally the end of a basic block.

```js
const builder = new llvm.IRBuilder(context);     // no insertion point yet
const builder2 = new llvm.IRBuilder(basicBlock); // insert at the end of basicBlock
const builder3 = new llvm.IRBuilder(instr);      // insert before instr
```

### Insertion point

| Method | Description |
|---|---|
| `SetInsertPoint(block)` | Insert at the end of `block` |
| `SetInsertPoint(instruction)` | Insert before `instruction` |
| `GetInsertBlock()` | Current block, or `null` |
| `ClearInsertionPoint()` | Remove the insertion point |
| `saveIP()` | Return an `IRBuilder.InsertPoint` for the current position |
| `saveAndClearIP()` | Save the position, then clear it |
| `restoreIP(ip)` | Go back to a saved position (throws in 10.0.1 and earlier; see [Troubleshooting](Troubleshooting#restoreip-throws-a-typeerror)) |
| `SetCurrentDebugLocation(loc)` | Attach a `DILocation`/`DebugLoc` to every instruction created afterwards |

A common need is to emit an `alloca` at the top of the entry block (where the optimizer expects it) and then continue where you were:

```js
const ip = builder.saveIP();

const entry = fn.getEntryBlock();
const firstInstr = entry.getFirstNonPHI();
if (firstInstr) {
    builder.SetInsertPoint(firstInstr);   // before the first instruction
} else {
    builder.SetInsertPoint(entry);        // entry block is still empty
}
const slot = builder.CreateAlloca(builder.getInt32Ty(), null, 'tmp');

builder.restoreIP(ip);                    // back to where we were
```

### Types and constants

```js
builder.getInt1Ty(); builder.getInt8Ty(); builder.getInt16Ty();
builder.getInt32Ty(); builder.getInt64Ty(); builder.getInt128Ty();
builder.getIntNTy(24);                      // i24
builder.getHalfTy(); builder.getBFloatTy(); builder.getFloatTy(); builder.getDoubleTy();
builder.getVoidTy();
builder.getPtrTy();                         // ptr (address space 0)
builder.getPtrTy(1);                        // ptr addrspace(1)
builder.getIntPtrTy(dataLayout);            // integer as wide as a pointer

builder.getTrue(); builder.getFalse(); builder.getInt1(true);
builder.getInt8(1); builder.getInt16(1); builder.getInt32(42); builder.getInt64(42);
builder.getIntN(24, 7);
builder.getInt(new llvm.APInt(128, 1n));
```

`getInt8PtrTy()` still exists for older code and returns the same opaque `ptr` as `getPtrTy()`.

The `Create*` methods are listed on the [Instructions](Instructions) page.

## Function

```js
const fnType = llvm.FunctionType.get(builder.getInt32Ty(), [builder.getInt32Ty()], false);
const fn = llvm.Function.Create(
    fnType,
    llvm.Function.LinkageTypes.ExternalLinkage,
    'square',
    mod            // optional: module to add the function to
);
```

A function with no basic blocks is a *declaration* (`declare` in the IR). To refer to an external function such as `printf`, `mod.getOrInsertFunction(name, type)` is usually more convenient.

| Method | Description |
|---|---|
| `arg_size()` | Number of parameters |
| `getArg(i)` | The `i`-th `Argument` (0-based) |
| `getReturnType()` | Return type |
| `getEntryBlock()` | First basic block |
| `getExitBlock()` | Last basic block |
| `addBasicBlock(bb)` | Append a detached block |
| `insertAfter(where, bb)` | Insert `bb` after block `where` |
| `deleteBody()` | Remove all blocks, so the function becomes a declaration |
| `removeFromParent()` / `eraseFromParent()` | Detach from the module / detach and delete |
| `getType()` | Always `ptr`: a function used as a value is a pointer |
| `use_empty()`, `user_empty()`, `getNumUses()`, `removeDeadConstantUsers()` | Use-list queries |
| `getCallingConv()` / `setCallingConv(cc)` | Calling convention (`llvm.CallingConv.*`) |
| `addFnAttr(attr)` | Function attribute: an `AttrKind` number or an `Attribute` |
| `addParamAttr(argNo, attr)` | Parameter attribute (0-based `argNo`) |
| `addRetAttr(attr)` | Return value attribute |
| `hasPersonalityFn()` / `setPersonalityFn(fn)` | Exception-handling personality |
| `setDoesNotThrow()` | Adds `nounwind` |
| `setSubprogram(sp)` / `getSubprogram()` | Debug info, see [Debug Info](Debug-Info) |

`Function` does **not** provide `getName()`, `setName()` or `getValueType()`. Keep the name and `FunctionType` yourself, or look the function up with `mod.getFunction(name)`.

### Linkage types

`llvm.Function.LinkageTypes` and `llvm.GlobalValue.LinkageTypes` are the same object.

| Linkage | Meaning |
|---|---|
| `ExternalLinkage` | Visible to other modules (the default for C functions) |
| `InternalLinkage` | Like C `static`: local to the module, still has a symbol |
| `PrivateLinkage` | Local to the module, with no symbol table entry |
| `AvailableExternallyLinkage` | A copy for inlining; the real definition is elsewhere |
| `LinkOnceAnyLinkage` / `LinkOnceODRLinkage` | Merged with same-named definitions, dropped if unused |
| `WeakAnyLinkage` / `WeakODRLinkage` | Like link-once, but kept even if unused |
| `CommonLinkage` | Tentative definition (C `int x;` at file scope) |
| `AppendingLinkage` | Arrays concatenated when linking, such as `llvm.global_ctors` |
| `ExternalWeakLinkage` | Weak reference; null if not defined at link time |

Visibility constants are in `llvm.GlobalValue.VisibilityTypes` (`DefaultVisibility`, `HiddenVisibility`, `ProtectedVisibility`).

## BasicBlock

A straight-line sequence of instructions that ends with exactly one *terminator* (`ret`, `br`, `switch`, `unreachable` and so on).

```js
// Appended to fn
const entry = llvm.BasicBlock.Create(context, 'entry', fn);

// Detached; add later with fn.addBasicBlock(...) or insertInto(...)
const later = llvm.BasicBlock.Create(context, 'later');

// Inserted into fn before entry
const first = llvm.BasicBlock.Create(context, 'first', fn, entry);
```

| Method | Description |
|---|---|
| `getParent()` | Owning `Function`, or `null` |
| `getModule()` | Owning `Module`, or `null` |
| `getTerminator()` | Terminator instruction, or `null` if the block isn't finished yet |
| `getFirstNonPHI()` | First instruction that isn't a `phi` |
| `insertInto(fn, insertBefore?)` | Insert a detached block into a function |
| `removeFromParent()` | Detach from the function without deleting |
| `eraseFromParent()` | Detach and delete |
| `deleteSelf()` | Delete a detached block |
| `use_empty()` | `true` if no branch targets this block |
| `getType()` | The `label` type |

`BasicBlock` has no `getName()`. The name is fixed when you call `Create`.

`getTerminator()` is the usual way to check whether a block still needs a branch:

```js
if (builder.GetInsertBlock().getTerminator() === null) {
    builder.CreateBr(mergeBB);
}
```

## Argument

Parameters are created with the function and are reached with `fn.getArg(i)`.

| Method | Description |
|---|---|
| `getParent()` | Owning `Function` |
| `getArgNo()` | 0-based position |
| `getType()` | Parameter type |
| `setName(name)` | Name used in the IR (`%x` instead of `%0`) |

```js
fn.getArg(0).setName('x');
```

## Next steps

- [Types](Types): the type system
- [Values & Constants](Values-Constants): constants and globals
- [Instructions](Instructions): everything `IRBuilder` can create

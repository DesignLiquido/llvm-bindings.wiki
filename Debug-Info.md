# Debug Info

Debug information maps machine code back to source files, lines, functions and variables, so tools like `gdb`, `lldb` and the Visual Studio debugger can show your language's source. In LLVM it is stored as metadata in the DWARF (or CodeView) model and is created with `DIBuilder`.

## Steps

1. Add the **module flags** `Debug Info Version` and `Dwarf Version`. Without them, LLVM throws the debug info away.
2. Create a `DIBuilder`, a `DIFile` and one `DICompileUnit`.
3. For each function, create a `DISubprogram` and attach it with `fn.setSubprogram(sp)`.
4. Set a source location on the builder (`SetCurrentDebugLocation`) before emitting instructions.
5. Describe variables with `createParameterVariable`/`createAutoVariable` plus `insertDeclare`.
6. Call `finalizeSubprogram(sp)` for each function and `finalize()` once at the end, then verify.

## Complete example

Debug info for this source, saved as `add.src`:

```
1  function add(a, b) {
2      let sum = a + b
3      return sum
4  }
```

```js
import llvm from '@designliquido/llvm-bindings';

const context = new llvm.LLVMContext();
const mod = new llvm.Module('add.src', context);
const builder = new llvm.IRBuilder(context);
const i32 = builder.getInt32Ty();

// 1. Module flags
mod.addModuleFlag(llvm.Module.ModFlagBehavior.Warning, 'Debug Info Version', llvm.LLVMConstants.DEBUG_METADATA_VERSION);
mod.addModuleFlag(llvm.Module.ModFlagBehavior.Warning, 'Dwarf Version', llvm.dwarf.LLVMConstants.DWARF_VERSION);

// 2. Builder, file, compile unit
const di = new llvm.DIBuilder(mod);
const file = di.createFile('add.src', '/home/me/project');
di.createCompileUnit(
    llvm.dwarf.SourceLanguage.DW_LANG_C,   // closest DWARF language for your source
    file,
    'my-compiler 1.0',                     // producer
    false,                                 // isOptimized
    '',                                    // command-line flags
    0                                      // runtime version
);
const diInt = di.createBasicType('int', 32, llvm.dwarf.TypeKind.DW_ATE_signed);

// 3. Function and its subprogram. The first type in the array is the RETURN type.
const add = llvm.Function.Create(
    llvm.FunctionType.get(i32, [i32, i32], false),
    llvm.Function.LinkageTypes.ExternalLinkage,
    'add',
    mod
);
const sp = di.createFunction(
    file,                                         // scope
    'add',                                        // name
    '',                                           // linkage name ('' = same as name)
    file,
    1,                                            // line of the declaration
    di.createSubroutineType(di.getOrCreateTypeArray([diInt, diInt, diInt])),
    1,                                            // line where the body starts
    llvm.DINode.DIFlags.FlagPrototyped,
    llvm.DISubprogram.DISPFlags.SPFlagDefinition
);
add.setSubprogram(sp);

const entry = llvm.BasicBlock.Create(context, 'entry', add);
builder.SetInsertPoint(entry);

// 4 + 5. Parameters: copy each one to a stack slot and declare it.
// Parameter numbers start at 1.
builder.SetCurrentDebugLocation(llvm.DILocation.get(context, 1, 0, sp));
const params = ['a', 'b'].map((name, i) => {
    const slot = builder.CreateAlloca(i32, null, name);
    builder.CreateStore(add.getArg(i), slot);
    const variable = di.createParameterVariable(sp, name, i + 1, file, 1, diInt, true);
    di.insertDeclare(slot, variable, di.createExpression(), llvm.DILocation.get(context, 1, 0, sp), entry);
    return slot;
});

// line 2: let sum = a + b
builder.SetCurrentDebugLocation(llvm.DILocation.get(context, 2, 5, sp));
const sumSlot = builder.CreateAlloca(i32, null, 'sum');
const sumVar = di.createAutoVariable(sp, 'sum', file, 2, diInt, true);
di.insertDeclare(sumSlot, sumVar, di.createExpression(), llvm.DILocation.get(context, 2, 9, sp), entry);
const a = builder.CreateLoad(i32, params[0], 'a.val');
const b = builder.CreateLoad(i32, params[1], 'b.val');
builder.CreateStore(builder.CreateAdd(a, b, 'sum.val'), sumSlot);

// line 3: return sum
builder.SetCurrentDebugLocation(llvm.DILocation.get(context, 3, 5, sp));
builder.CreateRet(builder.CreateLoad(i32, sumSlot, 'ret'));

// 6. Finish
di.finalizeSubprogram(sp);
di.finalize();

if (llvm.verifyModule(mod)) {
    throw new Error('Module verification failed');
}
console.log(mod.print());
```

The output contains `#dbg_declare` records and `!DILocation` metadata for every instruction:

```llvm
define i32 @add(i32 %0, i32 %1) !dbg !4 {
entry:
  %a = alloca i32, align 4, !dbg !12
  store i32 %0, ptr %a, align 4, !dbg !12
    #dbg_declare(ptr %a, !9, !DIExpression(), !12)
  ...
  ret i32 %ret, !dbg !15
}
...
!9 = !DILocalVariable(name: "a", arg: 1, scope: !4, file: !3, line: 1, type: !7)
!11 = !DILocalVariable(name: "sum", scope: !4, file: !3, line: 2, type: !7)
!15 = !DILocation(line: 3, column: 5, scope: !4)
```

## Module flags

```js
mod.addModuleFlag(llvm.Module.ModFlagBehavior.Warning, 'Debug Info Version', llvm.LLVMConstants.DEBUG_METADATA_VERSION);
mod.addModuleFlag(llvm.Module.ModFlagBehavior.Warning, 'Dwarf Version', llvm.dwarf.LLVMConstants.DWARF_VERSION);
```

To produce CodeView for Windows debuggers instead of DWARF, add `mod.addModuleFlag(llvm.Module.ModFlagBehavior.Warning, 'CodeView', 1)` as well.

## Files and compile units

```js
const file = di.createFile('main.src', '/absolute/project/dir');
const cu = di.createCompileUnit(lang, file, producer, isOptimized, flags, runtimeVersion);
cu.getFile();   // the DIFile
```

Create exactly one compile unit per module. Common languages in `llvm.dwarf.SourceLanguage`: `DW_LANG_C`, `DW_LANG_C99`, `DW_LANG_C11`, `DW_LANG_C_plus_plus`, `DW_LANG_C_plus_plus_11`, `DW_LANG_C_plus_plus_14`, `DW_LANG_Rust`, `DW_LANG_Go`, `DW_LANG_Swift`, `DW_LANG_Python`, `DW_LANG_Julia`. For your own language, `DW_LANG_C` gives the best debugger support.

## Types

```js
di.createBasicType('int', 32, llvm.dwarf.TypeKind.DW_ATE_signed);
di.createBasicType('uint', 32, llvm.dwarf.TypeKind.DW_ATE_unsigned);
di.createBasicType('double', 64, llvm.dwarf.TypeKind.DW_ATE_float);
di.createBasicType('bool', 8, llvm.dwarf.TypeKind.DW_ATE_boolean);
di.createBasicType('char', 8, llvm.dwarf.TypeKind.DW_ATE_signed_char);
```

The size is in bits, as stored in memory. A boolean usually takes 8 bits even if the IR uses `i1`.

Function types are a type array whose **first element is the return type**. Use `null` for `void`:

```js
// int f(int, double)
di.createSubroutineType(di.getOrCreateTypeArray([diInt, diInt, diDouble]));

// void g()
di.createSubroutineType(di.getOrCreateTypeArray([null]));
```

Pointer, struct, array and enum debug types (`createPointerType`, `createStructType` and so on) aren't available in the bindings yet.

## Functions and scopes

```js
const sp = di.createFunction(scope, name, linkageName, file, line, subroutineType, scopeLine, flags, spFlags);
fn.setSubprogram(sp);
```

- `flags` come from `llvm.DINode.DIFlags`: `FlagPrototyped` for functions with a known parameter list, and `FlagArtificial` for compiler-generated functions.
- `spFlags` come from `llvm.DISubprogram.DISPFlags`: use `SPFlagDefinition` for functions with a body, `SPFlagLocalToUnit` for internal ones and `SPFlagOptimized` for optimized code. Combine them with `|`.

Nested blocks get their own scope, so variables can shadow each other:

```js
const block = di.createLexicalBlock(sp, file, 5, 3);   // scope, file, line, column
const inner = di.createAutoVariable(block, 'tmp', file, 6, diInt);
```

## Source locations

```js
builder.SetCurrentDebugLocation(llvm.DILocation.get(context, line, column, scope));
```

Each instruction created afterwards gets that location. `scope` is the `DISubprogram` or `DILexicalBlock` the code belongs to. Clear the location with `builder.SetCurrentDebugLocation(new llvm.DebugLoc())`, for example before you start a new function. To set a location on a single instruction, use `instruction.setDebugLoc(location)`.

In a function that has a subprogram, every `call` to a function that also has debug info **must** have a location. Otherwise the verifier reports `inlinable function call in a function with debug info must have a !dbg location`.

## Variables

```js
// Parameter: argNo starts at 1
const pVar = di.createParameterVariable(sp, 'x', 1, file, line, diInt, true);

// Local variable
const lVar = di.createAutoVariable(scope, 'count', file, line, diInt, true);

// Tie the variable to its stack slot
di.insertDeclare(slot, pVar, di.createExpression(), llvm.DILocation.get(context, line, col, sp), block);
// or: insert before an existing instruction
di.insertDeclare(slot, lVar, di.createExpression(), location, someInstruction);

// For values that live in registers instead of memory
di.insertDbgValueIntrinsic(value, lVar, di.createExpression(), location, block);
```

The last argument (`alwaysPreserve`) keeps the variable visible even after the optimizer removes it.

Since LLVM 19, debug variables are stored as *debug records* (`#dbg_declare`, `#dbg_value`) attached to instructions, not as calls to `llvm.dbg.*` intrinsics. Because there is no instruction to return, `insertDeclare` and `insertDbgValueIntrinsic` return a nearby instruction instead: the last instruction of the block (or `null` if the block is empty) when you pass a block, or the instruction you passed as `insertBefore`. You rarely need that return value.

## Global variables

```js
const g = new llvm.GlobalVariable(mod, i32, false, llvm.GlobalValue.LinkageTypes.ExternalLinkage, builder.getInt32(0), 'counter');
const gExpr = di.createGlobalVariableExpression(cu, 'counter', 'counter', file, 10, diInt, false);
g.addDebugInfo(gExpr);
```

## Constants

```js
llvm.LLVMConstants.DEBUG_METADATA_VERSION   // value for the 'Debug Info Version' flag
llvm.dwarf.LLVMConstants.DWARF_VERSION      // default DWARF version
```

## Next steps

- [Code Generation](Code-Generation): emit an object file. Debug info is included automatically.
- [LLVM Source Level Debugging](https://llvm.org/docs/SourceLevelDebugging.html)

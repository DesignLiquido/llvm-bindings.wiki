# llvm-bindings Wiki

**llvm-bindings** (`@designliquido/llvm-bindings`) is a Node.js native addon that exposes LLVM's C++ API to JavaScript and TypeScript. Use it to build LLVM IR programmatically, optimize it, and compile it to object files or assembly for any target LLVM supports.

It is a maintained hard fork of [ApsarasX/llvm-bindings](https://github.com/ApsarasX/llvm-bindings), and it powers the [delegua-llvm](https://github.com/DesignLiquido/delegua-llvm) compiler for the [Delégua](https://github.com/DesignLiquido/delegua) language.

## At a glance

```js
import llvm from '@designliquido/llvm-bindings';

const context = new llvm.LLVMContext();
const mod = new llvm.Module('demo', context);
const builder = new llvm.IRBuilder(context);

// i32 add(i32 a, i32 b)
const i32 = builder.getInt32Ty();
const fnType = llvm.FunctionType.get(i32, [i32, i32], false);
const add = llvm.Function.Create(fnType, llvm.Function.LinkageTypes.ExternalLinkage, 'add', mod);

builder.SetInsertPoint(llvm.BasicBlock.Create(context, 'entry', add));
builder.CreateRet(builder.CreateAdd(add.getArg(0), add.getArg(1), 'sum'));

if (llvm.verifyModule(mod)) {   // returns true when the module is BROKEN
    throw new Error('invalid IR');
}
console.log(mod.print());
```

Output:

```llvm
; ModuleID = 'demo'
source_filename = "demo"

define i32 @add(i32 %0, i32 %1) {
entry:
  %sum = add i32 %0, %1
  ret i32 %sum
}
```

## Version compatibility

| llvm-bindings | LLVM |
|---|---|
| 10.0.x | 23.1.x |
| 9.0.x – 9.1.x | 22.1.x |

The library must be built against the matching LLVM major version. See [Installation](Installation).

## Guide

| Page | What it covers |
|---|---|
| [Installation](Installation) | Prerequisites, per-OS setup, custom LLVM location |
| [Quick Start](Quick-Start) | Complete, runnable examples: functions, branches, loops, structs, strings |
| [Core Classes](Core-Classes) | `LLVMContext`, `Module`, `IRBuilder`, `Function`, `BasicBlock`, `Argument` |
| [Types](Types) | Integer, floating-point, pointer, struct, array and function types; `DataLayout` |
| [Values & Constants](Values-Constants) | `Value`, `ConstantInt`, `ConstantFP`, aggregates, globals, `APInt` |
| [Instructions](Instructions) | Every `IRBuilder.Create*` method, grouped by category |
| [Code Generation](Code-Generation) | Targets, `TargetMachine`, object/assembly output, optimization pipelines |
| [Debug Info](Debug-Info) | `DIBuilder` and DWARF metadata |
| [Utilities](Utilities) | Verification, intrinsics, attributes, linking, bitcode, IR parsing, config |
| [Troubleshooting](Troubleshooting) | Common errors and pitfalls |
| [API Documentation](API-Documentation) | Index of every exported class and namespace |

The authoritative list of supported methods is the TypeScript definition file, [`llvm-bindings.d.ts`](https://github.com/DesignLiquido/llvm-bindings/blob/master/llvm-bindings.d.ts).

## Real-world usage

[delegua-llvm](https://github.com/DesignLiquido/delegua-llvm) compiles Delégua programs to native code with this library. It is a good reference for scoping and variable management, calls into native runtime functions, and debug information generation in a full compiler.

## External resources

- [LLVM Language Reference Manual](https://llvm.org/docs/LangRef.html)
- [LLVM Programmer's Manual](https://llvm.org/docs/ProgrammersManual.html)
- [Kaleidoscope tutorial](https://llvm.org/docs/tutorial/) (C++, but maps almost 1:1 to this API)

# Code Generation

Turning a module into machine code takes four steps:

1. Initialize the LLVM target backends.
2. Look up a `Target` and create a `TargetMachine`.
3. Set the module's target triple and data layout from that machine.
4. Optionally optimize, then emit an object file or assembly.

## Complete example

```js
import llvm from '@designliquido/llvm-bindings';

// 1. Initialize the backend for the machine we're running on
llvm.InitializeNativeTarget();
llvm.InitializeNativeTargetAsmPrinter();

// Some IR: i32 add(i32, i32)
const context = new llvm.LLVMContext();
const mod = new llvm.Module('example', context);
const builder = new llvm.IRBuilder(context);
const i32 = builder.getInt32Ty();
const add = llvm.Function.Create(
    llvm.FunctionType.get(i32, [i32, i32], false),
    llvm.Function.LinkageTypes.ExternalLinkage,
    'add',
    mod
);
builder.SetInsertPoint(llvm.BasicBlock.Create(context, 'entry', add));
builder.CreateRet(builder.CreateAdd(add.getArg(0), add.getArg(1)));

// 2. Target and target machine
const triple = llvm.config.LLVM_DEFAULT_TARGET_TRIPLE;
const target = llvm.TargetRegistry.lookupTarget(triple);
if (!target) {
    throw new Error(`No target for ${triple}`);
}
const machine = target.createTargetMachine(triple, 'generic', '', llvm.Reloc.PIC_);

// 3. Make the module match the machine
mod.setTargetTriple(triple);
mod.setDataLayout(machine.createDataLayout());

if (llvm.verifyModule(mod)) {
    throw new Error('Module verification failed');
}

// 4. Optimize and emit
new llvm.ModulePassManager(llvm.OptimizationLevel.O2).run(mod);

machine.emitToFile(mod, 'add.o', llvm.CodeGenFileType.Object);
const asm = machine.emitToBuffer(mod, llvm.CodeGenFileType.Assembly).toString();
console.log(asm);
```

Link `add.o` with a C program or with a `main` you generate, for example `clang main.c add.o -o program`.

## Initializing targets

```js
// Only the host machine (the usual case)
llvm.InitializeNativeTarget();
llvm.InitializeNativeTargetAsmPrinter();
llvm.InitializeNativeTargetAsmParser();       // only needed to parse inline assembly

// Every backend your LLVM build contains (for cross-compiling)
llvm.InitializeAllTargetInfos();
llvm.InitializeAllTargets();
llvm.InitializeAllTargetMCs();
llvm.InitializeAllAsmPrinters();
llvm.InitializeAllAsmParsers();
llvm.InitializeAllDisassemblers();
```

Like other LLVM functions, `InitializeNative*` return `false` on success.

You can only target backends that were compiled into your LLVM. Many prebuilt Windows packages include only x86, for example. If a backend is missing, `lookupTarget` prints `No available targets are compatible with triple "..."` and returns `null`.

## Target triples

| Triple | Platform |
|---|---|
| `x86_64-pc-linux-gnu` | Linux x86-64 |
| `aarch64-unknown-linux-gnu` | Linux ARM64 |
| `x86_64-apple-darwin` | macOS Intel |
| `arm64-apple-darwin` | macOS Apple Silicon |
| `x86_64-pc-windows-msvc` | Windows x86-64 (MSVC ABI) |
| `wasm32-unknown-unknown` | WebAssembly |

`llvm.config.LLVM_DEFAULT_TARGET_TRIPLE` is the triple LLVM was configured for, which is normally the host. `llvm.config.LLVM_HOST_TRIPLE` is the machine LLVM itself was built on.

## Target and TargetMachine

```js
const target = llvm.TargetRegistry.lookupTarget(triple);   // Target, or null
target.getName();              // 'x86-64'
target.getShortDescription();  // '64-bit X86: EM64T and AMD64'
```

`createTargetMachine` takes up to seven arguments. Only the first two are required:

```js
const machine = target.createTargetMachine(
    triple,                   // target triple
    'generic',                // CPU, e.g. 'generic', 'x86-64-v3', 'apple-m1'
    '',                       // features, e.g. '+avx2,+fma'
    llvm.Reloc.PIC_,          // relocation model
    llvm.CodeModel.Small,     // code model
    llvm.CodeGenOpt.Default,  // backend optimization level
    false                     // JIT
);
```

The CPU name `'native'` isn't understood here: LLVM prints `'native' is not a recognized processor for this target (ignoring processor)` and falls back to a generic CPU. Pass a real CPU name instead.

| Method | Description |
|---|---|
| `createDataLayout()` | `DataLayout` for this target; pass it to `mod.setDataLayout` |
| `emitToFile(mod, path, fileType)` | Write an object or assembly file |
| `emitToBuffer(mod, fileType)` | Return a Node.js `Buffer` instead |

Always set the module's triple and data layout **before** optimizing. The optimizer uses them, and code generation fails or produces wrong code if they don't match the machine.

### Options

| Namespace | Values | Notes |
|---|---|---|
| `llvm.Reloc` | `Static`, `PIC_`, `DynamicNoPIC`, `ROPI`, `RWPI`, `ROPI_RWPI` | Use `PIC_` for shared libraries and for PIE executables, which most Linux distributions build by default |
| `llvm.CodeModel` | `Tiny`, `Small`, `Kernel`, `Medium`, `Large` | `Small` (code and data within 2 GB) is the normal choice |
| `llvm.CodeGenOpt` | `None`, `Less`, `Default`, `Aggressive` | Backend optimization (instruction selection, scheduling, register allocation): roughly `-O0` to `-O3` |
| `llvm.CodeGenFileType` | `Object`, `Assembly`, `Null` | `Null` runs code generation without producing output |

`CodeGenOpt` only affects the backend. IR-level optimization is done by the pass manager.

## Optimizing IR

### The standard pipeline

`ModulePassManager` is created with LLVM's default pipeline for the requested level, the same one `clang -O2` uses. Usually this is all you need:

```js
const mpm = new llvm.ModulePassManager(llvm.OptimizationLevel.O2);
mpm.run(mod);
```

| Level | Pipeline |
|---|---|
| `llvm.OptimizationLevel.O0` | Minimal: only passes needed for correctness (always-inline and similar) |
| `O1` | Fast, basic optimizations |
| `O2` | Recommended default |
| `O3` | `O2` plus more aggressive inlining and loop optimizations |
| `Os` / `Oz` | Since LLVM 23 these run the `O2` pipeline. To optimize for size, also add the `OptimizeForSize` (`optsize`) or `MinSize` (`minsize`) attribute to your functions |

`new llvm.ModulePassManager()` with no arguments uses `O0`.

The example below turns a stack-based function into a single instruction:

```llvm
; before                                  ; after O2
define i32 @twice(i32 %0) {               define i32 @twice(i32 %0) #0 {
entry:                                    entry:
  %x = alloca i32, align 4                  %r = shl i32 %0, 1
  store i32 %0, ptr %x, align 4             ret i32 %r
  %v = load i32, ptr %x, align 4          }
  %r = add i32 %v, %v
  ret i32 %r
}
```

### Adding passes

`createFunctionPassManager(ltoPhase?)` returns a `FunctionPassManager` that already contains LLVM's function simplification pipeline for the module pass manager's level. You can append extra passes to it, then add it to the module pipeline:

```js
const mpm = new llvm.ModulePassManager(llvm.OptimizationLevel.O1);
const fpm = mpm.createFunctionPassManager(llvm.ThinOrFullLTOPhase.None);

fpm.addSROAPass();          // promote allocas to registers, split aggregates
fpm.addEarlyCSEPass(true);  // common subexpression elimination (true = with MemorySSA)
fpm.addInstCombinePass();   // peephole simplifications

mpm.addFunctionPasses(fpm);
mpm.addVerifierPass();      // check the IR after the pipeline
mpm.run(mod);
```

Notes:

- Don't call `createFunctionPassManager` on an `O0` pass manager. LLVM's function simplification pipeline requires optimization to be on, and LLVM builds with assertions enabled abort.
- Only `SROA`, `EarlyCSE` and `InstCombine` can be added individually. Fully custom pipelines aren't supported yet.
- `llvm.ThinOrFullLTOPhase` (`None`, `ThinLTOPreLink`, `ThinLTOPostLink`, `FullLTOPreLink`, `FullLTOPostLink`) tunes the pipeline for link-time optimization. Use `None` when you aren't doing LTO.

## Calling conventions

```js
fn.setCallingConv(llvm.CallingConv.Fast);
fn.getCallingConv();   // number
```

Common values: `C` (default), `Fast`, `Cold`, `Tail`, `X86_StdCall`, `X86_FastCall`, `X86_ThisCall`, `X86_VectorCall`, `X86_64_SysV`, `Win64`, `ARM_AAPCS`, `ARM_AAPCS_VFP`, `AArch64_VectorCall`, `WASM_EmscriptenInvoke`. The full list is in `llvm.CallingConv`.

A call must use the same convention as the function it calls. The verifier doesn't catch a mismatch, and the call has undefined behavior at run time.

## Next steps

- [Utilities](Utilities): bitcode output, linking modules, attributes
- [Debug Info](Debug-Info): make the output debuggable
- [LLVM's new pass manager](https://llvm.org/docs/NewPassManager.html)

# Code Generation

Compile LLVM IR to native object files and executables.

## Overview

Code generation involves three main steps:

1. Initialize target backends
2. Create a TargetMachine for your target platform
3. Emit IR to object file or in-memory buffer

## Initialization

Initialize target information before creating TargetMachine:

`javascript
import llvm from 'llvm-bindings';

// Initialize all targets
llvm.InitializeAllTargetInfos();
llvm.InitializeAllTargets();
llvm.InitializeAllTargetMCs();
llvm.InitializeAllAsmPrinters();

// Or initialize only native target
llvm.InitializeNativeTarget();
llvm.InitializeNativeTargetAsmPrinter();
`

## Target Registry

Look up compilation targets:

`javascript
const target = llvm.TargetRegistry.lookupTarget('x86_64');
if (!target) {
    console.error('Target not found');
    process.exit(1);
}

console.log(target.getName());           // 'x86-64'
console.log(target.getShortDescription()); // description
`

**Common Target Triples:**

- x86_64-unknown-linux-gnu - Linux x86-64
- x86_64-apple-darwin - macOS x86-64
- arch64-apple-darwin - macOS ARM64
- arch64-unknown-linux-gnu - Linux ARM64
- x86_64-pc-windows-msvc - Windows x86-64
- wasm32-unknown-unknown - WebAssembly

## TargetMachine

Represents a compilation target.

**Creation:**

`javascript
const target = llvm.TargetRegistry.lookupTarget('x86_64');

// Minimal configuration
const machine = target.createTargetMachine(
    'x86_64-unknown-linux-gnu',
    'generic',
    ''
);

// With relocation model
const machine = target.createTargetMachine(
    'x86_64-unknown-linux-gnu',
    'generic',
    '',
    llvm.Reloc.PIC_,
);

// Full configuration
const machine = target.createTargetMachine(
    'x86_64-unknown-linux-gnu',  // Target triple
    'generic',                    // CPU
    '',                           // Features
    llvm.Reloc.PIC_,             // Relocation model
    llvm.CodeModel.Small,        // Code model
    llvm.CodeGenOpt.Default,     // Optimization level
    false                        // JIT mode
);
`

**Methods:**

`javascript
// Get data layout for target
const dataLayout = machine.createDataLayout();
module.setDataLayout(dataLayout);

// Emit to file
machine.emitToFile(module, '/path/to/output.o', llvm.CodeGenFileType.Object);

// Emit to buffer
const buffer = machine.emitToBuffer(module, llvm.CodeGenFileType.Object);
`

## Relocation Models

Controls how code addresses are resolved:

`javascript
llvm.Reloc.Static          // No relocation (position-independent not required)
llvm.Reloc.PIC_            // Position-independent code
llvm.Reloc.DynamicNoPIC    // Dynamic linking without PIC
llvm.Reloc.ROPI           // Read-only position independent
llvm.Reloc.RWPI           // Read-write position independent
llvm.Reloc.ROPI_RWPI      // Combined ROPI and RWPI
`

## Code Models

Defines assumptions about code and data size:

`javascript
llvm.CodeModel.Tiny        // Code is very small (<= 1 KB)
llvm.CodeModel.Small       // Code and data fit in 2 GB (default)
llvm.CodeModel.Kernel      // Kernel mode (address space limitations)
llvm.CodeModel.Medium      // Medium code and data size
llvm.CodeModel.Large       // Large code and data size (no assumptions)
`

## Optimization Levels

`javascript
llvm.CodeGenOpt.None       // -O0: No optimization
llvm.CodeGenOpt.Less       // -O1: Light optimization
llvm.CodeGenOpt.Default    // -O2: Balanced optimization
llvm.CodeGenOpt.Aggressive // -O3: Maximum optimization
`

## Code Generation File Types

`javascript
llvm.CodeGenFileType.Assembly  // .s assembly file
llvm.CodeGenFileType.Object    // .o object file
llvm.CodeGenFileType.Null      // No output
`

## Complete Example: Compile to Object File

`javascript
import llvm from 'llvm-bindings';
import { writeFileSync } from 'fs';

// Initialize targets
llvm.InitializeAllTargetInfos();
llvm.InitializeAllTargets();
llvm.InitializeAllTargetMCs();
llvm.InitializeAllAsmPrinters();

// Create module with code
const context = new llvm.LLVMContext();
const module = new llvm.Module('example', context);
const builder = new llvm.IRBuilder(context);

// Create add function
const funcType = llvm.FunctionType.get(
    llvm.Type.getInt32Ty(context),
    [llvm.Type.getInt32Ty(context), llvm.Type.getInt32Ty(context)],
    false
);
const addFunc = llvm.Function.Create(
    funcType,
    llvm.GlobalValue.LinkageTypes.ExternalLinkage,
    'add',
    module
);

const entryBB = llvm.BasicBlock.Create(context, 'entry', addFunc);
builder.SetInsertPoint(entryBB);
const result = builder.CreateAdd(addFunc.getArg(0), addFunc.getArg(1));
builder.CreateRet(result);

// Get target and create machine
const target = llvm.TargetRegistry.lookupTarget('x86_64')!;
const machine = target.createTargetMachine(
    'x86_64-unknown-linux-gnu',
    'generic',
    '',
    llvm.Reloc.PIC_,
    llvm.CodeModel.Small,
    llvm.CodeGenOpt.Default
);

// Set module data layout to match target
module.setDataLayout(machine.createDataLayout());

// Emit to object file
machine.emitToFile(module, '/tmp/output.o', llvm.CodeGenFileType.Object);
console.log('Generated /tmp/output.o');

// Or emit to buffer
const objectBuffer = machine.emitToBuffer(module, llvm.CodeGenFileType.Object);
console.log('Generated', objectBuffer.length, 'bytes');
`

## Pass Managers

Optimize and analyze code with passes.

### OptimizationLevel

Control optimization pipeline:

`javascript
llvm.OptimizationLevel.O0   // No optimization
llvm.OptimizationLevel.O1   // Light optimization
llvm.OptimizationLevel.O2   // Balanced optimization
llvm.OptimizationLevel.O3   // Maximum optimization
llvm.OptimizationLevel.Os   // Optimize for size (runs O2 pipeline + size attribute)
llvm.OptimizationLevel.Oz   // Minimize size (runs O2 pipeline + minsize attribute)
`

### ModulePassManager

Run module-level passes:

`javascript
// Create with optimization level
const mpm = new llvm.ModulePassManager(llvm.OptimizationLevel.O2);

// Or use default
const mpm = new llvm.ModulePassManager();

// Run on module
mpm.run(module);
`

### FunctionPassManager

Run function-level passes:

`javascript
const mpm = new llvm.ModulePassManager(llvm.OptimizationLevel.O2);

// Create function pass manager
const fpm = mpm.createFunctionPassManager(llvm.ThinOrFullLTOPhase.None);

// Add passes
fpm.addSROAPass();           // Scalar Replacement of Aggregates
fpm.addEarlyCSEPass();       // Early Common Subexpression Elimination
fpm.addInstCombinePass();    // Instruction Combining

// Add function passes to module pipeline
mpm.addFunctionPasses(fpm);

// Add verification pass
mpm.addVerifierPass();

// Run module passes
mpm.run(module);
`

### Available Passes

`javascript
// Function-level passes
fpm.addSROAPass()              // Scalar Replacement of Aggregates
fpm.addEarlyCSEPass()          // Early Common Subexpression Elimination
fpm.addInstCombinePass()       // Instruction Combining
`

### LTO Phases

For Link-Time Optimization:

`javascript
llvm.ThinOrFullLTOPhase.None                // No LTO
llvm.ThinOrFullLTOPhase.ThinLTOPreLink      // Thin LTO pre-link
llvm.ThinOrFullLTOPhase.ThinLTOPostLink     // Thin LTO post-link
llvm.ThinOrFullLTOPhase.FullLTOPreLink      // Full LTO pre-link
llvm.ThinOrFullLTOPhase.FullLTOPostLink     // Full LTO post-link
`

## Example: Optimize Before Compilation

`javascript
import llvm from 'llvm-bindings';

// ... (create module with code) ...

// Initialize targets
llvm.InitializeAllTargetInfos();
llvm.InitializeAllTargets();
llvm.InitializeAllTargetMCs();
llvm.InitializeAllAsmPrinters();

// Optimize module
const mpm = new llvm.ModulePassManager(llvm.OptimizationLevel.O2);
const fpm = mpm.createFunctionPassManager(llvm.ThinOrFullLTOPhase.None);

fpm.addEarlyCSEPass();
fpm.addInstCombinePass();
mpm.addFunctionPasses(fpm);
mpm.addVerifierPass();

console.log('Running optimization passes...');
mpm.run(module);

// Compile optimized code
const target = llvm.TargetRegistry.lookupTarget('x86_64')!;
const machine = target.createTargetMachine(
    'x86_64-unknown-linux-gnu',
    'generic',
    '',
    llvm.Reloc.PIC_,
    llvm.CodeModel.Small,
    llvm.CodeGenOpt.Default
);

module.setDataLayout(machine.createDataLayout());
machine.emitToFile(module, 'optimized.o', llvm.CodeGenFileType.Object);
`

## Calling Convention

Specify how functions pass arguments:

`javascript
llvm.CallingConv.C             // C calling convention
llvm.CallingConv.Fast          // Fast calling convention
llvm.CallingConv.Cold          // Cold (rarely executed)
llvm.CallingConv.X86_StdCall   // x86 standard call
llvm.CallingConv.X86_FastCall  // x86 fast call
llvm.CallingConv.X86_ThisCall  // x86 this call (member functions)
llvm.CallingConv.ARM_AAPCS     // ARM AAPCS
llvm.CallingConv.ARM_AAPCS_VFP // ARM AAPCS with VFP
llvm.CallingConv.X86_64_SysV   // x86-64 System V
llvm.CallingConv.Win64         // Windows x64
`

**Usage:**

`javascript
func.setCallingConv(llvm.CallingConv.Fast);
const cc = func.getCallingConv();
`

## Next Steps

- Learn about [Pass managers and optimization strategies](https://llvm.org/docs/Passes/)
- Read LLVM's [code generation documentation](https://llvm.org/docs/CodeGenerator/)
- Check out the [Quick Start](Quick-Start) for practical examples

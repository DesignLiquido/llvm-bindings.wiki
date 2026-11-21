# Utilities

Utility functions for verification, intrinsics, linking, and configuration.

## Module Verification

Verify that generated IR is well-formed:

`javascript
// Verify a single function
if (llvm.verifyFunction(func)) {
    console.error('Function verification failed');
    process.exit(1);
}

// Verify entire module
if (llvm.verifyModule(module)) {
    console.error('Module verification failed');
    process.exit(1);
}
`

## Intrinsic Functions

LLVM intrinsics are built-in functions representing operations that cannot be expressed in IR alone.

**Declaration:**

`javascript
// Get intrinsic function
const memcpyFunc = llvm.Intrinsic.getDeclaration(
    module,
    llvm.Intrinsic.memcpy,
    [
        llvm.Type.getInt8PtrTy(context),  // dest type
        llvm.Type.getInt8PtrTy(context),  // src type
        llvm.Type.getInt64Ty(context)     // size type
    ]
);
`

**Available Intrinsics:**

### Memory Operations

`javascript
llvm.Intrinsic.memcpy              // Copy memory
llvm.Intrinsic.memmove             // Move memory
llvm.Intrinsic.memset              // Set memory to value
llvm.Intrinsic.memcpy_inline       // Inline memcpy
llvm.Intrinsic.memmove_element_unordered_atomic
llvm.Intrinsic.memset_element_unordered_atomic
`

### Math Functions

`javascript
llvm.Intrinsic.sin
llvm.Intrinsic.cos
llvm.Intrinsic.sqrt
llvm.Intrinsic.pow
llvm.Intrinsic.exp
llvm.Intrinsic.exp2
llvm.Intrinsic.log
llvm.Intrinsic.log2
llvm.Intrinsic.log10
llvm.Intrinsic.fabs
llvm.Intrinsic.ceil
llvm.Intrinsic.floor
llvm.Intrinsic.trunc
llvm.Intrinsic.round
llvm.Intrinsic.rint
llvm.Intrinsic.nearbyint
llvm.Intrinsic.maxnum
llvm.Intrinsic.minnum
llvm.Intrinsic.maximum
llvm.Intrinsic.minimum
llvm.Intrinsic.copysign
llvm.Intrinsic.fma              // Fused multiply-add
`

### Bit Operations

`javascript
llvm.Intrinsic.bitreverse        // Reverse bits
llvm.Intrinsic.bswap             // Byte swap
llvm.Intrinsic.ctlz              // Count leading zeros
llvm.Intrinsic.cttz              // Count trailing zeros
llvm.Intrinsic.ctpop             // Count set bits (population count)
llvm.Intrinsic.fshl              // Funnel shift left
llvm.Intrinsic.fshr              // Funnel shift right
`

### Atomic Operations

`javascript
llvm.Intrinsic.sadd_with_overflow
llvm.Intrinsic.uadd_with_overflow
llvm.Intrinsic.ssub_with_overflow
llvm.Intrinsic.usub_with_overflow
llvm.Intrinsic.smul_with_overflow
llvm.Intrinsic.umul_with_overflow
`

### Exception Handling

`javascript
llvm.Intrinsic.eh_typeid_for
llvm.Intrinsic.eh_exceptionpointer
llvm.Intrinsic.eh_exceptioncode
llvm.Intrinsic.eh_unwind_init
llvm.Intrinsic.eh_dwarf_cfa
`

### Debug Operations

`javascript
llvm.Intrinsic.dbg_declare
llvm.Intrinsic.dbg_value
llvm.Intrinsic.dbg_label
llvm.Intrinsic.dbg_addr
`

### Optimization Hints

`javascript
llvm.Intrinsic.assume          // Assume condition is true
llvm.Intrinsic.expect          // Expect value (for branch prediction)
llvm.Intrinsic.invariant_start // Begin invariant section
llvm.Intrinsic.invariant_end   // End invariant section
llvm.Intrinsic.launder_invariant_group
llvm.Intrinsic.strip_invariant_group
`

### Stack Intrinsics

`javascript
llvm.Intrinsic.stacksave       // Save stack pointer
llvm.Intrinsic.stackrestore    // Restore stack pointer
llvm.Intrinsic.stackprotector  // Stack protection
`

### Other

`javascript
llvm.Intrinsic.trap            // Trap execution
llvm.Intrinsic.debugtrap       // Debug trap
llvm.Intrinsic.donothing       // No-op
llvm.Intrinsic.returnaddress   // Get return address
llvm.Intrinsic.frameaddress    // Get frame address
llvm.Intrinsic.prefetch        // Prefetch memory
`

**Example: Using memcpy**

`javascript
// Get memcpy intrinsic
const memcpyIntrinsic = llvm.Intrinsic.getDeclaration(
    module,
    llvm.Intrinsic.memcpy,
    [
        llvm.Type.getInt8PtrTy(context),
        llvm.Type.getInt8PtrTy(context),
        llvm.Type.getInt64Ty(context)
    ]
);

// Call it
const dest = builder.CreateAlloca(llvm.Type.getInt8Ty(context), builder.getInt32(100));
const src = builder.CreateAlloca(llvm.Type.getInt8Ty(context), builder.getInt32(100));

builder.CreateCall(memcpyIntrinsic, [
    builder.CreateBitCast(dest, llvm.Type.getInt8PtrTy(context)),
    builder.CreateBitCast(src, llvm.Type.getInt8PtrTy(context)),
    builder.getInt64(100),
    builder.getInt1(false)  // isVolatile
]);
`

## Module Linking

Combine multiple modules:

`javascript
const linker = new llvm.Linker(destModule);

// Link another module into dest
if (linker.linkInModule(srcModule)) {
    console.error('Linking failed');
    process.exit(1);
}

// Or use static method
if (llvm.Linker.linkModules(destModule, srcModule)) {
    console.error('Linking failed');
}
`

## IR File Parsing

Parse LLVM IR from file:

`javascript
const errorDiag = new llvm.SMDiagnostic();

const parsedModule = llvm.parseIRFile(
    '/path/to/file.ll',
    errorDiag,
    context
);

if (!parsedModule) {
    console.error('Parse failed');
}
`

## Bitcode Operations

Write modules to LLVM bitcode format:

`javascript
// Write bitcode to file
llvm.WriteBitcodeToFile(module, '/path/to/output.bc');
`

## Configuration Info

Access LLVM configuration information:

`javascript
// LLVM version
console.log(llvm.config.LLVM_VERSION_MAJOR);      // Major version
console.log(llvm.config.LLVM_VERSION_MINOR);      // Minor version
console.log(llvm.config.LLVM_VERSION_PATCH);      // Patch version
console.log(llvm.config.LLVM_VERSION_STRING);     // Version string

// Target information
console.log(llvm.config.LLVM_DEFAULT_TARGET_TRIPLE);  // Default target
console.log(llvm.config.LLVM_HOST_TRIPLE);            // Host triple
console.log(llvm.config.LLVM_ON_UNIX);                // 1 if UNIX, 0 if Windows
`

**Example:**

`javascript
import llvm from 'llvm-bindings';

console.log('LLVM Version:', llvm.config.LLVM_VERSION_STRING);
console.log('Default Triple:', llvm.config.LLVM_DEFAULT_TARGET_TRIPLE);
console.log('Host Triple:', llvm.config.LLVM_HOST_TRIPLE);
console.log('Unix System:', llvm.config.LLVM_ON_UNIX === 1 ? 'Yes' : 'No');
`

## Global String Creation

Create string constants in modules:

`javascript
// Create module-level string
const globalStr = builder.CreateGlobalString('Hello World', 'msg_str', 0, module);

// Create global string pointer (returns pointer to string)
const strPtr = builder.CreateGlobalStringPtr('Error message', 'err', 0, module);
`

## Attributes

Add attributes to functions and parameters:

`javascript
// Get attribute
const attr = llvm.Attribute.get(context, llvm.Attribute.AttrKind.NoInline);

// Add to function
func.addFnAttr(llvm.Attribute.AttrKind.AlwaysInline);

// Add to parameter
func.addParamAttr(0, llvm.Attribute.AttrKind.ByVal);

// Add to return value
func.addRetAttr(llvm.Attribute.AttrKind.NonNull);
`

**Available Attributes:**

`javascript
llvm.Attribute.AttrKind.AlwaysInline
llvm.Attribute.AttrKind.NoInline
llvm.Attribute.AttrKind.InlineHint
llvm.Attribute.AttrKind.NoAlias
llvm.Attribute.AttrKind.NoReturn
llvm.Attribute.AttrKind.NoUnwind
llvm.Attribute.AttrKind.ReadOnly
llvm.Attribute.AttrKind.ReadNone
llvm.Attribute.AttrKind.WriteOnly
llvm.Attribute.AttrKind.StackProtect
llvm.Attribute.AttrKind.StackProtectReq
llvm.Attribute.AttrKind.StackProtectStrong
llvm.Attribute.AttrKind.SanitizeAddress
llvm.Attribute.AttrKind.SanitizeMemory
llvm.Attribute.AttrKind.SanitizeThread
llvm.Attribute.AttrKind.WillReturn
llvm.Attribute.AttrKind.ByVal
llvm.Attribute.AttrKind.ByRef
llvm.Attribute.AttrKind.InAlloca
llvm.Attribute.AttrKind.Returned
llvm.Attribute.AttrKind.ZExt
llvm.Attribute.AttrKind.SExt
llvm.Attribute.AttrKind.Alignment
llvm.Attribute.AttrKind.Dereferenceable
llvm.Attribute.AttrKind.DereferenceableOrNull
// ... and many more
`

## Example: Complete Utility Usage

`javascript
import llvm from 'llvm-bindings';
import { readFileSync } from 'fs';

// Check LLVM version
console.log('Using LLVM', llvm.config.LLVM_VERSION_STRING);

// Create first module
const context = new llvm.LLVMContext();
const module1 = new llvm.Module('lib', context);
const builder = new llvm.IRBuilder(context);

// Create helper function
const helperType = llvm.FunctionType.get(
    llvm.Type.getInt32Ty(context),
    [],
    false
);
const helperFunc = llvm.Function.Create(
    helperType,
    llvm.GlobalValue.LinkageTypes.InternalLinkage,
    'helper',
    module1
);

const bb = llvm.BasicBlock.Create(context, 'entry', helperFunc);
builder.SetInsertPoint(bb);
builder.CreateRet(builder.getInt32(42));

// Add attributes
helperFunc.addFnAttr(llvm.Attribute.AttrKind.NoUnwind);
helperFunc.addFnAttr(llvm.Attribute.AttrKind.ReadNone);

// Verify
llvm.verifyFunction(helperFunc);
llvm.verifyModule(module1);

console.log('Module 1:');
console.log(module1.print());
`

## Next Steps

- Review [Code Generation](Code-Generation) for compilation
- Check [Instructions](Instructions) for more IR operations
- Read [LLVM Intrinsics Reference](https://llvm.org/docs/LangRef/#intrinsics)

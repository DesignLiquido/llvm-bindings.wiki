# Debug Info

Add debugging symbols and metadata to your compiled code.

## Overview

Debug information allows debuggers to map machine code back to source code, variables, and types. The DIBuilder simplifies creating DWARF debug metadata.

## DIBuilder

Main interface for creating debug metadata.

**Construction:**

`javascript
const diBuilder = new llvm.DIBuilder(module);
`

## DIFile

Represents a source file.

**Creation:**

`javascript
const diFile = diBuilder.createFile('main.c', '/path/to/project');
`

## DICompileUnit

Represents the compilation context (whole file).

**Creation:**

`javascript
const compileUnit = diBuilder.createCompileUnit(
    llvm.dwarf.SourceLanguage.DW_LANG_C,  // Language
    diFile,                                 // File
    'clang',                               // Producer (compiler)
    true,                                  // isOptimized
    '',                                    // Flags
    0                                      // Runtime version
);
`

## Supported Languages

`javascript
llvm.dwarf.SourceLanguage.DW_LANG_C
llvm.dwarf.SourceLanguage.DW_LANG_C_plus_plus
llvm.dwarf.SourceLanguage.DW_LANG_C99
llvm.dwarf.SourceLanguage.DW_LANG_C11
llvm.dwarf.SourceLanguage.DW_LANG_C_plus_plus_11
llvm.dwarf.SourceLanguage.DW_LANG_C_plus_plus_14
llvm.dwarf.SourceLanguage.DW_LANG_Python
llvm.dwarf.SourceLanguage.DW_LANG_Rust
llvm.dwarf.SourceLanguage.DW_LANG_Swift
llvm.dwarf.SourceLanguage.DW_LANG_Go
// ... and more
`

## DIBasicType

Represents a basic type (int, float, etc.).

**Creation:**

`javascript
// int
const intType = diBuilder.createBasicType(
    'int',
    32,  // size in bits
    llvm.dwarf.TypeKind.DW_ATE_signed
);

// unsigned int
const uintType = diBuilder.createBasicType(
    'unsigned int',
    32,
    llvm.dwarf.TypeKind.DW_ATE_unsigned
);

// double
const doubleType = diBuilder.createBasicType(
    'double',
    64,
    llvm.dwarf.TypeKind.DW_ATE_float
);

// bool
const boolType = diBuilder.createBasicType(
    'bool',
    1,
    llvm.dwarf.TypeKind.DW_ATE_boolean
);
`

**Type Encodings:**

`javascript
llvm.dwarf.TypeKind.DW_ATE_address
llvm.dwarf.TypeKind.DW_ATE_boolean
llvm.dwarf.TypeKind.DW_ATE_complex_float
llvm.dwarf.TypeKind.DW_ATE_float
llvm.dwarf.TypeKind.DW_ATE_signed
llvm.dwarf.TypeKind.DW_ATE_unsigned
llvm.dwarf.TypeKind.DW_ATE_signed_char
llvm.dwarf.TypeKind.DW_ATE_unsigned_char
// ... and more
`

## DISubroutineType

Represents a function/subroutine type.

**Creation:**

`javascript
const intType = diBuilder.createBasicType('int', 32, llvm.dwarf.TypeKind.DW_ATE_signed);

const paramTypes = diBuilder.getOrCreateTypeArray([
    intType,
    intType
]);

const functionType = diBuilder.createSubroutineType(paramTypes);
`

## DISubprogram

Represents a function definition.

**Creation:**

`javascript
const subprogram = diBuilder.createFunction(
    compileUnit,                                    // Scope
    'add',                                          // Name
    'add',                                          // Linkage name
    diFile,                                         // File
    1,                                              // Line
    functionType,                                   // Type
    1,                                              // Scope line
    llvm.DINode.DIFlags.FlagPrototyped,            // Flags
    llvm.DISubprogram.DISPFlags.SPFlagDefinition   // SP Flags
);

// Connect to LLVM function
llvmFunction.setSubprogram(subprogram);
`

**DIFlags:**

`javascript
llvm.DINode.DIFlags.FlagZero
llvm.DINode.DIFlags.FlagPrivate
llvm.DINode.DIFlags.FlagProtected
llvm.DINode.DIFlags.FlagPublic
llvm.DINode.DIFlags.FlagFwdDecl
llvm.DINode.DIFlags.FlagArtificial
llvm.DINode.DIFlags.FlagExplicit
llvm.DINode.DIFlags.FlagPrototyped
llvm.DINode.DIFlags.FlagVirtual
// ... and more
`

**DISubprogram Flags:**

`javascript
llvm.DISubprogram.DISPFlags.SPFlagZero
llvm.DISubprogram.DISPFlags.SPFlagDefinition
llvm.DISubprogram.DISPFlags.SPFlagOptimized
llvm.DISubprogram.DISPFlags.SPFlagLocalToUnit
llvm.DISubprogram.DISPFlags.SPFlagVirtual
llvm.DISubprogram.DISPFlags.SPFlagPureVirtual
// ... and more
`

## DILocation

Source location (file, line, column).

**Creation:**

`javascript
const location = llvm.DILocation.get(context, 42, 5, diScope);
// file line 42, column 5 in given scope
`

## DILocalVariable

Represents a local variable (parameter or auto variable).

**Parameter Variable:**

`javascript
const paramVar = diBuilder.createParameterVariable(
    subprogram,              // Scope (function)
    'x',                     // Name
    0,                       // Argument number
    diFile,                  // File
    42,                      // Line
    intType,                 // Type
    true                     // alwaysPreserve
);
`

**Auto Variable:**

`javascript
const localVar = diBuilder.createAutoVariable(
    subprogram,              // Scope
    'sum',                   // Name
    diFile,                  // File
    45,                      // Line
    intType,                 // Type
    true                     // alwaysPreserve
);
`

## DIExpression

Describes how to compute a value from a location.

**Creation:**

`javascript
const expr = diBuilder.createExpression();
// Use for simple dbg_declare/dbg_value with no transformation
`

## Inserting Debug Instructions

### dbg_declare

Declare a local variable at a memory location:

`javascript
const dbgDeclare = diBuilder.insertDeclare(
    alloca,              // Storage location (memory)
    variable,            // DILocalVariable
    expr,                // DIExpression
    location,            // DILocation
    insertBB             // BasicBlock to insert in
);

// Or before specific instruction
const dbgDeclare = diBuilder.insertDeclare(
    alloca,
    variable,
    expr,
    location,
    insertBefore         // Instruction to insert before
);
`

### dbg_value

Assign a value to a debug variable:

`javascript
const dbgValue = diBuilder.insertDbgValueIntrinsic(
    value,               // The value being assigned
    variable,            // DILocalVariable
    expr,                // DIExpression
    location,            // DILocation
    insertBB             // BasicBlock to insert in
);
`

## Complete Debug Example

`javascript
import llvm from 'llvm-bindings';

const context = new llvm.LLVMContext();
const module = new llvm.Module('debug_example', context);
const builder = new llvm.IRBuilder(context);
const diBuilder = new llvm.DIBuilder(module);

// Create debug file and compile unit
const diFile = diBuilder.createFile('add.c', '/home/user/projects');
const compileUnit = diBuilder.createCompileUnit(
    llvm.dwarf.SourceLanguage.DW_LANG_C,
    diFile,
    'clang',
    true,
    '',
    0
);

// Create debug types
const intType = diBuilder.createBasicType(
    'int',
    32,
    llvm.dwarf.TypeKind.DW_ATE_signed
);

// Create function type
const paramTypes = diBuilder.getOrCreateTypeArray([intType, intType]);
const funcType = diBuilder.createSubroutineType(paramTypes);

// Create LLVM function
const llvmFuncType = llvm.FunctionType.get(
    llvm.Type.getInt32Ty(context),
    [llvm.Type.getInt32Ty(context), llvm.Type.getInt32Ty(context)],
    false
);
const func = llvm.Function.Create(
    llvmFuncType,
    llvm.GlobalValue.LinkageTypes.ExternalLinkage,
    'add',
    module
);

// Create debug subprogram
const subprogram = diBuilder.createFunction(
    compileUnit,
    'add',
    'add',
    diFile,
    1,
    funcType,
    1,
    llvm.DINode.DIFlags.FlagPrototyped,
    llvm.DISubprogram.DISPFlags.SPFlagDefinition
);
func.setSubprogram(subprogram);

// Create entry block
const entryBB = llvm.BasicBlock.Create(context, 'entry', func);
builder.SetInsertPoint(entryBB);

// Get arguments
const arg0 = func.getArg(0);
const arg1 = func.getArg(1);

// Create debug location
const location = llvm.DILocation.get(context, 2, 1, subprogram);

// Create debug variables for parameters
const var0 = diBuilder.createParameterVariable(
    subprogram, 'a', 0, diFile, 1, intType, true
);
const var1 = diBuilder.createParameterVariable(
    subprogram, 'b', 1, diFile, 1, intType, true
);

// Set debug locations for arguments
const expr = diBuilder.createExpression();
diBuilder.insertDeclare(arg0, var0, expr, location, entryBB);
diBuilder.insertDeclare(arg1, var1, expr, location, entryBB);

// Create result variable
const resultVar = diBuilder.createAutoVariable(
    subprogram, 'result', diFile, 2, intType, true
);

// Create add instruction
const result = builder.CreateAdd(arg0, arg1, 'result');
result.setDebugLoc(location);

// Add debug value for result
diBuilder.insertDbgValueIntrinsic(result, resultVar, expr, location, entryBB);

// Return
builder.CreateRet(result);

// Finalize debug info
diBuilder.finalize();

console.log(module.print());
`

## Debug Constants

**DWARF Version:**

`javascript
llvm.dwarf.LLVMConstants.DWARF_VERSION  // Current DWARF version
`

**LLVM Debug Metadata Version:**

`javascript
llvm.LLVMConstants.DEBUG_METADATA_VERSION
`

## Next Steps

- Review [Instructions](Instructions) for instruction details
- Check [Core Classes](Core-Classes) for more context
- Read [LLVM DWARF documentation](https://llvm.org/docs/SourceLevelDebugging/)

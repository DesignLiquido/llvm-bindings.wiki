# API Documentation

Welcome to the llvm-bindings API documentation! This wiki contains comprehensive information about all available APIs in the llvm-bindings library.

## Table of Contents

1. **[Quick Start](Quick-Start)** - Get started with basic examples
2. **[Core Classes](Core-Classes)** - LLVMContext, Module, IRBuilder, Function, etc.
3. **[Types](Types)** - Type system (IntegerType, StructType, ArrayType, PointerType, etc.)
4. **[Values & Constants](Values-Constants)** - Value, Constant, ConstantInt, ConstantFP, etc.
5. **[Instructions](Instructions)** - All instruction types (Load, Store, BinaryOp, etc.)
6. **[Debug Info](Debug-Info)** - DIBuilder, DIFile, DIType, DIVariable, etc.
7. **[Code Generation](Code-Generation)** - Target, TargetMachine, Pass managers
8. **[Utility Functions](Utilities)** - Verification, intrinsics, linking

## LLVM Version Compatibility

| Library Version | LLVM Version |
|---|---|
| v10.0.x | 23.1.x |
| v9.1.x | 22.1.x |
| v9.0.x | 22.1.x |

See the main [README](https://github.com/DesignLiquido/llvm-bindings#compatibility) for complete version matrix.

## Key Features

- **Full LLVM IR API** - Create and manipulate LLVM intermediate representation
- **Code Generation** - Compile IR to object files and native code
- **Debug Support** - Embed debug information in generated code
- **TypeScript Support** - Full type definitions for all APIs
- **Multi-platform** - Runs on macOS, Linux, and Windows

## Need Help?

- Check the [Quick Start](Quick-Start) guide for common tasks
- Review the [main repository](https://github.com/DesignLiquido/llvm-bindings) for examples
- Open an [issue](https://github.com/DesignLiquido/llvm-bindings/issues) for questions or bug reports

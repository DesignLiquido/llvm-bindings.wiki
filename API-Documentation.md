# API Documentation

An index of everything `@designliquido/llvm-bindings` exports, with links to the page that explains each item. The exact signatures are in [`llvm-bindings.d.ts`](https://github.com/DesignLiquido/llvm-bindings/blob/master/llvm-bindings.d.ts).

Remember that only methods declared on a class itself can be called. Inherited methods throw `Illegal invocation`; see [Core Classes](Core-Classes).

## IR construction

| Export | Kind | Page |
|---|---|---|
| `LLVMContext` | class | [Core Classes](Core-Classes#llvmcontext) |
| `Module` | class (`Module.ModFlagBehavior`) | [Core Classes](Core-Classes#module) |
| `IRBuilder`, `IRBuilder.InsertPoint` | class | [Core Classes](Core-Classes#irbuilder), [Instructions](Instructions) |
| `Function`, `FunctionCallee` | class | [Core Classes](Core-Classes#function) |
| `BasicBlock` | class | [Core Classes](Core-Classes#basicblock) |
| `Argument` | class | [Core Classes](Core-Classes#argument) |

## Types

| Export | Page |
|---|---|
| `Type` (`Type.TypeID`) | [Types](Types) |
| `IntegerType`, `FunctionType`, `StructType`, `ArrayType`, `VectorType`, `PointerType` | [Types](Types) |
| `DataLayout` | [Types](Types#datalayout) |

## Values and constants

| Export | Page |
|---|---|
| `Value`, `User`, `Constant` | [Values & Constants](Values-Constants) |
| `ConstantInt`, `ConstantFP`, `ConstantArray`, `ConstantStruct`, `ConstantDataArray`, `ConstantPointerNull`, `ConstantExpr`, `UndefValue` | [Values & Constants](Values-Constants) |
| `GlobalValue` (`LinkageTypes`, `VisibilityTypes`), `GlobalObject`, `GlobalVariable` | [Values & Constants](Values-Constants#global-variables) |
| `APInt`, `APFloat` | [Values & Constants](Values-Constants#apint-and-apfloat) |

## Instructions

`Instruction` and its subclasses are returned by `IRBuilder.Create*`. Subclasses that have methods of their own:

| Class | Own methods |
|---|---|
| `Instruction` | `getParent`, `getModule`, `getFunction`, `getType`, `setDebugLoc`, `user_back` (first instruction that uses this one, or `null`; 10.0.1 and earlier only had the misspelled `use_back`, which still works) |
| `AllocaInst` | `getAllocatedType`, `getArraySize` |
| `StoreInst` | `getValueOperand`, `getPointerOperand`, `getPointerOperandType` |
| `ICmpInst` | `getSameSign`, `setSameSign` |
| `SelectInst` | `getCondition`, `getTrueValue`, `getFalseValue`, `setCondition`, `setTrueValue`, `setFalseValue` |
| `PHINode` | `addIncoming` |
| `SwitchInst` | `addCase` |
| `BranchInst` | `isConditional`, `isUnconditional`, `getCondition`, `getNumSuccessors`, `getSuccessor` |
| `ReturnInst` | `getReturnValue` |
| `LandingPadInst` | `setCleanup`, `addClause` |
| `AtomicRMWInst` (`AtomicRMWInst.BinOp`) | `getOperation` |

Every other instruction class (`LoadInst`, `CallInst`, `GetElementPtrInst`, casts, and so on) only has `getType` and `setDebugLoc`. `AtomicOrdering` is a separate constant object. See [Instructions](Instructions).

## Debug information

| Export | Page |
|---|---|
| `DIBuilder` | [Debug Info](Debug-Info) |
| `DIFile`, `DICompileUnit`, `DISubprogram` (`DISPFlags`), `DILexicalBlock`, `DILocation`, `DebugLoc` | [Debug Info](Debug-Info) |
| `DIBasicType`, `DISubroutineType`, `DILocalVariable`, `DIGlobalVariableExpression`, `DIExpression` | [Debug Info](Debug-Info) |
| `DINode` (`DIFlags`), `Metadata`, `MDNode` and other `DI*` base classes | [Debug Info](Debug-Info) |
| `dwarf.SourceLanguage`, `dwarf.TypeKind`, `dwarf.LLVMConstants`, `LLVMConstants` | [Debug Info](Debug-Info#constants) |

## Code generation and optimization

| Export | Page |
|---|---|
| `InitializeNativeTarget*`, `InitializeAll*` | [Code Generation](Code-Generation#initializing-targets) |
| `TargetRegistry`, `Target`, `TargetMachine` | [Code Generation](Code-Generation#target-and-targetmachine) |
| `Reloc`, `CodeModel`, `CodeGenOpt`, `CodeGenFileType` | [Code Generation](Code-Generation#options) |
| `ModulePassManager`, `FunctionPassManager`, `OptimizationLevel`, `ThinOrFullLTOPhase` | [Code Generation](Code-Generation#optimizing-ir) |
| `CallingConv` | [Code Generation](Code-Generation#calling-conventions) |

## Utilities

| Export | Page |
|---|---|
| `verifyFunction`, `verifyModule` | [Utilities](Utilities#verification) |
| `Intrinsic` (constants and `getDeclaration`) | [Utilities](Utilities#intrinsics) |
| `Attribute` (`Attribute.AttrKind`) | [Utilities](Utilities#attributes) |
| `Linker` | [Utilities](Utilities#linking-modules) |
| `WriteBitcodeToFile` | [Utilities](Utilities#bitcode) |
| `parseIRFile`, `SMDiagnostic` | [Utilities](Utilities#parsing-ir) |
| `config` | [Utilities](Utilities#build-configuration) |

## Missing features

These parts of LLVM aren't exposed yet. Contributions are welcome:

- JIT/execution engine (ORC): code can be compiled to object files but not run in-process.
- Vector type construction, `cmpxchg`, `fence`, atomic load/store.
- Debug info for pointers, structs, arrays and enums.
- The `memory(...)` attribute and other range/list attributes.
- Reading names and operands back from instructions (see the inheritance note).

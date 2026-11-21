# Troubleshooting

## Installation

### `Could not find a package configuration file provided by "LLVM"`

CMake can't find LLVM. Install LLVM 23 (see [Installation](Installation)), or point the build at it:

```shell
export npm_config_cmake_LLVM_DIR="$(llvm-config --cmakedir)"
```

On Windows PowerShell, use `$env:npm_config_cmake_LLVM_DIR = "C:\...\lib\cmake\llvm"`.

### Many linker errors on Windows (`LNK2038: mismatch detected for 'RuntimeLibrary'`)

LLVM and llvm-bindings were built with different build types or runtime libraries. Build both as Release, or both as Debug.

### Errors about the LLVM version

Each llvm-bindings major version supports exactly one LLVM major version (10.0.x needs LLVM 23). Check what you have with `llvm-config --version`.

## Runtime errors

### `TypeError: Illegal invocation`

You called a method that the object inherits from a parent class but doesn't define itself, for example `fn.getName()` or `integerType.isFloatTy()`. Only the methods declared on each class work. See the [note on inheritance](Core-Classes) and use these alternatives:

| Instead of | Use |
|---|---|
| `instr.setName('x')` | The `name` argument: `builder.CreateAdd(a, b, 'x')` |
| `fn.getName()` | Keep the name yourself, or use `mod.getFunction(name)` |
| `type.isFloatTy()` etc. on an `IntegerType`/`StructType`/... | `type.getTypeID() === llvm.Type.TypeID.FloatTyID` |
| `intType.getPrimitiveSizeInBits()` | `type.isIntegerTy(32)`, or `dataLayout.getTypeAllocSize(type)` |

### `TypeError: X needs to be called with (...)`

The arguments don't match any overload. The message lists the expected signature. Common causes:

- Passing `undefined` for an optional argument that comes before others. `CreateAlloca(type, undefined, 'x')` throws, but `CreateAlloca(type, null, 'x')` works.
- Passing a `FunctionCallee` where a `Function` is required, or the other way around.

### `restoreIP` throws a TypeError

In 10.0.1 and earlier, `builder.restoreIP(ip)` restores the insertion point and *then* throws `IRBuilder.restoreIP needs to be called with (ip: IRBuilder.InsertPoint)`. Later versions fix this. On an older version, save and restore the block yourself:

```js
const saved = builder.GetInsertBlock();
// ... emit elsewhere ...
builder.SetInsertPoint(saved);
```

### `The attribute kind parameter is invalid`

The value you passed doesn't match the attribute kind. Flag attributes (`NoInline`, `InReg`, ...) take no value, integer attributes (`Alignment`, `Dereferenceable`, ...) take a number, and type attributes (`ByVal`, `ByRef`, ...) take a `Type`. In 10.0.1 and earlier, integer and type attributes couldn't be created at all. See [Attributes](Utilities#attributes).

### Process crashes (segmentation fault) with no JavaScript error

Native crashes kill the process without a stack trace. Usual causes:

- **Using the result of `parseIRFile` without checking it.** In 10.0.1 and earlier, a missing or invalid file gives an empty `Module` that crashes when used; later versions return `null`. See [Parsing IR](Utilities#parsing-ir).
- **Optimizing or emitting invalid IR.** Always check `verifyModule(mod)` (which returns `true` on failure) first.
- **Using an object after it was deleted or consumed**, for example after `eraseFromParent()` or after linking a module into another.
- **Mixing objects from different `LLVMContext`s.** The bindings don't check this, so the error shows up later as a crash or as strange IR. Use one context per module and everything in it.

## Verifier messages

| Message | Cause |
|---|---|
| `Basic Block in function 'f' does not have terminator!` | A block doesn't end in `ret`/`br`/... Check `bb.getTerminator() === null` before leaving a block. |
| `Terminator found in the middle of a basic block!` | You emitted instructions after a `ret`/`br`. Start a new block for the code after it. |
| `Instruction does not dominate all uses!` | A value is used on a path where it might not have been computed. Use an `alloca` or a `phi`. |
| `PHI nodes not grouped at top of basic block!` | Create `phi` instructions before anything else in their block. |
| `Instruction has a name, but provides a void value!` | You passed a `name` to a call that returns `void`. |
| `Call parameter type does not match function signature!` | An argument has the wrong type. Add a cast. |
| `Attribute 'readnone' does not apply to functions!` | Memory attributes are only valid on parameters since LLVM 16. See [Attributes](Utilities#attributes). |
| `inlinable function call in a function with debug info must have a !dbg location` | Call `builder.SetCurrentDebugLocation(...)` before emitting calls. See [Debug Info](Debug-Info#source-locations). |

## Code generation

### `No available targets are compatible with triple "..."`

The backend isn't initialized or isn't included in your LLVM build. Call `llvm.InitializeNativeTarget()` (or the `InitializeAll*` functions) first. For cross-compiling, check that your LLVM includes the backend: `llc --version` lists them.

### `'native' is not a recognized processor for this target`

`createTargetMachine` doesn't resolve `'native'`. Pass a concrete CPU name such as `'x86-64-v3'`, or use `'generic'`.

### Wrong code, or crashes in `emitToFile`

Set both the triple and the data layout on the module before optimizing and emitting:

```js
mod.setTargetTriple(triple);
mod.setDataLayout(machine.createDataLayout());
```

## TypeScript

### `error TS2441: Duplicate identifier 'module'`

Don't name a top-level variable `module` in CommonJS output. Use `mod` or a similar name.

### `error TS1259: Module can only be default-imported using the 'esModuleInterop' flag`

Enable `"esModuleInterop": true` in `tsconfig.json`, or use `import llvm = require('@designliquido/llvm-bindings')`.

## Still stuck?

Open an issue at [DesignLiquido/llvm-bindings](https://github.com/DesignLiquido/llvm-bindings/issues). Include the llvm-bindings and LLVM versions, your OS, and a minimal script that reproduces the problem.

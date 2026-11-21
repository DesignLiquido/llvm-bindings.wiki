# Values & Constants

Values and Constants are the fundamental data elements in LLVM IR.

## Value Hierarchy

`
Value (abstract)
├── Argument
├── Instruction
│   ├── BinaryOperator
│   ├── LoadInst
│   ├── StoreInst
│   ├── CallInst
│   └── ...
├── Constant
│   ├── ConstantInt
│   ├── ConstantFP
│   ├── ConstantArray
│   ├── ConstantStruct
│   ├── ConstantPointerNull
│   ├── UndefValue
│   ├── GlobalValue
│   │   ├── GlobalVariable
│   │   └── Function
│   └── ...
└── BasicBlock
`

## Value

Base class for all values in LLVM.

**Methods:**

| Method | Description |
|--------|-------------|
| getType() | Get the value's type |
| hasName() | Check if value has a name |
| getName() | Get the value's name |
| setName(name) | Set the value's name |
| deleteValue() | Delete this value |
| eplaceAllUsesWith(newVal) | Replace all uses with another value |
| use_empty() | Check if value has no uses |
| user_empty() | Check if no other values use this |

**Example:**

`javascript
const value = builder.CreateAdd(a, b);
value.setName('sum');
console.log(value.getName());  // 'sum'
console.log(value.getType());  // i32 (if a and b are i32)
`

## Constant

Base class for compile-time constant values.

**Methods:**

`javascript
// Create null constant (zero-initialized)
const nullVal = llvm.Constant.getNullValue(type);

// Create all-ones constant
const onesVal = llvm.Constant.getAllOnesValue(type);

// Check constant values
if (constant.isNullValue()) { }
if (constant.isOneValue()) { }
if (constant.isAllOnesValue()) { }
`

## ConstantInt

Integer constant values.

**Creation:**

`javascript
// From APInt
const apInt = new llvm.APInt(32, 42);
const constInt = llvm.ConstantInt.get(i32Type, apInt);

// From number
const constInt = llvm.ConstantInt.get(i32Type, 42);
const constInt = llvm.ConstantInt.get(i32Type, -10, true);  // signed

// From context
const constInt = llvm.ConstantInt.get(context, apInt);

// Boolean constants
const trueConst = llvm.ConstantInt.getTrue(context);
const falseConst = llvm.ConstantInt.getFalse(context);

// Via IRBuilder
const constInt = builder.getInt32(42);
const constInt = builder.getInt64(1000);
`

**Large Integer Support (BigInt):**

`javascript
// Create 64-bit int from bigint
const apInt = new llvm.APInt(64, 9007199254740993n);
const constInt = llvm.ConstantInt.get(context, apInt);
`

## ConstantFP

Floating point constant values.

**Creation:**

`javascript
// From number
const constFP = llvm.ConstantFP.get(doubleType, 3.14);

// From string
const constFP = llvm.ConstantFP.get(floatType, '1.5');

// From APFloat
const apFloat = new llvm.APFloat(2.71);
const constFP = llvm.ConstantFP.get(doubleType, apFloat);
const constFP = llvm.ConstantFP.get(context, apFloat);

// NaN and Infinity
const nanVal = llvm.ConstantFP.getNaN(doubleType);
`

## ConstantArray

Array constant values.

`javascript
// Create constant array
const elements = [
    builder.getInt32(1),
    builder.getInt32(2),
    builder.getInt32(3)
];
const arrayType = llvm.ArrayType.get(llvm.Type.getInt32Ty(context), 3);
const arrayConst = llvm.ConstantArray.get(arrayType, elements);
`

## ConstantDataArray

Efficient constant arrays (used internally for performance).

`javascript
// Create from byte array
const bytes = [65, 66, 67];  // 'ABC'
const dataArray = llvm.ConstantDataArray.get(context, bytes);

// Create string constant
const stringConst = llvm.ConstantDataArray.getString(context, 'Hello');
const stringWithNull = llvm.ConstantDataArray.getString(context, 'Hello', true);
`

## ConstantStruct

Struct constant values.

`javascript
// Create struct constant
const elements = [
    builder.getInt32(42),
    llvm.ConstantFP.get(doubleType, 3.14)
];
const structConst = llvm.ConstantStruct.get(structType, elements);
`

## ConstantPointerNull

Null pointer constant.

`javascript
const ptrType = llvm.PointerType.getUnqual(context);
const nullPtr = llvm.ConstantPointerNull.get(ptrType);
`

## ConstantExpr

Compile-time constant expressions.

`javascript
// Bitcast at compile time
const bitCastExpr = llvm.ConstantExpr.getBitCast(constant, destType);
`

## UndefValue

Undefined value (can be optimized away).

`javascript
const undef = llvm.UndefValue.get(type);
`

## GlobalVariable

Module-level variable.

**Creation:**

`javascript
// Create new global
const globalVar = new llvm.GlobalVariable(
    type,                                      // type
    true,                                      // isConstant
    llvm.GlobalValue.LinkageTypes.PrivateLinkage,
    initializer,                               // Can be null
    'global_name'
);

// Or with module
const globalVar = new llvm.GlobalVariable(
    module,
    type,
    true,
    llvm.GlobalValue.LinkageTypes.ExternalLinkage,
    initializer,
    'global_name'
);

// Get or insert global
const existing = module.getGlobalVariable('global_name');
`

**Methods:**

`javascript
globalVar.setInitializer(value);
globalVar.removeFromParent();
globalVar.eraseFromParent();
globalVar.addDebugInfo(diGlobalVarExpr);
`

**Example:**

`javascript
// Create global constant
const arrayType = llvm.ArrayType.get(llvm.Type.getInt32Ty(context), 3);
const initVal = llvm.ConstantDataArray.get(context, [1, 2, 3]);

const globalConst = new llvm.GlobalVariable(
    arrayType,
    true,  // isConstant
    llvm.GlobalValue.LinkageTypes.InternalLinkage,
    initVal,
    'my_data'
);
`

## Argument

Function parameter.

**Creation (automatic):**

`javascript
// Arguments are created when function is created
const arg0 = function.getArg(0);
const arg1 = function.getArg(1);
`

**Methods:**

`javascript
arg.setName('x');
const parentFunc = arg.getParent();
const argNumber = arg.getArgNo();
`

## APInt

Arbitrary Precision Integer.

**Creation:**

`javascript
// From unsigned value
const apInt = new llvm.APInt(32, 42);

// From signed value
const apInt = new llvm.APInt(64, -10, true);

// From bigint (for values > Number.MAX_SAFE_INTEGER)
const apInt = new llvm.APInt(128, 123456789123456789n);
`

## APFloat

Arbitrary Precision Float.

**Creation:**

`javascript
const apFloat = new llvm.APFloat(3.14);
const apFloat = new llvm.APFloat(2.71828);
`

## Type Convenience Methods

**Using IRBuilder:**

`javascript
const builder = new llvm.IRBuilder(context);

// Get constants
const c0 = builder.getInt1(false);
const c1 = builder.getInt1(true);
const c8 = builder.getInt8(42);
const c16 = builder.getInt16(1000);
const c32 = builder.getInt32(42);
const c64 = builder.getInt64(9007199254740992);

// Get specific widths
const cN = builder.getIntN(256, 100);
`

## Working with Global Strings

`javascript
// Create global string constant
const stringVal = builder.CreateGlobalString('Hello World', 'str');

// Create global string pointer
const stringPtr = builder.CreateGlobalStringPtr('Hello', 'msg');
`

## Visibility and Linkage

**Global Value Visibility:**

`javascript
llvm.GlobalValue.VisibilityTypes.DefaultVisibility    // Default
llvm.GlobalValue.VisibilityTypes.HiddenVisibility     // Hidden
llvm.GlobalValue.VisibilityTypes.ProtectedVisibility  // Protected
`

**Global Value Linkage:**

`javascript
llvm.GlobalValue.LinkageTypes.ExternalLinkage
llvm.GlobalValue.LinkageTypes.AvailableExternallyLinkage
llvm.GlobalValue.LinkageTypes.LinkOnceAnyLinkage
llvm.GlobalValue.LinkageTypes.LinkOnceODRLinkage
llvm.GlobalValue.LinkageTypes.WeakAnyLinkage
llvm.GlobalValue.LinkageTypes.WeakODRLinkage
llvm.GlobalValue.LinkageTypes.AppendingLinkage
llvm.GlobalValue.LinkageTypes.InternalLinkage
llvm.GlobalValue.LinkageTypes.PrivateLinkage
llvm.GlobalValue.LinkageTypes.ExternalWeakLinkage
llvm.GlobalValue.LinkageTypes.CommonLinkage
`

## Example: Building a Complex Constant

`javascript
// Create: { 42, [3 x double] }
const arrayType = llvm.ArrayType.get(llvm.Type.getDoubleTy(context), 3);
const arrayVal = llvm.ConstantArray.get(arrayType, [
    llvm.ConstantFP.get(llvm.Type.getDoubleTy(context), 1.1),
    llvm.ConstantFP.get(llvm.Type.getDoubleTy(context), 2.2),
    llvm.ConstantFP.get(llvm.Type.getDoubleTy(context), 3.3)
]);

const structType = llvm.StructType.create(
    context,
    [llvm.Type.getInt32Ty(context), arrayType],
    'ComplexValue'
);

const structVal = llvm.ConstantStruct.get(structType, [
    builder.getInt32(42),
    arrayVal
]);
`

## Next Steps

- Learn about [Instructions](Instructions) for computed values
- Review [Core Classes](Core-Classes) for context usage
- Check [Debug Info](Debug-Info) for metadata on values

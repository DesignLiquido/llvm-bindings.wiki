# Installation

llvm-bindings is a native addon. Installing it compiles C++ code against an LLVM installation on your machine, so **LLVM and CMake must be installed first**. The npm package does not ship LLVM.

## Requirements

| Requirement | Version |
|---|---|
| LLVM | 23.1.x for llvm-bindings 10.0.x (see [compatibility](Home#version-compatibility)) |
| CMake | 3.17 or newer |
| C++ toolchain | C++17 compiler: Clang or GCC (macOS/Linux), Visual Studio with the C++ workload (Windows) |
| Node.js | A current LTS release |

## macOS

```shell
brew install cmake llvm@23
npm install @designliquido/llvm-bindings
```

Homebrew no longer ships prebuilt LLVM for Intel Macs, so on x86_64 `brew install llvm@23` builds LLVM from source and can take several hours.

## Ubuntu / Debian

```shell
wget https://apt.llvm.org/llvm.sh
chmod +x llvm.sh
sudo ./llvm.sh 23
sudo apt-get install cmake zlib1g-dev

npm install @designliquido/llvm-bindings
```

## Windows

1. Get LLVM 23: build it from source, or download a prebuilt LLVM 23 package that includes the CMake files (`lib/cmake/llvm`).
2. Find the CMake directory: run `llvm-config --cmakedir` from your LLVM `bin` folder.
3. Point the build at it and install:

```powershell
$env:npm_config_cmake_LLVM_DIR = "C:\path\to\LLVM-23.x.x-win64\lib\cmake\llvm"
npm install @designliquido/llvm-bindings
```

The build type (Debug/Release) of llvm-bindings must match your LLVM build, or compilation fails with many linker errors.

## Using a custom LLVM installation

To build against an LLVM that is not the system default, set `npm_config_cmake_LLVM_DIR` before installing:

```shell
# macOS / Linux
export npm_config_cmake_LLVM_DIR="$(/path/to/llvm/bin/llvm-config --cmakedir)"
npm install @designliquido/llvm-bindings
```

## Importing the package

The package uses `export =`, so pick the import that matches your setup:

```ts
// TypeScript with "esModuleInterop": true, or ESM JavaScript
import llvm from '@designliquido/llvm-bindings';

// TypeScript without esModuleInterop
import llvm = require('@designliquido/llvm-bindings');
```

```js
// CommonJS JavaScript
const llvm = require('@designliquido/llvm-bindings');
```

Don't name a top-level variable `module`. In CommonJS, `module` is already defined by Node.js, and TypeScript rejects it with error TS2441. The examples in this wiki use `mod` for that reason.

## Check that it works

```js
const llvm = require('@designliquido/llvm-bindings');
console.log(llvm.config.LLVM_VERSION_STRING);        // e.g. "23.1.6"
console.log(llvm.config.LLVM_DEFAULT_TARGET_TRIPLE); // e.g. "x86_64-pc-windows-msvc"
```

If installation fails, see [Troubleshooting](Troubleshooting).

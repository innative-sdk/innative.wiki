> `Usage: innative-cmd [-r] [-c] [-i] [-u] [-v] [-f FLAG...] [-l FILE] [-L FILE] [-o FILE] [-a FILE] [-d PATH] [-s [FILE]] [-w [MODULE:]FUNCTION] FILE...`

The innative command line gives you access to an installed runtime's functionality, allowing you to compile, decompile, or run webassembly modules in a variety of ways. The command line accepts a list of webassembly files of the form `.wasm`, `.wat` or `.wast` and links them all together based on the provided command line options. It also has additional functionality accessed through certain flags or command line switches. On Linux, it will always use the latest version of the runtime installed on the system. On Windows, the registered runtime should always be the latest version.

Example usage: `innative-cmd test.wat -f o3 -r`

### Current Issues
* [32-bit windows linker fails](https://github.com/innative-sdk/innative/issues/8)

# File Type Behaviors
The command-line assumes both `.wat` and `.wasm` files define a single webassembly module, but can only generate useful debugging information from a `.wat` file (the runtime is not yet capable of automatically serializing binary files for debugging purposes).

`.wast` files are given special treatment, because they define entire execution environments. Each `.wast` file, when encountered, will be compiled and have all of it's internal statements executed. If any of these statements fail or cause an error, compilation will fail. Every single module from the `.wast` file will be included in the resulting library file.

If the compiler finds a start function in two different modules, verification will fail, even if you are building a library. If you are attempting to compile an EXE file and the compiler doesn't find a start function in any module, compilation will fail.

# Command Line Options
Each option is case-sensitive, and is separated from it's parameter by a space, e.g. `-f debug`.

## `-r` Run Immediately
If this is specified, the command line will immediately execute the resulting webassembly binary after it has been compiled by loading it into the current process and calling the start function (it will not start a new process). This cannot be specified at the same time as `-f LIBRARY`, because you can't execute a library. You also cannot specify any command line arguments to pass to the resulting webassembly binary, because webassembly does not understand command line options.

## `-l` Link Library
This links a `.a` or `.lib` static library with the resulting webassembly binary during the link process (after the webassembly names [[have been mangled|inNative Name Mangling]]). inNative always links an [[internal platform implementation|inNative Default Environment]] to your webassembly binary that knows how to allocate memory on your target system, but you can use this option to expose additional C functions to your webassembly code, or provide an API that mods can link to.

## `-L` Link Shared Library (Linux)
This is a linux-specific option for linking shared libraries at compile time. Unlike windows, which always provides a corresponding `.lib` file for every `.dll`, linux directly links `.so` files at link time. This passes the `.so` files to the linker using the `-l` option.

## `-o` Output File
This simply specifies what the output file should be. There is always 1 output file, which is either a library or an executable. inNative will attempt to choose an appropriate file extension for you by default, but using this option will override the default file extension. Remember to wrap the path in quotes if it has a space!

Example: `innative-cmd test.wasm -o "../somewhere else/out.exe"`

## `-f` Specify Flag
This is an important option that lets you specify one or more flags. While the inNative environment separates standard flags from optimization flags, the command line lets you specify them all at once, for convenience, and sorts them for you. Some of these flags are incompatible with other flags, or other modes, so keep this in mind.

Example: `innative-cmd ../extern.wasm -f STRICT DEBUG NOINIT -r`

### Standard Flags
These are behavioral flags that change the binary, the symbol information, or the level of isolation.

#### `STRICT`
Enables every single check and behavioral quirk that the webassembly standard demands, producing a webassembly binary that is entirely standards compliant. Equivalent to: `CHECK_STACK_OVERFLOW` | `CHECK_FLOAT_TRUNC` | `CHECK_MEMORY_ACCESS` | `CHECK_INDIRECT_CALL` | `DISABLE_TAIL_CALL` | `CHECK_INT_DIVISION` | `WHITELIST`

#### `SANDBOX`
Enables only checks that are necessary to safely isolate a webassembly module, which means tail calls are allowed and certain overflow checks are no longer performed. Ensures a safe sandbox, but won't pass the standard webassembly tests. Equivalent to: `CHECK_STACK_OVERFLOW` | `CHECK_MEMORY_ACCESS` | `CHECK_INDIRECT_CALL` | `WHITELIST`

#### `WHITELIST`
Enables the C function whitelist. If the whitelist is not enabled, the webassembly module will be able to call any C function that it is linked to, which includes *all kernel functions* on windows, because it is compiled against `kernel32.dll`. Enabling the whitelist without providing a list of functions will effectively prevent the webassembly module from calling any external C function. Use the `-w` option to add C functions to the whitelist.

#### `CHECK_STACK_OVERFLOW`
Some platforms, like windows, always require a stack probe if there is any possibility of skipping the stack guard page. This option ensures that a stack probe is always done, even on linux, if a large amount of stack space is requested. This is critical for sandboxing, because otherwise the stack overflow can be used to break out of the program memory space.

#### `CHECK_FLOAT_TRUNC`
This forces a trap if any floating point truncation to an integer would overflow or underflow the integer due to precision issues. For example, a 64-bit float can accurate hold 52-bit integers with no precision loss, but if you truncate this 64-bit float into a 32-bit integer, the result could potentially overflow the 32-bit integer. 

#### `CHECK_MEMORY_ACCESS`
This inserts memory bounds checks on all load and store operations, which is critical for sandboxing applications, but comes at a significant performance cost. Some of these checks can be simplified for certain platforms - 32-bit linear memories on a 64-bit machine only require a single instruction plus a jump, whereas a 64-bit linear memory on a 64-bit platform requires five instructions and a jump.

#### `CHECK_INDIRECT_CALL`
This inserts a check that verifies the expected type of the indirect function call matches the actual type of the function that is about to be called. This is required for sandboxing because a function call mismatch can smash the stack, but comes at a small performance cost.

#### `CHECK_INT_DIVISION`
Integer division is not actually guaranteed to throw a trap on most hardware, and is considered undefined behavior by LLVM, which can affect optimizations. The webassembly standard requires that division by zero always throws a trap, so this inserts checks for both division by zero and MAX_INT overflow edge cases.

#### `DISABLE_TAIL_CALL`
The webassembly standard currently does not allow tail calls to prevent stack overflows from turning into endless loops that lock up a web browser. This option is provided purely for compatibility with the standard. 

#### `MULTITHREADED`
Attempts to compile the modules in parallel as much as possible. Experimental and doesn't always produce much of a speedup at the moment.

#### `DEBUG`
Adds debugging information to the webassembly module, which may include producing a `.pdb` file in addition to the normal output, depending on platform. Currently, this will only produce meaningful debug output for `.wat` and `.wast` files, as inNative can't automatically deserialize webassembly yet. To manually deserialize a `.wasm` file, use the `-s` option detailed below.

#### `LIBRARY`
Specifies that the result should be a dynamic library instead of an executable. Any start function will be ignored, and the resulting `DLL` or `.so` file will export **all** symbols that are exported from all the modules being compiled. These symbol names [[will be mangled|inNative Name Mangling]], but can be accessed from C if you know the resulting mangled name.

You cannot specify the `-r` option if this flag is specified. This does not produce a static library because the dynamic library performs initialization and cleanup of global variables when loaded and unloaded. If you know what you're doing, you can perform this initialization yourself by specifying `NOINIT`, detailed below.

#### `LLVM`
Outputs a `.llvm` file in the target output directory for each module being compiled that outputs the optimized, final LLVM IR that is compiled to machine code. This can be used to investigate compiler bugs or unexpected behavior. 

#### `HOMOGENIZE`
When testing, due to C++ not being able to dynamically generate calling conventions, it is useful to "homogenize" all functions to always return `i64` and transform every single parameter into an `i64` parameter. This makes it easier to generate function pointers for the test harness. This may be useful for game scripting APIs in certain contexts, but in most cases is unnecessary and simply adds overhead.

#### `NOINIT`
Normally, inNative will create a dynamic library that automatically calls it's initialization function when it is loaded into memory, using the operating system's global initialization handles, and free it's global resources when it is unloaded. However, a game may want more precise control over when a webassembly module is actually instantiated or freed, and may want the option of freeing and re-instantiating the module without having to unload it from memory. To prevent the initialization and cleanup functions from being automatically called, use this flag, but be sure you call them from your code correctly.

### Optimization Flags
These flags control how much optimization is performed on the LLVM IR before it is compiled to machine code. All the `O0`/`O1`/`O2`/`O3`/`Os` options are mutually exclusive, but can be paired with the `FASTMATH` option, which is separate. Enabling optimization levels above `O0` can make debugging unreliable or completely impossible.

#### `O0` No optimization
No optimization whatsoever is performed. Ensures an accurate debugging experience and can be used to verify that the LLVM IR being produced is precisely what is expected from the input webassembly.

#### `O1` Some optimization
Some minor optimizations are performed, like dead code elimination. Attempts are made to avoid invalidating debugging information.

#### `O2` More optimization
Most optimizations are performed at this level, and no attempt is made to preserve debugging coherency. Avoids some expensive optimizations and loop vectorization.

#### `O3` All the optimization
Performs every imaginable optimization that can be safely done without compromising the sandbox or the math operations. Tries to pull constants out of loops and vectorize them where possible. Re-orders blocks and instructions with no regard to debug information. Aggressively eliminates any code that cannot be traced from an exported function. Does not do unsafe optimizations on floating point operations.

#### `Os` Size optimization
Optimizes for code size, rather than speed, attempting to minimize the resulting executable size as much as possible.

#### `FASTMATH` Enable fastmath flags
Enables unsafe floating point optimizations that violate the webassembly standard's precision guarantees. If you don't care about precision, these can make things go very, very fast, but watch out for unintended consequences. This applies fastmath to **all** floating point operations in the entire module. If you only want some operations to be fast, you should make a separate library and link it into your main executable.

## `-d` SDK Directory
Lets you override where inNative thinks the SDK directory is that contains `.lib` files and testing scripts. Usually only necessary if it gets confused by the working directory.

## `-e` Environment Module Name
Lets you specify what the compiler should consider the special `C` module that indicates "this function is not actually a webassembly module, but is instead from the host itself". These functions will not have their names mangled when being linked. Several compilers seem to prefer using either `env` or `sys`, but this should hopefully become unnecessary once `host objects` are standardized.

A function with a blank module name is _always_ considered a C function, as it is not a valid module name.

## `-s` Serialize Modules
Serializes all `.wasm` modules specified into `.wat` files. If you only specify 1 `.wasm` file, you can use the `-o` option to override the output file. You can use this to generate `.wat` files from `.wasm` files that inNative can attach debugging information to. The serializer will attempt to preserve any Name Section debugging information contained in the `.wasm` file.

## `-w` Add Whitelist Entry
This adds an entry to the environment whitelist, which allows an external C function to be accessed by webassembly. To add a traditional C function, simply add it's name:

`-w your_c_function`

To add a C function that pretends to be from a webassembly module, ensure that it is named correctly according to [[Name Mangling|inNative Name Mangling]]. Then, add both the module name and the function name:

`-w your_module:your_function`

To add multiple whitelist entries, simply specify the `-w` option multiple times.

## `-c` Compile LLVM to Webassembly
This is a helper function that lets you manually compile LLVM IR files to webassembly, in case you don't have access to an up-to-date version of LLVM. When this option is specified, the command line assumes that all input files are actually LLVM IR files and merges them all together into a single webassembly module. You can then compile and run the resulting webassembly module, or serialize it using `-s`.

Some stripped down versions of inNative probably won't contain the LLVM IR -> webassembly compiler, and so this option won't work with those runtimes. It will always work with the developer SDK.

## `-g` Generate Loader
**[WINDOWS ONLY]**

Instead of immediately compiling the inputs to a native binary, the command line will look for `innative-loader.exe`, create a new copy (which can be specified using the output file option), and add all webassembly modules, library embeddings, whitelist entries, and flags to it. When run, the resulting EXE will dynamically look for an installed runtime, and use it to compile and run the webassembly modules on-demand. While not included in the SDK, it is possible to compile a loader that has a version of the runtime embedded inside it instead.

This currently only works on windows and is mostly an experiment with creating a generic executable that compiles webassembly on-demand.

## `-i` Install Runtime
Installs the current runtime to the system, registering the version number and updating shortcuts.

## `-u` Uninstall Runtime
Uninstalls the current runtime from the system, removing itself, updating shortcuts, and if there are no other runtime versions on the system, completely removes all file type registrations and other libraries from the system. If it is not the only version, it simply updates the shortcuts to point to the latest version of inNative and removes itself.

## `-v` Enable Verbose Logs
Enables detailed log information for debugging purposes.

## `-a` Alternate Linker
Lets you specify an alternative linker to use in place of `lld`. Only used in case `lld` has a bug and you need your system's linker to perform the final link of object files.
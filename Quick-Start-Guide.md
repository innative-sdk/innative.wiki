The instructions for installing and setting up the SDK are platform-specific, but once you have everything configured, the rest of it is platform-independent. These instructions assume that you are adding inNative to an **existing project** as a plugin loader, and that you have some minimal knowledge about how to manage C++ projects. If you just want to compile webassembly via the command line, simply install the SDK (or redistributable) and read the instructions for the [[inNative Command Line]] tool.

## Windows
Download (or install) the windows SDK into an empty directory and open the `bin` folder. Run `.\innative-cmd.exe ..\scripts\test-no-op.wat -f o3` from inside the `bin` folder on the command line (or in powershell) and verify that you get the following output:
```
Successfully built ..\scripts\test-no-op.exe
```
Before linking the library, you should copy the contents of `/include/innative/` into a suitable `include` directory in your C++ project. Don't go any further until you can successfully add `#include "innative/export.h"` to a file in your project and compile it.

For windows, you can choose to statically link the library directly, statically link the DLL, or dynamically link the DLL. 

## Linux
Download (or install) the POSIX SDK into an empty directory and open the `bin` folder. Run `./innative-cmd ../scripts/test-no-op.wat -f o3` from inside the `bin` folder on the command line and verify that you get the following output:
```
Successfully built ../scripts/test-no-op
```

## Setting up the environment
```cpp
// Create the environment, setting the dynamic library flag
IRExports exports;
innative_runtime(&exports);
Environment* env = (*exports.CreateEnvironment)(1, 0, argv[0]);
env->flags |= ENV_DLL; // Add ENV_NO_INIT if you want to manually initialize and cleanup the DLL.

// Add the script you want to compile
int err;
(*exports.AddModule)(env, "your_script.wasm", 0, "your_script", &err);

// Add the default static library and any additional libraries you want to expose to the script
int err = (*exports.AddEmbedding)(env, 0, (void*)INNATIVE_DEFAULT_ENVIRONMENT, 0);

// Compile and dynamically load the result
err = (*exports.Compile)(env, "your_script.out");
void* assembly = (*exports.LoadAssembly)(flags, "your_script.out");

// Destroy environment
(*exports.DestroyEnvironment)(env);

// Load functions and execute
void (*update_entity)(int) = (void (*)(int))(*exports.LoadFunction)(assembly, "your_module", "update_entity");

(*update_entity)(0); 
```
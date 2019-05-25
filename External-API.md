The inNative External API is what applications call to assemble an environment and compile WebAssembly modules. The functions covered here are acquired using a call to `innative_runtime`, which resolves all the function pointers in an `IRExports` struct, either statically or dynamically. This ensures that switching between embedded and dynamic runtimes does not require any code changes. The second part of this page covers the data structures used in the API functions.

## External Functions

```
Environment* CreateEnvironment(unsigned int modules, unsigned int maxthreads, const char* arg0);
```
* **modules**: The number of modules that are expected to be added to the environment - can just be an estimate.
* **maxthreads**: The maximum number of threads to use for multithreading. 0 defaults to logical cores.
* **Returns** a pointer to a new `Environment` structure, which must be destroyed using `DestroyEnvironment()`.

Creates an environment initialized to default values, which must be destroyed using `DestroyEnvironment()`.

***
```
void AddModule(Environment* env, const void* data, uint64_t size, const char* name, int* err);
```
* **env**: The environment to modify.
* **data**: Either a pointer to the module in memory, or a UTF8 encoded null-terminated string pointing to a file that contains the module.
* **size**: The length of the memory that the data pointer points to, or zero if the data pointer is actually a UTF8 encoded null terminated string.
* **name**: A name to use for the module. If the module data does not contain a name, this will be used.
* **err**: A pointer to an integer that recieves an error code should the function fail. Not valid until FinalizeEnvironment() is called.
* **Returns Nothing**

Adds a module to an environment. This could happen asyncronously if multithreading is enabled, in which case `err` won't be valid until `FinalizeEnvironment()` is called to resolve all pending module loads.

***
```
void AddWhitelist (Environment* env, const char* module_name, const char* export_name);
```
* **env**: The environment to modify.
* **module_name**: The name of a module, in case the C function is actually a name-mangled webassembly function. This parameter should be null for standard C functions.
* **export_name**: The name of the function to add to the whitelist. Must be a valid UTF8 webassembly function name.

* **Returns nothing**

Adds a whitelist entry to the environment. This will only be used if the whitelist is enabled via the flags.

***
```
enum IN_ERROR(*AddEmbedding)(Environment* env, int tag, const void* data, uint64_t size);
```
* **env**: The environment to modify.
* **tag**: An IN_EMBEDDING_TAGS enumeration option that provides an optional hint for the type of file. To automatically choose, set to 0 (equivalent to IN_TAG_ANY).
* **data**: Either a pointer to memory, or a UTF8 encoded null-terminated string pointing to a file.
* **size**: The length of the memory that the data pointer points to. If size is 0, the data pointer is actually a null terminated UTF8 encoded file path.
* **Returns** a standard IN_ERROR code, or ERR_SUCCESS if it succeeds.

Adds an embedding to the environment. This is usually a static or shared C library that exposes C functions that the webassembly modules can call.

***
```
enum IN_ERROR(*FinalizeEnvironment)(Environment* env);
```
* **env**: The environment to finalize
* **Returns** a standard IN_ERROR code, or ERR_SUCCESS if it succeeds.
Finalizes the environment, blocking until all modules have finished loading (in case of any asyncronous loads) and ensures all configuration data is loaded.

***
```
enum IN_ERROR(*Compile)(Environment* env, const char* file);
```
* **env**: The environment to compile.
* **file**: The path of the output file that is produced.
* **Returns** a standard IN_ERROR code, or ERR_SUCCESS if it succeeds.

Compiles all the modules in the environment using the current configuration and any cached results into a binary file.

***
```
void* (*LoadAssembly)(const char* file);
```
* **file**: the path of the file to load.
* **Returns** a pointer to the loaded assembly that must be freed using `FreeAssembly()`, or `NULL` if the load fails.

Loads a webassembly binary (usually a dynamic library) produced by Compile into memory, allowing you to load functions and other exported symbols.

***
```
void(*FreeAssembly)(void* assembly);
```
* **assembly**: A pointer to a webassembly binary loaded by `LoadAssembly()`.
* **Returns nothing**.

Frees a webassembly binary, unloading it from memory and performing any cleanup required.

***
```
IN_Entrypoint(*LoadFunction)(void* assembly, const char* module_name, const char* function); // if function is null, loads the entrypoint function
```
* **assembly**: A pointer to a webassembly binary loaded by `LoadAssembly()`.
* **module_name**: The name of the module the function is exported from.
* **function**: The name of the function.
* **Returns** an IN_Entrypoint function pointer that must be cast to the correct function signature, or `NULL` if the lookup fails.

Gets a function from a webassembly binary that has been loaded into memory. This function cannot determine the type signature, you must cast it manually to the correct function type. This lookup is **case-sensitive**, but should work for any valid UTF8 identifier exported by a WebAssembly module because the function name is properly [[mangled|Name Mangling]] before the lookup occurs/

***
```
IN_Entrypoint(*LoadTable)(void* assembly, const char* module_name, const char* table, varuint32 index);
```
* **assembly**: A pointer to a webassembly binary loaded by LoadAssembly.
* **module_name**: The name of the module the table is exported from.
* **function**: The name of the table the function pointer belongs to.
* **index**: The index of the function pointer. This function doesn't know how big the table is, and will go out of bounds if the index is invalid.
* **Returns** an IN_Entrypoint function pointer that must be cast to the correct function signature, or `NULL` if the lookup fails. Can also return `NULL` if the lookup succeeds but the table entry itself is `NULL`.

Gets a function pointer from a table, given the specified index. This function has no bounds checking and is only safe if you know how many entries the table has.

***
```
IRGlobal*(*LoadGlobal)(void* assembly, const char* module_name, const char* export_name);
```
* **assembly**: A pointer to a webassembly binary loaded by LoadAssembly.
* **module_name**: The name of the module the global is exported from.
* **export_name**: The name of the global that has been exported.
* **Returns** an `IRGlobal` union that contains the global, or `NULL` if the lookup fails.

Gets a pointer to a global from a webassembly binary loaded by LoadAssembly, which can potentially be modified if it is mutable (but this function cannot determine whether it was intended to be mutable).

***
```
void(*ClearEnvironmentCache)(Environment* env, Module* m);
```
* **env**: The environment to clear.
* **m**: An optional module whose compilation cache will be cleared. If this is a null pointer, instead clears the entire cache of the environment.
* **Returns nothing**.

Clears the environment's cached compilation of a given module, or clears the entire cache if the module is a null pointer.

***
```
void(*DestroyEnvironment)(Environment* env);
```
* **env**: The environment to destroy.
* **Returns nothing**.

Destroys an environment and safely deconstructs all it's caches and memory allocations.

## Static Functions
These functions are not part of the official External API, but can be accessed when statically linking or embedding the runtime. They are mostly used by inNative tools for specialized operations that most normal programs don't need to worry about.

## Data Structures
This is a list of the external data structures used by the API, with instructions on how they work.
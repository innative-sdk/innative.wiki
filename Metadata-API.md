In addition to the standard [[External API]], `INExports` also exposes several functions that can query all the metadata for each webassembly module compiled into a binary. This is useful for finding memory locations, globals, or functions that might have been exported, or to bypass the exports entirely.

## Metadata Functions
```cpp
IN_Entrypoint LoadFunction(void* assembly, const char* module_name, const char* function); // if function is null, loads the entrypoint function
```
* **assembly**: A pointer to a webassembly binary loaded by `LoadAssembly()`.
* **module_name**: The name of the module the function is exported from.
* **function**: The name of the function. If null, loads the entrypoint function.
* **Returns** an IN_Entrypoint function pointer that must be cast to the correct function signature, or `NULL` if the lookup fails.

Gets a function from a WebAssembly binary that has been loaded into memory. This function cannot determine the type signature, you must cast it manually to the correct function type. This lookup is **case-sensitive**, but should work for any valid UTF8 identifier exported by a WebAssembly module because the function name is properly [[mangled|Name Mangling]] before the lookup occurs/

***
```cpp
IN_Entrypoint LoadTable(void* assembly, const char* module_name, const char* table, varuint32 index);
```
* **assembly**: A pointer to a WebAssembly binary loaded by LoadAssembly.
* **module_name**: The name of the module the table is exported from.
* **function**: The name of the table the function pointer belongs to.
* **index**: The index of the function pointer. Returns `NULL` if this is out of bounds.
* **Returns** an IN_Entrypoint function pointer that must be cast to the correct function signature, or `NULL` if the lookup fails. Can also return `NULL` if the lookup succeeds but the table entry itself is `NULL`.

Gets a function pointer from a table, given the specified index.

***
```cpp
IRGlobal* LoadGlobal(void* assembly, const char* module_name, const char* export_name);
```
* **assembly**: A pointer to a webassembly binary loaded by LoadAssembly.
* **module_name**: The name of the module the global is exported from.
* **export_name**: The name of the global that has been exported.
* **Returns** an `IRGlobal` union that contains the global, or `NULL` if the lookup fails.

Gets a pointer to a global from a webassembly binary loaded by LoadAssembly, which can potentially be modified if it is mutable (but this function cannot determine whether it was intended to be mutable).

***
```cpp
INModuleMetadata* GetModuleMetadata(void* assembly, uint32_t module_index);
```
* **assembly**: A pointer to a WebAssembly binary loaded by LoadAssembly.
* **module_index**: A zero-based index. If this is out-of-bounds, the function returns null.
* **Returns** a pointer to the module's Metadata structure, or `NULL` if it doesn't exist.

Gets the metadata associated with the module at the given zero-based index.

***
```cpp
IN_Entrypoint LoadTableIndex(void* assembly, uint32_t module_index, uint32_t table_index, varuint32 function_index);
```
* **assembly**: A pointer to a webassembly binary loaded by LoadAssembly.
* **module_index**: The index of the module the table is exported from.
* **table_index**: The index of the table the function pointer belongs to.
* **function_index**: The index of the function pointer.
* **Returns** a generic function pointer that must be cast to the correct function pointer type, or `NULL` if any of the indexes are out of bounds.

Gets a function pointer from a table, given the specified index.

***
```cpp
INGlobal* LoadGlobalIndex(void* assembly, uint32_t module_index, uint32_t global_index);
```
* **assembly**: A pointer to a WebAssembly binary loaded by LoadAssembly.
* **module_index**: The index of the module the table is exported from.
* **global_index**: The index of the global to retrieve.
* **Returns** a pointer to a global variable union, or `NULL` if it doesn't exist.

Gets a global value at the specified index, or returns `NULL` if the index is out of bounds.

***
```cpp
INGlobal* LoadMemoryIndex(void* assembly, uint32_t module_index, uint32_t memory_index);
```
* **assembly** A pointer to a WebAssembly binary loaded by LoadAssembly.
* **module_index** The index of the module the table is exported from.
* **global_index** The index of the linear memory to retrieve.
* **Returns** a pointer to a global variable union which contains the memory pointer. This memory pointer can change, so it should be accessed from the global variable, not stored.

Gets a linear memory global at the specified index, or returns `NULL` if the index is out of bounds.
The inNative redistributable includes only a minimal version of the runtime, the bare minimum required to run webassembly modules. Two versions of the redistributable are available: the dynamic version and the static version. The static version is suitable for embedding in your program, while the dynamic version is installed by end-users. You are free to package the redistributable installers with your program, but it's recommended you simply embed the runtime unless there is limited space.

## Windows
Download the dynamic installer of the redistributable and install it with the options you prefer. By default, it will add it's runtime to the registry and associate itself with `.wat`, `.wast`, and `.wasm` files. You can install it wherever you want, so long as you don't move it, as the stub will dynamically locate the redistributable from the registry.

To uninstall, simply uninstall it from "add/remove programs", or run `innative-cmd.exe -u` from the SDK `bin` directory.

There is also a portable, static redistributable package, which includes only static libraries for developers to embed in their programs. Debug symbols are included with the debug binary.

## Linux
inNative currently has no `.dpk` file available, so the "dynamic" redistributable is really just a portable runtime that's a shared library. To install it, run `./innative-cmd -i` from the redistributable directory. This will copy the runtime and it's libraries into `/usr/bin/` and `/usr/lib/` using symlink versioning. You will then be able to call `innative-cmd` from the command line, which will automatically use the latest version of the runtime installed on your machine. Because this is a copy operation, you no longer need the original files and are free to move or delete them.

To uninstall, simply run `./innative-cmd -u` from the redistributable directory, or from the command line. Running it from the command line will uninstall the latest version - if there was only one version of the runtime, it will remove all symlinks from the system entirely.

There is also a static redistributable that contains static libraries for developers to embed in their programs, including a debug binary with debugging symbols.
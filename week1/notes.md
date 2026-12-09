# Build notes

- Toolchain: Bootlin-style AArch64 Linux cross toolchain with the `aarch64-linux-` prefix.
- Build: `export CROSS_COMPILE=aarch64-linux- && make clean && make`.
- Runtime loader: the executable has an `$ORIGIN` RUNPATH, so the loader searches the directory containing `hello` for `libmessage.so`.
- `message.o` is compiled with `-fPIC` so the shared object can be loaded at different addresses without text relocations.
- The executable is an AArch64 Linux binary, so it cannot run natively on an x86_64 host; it needs an AArch64 machine and compatible userspace.
- Build log and ELF inspection results are to be captured after a successful cross-build.

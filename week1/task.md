# Homework — Cross-Compiled C Application and Shared Library

> **Lesson:** Introduction to Embedded Linux · **Target:** 64-bit ARM Linux (Raspberry Pi 4)
> **Hardware:** optional — you can complete all required deliverables without a board

---

## The goal

> ## Create a small C project with a `Makefile`, cross-compile an executable and its shared library for ARM64, and prove how they are linked.

The executable should be deliberately simple: its `main()` calls one function from the shared library, and that function prints a message to standard output.

Running the program on suitable ARM64 hardware is a bonus, **not a requirement**. Do not use QEMU or spend time setting up a board just for this assignment.

This document tells you what has to be true at the end rather than providing a copy-paste build script. Use the lecture's toolchain and ELF-inspection examples, GCC's documentation, and `make` documentation to work out the details. A reference solution will be published after the deadline.

---

## Before you start

- An x86_64 Linux development host with `make`, `file`, and the cross-compilation toolchain from the lecture.
- The AArch64 compiler and binutils must be available. The course toolchain normally uses the prefix `aarch64-linux-gnu-`; a Bootlin toolchain uses `aarch64-linux-` instead.
- **Only for the optional run:** a Raspberry Pi 4 or another AArch64 machine running a 64-bit Linux userspace with a compatible C library, plus a way to copy files to it.

---

## The task, as checkpoints

### 1. Create the project

Use four files:

```text
hello-shared/
├── Makefile
├── main.c
├── message.c
└── message.h
```

The source files must have these responsibilities:

- `message.h` declares a function such as `void print_message(void);`.
- `message.c` implements that function. It prints exactly this line, including the newline, to **stdout**:

  ```text
  Hello from a shared library!
  ```

- `main.c` includes the header, calls the function once, and returns success. It should not print the message itself.
- The executable must use the function through the shared library. Do not bypass the exercise by compiling `message.c` directly into the executable.

### 2. Describe the build in a Makefile

Running the default `make` target must produce both of these files in the project directory:

```text
hello
libmessage.so
```

Your rules must model the dependencies correctly:

- Compile the library source into an object suitable for a shared library.
- Link that object as a shared library.
- Compile the application and link it against `libmessage.so` using the library's name, not by adding the library source to the executable.
- Recompile an object when its source or relevant header changes.
- `make clean` must remove the executable, library, and object files.

Allow the toolchain prefix to be selected through `CROSS_COMPILE`; do not hardcode your host's `gcc` into every rule.

❓ Which compiler option produces position-independent code, and why is it used for shared-library objects?

### 3. Cross-compile and verify the architecture

Build both artifacts for **AArch64 Linux**, not for your x86_64 host.

Use `file` on both outputs and keep the output. It must identify `hello` as an ARM64 executable and `libmessage.so` as an ARM64 shared object.

❓ Why does successfully compiling on your Linux PC not imply that the resulting program can run on that PC?

### 4. Inspect the dynamic linkage

Use your cross-toolchain's ELF tools to answer these questions:

- Which `NEEDED` entry in `hello` records its dependency on your library?
- Where is `print_message` undefined, and where is it defined?
- Which library supplies the C output routine used by `message.c`?
- How will the **runtime dynamic loader** find `libmessage.so` after the two files are copied to another machine?

For the last point, make the project work when `hello` and `libmessage.so` are in the same directory, without baking in an absolute path from your host. Either an `$ORIGIN`-based runtime search path or an explicitly documented `LD_LIBRARY_PATH` is acceptable. Explain your choice in `notes.md`.

> Linking with `-lmessage` at build time and finding the library at runtime are separate steps. Passing this checkpoint means you have addressed both.

### 5. Optional: run it on ARM64 hardware

Skip this checkpoint without penalty if you do not already have suitable hardware.

Copy `hello` **and** `libmessage.so` into the same directory on the target, then run the executable. Capture its output and the command used to start it.

✅ Success is exactly:

```text
Hello from a shared library!
```

If the shell or dynamic loader reports an error, record the complete message. Check the library search path, the target's architecture, and its C runtime before changing the C code.

---

## What to hand in

**Build log and verification commands (required).** Submit a complete build log captured from a clean build, including the toolchain selection, all compiler and linker commands, and their output. Also submit a plain-text, ordered list of the CLI commands needed to reproduce your build and required host-side verification from the submitted sources: cleaning, building, checking both artifact architectures with `file`, and inspecting dependencies, symbols, and the runtime search path with `readelf`. This list will be used for automated homework verification, so include any necessary environment setup and do not rely on interactive steps or files missing from your submission. Keep the optional hardware commands in a separate, clearly marked section; the automated verifier will not run them.

To obtain a proper build log, run the following from the project directory in **Bash**, replacing the prefix with `aarch64-linux-` if you use the Bootlin toolchain:

```bash
export CROSS_COMPILE=aarch64-linux-gnu-
# If your toolchain is not already on PATH, export its bin directory here too.

{
    printf 'CROSS_COMPILE=%s\n' "$CROSS_COMPILE"
    "${CROSS_COMPILE}gcc" --version &&
    make clean &&
    make
} 2>&1 | tee build.log
build_status=${PIPESTATUS[0]}
printf 'Build exit status: %d\n' "$build_status" | tee -a build.log
```

Submit the resulting `build.log` without editing or trimming it. It must show the selected compiler, a clean of previous outputs, every compile and link command, and `Build exit status: 0`. The `2>&1` is required so errors go into the log as well as onto the terminal; `${PIPESTATUS[0]}` preserves the build's status rather than the status of `tee`. If the build fails, fix the problem and capture a new complete log instead of deleting the error or splicing together output from different builds. If your Makefile hides its recipes, make the full compiler and linker commands visible before capturing the log.

| # | Deliverable | Why we ask |
|---|---|---|
| 1 | `main.c`, `message.c`, `message.h`, and `Makefile` | Shows the program structure and build rules |
| 2 | Your cross-compiled `hello` and `libmessage.so` | The two required build artifacts |
| 3 | `file` output for **both** artifacts | Proves they were built for AArch64 |
| 4 | Relevant `readelf` output for dependencies, symbols, and the runtime search path | Proves this is dynamic linkage, not two unrelated files |
| 5 | A short `notes.md`: toolchain used, build command, runtime-loader choice, and any problems solved | Makes your build reproducible |
| 6 | **Optional:** target command and output | Confirms execution on real ARM64 hardware |

A correct cross-build with host-side inspection is a complete submission. The optional target run is not needed to pass.

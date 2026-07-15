# flang-builder

A self-contained Bash script for building the [LLVM Flang](https://flang.llvm.org/)
Fortran compiler and its runtime (Flang-RT) from source.

The script follows the upstream
[Getting Started](https://flang.llvm.org/docs/GettingStarted.html) guide and
builds Flang **in-tree** with a bootstrapped **Flang-RT** for the host target
processor. It auto-detects your toolchain (compilers, linker, `ccache`,
`libquadmath`), applies sensible defaults, and exposes a rich set of options for
customizing the build.

## Table of contents

- [Features](#features)
- [Prerequisites](#prerequisites)
- [Quick start](#quick-start)
- [Directory layout](#directory-layout)
- [Usage](#usage)
  - [Options](#options)
  - [Environment variables](#environment-variables)
- [Common workflows](#common-workflows)
- [Build configuration details](#build-configuration-details)
  - [Toolchain auto-detection](#toolchain-auto-detection)
  - [REAL(16) / libquadmath support](#real16--libquadmath-support)
  - [OpenMP offload](#openmp-offload)
  - [Memory limiting](#memory-limiting)
- [Running tests](#running-tests)
- [Using the built compiler](#using-the-built-compiler)
- [Troubleshooting](#troubleshooting)

## Features

- **One-command build** of `clang`, `mlir`, `flang`, `lld`, and
  `clang-tools-extra`, plus the `compiler-rt`, `flang-rt`, and `openmp`
  runtimes.
- **Automatic toolchain detection** for the C/C++ compilers, linker (`lld`
  preferred), `ccache`, and `libquadmath`.
- **Sensible parallelism defaults** — `min(max(nproc/4, 1), 64)` jobs.
- **Memory-limited builds** via `systemd-run` (a soft `MemoryHigh` throttle plus a
  hard `MemoryMax` backstop) or a `ulimit` fallback, so large parallel builds slow
  under pressure instead of being OOM-killed.
- **Flexible staging** — clone/update sources, clean, build-only, install-only,
  or test-only modes.
- **Escape hatch** — pass arbitrary extra CMake arguments with `--cmake-args`
  and preview the full command with `--print-cmake-command`.

## Prerequisites

The following tools should be available on your `PATH`:

| Tool | Required | Notes |
| --- | --- | --- |
| `git` | Yes | Needed for `--clone`. |
| `cmake` | Yes | Used to configure the build. |
| `ninja` | Yes | Build and install driver. |
| `clang` / `clang++` | Recommended | Auto-detected first; `gcc`/`g++` are used as a fallback (with a warning — `compiler-rt` builds best with clang). |
| `lld` (`ld.lld`) | Recommended | Faster linking; falls back to `ld` with a prompt. |
| `ccache` | Optional | Enabled automatically when present. |
| `libquadmath` + `quadmath.h` | Optional | Required for full `REAL(16)` math intrinsic support. |

## Quick start

```bash
# Clone the LLVM sources and build Flang into ./install
./flang-builder.sh --clone

# Or, if llvm-project is already present under the root directory:
./flang-builder.sh
```

Running the script with **no arguments** performs a full clone-free build using
default settings. You will always be shown the resolved configuration and asked
to confirm before the build starts (unless you pass `-y`/`--yes`).

## Directory layout

By default the script uses the **current working directory** as the root and
expects/creates the following structure:

```
<root>/                 # ROOTDIR (defaults to $PWD, override with -r/--root)
├── llvm-project/       # SRCDIR   — LLVM sources (cloned with --clone)
├── build/              # BUILDDIR — CMake/Ninja build tree
└── install/            # INSTALLDIR — install prefix (override with -i/--install)
```

> **Tip:** Run the script from the directory that contains (or should contain)
> `llvm-project`, or point it at a different location with `--root`.

## Usage

```
./flang-builder.sh [OPTIONS]
```

### Options

| Option | Description |
| --- | --- |
| `-h`, `--help` | Show the built-in help message and exit. |
| `-j`, `--jobs NUM` | Number of parallel build jobs (default: `min(max(nproc/4, 1), 64)`). Also sets the test thread count for `--test-only`. |
| `-t`, `--type TYPE` | Build type: `Release`, `Debug`, `RelWithDebInfo` (default: `Release`). |
| `-r`, `--root DIR` | Root directory for the build (default: current directory). |
| `-i`, `--install DIR` | Installation directory (default: `<root>/install`). |
| `-m`, `--memory MB` | Memory limit in MB (default: half of available RAM). |
| `-c`, `--clean` | Remove the build and install directories before building. |
| `--clone` | Clone (or `git pull --rebase` to update) the `llvm-project` repository. |
| `--no-assertions` | Disable LLVM assertions (enabled by default). |
| `--no-werror` | Do not treat warnings as errors (`FLANG_ENABLE_WERROR=OFF`). |
| `--no-real16` | Disable `REAL(16)` support. |
| `--openmp-offload` | Enable OpenMP offload (NVPTX + AMDGPU) runtimes and targets. |
| `--targets TARGETS` | Semicolon-separated LLVM targets to build (default: `host`), e.g. `--targets "X86;NVPTX"`. |
| `--cmake-args "ARGS"` | Extra CMake arguments appended last, so they can override script defaults, e.g. `--cmake-args "-DLLVM_ENABLE_LTO=Thin"`. |
| `--print-cmake-command` | Print the full CMake command before running and prompt to continue. |
| `--test` | Run the test suite after building/installing. |
| `--test-only` | Only run the tests (skips build and install); requires an existing build. |
| `--install-only` | Only run the install step (assumes the build is complete). |
| `--build-only` | Only build (skip install). |
| `-y`, `--yes` | Assume "yes" for all confirmation prompts. |

### Environment variables

These override the corresponding defaults (command-line flags take precedence
where both apply):

| Variable | Equivalent | Description |
| --- | --- | --- |
| `BUILD_TYPE` | `--type` | CMake build type. |
| `PARALLEL_JOBS` | `--jobs` | Number of parallel build jobs. |
| `ROOTDIR` | `--root` | Root directory. |
| `INSTALLDIR` | `--install` | Install prefix. |
| `MEMORY_LIMIT_MB` | `--memory` | Build memory limit in MB. |
| `CC` | — | C compiler (overrides auto-detection). |
| `CXX` | — | C++ compiler (overrides auto-detection). |
| `ENABLE_ASSERTIONS` | `--no-assertions` | `ON`/`OFF`. |
| `ENABLE_WERROR` | `--no-werror` | `ON`/`OFF`. |
| `ENABLE_REAL16` | `--no-real16` | `ON`/`OFF`. |
| `ENABLE_OPENMP_OFFLOAD` | `--openmp-offload` | `ON`/`OFF`. |

## Common workflows

**Full build with 8 jobs, Release, installing to `/opt/flang`:**

```bash
./flang-builder.sh --clone --jobs 8 --type Release --install /opt/flang
```

**Clean rebuild:**

```bash
./flang-builder.sh --clean
```

**Build only (defer install):**

```bash
./flang-builder.sh --build-only
# later:
cd build && ninja install
```

**Install a previously completed build:**

```bash
./flang-builder.sh --install-only
```

**Debug build with assertions and no Werror:**

```bash
./flang-builder.sh --type Debug --no-werror
```

**Preview the CMake command without committing to the build:**

```bash
./flang-builder.sh --print-cmake-command
```

**Pass through extra CMake flags:**

```bash
./flang-builder.sh --cmake-args "-DLLVM_ENABLE_LTO=Thin -DCMAKE_VERBOSE_MAKEFILE=ON"
```

## Build configuration details

The script configures CMake with a Ninja generator and, among others, the
following defaults:

- `LLVM_ENABLE_PROJECTS = clang;mlir;flang;lld;clang-tools-extra`
- `LLVM_ENABLE_RUNTIMES = compiler-rt;flang-rt;openmp`
- `CMAKE_CXX_STANDARD = 17`
- `LLVM_OPTIMIZED_TABLEGEN = ON`
- `LLVM_LINK_LLVM_DYLIB = ON`, `LLVM_BUILD_LLVM_DYLIB = ON`
- `CMAKE_EXPORT_COMPILE_COMMANDS = ON`
- Assertions and `FLANG_ENABLE_WERROR` enabled by default.

### Toolchain auto-detection

- **Compilers:** Prefers `clang`/`clang++`; falls back to `gcc`/`g++` with a
  warning and confirmation prompt. Override with `CC`/`CXX`.
- **Linker:** Prefers `lld` (`ld.lld`); falls back to `ld` after a prompt.
- **ccache:** Enabled automatically when found (`LLVM_CCACHE_BUILD=ON`).

### REAL(16) / libquadmath support

When `REAL(16)` support is enabled (the default), the script probes for
`quadmath.h` and attempts to compile a small test program against
`libquadmath`. If found, it sets
`-DFLANG_RUNTIME_F128_MATH_LIB=libquadmath`. If not found, it warns and offers to
continue with limited `REAL(16)` support. Disable entirely with `--no-real16`.

### OpenMP offload

`--openmp-offload` switches on GPU offload runtimes and targets:

- Runtimes: `compiler-rt;flang-rt;openmp;offload`
- Targets: `host;NVPTX;AMDGPU`
- Device architectures: `sm_70;sm_80;sm_90;gfx906;gfx908;gfx90a;gfx942`

### Memory limiting

Large parallel builds can exhaust RAM. When `systemd-run --user` is available
(preferred), the build runs in a transient scope with two cgroup limits:

1. `-p MemoryHigh=<80% of limit>M` — a soft throttle. Past it, the kernel reclaims
   and slows the build rather than OOM-killing it.
2. `-p MemoryMax=<limit>M` — a hard backstop for a true runaway.

These bind only where the memory controller is delegated to the user slice
(cgroup v2). Where it is not (e.g. some SLES 15.x setups), the script prints a
warning that the limit will not be enforced. When `systemd-run` is unavailable it
falls back to `ulimit -v`, which caps virtual address space (a loose proxy for
build RSS).

The default limit is half of the machine's total RAM; override with
`-m`/`--memory` or `MEMORY_LIMIT_MB`.

## Running tests

Tests are driven by Ninja targets `check-flang` and `check-flang-rt`.

```bash
# Build and then run the tests
./flang-builder.sh --test

# Run only the tests against an existing build, with 16 test threads
./flang-builder.sh --test-only --jobs 16

# Or invoke Ninja directly
cd build && ninja check-flang check-flang-rt
```

## Using the built compiler

After a successful install, add the install `bin` directory to your `PATH`:

```bash
export PATH="<install-dir>/bin:$PATH"
flang --version
```

Replace `<install-dir>` with your install prefix (default: `<root>/install`).

## Troubleshooting

- **`Source directory ... does not exist`** — Run with `--clone` to fetch
  `llvm-project`, or point `--root` at the directory that contains it.
- **`Build directory ... does not exist` (with `--test-only`)** — Build the
  project before running tests.
- **`compiler-rt` build issues with GCC** — Install `clang`/`clang++`; the
  script prefers them and warns when only GCC is available.
- **Out-of-memory during linking/build** — Lower `-j`/`--jobs` and/or reduce
  the memory limit with `-m`/`--memory`.
- **`libquadmath not found`** — Install the development package (e.g.
  `libquadmath-devel`/`gcc-*-quadmath`) or build with `--no-real16`.

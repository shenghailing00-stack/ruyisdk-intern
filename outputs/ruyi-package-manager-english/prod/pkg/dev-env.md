---
title: Set up a development environment
sidebar_position: 4
---

<!-- markdownlint-configure-file {"MD025": {"front_matter_title": ""}} -->

# Set up a development environment

Choose a toolchain and profile for your development host and target platform. Determine whether your project needs a sysroot or an emulator, then create and use a Ruyi virtual environment.

Follow this workflow.

Define the task → Choose resources → Get packages → Create and activate the environment → Prepare the source code → Build → Run on the appropriate platform.

## Before you begin

Complete these steps first.

- Follow [Install Ruyi](./install.md) to install and verify Ruyi and check your package repository and telemetry settings.

- Follow [Manage packages](./manage.md) to fetch or refresh the package index so you can look up available resources and profiles.

- Prepare a writable working directory and check your development host's operating system and architecture.

- Install the tools your project or example requires, such as Make, CMake, Meson, Ninja, or Git.

You can wait until you have identified the resources you need before installing any toolchains.

Most commands on this page use Bash on Linux. For fish activation instructions, see “Use the virtual environment.”

> A Ruyi virtual environment keeps tool entry points and settings in one directory. It still depends on the installed packages it references. This environment is separate from the Python virtual environment you may have used to install Ruyi itself.

## Identify the development host, target platform, and task

Start with three questions.

| Question | What to identify |
| --- | --- |
| Where will Ruyi and the compiler run? | The operating system and CPU architecture of the development host, such as x86_64 Linux on a PC or riscv64 Linux on a development board |
| Where will the compiled program run? | The target device, operating system, instruction set, and runtime libraries, such as a musl-based Linux environment on a Milk-V Duo |
| What do you need to do? | Build only, run under QEMU user-mode emulation, transfer the program to a device to run it, or build and run directly on the target device |

The toolchain must run on the **development host**, and the program it produces must be compatible with the **target platform**.

Consider these examples.

- To build for a Milk-V Duo on an x86_64 host, use a toolchain that runs on x86_64 and a configuration that meets the target system's requirements.

- To build and run directly on a LicheePi 4A, use a toolchain that runs in the board's riscv64 Linux environment.

- To run a RISC-V user-space program on an x86_64 host, see the example with LLVM, a GNU sysroot, and QEMU.

The basic example below uses the upstream GNU toolchain and the `generic` profile to set up a general-purpose environment for RV64GC and the LP64D ABI. Check the relevant example for your device's operating system and runtime library requirements.

## Identify the resources you need

### Toolchain

The toolchain compiles and links your target program. It typically includes a compiler, a linker, and related development tools.

When choosing a toolchain, check the following points.

- Does the package provide a version that runs on your development host?

- Does the toolchain target Linux, a bare-metal environment, or a vendor-specific platform?

- Do the target instruction set, ABI, and runtime libraries meet your project requirements?

- Does the toolchain support the features required by your chosen profile?

Choose a GNU, LLVM/Clang, or vendor-specific toolchain based on your project and target platform.

### Profile

A profile is a set of predefined settings for a target platform. Select a profile when you create the environment. There is no need to install it separately with `ruyi install`.

A profile can provide the following information.

- Target-specific compiler options, such as the instruction set and ABI

- Requirements for specific toolchain features

- Settings for use with an emulator

List the profiles in the current index.

```bash
ruyi list profiles
```

In the output, `arch` identifies the target architecture and `needs quirks` lists the features the toolchain must provide.

Here are some examples from the current index.

- `generic` uses RV64GC and LP64D.

- `sipeed-lpi4a` targets the Sipeed LicheePi 4A and requires a toolchain with the `xthead` feature.

- `milkv-duo` also requires specific toolchain features.

Check the toolchain, target system, and project dependencies when choosing a profile. An environment can pass the creation checks even if some programs cannot run on the target device.

If your board has no dedicated profile, check whether another profile meets your requirements. Do not assume that `generic` works on every device.

### Sysroot

When building for another system, the compiler and linker typically need that system's headers, libraries, and other development files. A sysroot brings these files together under a single directory.

For example, when compiling for RISC-V Linux on an x86_64 host, use the target system's development files. The host's system libraries cannot serve as target libraries.

Consider all of the following when choosing a sysroot.

- Target architecture and ABI

- Target C library, such as glibc or musl

- Library versions and development files required by your project

- Compatibility with your compiler and linker

Ruyi supports the following sysroot sources.

| Source | How to use it |
| --- | --- |
| Sysroot bundled with the selected toolchain | Ruyi copies it into the environment by default |
| Sysroot from another installed toolchain | Use `--sysroot-from` or the equivalent option `--copy-sysroot-from-pkg` |
| Existing complete sysroot directory | Copy it with `--copy-sysroot-from-dir` or link to it with `--symlink-sysroot-from-dir` |
| Existing root file system (rootfs) for the target | Use `--project-sysroot-from-rootfs` to build a sysroot from standard directories in the rootfs |

Some toolchains come without a sysroot. For example, the version of `llvm-upstream` used in this guide requires you to provide a sysroot separately.

A rootfs may contain all the files needed to run a program but lack headers and development libraries. Ruyi cannot supply missing files when it copies or links to a sysroot or builds one from a rootfs.

For bare-metal development or projects that manage their own runtime libraries, check the toolchain and project requirements to decide whether you need a sysroot.

### Emulator

Install an emulator package only if you plan to run the built program under emulation.

The examples use `qemu-user-riscv-upstream` to run RISC-V **user-space programs**. This emulator cannot boot an entire board operating system or emulate arbitrary hardware peripherals.

You can omit the emulator if you only need to build the program or plan to run it on physical hardware.

The emulator package must also support your development host. The version of `qemu-user-riscv-upstream` checked for this guide provides binaries only for x86_64 hosts.

## Get the required packages

Once you have chosen your resources, list the packages you need.

| Task | What to prepare |
| --- | --- |
| Basic GNU environment in this guide | `gnu-upstream` version `0.20260201.0` with its bundled sysroot. No emulator is required. |
| CoreMark example with LLVM and QEMU | `llvm-upstream`, `gnu-plct` for the sysroot, and `qemu-user-riscv-upstream` |
| Specific board or project | The toolchain specified in the relevant example and any additional source code, libraries, and build tools |

Use [Manage packages](./manage.md) to check package names, versions, and host compatibility. Install the packages, then return here to create the environment.

Creating an environment does not install missing toolchains or emulators. Specify the same versions when installing packages and creating the environment.

If you omit a version when creating an environment, Ruyi selects one from the index. It may select a newer version even if an older one is already installed locally.

## Create a Ruyi virtual environment

### Basic setup

This example assumes that you have already installed the following package.

```text
gnu-upstream 0.20260201.0
```

This toolchain includes a sysroot. The example uses no emulator.

Prepare a working directory.

```bash
mkdir -p "$HOME/ruyi-work"
cd "$HOME/ruyi-work"
```

Create the environment in `generic-venv`. This directory must not already exist.

```bash
ruyi venv -t 'gnu-upstream(==0.20260201.0)' generic ./generic-venv
```

The arguments have the following meanings.

- `-t` selects the installed toolchain and version.

- `generic` is the profile for this example.

- `./generic-venv` is the new environment directory.

On success, Ruyi confirms that it created the environment. The directory should contain tool entry points, activation scripts, environment settings, and the sysroot.

Inspect the directory contents.

```bash
ls ./generic-venv
ls ./generic-venv/bin
```

Once you have created the environment, activate it before use.

### Specify a sysroot and other resources

Each example below uses a separate environment directory. Choose the one that fits your needs. The basic workflow resumes with `generic-venv`. If you use another environment, adjust the activation path accordingly.

#### Copy an existing complete sysroot into the environment

Replace `/path/to/sysroot` with the actual directory.

```bash
ruyi venv -t 'gnu-upstream(==0.20260201.0)' --copy-sysroot-from-dir /path/to/sysroot generic ./sysroot-copy-venv
```

The directory must exist, be readable, and contain development files compatible with the target system.

Later changes to regular files in the original directory will not propagate to the copy. Copying preserves symbolic links, so make sure their targets remain valid.

#### Link to an existing complete sysroot

```bash
ruyi venv -t 'gnu-upstream(==0.20260201.0)' --symlink-sysroot-from-dir /path/to/sysroot generic ./sysroot-link-venv
```

This method references the directory without copying it. Keep the original directory at the same path while using the environment. Changes to the shared directory affect all environments that reference it.

#### Use an existing target rootfs directory

```bash
ruyi venv -t 'gnu-upstream(==0.20260201.0)' --project-sysroot-from-rootfs /path/to/rootfs generic ./rootfs-venv
```

Pass an existing rootfs directory to this option. Ruyi selects standard directories containing headers, libraries, and other build files. It may skip unreadable or unsupported files, so check that the resulting sysroot contains the development files you need.

#### Use LLVM with a GNU sysroot and QEMU

Once the toolchains, GNU sysroot source, and emulator are ready, create the environment as in this example.

```bash
ruyi venv -t llvm-upstream --sysroot-from gnu-plct -e qemu-user-riscv-upstream generic ./llvm-qemu-venv
```

LLVM compiles the program, `gnu-plct` supplies the sysroot and related GCC development files, and QEMU runs the resulting user-space program. If you omit version constraints, verify that the versions Ruyi selects from the index are already installed.

Specify at most one explicit sysroot source. Use `--without-sysroot` only if your project can build without a sysroot prepared by Ruyi. This option is incompatible with the source options above.

See the [Ruyi command reference](./commands.md) for details on using `ruyi venv` with multiple toolchains, additional commands, and custom display names.

## Use the virtual environment

### Activate the environment

In Bash, run the following command from the working directory you prepared earlier.

```bash
source ./generic-venv/bin/ruyi-activate
```

For fish, use the dedicated activation script.

```bash
source ./generic-venv/bin/ruyi-activate.fish
```

Source the script in the current shell. Running it in a subprocess leaves your current shell unchanged.

After activation, you should see the following changes.

- The activation script prepends the environment's `bin` directory to `PATH`.

- `RUYI_VENV` points to the active environment.

- The shell prompt displays the environment name by default.

The remaining examples use Bash.

### Check the toolchain

Check the environment location and which compiler the shell finds.

```bash
printf '%s\n' "$RUYI_VENV"
command -v riscv64-unknown-linux-gnu-gcc
riscv64-unknown-linux-gnu-gcc --version
riscv64-unknown-linux-gnu-gcc -print-sysroot
```

Verify the following points.

- `RUYI_VENV` points to the `generic-venv` environment you just created.

- The compiler entry point is in the environment's `bin` directory.

- The version matches the selected toolchain.

- In the basic example, the sysroot path is inside the environment.

For another toolchain, substitute the appropriate compiler name. For example, the Milk-V Duo musl toolchain uses `riscv64-unknown-linux-musl-gcc`.

Activating the environment does not automatically select a compiler for your project. Configure the build to use the environment's compiler by specifying its name, passing build options, or using a build configuration file.

### Deactivate the environment

When you finish working in the environment, run the following command.

```bash
ruyi-deactivate
```

Deactivation restores the settings managed by the activation script, including `PATH` and the shell prompt. It does not undo changes to source files, build artifacts, or project variables you set yourself.

To resume development, source the environment's activation script again.

### Environment directory and dependencies

The table describes the main files and directories.

| File or directory | Purpose |
| --- | --- |
| `bin/` | Tool entry points and activation scripts, plus `ruyi-qemu` if you configured a compatible QEMU emulator |
| `ruyi-venv.toml` | Environment settings and the names, sources, and exact versions of selected packages |
| `ruyi-cache.v2.toml` | Generated information such as tool paths used by the environment |
| `sysroot` or `sysroot.<target-triple>` (for example, `sysroot.riscv64-unknown-linux-gnu`) | The environment's sysroot directory or a link to it. The name depends on the toolchain and environment configuration. |
| `toolchain.cmake` | Toolchain configuration file for CMake |
| `meson-cross.ini` | Cross-compilation configuration file for Meson |
| `binfmt.conf` | Sample configuration generated when you configure an emulator. Creating this file alone does not enable system-wide file format associations. |

The environment depends on the resources you selected when creating it.

- Installing a newer toolchain leaves existing environments on their original versions.

- To switch versions, install the required version, create an environment in a new directory, and verify it before retiring the old environment and packages.

- Uninstalling a toolchain or emulator that the environment still references will break the corresponding commands.

- When LLVM uses a sysroot from a GNU toolchain, it may still need other development files in that GNU package. Check these dependencies before uninstalling the GNU package, even if you copied its sysroot.

- If the environment links to an external sysroot, keep the referenced directory in place.

The environment stores paths and references to external tools. If you need to move it, recreate it at the new location. Copying the environment directory alone does not give you a self-contained toolchain.

## Obtain and prepare the project source code

### Get source code with Ruyi

If the index includes the source package you need, see [Manage packages](./manage.md) for instructions on using `extract`.

For example, the CoreMark example uses `coremark`, and the Milk-V Duo example uses `milkv-duo-examples`.

Choose where to store the source code before downloading it. After extraction, change to the directory shown in the output. Its default name includes the package name and version. The `extract` command leaves your shell's working directory unchanged.

Enter the source directory and check that it contains the build files required by the example before proceeding. Running the build from the parent directory may fail.

### Get source code from the project

You can also get the source code from the project's Git repository or a source archive published by the project.

The CMake and Meson examples use the following sources, respectively.

- A zlib-ng release archive

- The Taisei Git repository and its submodules

Follow the relevant example to obtain and prepare the source code. Check the version, commit, and required submodules. Change to the project source root before building.

You can keep the source code outside the Ruyi environment directory. Keep track of the relative locations of the project and environment so you can reference the build configuration files correctly.

## Compile and build

### Choose a build method

Before building, check that you have activated the required environment in the current terminal and changed to the project source directory.

| Build system | How to use the active environment |
| --- | --- |
| Make | Specify the compiler or toolchain prefix as required by the project. See the CoreMark and Milk-V Duo examples. |
| CMake | Specify the compiler as required by the project or use the environment's generated `toolchain.cmake` file. |
| Meson | Reference the environment's generated `meson-cross.ini` file as required by the project. |

The generated CMake and Meson configurations include usage examples. Follow the project documentation or example to prepare headers, libraries, build tools, and additional arguments.

### Inspect the build artifacts

After the build, confirm that the expected files exist, then check their type and target architecture.

For example, the CoreMark build produces `coremark.exe`. Run the following command in the directory containing the file.

```bash
file ./coremark.exe
```

The output should identify the file as a RISC-V program as expected in the example.

For the riscv64 Linux programs in these examples, look for the following details in the output.

- `ELF` identifies the ELF file format.

- `64-bit` indicates a 64-bit program.

- `RISC-V` identifies the target architecture. Some versions display `UCB RISC-V`.

- `executable` or `pie executable` identifies an executable file.

The project uses `coremark.exe` as the output filename. The `.exe` extension alone does not mean the program runs on Windows. Check the actual format with `file`.

> If you targeted RISC-V but the output shows `x86-64` or another architecture, check which compiler and build configuration the build used.

Once you have verified the architecture, check that the instruction set, ABI, dynamic loader, and libraries match the intended runtime environment.

## Run the program

### Run under QEMU user-mode emulation

To run a RISC-V user-space program on the development host, configure QEMU user-mode emulation and follow your project's build and run instructions.

After creating a development environment with QEMU, run the compiled program inside that environment.

```bash
ruyi-qemu coremark.exe
```

Ruyi uses the QEMU emulator selected for the environment and passes the corresponding profile and sysroot settings.

Verify that the program finishes successfully and produces the expected output.

### Copy the program to the target device and run it

The example [Build and run CoreMark for Milk-V Duo](https://github.com/ruyisdk/ruyisdk-website/blob/main/i18n/en/docusaurus-plugin-content-docs/current/Package-Manager/cases/case2.md) uses this workflow.

Build on the host → Inspect the artifact → Copy it with a file transfer tool → Log in to the device → Run it in the destination directory.

Check the device's network connection, login method, and destination path. Verify that the device's operating system matches the build configuration.

Use `scp` to transfer the file as shown in the example. This is a separate step that you perform outside Ruyi.

### Build and run directly on the target device

The example [Build and run CoreMark on LicheePi 4A](https://github.com/ruyisdk/ruyisdk-website/blob/main/i18n/en/docusaurus-plugin-content-docs/current/Package-Manager/cases/case1.md) runs entirely in the board's riscv64 Linux environment.

Install a compatible toolchain on the board, create and activate the environment, prepare the source code, and build the program. Then run the following command in the output directory.

```bash
./coremark.exe
```

Building and running on the board requires neither a transfer from another host nor QEMU. Check that the toolchain and the board's operating system meet the project's runtime requirements.

## More examples for development boards

These examples show how to use Ruyi to build applications for specific devices.

For more instructions on building and running applications on development boards, see the [board application examples](https://board-docs-frontend.pages.dev/).

| Example | Use case | Topics covered |
| --- | --- | --- |
| [Build and run CoreMark on LicheePi 4A](https://github.com/ruyisdk/ruyisdk-website/blob/main/i18n/en/docusaurus-plugin-content-docs/current/Package-Manager/cases/case1.md) | Set up and develop directly on the target board | Environment setup, source retrieval, build, artifact inspection, and execution on the board |
| [Build and run CoreMark for Milk-V Duo](https://github.com/ruyisdk/ruyisdk-website/blob/main/i18n/en/docusaurus-plugin-content-docs/current/Package-Manager/cases/case2.md) | Build on an x86_64 Linux host and run on the device | Environment setup, build, artifact inspection, file transfer, and execution on the device |

## Troubleshooting

| Problem | What to check first |
| --- | --- |
| No suitable profile | Check the index, the profile's target architecture, and the toolchain features it requires. |
| Toolchain and sysroot mismatch | Check the target architecture, ABI, C library, and development files for compatibility. |
| Environment creation fails | Check that the requested package versions are installed, the directory is new, the sysroot source is valid, and the options are compatible. |
| Wrong compiler after activation | Check the activation script, the resolved command path, and whether the project still selects another compiler. |
| Build fails | Check the source directory, project dependencies, compiler selection, and arguments from the example. |
| QEMU fails to run the program | Check the environment's QEMU configuration and the required instruction set, loader, and libraries. |
| Program fails on the target device | Check the transfer destination, device operating system, permissions, and runtime libraries. |

For the full diagnostic procedure, see [Troubleshooting and getting help](./troubleshooting.md#development-environments-and-running-programs). For package searches, downloads, or installation issues, see [Manage packages](./manage.md).

## Next steps

Choose the example that matches your development task, complete the build, and verify that the program runs as required.

For a full list of `ruyi venv` options, see the [Ruyi command reference](./commands.md). To maintain the packages your environment depends on, see [Manage packages](./manage.md).

To install an operating system on a development board next, see [Install an operating system on a device](./flash-os.md) and prepare the environment for your device and flashing method.

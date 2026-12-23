---
title: Install Ruyi
sidebar_position: 2
---

<!-- markdownlint-configure-file {"MD025": {"front_matter_title": ""}} -->

# Install Ruyi

Install the Ruyi Package Manager, verify that `ruyi` works, and check your settings before managing packages, setting up a development environment, or installing an operating system on a device.

## Before you begin

### Supported platforms, operating systems, and architectures

Choose an installation method based on **the architecture and operating system of the machine that runs Ruyi**.

For example, if you build programs for a RISC-V board on an x86_64 Linux computer, install the x86_64 version of Ruyi.

Ruyi provides prebuilt Linux binaries for x86_64, aarch64, and riscv64. For details by distribution, see [RuyiSDK platform support](https://ruyisdk.org/docs/Other/platform-support/).

On Windows, follow the WSL2 instructions on this page to set up Linux. Installation instructions for macOS will be added in a separate section.

### Telemetry and privacy

Read the [RuyiSDK Privacy Policy](https://ruyisdk.org/docs/legal/privacyPolicy/) before using Ruyi.

Ruyi supports three telemetry modes, `local`, `on`, and `off`. The upstream default is `local`. Distribution settings and environment variables can override it.

See “Check your telemetry settings” below to view and save your preferences. For details on the data collected, where Ruyi stores it, and how to remove it, see [Configuration and maintenance](./maintenance.md).

## Choose an installation method

Choose the method that best suits your environment and how you want to use `ruyi`.

| Method | How it works | Pros and cons | Platform |
| --- | --- | --- | --- |
| [Run the installation script](./install.md#run-the-installation-script) | A shell script detects your platform and installs Ruyi. | One command installs Ruyi.<br />If installation fails, you may also need to troubleshoot the script. | Linux |
| [Install a prebuilt binary manually](./install.md#install-a-prebuilt-binary-manually) | Identify your architecture and operating system, then download, install, and configure Ruyi yourself. | This method has the fewest external dependencies. You can check each step and correct mistakes as you go.<br />It takes a few more steps. | Linux |
| [Install with Python packaging tools](./install.md#install-with-python-packaging-tools) | Use pipx with an existing Python installation. | Installation is straightforward.<br />Requires Python 3.11 or later. | Linux |
| [Install with your system package manager](./install.md#install-with-your-system-package-manager) | Install the `ruyi` package from your distribution's repositories. | Installation is straightforward.<br />Availability depends on your distribution. | Debian, Fedora, openRuyi, Arch Linux, Gentoo |
| [Use Ruyi with WSL2](./install.md#use-ruyi-on-windows-with-wsl2) | Run Ruyi on Windows through WSL2. | — | Windows |
| Use Ruyi in a virtual machine | Run Ruyi on a non-Linux host. | — | Windows / macOS |

## Install on Linux

Run the commands in this section in a Linux terminal. For a Python installation, check the interpreter version first. For a binary installation, check your machine's architecture.

### Run the installation script

> Platform: Linux

The installation script on the [official downloads page](https://ruyisdk.org/downloads) detects your platform and downloads a prebuilt binary from the stable channel.

This method supports Linux on x86_64, aarch64, and riscv64. The commands below require `curl` and network access to the release information and download URLs.

To install Ruyi in the default location, `/usr/local/bin/ruyi`, run this command.

```bash
curl --proto '=https' --tlsv1.2 -fsSL https://ruyisdk.org/install.sh | sh
```

To install Ruyi under your home directory instead, use this command.

```bash
curl --proto '=https' --tlsv1.2 -fsSL https://ruyisdk.org/install.sh | sh -s -- --install-dir "$HOME/.local/bin"
```

Run only one of these commands. Follow the prompts to confirm the license and privacy terms, choose the installation location, and decide whether to install the optional upgrade helper script. If the destination requires additional privileges, the script asks to use `sudo`.

If you specify a custom directory, use an absolute path. The script leaves your shell's `PATH` unchanged. If your shell cannot find `ruyi` after a user installation, run this command in the current terminal.

```bash
export PATH="$HOME/.local/bin:$PATH"
```

To make the change permanent, add the `PATH` setting to your shell's startup file.

If the destination file already exists, the installer normally asks whether to overwrite it. **Running the installer again does not guarantee an upgrade.** Do not use it to overwrite an installation managed by pipx, a Python environment, or your system package manager.

### Install a prebuilt binary manually

> Platform: Linux

Check your machine's architecture.

```bash
uname -m
```

On the [Ruyi releases page](https://github.com/ruyisdk/ruyi/releases), select the latest stable release and download the binary for your architecture.

| Machine architecture | File to download |
| --- | --- |
| x86_64 | `ruyi-<version>.amd64` |
| aarch64/arm64 | `ruyi-<version>.arm64` |
| riscv64 | `ruyi-<version>.riscv64` |

Replace `<version>` with the release number.

Go to the directory containing the downloaded file. This example uses Ruyi 0.53.0 for x86_64. If you downloaded a different version or architecture, replace the filename on the first line with the actual filename.

```bash
mv ruyi-0.53.0.amd64 ruyi

chmod +x ./ruyi
mkdir -p "$HOME/.local/bin"
cp ./ruyi "$HOME/.local/bin/ruyi"
export PATH="$HOME/.local/bin:$PATH"
```

The executable must be named `ruyi` and have execute permission. If Ruyi is already installed at the destination, check how it was installed before deciding whether to replace it.

Verify the newly installed file.

```bash
"$HOME/.local/bin/ruyi" --version
```

Once you see the version number, add the `PATH` setting to your shell's startup file so that you can run `ruyi` directly in new terminals.

### Install with Python packaging tools

> Platform: Linux with Python 3.11 or later

The package is available on PyPI as [`ruyi`](https://pypi.org/project/ruyi/0.53.0/). You need **Python 3.11 or later** to install and run it.

Check the interpreter you plan to use.

```bash
python3 --version
```

Choose one of the two Python installation methods below. On RISC-V, we recommend the prebuilt Ruyi binary instead. If a Python dependency has no prebuilt package for your platform, you may need to set up a build environment.

#### Use pipx

Choose this method to run `ruyi` directly while pipx manages a separate Python environment for it. First, follow the [pipx installation instructions](https://pipx.pypa.io/latest/how-to/install-pipx.html).

Once you have confirmed that `python3` meets the version requirement, replace `<version>` with the release you want and run the following command.

```bash
pipx install --python python3 'ruyi==<version>'
```

By default, pipx installs applications for the current user and usually puts executables in `~/.local/bin`. If this directory is missing from `PATH`, run the following command.

```bash
pipx ensurepath
```

Reopen the terminal and run the following command.

```bash
ruyi --version
```

#### Install in a specific Python virtual environment

Choose this method if you already use Python virtual environments or want to control where Ruyi is installed. Your interpreter must provide working `venv` and `pip` modules.

Create a dedicated Python environment for Ruyi itself.

```bash
python3 -m venv "$HOME/.venvs/ruyi"
"$HOME/.venvs/ruyi/bin/python" -m pip install 'ruyi==0.53.0'
"$HOME/.venvs/ruyi/bin/ruyi" --version
```

You can keep using the full path to the executable or activate the environment in Bash or Zsh.

```bash
source "$HOME/.venvs/ruyi/bin/activate"
ruyi --version
```

This Python virtual environment contains Ruyi itself. Later, you can create a separate Ruyi virtual environment for your toolchain, sysroot, and emulator. See [Set up a development environment](./dev-env.md).

If you installed Ruyi with pipx, use pipx to update or uninstall it. If you used pip, maintain Ruyi in the original Python environment. See [Configuration and maintenance](./maintenance.md).

### Install with your system package manager

If your distribution provides a Ruyi package, you can install it with the system package manager. The table summarizes support across Linux distributions.

| Distribution | Support | Versions | Installation |
| --- | --- | --- | --- |
| Debian 13 (trixie) stable | Official (requires backports) | 0.52.0 | `sudo apt install -t trixie-backports ruyi` |
| Debian testing (forky) / unstable (sid) | Official | 0.52.0 | `sudo apt install ruyi` |
| Debian 12 (bookworm) and earlier | Unsupported | — | Use one of the other three Linux installation methods on this page |
| Latest Ubuntu development release | Official (universe) | 0.51.0 and later | `sudo apt install ruyi` |
| Ubuntu LTS releases (including 26.04) and older releases | Unsupported | — | Use one of the other three Linux installation methods on this page |
| Fedora 42 and later | Official | 0.52.0 | `sudo dnf install ruyi` |
| openRuyi (Ruyi OS) | Official | Depends on the distribution repository | `sudo dnf install ruyi` |
| Arch Linux | Community channels (AUR and archlinuxcn) | 0.55.0-1 (both, verified 2026-12-23) | Run `yay -S ruyi` or enable archlinuxcn and run `sudo pacman -Syu ruyi` |
| Gentoo Linux | Overlay provided by RuyiSDK | Tracks ruyisdk-overlay | Add ruyisdk-overlay and run `sudo emerge --ask dev-util/ruyi` |

**Distribution packages may lag behind upstream releases. Check the version available in the repository before installation and verify the installed version afterward.**

#### Arch Linux

If you have already configured the AUR helper `yay`, run the following command as a regular user.

```bash
yay -S ruyi
```

If you have already configured the [Arch Linux CN repository and signing keys](https://www.archlinuxcn.org/archlinux-cn-repo-and-mirror/), run the following command.

```bash
sudo pacman -Syu ruyi
```

This command also upgrades your system. Do not refresh the package database and install Ruyi without a full system upgrade. Doing so can leave your system partially upgraded.

On December 23, 2026, the [AUR package](https://aur.archlinux.org/packages/ruyi) and the [archlinuxcn repository](https://repo.archlinuxcn.org/x86_64/) both listed `ruyi` version `0.55.0-1`. Check your chosen channel for the current version, supported architectures, and dependencies.

#### Gentoo Linux

The RuyiSDK project provides [ruyisdk-overlay](https://github.com/ruyisdk/ruyisdk-overlay). Set up the repository management tool and add the overlay.

```bash
sudo emerge --ask app-eselect/eselect-repository dev-vcs/git
sudo eselect repository add ruyisdk git https://github.com/ruyisdk/ruyisdk-overlay.git
sudo emaint sync -r ruyisdk
sudo emerge --ask dev-util/ruyi
```

If a testing keyword blocks installation, ask Portage to suggest the required configuration changes.

```bash
sudo emerge --ask --autounmask=y --autounmask-write dev-util/ruyi
sudo dispatch-conf
```

Review and accept only the changes relevant to this installation, then run the installation command again. Avoid accepting unrelated changes.

#### Debian

The [Debian package tracker](https://tracker.debian.org/pkg/ruyi) lists packages in testing, unstable, and stable-backports.

If you already use the testing or unstable repositories, run the following commands.

```bash
sudo apt update
sudo apt install ruyi
```

On Debian stable, follow the instructions for the appropriate backports repository. Do not switch your system repositories to testing just to install Ruyi.

Use the same system package manager to update or uninstall these distribution-maintained packages.

## Use Ruyi on Windows with WSL2

### Set up WSL2

This section explains how to run Ruyi in a Linux environment under WSL2.

Microsoft's simplified installation procedure requires Windows 10 version 2004 (build 19041) or later, or Windows 11. For other versions, first consult [Microsoft's WSL installation instructions](https://learn.microsoft.com/en-us/windows/wsl/install).

Open PowerShell as an administrator and run the following command.

```powershell
wsl --install
```

Follow the prompts to complete installation and restart Windows. Ubuntu is the default distribution. The first time you open your Linux distribution, create a username and password.

Check the installation in PowerShell.

```powershell
wsl --list --verbose
```

Verify that the `VERSION` column shows `2` for the distribution you plan to use. If an existing distribution still uses WSL1, convert it using its actual name, as in this example.

```powershell
wsl --set-version Ubuntu 2
```

### Install Ruyi in WSL2

Open a terminal for the Linux distribution you set up. Run all subsequent Linux commands in that terminal.

Check the architecture inside the Linux environment.

```bash
uname -m
```

Choose one of the Linux installation methods described above.

- To install version 0.53.0 specifically, follow “Install a prebuilt binary manually.”

- If you have Python 3.11 or later, follow “Install with Python packaging tools” and specify `ruyi==0.53.0`.

Set `PATH` inside Linux. If you use a Python virtual environment, activate it in the Linux terminal as well.

After installation, run the following command in the same Linux terminal.

```bash
ruyi --version
```

### Scope of WSL2 support

These steps let you run Ruyi in the Linux environment provided by WSL2.

USB access, writing to block devices, `dd`, `fastboot`, and flashing devices also depend on how the device is connected, your permissions, and WSL2 limitations. See [Install an operating system on a device](./flash-os.md) for device-specific requirements.

## macOS

⏳ Instructions for setting up macOS and installing Ruyi will be added later.

## Verify the installation

Run this command in the terminal where you plan to use Ruyi.

```bash
ruyi --version
```

The command normally displays the Ruyi version, host platform, and copyright information. If you requested a specific version during installation, verify that the version number matches.

If you see a different version, check the installation channel and which executable you are running.

Check which executable your shell finds.

```bash
command -v ruyi
```

Check that the path points to the installation you intended to use, such as the executable in your home directory, the pipx command directory, or the active Python environment.

Next, check the help output.

```bash
ruyi -h
```

The output should show the command syntax and available subcommands. In Ruyi 0.53.0, checking the version does not trigger first-run telemetry setup, but requesting help may do so. Review “Telemetry and privacy” before requesting help.

If the command fails to run, check the following items.

- The installation directory is on `PATH` in the current terminal.

- The manually downloaded file has execute permission and is named `ruyi`.

- The downloaded binary matches the architecture of the machine running it.

- You are using the correct Linux or WSL2 terminal, or you have activated the appropriate Python environment.

## Configure Ruyi before first use

After installation, check the package repository and telemetry settings. Enable shell completion if you want to use it.

### Check and adjust the package repository

Ruyi uses the package index to find available resources, versions, and download information. The default package index repository is `https://github.com/ruyisdk/packages-index.git`. The installation script or system configuration may specify another source, so check your active settings.

List the repositories Ruyi currently uses.

```bash
ruyi repo list
```

In the output, `(default)` identifies the default repository. An asterisk (`*`) marks an enabled repository. The repository URL appears at the end of each line.

If you can reach the current repository, proceed directly to updating the index.

If your connection to GitHub is unreliable, switch the default repository to the ISCAS mirror.

```bash
ruyi config set repo.remote https://mirror.iscas.ac.cn/git/ruyisdk/packages-index.git
```

Check the saved URL after making the change.

```bash
ruyi config get repo.remote
```

The output should be `https://mirror.iscas.ac.cn/git/ruyisdk/packages-index.git`. You can also run `ruyi repo list` again to verify that the default repository URL has changed.

To switch back to GitHub, run the following command.

```bash
ruyi config set repo.remote https://github.com/ruyisdk/packages-index.git
```

Run `ruyi config get repo.remote` again to verify the change.

Once you have confirmed the repository, download or update the package index.

```bash
ruyi update
```

**Changing the URL does not automatically synchronize the index.** Wait for `ruyi update` to complete successfully, then see [Manage packages](./manage.md) to read news, find packages, and install them. If the connection fails, a download stops, or Ruyi cannot read the index, see [Repositories and packages](./troubleshooting.md#repositories-and-packages).

Keep the following points in mind.

- `ruyi config get repo.remote` shows the explicitly configured URL. If you have not set a URL, the command may produce no output. Use `ruyi repo list` to see which repository URL Ruyi uses.

- `repo.remote` affects only the default repository. To manage multiple repositories, see [Configuration and maintenance](./maintenance.md).

- The index and the package files may come from different servers. Switching index mirrors may leave the download URLs for individual packages unchanged.

### Check your telemetry settings

Check the current telemetry mode.

```bash
ruyi telemetry status
```

If you want to change modes, run only the command for your preferred mode. Otherwise, leave the setting unchanged.

| Mode | Behavior | Command |
| --- | --- | --- |
| local | Records usage data locally. You can upload it manually. Ruyi may also upload data automatically on the first interactive run or on a later run if it has a record of a previous upload and at least a week has passed since that upload. See [When uploads can occur](./maintenance.md#when-uploads-can-occur). | `ruyi telemetry local` |
| on | Records usage data and uploads it periodically. | `ruyi telemetry consent` |
| off | Stops further routine telemetry collection and uploads. Existing data remains on disk. | `ruyi telemetry optout` |

Check the setting again.

```bash
ruyi telemetry status
```

The output should match your selection (`local`, `on`, or `off`). For a detailed status report, run the following command.

```bash
ruyi telemetry status --verbose
```

In `local` or `on` mode, run this command to upload the data collected so far immediately.

```bash
ruyi telemetry upload
```

A manual upload does not switch the mode from `local` to `on`. In `on` mode, routine uploads occur periodically, not after every command.

> The first interactive run may prompt you to choose a telemetry mode and may send a one-time installation report.
>
> To disable telemetry from the first run, set `RUYI_TELEMETRY_OPTOUT=1` before running Ruyi for the first time. Unset this variable before switching to `local` or `on`.

See [Configuration and maintenance](./maintenance.md) for details on first-run reporting, how prior uploads affect behavior, how to set environment variables, and how to remove existing data.

Use `ruyi telemetry status` to confirm the current mode.

### Enable shell completion (optional)

Press Tab to complete Ruyi subcommands, options, and supported arguments. Follow the instructions for your shell.

In Bash, run the following command in the current terminal.

```bash
eval "$(ruyi --output-completion-script=bash)"
```

In Zsh with the completion system already initialized, run the following command in the current terminal.

```bash
eval "$(ruyi --output-completion-script=zsh)"
```

If the Zsh completion system is not yet initialized, run these commands first.

```bash
autoload -Uz compinit
compinit
```

Then load the Ruyi completion script.

Type `ruyi` in the terminal and press Tab to test completion. In some shells, press Tab twice to see the available completions.

These settings apply only to the current terminal session. To enable completion in new terminals, add the appropriate command to `~/.bashrc` or `~/.zshrc`. In Zsh, load the script after initializing the completion system. Skip this step if your installation method already configured completion.

## Troubleshoot installation and first use

| Problem | What to check first |
| --- | --- |
| Installation command fails | Check that the download tools are available, the installation URL is reachable, and the destination directory is writable. |
| Shell cannot find `ruyi` | Check `PATH`, the installation location, and whether the Python environment is active. |
| Unsupported Python version | Verify that the interpreter used for installation is Python 3.11 or later. |
| Downloaded binary fails to run | Check the binary's architecture, execute permission, and filename. |
| Installation or execution fails in WSL2 | Verify that the distribution uses WSL2 and that you run Linux commands in a Linux terminal. |
| Cannot access the package index | Check the repository URL shown by `ruyi repo list` and test network connectivity. |
| Telemetry prompt appears on first run | Check your telemetry preferences and environment variables. |

For more help, look up the symptom in [Troubleshooting and getting help](./troubleshooting.md). If you cannot access the index, check the network, repository URL, and local state before deciding whether to clear the cache.

## Next steps

Once you have verified the installation and completed the initial checks, choose the guide that matches your goal.

- [**Manage packages**](./manage.md) explains how to find, install, and uninstall toolchains, emulators, and other resources, and how to get source packages.

- [**Set up a development environment**](./dev-env.md) covers target selection, package requirements, and how to create and use a Ruyi virtual environment.

- [**Install an operating system on a device**](./flash-os.md) covers supported devices, flashing methods, and host requirements.

Prepare the necessary packages before creating a Ruyi virtual environment. If you only need to obtain source code or install an operating system on a device, you can skip the full development environment setup.

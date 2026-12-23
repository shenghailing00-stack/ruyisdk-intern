---
title: Introduction to the Ruyi Package Manager
sidebar_position: 1
---

<!-- markdownlint-configure-file {"MD025": {"front_matter_title": ""}} -->

# Introduction to the Ruyi Package Manager

The Ruyi Package Manager is a command-line tool in RuyiSDK. Use `ruyi` to download and manage packages and set up RISC-V development environments.

## What you can do with Ruyi

Choose a guide based on your goal.

| **Goal**<br /> | **How Ruyi helps** | **Guide**<br /> |
| --- | --- | --- |
| Manage packages | Find toolchains, emulators, and other packages. Install the versions you need, download source code, or uninstall packages. <br /> | [Manage packages](./manage.md) |
| Set up a development environment | Choose a toolchain and profile for your target platform. Prepare a sysroot, an emulator, or other resources as needed, then create and use a Ruyi virtual environment. <br /> | [Set up a development environment](./dev-env.md) |
| Install an operating system on a device | Select a compatible system image and write it to a supported device.<br /> | [Install an operating system on a device](./flash-os.md) |

See the relevant guide for supported devices and images. Check the options available in your installed version of Ruyi.

## Where to start

Follow these steps to install Ruyi and get started.

1. [Install Ruyi](./install.md) using the method that matches your operating system and hardware architecture.

   **Before you use Ruyi for the first time, check the package repository and telemetry mode and adjust them as needed.**

   1. Review the telemetry privacy policy and default settings. See [Check your telemetry settings](./install.md#check-your-telemetry-settings) to view or change your preferences.

   2. Depending on your network, you may need to switch to the ISCAS mirror to retrieve the package index. See [Check and adjust the package repository](./install.md#check-and-adjust-the-package-repository).

2. [Manage packages](./manage.md) explains how to refresh the locally cached package index, find and install packages, and update or uninstall them.

3. [Set up a development environment](./dev-env.md) explains how to choose a compatible toolchain and profile, then create and activate a Ruyi virtual environment to isolate your builds. **Install the required packages before creating the virtual environment.**

For other tasks, see these guides.

- [Install an operating system on a device](./flash-os.md) covers the prerequisites and installation steps for RISC-V devices.

- [Configuration and maintenance](./maintenance.md) covers additional settings and routine maintenance.

## Get help with commands

Use the built-in help to see which commands and arguments your installed version supports.

- `ruyi -h` displays the top-level help and lists the available subcommands.

- `ruyi <subcommand> -h` displays help for a specific subcommand. Replace `<subcommand>` with the name of a Ruyi subcommand.

Commands and arguments can change between releases. If the examples differ from your version, follow the help output on your system. The examples below show the English help output from Ruyi 0.53.0.

```text
$ ruyi -h
usage: ruyi [-h] [-V] [--porcelain]
            {admin,device,venv,extract,install,i,uninstall,remove,rm,list,news,repo,update,telemetry,self,config,version}
            ...

RuyiSDK Package Manager

options:
  -h, --help            show this help message and exit
  -V, --version         Print version information
  --porcelain           Give the output in a machine-friendly format if applicable

subcommands:
  {admin,device,venv,extract,install,i,uninstall,remove,rm,list,news,repo,update,telemetry,self,config,version}
    admin               (NOT FOR REGULAR USERS) Subcommands for managing Ruyi repos
    device              Manage devices
    venv                Generate a virtual environment adapted to the chosen toolchain and profile
    extract             Fetch package(s) then extract to current directory
    install (i)         Install package from configured repository
    uninstall (remove, rm)
                        Uninstall installed packages
    list                List available packages in configured repository
    news                List and read news items from configured repository
    repo                Manage configured package repositories
    update              Update RuyiSDK repo and packages
    telemetry           Manage your telemetry preferences
    self                Manage this Ruyi installation
    config              Manage Ruyi's config options
    version             Print version information
```

Here is the help output for the `list` subcommand.

```text
$ ruyi list -h
usage: ruyi list [-h] [--verbose] [--all] [--is-installed STR] [--category-contains STR]
                 [--category-is STR] [--name-contains STR]
                 {profiles} ...

options:
  -h, --help            show this help message and exit
  --verbose, -v         Also show details for every package
  --all                 Match and show all packages
  --is-installed STR    Match packages that are installed (y/true/1) or not installed (n/false/0)
  --category-contains STR
                        Match packages from categories whose names contain the given string
  --category-is STR     Match packages from the given category
  --name-contains STR   Match packages whose names contain the given string

subcommands:
  {profiles}
    profiles            List all available profiles
```

### Quick command reference

| Task | Command |
| --- | --- |
| Update the package index | `ruyi update` |
| Read all unread news items | `ruyi news read` |
| Find packages by name | `ruyi list --name-contains <package-name-substring>`<br />Example: `ruyi list --name-contains gnu-upstream` |
| Install a toolchain | `ruyi install  <toolchain-package-name>`<br />Example: `ruyi install gnu-upstream` |
| List available profiles | `ruyi list profiles` |
| Create a development environment | `ruyi venv`<br />Example: `ruyi venv -t gnu-upstream generic ./ruyi-venv` |
| Activate the environment (Bash/Zsh) | `ruyi-activate`<br />Example: `source ./ruyi-venv/bin/ruyi-activate` |
| Deactivate the environment | `ruyi-deactivate` |

- [Ruyi command reference](./commands.md) provides examples for each command.

- [**Configuration and maintenance**](./maintenance.md) covers user settings, environment variables, data directories, telemetry, and how to update or uninstall Ruyi itself and clean up its data.

- [**Troubleshooting and getting help**](./troubleshooting.md) helps you diagnose problems by task or symptom and find support.

## Files and data directories

Depending on the installation method, the Ruyi executable is in `/usr/local/bin/ruyi` or another directory on your `PATH`. The table lists the default locations for user settings and data. Here, `~` represents your home directory.

| Contents | Default location |
| --- | --- |
| User configuration file | `~/.config/ruyi/config.toml` |
| User cache | `~/.cache/ruyi` |
| User data, including downloaded and unpacked Ruyi packages | `~/.local/share/ruyi` |
| User state data | `~/.local/state/ruyi` |

Use XDG environment variables to change the locations of these directories.

For details, see the [Ruyi Package Manager repository documentation](https://github.com/ruyisdk/ruyi).

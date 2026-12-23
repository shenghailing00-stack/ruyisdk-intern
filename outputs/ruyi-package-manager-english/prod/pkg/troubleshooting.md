---
title: Troubleshooting and getting help
sidebar_position: 8
---

<!-- markdownlint-configure-file {"MD025": {"front_matter_title": ""}} -->

# Troubleshooting and getting help

Find your task below, locate the symptom, and try the checks in the middle column. If the problem persists, see the end of this page for what to include in a report and where to submit it. In this guide, the host is the machine that runs Ruyi and the development tools.

If Ruyi starts normally, check the version first.

```bash
ruyi version
```

Checking the version does not trigger the first-run process. Other diagnostic commands may trigger it. If you have not completed the [initial configuration](./install.md#configure-ruyi-before-first-use), check the package repository and your telemetry preferences first.

## Installation and command-line issues

| Symptom | What to check first | Further help |
| --- | --- | --- |
| The shell reports “command not found” when you enter `ruyi` | Check that installation succeeded and that the installation directory is on the current terminal's `PATH`. If you installed Ruyi with pip or pipx, check that you are using the correct environment and executable. | [Verify the installation](./install.md#verify-the-installation) |
| The file exists, but the system reports an execution, format, or permission error | Verify that the binary matches the host operating system and architecture and has execute permission. Check whether the error refers to `ruyi` itself or another tool it invokes. | [Install a prebuilt binary manually](./install.md#install-a-prebuilt-binary-manually) |
| The reported version differs from the one you just installed or updated | Run `command -v ruyi` or `type -a ruyi` to see which path the shell uses. Compare it with the location of the standalone binary or the installation managed by pip, pipx, or your system package manager. | [Update or uninstall Ruyi itself](./maintenance.md#update-or-uninstall-ruyi-itself) |
| Unknown subcommand | Run `ruyi --help` to list subcommands. For an error within a command group, check the group's help, such as `ruyi telemetry --help`. Verify the subcommand name and its position. | [Help, version, and global options](./commands.md#help-version-and-global-options) |
| Unknown option or missing argument | Check the command's help, for example, `ruyi install --help`. Verify option names and supply all required positional arguments and option values. | [Ruyi command reference](./commands.md) |

## Repositories and packages

First identify which step failed. **Index synchronization** and **package file downloads** may use different URLs, so the troubleshooting steps differ.

| Symptom | What to check first | Further help |
| --- | --- | --- |
| `ruyi update` fails to connect, times out, or reports a synchronization error | Run `ruyi repo list` to check whether the affected repository is enabled and its URL is correct. Check the remote URL in the error and your network connection. For a custom local index, check the path and repository state as well. | [Configure and manage package repositories](./maintenance.md#configure-and-manage-package-repositories) |
| `ruyi config get repo.remote` prints nothing | This command queries the default repository's remote URL override. It may print nothing if no override is set. Run `ruyi repo list` to see which repository Ruyi actually uses. | [Check the default repository and URL override](./maintenance.md#check-the-default-repository-and-url-override) |
| Package or version missing | Verify the category, name, and version expression. Check that the repository is enabled and the index is up to date. If you requested a prerelease, check whether prereleases are enabled. Use the Ruyi package version. Quote package specifiers containing parentheses, comparison operators, or other shell metacharacters as shown in the examples. | [Find packages](./manage.md#find-packages), [Package specifiers and version expressions](./commands.md#package-specifiers-and-version-expressions) |
| Ruyi reports `no binary for current host` | Check whether the selected version or another version provides a binary for your host. Specify a compatible version if necessary. Use `--host` to specify the architecture of the machine that runs the package. This option cannot change the compilation target. | [Check whether a package meets your needs](./manage.md#check-whether-a-package-meets-your-needs) |
| The index synchronizes but the package download fails during installation | Check the download URL in the error, network access, free disk space, and write permissions. Switching index mirrors may leave package download URLs unchanged. | [Install packages](./manage.md#install-packages), [Configure and manage package repositories](./maintenance.md#configure-and-manage-package-repositories) |
| Extraction fails or the extracted source code is missing | Check whether you used `--fetch-only` (`-f`), which skips extraction. Check the path in the command output, write permissions on the destination directory, and available space. | [Get source code](./manage.md#get-source-code) |
| Installed packages or Ruyi remain at the same version after `ruyi update` | `ruyi update` refreshes only the index. Installed packages and Ruyi itself require separate updates. | [Update installed packages](./manage.md#update-installed-packages), [Update or uninstall Ruyi itself](./maintenance.md#update-or-uninstall-ruyi-itself) |

For missing versions or host architecture mismatches, inspect the package details. Replace the example search term with the actual package name.

```bash
ruyi list --name-contains gnu-upstream --verbose
```

## Development environments and running programs

| Symptom | What to check first | Further help |
| --- | --- | --- |
| A toolchain, emulator, or specific version is unavailable during environment creation | Verify the package names and versions you passed to `ruyi venv`. Check that those versions are installed and support your host. | [Get the required packages](./dev-env.md#get-the-required-packages), [Create a Ruyi virtual environment](./dev-env.md#create-a-ruyi-virtual-environment) |
| Profile missing or incompatible with the toolchain | Run `ruyi list profiles` to list profiles. Check the target architecture, profile requirements, and supported toolchain features. | [Identify the resources you need](./dev-env.md#identify-the-resources-you-need) |
| The destination directory already exists when creating an environment | Check whether another environment or project uses the destination path. Choose a new directory name to preserve existing contents. | [Create a Ruyi virtual environment](./dev-env.md#create-a-ruyi-virtual-environment) |
| The compiler is missing or the wrong compiler runs after activation | Check that you activated the right environment in this terminal. Verify the activation script path and command name and check that the required packages are still installed. | [Activate the environment](./dev-env.md#activate-the-environment), [Check the toolchain](./dev-env.md#check-the-toolchain) |
| The compiler or linker cannot find headers or libraries | Verify that the project uses the intended toolchain and that the sysroot matches the target system and contains the required development files. If the environment links to an external sysroot, check that the original directory is still accessible. For a copied sysroot, inspect the copy in the environment. | [Specify a sysroot and other resources](./dev-env.md#specify-a-sysroot-and-other-resources) |
| The program builds but fails to run on the host, emulator, or board | Check whether the execution platform matches the program's target architecture, whether you need an emulator, and whether the target system's runtime libraries and ABI are compatible. | [Run the program](./dev-env.md#run-the-program) |
| An existing environment stops working after a package update or cleanup | Check whether you removed a specific version the environment needs or moved an external sysroot it links to. Existing environments keep their original references when you install new versions. | [Environment directory and dependencies](./dev-env.md#environment-directory-and-dependencies), [How updates affect existing development environments](./manage.md#how-updates-affect-existing-development-environments) |

If the compiler, linker, or build tool reports the error, also check the project's build instructions.

## Install an operating system on a device

**Writing to a device can overwrite data.** If you cannot verify the device, image, or target storage, do not confirm the write. Do not try a similar model or repeatedly flash the device to troubleshoot the problem.

| Symptom | What to check first | Further help |
| --- | --- | --- |
| The device, hardware variant, or system configuration is missing from the wizard | Verify that the index synchronized successfully. Verify the device name and RAM size. Check whether the configuration provides instructions only. If nothing matches, do not substitute a similar model. | [Check which devices and images Ruyi supports](./flash-os.md#check-which-devices-and-images-ruyi-supports), [Report a missing device or image](#where-to-report-an-issue) |
| The wizard lists the device but the host cannot detect it | The wizard lists devices from the package index. It does not scan for connected hardware. Check the physical connection, power supply, and device state. | [Check the host, connections, permissions, and tools](./flash-os.md#check-the-host-connections-permissions-and-tools) |
| The SD card or target block device is missing, or the path is unclear | Check the medium and card reader connections. Identify the target by capacity, model, and mount points. Check whether the procedure requires the whole disk or a partition. Recheck the path after reconnecting the device. | [Flash an image with dd](./flash-os.md#flash-an-image-with-dd) |
| `fastboot` cannot detect the device, reports a permission error, or keeps waiting | Check that the board is in the correct flashing mode. Verify the USB port, data cable, host tools, and USB permissions. | [Flash an image with fastboot](./flash-os.md#flash-an-image-with-fastboot) |
| The image download or extraction fails | First verify that Ruyi has not started writing to the device. Then check the download URL, network, disk space, and permissions. | [Install packages](./manage.md#install-packages), [Configure and manage package repositories](./maintenance.md#configure-and-manage-package-repositories) |
| Writing stops or a stage reports an error | Record the failed stage and full error. Check for power loss, disconnection, or tool errors. Successful writes to some partitions alone do not complete installation. | [Understand the device installation process](./flash-os.md#understand-the-device-installation-process), [How to get more help](#how-to-get-more-help) |
| Writing finishes but the device fails to boot or starts the wrong system | Check that the image matches the hardware variant and the bootloader. Verify the boot medium and boot settings. Check where the boot log stops. | [Checks after flashing with dd](./flash-os.md#check-the-installation), [Checks after flashing with fastboot](./flash-os.md#check-the-installation-1) |

## Configuration, telemetry, and local data

| Symptom | What to check first | Further help |
| --- | --- | --- |
| Behavior still differs from expectations after a configuration change | Check that you edited the current user's configuration. Look for system settings or environment variables that affect the result. For repository issues, start with the actual output of `ruyi repo list`. | [Restore repository settings](./maintenance.md#restore-repository-settings), [ruyi config](./commands.md#ruyi-config) |
| Unexpected telemetry status or an error when changing modes | Run `ruyi telemetry status` to check the mode. While `RUYI_TELEMETRY_OPTOUT=1` is in effect, the mode is `off`. Do not run `ruyi telemetry consent` or `ruyi telemetry local` while the override is active. Either command can change the saved configuration even if it reports an error. To resume collection, unset the variable first, select the mode, then verify the status. | [View and change the telemetry mode](./maintenance.md#view-and-change-the-mode) |
| The first-run prompt returns after clearing telemetry records, or you are concerned about uploads after opting out | Check whether you deleted local telemetry records or cleared all state data. Both actions remove the first-run marker. Even if you previously selected `off`, Ruyi may prompt you again and send a first-run report the next time the prompt conditions are met. To disable telemetry, set `RUYI_TELEMETRY_OPTOUT=1` before the next run. | [When uploads can occur](./maintenance.md#when-uploads-can-occur), [Upload manually and delete local records](./maintenance.md#upload-manually-and-delete-local-records) |
| The cache takes up too much space and you are unsure what to delete | Distinguish cached downloads, indexes, installed packages, and state data. Check whether development environments still depend on the resources. | [Manage local data and caches](./maintenance.md#manage-local-data-and-caches) |
| A toolchain or environment stops working after cleanup | Check for deleted packages, referenced downloads, or external directories. Record the cleanup commands you ran, then identify the resources and versions to restore. | [Choose what to clean up](./maintenance.md#choose-what-to-clean-up), [Install a specific version](./manage.md#install-a-specific-version) |
| Ruyi fails to uninstall itself, or the executable remains after Ruyi removes its data | Verify that the installation method supports self-uninstallation and that the current user can delete the executable. The `ruyi self uninstall --purge` command clears data first. Insufficient permissions in the final step may leave the executable in place. | [Update or uninstall Ruyi itself](./maintenance.md#update-or-uninstall-ruyi-itself) |

Do not clear all data as a first response to routine problems. Check what the command will remove before running it. To remove only a repository configuration you added, use `ruyi repo remove <id>`. Adding `--purge` may recursively delete the repository's local directory, including a custom directory you specified with `--local`.

## How to get more help

Save the original error message before writing your report. Never repeat a destructive action such as uninstalling software, clearing data, or writing to a device just to collect more logs.

### What to include

| Information | Suggested details |
| --- | --- |
| Goal | Whether you are installing software, creating an environment, compiling, flashing a device, or maintaining settings |
| Ruyi and host environment | Output of `ruyi version`, installation method, operating system and version, host architecture, and whether you use WSL or a container |
| Steps to reproduce | Exact commands, working directory, relevant interactive choices, and the step that failed |
| Expected and actual results | What you expected and what you observed |
| Full error output | The complete text from the start of the operation through the end of the error message, including the lines leading up to the failure |
| Relevant resources | Repository ID, packages and versions, profile, and sysroot source. For device issues, include board specifications, image version, and connection method. |
| Steps already tried | Configuration changes, repository switches, data cleanup, reinstallation, or reflashing |

Before posting, review logs and configuration excerpts. Remove access tokens, passwords, and any other sensitive information.

### Where to report an issue

- **Ruyi command errors or unexpected behavior:** Search the [Ruyi issue tracker](https://github.com/ruyisdk/ruyi/issues) for an existing report. Open a new issue if you cannot find a match.
- **Missing devices or images:** Refresh the index first, then request support in the [packages-index issue tracker](https://github.com/ruyisdk/packages-index/issues). Include the board model, hardware variant, required operating system, and official image URL if available. If you have a device configuration or image entry ready, [submit a pull request to packages-index](https://github.com/ruyisdk/packages-index/pulls) describing the supported hardware and how you tested it.
- **Incorrect commands, steps, links, or wording in the documentation:** Report the problem in the [RuyiSDK documentation issue tracker](https://github.com/ruyisdk/docs/issues). Include the page title, relevant passage, and actual results.
- **Device connections, boot settings, or startup problems:** First check the official instructions for your device in [Install an operating system on a device](./flash-os.md). If the problem persists, use the support channels listed by the device vendor or operating system project. If you are unsure whether Ruyi is involved, describe the issue in the [Ruyi issue tracker](https://github.com/ruyisdk/ruyi/issues) and include the board specifications, image version, failed stage, and boot log.

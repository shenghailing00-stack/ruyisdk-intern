---
title: Manage packages
sidebar_position: 3
---

<!-- markdownlint-configure-file {"MD025": {"front_matter_title": ""}} -->

# Manage packages

Learn how to refresh the package index, find and install the right packages, obtain source code, and update or uninstall packages.

## Before you begin

Before you begin, install Ruyi, verify that you can run `ruyi`, and complete the [initial configuration steps](./install.md#configure-ruyi-before-first-use) in the installation guide.

Check repository and network access before proceeding. For problems accessing the index, see [Troubleshooting and getting help](./troubleshooting.md#repositories-and-packages).

Run these examples in a Linux terminal, either on Linux or in WSL2.

## Retrieve and update the package index

### Refresh the index for the first time

The index lists package names, versions, compatibility requirements, and download details. Before searching for or installing packages for the first time, run the following command.

```bash
ruyi update
```

Ruyi synchronizes all enabled repositories. By default, it uses the RuyiSDK `packages-index` repository and fetches the index automatically if you have no local copy.

When synchronization succeeds, Ruyi displays a message such as `package repository is updated` in the English interface. You can then search for packages.

If the update fails, check the error message and repository access first. See [Repositories and packages](./troubleshooting.md#repositories-and-packages).

### Refresh the index again

Run the command again when you want to check for new versions or an expected package is missing from local search results.

```bash
ruyi update
```

This step refreshes the index only. Installed packages and the Ruyi Package Manager itself remain at their current versions.

Ruyi reports any newer versions available for installed packages. Check the versions and compatibility requirements, then follow “Update installed packages” below.

### Read update notifications and news

After you refresh the index, Ruyi may notify you of unread news. Run this command to list the available news items.

```bash
ruyi news list
```

Each item has a number, an ID, and a title. To read an item, use its number in the current list. For example, this command opens item `1`.

```bash
ruyi news read 1
```

You can also read all unread items at once.

```bash
ruyi news read
```

Ruyi marks each item as read when you open it. You can also select an item by its news ID instead of its number in the current list.

## Find packages

### Browse or filter available packages

If you are unsure of the package name, browse the available resources first.

```bash
ruyi list --all
```

To set up a development environment, you can start by listing only the toolchain category.

```bash
ruyi list --category-is toolchain
```

Once you find a relevant name, narrow the search. For example, search for the upstream GNU toolchain.

```bash
ruyi list --category-is toolchain --name-contains gnu-upstream
```

`--name-contains` matches a case-sensitive substring of the package name. A package must satisfy all filters you specify.

Results use the format `category/package-name`, for example, `toolchain/gnu-upstream`. The available versions appear under each package.

### View package details

Once you have identified a candidate package, inspect its details.

```bash
ruyi list --name-contains gnu-upstream --verbose
```

Check the following information.

- Which host platforms and architectures the binaries support

- Which platform the toolchain targets

- Which components and versions the package includes

- Any known issues

- Download files, sizes, and checksums

The details depend on the package metadata. If the metadata omits the upstream version, do not assume that it matches the Ruyi package version.

## Check whether a package meets your needs

### Identify the package type

The category in the search results indicates what the resource is for.

| Category | Primary use |
| --- | --- |
| toolchain | Compiler toolchains |
| emulator | Emulators |
| source | Source code |
| board-image | Operating system images for development boards |
| board-util | Utilities for development boards |
| analyzer | Analysis tools |
| extra | Other resources |

Use `ruyi install` for installable resources such as toolchains. For source packages, use `ruyi extract` as described in “Get source code” below.

To install an operating system on a device, see [Install an operating system on a device](./flash-os.md) and follow the preparation steps for your device and flashing method.

### Understand versions and labels

When installing a package, use the **Ruyi package version** shown in the search results. It follows Semantic Versioning (SemVer) and may differ from the upstream software version.

The table lists common labels in the English interface. The wording may differ in other languages.

| Label | Meaning |
| --- | --- |
| latest | The highest version of this package excluding prereleases |
| prerelease | Ruyi identifies this version as a prerelease |
| latest-prerelease | The highest version of this package is a prerelease |
| no binary for current host | This version has no binary for the current host |
| installed | Ruyi records this version as installed. For binary packages, this status applies to the current host. |
| downloaded | The files are in the download cache. The package may still need to be installed. |
| has known issue | This version has a documented issue. Check the package details. |

By default, Ruyi excludes prereleases and selects the highest remaining version. If you enable prereleases, Ruyi includes them in version selection.

### Check host platform and architecture compatibility

Before installing, distinguish between the following two systems.

- **Host** — the machine that runs Ruyi and software such as the toolchain.

- **Target platform** — the platform that runs the compiled program.

For example, to build a program for a RISC-V device on an x86_64 Linux host, choose a toolchain that runs on x86_64 Linux and targets the appropriate RISC-V platform.

The list can include packages that are incompatible with your host. Check the compatibility labels, then confirm support in the package details.

**Ruyi selects a version before checking host compatibility.** If the highest eligible version lacks a binary for your host, installation fails. Ruyi does not automatically try an older version. Find a compatible version and specify it explicitly.

## Install packages

### Install the default version

Once you have confirmed that the upstream GNU toolchain meets your needs, run the following command.

```bash
ruyi install gnu-upstream
```

You can also use the full name `toolchain/gnu-upstream`.

By default, Ruyi excludes prereleases, selects the highest remaining version in the index, and downloads and installs the files for your host. If that version is already installed, Ruyi skips it and displays a message.

After installation, check the local installation status.

```bash
ruyi list --name-contains gnu-upstream --is-installed y
```

Look for the `installed` label next to the version you installed.

The `--is-installed y` filter returns packages with at least one installed version. The results may include other versions of those packages. Check the `installed` label to see exactly which versions are installed.

### Install a specific version

If your project requires a fixed toolchain version, specify it explicitly.

```bash
ruyi install 'gnu-upstream(==0.20260201.0)'
```

The following syntax is equivalent.

```bash
ruyi install 'gnu-upstream(0.20260201.0)'
```

To select the highest eligible version at or above a minimum version, specify a range.

```bash
ruyi install 'gnu-upstream(>=0.20250401.0)'
```

Separate multiple conditions with commas. For example, select the highest eligible version greater than or equal to `0.20250401.0` and less than `0.20260201.0`.

```bash
ruyi install 'gnu-upstream(>=0.20250401.0,<0.20260201.0)'
```

Ruyi supports the following comparison operators.

| Operator | Meaning |
| --- | --- |
| No operator or == | Equal to the specified version |
| `!=` | Different from the specified version |
| `> / >=` | Greater than / greater than or equal to the specified version |
| `< / <=` | Less than / less than or equal to the specified version |

The version must satisfy all conditions. Enclose the entire package specifier in single quotes so the shell treats parentheses and comparison operators literally. Omit spaces within the version expression as shown.

After installation, run `ruyi list --name-contains gnu-upstream --is-installed y` again to check which version Ruyi installed. This is especially important when you specify a range.

### Install prereleases when needed

Ruyi excludes prereleases by default. Enable them first, even if you specify the exact prerelease version.

Check the current setting.

```bash
ruyi config get packages.prereleases
```

To include prereleases in version selection, run this command.

```bash
ruyi config set packages.prereleases true
```

For example, download and extract the source code for a CoreMark prerelease listed in the index.

```bash
ruyi extract 'source/coremark(==1.0.2-pre.20230125)'
```

Since this is a source package, use `extract`. By default, Ruyi extracts it into the following subdirectory of the current directory.

```text
coremark-1.0.2-pre.20230125/
```

Ruyi saves `packages.prereleases` in your user configuration. It affects version selection in subsequent commands. The `install` command has no separate option to enable prereleases for a single invocation.

If the original value was `false` and you enabled prereleases only for this operation, restore the setting afterward.

```bash
ruyi config set packages.prereleases false
```

Restoring the setting leaves previously downloaded or installed prereleases in place. For the configuration file location and full details, see [Configuration and maintenance](./maintenance.md).

### Reinstall a package

To restore the files for a particular installed version, specify that version when reinstalling.

```bash
ruyi install --reinstall 'gnu-upstream(==0.20260201.0)'
```

Ruyi deletes the installation directory for that version before reinstalling it. You will lose any changes you made in that directory. If reinstallation fails, Ruyi does not automatically restore the previous installation.

Ruyi reuses valid cached downloads. The `--reinstall` option does not force a fresh download.

If you specify only the package name, Ruyi selects a version using the current index and configuration. When repairing a project dependency, specify the exact version you need to restore.

Afterward, check for the `installed` label next to that version.

## Get source code

### Download and extract source code

You can use `extract` to get source code without creating a Ruyi virtual environment.

For example, download the RuyiSDK sample source code.

```bash
ruyi extract ruyisdk-demo
```

Ruyi downloads and extracts the source archive, then prints the destination directory.

By default, Ruyi creates a `<package-name>-<version>` subdirectory in the current directory. For version `0.20231114.0`, the result is shown below.

```text
ruyisdk-demo-0.20231114.0/
```

Ruyi does not list extracted source code as an installed package.

### Specify a version or extraction directory

You can pin the source version and choose where to extract it. For example, extract the files under `sources` in the current directory.

```bash
ruyi extract -d ./sources 'ruyisdk-demo(==0.20231114.0)'
```

Ruyi extracts the files to this directory.

```text
./sources/ruyisdk-demo-0.20231114.0/
```

The `-d` option sets the parent directory. By default, Ruyi still creates a `<package-name>-<version>` subdirectory under it.

Use `--extract-without-subdir` to extract the files directly into the destination directory.

```bash
ruyi extract --extract-without-subdir -d ./demo-work 'ruyisdk-demo(==0.20231114.0)'
```

The source files now go directly into `./demo-work/`.

Ruyi reuses an existing destination directory. The extraction tool may overwrite files with matching names or prompt you for confirmation. Save your changes or choose a new directory before extracting again.

To download the archive without extracting it immediately, run the following command.

```bash
ruyi extract -f 'ruyisdk-demo(==0.20231114.0)'
```

`-f` requests a download only. It does not force an overwrite. Ruyi stores the file in its download cache, which defaults to the following location on Linux.

```text
~/.cache/ruyi/distfiles/
```

If `XDG_CACHE_HOME` is set, Ruyi uses the `ruyi/distfiles/` subdirectory under that path. The `-d` option has no effect on the download cache.

In the current version, a download-only operation may still create an empty destination directory. An empty directory does not indicate successful extraction.

### Locate the working directory

In the example with `-d ./sources`, change to the following directory.

```bash
cd ./sources/ruyisdk-demo-0.20231114.0
```

Otherwise, use the extraction directory printed by the command. Some source archives include their own project directory structure. Check the extracted files and the project instructions before continuing.

If you used `-f` to download the archive, run `extract` again without `-f` to create the working directory. Ruyi can reuse the cached archive if it passes verification.

To compile the source, see [Set up a development environment](./dev-env.md) or the relevant development example.

## Update installed packages

### How Ruyi updates packages

To update a package, refresh the index, check for newer versions, and run `install` with the version you need.

For example, check which versions of `gnu-upstream` are installed.

```bash
ruyi list --name-contains gnu-upstream --is-installed y
```

Refresh the index.

```bash
ruyi update
```

List available versions and check host support and known issues.

```bash
ruyi list --name-contains gnu-upstream
ruyi list --name-contains gnu-upstream --verbose
```

Once you have chosen a version, install it as shown in this example.

```bash
ruyi install 'gnu-upstream(==0.20260201.0)'
```

Check the installation again.

```bash
ruyi list --name-contains gnu-upstream --is-installed y
```

Verify that the new version has the `installed` label.

You can usually install a new version alongside the old one. Verify that the new version meets your project requirements before deciding whether to remove the old one.

To update the Ruyi Package Manager itself, see [Configuration and maintenance](./maintenance.md).

### How updates affect existing development environments

Existing Ruyi virtual environments continue to reference the packages selected when you created them. Installing a new version leaves those references unchanged.

To use the new toolchain, follow [Set up a development environment](./dev-env.md) to recreate the relevant environments with the new version, then verify your project.

Uninstall the old package only after confirming that existing environments no longer need it. Removing a toolchain or emulator that an environment still references will break the corresponding commands.

## Uninstall packages

### Remove an installed package

List the installed versions first.

```bash
ruyi list --name-contains gnu-upstream --is-installed y
```

Before uninstalling a version, verify that it is installed and that no project still uses it. Then specify the exact version to remove, as in this example.

```bash
ruyi uninstall 'gnu-upstream(==0.20250401.0)'
```

Ruyi lists the packages and versions it will uninstall and asks whether to proceed. Review the list before confirming.

You can also specify only the package name.

```bash
ruyi uninstall gnu-upstream
```

By default, Ruyi removes the highest installed version that is not a prerelease. **It removes only one version of the package.** If you enable prereleases, Ruyi considers them as well.

Check the installation status again. The removed version should no longer have the `installed` label. If other versions remain installed, the package still appears in the results.

Check your project dependencies before uninstalling. Ruyi does not check every existing virtual environment for references to that version.

### What happens to cached downloads and other data

Uninstalling a package leaves its cached downloads, the package index, Ruyi itself, and any source code already extracted into your project intact.

In most cases, uninstalling the package is enough. You can leave the remaining data in place.

To reclaim space used by downloads, use `ruyi self clean --distfiles`. It clears the entire download cache and cannot target only the package you just removed. The `--progcache` option clears Ruyi's program extraction cache.

Some resources may link to downloaded files. Before clearing the cache, read the cleanup instructions in [Configuration and maintenance](./maintenance.md) for a full list of affected data, the consequences, and the steps to follow.

## Troubleshooting

| Symptom | What to check first |
| --- | --- |
| Index update fails | Check network connectivity and repository access. To change repositories, return to [Configure Ruyi before first use](./install.md#configure-ruyi-before-first-use). |
| Expected package missing | Check that the index is up to date and that the name and category filters are correct. |
| No matching version | Check the Ruyi package version, expression, quotes, and prerelease setting. |
| No binary for the current host | Check which hosts the version supports and specify a compatible version if necessary. |
| Download or extraction fails | Save the full error output. Check the connection, available disk space, and any missing extraction tools mentioned in the error. |
| Uninstall fails or installation status looks wrong | Verify that the version is installed and check for recent repository changes or edits to package directories. |
| Local index or cache problem | Identify the affected resource from the error message, then follow the relevant troubleshooting steps. |

For details, see [Troubleshooting and getting help](./troubleshooting.md#repositories-and-packages).

Installation status queries depend on the current index. If a version disappears from the index after you switch repositories, its files may still exist locally.

Avoid clearing the entire cache or removing all packages as a first response to an update failure.

## Next steps

- If you only need to obtain or manage packages, you can stop here.

- To prepare a development environment, keep the package names and versions you verified handy and follow [Set up a development environment](./dev-env.md).

- If you have downloaded source code, follow the project's setup and build instructions or consult the relevant development example.

- To install an operating system on a device, see [Install an operating system on a device](./flash-os.md) and follow the instructions for your device and flashing method.

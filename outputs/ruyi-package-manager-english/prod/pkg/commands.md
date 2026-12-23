---
title: Ruyi command reference
sidebar_position: 7
---

<!-- markdownlint-configure-file {"MD025": {"front_matter_title": ""}} -->

# Ruyi command reference

## How to use this page

This reference groups commands, options, and examples by task. For complete workflows, see [Manage packages](./manage.md), [Set up a development environment](./dev-env.md), [Install an operating system on a device](./flash-os.md), and [Configuration and maintenance](./maintenance.md).

### Help, version, and global options

| Task | Example | Notes |
| --- | --- | --- |
| List available commands | `ruyi -h` | The long form of `-h` is `--help` |
| Get help for a command | `ruyi install -h` | All commands and command groups support the help option |
| Get help for a subcommand | `ruyi list -h` | Place the help option after the subcommand name |
| Check the Ruyi version | `ruyi --version` | You can also use `ruyi -V` or `ruyi version` |
| Produce machine-readable output | `ruyi --porcelain list --name-contains gnu-upstream` | Place global options before the subcommand. Only some commands support this output format. |

If a command differs from the examples on this page, check the help output for your installed version to see which arguments it accepts.

### Conventions used in the examples

- In the syntax examples, replace placeholders such as `<name>` with actual values. Square brackets in `[options]` indicate optional arguments. An ellipsis (`...`) means you can repeat the preceding argument. Omit the angle brackets, square brackets, and ellipsis when entering a command.

- Each example stands alone. Run only the commands you need, especially when removing data, cleaning up, uninstalling software, or changing modes.

- Check that the local index for an enabled repository lists the package names and versions you specify and that the packages support your host. Create any required directories or substitute your own paths.

- Where a table lists both short and long forms of an option, use either form.

## Packages and indexes

### `ruyi update`

Refresh the local index to retrieve package information and news. Installed packages and Ruyi itself remain at their current versions.

```text
ruyi update [--repo <repo-id>]
```

| Task | Example |
| --- | --- |
| Synchronize all enabled repositories | `ruyi update` |
| Synchronize only the specified repository | `ruyi update --repo ruyisdk` |

The `--repo` option takes the ID of an enabled repository. Do not pass a repository URL.

### `ruyi news`

Read news from the index and track which items you have read.

| Task | Example | Notes |
| --- | --- | --- |
| Show help and an unread news reminder | `ruyi news` | Omit the subcommand |
| List all news | `ruyi news list` | Shows all items by default |
| List only unread news | `ruyi news list --new` | `--new` takes no value |
| Read by number | `ruyi news read 1` | Numbers come from the full news list. The `--new` filter preserves those numbers. They may change after an index update, so use a news ID for long-term references. |
| Read by ID | `ruyi news read 2026-02-10-ruyi-0.46` | The ID must exist in the local index |
| Read all unread news | `ruyi news read` | Omit the target |
| Mark as read without displaying the item | `ruyi news read --quiet 2026-02-10-ruyi-0.46` | In normal output mode, `--quiet` (or `-q`) hides the body of the news item |

`read` accepts multiple numbers or IDs and marks the items as read. With no target, `read --quiet` marks all unread items as read. The `ruyi update` command refreshes news content. To manage read status, see [Configuration and maintenance](./maintenance.md).

### `ruyi list`

Search the local index for packages, versions, and details.

```text
ruyi list <filter-options> [--verbose]
```

#### Package filters and details

| Option | Purpose and example |
| --- | --- |
| `--all` | Browse all packages: `ruyi list --all` |
| `--category-is <category>` | Match an exact category: `ruyi list --category-is toolchain` |
| `--category-contains <substring>` | Match part of a category name: `ruyi list --category-contains tool` |
| `--name-contains <substring>` | Match part of a package name: `ruyi list --name-contains gnu-upstream` |
| `--is-installed <value>` | Filter by installation status: `ruyi list --is-installed y` |
| `--verbose / -v` | Show details for each version: `ruyi list --name-contains gnu-upstream --verbose` |

Specify at least one filter. Running `ruyi list` alone reports a missing filter. Name and category matching is **case-sensitive**. A package must satisfy all the filters you specify. Adding `--all` does not override other filters.

Combine filters as shown below.

```bash
ruyi list --category-is toolchain --name-contains gnu-upstream
```

The `--is-installed` filter accepts `y/true/1` or `n/false/0`. It checks whether any version of a package with the given category and name is installed, regardless of host architecture.

Find toolchain packages with no installed versions.

```bash
ruyi list --category-is toolchain --is-installed n
```

The installed-package filter may still show uninstalled versions of a matching package. Check the installation label for each version. A listed version may be incompatible with your host.

#### `ruyi list profiles`

List the profiles available for creating development environments.

```bash
ruyi list profiles
```

This command requires neither `--all` nor a package filter. For help choosing a profile, see [Set up a development environment](./dev-env.md).

### `ruyi install`

Install one or more packages, such as toolchains and emulators. You can specify version constraints for each package. The command alias is `i`.

```text
ruyi install [options] <package-spec> [<package-spec> ...]
```

#### Package specifiers and version expressions

| Task | Example |
| --- | --- |
| Install by package name | `ruyi install gnu-upstream` |
| Use the command alias | `ruyi i gnu-upstream` |
| Specify the category | `ruyi install toolchain/gnu-upstream` |
| Specify multiple packages at once | `ruyi install gnu-upstream qemu-user-riscv-upstream` |
| Match an exact version without an operator | `ruyi install 'gnu-upstream(0.20260201.0)'` |
| Match an exact version with `==` | `ruyi install 'gnu-upstream(==0.20260201.0)'` |
| Exclude a version | `ruyi install 'gnu-upstream(!=0.20260201.0)'` |
| Select a higher version | `ruyi install 'gnu-upstream(>0.20250401.0)'` |
| Select the specified version or higher | `ruyi install 'gnu-upstream(>=0.20250401.0)'` |
| Select a lower version | `ruyi install 'gnu-upstream(<0.20260201.0)'` |
| Select the specified version or lower | `ruyi install 'gnu-upstream(<=0.20260201.0)'` |
| Apply both lower and upper bounds | `ruyi install 'gnu-upstream(>=0.20250401.0,<0.20260201.0)'` |
| Use the `name:` prefix explicitly | `ruyi install name:toolchain/gnu-upstream` |
| Use a slug declared in the index | `ruyi install slug:gnu-upstream-20231212` |

If you omit the version, Ruyi selects the highest version in the current index that your configuration allows. A range or exclusion also selects just one version. The selected version must satisfy all comma-separated conditions. If several repositories are enabled, their priorities also affect the selection.

By default, Ruyi excludes prereleases. Specifying a version or slug does not override this setting. Use the exact slug declared in the index. Do not construct one from the package name and version.

Enclose the entire package specifier, including the version expression, in single quotes so the shell treats parentheses, `<`, `>`, and other special characters literally.

#### Installation options and examples

| Option | Purpose and example |
| --- | --- |
| `--fetch-only / -f` | Download files only: `ruyi install --fetch-only gnu-upstream` |
| `--host <host-arch>` | Select the host architecture for the distribution files: `ruyi install --host x86_64 gnu-upstream` |
| `--reinstall` | Reinstall the selected version: `ruyi install --reinstall 'gnu-upstream(==0.20260201.0)'` |

By default, Ruyi detects the host architecture and skips versions that are already installed. It downloads and installs the remaining packages.

- `--fetch-only` saves files to the download cache and may skip installed versions. The `-f` option does not force installation.

- `--host` specifies the architecture of the host that runs the toolchain. It leaves the compilation target unchanged and cannot make the toolchain run on an incompatible host.

- **`--reinstall` removes the existing installation before reinstalling and may reuse cached downloads.** Stop tasks that use this version first. A failure may affect environments that depend on it.

### `ruyi uninstall`

Uninstall a selected version of an installed package. This command accepts the same package specifiers as `install`. Its aliases are `remove` and `rm`.

```text
ruyi uninstall [options] <package-spec> [<package-spec> ...]
```

| Task or option | Example | Notes |
| --- | --- | --- |
| Uninstall by package name | `ruyi uninstall gnu-upstream` | Selects only the highest installed version allowed by your configuration |
| Specify a version | `ruyi uninstall 'gnu-upstream(==0.20250401.0)'` | The version must be installed |
| `--host <host-arch>` | `ruyi uninstall --host x86_64 'gnu-upstream(==0.20250401.0)'` | The version for that host must be installed. Defaults to the current host architecture. |
| `--yes / -y` | `ruyi uninstall -y 'gnu-upstream(==0.20250401.0)'` | Skips confirmation. By default, Ruyi lists the targets and prompts you. |
| Command aliases | `ruyi remove gnu-upstream` or `ruyi rm gnu-upstream` | Both are equivalent to `ruyi uninstall gnu-upstream` |

Version selection excludes prereleases by default. **To uninstall a prerelease, enable prerelease selection first, even if you specify the exact version or use `slug:`.**

Uninstalling a version may break development environments that depend on it. Stop related tasks and review the removal list first. Uninstalling leaves the download cache intact and does not migrate environments to another version.

### `ruyi extract`

Download a package and extract it into a working directory without first running `install`.

```text
ruyi extract [options] <package-spec> [<package-spec> ...]
```

| Task or option | Example |
| --- | --- |
| Extract a package | `ruyi extract ruyisdk-demo` |
| Specify a version | `ruyi extract 'ruyisdk-demo(==0.20231114.0)'` |
| `--dest-dir/-d <dest-dir>` | `ruyi extract -d "$HOME/src/ruyi-examples" 'ruyisdk-demo(==0.20231114.0)'` |
| `--extract-without-subdir` | `ruyi extract -d "$HOME/src/demo-work" --extract-without-subdir ruyisdk-demo` |
| `--fetch-only / -f` | `ruyi extract -f ruyisdk-demo` |
| `--host <host-arch>` | `ruyi extract --host x86_64 -d "$HOME/src/toolchain-files" 'gnu-upstream(==0.20260201.0)'` |

By default, Ruyi creates a subdirectory named after the package and version in the current directory. For example, the specified source version goes into `ruyisdk-demo-0.20231114.0`. Use `--extract-without-subdir` to extract directly into the destination directory.

`-f` downloads files only and stores them in the download cache. The `-d` option leaves the cache location unchanged. The `--host` option defaults to the current host architecture.

The destination must be writable. Extracting into an existing directory may overwrite files or mix them with existing content.

For package selection, installation, updates, and removal, see [Manage packages](./manage.md). For cache and state cleanup, see [Configuration and maintenance](./maintenance.md).

## Development environments

### `ruyi venv`

Create a development environment using installed toolchains and an optional emulator.

```text
ruyi venv -t <toolchain-spec> [options] <profile> <venv-dir>
```

#### Basic arguments, versions, and multiple toolchains

| Argument | Purpose and constraints |
| --- | --- |
| `profile` | Name of the target profile. Run `ruyi list profiles` to list available profiles. |
| Environment directory | The directory must not already exist. Its parent must exist and be writable. |
| `--toolchain/-t <toolchain-spec>` | Specify at least one toolchain. You can include a version expression and repeat this option for additional toolchains. |

The GNU example below requires `gnu-upstream` version `0.20260201.0`. Install the LLVM, emulator, or additional command packages used in the other examples before running them. All selected versions must support the current host.

```bash
ruyi venv -t 'gnu-upstream(==0.20260201.0)' generic ./rv-env
```

#### Sysroot source options

| Option | Purpose and constraints |
| --- | --- |
| `--with-sysroot` | Enabled by default. Normally uses the sysroot supplied by the toolchain. |
| `--without-sysroot` | Skip sysroot preparation by Ruyi |
| `--copy-sysroot-from-pkg <package-spec>` | Use the sysroot, GCC headers, and libraries from another installed toolchain. You can also use `--sysroot-from`. |
| `--copy-sysroot-from-dir <sysroot-dir>` | Copy an existing, readable sysroot |
| `--symlink-sysroot-from-dir <sysroot-dir>` | Link to an existing sysroot. The environment continues to depend on the original directory. |
| `--project-sysroot-from-rootfs <sysroot-dir>` | Build a sysroot from an existing root file system (rootfs). Ruyi may skip unreadable or unsupported files. |

If the toolchain does not provide a sysroot, creating an environment with the default settings may fail. Specify another sysroot source, or use `--without-sysroot` only if the project does not need Ruyi to prepare one.

| Task | Full example |
| --- | --- |
| Enable the default behavior explicitly | `ruyi venv -t 'gnu-upstream(==0.20260201.0)' --with-sysroot generic ./rv-env-with-sysroot` |
| Skip sysroot preparation | `ruyi venv -t 'gnu-upstream(==0.20260201.0)' --without-sysroot generic ./rv-env-no-sysroot` |

To use LLVM with a GNU sysroot, install both specified versions first.

```bash
ruyi venv \
  -t 'llvm-upstream(==21.1.1-ruyi.20250915)' \
  --copy-sysroot-from-pkg 'gnu-upstream(==0.20260201.0)' \
  generic ./llvm-env
```

You can replace the source option in this example with `--sysroot-from`.

The following examples show three ways to use an existing directory. Choose one. The directory must contain files compatible with the target environment.

```bash
# Copy an existing sysroot
ruyi venv -t 'gnu-upstream(==0.20260201.0)' \
  --copy-sysroot-from-dir "$HOME/sysroots/rv64" generic ./rv-env-copy

# Link to an existing sysroot
ruyi venv -t 'gnu-upstream(==0.20260201.0)' \
  --symlink-sysroot-from-dir "$HOME/sysroots/rv64" generic ./rv-env-link

# Build a sysroot from an existing rootfs
ruyi venv -t 'gnu-upstream(==0.20260201.0)' \
  --project-sysroot-from-rootfs "$HOME/rootfs/rv64" generic ./rv-env-rootfs
```

If you link to a sysroot, changing or deleting the original directory affects the environment. When building a sysroot from a rootfs, check for messages about skipped files.

#### Emulator, environment name, and additional commands

| Option | Purpose and example |
| --- | --- |
| `--emulator/-e <emulator-spec>` | Add an emulator. The default environment has none. See the full example below. |
| `--name/-n <name>` | Set the display name without changing the directory: `ruyi venv -t 'gnu-upstream(==0.20260201.0)' --name rv-dev generic ./rv-env-named` |
| `--extra-commands-from <package-spec>` | Add commands from an installed package. You can repeat this option: `ruyi venv -t 'gnu-upstream(==0.20260201.0)' --extra-commands-from wlink generic ./rv-env-wlink` |

To add a RISC-V user-mode emulator, install the specified version first.

```bash
ruyi venv \
  -t 'gnu-upstream(==0.20260201.0)' \
  -e 'qemu-user-riscv-upstream(==11.0.0-ruyi.20260421)' \
  generic ./rv-env-qemu
```

The `wlink` example requires an installed version that provides the relevant commands for the current host.

Choose a profile, toolchain, emulator, and sysroot compatible with the target environment. Uninstalling or reinstalling dependencies may affect the environment.

For selection criteria, directory sources, and a complete walkthrough, see [Set up a development environment](./dev-env.md). For package installation, see [Manage packages](./manage.md).

## Device installation

### `ruyi device`

Use an interactive wizard to prepare and install an operating system on a supported device.

#### `ruyi device provision`

```bash
ruyi device provision
```

The alias is `ruyi device flash`. The wizard prompts you to choose a device, image, and target disk as needed. The command provides no public options to set them in advance.

Writing the image may overwrite data on the device or storage medium. Back up important data first. Verify the device model, image, and write destination. Do not select the host's system disk.

For preparation, device connections, and the full procedure, see [Install an operating system on a device](./flash-os.md).

## Configuration and repositories

### `ruyi config`

View or change configuration settings. Each key has the form `section.option`. Apart from the help option, the subcommands below accept only the arguments shown.

| Subcommand | Purpose and example |
| --- | --- |
| `get <key>` | Query the effective value: `ruyi config get packages.prereleases` |
| `set <key> <value>` | Allow prereleases: `ruyi config set packages.prereleases true` |
| `set <key> <value>` | Exclude prereleases: `ruyi config set packages.prereleases false` |
| `unset <key>` | Remove one user setting: `ruyi config unset packages.prereleases` |
| `remove-section <section>` | Remove an entire user configuration section: `ruyi config remove-section packages` |

Use the data type required by the setting. Changes apply only to the user configuration. Removing a setting may restore a system or default value, so `unset` is not equivalent to setting the value to `false`. Run `get` to verify the result.

The prerelease setting affects future version selection. Existing packages remain at their installed versions.

**`remove-section` deletes an entire configuration section without asking for confirmation.** Check the section name and save any settings you need first. Use `unset` to remove just one setting.

### `ruyi repo`

List, add, or modify package repositories. For `ID`, use the repository identifier. A display name or URL cannot replace the ID.

#### Add a repository

```text
ruyi repo add <ID> [git-url] [options]
```

| Option | Purpose and default behavior |
| --- | --- |
| `--branch <branch>` | Specify the branch to track. By default, Ruyi leaves the branch setting unchanged. |
| `--priority <priority>` | Set the priority. The default is 0. Higher values take precedence. |
| `--local <path>` | Use a local index directory. You can also specify a remote URL. |
| `--name <name>` | Set the display name without changing the ID. |

The ID must be unique. The default repository ID `ruyisdk` is reserved. Supply a URL, `--local`, or both.

Specify a remote URL, branch, priority, and name.

```bash
ruyi repo add extra https://github.com/ruyisdk/packages-index.git \
  --branch main --priority 10 --name "Ruyi extra index"
```

This example uses the official index to illustrate the syntax. If you already use the default repository, skip adding it again. Supply a trusted URL and an existing branch, then run `ruyi update` to synchronize the new repository.

Add an existing local index.

```bash
ruyi repo add local-index --local "$HOME/src/packages-index"
```

The directory must already contain a usable Ruyi package index.

#### Inspect and modify repositories

| Task | Example | Notes |
| --- | --- | --- |
| List repositories | `ruyi repo list` | Shows configured repositories |
| Remove user configuration | `ruyi repo remove extra` | Keeps the local cache by default |
| Remove the configuration and clear the index cache | `ruyi repo remove extra --purge` | This example assumes an additional repository managed by Ruyi and added without `--local` |
| Enable a repository | `ruyi repo enable extra` | Requires a configured repository |
| Disable a repository | `ruyi repo disable extra` | Keeps installed packages |
| Change the priority | `ruyi repo set-priority extra 5` | May change which repository supplies packages with matching names |

The `remove` subcommand does not prompt for confirmation. With `--purge`, Ruyi attempts to delete the repository's local directory and all its contents. If you used `--local` to specify a custom directory, you could lose the Git repository and any uncommitted changes in that directory. Omit `--purge` to remove only the repository configuration.

For the default repository and system-provided repositories, `remove` is unavailable. Use `disable` instead. Removing a repository leaves installed packages in place, but `ruyi uninstall` may fail if the enabled repositories lack the package metadata. Re-enable or add a repository that provides the package.

### `ruyi telemetry`

Check status, set telemetry preferences, or request an immediate upload.

| Task | Example | Notes |
| --- | --- | --- |
| Show the current mode | `ruyi telemetry status` | Prints the mode name by default |
| Show details | `ruyi telemetry status --verbose` | The short form of `--verbose` is `-v` |
| Consent to uploads | `ruyi telemetry consent` | Alias: `ruyi telemetry on` |
| Collect locally | `ruyi telemetry local` | You can upload data manually. Ruyi may also upload data on the first interactive run or on a later run if Ruyi has a record of a previous upload and at least a week has passed since the last one. See [When uploads can occur](./maintenance.md#when-uploads-can-occur). |
| Opt out of collection | `ruyi telemetry optout` | Alias: `ruyi telemetry off` |
| Request an upload | `ruyi telemetry upload` | Sends collected data. Use the status command to check settings. |

**Before you consent to uploads or request a manual upload, check what data Ruyi collects and make sure you are willing to send it.** You can request a manual upload in `local` mode. Whether it succeeds depends on the available data, Ruyi's current state, and network connectivity.

Changing modes leaves existing records intact. Deleting local records cannot retract data already uploaded. For cleanup commands, see `self clean` below.

For details on settings, repository selection, and telemetry, see [Configuration and maintenance](./maintenance.md).

## Maintain Ruyi and its data

### `ruyi self`

Clean up data managed by Ruyi or uninstall a standalone Ruyi executable. The available subcommands are `clean` and `uninstall`. There is no `self update` command.

#### `ruyi self clean`

```text
ruyi self clean <cleanup-option> [<cleanup-option> ...] [--quiet]
```

Specify at least one cleanup option. You can combine several options. **Ruyi does not ask for confirmation. Each row below is a separate example. Before proceeding, stop related tasks, verify what the command will remove, and back up any data you need.**

| Option | What it clears and limitations | Full example |
| --- | --- | --- |
| `--repo` | Default repository index in the managed cache. Leaves additional repositories and external indexes alone. | `ruyi self clean --repo` |
| `--distfiles` | Download cache. May affect installed resources that still reference downloaded files. | `ruyi self clean --distfiles` |
| `--progcache` | Program extraction cache for the standalone Ruyi executable. Keeps cached package downloads. | `ruyi self clean --progcache` |
| `--installed-pkgs` | Installed resources and installation records. Keeps the download cache and index. | `ruyi self clean --installed-pkgs` |
| `--news-read-status` | News read status. Keeps news content. | `ruyi self clean --news-read-status` |
| `--telemetry` | Local telemetry records. Leaves telemetry settings and previously uploaded data unchanged. | `ruyi self clean --telemetry` |
| `--all` | Installed data and the entire state and cache directories | `ruyi self clean --all` |
| `--quiet / -q` | Reduces output without changing the scope. Requires a cleanup scope. | `ruyi self clean --telemetry --quiet` |

These options preserve user settings and the Ruyi executable. The `--all` option leaves external project directories intact. **Both `--installed-pkgs` and `--all` affect environments that depend on the removed resources. Do not use them as a first response to routine problems.**

#### `ruyi self uninstall`

Uninstall an eligible standalone Ruyi binary.

| Task | Example | Notes |
| --- | --- | --- |
| Uninstall only the executable | `ruyi self uninstall` | Asks for confirmation by default and keeps package data and caches |
| Also remove data | `ruyi self uninstall --purge` | Removes installed data, state, and caches. Keeps user settings. |
| Skip confirmation | `ruyi self uninstall -y` | This command has no `--yes` long form |

**Uninstalling Ruyi affects development environments that depend on it.** Check which installation you are removing and what data to keep. This command applies only to writable standalone binaries that support self-uninstallation. For installations managed by pip, pipx, or a system package manager, use the corresponding tool.

### `ruyi version`

| Task | Example |
| --- | --- |
| Show the current version of Ruyi itself | `ruyi version` |
| Equivalent commands | `ruyi --version` or `ruyi -V` |

This command has no other version-related options. It does not display toolchain versions, check for updates, or install them.

For data directories, maintenance, and update and removal instructions by installation method, see [Configuration and maintenance](./maintenance.md).

## Experimental and administrative commands

### `ruyi entity` and relationship filters

These commands and filters are available only in experimental mode. The examples enable experimental mode for the current command only.

| Task | Example |
| --- | --- |
| Show help | `RUYI_EXPERIMENTAL=1 ruyi entity -h` |
| List entities | `RUYI_EXPERIMENTAL=1 ruyi entity list` |
| Filter by type | `RUYI_EXPERIMENTAL=1 ruyi entity list -t pkg` |
| Inspect an entity and its relationships | `RUYI_EXPERIMENTAL=1 ruyi entity describe pkg:toolchain/gnu-upstream` |
| Filter packages by relationship | `RUYI_EXPERIMENTAL=1 ruyi list --related-to-entity pkg:toolchain/gnu-upstream` |

You can repeat `-t/--entity-type`. By default, Ruyi lists all types. The specified entity must exist in the current index. Check your installed version's help for supported arguments.

### `ruyi admin`

Repository maintainers and advanced users can use these commands to run checks, calculate checksums, format manifests, build packages, scan ABIs, and run plugin commands. Use the built-in help to explore these commands.

```bash
ruyi admin -h
```

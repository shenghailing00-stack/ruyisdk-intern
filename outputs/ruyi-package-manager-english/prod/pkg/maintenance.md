---
title: Configuration and maintenance
sidebar_position: 6
---

<!-- markdownlint-configure-file {"MD025": {"front_matter_title": ""}} -->

# Configuration and maintenance

This guide covers checking repositories after installation, choosing a telemetry mode, updating Ruyi itself, and managing local data. For the full list of arguments, see the [Ruyi command reference](./commands.md).

## Check settings before first use

Before using Ruyi for the first time, verify that the package repository meets your needs and choose your preferred telemetry settings.

Neither `ruyi version` nor `ruyi --version` triggers first-run telemetry setup. Other checks may trigger it. On the first run, Ruyi prompts you only if both standard input and standard output are connected to a terminal and the distributor has not disabled the prompt. Noninteractive runs skip the prompt but usually still initialize telemetry state.

**The first interactive run may send a telemetry report.** To disable telemetry collection and uploads before checking your settings, run this command first.

```bash
RUYI_TELEMETRY_OPTOUT=1 ruyi telemetry optout
```

This disables telemetry for the current invocation and saves `off` as the mode for subsequent runs. This step is optional. You can use Ruyi without consenting to telemetry.

### Check the current package repository

```bash
ruyi repo list
```

Check the URL and status on the `ruyisdk` line. A leading `*` marks an enabled repository. The built-in default points to the official GitHub index, but the installation script or an existing configuration may have selected the ISCAS mirror.

If the URL meets your needs and is reachable, leave it unchanged. To switch repositories, follow the instructions in the next section.

### Check and choose a telemetry mode

```bash
ruyi telemetry status
```

For more details, run the following command.

```bash
ruyi telemetry status --verbose
```

Run one of the following commands according to your preference.

| Preference | Command |
| --- | --- |
| Record usage data locally | `ruyi telemetry local` |
| Stop collecting usage data on subsequent runs | `ruyi telemetry optout` |
| Consent to collection and uploads | `ruyi telemetry consent` |

If you used `export` to set `RUYI_TELEMETRY_OPTOUT`, follow the instructions in “View and change the mode” to unset it before switching to `local` or `on`.

Check the status again after making changes. For first-run behavior and other exceptions in `local` and `off` modes, see “Telemetry modes and settings.”

### Refresh the index and get started

```bash
ruyi update
```

If synchronization succeeds, continue to [Manage packages](./manage.md). If it fails, check whether the repository is enabled, verify its URL, and check your network connection.

## Configure and manage package repositories

### Check the default repository and URL override

```bash
ruyi repo list
ruyi config get repo.remote
```

These commands serve different purposes.

- `repo list` shows each configured repository's effective URL, whether it is enabled, and its priority.

- `config get repo.remote` queries the URL override for the default repository. If no override is set, the command may print nothing and return a nonzero exit status. **This does not mean that no repository is configured.**

`repo.remote` controls only the default repository, `ruyisdk`. Use `ruyi repo` to manage additional repositories.

### Switch between GitHub and ISCAS

| Source | Package index URL |
| --- | --- |
| Official GitHub repository (built-in default) | [`https://github.com/ruyisdk/packages-index.git`](https://github.com/ruyisdk/packages-index.git) |
| ISCAS mirror | [`https://mirror.iscas.ac.cn/git/ruyisdk/packages-index.git`](https://mirror.iscas.ac.cn/git/ruyisdk/packages-index.git) |

To switch to ISCAS, run the following command.

```bash
ruyi config set repo.remote https://mirror.iscas.ac.cn/git/ruyisdk/packages-index.git
```

To switch to GitHub, run the following command.

```bash
ruyi config set repo.remote https://github.com/ruyisdk/packages-index.git
```

Choose one of the two commands above. After changing the URL, check it and synchronize the default repository.

```bash
ruyi repo list
ruyi update --repo ruyisdk
```

If the list shows the new URL, the setting has taken effect. A successful sync confirms that Ruyi can update the index from that URL. If the default repository is disabled, run the following command only if you intend to enable it.

```bash
ruyi repo enable ruyisdk
```

This changes only the index repository. Individual packages may still download from their original URLs.

**Custom index directories.** If you set `repo.local`, changing the remote URL may cause a mismatch with the URL stored in the local Git repository. Check the directory and the expected and actual URLs in the error message. Save local changes before modifying the repository. Do not delete the custom directory just to switch mirrors.

### Restore repository settings

Remove your remote URL override.

```bash
ruyi config unset repo.remote
ruyi repo list
```

Ruyi may then use the system configuration or the built-in default. To switch explicitly to GitHub, use the GitHub command in the previous section and refresh the index.

`config set` and `unset` change only user settings. System settings remain intact. On Linux, the user configuration file is usually `~/.config/ruyi/config.toml`. If you set `XDG_CONFIG_HOME`, the file is at `ruyi/config.toml` under that directory.

### Manage multiple repositories

Add a repository only when you need an independent package source. GitHub and ISCAS provide access to the same official index. Changing the default repository URL is usually enough.

For example, if you already have a local Ruyi index directory, run the following commands.

```bash
ruyi repo add local-index --local "$HOME/src/packages-index"
ruyi repo list
```

The `--local` option requires an absolute path. In this example, the shell expands `$HOME`. Verify that the directory exists and contains a valid index before using it.

You can then adjust the repository as needed.

| Action | Command |
| --- | --- |
| Disable | `ruyi repo disable local-index` |
| Re-enable | `ruyi repo enable local-index` |
| Set the priority | `ruyi repo set-priority local-index 10` |
| Remove the configuration and keep the directory | `ruyi repo remove local-index` |

Higher priority values take precedence. Changing the priority can change which repository supplies a package with the same name. You can disable the default repository and system-provided repositories, but you cannot delete them with `remove`.

`repo remove --purge` recursively deletes the repository's local directory without asking for confirmation. This includes a custom directory specified with `--local`, even outside the Ruyi cache. Check the path and back up the directory first. Omit `--purge` to remove only the repository configuration.

## Telemetry modes and settings

The behavior described here was checked against the [Ruyi 0.53.0 implementation](https://github.com/ruyisdk/ruyi/blob/0.53.0/ruyi/telemetry/provider.py).

### The three modes

The built-in default is `local`. System settings, installation methods, and environment variables can override it. Check the current status to see which mode is in effect.

| Mode | Collection and local storage | Upload behavior |
| --- | --- | --- |
| `local` | Records usage data locally. | You can upload data manually. Ruyi may also upload data on the first interactive run or on a later run if it has a record of a previous upload and at least a week has passed since that upload. |
| `off` | Ruyi records no usage events on subsequent runs that start in this mode. It may retain the first-run marker and earlier data. | After initialization, ordinary runs do not upload data, even if you run `ruyi telemetry upload`. See below for exceptions on the first run and the run in which you switch modes. |
| `on` | Records usage data locally. | When you run Ruyi, it checks whether an upload is due and uploads the data if needed. You can also upload data manually. |

In `on` mode, Ruyi normally uploads data once a week. If more than a week has passed since the last upload, Ruyi may catch up the next time you run it.

Records include the Ruyi version, operating system and architecture information, and categories of commands invoked. See the [RuyiSDK Privacy Policy](https://ruyisdk.org/docs/legal/privacyPolicy/) for details.

### View and change the mode

```bash
ruyi telemetry status
ruyi telemetry status --verbose
```

You can also query the configuration key.

```bash
ruyi config get telemetry.mode
```

This query returns the effective telemetry mode, taking defaults and environment variable overrides into account. A query for `repo.remote` returns only the configured override.

Prefer the dedicated commands when changing modes.

| Goal | Command |
| --- | --- |
| Collect locally | `ruyi telemetry local` |
| Disable collection | `ruyi telemetry optout` |
| Consent to uploads | `ruyi telemetry consent` |

You can use `off` as an alias for `optout` and `on` as an alias for `consent`. Run `status` again to confirm the change.

You can change `telemetry.mode` with `config set`, but the dedicated commands also manage the record of upload consent. This guide uses the dedicated commands.

**Environment variable override.** While `RUYI_TELEMETRY_OPTOUT=1` is set, do not run `consent` or `local`. The command may write the new mode to your user configuration before reporting an error. The override keeps `off` in effect, but unsetting the variable may activate the newly saved mode.

To resume collection later, unset the environment variable first, choose a mode, then check the status. For example, to resume local collection, run the following commands.

```bash
unset RUYI_TELEMETRY_OPTOUT
ruyi telemetry local
ruyi telemetry status
```

To resume uploads, replace `local` with `consent`. If you set the variable in your shell's startup file, remove that setting as well to keep new terminals from enabling it again.

### When uploads can occur

Keep the following behaviors in mind when using Ruyi.

- The first interactive run may schedule an upload. If you choose `local` at the prompt or switch from the default mode to `off`, that invocation may still send data. The report may include more than the version number.

- In `local` mode, Ruyi can still upload data. In addition to manual uploads, a later run may trigger an upload if Ruyi has a record of a previous upload and at least a week has passed since the last one.

- Changing the mode primarily affects subsequent runs. Opting out does not undo any data collection that has already occurred during the current run.

To explicitly disable telemetry collection and uploads for subsequent Ruyi commands in the current terminal, set the following variable.

```bash
export RUYI_TELEMETRY_OPTOUT=1
```

This variable overrides the saved mode and suppresses both the first-run telemetry prompt and the first-run upload. It applies only to the current shell and its child processes. To keep it set in new terminals, add it to your shell's startup file. The saved mode remains unchanged. To switch modes later, follow the steps in the previous section.

### Upload manually and delete local records

Run the following command only if you agree to send the data.

```bash
ruyi telemetry upload
```

In `local` and `on` modes, this command requests an immediate upload. To check your settings without requesting an upload, use `ruyi telemetry status`. Once initialization is complete, an ordinary run that starts in `off` mode neither uploads data nor switches to `on`. If the first-run marker is missing, the first-run exceptions above still apply.

To delete local telemetry records, run the following command.

```bash
ruyi self clean --telemetry
```

Deleting local records does not disable telemetry or retract data already uploaded. **Both `--telemetry` and `--all` delete the first-run marker. A saved setting of `telemetry.mode=off` alone does not guarantee that Ruyi will skip the first-run upload after cleanup.**

After cleanup, the next ordinary invocation that meets the interactive conditions may show the telemetry prompt again. Even if the previous mode was `off`, that invocation may send a minimal report with fields such as the version number and a one-time report identifier. Pressing Enter at both telemetry prompts sets the mode to `local`. Noninteractive calls skip these prompts.

If you previously saved `off` in your user configuration with `optout` and have not changed it since, run the following two commands back to back. Make sure no other Ruyi command runs between them.

```bash
ruyi self clean --telemetry
RUYI_TELEMETRY_OPTOUT=1 ruyi telemetry status
```

The second command recreates the first-run marker with telemetry disabled. Subsequent ordinary runs continue to use the saved `off` setting. **These commands do not change any other saved mode to `off`.** If you have not opted out yet, first use the opt-out command in “Check settings before first use.” Each time you remove the marker, disable telemetry for the next run as shown above or keep the opt-out variable set.

## Update or uninstall Ruyi itself

`ruyi update` refreshes only the package index. To update Ruyi itself, follow the instructions for your installation method below.

First check which executable and version you are using so you maintain the correct installation.

```bash
command -v ruyi
ruyi version
```

### Official installation script or standalone binary

If you installed `ruyi-upgrade` along with Ruyi using the official script, run the following command.

```bash
ruyi-upgrade
```

This standalone helper updates the `ruyi` executable in the same directory as the helper. Check that the path matches the installation you want to update. For installations managed by pip, pipx, or a system package manager, use the original tool.

If you lack the helper, follow the [manual binary installation instructions](./install.md#install-a-prebuilt-binary-manually) to obtain a new version and replace the binary at its original location. Run `ruyi version` again after updating.

If you installed a standalone binary without a package manager and your account has permission to delete it, run the following command.

```bash
ruyi self uninstall
```

By default, Ruyi asks for confirmation and keeps package data and caches. Use the following command only if you also want to remove installed packages, state, and caches and have verified permission to delete the executable.

```bash
ruyi self uninstall --purge
```

When you use `--purge`, keep these points in mind.

1. Ruyi retains the user configuration. Uninstalling Ruyi breaks development environments that depend on it.

2. Ruyi removes installed packages, state, and caches before deleting the executable. If the last step fails because of insufficient permissions, the data may already be gone while the executable remains installed. Ruyi does not automatically restore deleted data.

The official script installs Ruyi in `/usr/local/bin` by default. Regular users may lack permission to delete files there. Check the installation method, executable path, and permissions first. Clean up personal data as the user who owns it. Use the original installation method to remove the executable or ask an administrator with the necessary permissions. Do not run `ruyi self uninstall --purge` with elevated privileges as a workaround.

If the script also installed `ruyi-upgrade`, remove it separately if needed. Uninstalling Ruyi leaves the helper in place.

### PyPI / pip

Use the same Python environment in which you installed Ruyi.

| Action | Command |
| --- | --- |
| Update | `python -m pip install --upgrade ruyi` |
| Uninstall | `python -m pip uninstall ruyi` |

If you installed Ruyi in a Python virtual environment, activate that environment first or use the absolute path to its Python interpreter. This environment is separate from the cross-compilation environment created by Ruyi.

### pipx

| Action | Command |
| --- | --- |
| List installations managed by pipx | `pipx list` |
| Update | `pipx upgrade ruyi` |
| Uninstall | `pipx uninstall ruyi` |

### System package manager

If you installed Ruyi with a system package manager, continue using that tool. Avoid manually overwriting or deleting the files it manages.

| Installation source | How to update | Uninstall command |
| --- | --- | --- |
| `ruyi` from Arch Linux CN (archlinuxcn) | Run `sudo pacman -Syu` for a full system upgrade. This also updates other system packages. | `sudo pacman -R ruyi` |
| Arch AUR | Follow the update procedure for the AUR helper you used to install `ruyi`. | `sudo pacman -R ruyi` |
| Gentoo dev-util/ruyi | Sync the corresponding overlay, then run `sudo emerge --ask --update dev-util/ruyi`. | `sudo emerge --ask --depclean dev-util/ruyi` |

If you use the `ruyisdk` overlay described in this guide on Gentoo, synchronize it with the following command.

```bash
sudo emaint sync -r ruyisdk
```

Review the proposed changes and dependency notices from your package manager before updating the system or uninstalling packages.

To remove personal Ruyi data, choose a cleanup scope in the next section before uninstalling Ruyi itself. Uninstalling the executable alone may leave personal data behind.

## Manage local data and caches

### Identify the data types

These are typical Linux locations with default XDG paths. Custom index directories may be elsewhere.

| Type | Typical location or scope | Maintenance notes |
| --- | --- | --- |
| User configuration | `~/.config/ruyi/config.toml` | Stores preferences such as repositories and telemetry. Consider backing it up before editing. |
| Index cache | `~/.cache/ruyi/repos/` or the legacy `packages-index/` layout | You can synchronize it again. Save any local changes first. |
| Download cache | `~/.cache/ruyi/distfiles/` | You may need to download files again. Some resources still reference these files. |
| Program extraction cache | `~/.cache/ruyi/progcache/` | Used to run the standalone executable. Separate from the package download cache. |
| Installed packages | Resources under `~/.local/share/ruyi/` | Development environments may depend on them. |
| State data | `~/.local/state/ruyi/` | Includes installation records and news read status. |
| Telemetry records | `telemetry/` under the state directory | Stored separately from telemetry settings. Includes the first-run marker. |

If you set `XDG_CONFIG_HOME`, `XDG_CACHE_HOME`, `XDG_DATA_HOME`, or `XDG_STATE_HOME`, the corresponding data lives in the `ruyi/` subdirectory of each specified path.

### Choose what to clean up

The `self clean` command does not prompt for confirmation. Stop related tasks and verify what you want to remove. Choose the command that matches your goal. Do not run all the examples in sequence.

| Goal | Command | Effect |
| --- | --- | --- |
| Fetch the default repository index again | `ruyi self clean --repo` | Clears only the default repository's index in the managed cache. It skips additional repositories and external indexes. Sync the repository again to fetch a fresh copy. |
| Free space used by downloads | `ruyi self clean --distfiles` | May require new downloads and affect resources that still reference downloaded files. |
| Clear the program extraction cache | `ruyi self clean --progcache` | Keeps cached package downloads, installed packages, and configuration. |
| Reset news read status | `ruyi self clean --news-read-status` | Marks news items as unread and preserves their contents. |
| Delete local telemetry records | `ruyi self clean --telemetry` | Leaves telemetry settings unchanged and removes the first-run marker. See “Upload manually and delete local records” for follow-up steps. |

After clearing the default index, fetch it again if the repository is still enabled.

```bash
ruyi update --repo ruyisdk
```

To remove a single package, follow the uninstall procedure in [Manage packages](./manage.md).

### Remove installed data or reset all data

These commands can remove data that existing environments depend on. **Do not use them as a first response to routine download or synchronization failures.**

| Action | Command | Effect |
| --- | --- | --- |
| Remove all installed resources and installation records | `ruyi self clean --installed-pkgs` | May break environments that depend on these resources. Keeps the download cache and index. |
| Remove data, state, and caches | `ruyi self clean --all` | Removes installed resources and the state and caches listed above, including the first-run marker. Keeps the user configuration and Ruyi executable. |

After using `--all`, take the same telemetry precautions as for `--telemetry`. See “Upload manually and delete local records.”

Before proceeding, verify that you no longer need the affected resources and back up any data you cannot retrieve again.

## Related tasks and troubleshooting

| Task or problem | Guide |
| --- | --- |
| Installation methods, missing commands, or installation paths | [Install Ruyi](./install.md) |
| Choosing, installing, updating, and uninstalling packages | [Manage packages](./manage.md) |
| Looking up all arguments for a command | [Ruyi command reference](./commands.md) |
| Synchronization failures, permission errors, and reporting issues | [Troubleshooting and getting help](./troubleshooting.md) |

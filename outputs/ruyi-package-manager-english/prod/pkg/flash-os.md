---
title: Install an operating system on a device
sidebar_position: 5
---

<!-- markdownlint-configure-file {"MD025": {"front_matter_title": ""}} -->

# Install an operating system on a device

The interactive Ruyi device installation wizard downloads the images for your chosen device and system configuration, then runs the appropriate tools to write them to the target storage.

Ruyi currently supports two installation methods.

- **dd** writes an image directly from the host to a storage device. The example below uses an SD card for the Milk-V Duo.

- **fastboot** communicates over USB with a device in flashing mode. This guide uses the onboard eMMC on a LicheePi 4A as an example.

> Flashing overwrites data on the target storage. Back up any data you want to keep and verify the device model, image, and write destination before you begin.

## Before you begin

### Check the device and hardware revision

Confirm the following details.

- The exact board model and hardware revision

- The amount of RAM and any storage configuration that may affect image selection

- Whether you plan to write to an SD card, onboard eMMC, or another supported destination

- Connection, power, and boot requirements for your hardware revision

Models in the same product family may require different images. Never select a configuration for another model or RAM size just because the names look similar.

The examples use a Milk-V Duo with 64M RAM and a LicheePi 4A with 16G RAM. For other models, choose the wizard options that match your hardware.

### Check which devices and images Ruyi supports

Follow [Install Ruyi](./install.md) to verify your installation and check the package repository, then refresh the index as described in [Manage packages](./manage.md).

Run the installation wizard to see the devices and system configurations in the current index.

```bash
ruyi device provision
```

The first confirmation starts the wizard. The wizard asks you to confirm the download and the flashing operation separately.

The wizard lists devices from the package index. It does not scan the host for connected hardware. Select your device by name, then choose the hardware variant and system configuration.

If you cannot find the exact device or system configuration, check that the index is up to date. If the correct option is still missing, stop. Do not substitute a similar model. See [Troubleshooting and getting help](./troubleshooting.md#install-an-operating-system-on-a-device).

Some configurations provide further instructions. Follow the prompts shown by the wizard.

### Check the host, connections, permissions, and tools

The steps below assume a Linux host. Make sure the host can reach the image download URLs and has enough space for both the downloads and the extracted images.

| Method | Host requirements |
| --- | --- |
| `dd` | A card reader or adapter that lets the host detect the target medium, access to `dd` and `sudo` from the shell, and write permission on the target storage. |
| `fastboot` | A USB data cable, a version of `fastboot` compatible with the device and image, access to `fastboot` and `sudo` from the shell, and permission to access the USB device. |

Check that the required tools are available.

```bash
# dd method
command -v dd sudo

# fastboot method
command -v fastboot sudo
fastboot --version
```

The commands should print the paths to the tools. The `fastboot --version` command should also report the version. If a tool is missing, follow the installation instructions from your Linux distribution or device vendor.

Ruyi checks whether the required commands exist. You need to install the host tools and configure USB permissions yourself.

Run Ruyi as a regular user. If an external write command fails, Ruyi may ask whether to retry with `sudo`. Check the cause first. Elevated privileges cannot fix a lost connection or an incompatible image.

On Windows, you need to configure device access separately even if Ruyi runs in WSL2. USB access usually requires extra setup, and `wsl --mount` has specific limitations for USB devices, flash drives, and SD card readers. See Microsoft's guides to [connecting USB devices](https://learn.microsoft.com/en-us/windows/wsl/connect-usb) and [mounting disks](https://learn.microsoft.com/en-us/windows/wsl/wsl2-mount-disk).

## Understand the device installation process

### How the Ruyi installation wizard works

This guide uses the following command throughout.

```bash
ruyi device provision
```

The alias `ruyi device flash` opens the same wizard.

Both installation methods in this guide follow this general sequence.

1. Read the notice and confirm that you want to enter the wizard.

2. Select the device and hardware variant.

3. Choose the system configuration to install.

4. If multiple versions are available, decide whether to select a specific version of each image package.

5. Review the required packages and confirm the download and extraction.

6. Enter the target storage path if the installation method requires it.

7. Review the planned operations and confirm flashing.

8. Let Ruyi check the required tools. For `fastboot` installations, verify that `fastboot` detects the device.

9. Wait for all writes to finish. Then follow the instructions for your storage medium and check that the device boots.

The wizard downloads the images for these examples based on your selections. You do not need to download them in advance.

### Choose the device, variant, system, and versions

The **device** identifies the board model. The **variant** distinguishes hardware differences such as RAM capacity. The **system configuration** determines which images to use together.

One system configuration may require multiple packages. For example, installing RevyOS on a LicheePi 4A requires a system image and a matching U-Boot image.

Version selection applies to individual packages. The wizard offers custom selection only when multiple versions are available. If you accept the defaults, Ruyi selects versions that satisfy the current system configuration's package constraints.

If you select versions for several packages, verify that they come from compatible releases. The wizard lets you select each version independently and cannot check every combination for compatibility.

Menu numbers may change with the index. Select entries by name and hardware specifications.

### Identify the flashing method

Ruyi chooses the tool based on the selected image configuration and its installation procedure.

| What the configuration requires | Method |
| --- | --- |
| Connect the storage medium to the host and enter the path to an entire disk or a partition | Use the `dd` procedure. |
| Connect the device over USB in flashing mode and verify that `fastboot` detects it | Use the `fastboot` procedure. |

A board may support multiple boot media. Check the available configurations and the operations shown before flashing.

## Flash an image with dd

### When to use this method and what you need

Use this method if the package index specifies a `dd` installation procedure and the host can access the target storage as a block device. An SD card in a card reader is one example.

Before you begin, verify the following points.

- The selected system configuration matches the hardware.

- You have backed up the data on the target medium.

- The target has enough capacity for the image.

- The host recognizes the target medium.

- No partitions on the target medium are in use or mounted.

> An incorrect destination path can overwrite your host's system disk. Check the device model, capacity, physical connection, and mount points together.

### General procedure

1. **Identify the target storage.**

   - List block devices before and after connecting the target medium.

     ```bash
     lsblk -o NAME,PATH,SIZE,MODEL,SERIAL,TYPE,MOUNTPOINTS
     ```

   - Compare the two lists to identify the new device. Verify its capacity, model, serial number (if available), and partitions. The `MOUNTPOINTS` column shows where each partition is mounted. See the [lsblk manual](https://man7.org/linux/man-pages/man8/lsblk.8.html).

   - Stop and recheck the device if the target or any of its partitions is mounted at `/`, `/boot`, `/home`, or another host system directory, or if the host uses it for swap.

2. **Unmount any mounted partitions on the target medium.**

   - Close any programs using the medium. Use the host's disk management utility to unmount the partitions on the target medium. Leave the medium connected.

   - Check the mount points again. Never unmount system partitions in use by the host just to pass this check.

3. **Start the Ruyi wizard.**

   ```bash
   ruyi device provision
   ```

   - Select the following entries from the menus shown.

     ```text
     <target device>
     → <matching hardware variant>
     → <system configuration>
     → <image version, only if needed>
     ```

   - The entries in angle brackets are placeholders. Select the corresponding menu items without typing the placeholders.

4. **Confirm the image download and extraction.**

   - Review the image packages listed by the wizard. Confirm and wait for Ruyi to prepare the resources.

5. **Enter the actual target path.**

   - The wizard tells you whether it needs an entire disk or a specific partition. Enter the absolute path you just verified.

     ```text
     <actual absolute path to the target block device>
     ```

   - Whole-disk and partition paths are not interchangeable. If you disconnected and reconnected the medium, check the path again before entering it.

6. **Review the final operations and start writing.**

   - Verify the image file and destination path displayed by the wizard. Confirm flashing only when you are certain the destination is the medium you intend to overwrite.

   - Ruyi uses `dd` to write the image. Do not disconnect the medium or start another write operation while `dd` is running. If an error occurs, investigate the cause before retrying.

### Example: Milk-V Duo

This example writes the official Buildroot SDK SD card image for the **Milk-V Duo 64M RAM**.

Prepare the board, a microSD card large enough for the image, a card reader, and a power cable. To view boot logs, you can also prepare a compatible serial adapter. See the [official Milk-V instructions](https://milkv.io/docs/duo/getting-started/boot) for connection and boot requirements.

Follow the general procedure above to identify and unmount the SD card partitions. Run the wizard and select these entries by name.

| Item | Selection for this example |
| --- | --- |
| Device | Milk-V Duo |
| Hardware variant | 64M RAM |
| System configuration | Milk-V Duo Official buildroot SDK (64M RAM, SD card) |
| Image package | board-image/buildroot-sdk-milkv-duo |

The index checked for this guide includes version `2.0.1` of this image package. To use it, select that version by name when customizing versions.

After downloading and extracting the image, the wizard asks for the whole-disk path. Enter **the path to the entire SD card**, not a partition on it.

At the final confirmation, verify once more that the image is for the Duo 64M and the destination is the correct SD card. Then start writing.

Do not reuse this image selection for a Duo 256M, a Duo S, or a different storage medium.

### Check the installation

Verify that the wizard finished successfully with no write errors. Then run the following command on the host.

```bash
sync
```

Wait for `sync` to finish, then safely eject the medium using the host's disk management utility. Ruyi's `dd` procedure leaves both steps to you. The [image writing instructions](https://docs.revyos.dev/docs/Installation/licheepi4a/) also describe when to synchronize and unmount the medium before removing it.

For the Milk-V Duo example above, follow these steps.

1. Insert the SD card with the board powered off.

2. Connect power and start the board according to its instructions.

3. Watch the boot process. To verify a complete boot, check the boot log and login prompt over a serial connection or another officially supported interface.

A successful write means the host finished writing the image. To verify the installation, check that the device boots into the expected operating system.

## Flash an image with fastboot

### When to use this method and what you need

Use this method if the package index specifies a `fastboot` installation procedure for your device. Typically, you connect the board to the host and put it in flashing mode so it can accept commands.

Before you begin, verify the following points.

- You are using a USB data cable and the correct port.

- You have followed the instructions for your hardware revision to enter flashing mode.

- The version of `fastboot` on the host supports the selected device and image.

- The current user can access the device.

- You have backed up any data you want to keep on the device.

Button sequences, switch settings, and connections for entering flashing mode vary by device. Follow the instructions for your specific board.

To avoid flashing the wrong device, connect only the `fastboot` device you intend to flash.

### General procedure

1. **Prepare and connect the device.**

   - Configure USB permissions in advance. Follow the device vendor's instructions to enter flashing mode and connect to the host.

2. **Check that fastboot detects the target.**

   ```bash
   fastboot devices
   ```

   - Verify that the output lists the target device's identifier. Stop if the output is empty, you see a permission error, or you cannot identify the device. Resolve the problem before proceeding.

   - A device can appear in the output of `lsusb` even when `fastboot` cannot access it.

3. **Run the installation wizard and select a configuration.**

   ```bash
   ruyi device provision
   ```

   - Select the device, variant, and system configuration that match your hardware. If you customize versions, check that the system image and bootloader match.

4. **Confirm the download and review the planned operations.**

   - Wait for the wizard to prepare the images, then read the final list of operations. The device-specific procedure determines which partitions to write and whether to load images temporarily or reboot.

   - The `fastboot` example on this page does not require a host disk path.

5. **Confirm device detection.**

   - Once you confirm the operations, Ruyi checks the required tools and asks you to verify that `fastboot` detects the device.

   - At this point, you can run the following command again in another terminal.

     ```bash
     fastboot devices
     ```

   - Return to the wizard and proceed only after confirming that the target is accessible. If detection fails, exit and resolve connection or permission issues.

6. **Wait for all stages to finish.**

   - Ruyi runs `fastboot` to write the images. Keep the device powered on and connected over USB. Do not send flashing commands from another terminal during this process.

   - Some device procedures include a reboot or reconnection between stages.

### Example: LicheePi 4A

This example installs RevyOS on the onboard eMMC of a **LicheePi 4A with 16G RAM**.

Check the specifications of the system-on-module and the hardware revision of the carrier board. Prepare the host, a data cable, and a suitable power supply. To monitor the boot process, use a display or a serial connection.

Check the eMMC boot settings for your hardware revision. With the board powered off, hold down BOOT and connect the board to the host through the designated USB-C port to enter flashing mode. Switch settings vary by hardware revision. Consult [Sipeed's official flashing instructions](https://wiki.sipeed.com/hardware/en/lichee/th1520/lpi4a/4_burn_image.html) before connecting the board.

Run the following command on the host.

```bash
fastboot devices
```

Verify that the output identifies the board you just connected. Resolve any USB permission issues on the host before starting the wizard.

Run the wizard and select these entries by name.

| Item | Selection for this example |
| --- | --- |
| Device | Sipeed LicheePi 4A |
| Hardware variant | 16G RAM |
| System configuration | RevyOS for Sipeed LicheePi 4A (16G RAM) |
| System image package | board-image/revyos-sipeed-lpi4a |
| Matching bootloader | board-image/uboot-revyos-sipeed-lpi4a-16g |

Here, `16G RAM` refers to memory capacity. Check separately that the storage meets the image requirements.

The index checked for this guide lists version `0.20260504.0` of both packages for RevyOS release `20260504`. If you choose this release, select the matching versions of both packages. Do not mix a system image and U-Boot from different releases.

If the device previously ran an older RevyOS release, check the U-Boot environment variable requirements in the [official upgrade notes](https://docs.revyos.dev/docs/Installation/licheepi4a/) before you begin.

After confirming the download and the planned operations, check that `fastboot` still detects the device when prompted. Ruyi then performs the following steps in order.

1. Loads the matching U-Boot image into the device's RAM.

2. Reboots into that bootloader and waits briefly.

3. Writes U-Boot.

4. Writes the boot image.

5. Writes the root image.

Ruyi runs `fastboot` for each of these steps. Do not repeat them in another terminal.

### Check the installation

Verify that every stage completed successfully.

In this LicheePi 4A example, Ruyi does not automatically reboot the board into RevyOS. Once all writes succeed, follow the board instructions to power it off and back on. Before booting from eMMC, remove the SD card and verify the boot settings. See the [RevyOS boot instructions](https://docs.revyos.dev/docs/Installation/licheepi4a/).

Watch the boot process on a display or over a serial connection. Verify that you can boot into RevyOS and log in.

If the device disappears from the `fastboot` device list after a reboot, it may have switched modes normally or lost its connection. Verify that it boots into the expected operating system.

If any step fails, save the error message, check the connection, identify the failed stage, and follow [Troubleshooting and getting help](./troubleshooting.md#install-an-operating-system-on-a-device).

## Troubleshooting

| Symptom | What to check first |
| --- | --- |
| Device missing | Check that the index is up to date and verify the device name and model. Do not substitute a similar model. |
| No image available | Check the hardware variant and whether the configuration provides only further instructions. |
| SD card or block device undetected | Check the medium, card reader, connection, and whether the host lists the block device. |
| Insufficient permissions | Check the current user's access to the target, the `sudo` configuration, and the exact command that failed. |
| `fastboot` cannot find the device | Check the board's mode, USB port, data cable, and access permissions. |
| USB connection problem | Check the data cable, power supply, port, and whether a mode change is part of the procedure. |
| Flashing interrupted | Identify the failed stage and check for power loss, disconnection, or tool errors. |
| Flashing finishes but the device fails to boot | Check image compatibility, boot medium, boot settings, and where the boot log stops. |

If the device or image is still missing after you refresh the index and verify the model and hardware variant, the Ruyi package index may lack those resources. [Open an issue in packages-index](https://github.com/ruyisdk/packages-index/issues) with the device model and required image so maintainers can add them. You can also [submit a pull request to packages-index](https://github.com/ruyisdk/packages-index/pulls) with the device or image information.

For other issues, see [Troubleshooting and getting help](./troubleshooting.md).

## Next steps

Once the device boots successfully, choose the next step for your task.

- See [Set up a development environment](./dev-env.md) to prepare your toolchain and development environment.

- See [Manage packages](./manage.md) to obtain other development resources.

- See [Configuration and maintenance](./maintenance.md) to manage local image data and caches.

# How to Test the Competition System

## Why test

The contest runs on Maratona Linux 24.04, based on Ubuntu 24.04. Every team computer boots it from a USB drive.

Test the system before the contest. You will:

- Learn the editors and the tools of the contest environment.
- Find hardware problems while there is time to fix them. Examples: Secure Boot, a disk that Windows left locked, a wifi card without driver.

## What you get

The practice image boots the same environment as the contest, with one difference: the practice image has free access to the internet. On contest day, the firewall allows only the contest systems.

## Download the practice image

Download the file from this link:

https://files.mdp.naquadah.com.br/mlbootimages/26icpclatamtest-935dda16.img.gz

The file has about 205 MB. It writes 400 MB to the USB drive.

The image is already configured for the practice site. You do not edit any file after you write it. The only optional step is the wifi configuration below.

## Write the USB drive

You need a USB drive of 1 GB or more. The procedure erases all data on the drive.

**With Etcher (Windows, macOS, Linux):**

1. Download and install [Etcher](https://etcher.balena.io/).
2. Select the `.img.gz` file. Etcher accepts the compressed file.
3. Select the USB drive.
4. Click Flash.

**With the command line (Linux, macOS):**

```
zcat 26icpclatamtest-935dda16.img.gz | sudo dd of=/dev/sdX bs=4M status=progress oflag=sync
```

Replace `/dev/sdX` with your USB drive. Check the device name two times. A wrong device name destroys a disk.

## Configure the wifi network

At home, wifi is the usual connection. A wired connection also works and needs no configuration.

Note: the boot reads the wifi configuration from the USB drive. Do this step before you boot.

1. Plug the USB drive into any computer. The drive shows one partition. Windows, macOS and Linux can open it.
2. Open the file `wifi.conf` in the root of the drive with a text editor.
3. Add one line for each wifi network. Put a TAB between the fields:

```
my-home-network	my-password
hidden-network	password123	hidden
```

Rules for the file:

- The separator is a TAB, not spaces.
- The network must use WPA2 or WPA3 with a shared password. The password has 8 to 63 characters.
- Networks with individual login, such as eduroam, do not work.
- For a hidden network, write `hidden` in the third field.
- A phone hotspot is a normal wifi network. Put its name and password in the file. You do not need USB tethering.

The full format is in [[The ICPC Latam/Maratona Linux#Wireless network on the USB drive (optional)]].

## Boot the practice image

1. Shut down the computer completely. On Windows, hold Shift and click Shut down, or run `shutdown /s /t 0` in a command prompt. Without a full shutdown, the disk stays locked and Maratona Linux cannot use it.
2. Plug the USB drive into the computer.
3. Turn the computer on and open the firmware boot menu. The key is usually F12, F9 or Esc, pressed right after power on.
4. Select the USB drive.
5. In the GRUB menu, select the first option. The menu selects it after a few seconds.
6. Wait. The system finds a local disk, downloads the rest of the environment and opens the contest desktop. The first boot takes some minutes.

You can remove the USB drive when the screen says so. This happens early in the boot.

If the boot stops on a red screen, read it. Each screen says what the system found and what to do.

## Requirements

- A computer with UEFI and Secure Boot disabled in the firmware setup.
- 8 GB of RAM. 16 GB is better.
- One partition with 30 GB free, in `ext4` or `ntfs` format. The system uses it as cache and as persistent home. The system does not change other data on the disk. See [[Disk requirements]].
- A wifi network with WPA2 or WPA3 and a shared password, or a wired network. Both need access to the internet.
- Real hardware. The system does not boot in a virtual machine.

## Notes

- The practice image has free internet access. The contest image does not.
- The local disk keeps the cache and the home directory. The second boot is faster. Your files survive a reboot. The GRUB menu has an option to clean the home directory.
- The USB drive updates itself when the organization publishes a new boot version. You do not need to write it again.
- If the boot fails, write the USB drive again and test on another computer.

## See also

- [[The ICPC Latam/Maratona Linux]]
- [[FAQ]]
- [[The features of Maratona Linux 24.04]]

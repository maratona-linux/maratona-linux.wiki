The use of Maratona Linux is mandatory in all locations in Brazil. The system boots over the network and has mechanisms that try to ensure the same conditions for all teams.

## How it works, in one paragraph

Machines boot from a small USB drive. The drive downloads the operating system from the contest server on every boot, so every site always runs the same, up-to-date environment — there is nothing to install on the machines and nothing to update by hand. Each site gets two web pages to manage its machines: the `configureitor` (settings that apply to every machine of the site) and the `hotconfig` (live view and commands during the contest). The links, with the access tokens included, are sent by email to the person responsible for the site's systems.

## Installation

Maratona Linux only works on bare metal — virtualized use is not supported.

### Requirements

- A computer with UEFI support and **Secure Boot disabled** in the firmware setup.
- At least one partition with a minimum of **30 GB** free (`ext4` or `ntfs`). The system uses it as cache and for the persistent home. At the start of the contest, the home of each team needs **10 GB** free. See [[Disk requirements]].
- A wired network connection with DHCP. (Wireless is possible as a fallback — see below — but the cable is strongly recommended.)

### Generating the Maratona Linux USB drive

Open the `configureitor` page (link sent by email) and scroll to **Boot USB drive for this room**:

![configureitor — the boot USB drive section](img/configureitor-usb.png)

There are two ways to prepare a drive:

1. **Generic image + configuration file** — download the *USB drive image* (the same for every site) and write it to the drive; then copy the downloaded `nutellaboot.conf` (already filled in with your site's id and key) into the drive. The drive is a plain FAT partition, readable and editable on Windows, macOS and Linux.
2. **Ready-made image** — download the image already configured for your site and just write it. Nothing to copy afterwards; it only works for your site.

To write the image use [Etcher](https://etcher.balena.io/) (it writes the image without modifying it), or `dd` on Linux/macOS if you are comfortable with it — the exact command, with the right file name, is shown on the page.

All data on the USB drive is lost when the image is written.

### Wireless network on the USB drive (optional)

Sites that cannot run a cable to every machine can put their wifi networks on the drive. Open the drive on any computer and edit the file `wifi.conf` — one network per line, with a **TAB** between the fields:

```
network-name	password
hidden-network	password123	hidden
```

- The separator must be a TAB, not spaces (network names may contain spaces).
- The network must be **WPA2 or WPA3 with a shared password (PSK)** — the kind where everyone types the same password. Networks with individual login (802.1X / "enterprise", such as **eduroam**) do **not** work.
- WPA passwords have 8 to 63 characters. If the length is wrong, the boot screen warns you and skips that network.
- A hidden network needs the word `hidden` in the third field.
- Editing the file on Windows is safe — line endings and stray spaces are cleaned up at boot.

The machine still tries the cable first when one is connected; without a cable it goes straight to wifi. The same file also configures the wireless of the running system, so wifi works both for booting **and** for the whole contest. If the connection fails, the boot screen explains why (wrong password, network not found, etc.) — it even shows the password length and a short fingerprint so you can check what was typed without exposing it.

Things to keep in mind when planning wifi:

- **The file is read at boot.** Write `wifi.conf` before the machines are started; a network added afterwards only takes effect on the next boot. For that reason, **keep an emergency network in the file at all times**: if something goes wrong during the contest, you just start an access point with that name and password — no USB drive rewriting, no reboot marathon.
- **Use good access points.** A contest room means many simultaneous clients; consumer-grade equipment saturates and every machine suffers unwanted latency.
- **Phone hotspots have low client limits**, even on expensive phones. If tethering is your backup plan, count on **one phone for every 5 to 8 machines** and check what your model's specification says about the limit.

A cable is still the recommended setup for contest rooms: it is faster and one less thing to fail. Treat wifi as the backup.

### Before starting the machines

Open the `configureitor` and review the settings that apply to every machine of your site — default keyboard layout, time zone, screen language:

![configureitor — image settings](img/configureitor-overview.png)

- Set the correct **time zone** for your site.
- Choose the **keyboard layouts** — the first one in the list is the default. Most sites use their regional layout; the American (US) layout matches what finalists find at the World Finals.
- Fields marked *"Set by the contest organization"* are fixed for everyone and cannot be changed by the site.

Settings take effect on the next boot of each machine.

### Starting a machine

- Turn the computer off completely. If it has Windows, shut it down while holding *Shift* so Windows performs a full shutdown — otherwise the disk stays locked and Maratona Linux cannot use it.
- Turn it on and boot from the USB drive (usually F12 or F9 opens the firmware boot menu).
- The Maratona Linux GRUB menu appears. Choose the first option — it is selected automatically after a few seconds:

![GRUB menu](img/grub-menu.png)

- The system finds a local disk, downloads the rest of the environment and boots into the contest desktop.
- **The USB drive can be removed as soon as the screen says so** ("YOU CAN REMOVE THE USB DRIVE NOW") — early in the boot. One drive can start the whole room, machine after machine.

### Booting over the network (PXE), without a USB drive

If your site boots its machines over the network with iPXE, you do not need USB drives. Your network boot server gives three files to each machine: the kernel (`vmlinuz`), the initrd (`initrd.img`) and the `nutellaboot.conf` file of your site.

To prepare the network boot server:

1. Download `nutellaboot.conf` from the `configureitor` page. It is the same file that you copy to a USB drive.
2. Open the file in a text editor. Find the line `NB_BOOT_KEY`. The text between the quotes is the key of your site.
3. Download the kernel and the initrd. Replace `<site>` with the id of your site and `<key>` with the key of your site:

   ```
   curl -fO -H "X-NB-Boot-Key: <key>" https://nutellaboot.mdp.naquadah.com.br/boot/v3/<site>/usbfile/vmlinuz
   curl -fO -H "X-NB-Boot-Key: <key>" https://nutellaboot.mdp.naquadah.com.br/boot/v3/<site>/usbfile/initrd.img
   ```

4. Put `vmlinuz`, `initrd.img` and `nutellaboot.conf` on your network boot server.
5. Use this iPXE script:

   ```
   #!ipxe
   dhcp
   kernel vmlinuz boot=nutellaboot noresume pcie_aspm=off net.ifnames=0 persistenthome=y
   initrd initrd.img
   initrd nutellaboot.conf /nutellaboot.conf
   boot
   ```

The last `initrd` line must have the second name, `/nutellaboot.conf`. This name tells iPXE to put the file inside the initrd. If the name is not there, the machine cannot find the file. It stops at the `NO CONF` screen and restarts.

The script works in UEFI mode and in BIOS mode. You do not need `initrd=` on the `kernel` line. Use a recent version of iPXE: an old version cannot give a name to an initrd file.

When the machine boots over the network, it does not look for a USB drive. The boot screen says "configuration read from the network boot loader".

The USB drive menu has more options. To use them over the network, change the `kernel` line:

| Option | Change to the `kernel` line |
|---|---|
| Clean the home directory | add `cleanhome=y` |
| Live mode (no persistent home) | replace `persistenthome=y` with `persistenthome=n` |
| Remove NutellaBoot from the computer (asks for `YES`) | replace `persistenthome=y` with `factoryreset=y` |
| Install on the whole disk (this erases the disk) | add `nb3install=disco` |
| Install next to Windows or Linux (UEFI only) | add `nb3install=lado` |

Put the two install options in a separate entry of your iPXE menu. Do not put them in the default entry. Before the computer changes the disk, it asks for `YES`. After the installation, the computer starts from its disk only if the disk comes before the network in the boot order. In UEFI mode, the installer puts its boot entry first. In BIOS mode, change the boot order in the firmware setup. For more information, refer to [Installing on the disk of the computer, without a USB drive](#installing-on-the-disk-of-the-computer-without-a-usb-drive).

Other network boot loaders also work if they can load two initrd files. Put `nutellaboot.conf` in an archive and load the archive as the second initrd:

```
echo nutellaboot.conf | cpio -o -H newc > nutellaboot.cpio
```

Keep these points in mind:

- **Keep the files up to date.** A USB drive updates itself when the contest organization publishes a new version. A network boot server does not. When the boot screen shows "the network boot files are out of date", download `vmlinuz` and `initrd.img` again.
- **Protect the key.** `nutellaboot.conf` contains the key of your site. Keep the file only on the network boot server of the contest rooms. Do not put it on a public web server.
- If the organization changes the key of your site, download `nutellaboot.conf` again.

### Installing on the disk of the computer, without a USB drive

You can install the boot files of Maratona Linux on the disk of a computer. After the installation, the computer starts from its disk, without a USB drive. On each start, the computer still gets the system from the contest server. The installation is optional.

**Get the installer USB drive**

1. Open the `configureitor` page and go to **Boot USB drive for this room**.
2. Find the line **installer USB drive** and click **Generate**. When the image is ready, click **Download**.
3. Write the image to a USB drive, as you do for the normal drive.

The installer USB drive is the USB drive of your site with two more entries in the boot menu. The default entry is the normal start. The installation starts only when you select one of the two entries:

| Menu entry | What it does |
|---|---|
| **INSTALAR no disco inteiro** (install on the whole disk, ERASES IT) | Erases the whole disk. The disk gets a boot partition (400 MB), a system partition (`ext4`) and a swap partition (4 GB). You can use it in UEFI mode and in BIOS mode. |
| **INSTALAR ao lado do Windows ou Linux** (install next to Windows or Linux, UEFI) | Does not change the partitions. You can use it only in UEFI mode. The boot loader goes to the EFI partition. The system uses 30 GB of free space on an `ext4` or `ntfs` partition. If the computer has the two types, the installer uses the `ext4` partition. The boot menu shows Maratona Linux, Windows and the other Linux systems. The `configureitor` sets which system starts by default. |

The boot menu of the installer USB drive has the two install entries after the normal entries:

![Boot menu of the installer USB drive](img/grub-menu-installer.png)

**Install a computer**

1. Start the computer from the installer USB drive. In the boot menu, select the installation entry.
2. The computer connects to the network and gets the files of your site from the contest server. If the server must prepare the files first, the screen tells you to wait.
3. The screen shows the disk and the changes. Make sure that this is the correct disk.
4. Type `YES` and push Enter to install. Type `NO` to cancel. If nobody answers in 10 minutes, the computer makes no change and restarts.
5. The download starts after `YES`. You can go to the next computer.
6. When the installation is complete, the screen shows `DONE` and the computer restarts. The `DONE` screen also tells which system the boot menu starts and after how many seconds. Remove the USB drive.
7. The first start from the disk always starts Maratona Linux. It downloads the system, as the first start from a USB drive does.

The installer selects an internal disk. It selects an SSD or NVMe disk before a hard disk. It never selects a USB disk, a removable disk or the USB drive that started the computer. If the computer has two disks of the same type, the `CHOOSE` screen shows the two disks. Type the name of the disk (for example, `sda`), and then type `YES`.

For the whole disk, you can also set options. Push `e` in the boot menu and add the option at the end of the `linux` line:

| Option | What it does |
|---|---|
| `nb3disk=sda` | Installs on the disk `sda`. |
| `nb3swap=8` | Makes a swap partition of 8 GB. The default is 4 GB. |
| `nb3swap=0` | Makes no swap partition. |

**The boot menu of an installed computer**

A computer with only Maratona Linux (installed on the whole disk) shows Maratona Linux and the entry **opções avançadas (advanced options)**:

![Boot menu of a computer with only Maratona Linux](img/grub-menu-whole-disk.png)

A computer with other systems (installed next to Windows or Linux) shows Maratona Linux first. Then the menu shows one entry for Windows, one entry for each Linux system and the entry **opções avançadas (advanced options)**. To start another system, select it in the menu:

![Boot menu of a computer with Maratona Linux, Windows and Ubuntu](img/grub-menu-next-to-windows.png)

The entry **opções avançadas (advanced options)** has the options to clean the home directory and to start in live mode:

![The advanced options of the boot menu](img/grub-menu-advanced.png)

The boot menu of an installed computer has no entry to remove NutellaBoot. A student can select that entry by accident. To remove NutellaBoot, use the USB drive of your site (refer to "After the installation").

In the `configureitor`, the line **Boot menu of a computer installed on the disk** opens two fields:

| Field | Values |
|---|---|
| What the boot menu starts by itself | **Maratona Linux** (the default): each start goes to Maratona Linux. **The last system chosen in the menu**: for a shared lab. After a person selects Maratona Linux, each restart goes back to Maratona Linux, also a restart from the contest console. After a person selects Windows, the computer starts Windows again. **The other system (Windows or Linux)**: the computer starts Windows, or the first Linux system if there is no Windows. Maratona Linux starts only when a person selects it. A restart from the contest console and the automatic update also go to the other system. Do not use this value during a contest. |
| Boot menu time | **10**, **30** or **60 seconds** (the default is 10 seconds). **Wait for a choice (no countdown)**: the computer stops at the menu on each start, also after a restart from the contest console. A person must select the system. |

- A change in the `configureitor` goes to the computer when it starts Maratona Linux. The boot menu uses the change on the next start.
- On a computer installed on the whole disk, only the time applies. The computer has only Maratona Linux.
- The USB drive of your site does not change. Its menu starts Maratona Linux after 10 seconds.
- A computer installed before December 2026 keeps its old boot menu. This menu has the entry to remove NutellaBoot, and the two fields do not apply to it. To get the new menu on a computer next to another system, use the installer again with **INSTALAR ao lado do Windows ou Linux**. This erases nothing.

**After the installation**

- The disk updates itself, as a USB drive does. When the contest organization publishes new boot files, the computer writes them to its disk and restarts one time.
- On the whole disk, the installer also removes the firmware boot entries of the systems that were on that disk. The boot entries of other disks do not change.
- To remove NutellaBoot, start the computer from the USB drive of your site and select **Remover o NutellaBoot deste computador** in the boot menu:
  - The `REMOVE?` screen shows the folders, the boot files and the firmware boot entry that the computer removes.
  - Type `YES` and push Enter to remove. Type `NO` to cancel. If nobody answers in 10 minutes, the computer makes no change and restarts.
  - Next to another system: the computer removes the firmware boot entry, the boot files and the downloaded system. Remove the USB drive when the `REMOVED` screen tells you. The other system becomes the default system again.
  - On the whole disk: the computer removes the downloaded system and keeps the boot partition. The next start downloads the system again.
  - On the whole disk, in UEFI mode, the USB drive can show the boot menu of the disk. That menu has no entry to remove NutellaBoot. This occurs when the firmware finds the disk before the USB drive. The installer USB drive has the same problem on these computers.

**Problems that can occur**

- **Secure Boot:** the boot loader is not signed. Disable Secure Boot in the firmware setup, as for the USB drive. If somebody enables Secure Boot again, the firmware starts Windows and skips Maratona Linux.
- **BitLocker:** when the boot files change, Windows asks for the BitLocker recovery key on its next start. Keep the key available.
- **Windows updates:** an update of Windows, or of the GRUB of Ubuntu or Debian, can put the other system first in the firmware boot order. Use the installer again with **INSTALAR ao lado do Windows ou Linux**. This erases nothing.
- **Next to Windows:** disable Fast Startup in Windows. The partition that keeps the system must not use BitLocker.
- **Next to Linux:** the installer cannot keep the system on a `btrfs` partition (the Fedora default), on LUKS or on XFS. On these computers, install on the whole disk.
- **A USB drive that updates itself does not get the installer entries.** The automatic update changes only the kernel and the initrd. To install, use the installer USB drive.
- **Network boot:** a site that boots over the network can install without a USB drive. Refer to the table in [Booting over the network (PXE), without a USB drive](#booting-over-the-network-pxe-without-a-usb-drive).

### Deploying to multiple lab machines

A room with many computers would download many copies of the same system. To avoid that, one machine can serve the image to the others on the local network:

- In the `configureitor`, set **Seed the image (P2P)** to *Yes*:

![configureitor — seed the image](img/configureitor-seed.png)

- Boot one machine and let it download everything. It then stops at a **SEEDING** screen and holds its own boot there, serving the image to the room, with a live report (requests answered, machines served, data sent). This is by design: seeding only works while the machine is still booting — once the contest system is up, its firewall blocks the other machines.
- Boot the others: they download most of the system from the seeding machines. The first ones to finish also become seeders and hold at the same screen, up to the **Seeder limit** configured in the `configureitor` (4 by default) — machines past the limit just boot normally.
- To release a seeding machine so it finishes booting, either press **ENTER** on it, or remove it from the seeders list at the bottom of the `configureitor` page — it notices within a minute and continues on its own:

![configureitor — seeders list](img/configureitor-seeders.png)

- When the deployment is done, set the option back to *No* and release the remaining seeders. Seeds that go away expire from the list by themselves after a few minutes — no manual cleanup is needed.

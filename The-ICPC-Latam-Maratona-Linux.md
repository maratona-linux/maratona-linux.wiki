The use of Maratona Linux is mandatory in all locations in Brazil. The system boots over the network and has mechanisms that try to ensure the same conditions for all teams.

## How it works, in one paragraph

Machines boot from a small USB drive. The drive downloads the operating system from the contest server on every boot, so every site always runs the same, up-to-date environment — there is nothing to install on the machines and nothing to update by hand. Each site gets two web pages to manage its machines: the `configureitor` (settings that apply to every machine of the site) and the `hotconfig` (live view and commands during the contest). The links, with the access tokens included, are sent by email to the person responsible for the site's systems.

## Installation

Maratona Linux only works on bare metal — virtualized use is not supported.

### Requirements

- A computer with UEFI support and **Secure Boot disabled** in the firmware setup.
- At least one partition with a minimum of **25 GB** free (`ext4` or `ntfs`). The system uses it as cache and for the persistent home.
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
| Remove NutellaBoot from the computer | replace `persistenthome=y` with `factoryreset=y` |

Other network boot loaders also work if they can load two initrd files. Put `nutellaboot.conf` in an archive and load the archive as the second initrd:

```
echo nutellaboot.conf | cpio -o -H newc > nutellaboot.cpio
```

Keep these points in mind:

- **Keep the files up to date.** A USB drive updates itself when the contest organization publishes a new version. A network boot server does not. When the boot screen shows "the network boot files are out of date", download `vmlinuz` and `initrd.img` again.
- **Protect the key.** `nutellaboot.conf` contains the key of your site. Keep the file only on the network boot server of the contest rooms. Do not put it on a public web server.
- If the organization changes the key of your site, download `nutellaboot.conf` again.

### Deploying to multiple lab machines

A room with many computers would download many copies of the same system. To avoid that, one machine can serve the image to the others on the local network:

- In the `configureitor`, set **Seed the image (P2P)** to *Yes*:

![configureitor — seed the image](img/configureitor-seed.png)

- Boot one machine and let it download everything. It then stops at a **SEEDING** screen and holds its own boot there, serving the image to the room, with a live report (requests answered, machines served, data sent). This is by design: seeding only works while the machine is still booting — once the contest system is up, its firewall blocks the other machines.
- Boot the others: they download most of the system from the seeding machines. The first ones to finish also become seeders and hold at the same screen, up to the **Seeder limit** configured in the `configureitor` (4 by default) — machines past the limit just boot normally.
- To release a seeding machine so it finishes booting, either press **ENTER** on it, or remove it from the seeders list at the bottom of the `configureitor` page — it notices within a minute and continues on its own:

![configureitor — seeders list](img/configureitor-seeders.png)

- When the deployment is done, set the option back to *No* and release the remaining seeders. Seeds that go away expire from the list by themselves after a few minutes — no manual cleanup is needed.

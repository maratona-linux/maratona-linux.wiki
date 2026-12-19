# Booting and USB drives

## Can the USB drive with Maratona Linux be removed from the computer?

Yes. After the kernel messages start appearing, the USB drive can be safely removed from the computer.

Keep the drive close to the machine, though. A reboot needs the drive again, and a reboot is the fix for some problems during the contest. There have been cases where a reboot was delayed because the drive was in another room.

## How Many USB Drives with Maratona Linux Should Be Prepared?

While it's possible to boot all the machines in a lab with just **1** USB drive, it is strongly recommended to have at least 1 USB drive for each computer. Additionally, ensure that the computers are configured to boot primarily from the USB drive.

### Benefits of Multiple USB Drives

- **Faster Setup**:
  - The more USB drives you have and the larger your team, the faster the lab will be set up.
  
- **Reduced Volunteer Stress**:
  - Having multiple USB drives and setting up computers to boot from USB first can significantly reduce the stress on the volunteer team, especially in situations like a power outage.

### Example Setup

- **Internal Tests**:
  - In internal tests, we used 6 USB drives to boot 80 computers with a team of 6 people (1 USB drive per person).

By ensuring that each computer has a dedicated USB drive and is configured to boot from it first, the boot process is streamlined, and you can minimize downtime and logistical challenges during the competition.

Count drives for the spare machines too, and label them.

## Do we need USB drives at all? Can we boot from the network?

Yes, PXE works. A site can serve the boot files from a single USB drive running a live Linux as a proxyDHCP server, so every lab machine only needs to be set to network boot. The lab's own DHCP server keeps handing out addresses.

## Does the machine need the internet after it has booted once?

Yes. Every boot contacts the server, even when the system is already cached on the disk. Without internet the machines don't boot. See "The venue lost internet" below.

## How does SEED mode work?

SEED lets one machine share the system with the others over the lab network, so only one machine downloads the large file from the server.

1. Boot one machine all the way to the desktop. This first machine downloads the full system from the server.
2. In configureitor, turn on the seed option (near the end of the page) and reboot that machine. It stays on a text screen saying it is seeding.
3. Boot the other machines. They need to be on the same subnet as the seed.

SEED only works once that first download has finished. If the site can't count on a stable connection long enough for it, prepare the seed machines offsite, on a network where the download completes, and bring them to the lab. The site systems manager is responsible for making sure a seed is available one way or the other.

Even with SEED, ask for a DHCP lease of at least 2 hours.

## Is it possible to run Maratona Linux in a Virtual Machine?

**No**. Since 2019, all machines must be booted on bare metal, primarily for security reasons.

# Requirements

## What are the requirements to run Maratona Linux?

- A computer with **UEFI** or **BIOS** (legacy on some BIOS) boot support
- *Secure Boot* option must be **disabled**
- Minimum of 8GB RAM
- Minimum of 30 GB free disk space, and 10 GB free in the home at the start of the contest (see [[Disk requirements]])
- Wired network connection, or a wifi network with WPA2 or WPA3 and a shared password (see the wifi questions below)
- Access to IPv4 internet, either through a **public IP** or **NAT**
- The **BIOS date and time** set correctly (see "The machine gets an IP but says there is no connection" below)
- **DHCP** on the network (no static IPs), with a lease of at least 2 hours

8GB is the minimum, not a comfortable amount. VS Code slows down noticeably on 8GB machines with ten or more files open.

## Can the monitor be connected to any video output?

Use the integrated graphics output. If the machine has an Nvidia card, don't connect the monitor to it. If the machine has no integrated output at all, tell the organizers before the contest.

## Can contestant machines have two monitors?

No. Each machine must have exactly one monitor. A laptop with an external monitor counts as two, even in mirror mode, unless the laptop screen is turned off. Machines with more than one monitor are flagged by the monitoring.

## Which peripherals are allowed?

A keyboard and a mouse. Bluetooth peripherals are not allowed. Any other USB device, or an extra network device, is flagged by the monitoring. That includes a phone plugged in to charge, even on a spare machine with no team.

## Do staff computers need Maratona Linux?

No. Staff and judges who use MOJ to manage the contest can do it from any browser on any operating system. Only contestant machines run Maratona Linux.

# Network

## What does the network need to provide?

- DHCP, with no static addresses. To keep addresses fixed, use DHCP reservations by MAC address.
- A lease of at least 2 hours (see the next question).
- Exactly one DHCP server.
- DNS resolution and outbound HTTP, HTTPS and NTP access to the hosts listed in [[What the local site must provide]].

No firewall rules are needed on the machines themselves; Maratona Linux has its own firewall. The host list is for sites whose network restricts outbound traffic.

## How long should the DHCP lease be?

At least 2 hours, and more on a slow link. The download is about 5.4GB:

| Link speed | Download time |
|---|---|
| 1 MB/s (8 Mbit/s) | about 90 min |
| 1.5 MB/s (12 Mbit/s) | about 60 min |
| 5 MB/s (40 Mbit/s) | about 18 min |

If the lease runs out partway through, the download fails. With SEED, only the first machine downloads from the server, but it still needs the lease to outlast its download.

## The download fails partway with "failed to resolve the hostname" or timeouts.

Most likely the DHCP lease ran out during the download. The typical sign is that the first machine worked and later ones fail. Raise the lease time, then let one machine finish and seed the rest.

## Machines boot, reach the desktop, and then lose connection, a different set each time.

There are probably two DHCP servers on the network: machines that get an address from the wrong one have no route out. Turn one off.

## The machine gets an IP but says there is no connection.

Check the BIOS date and time. A badly wrong clock produces exactly this: the boot log shows a lease, then "no connection over the wired network" in a loop. Set the clock in the BIOS, or boot an operating system that sets the time, and try again.

## The network icon shows a "?". Is something wrong?

No. Ubuntu checks connectivity against its own servers, and the firewall blocks them. If the browser loads the contest site, the network is fine.

## Can we install in one lab and move the machines to another network?

Yes. IP addresses can change. The machines only need DHCP and a route to the servers.

## The venue lost internet. What now?

Tell your RCD and the organizers at once. Then:

1. Set up a Linux laptop as DHCP server and NAT gateway for the lab, with a phone or a 4G/5G router as its uplink.
2. Make sure it is the only DHCP server on the lab network.
3. Give it a long lease.
4. Boot one machine and seed the rest from it, so the slow uplink carries one download.

There have been cases where a whole campus lost its connection shortly before the contest. A gateway like this lets a site keep its machines running until the link comes back. It takes longer to set up under pressure than you'd expect, so try it once before the contest.

# Wifi

## Can the machines boot and run the contest over wifi?

Yes. Since 2026 the boot USB drive accepts a `wifi.conf` file with the site's wireless networks, and the same configuration keeps the machines connected for the whole contest. See [[The ICPC Latam/Maratona Linux]] for the file format.

A wired connection is still the recommended setup: it is faster and one less thing to fail. Treat wifi as the backup plan.

## Can a team test the system at home before the contest?

Yes. The organization publishes a practice image. It boots the same environment as the contest, with free internet access. Write it to a USB drive, put your home wifi network in `wifi.conf` and boot. The steps are in [[How to Test the Competition System]].

## Does eduroam (or any wifi with individual login) work?

**No.** The network must be WPA2 or WPA3 with a **shared password (PSK)**. This is the kind of network where everyone types the same password. Networks with individual authentication (802.1X / "enterprise", such as eduroam) are not supported.

## Can I add or fix a wifi network after the machines are already running?

No. The `wifi.conf` file is read from the USB drive **at boot**, so changes only take effect on the next boot of each machine.

Because of that, keep an **emergency network** in the file at all times, even if you do not plan to use wifi. If the wired network fails during the contest, you just start an access point with that name and password and the machines can reconnect without rewriting any USB drive.

## How many machines can share a phone hotspot?

Phones have a low limit of tethered clients, even expensive models. If tethering is your backup plan, count on **one phone for every 5 to 8 machines**, and check the phone's specification for the actual limit.

## The wifi says the password is wrong, but the password is correct.

The boot screen shows, for each configured network, the **length** of the password and a short **fingerprint** of it. Compare those with what you expect: a stray space or a wrong character changes the fingerprint, and a wrong length is flagged directly. This lets you check what was actually typed on the drive without exposing the password on screen.

If the numbers match and the network still refuses, check that the network really is WPA2/WPA3 with a shared password (see the eduroam question above) and that the access point is not limiting the number of clients.

## How do I prepare all machines between the warmup and the contest?

Use the **pre-contest** button in the `hotconfig`: in one action it cleans the home directories, locks the screens and resets the editor-usage counters of the selected machines. See [[What to do after the warmup?]] for the full procedure.

# Storage

## Does Maratona Linux modify the already installed system on the computer?

No. Maratona Linux does not modify any files of the already installed system on the computer. The computer's disk is only used for a fast cache (faster than USB drive and internet) of the file system.

## The University computer only has Windows installed. Can Maratona Linux still be used?

Yes. Maratona Linux looks for a partition with at least 30 GB of free space. It keeps the system files and the home of the team in a folder on that partition, and it does not change the other files. On a Windows partition, the home uses the free space of Windows: keep at least 10 GB free at the start of the contest. See [[Disk requirements]].

## Maratona Linux fails to start and informs that Windows was not shut down properly.

Windows 10 has a *fast boot* feature that never actually shuts down Windows, but instead hibernates the system. When it hibernates, the file system is in a state that cannot be modified, and for that reason, Windows must be shutdown completely.

To shut down Windows completely, follow these steps:
- Start the computer in Windows
- Open a Command Prompt in Administrator mode
- Execute the following command:
```
shutdown /s /f /t 0
```

For more information, visit: [link to website](https://www.isumsoft.com/windows-10/2-ways-to-perform-a-full-shutdown.html)

### Disabling Windows Hibernate Mode
- Start the computer in Windows
- Open a Command Prompt in Administrator mode
- Execute the following command:
```
powercfg.exe /hibernate off
```

Refer to Microsoft's guidance on: [Disabling and Re-enabling Hibernation](https://learn.microsoft.com/en-us/troubleshoot/windows-client/deployment/disable-and-re-enable-hibernation)


## The lab runs freeze or re-imaging software. Is that a problem?

Yes. Software that restores the disk on reboot or on a schedule (Deep Freeze and similar) can erase the cached system overnight. There have been cases where a lab's install was erased the night before the warm-up. Ask IT to disable it on the contest machines from setup until the end of the contest. Booting from USB or PXE still works, but every machine will download the system again.

## All the machines started downloading the whole system again.

Stop, let one machine finish, and seed the rest from it. Then report it to the organizers: a machine with the system cached shouldn't need a full download. Possible causes include the disk being re-imaged (see the previous question) or the cached copy failing its check.

## The install fails with "MD5 does not match".

The screen says nothing on the disk was changed. Retry once. If it fails the same way on several machines, report it to the organizers at once with a photo of the screen; it may be a problem on the server side.

# Contest day

## How do I link the teams to the machines with a phone?

1. Lock the machines. A locked machine with no team shows a short code (for example `V26A`) and a QR code on the lock screen.
2. On the staff computer, open hotconfig and click **Phone**. Scan the QR code on the screen with the phone. The phone opens hotconfig in the **Link teams** mode.
3. On the phone, tap **Scan the machine QR code** and point the camera at the lock screen. If the camera does not work, type the code.
4. Select the team. The seat comes from the team list. Tap **Link to** and the code.

The lock screen shows the team name after a few seconds. If the name does not show, it shows the next time that the screen locks.

The QR code of the **Phone** button contains the site key. Show it only to the staff. Do not show it on the projector. The QR code on the lock screen does not contain a key.

## Can the lock screen show no code?

Yes. In configureitor, the field **Machine code on the lock screen** has three options:

- **Automatic** (the default): the code shows only when the site has a team list.
- **Always**: the code shows also when the site has no team list. On the phone, you type the team name.
- **Never**: the lock screen shows no code and no QR code. A machine with no team shows a generic screen.

## A compile fails with "No space left on device".

Reboot the machine: that frees the space. If it happens again, move the team to a spare and report it to the organizers, leaving the affected machine on if you can so it can be examined.

## A machine had a hardware failure during the contest.

Move the team to a spare. Spares should be booted on the contest network that morning, with the BIOS clock checked. There have been cases where spares that hadn't been booted beforehand couldn't connect when they were needed.

# Contestant environment

## Can a team test the system at home before the contest?

Yes. The organization publishes a practice image. It boots the same environment as the contest, with free internet access. Write it to a USB drive, put your home wifi network in `wifi.conf` and boot. The steps are in [[How to Test the Competition System]].

## Does VS Code have Copilot or an AI chat?

No. The AI features of VS Code are off. VS Code opens without the "Sign in" window of Copilot, without the chat and without the empty side bar on the right. VS Code still asks if you trust the authors of a folder.

A machine gets these settings when it boots. Then they go into the home when the home is cleaned. A home that was not cleaned after that boot does not have them yet. Use **Clean home** or **Pre-contest** in the `hotconfig`.

## A program asks to create or unlock a keyring.

The home of the contestant has a keyring with no password. It is never locked, so programs that save a password, such as VS Code, use it without a question. Like the VS Code settings, the keyring goes into the home when the home is cleaned, after the machine boots. If a machine asks for a keyring password, clean its home.

.
No firewall rules are needed on the machines themselves; Maratona Linux has its own firewall. The host list is for sites whose network restricts outbound traffic.

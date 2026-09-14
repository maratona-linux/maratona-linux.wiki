## Can the USB drive with Maratona Linux be removed from the computer?

Yes. After the kernel messages start appearing, the USB drive can be safely removed from the computer.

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

## Is it possible to run Maratona Linux in a Virtual Machine?

**No**. Since 2019, all machines must be booted on bare metal, primarily for security reasons.

## What are the requirements to run Maratona Linux?

- A computer with **UEFI** or **BIOS** (legacy on some BIOS) boot support
- *Secure Boot* option must be **disabled**
- Minimum of 8GB RAM
- Minimum of 25GB free disk space
- Wired network connection, or a wifi network with WPA2 or WPA3 and a shared password (see the wifi questions below)
- Access to IPv4 internet, either through a **public IP** or **NAT**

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

## Does Maratona Linux modify the already installed system on the computer?

No. Maratona Linux does not modify any files of the already installed system on the computer. The computer's disk is only used for a fast cache (faster than USB drive and internet) of the file system.

## The University computer only has Windows installed. Can Maratona Linux still be used?

Yes. Maratona Linux looks for partitions with at least 25GB of free space and occupies a small portion of the disk to store the Maratona system file.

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

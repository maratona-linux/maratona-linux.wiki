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
- Wired network connection
- Access to IPv4 internet, either through a **public IP** or **NAT**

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

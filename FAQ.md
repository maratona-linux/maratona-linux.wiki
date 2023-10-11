Can the USB drive with Maratona Linux be removed from the computer?

Yes. After the kernel messages start appearing, the USB drive can be safely removed from the computer.

## How many USB drives with Maratona Linux should be prepared?

With just **1** USB drive, you can boot all the machines in a lab. However, the more USB drives you have and the larger the team, the faster the lab will be set up.

In internal tests, we prepared 6 USB drives to boot 80 computers with a team of 6 people (1 USB drive per person).

## Is it possible to run Maratona Linux in a Virtual Machine?

**No**. Since 2019, all machines must be booted on bare metal, primarily for security reasons.

## What are the requirements to run Maratona Linux?

- A computer with **UEFI** or **BIOS** (legacy on some BIOS) boot support
- *Secure Boot* option must be **disabled**
- Minimum of 8GB RAM
- Minimum of 20GB free disk space
- Wired network connection
- Access to IPv4 internet, either through a **public IP** or **NAT**

## Does Maratona Linux modify the already installed system on the computer?

No. Maratona Linux does not modify any files of the already installed system on the computer. The computer's disk is only used for a fast cache (faster than USB drive and internet) of the file system.

## The University computer only has Windows installed. Can Maratona Linux still be used?

Yes. Maratona Linux looks for partitions with at least 20GB of free space and occupies a small portion of the disk to store the Maratona system file.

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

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


## (to organisers) When should I execute the command `boca-auth-runs`?

`boca-auth-runs` must be run in the first time you boot the computer after installing it. In the most recent image, this will be done automatically and you only need to answer some questions.

## (to organisers) How many times should I execute the command `boca-auth-runs`?

Only once per computer or virtual computer. Note that you must not execute it once and then create mirrors of the image with the command already executed. This will create a major problem for your site. Each (virtual) computer must have had this configuration done once.

## (to organisers) When I execute the command `boca-auth-runs`, or when I boot for the first time, I get the answer "Could not connect to the server". What is wrong?

This message appears when you have a network problem, authentication problem, or when some other requirement for the team (virtual) computers is not fulfilled.

## (to organisers) After the warmup, should I execute `boca-auth-runs`?

No! After the warmup you should clean the computer by executing `clean-icpc-on-reboot`, as described in [[What to do after the warmup?]]

## Can more than one team use the same (virtual) computer at any time?

No! Each team may use only a single computer and this computer cannot be changed. If a team uses more than one computer, or if a computer is ever used by more than one team, this will fail and a warning of malicious attempt may be generated.

## Can a team change place after the warmup and before the contest?

(Virtual) Computers can be used by only one team. After a team has used a computer to submit a code (be it during the warmup or not), that computer can only be used by that same team forever.
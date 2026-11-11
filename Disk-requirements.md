# Disk requirements

Maratona Linux runs from memory, but it needs a local disk. The disk keeps a copy of the system and the home directory of the team. This page tells you how much space each computer needs, and what the computer does when the space is not sufficient.

## Summary

| Item | Requirement |
|---|---|
| Free space for the first boot | **30 GB** on one partition, in `ext4` or `ntfs` format |
| Free space in the home at the start of the contest | **10 GB**. The contest organization sets this value. |
| Memory (RAM) | **8 GB**. 16 GB is better. |
| Home in memory | Only in the "live mode" entry of the boot menu |

## The partition that the system uses

At the first boot, the system looks for a partition that agrees with these conditions:

- The format is `ext4`, `ext3` or `ntfs`.
- The system can write to the partition. Windows must not keep it locked (see [NTFS partitions](#ntfs-partitions-windows)).
- The partition has at least 30 GB free.

The system selects an `ext4` partition before an `ntfs` partition. It makes a folder with the name `nutellaboot` on the partition. At the next boots, it uses the same partition again. It does not change other files on the disk.

## What the system keeps on the disk

| Item | Size | Notes |
|---|---|---|
| System files | about 6 GB | A copy of the system. The next boots start faster. |
| Home of the team | 20 GB | On `ext4`, a file of 20 GB. On `ntfs`, a folder. |
| Swap file | 2 GB | Not made when the disk has a swap partition from the installer. |

The total is about 28 GB. This is why the first boot needs 30 GB free.

The boot deletes old files to keep the space free:

- System files that the current image does not use, for example a system version of an older date.
- A home file that the system could not open (a file with the name `home-*.old`).

The boot keeps the home of other images. For example, if the same computer was used in the regional contest, the home of that contest stays on the disk. To remove it, delete the `home-<image>.ext4` file of that image in the `nutellaboot` folder.

## The home at the start of the contest

The team needs space in the home during the contest. In the 2026 Latin America final, the teams used up to 3 GB in 5 hours. The minimum is 10 GB free in the home.

When a computer has less than the minimum:

1. The boot shows the `LOW DISK` screen for 30 seconds. Then the boot continues.
2. The site panel (`hotconfig`) shows an alert for that computer.
3. The lock screen of that computer shows a red message.
4. When you unlock the room, that computer stays locked. The panel shows the list of computers that stayed locked.

To fix the problem, do one of these steps:

- Use the "clean home" entry of the boot menu, or the `precontest` command. These remove the files of the team from the home.
- On an `ntfs` partition, delete files from Windows to make free space.
- Use a backup computer.

If you know that the computer can start the contest, unlock that computer alone from its page in the panel. This unlock does not check the disk.

## When the home does not fit

On an `ext4` partition, the home of the team is a file of 20 GB. The boot makes this file the first time. If the partition does not have 20 GB free for it, the boot stops at the `NO HOME` screen and the computer restarts. The screen shows the free space on the partition.

Do one of these steps:

1. Make free space on the partition. You need at least 21 GB free.
2. Use another computer.
3. If you want the home in memory, select the "live mode" entry of the boot menu (see below).

The system never puts the home in memory by itself.

## Live mode: the home in memory

The "live mode" entry of the boot menu keeps the home in memory. On a network boot, the same option is `persistenthome=n` on the `kernel` line.

- The files of the team are lost when the computer restarts.
- The home uses the memory of the computer, together with the system. Use this mode only on computers with much memory.
- The 10 GB minimum does not apply. The panel shows "home in RAM (live mode)".

If the `kernel` line of a network boot does not have the `persistenthome` option, the home goes to the disk.

## NTFS partitions (Windows)

On a Windows partition, the home is a folder. The home and Windows use the same free space. Thus:

- Keep at least 10 GB free on the partition at the start of the contest. If Windows uses more space, the home has less space.
- Shut down Windows completely before you start Maratona Linux. Hold Shift and click Shut down, or disable Fast Startup. If Windows hibernates, the disk stays locked and the system cannot use it.
- The partition must not use BitLocker.

## Installed on the whole disk

The installer of the boot USB drive can install Maratona Linux on the whole disk of a computer. The disk must have space for the boot partition, the swap partition (4 GB by default), the 30 GB of the system and 1 GB more. A disk of 40 GB is sufficient. See [[Installing on the disk of the computer|The ICPC Latam/Maratona Linux#installing-on-the-disk-of-the-computer-without-a-usb-drive]].

## Check the computers before the contest

1. Boot all the computers of the room one day before the contest.
2. Open the site panel (`hotconfig`). For each computer, the panel shows the free space in the home.
3. Look for the disk alerts and for computers with less than 10 GB free.
4. Fix these computers, or replace them with backup computers.

## See also

- [[The ICPC Latam/Maratona Linux]]
- [[FAQ]]

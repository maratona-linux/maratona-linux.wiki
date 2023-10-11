The use of Maratona Linux is mandatory in all locations in Brazil. This system has mechanisms that try to ensure the same conditions for all teams.

## Installation

Maratona Linux 2023 only works on bare metal, which means there is no support for virtualized use.

### Generating the Maratona Linux USB Drive

- Download the boot image using the link sent to the person responsible for the location's systems.
  - The email will be sent on October 12, 2023.
- Unpack the image file.
- Write the file to a USB drive (all data on the USB drive will be lost) using the command:

```shell
dd if=bootimg-ml.raw of=/dev/sdX status=progress
```

- Replace X with the letter that represents your USB drive in the system.
  - There is a tool called `etcher` that simplifies the writing process for those who are not familiar with using the `dd` command.

### Starting a Machine with Maratona Linux

#### Now that you have a USB drive with the environment, you will need:

- The system MUST, necessarily, start directly on bare metal, that is, virtual environments are NOT SUPPORTED.
- Make sure there is at least 1 partition with a minimum of 20GB available.
  - Partitions can be `ext4` or `ntfs`.
- A computer with UEFI support, and the *'Secure Boot'* option disabled in the BIOS.
- The computer must be connected with a network cable and be capable of receiving an IP through DHCP.

#### To start:

- Turn off the computer. If the computer has Windows 10, you should shut down the computer while holding the *shift* key, so Windows performs a complete shutdown (*full shutdown*).
- Turn on the computer and make it boot from the USB drive (usually by pressing F12 or F9, the BIOS opens a screen with boot options).
- The Maratona Linux grub screen should appear, and you should choose the first option:
  - "**Maratona Linux NutellaBoot - Default**"
- The system will search for available disks and download the rest of the system.
- The USB drive can be removed from the computer as soon as the kernel messages are running on the screen.

### Deploying to Multiple Lab Machines

A location with multiple computers may have problems installing the environment on all computers, as most of it needs to be downloaded later. For this, the system has a *SEED* option. To use this option:

- Open the configuration page, "configureitor," whose link was sent by email, and check the option "SEED IMAGE."
- Start a computer with the Maratona Linux USB drive normally.
  - Wait until this computer downloads all the files.
- Start the other computers normally.
  - As more computers have the files, they will become SEEDs.
- To exit *SeedImage* mode, you should press the 'q' key and then see the message 'removed,' and the computer will restart automatically.
- When you finish the deployment, you can turn off the "SEED IMAGE" option on the configuration page.

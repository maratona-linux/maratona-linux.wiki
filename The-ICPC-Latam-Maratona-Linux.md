The use of Maratona Linux is mandatory in all locations in Brazil. This system has mechanisms that try to ensure the same conditions for all teams.

## Installation

Maratona Linux 2023 only works on bare metal, which means there is no support for virtualized use.

### Generating the Maratona Linux USB Drive

- Download the boot image using the link sent to the person responsible for the location's systems.
  - The email will be sent on July 29, 2024.
- Unpack the image file.
- Write the file to a USB drive (all data on the USB drive will be lost) using the [ETCHER](https://etcher.balena.io/) program
  - This program writes the image to a USB drive without modifying the contents of the image
  - If you do feel comfortable, you may use the `dd` command under Linux or Mac to write the image 

### Before Starting a Machine

- Access to the `configureitor` page in order to check basic configuration, such as default keyboard layout and Site Timezone.
- The Access to the `configureitor` and `hotconfig` page are sent in the same e-mail that the image is sent.
- This page looks like the screenshot below:
![image](https://github.com/user-attachments/assets/6d9d7f5b-8e65-4f8d-ba9c-5665f1b16cb6)

- It is important that you configure the correct timezone and chooses the default keyboard layout, most sites uses the default regional keyboard layout
  - The recommended keyboard layout is the American US, in order to match to what the teams will encounter at the PdA

### Starting a Machine with Maratona Linux

#### Now that you have a USB drive with the environment, you will need:

- The system MUST, necessarily, start directly on bare metal, that is, virtual environments are NOT SUPPORTED.
- Make sure there is at least 1 partition with a minimum of 25GB available.
  - Partitions can be `ext4` or `ntfs`.
- A computer with UEFI support, and the *'Secure Boot'* option disabled in the BIOS.
- The computer must be connected with a network cable and be capable of receiving an IP through DHCP.

#### To start:

- Turn off the computer. If the computer has Windows 10, you should shut down the computer while holding the *shift* key, so Windows performs a complete shutdown (*full shutdown*).
- Turn on the computer and make it boot from the USB drive (usually by pressing F12 or F9, the BIOS opens a screen with boot options).
- The Maratona Linux grub screen should appear, and you should choose the first option:
  - "**Maratona Linux NutellaBoot - Default**"

![image](https://github.com/user-attachments/assets/14d3644c-9737-4a3e-b142-39ed28ae0080)


- The system will search for available disks and download the rest of the system.
- The USB drive can be removed from the computer as soon as the kernel messages are running on the screen.

### Deploying to Multiple Lab Machines

A location with multiple computers may have problems installing the environment on all computers, as most of it needs to be downloaded later. For this, the system has a *SEED* option. To use this option:

- Open the configuration page, "configureitor," whose link was sent by email, and check the option "SEED IMAGE."
![image](https://github.com/user-attachments/assets/e602eba0-d528-4292-bf31-fcb4a4dc069b)

- Start a computer with the Maratona Linux USB drive normally.
  - Wait until this computer downloads all the files.
- Start the other computers normally.
  - As more computers have the files, they will become SEEDs.
- To exit *SeedImage* mode, you should press the 'q' key and then see the message 'removed,' and the computer will restart automatically.
- When you finish the deployment, you can turn off the "SEED IMAGE" option on the configuration page.
- If, for some reason, there are multiple dead SEED ip address registered for your site, you may reset the SEED list by choosing the "reset seed" at the configureitor site, as shown below:
![image](https://github.com/user-attachments/assets/619dd07d-dbc2-4676-b609-8a85bf8137bf)


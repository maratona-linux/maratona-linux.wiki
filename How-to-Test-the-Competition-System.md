Why Test?

Testing the competition system before the event helps you:
- Get comfortable with the environment used in the contest
- Make sure all team members can use the provided tools and editors
- Check for hardware and compatibility issues early

---

## The Competition Environment

- The official contest system is **Maratona Linux 24.04**, **based on Ubuntu 24.04**.
- This system contains all programming languages and tools needed for the ICPC-LATAM.

---

## Download the Official Test Image

> 🟢 **All teams are strongly encouraged to test the competition system in advance.**

- Download the latest, official system image here:  
  [https://mdpfiles.naquadah.com.br/mlbootimages/maratonalinux-bootdisk-25tete.raw.gz](https://mdpfiles.naquadah.com.br/mlbootimages/maratonalinux-bootdisk-25tete.raw.gz)

**Note:**  
- This is a *testing* image with unrestricted Internet access (unlike the contest day environment).
- You can freely use this image to practice and explore.

---

## How to Create a Bootable USB Drive

**You will need:**
- The downloaded `.raw.gz` file
- A USB stick (at least 512 MB recommended)
- [Etcher](https://www.balena.io/etcher/) (or similar utility)

### Steps

1. **Decompress the Image (Optional)**  
   Some flashing tools accept `.gz` files directly; if not, extract the `.raw` file first:
   ```sh
   gunzip maratonalinux-bootdisk-25tete.raw.gz
   ```

2. **Open Etcher**
   - Download and install [Etcher](https://www.balena.io/etcher/) if you don't have it.

3. **Select the Image**
   - Pick the `.raw` file (or `.raw.gz` if Etcher supports it).

4. **Select Your USB Drive**
   - Insert your USB stick and choose it in Etcher.

5. **Flash the Image**
   - Click "Flash!" and wait for the process to finish.

---

## Booting the Test System

1. **Insert the USB Stick**  
   Plug the prepared USB drive into the target computer.

2. **Restart and Boot from USB**  
   Use your PC's boot menu to select the USB drive as the boot device.  
   (This usually involves pressing a key like `F12`, `F10`, `Esc`, or similar right after powering on.)

3. **Explore the Environment**
   - Test programming languages, editors, and network access.
   - Try compiling and submitting sample code if possible.

---

## Resources & Troubleshooting

- Full software list, and extra resources are available here:  
  [Maratona Linux 24.04 Resources Wiki](https://github.com/maratona-linux/maratona-linux/wiki/The-features-of-Maratona-Linux-24.04)

**If you encounter problems:**
- Try re-downloading or re-flashing the image.
- Test the USB stick on a different computer.
- Review the hardware requirements below.

---

## Hardware Requirements

**Minimum:**
- Multi-core CPU (2015 or newer; Ryzen 3, Intel Core i3, or better)
- 8 GB RAM

**Recommended:**
- Multi-core CPU (2020 or newer; Ryzen 5, Intel Core i5, or better)
- 16 GB RAM

**Other:**
- SSD with at least 30 GB free
- 23” monitor, 1920x1080 resolution
- Mouse + mouse pad
- Keyboard with US layout (if possible)
- A computer with UEFI or BIOS (legacy on some BIOS) boot support
- Secure Boot option must be disabled
- Wired network connection (it can be a USB Tethering from your phone)
- Access to IPv4 internet, either through a public IP or NAT

---

## Important Notes

- This test image is **for practice purposes**.  
- On contest day, Internet access and some settings may be different.
- Practice booting and using the system beforehand to avoid on-site surprises!

---

## Questions?

Contact your coach or team leader with questions, or visit the [Wiki](https://github.com/maratona-linux/maratona-linux/wiki/) and our [FAQ](https://github.com/maratona-linux/maratona-linux/wiki/FAQ) for more information.

---

**Happy training — see you at the competition!** 🚀
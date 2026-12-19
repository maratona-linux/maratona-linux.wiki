### Lock the screens again

- **Immediately after the competition**:
  - The site director should lock the computer screens again, so nobody touches the machines while results are being finalized.
  - On the `hotconfig` page: **Select all**, then **Lock screen**:

![hotconfig — lock and unlock buttons](img/hotconfig-lock-unlock.png)

### Inform the competitors

- **Credential notes**:
  - Remind the competitors to take note of their access credentials.
  - This allows them to download all their submissions at home.

### Clear the labs

- Remove all competitors from the labs.
- Proceed to the prize-giving ceremony.

### Shut down the computers

- Site directors can power off all machines directly from the `hotconfig` page: **Select all**, then **Power off** (or **Reboot**, if the lab goes back to normal use):

![hotconfig — reboot and power off buttons](img/hotconfig-shutdown.png)

- The buttons ask for confirmation; the machines shut down about 20 seconds after the command arrives.

By following these steps, you can efficiently manage the post-competition period and ensure an orderly wrap-up of the event.

#### Uninstall Maratona Linux from the computers

- If you need to remove the files Maratona Linux created on the local disks (cache and homes), boot the computer with the USB drive one more time and choose **"Remover o NutellaBoot deste computador (factory reset)"** in the boot menu:

![GRUB menu with the factory reset option](img/grub-menu.png)

- The `REMOVE?` screen shows what the computer removes. Type `YES` and push Enter to remove. Type `NO` to cancel. If nobody answers in 10 minutes, the computer makes no change and restarts.
- On a computer with Maratona Linux on the whole disk, in UEFI mode, the USB drive can show the boot menu of the disk. That menu has no entry to remove NutellaBoot. This occurs when the firmware finds the disk before the USB drive.
- On a computer installed next to Windows or Linux, this also removes the Maratona Linux boot menu. Remove the USB drive when the `REMOVED` screen tells you.

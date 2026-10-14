# Install Fedora on the Framework

Skip this page if Fedora 44+ is already installed.

1. Download **Fedora Workstation 44** from [fedoraproject.org](https://fedoraproject.org/workstation/download) and write it to a USB stick with Fedora Media Writer.
2. Boot the Framework from the stick: press **F12** at power-on and pick the USB drive.
3. In the installer:
   - **Wi-Fi:** connect here; the MT7925 card works out of the box.
   - **Disk:** keep the default layout (btrfs) and turn **encryption** on.
   - **Minimal Install only:** also tick **"Common NetworkManager Submodules"**, or there is no Wi-Fi after the reboot.
4. Reboot, create your user in the GNOME welcome screens, and log in.
5. Update once before going on, so the installer starts from current packages:

   ```bash
   sudo dnf upgrade --refresh
   ```

   Reboot if a new kernel came in.

> **Secure Boot** can stay on. Hibernate is refused while kernel lockdown is active, but everything else works.

Next: [[Run the installer]].

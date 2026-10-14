# Going back

fw13-hyprland never removes your desktop, so going back is easy.

## Use GNOME or KDE again

At the login screen press **F2** and pick the session. Nothing else is needed: theme changes made for Hyprland are undone when you log out of it.

## Get the old login screen back

```bash
sudo systemctl disable greetd
sudo systemctl enable gdm     # or sddm on KDE
```

Reboot. (To keep GDM/SDDM from the start, install with `KEEP_DM=1 ./install.sh`.)

## Remove apps

Settings → **Apps** → **Uninstall…** removes any app it lists, and the installer skips it afterwards. **Remove pre-installed apps… → Remove all…** takes out every optional app in one go. **Removed apps** brings one back on the next installer run.

## Remove the whole Hyprland desktop

There is no uninstaller: the packages are ordinary dnf packages and can be removed with `sudo dnf remove` like any other, and the dotfiles live in `~/.config` (managed by chezmoi). Restoring a Timeshift snapshot from before the install is the cleanest way back.

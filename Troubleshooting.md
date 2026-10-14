# Troubleshooting

## The installer stopped

Read the last red `!!` or error line, fix it, and **run the same command again**: re-running is safe and continues where it stopped.

| Message | Fix |
|---|---|
| `Fedora 44 or newer required` | Upgrade Fedora first (`sudo dnf system-upgrade`), or install 44+ |
| `This is an Atomic/image-based Fedora` | Use Workstation, KDE, a spin or Minimal |
| `Run as your normal user, not root` | Run it without `sudo` |
| `… download failed or checksum mismatch` | Usually the network: try again. If it keeps failing, [open an issue](https://github.com/NeatOuk/fw13-hyprland/issues/new/choose) |
| `… RPM build failed` | Scroll up to the first error; re-run once, then report it with the output |
| A package can't be found | Report it: Fedora or the COPR renamed something |

## No Wi-Fi after installing Fedora Minimal

The "Common NetworkManager Submodules" add-on was missing. Use USB tethering from your phone, then `sudo dnf install NetworkManager-wifi` and reboot.

## Hyprland doesn't start, or the screen stays black

At the login screen press **F2** and pick **GNOME** to get back in. Then check `journalctl --user -b -u 'wayland-wm*'` and [open an issue](https://github.com/NeatOuk/fw13-hyprland/issues/new/choose) with the output.

## Something broke after an update

Roll back with Timeshift:

```bash
sudo fw-timeshift-restore --list            # snapshots
sudo fw-timeshift-restore <snapshot>        # dry run
sudo fw-timeshift-restore real <snapshot>   # restore, then reboot
sudo fw-timeshift-restore undo              # changed your mind
```

## Ask Jarvis

Press **SUPER+A** and describe the problem: Jarvis reads logs and settings, and proposes fixes one step at a time that only run when you press **Run**.

## Still stuck

Run `fw-hwcheck`, look at `~/.local/state/fw13/health/`, and [open a bug report](https://github.com/NeatOuk/fw13-hyprland/issues/new/choose) with your Fedora edition and what you tried. Security problems: report them [privately](https://github.com/NeatOuk/fw13-hyprland/security/advisories/new).

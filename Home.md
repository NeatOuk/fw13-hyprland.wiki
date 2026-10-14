# fw13-hyprland installation guide

fw13-hyprland adds a tuned **Hyprland** desktop on top of a regular **Fedora 44+** install on the **Framework Laptop 13 (AMD Ryzen AI 300)**. It removes nothing: GNOME or KDE stay installed and selectable at login.

## Start here

| Step | Page | Time |
|---|---|---|
| 1 | [[Requirements]]: is your laptop and Fedora supported? | 2 min |
| 2 | [[Install Fedora]]: a fresh Fedora on the Framework (skip if you already have one) | 20 min |
| 3 | [[Run the installer]]: the one-liner and the questions it asks | 30–60 min |
| 4 | [[Choose what to install]]: optional groups (games, AI, Claude Desktop…) | |
| 5 | [[First login]]: what you see after the reboot, and the first hour | 15 min |

Later: [[Updating]] · [[Troubleshooting]] · [[Going back]] (to GNOME/KDE, or removing parts)

## The short version

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/NeatOuk/fw13-hyprland/main/install.sh)
```

Run it as your normal user from a terminal, answer the questions, reboot, and pick **Hyprland** at the login screen.

## More

- What you get after installing (apps, Settings, bar, keys): [docs/APPS.md](https://github.com/NeatOuk/fw13-hyprland/blob/main/docs/APPS.md)
- How it works inside: [docs/ARCHITECTURE.md](https://github.com/NeatOuk/fw13-hyprland/blob/main/docs/ARCHITECTURE.md)
- Found a bug? [Open an issue](https://github.com/NeatOuk/fw13-hyprland/issues/new/choose)

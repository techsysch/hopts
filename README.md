# HopTS

*English · [Français](README.fr.md)*

A lightweight remote session client for Windows, macOS, Debian/Ubuntu and Android: SSH, RDP, VNC, Telnet, file transfer and web consoles in one window, with your credentials in a fully encrypted document. Everything is built in, there is no other client to install. HopTS is currently free.

![An SSH session in HopTS, with the connection tree on the left](images/ssh.webp)

## Download

**[Download HopTS on techsys.ch](https://www.techsys.ch/hopts/#download)**

| System | File |
| --- | --- |
| Windows 10 and 11 (x64) | `HopTS_x.y.z_x64-setup.exe` (or `.msi`) |
| macOS (Apple Silicon and Intel) | `HopTS_x.y.z_universal.dmg` |
| Debian 12 or later, Ubuntu 22.04 or later (x64) | `HopTS_x.y.z_amd64.deb` |
| Android (64-bit ARM phones and tablets) | `HopTS_x.y.z_android-arm64.apk` |

**Windows.** The installer is not code-signed: Windows shows "Windows protected your PC". Click *More info*, then *Run anyway*.

**macOS.** Open the `.dmg` and drag HopTS into *Applications*. The app is not notarized by Apple, so macOS blocks it the first time: open *System Settings > Privacy & Security* and click *Open Anyway*. Allow the *Local Network* permission when macOS asks for it.

**Debian/Ubuntu.** Install the package with `apt`, which also downloads its dependencies:

```sh
sudo apt install ./HopTS_x.y.z_amd64.deb
```

**Android.** Open the `.apk` on the phone and allow the installation from that app when Android asks. Later versions install over it.

## Main features

- SSH, RDP, VNC and Telnet sessions in tabs, organized in a tree of folders
- SSH tunnels, and a file browser over SFTP or SCP
- Web consoles (Proxmox, firewalls, NAS…) in a tab, with the login form filled
- Copy and paste both ways between your computer and the sessions
- Credentials shared between connections, in a document encrypted with Argon2id and XChaCha20-Poly1305
- Interface in English, French, German and Chinese, light and dark themes

The full list is in [FEATURES.md](FEATURES.md).

![A Windows server opened over RDP in HopTS](images/rdp.webp)

## Updates

HopTS updates itself: **Help > Updates** downloads the latest version published here and installs it. HopTS also checks once a day at startup, which can be turned off in *File > Options > Updates*. It only asks GitHub for the latest version: HopTS has no telemetry.

Each version opens sessions for a limited time, shown in *Help > About*, and HopTS warns you 30 days ahead. Updating is free and moves that date. After it, your documents still open and your passwords can still be copied and exported.

## License

HopTS is proprietary software, currently free: see [LICENSE](LICENSE). The libraries it uses and their licenses are listed in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). This repository has the published versions and their documentation, not the source code.

© 2026 [techsys.ch](https://www.techsys.ch/hopts/)

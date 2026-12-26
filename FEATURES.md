# HopTS features

*English · [Français](FEATURES.fr.md)*

## Sessions

- **SSH**: password, OpenSSH, PEM and PuTTY private keys, two-factor codes, keep-alive, host key fingerprints checked
- **SSH tunnels**: local (-L), remote (-R) and SOCKS5 (-D), opened with the session
- **Files**: browser over SFTP, or SCP when the server has no SFTP. Browse, upload (also by drag and drop), download, rename, delete, new folder
- **RDP**: NLA, desktop resized to the tab or of a fixed size, colors and visual effects per connection
- **VNC**: VNC and macOS Screen Sharing passwords, image quality, colors and remote size per connection
- **Telnet**
- **Web consoles**: in a HopTS tab or in the system browser, login form filled with the connection's credential

## Every day

- Connection tree with folders and search, reordered by dragging, sessions in tabs that can be moved
- Two-way clipboard: terminal, RDP (text, images and files), VNC (text)
- Terminal font, size, theme, scrollback, find, copy on select, colors per connection (red for production, for example)
- Input broadcast to all connected sessions
- Duplicate a connection, with another protocol if needed
- Documents and sessions reopened at startup (optional)
- Import of `.rtsx` and `.rtsz` documents; export to CSV, JSON or `.rtsx`, with passwords only on request
- Interface in English, French, German and Chinese, light and dark themes

## On Android

- Documents are kept inside the app; a `.ots` file can be opened from the phone and saved back elsewhere
- A bar under terminals and remote desktops has Esc, Tab, Ctrl, Alt, the arrows and the function keys
- Remote desktops: *Trackpad* mode moves the pointer with the finger, *Touch* mode puts it under the finger; two fingers scroll, right-click and zoom
- Web consoles open in the system browser, with the password copied to the clipboard
- The RDP clipboard is text only

## Security

- Each `.ots` document is encrypted as a whole, structure included, with **XChaCha20-Poly1305**. Its key comes from your master password through **Argon2id** (256 MiB, 3 passes)
- The document only uses symmetric cryptography with 256-bit keys, which quantum computers are not expected to break
- SSH offers the hybrid post-quantum key exchange `mlkem768x25519-sha256` first, and RDP `X25519MLKEM768` in TLS
- Passwords are masked, and only reach the user interface when you click the eye button to show one; they are wiped from memory after use
- Lock by hand (`Ctrl+L`), after inactivity and when the computer wakes from sleep; the sessions of a locked document are hidden
- Usernames and passwords can be copied; the clipboard is cleared after a delay
- Dated previous versions of each document, a trash for deleted objects, and no overwriting of a document changed on another computer
- No telemetry, no account

There is no recovery: a lost master password cannot be reset.

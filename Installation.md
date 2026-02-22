## Installation

[![latest version](https://img.shields.io/github/v/release/plaintool/notetask?color=blue&label=Latest%20release&style=for-the-badge)](https://github.com/plaintool/notetask/releases/latest)

### Windows

Several installer options are available on the releases page:

| Description | Files |
|-------------|-------|
| **Universal installer (EXE)** — universal installer for **x86 and x64**, supports installation **for the current user or for all users** | `notetask‑any‑x86‑x64.exe` |
| **User installer (MSI)** — installs the application **for the current user** | `notetask‑x64.msi`<br>`notetask‑x86.msi` |
| **System installer (MSI)** — installs the application **for all users on the system** | `notetask‑x64‑allusers.msi`<br>`notetask‑x86‑allusers.msi` |
| **Portable version** — saves its settings to `form_settings.json` if it is near the executable; otherwise, in the user directory | `notetask‑x86‑x64‑portable.zip` |

> **Note:** Windows XP supports installation **only via MSI installers**. The EXE installer is **not compatible** with Windows XP.

Download the installer from the [releases page](https://github.com/plaintool/Notetask/releases), run it, and follow the on-screen instructions. After installation, you can launch Notetask from the Start menu or from the desktop shortcut.

---

### Linux
### *Debian-like systems (Debian, Ubuntu, etc.)*

Download the appropriate `.deb` package for your system from the [releases page](https://github.com/plaintool/Notetask/releases), or use `wget` directly. An example of using `wget` is provided on the release page.

If you downloaded the package manually, you can also install it via:
```bash
sudo dpkg -i /path/to/notetask.deb
```
If there are missing dependencies, fix them by running:
```bash
sudo apt-get install -f
```

### *RPM-based systems (Fedora, RHEL, CentOS, openSUSE, etc.)*

Download the appropriate `.rpm` package for your system, or use `wget` directly. An example of using `wget` is provided on the release page.

If you downloaded the package manually, you can also install it via:
```bash
sudo dnf install /path/to/notetask.rpm
```
If there are missing dependencies, fix them by running:
```bash
sudo dnf install -y gtk2
```
Some Notetask functions can run scripts in a terminal.
If no terminal emulator is installed, you can add one, for example:
```bash
sudo dnf install -y xterm
```
## Installation

[![latest version](https://img.shields.io/github/v/release/plaintool/notetask?color=blue&label=Latest%20release&style=for-the-badge)](https://github.com/plaintool/notetask/releases/latest)

### Windows

Several installer options are available on the releases page:

- **notetask-any-x86-x64.exe** — a universal EXE installer that works on **both x86 and x64** systems and supports installation **for a single user or for all users**, depending on the selected options.
- **notetask-x64.msi / notetask-x86.msi** — installs the application **for the current user**.  
- **notetask-x64-allusers.msi / notetask-x86-allusers.msi** — installs the application **for all users on the system**.  

> **Note:** Windows XP supports installation **only via MSI installers**. The EXE installer is **not compatible** with Windows XP.

Download the installer from the [releases page](https://github.com/plaintool/Notetask/releases), run it, and follow the on-screen instructions. After installation, you can launch Notetask from the Start menu or from the desktop shortcut.

---

### Linux
*Debian-like systems*

Download the appropriate `.deb` package for your system from the [releases page](https://github.com/plaintool/Notetask/releases). To install the package, open a terminal and run:

```bash
sudo dpkg -i /path/to/notetask.deb
```
If there are missing dependencies, fix them by running:
```bash
sudo apt-get install -f
```
To remove Notetask from your system, use:

```bash
sudo dpkg -r notetask
```

*Fedora-like systems*

Download the appropriate .rpm package for your system. To install the package, open a terminal and run:
```bash
sudo dnf install /path/to/notetask.rpm
```
If there are missing dependencies, fix them by running:
```bash
sudo dnf install -y gtk2
```
To remove Notetask from your system, use:

```bash
sudo dnf remove notetask
```

Some Notetask functions can run scripts in a terminal.
If no terminal emulator is installed, you can add one, for example:

```bash
sudo dnf install -y xterm
```
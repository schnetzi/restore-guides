# Windows (WSL 2)

_Last verified: 2026-12-11 (read through, not run on a fresh machine)._

Develop inside WSL 2 with Ubuntu. Windows only hosts the terminal, Docker Desktop and the editor. Everything else follows the [Ubuntu guide](../ubuntu/README.md).

## 0. Before the old machine is wiped

Export the distro, then copy the `.tar` to a safe place:

```sh
wsl --export Ubuntu ubuntu-backup.tar
```

To restore it on a new machine: `wsl --import Ubuntu <install dir> ubuntu-backup.tar`. A fresh install and the guide below is usually cleaner. Also check the items in [Ubuntu step 0](../ubuntu/README.md).

## 1. Install WSL

Open PowerShell as admin and run:

```sh
wsl --install -d Ubuntu
```

Reboot when asked, then open "Ubuntu" and create the Linux user. Check that it runs as version 2:

```sh
wsl -l -v
```

WSL 2 needs virtualization enabled in the BIOS/UEFI.

## 2. Terminal and font

Install [Windows Terminal](https://aka.ms/terminal) (default on Windows 11) and set Ubuntu as the default profile. Install a Nerd Font such as Meslo or Cascadia Code NF only if you want theme icons. The default `robbyrussell` theme needs none.

## 3. Tools

Follow the [Ubuntu guide](../ubuntu/README.md) inside WSL, steps 1 to 6 and 8. Skip step 7 (Docker Engine): Docker Desktop in step 4 below replaces it, then run the database container from Ubuntu step 7.

- Keep projects in the Linux filesystem (`~/projects`), not under `/mnt/c`. It is much faster.
- Create SSH keys and the GPG key inside WSL. Do not share them with Windows.

## 4. Docker

Install [Docker Desktop](https://docs.docker.com/desktop/setup/install/windows-install/) and enable "Use the WSL 2 based engine" and the Ubuntu integration in its settings.

## 5. Editor

Install VS Code and the "WSL" extension, then open projects with `code .` from the WSL terminal.

## 6. Limit WSL memory (optional)

WSL 2 can take half the RAM. Cap it in `%UserProfile%\.wslconfig`, then run `wsl --shutdown`:

```ini
[wsl2]
memory=8GB
processors=4
```

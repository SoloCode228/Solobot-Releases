# Solobot releases

Installers and update files of Solobot. Solobot is a build of
[OpenBot](https://github.com/nightly-labs/openbot) (PolyForm Noncommercial 1.0.0).

## Install

### Windows

Open PowerShell and run:

```powershell
irm https://github.com/SoloCode228/Solobot-Releases/releases/latest/download/install.ps1 | iex
```

The script downloads the newest installer, compares its SHA-512 with `latest.yml`, installs
Solobot for your user and starts it.

### Linux server (VPS)

On Ubuntu or Debian x86_64, run:

```bash
curl -fsSL https://github.com/SoloCode228/Solobot-Releases/releases/latest/download/install.sh | sudo bash
sudo solobot-login
```

The script installs the packages that the server needs, the newest AppImage in `/opt/Solobot`,
the updater and the `solobot` systemd service. `solobot-login` signs the server in.

### Manual download

Get `Solobot-<version>-x64.exe` (Windows) or `Solobot-<version>-x86_64.AppImage` (Linux) from
[the newest release](https://github.com/SoloCode228/Solobot-Releases/releases/latest).

## Updates

You install only one time. The app and the server find and install new releases from this
repository by themselves.

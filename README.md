# Fedora 45 GNOME Maintenance & Cleanup Guide

A personal reference guide for managing packages, repositories, Flatpaks, and disk space on a dual-boot **Fedora 45 Workstation (GNOME)** system.

---

## Table of Contents
1. [Initial Bloat & Package Removal](#1-initial-bloat--package-removal)
2. [Repository Management (`dnf`)](#2-repository-management-dnf)
3. [Software Setup (ONLYOFFICE)](#3-software-setup-onlyoffice)
4. [Flatpak Maintenance](#4-flatpak-maintenance)
5. [Disk Space & Cache Cleanup](#5-disk-space--cache-cleanup)
6. [Routine Updates & Kernel Maintenance](#6-routine-updates--kernel-maintenance)

---

## 1. Initial Bloat & Package Removal

### Virtual Machine & Installer Remnants (Dual-Boot Hardware)
Safe to remove when running Fedora directly on bare-metal hardware:
```bash
sudo dnf remove anaconda anaconda-install-env-deps isomd5sum livesys-scripts \
  open-vm-tools-desktop qemu-guest-agent spice-vdagent spice-webdavd \
  virtualbox-guest-additions hyperv-daemons
```

### Unused GNOME Apps & Old Wallpapers
```bash
sudo dnf remove f43-backgrounds-base f43-backgrounds-gnome \
  f44-backgrounds-base f44-backgrounds-gnome \
  gnome-boxes gnome-connections gnome-remote-desktop gnome-user-share \
  gnome-calendar gnome-clocks gnome-maps gnome-weather \
  simple-scan snapshot yelp rygel
```

### Extra Accessibility & Non-Latin Input Engines
```bash
sudo dnf remove brltty orca speech-dispatcher \
  ibus-anthy ibus-chewing ibus-hangul ibus-libpinyin ibus-m17n ibus-typing-booster
```

### Office Suites, OpenJDK & Unused Third-Party Tools
```bash
# Remove LibreOffice & OpenJDK
sudo dnf remove "libreoffice*" unoconv "java-*openjdk*"

# Remove Debian packaging tools & unused apps
sudo dnf remove apt apt-libs dpkg anydesk filezilla mongodb-mongosh \
  sherlock-project torbrowser-launcher antigravity
```

---

## 2. Repository Management (`dnf`)

### Inspect Active Repositories
```bash
dnf repolist
```

### Locate Specific `.repo` Files
```bash
grep -rn -i "<keyword>" /etc/yum.repos.d/
```

### Remove Broken or Unused Repositories
```bash
# Remove broken Copr repositories
sudo dnf copr remove hichambel/libfprint-galaxybook

# Delete manual repository files
sudo rm -f /etc/yum.repos.d/AnyDesk-RPM.repo \
  /etc/yum.repos.d/*antigravity*.repo \
  /etc/yum.repos.d/onlyoffice.repo
```

---

## 3. Software Setup (ONLYOFFICE)

### Install ONLYOFFICE Desktop Editors (Fedora 45 Copr RPM)
```bash
sudo dnf copr enable anudeepd/onlyoffice
sudo dnf install onlyoffice-desktopeditors
```

### Launch via Terminal
```bash
desktopeditors
```

---

## 4. Flatpak Maintenance

*Active Flatpak Apps Kept:* **Google Chrome**, **Extension Manager**, **Obsidian**, **Telegram**.

### List Installed Apps (Excluding Runtimes)
```bash
flatpak list --app
```

### Remove Unused Runtimes & Orphaned SDKs
Automatically keeps all dependencies required by installed apps while removing orphaned components:
```bash
flatpak uninstall --unused
```

### Check Flatpak Storage Usage
```bash
du -sh /var/lib/flatpak
```

---

## 5. Disk Space & Cache Cleanup

### Check Partition Usage
```bash
df -h /
```

### Identify Largest User Directories
```bash
du -sh ~/.cache ~/.local/share/* | sort -hr | head -n 10
du -sh ~/.cache/* | sort -hr | head -n 15
```

### Clear Application & Browser Caches
*(Close Firefox and Chrome before running)*
```bash
rm -rf ~/.cache/mozilla ~/.cache/gnome-software ~/.cache/torbrowser \
  ~/.cache/debuginfod_client ~/.cache/thumbnails ~/.cache/libdnf5
```

### Clear Developer & Build Caches
```bash
rm -rf ~/.cache/ms-playwright-go ~/.cache/pip ~/.cache/opencode \
  ~/.cache/electron ~/.cache/typescript
```

### Remove Leftover Data from Uninstalled Apps
```bash
rm -rf ~/.local/share/antigravity-app ~/.local/share/torbrowser ~/.anydesk
sudo rm -rf /etc/anydesk /var/log/anydesk* /opt/antigravity
```

### Prune `pnpm` Package Store
```bash
pnpm store prune
```

---

## 6. Routine Updates & Kernel Maintenance

### Full System Upgrade
```bash
sudo dnf upgrade --refresh
```

### Clean DNF Metadata & Orphaned Dependencies
```bash
sudo dnf autoremove && sudo dnf clean all
```

### Check Installed Linux Kernels
```bash
rpm -q kernel-core
```

### Vacuum Systemd Journal Logs (Limit to 100 MB)
```bash
sudo journalctl --vacuum-size=100M
```

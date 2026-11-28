# Fedora Workstation (GNOME) — Clean, Debloat & Reclaim Space

A practical, human-friendly handbook to **audit, debloat, manage repositories, and reclaim gigabytes of disk space** on **Fedora Workstation (GNOME)**—built for **bare-metal and dual-boot setups** where every gigabyte counts.

> 💡 **How to use this guide:** Every command block below has a **one-click Copy button** in the top-right corner on GitHub. Nothing runs blindly—read what each section does, copy only what applies to your machine, and stay 100% in control.

---

## 🚦 Quick Navigation
- [🛑 Golden Rules (Read First)](#-golden-rules-read-first)
- [🔍 Step 1: Audit Disk Space & Installed Software](#-step-1-audit-disk-space--installed-software)
- [🗑️ Step 2: Remove Unwanted Pre-Installed Bloat](#️-step-2-remove-unwanted-pre-installed-bloat)
- [👻 Step 3: Clean Up Uninstalled Apps, Services & Leftovers](#-step-3-clean-up-uninstalled-apps-services--leftovers)
- [📦 Step 4: Remove Broken or Unused Repositories](#-step-4-remove-broken-or-unused-repositories)
- [📝 Step 5: Swap LibreOffice for ONLYOFFICE (Optional)](#-step-5-swap-libreoffice-for-onlyoffice-optional)
- [📱 Step 6: Clean Up Flatpak Runtimes Safely](#-step-6-clean-up-flatpak-runtimes-safely)
- [🚀 Step 7: Reclaim Gigabytes of Hidden User Cache](#-step-7-reclaim-gigabytes-of-hidden-user-cache)
- [🔄 Step 8: Routine Updates, Kernels & Logs](#-step-8-routine-updates-kernels--logs)

---

## 🛑 Golden Rules (Read First)

Before deleting anything, keep these three safety rules in mind so you never break Fedora or your dual-boot setup:

1. **Never bulk-delete `dnf repoquery --userinstalled`.** That list includes core system packages installed by Fedora during setup. Removing `systemd`, `gnome-shell`, `gdm`, `NetworkManager`, or `mesa` will break your desktop.
2. **Always read DNF's confirmation screen.** Before typing `y`, check the **"Removing dependent packages"** list. If `gnome-shell` or `fedora-release-workstation` appears, press `n` immediately.
3. **Protect your Dual-Boot files.** Never remove `grub2-*`, `shim-*`, `efibootmgr`, `os-prober`, or `ntfs-3g`, or you risk losing access to your other OS boot entry.

---

## 🔍 Step 1: Audit Disk Space & Installed Software

Check how much free space you currently have and see what is installed before making changes.

### Check available disk space on your Linux partition
```bash
df -h /
```

### List all user-installed RPM packages
```bash
dnf repoquery --userinstalled
```

### Check if a specific command still exists on your system
```bash
which <command-name>
```

---

## 🗑️ Step 2: Remove Unwanted Pre-Installed Bloat

Pick and choose only the categories you don't use. Each command is isolated so you keep complete control.

### A. Virtual Machine & Installer Leftovers *(For Bare-Metal / Dual-Boot PCs)*
If Fedora is installed directly on your laptop or desktop (not inside VirtualBox/VMware), you don't need hypervisor guest agents or live-USB installer scripts:
```bash
sudo dnf remove anaconda anaconda-install-env-deps isomd5sum livesys-scripts open-vm-tools-desktop qemu-guest-agent spice-vdagent spice-webdavd virtualbox-guest-additions hyperv-daemons
```

### B. Default GNOME Utilities & Legacy Wallpapers
Remove pre-installed GNOME apps you rarely open (Boxes, Maps, Weather, Scanner, Camera, Help) and wallpaper packs from older Fedora releases:
```bash
sudo dnf remove f43-backgrounds-base f43-backgrounds-gnome f44-backgrounds-base f44-backgrounds-gnome gnome-boxes gnome-connections gnome-remote-desktop gnome-user-share gnome-maps gnome-weather yelp rygel
```

### C. Accessibility Tools & Extra Language Input Engines
If you don't use a screen reader, Braille display, or non-Latin IBus input engines:
```bash
sudo dnf remove brltty orca speech-dispatcher ibus-anthy ibus-chewing ibus-hangul ibus-libpinyin ibus-m17n ibus-typing-booster
```

### D. LibreOffice Suite *(If You Use Cloud Docs or Another Office Suite)*
```bash
sudo dnf remove "libreoffice*" unoconv
```

### E. Printer & Scanner Drivers *(Skip if you own a printer or scanner)*
```bash
sudo dnf remove cups cups-browsed cups-filters bluez-cups gutenprint gutenprint-cups hplip libsane-hpaio sane-backends-drivers-scanners system-config-printer-udev
```

---

## 👻 Step 3: Clean Up Uninstalled Apps, Services & Leftovers

Removing an RPM or manually extracted app doesn't always clear background systemd services, `/opt` folders, desktop shortcuts, or hidden config directories.

### Uninstall any unwanted RPM package cleanly
```bash
sudo dnf remove <package-name> && sudo dnf autoremove
```

### Stop and disable a leftover background service
```bash
sudo systemctl stop <service-name> && sudo systemctl disable <service-name>
```

### Remove leftover user configs, app folders & custom desktop shortcuts
*(Replace `<app-name>` with the software you removed)*
```bash
rm -rf ~/.<app-name> ~/.local/share/<app-name>* ~/.local/share/applications/*<app-name>*.desktop
```

### Remove manually installed `/opt` directories or system logs
```bash
sudo rm -rf /opt/<app-name> /etc/<app-name> /var/log/<app-name>*
```

---

## 📦 Step 4: Remove Broken or Unused Repositories

Old or broken third-party repositories slow down `dnf` metadata refreshes and can trigger `404` or dependency errors during upgrades.

### View all active repositories
```bash
dnf repolist
```

### Find the exact `.repo` filename inside `/etc/yum.repos.d/`
*(Useful when a repo file uses mixed capitalization)*
```bash
grep -rn -i "<keyword>" /etc/yum.repos.d/
```

### List all `.repo` files manually
```bash
ls /etc/yum.repos.d/
```

### Remove a broken or unused Copr repository
```bash
sudo dnf copr remove <username>/<project-name>
```

### Delete a third-party `.repo` file manually
```bash
sudo rm -f /etc/yum.repos.d/<exact-repo-filename>.repo
```

### Refresh DNF metadata and verify your clean repository list
```bash
sudo dnf clean all && dnf repolist
```

---

## 📝 Step 5: Swap LibreOffice for ONLYOFFICE (Optional)

If you removed LibreOffice and want a free, open-source offline suite with a modern tabbed UI and native `.docx`, `.xlsx`, and `.pptx` support:

### Option A: Install via Flatpak *(Cleanest, Zero Repo Conflicts)*
```bash
flatpak install flathub org.onlyoffice.desktopeditors
```

### Option B: Install via Fedora Copr RPM *(Recommended for Fedora 45+)*
```bash
sudo dnf copr enable anudeepd/onlyoffice && sudo dnf install onlyoffice-desktopeditors
```

### Option C: Install Standalone `.rpm` Directly *(No Repo Added)*
```bash
wget https://github.com && sudo rpm -ivh --nodigest ./onlyoffice-desktopeditors.x86_64.rpm
```

### Launch ONLYOFFICE from your terminal
```bash
desktopeditors
```

---

## 📱 Step 6: Clean Up Flatpak Runtimes Safely

Flatpak apps share background libraries (`Freedesktop Platform`, `GNOME Platform`, `Mesa`, `VAAPI`, and codecs). You **never** need to manually guess which ones to delete—Flatpak tracks dependencies automatically.

### List only your actual installed apps *(hides technical runtimes)*
```bash
flatpak list --app
```

### Safely remove unused runtimes & orphaned SDKs *(keeps everything your apps need)*
```bash
flatpak uninstall --unused
```

### Check total disk space used by Flatpak
```bash
du -sh /var/lib/flatpak
```

---

## 🚀 Step 7: Reclaim Gigabytes of Hidden User Cache

Browser caches, package managers, and dev tools quietly accumulate gigabytes inside `~/.cache` and `~/.local/share`. Clearing cache folders will **not** delete bookmarks, passwords, or source code.

### Find the largest folders in `~/.cache` and `~/.local/share`
```bash
du -sh ~/.cache ~/.local/share/* | sort -hr | head -n 10
```
```bash
du -sh ~/.cache/* | sort -hr | head -n 15
```

### Clear browser, GNOME Software & system tool caches
> ⚠️ **Tip:** Close Firefox and Chrome first so open cache files unlock properly.
```bash
rm -rf ~/.cache/mozilla ~/.cache/gnome-software ~/.cache/debuginfod_client ~/.cache/thumbnails ~/.cache/libdnf5
```

### Clear common developer tool caches *(pip, Electron, TypeScript, Playwright)*
```bash
rm -rf ~/.cache/pip ~/.cache/electron ~/.cache/typescript ~/.cache/ms-playwright-go
```

###Prune unused pnpm store packages (If you use pnpm)
```bash
bash pnpm store prune 
```

## 🔄 Step 8: Routine Updates, Kernels & Logs

Run these commands monthly (or after major system upgrades) to keep Fedora Workstation fast, updated, and lean.

### Upgrade all packages and refresh metadata
```bash
sudo dnf upgrade --refresh
```

### Remove orphaned dependencies & clear downloaded `.rpm` cache
```bash
sudo dnf autoremove && sudo dnf clean all
```

### Check installed Linux kernels *(Fedora keeps up to 3 as a safety net)*
```bash
rpm -q kernel-core
```

### Trim old systemd logs down to 100 MB
```bash
sudo journalctl --vacuum-size=100M
```

### Prune unused Docker images & build cache *(If you use Docker)*
```bash
docker system df
```
```bash
docker system prune
```

### Verify your final free disk space
```bash
df -h /
```

## 🤝 Contributing

Contributions are always welcome! If you know other safe-to-remove bloatware packages, Fedora GNOME tweaks, or disk-cleanup commands that helped you, feel free to share them with the community.

### How to Contribute
1. **Fork** this repository.
2. **Create a new branch** for your addition or fix:
   ```bash
   git checkout -b add-cleanup-tip
   ```
3. **Update `README.md`** following the existing format (keep command blocks clean without comments so GitHub's one-click copy works smoothly).
4. **Commit and push** your changes:
   ```bash
   git commit -m "Add <your-tip-or-package> to cleanup guide"
   git push origin add-cleanup-tip
   ```
5. **Open a Pull Request** describing what the command does and which Fedora version you tested it on.

> 💡 **Safety Note for Contributors:** Please avoid suggesting commands that remove core system dependencies, bootloader files (`grub2`, `shim`, `efibootmgr`), or desktop environment essentials (`gnome-shell`, `gdm`, `NetworkManager`).

---

# archrice

My Arch Linux setup (Hyprland + Waybar), restored with one script.

## Requirements

- A fresh Arch install with a normal user account (not root) that has `sudo`
- Internet connection

## Restore

Run these exactly, from any folder:

    sudo pacman -S --needed git
    git clone https://github.com/realharshkumar/archrice.git ~/archrice
    ~/archrice/install.sh

Then reboot.

Do not move or delete `~/archrice` afterwards. The config files in `~` are symlinks pointing into it.

## What install.sh does

1. Installs `git`, `base-devel` and `stow`
2. Installs the packages in `packages/native.txt`
3. Installs `yay` and the packages in `packages/aur.txt`
4. Creates `~/Pictures/Screenshots`
5. Deletes the default `~/.bashrc` and `~/.bash_profile`
6. Symlinks everything in `home/` into `~` using stow

## Layout

- `home/`: dotfiles and scripts, mirrors `~`
- `packages/`: package lists
- `wallpapers/`: wallpapers
- `install.sh`: the installer

## Not included

- SSH/GPG keys (recreate them)
- Personal files (Documents, Downloads, etc.)

## Update the backup

    cd ~/archrice
    pacman -Qqen > packages/native.txt
    pacman -Qqem > packages/aur.txt
    git add -A && git commit -m "Update" && git push origin main

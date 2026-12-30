

Config files for my CachyOS COSMIC + Noctalia desktop rice.

## Restore / Install

1. **Install packages** (do not run `paru` with `sudo`):
   ```bash
   paru -S --needed - < pkglist.txt
   ```

2. **Clone the repository and symlink configs with Stow:**
   ```bash
   git clone https://github.com ~/dotfiles
   cd ~/dotfiles
   stow cosmic noctalia
   ```

3. **Apply changes:**
   Log out and log back in (or reboot).

> **Note:** Add your animated wallpaper video file to `~/Videos/` (or update the path in Noctalia's `mpvpaper` plugin settings) since large video files are excluded from the repository.


# ArchLinuxDotFiles

My Arch Linux rice: **Hyprland** + **Waybar** + **Rofi** + **Kitty** + **Zsh (oh-my-zsh + Powerlevel10k)**, managed with [GNU Stow](https://www.gnu.org/software/stow/).

## Screenshot

![Screenshot](screenshots/desktop.png)
<!-- TODO: add a screenshot at screenshots/desktop.png (e.g. `grim screenshots/desktop.png`) -->

## What's included

Each top-level folder is a stow package that mirrors `$HOME`:

| Package  | What it is                     | Installs to                  |
|----------|--------------------------------|------------------------------|
| `hypr`   | Hyprland (WM / compositor)     | `~/.config/hypr/`            |
| `waybar` | Status bar (+ color schemes, launch script) | `~/.config/waybar/` |
| `rofi`   | App launcher (launcher types 1–7, color schemes) | `~/.config/rofi/` |
| `kitty`  | Terminal                       | `~/.config/kitty/`           |
| `zsh`    | Zsh config (oh-my-zsh)         | `~/.zshrc`                   |
| `p10k`   | Powerlevel10k prompt config    | `~/.p10k.zsh`                |

Also included:

- `pkglist.txt`: explicitly installed native packages (`pacman -Qqen`)
- `aurlist.txt`: explicitly installed foreign/AUR packages (`pacman -Qqem`)

## Dependencies

Programs referenced by the configs:

```sh
sudo pacman -S --needed hyprland waybar rofi kitty zsh stow git curl \
  swaync awww pavucontrol dolphin eza \
  ttf-jetbrains-mono-nerd woff2-font-awesome papirus-icon-theme
```

- **Font:** [JetBrainsMono Nerd Font](https://www.nerdfonts.com/) (`ttf-jetbrains-mono-nerd`) is used by Kitty, Waybar and Rofi, and is required by Powerlevel10k (`nerdfont-v3` mode).
- **Optional:** `ttf-iosevka-nerd` is used by some of the alternate Rofi launcher styles.
- `awww` is the wallpaper daemon (started by Hyprland), `swaync` is the notification center (used by a Waybar module).

To reinstall everything I had installed:

```sh
sudo pacman -S --needed - < pkglist.txt
# AUR (with an AUR helper such as yay or paru):
yay -S --needed - < aurlist.txt
```

## Zsh setup (oh-my-zsh + Powerlevel10k)

`.oh-my-zsh` is not part of this repo, so install it first:

```sh
# 1. oh-my-zsh (KEEP_ZSHRC keeps the stowed .zshrc instead of overwriting it)
RUNZSH=no KEEP_ZSHRC=yes sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"

# 2. Powerlevel10k theme
git clone --depth=1 https://github.com/romkatv/powerlevel10k.git \
  "${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/themes/powerlevel10k"

# 3. Make zsh the default shell
chsh -s "$(which zsh)"
```

Plugins: `.zshrc` only uses `git`, which ships with oh-my-zsh, so nothing else needs to be installed.
The `lsa` alias uses `eza` (`exa` is provided by the `eza` package on Arch).

## Install with Stow

```sh
git clone https://github.com/AndrejMirchevski/ArchLinuxDotFiles ~/dotfiles
cd ~/dotfiles

# Back up / remove any existing configs first, or stow will refuse to overwrite them:
#   mv ~/.config/hypr ~/.config/hypr.bak   (etc.)
# Alternatively `stow --adopt <pkg>` pulls existing files into the repo (then check `git diff`).

stow -t ~ hypr waybar rofi kitty zsh p10k
```

Install a single package with `stow -t ~ kitty`. Remove one with `stow -D -t ~ kitty`.

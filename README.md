# hyprland rice

my hyprland setup on arch. catppuccin mocha theme.

the bar sits at the bottom of the screen, floating pill style.

> written for the hyprland releases of late 2025. newer ones changed the config format: 0.57 does not load `hyprland.conf` as it is.

## what's included

```
hypr/
  hyprland.conf         main config

waybar/
  config.jsonc          module layout
  style.css             catppuccin mocha theme
  scripts/
    mediaplayer.py      MPRIS wrapper for the media module
    launch.sh           kill and restart waybar
```

## dependencies

| tool | what it does |
|------|-------------|
| hyprland | compositor |
| waybar | status bar |
| kitty | terminal |
| swww | wallpaper daemon |
| wofi | app launcher |
| playerctl | media controls |
| grimblast | screenshots |
| hyprlock | lock screen |
| safeeyes | break reminders |
| brightnessctl | brightness keys |

install on arch:
```sh
sudo pacman -S hyprland hyprlock waybar kitty awww wofi playerctl brightnessctl
yay -S grimblast-git safeeyes
```

swww is now called awww, on arch too. change `swww-daemon` to `awww-daemon` in `hyprland.conf` if you install that one.

## setup

```sh
git clone https://github.com/mighty-baseplate/hyprland-dotfiles
cd hyprland-dotfiles

cp -r hypr ~/.config/
cp -r waybar ~/.config/
```

this overwrites your own hypr and waybar configs, so back them up first. `.zshrc` only loads `~/.local/bin/env`, add that line to yours if you need it.

then log into a hyprland session.

## keybinds

| bind | action |
|------|--------|
| `SUPER + Return` | terminal |
| `SUPER + R` | launcher |
| `SUPER + C` | close window |
| `SUPER + V` | toggle float |
| `SUPER + F` | fullscreen |
| `SUPER + arrows` or `H J K L` | move focus |
| `SUPER + ALT + L` | lock screen |
| `SUPER + ALT + J` | toggle split direction |
| `SUPER + S` | scratchpad |
| `SUPER + [1-0]` | switch workspace |
| `SUPER + SHIFT + [1-0]` | move window to workspace |
| `SUPER + ALT + R` | resize mode (use arrows, ESC to exit) |
| `SUPER + ALT + B` | toggle waybar |
| `Print` | screenshot area |
| `SHIFT + Print` | screenshot full screen |

## known issues / todo

- [ ] hyprlock config not included — lock screen won't work until you add one
- [ ] notifications need dunst or mako set up separately
- [ ] clipboard history (cliphist) uncomment in autostart + keybind to enable
- [ ] wallpaper doesn't auto-set — run `swww img <path>` after login

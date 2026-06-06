# dotfiles

My personal Linux desktop configuration — an [Omarchy](https://omarchy.org)-based
Arch setup running **Hyprland** on Wayland, tuned to balance work, gaming,
customization and performance.

## What's inside

| Component | Tool | Path |
|-----------|------|------|
| Window manager | Hyprland (Lua config) | `.config/hypr/` |
| Status bar | Waybar | `.config/waybar/` |
| App launcher | Walker | `.config/walker/` |
| Terminals | Alacritty · Foot · Kitty · Ghostty | `.config/<term>/` |
| Notifications | Mako | `.config/mako/` |
| Idle / lock / night light | hypridle · hyprlock · hyprsunset | `.config/hypr/` |

Hyprland is configured programmatically in Lua: `hyprland.lua`, `bindings.lua`,
`input.lua`, `looknfeel.lua`, `monitors.lua`, `autostart.lua`.

## Hardware

Built and tested on an Intel i5-12400F + RTX 4060 machine running CachyOS (Arch),
dual-booting via Limine. The same setup runs my local AI assistant —
see [jarvis](https://github.com/mraull1108/jarvis).

## Usage

Everything lives under `.config/`. Back up your own configs first, then symlink
or copy what you want:

```bash
git clone https://github.com/mraull1108/dotfiles ~/dotfiles
ln -s ~/dotfiles/.config/hypr ~/.config/hypr      # repeat per component
```

Or manage the symlinks with [GNU stow](https://www.gnu.org/software/stow/).

## License

MIT — see [LICENSE](LICENSE). Shared in case it's useful; use at your own risk.

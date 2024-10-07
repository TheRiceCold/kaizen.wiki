## ❄️ Nix Installation
- Try it without installing `nix run github:thericecold/kaizen`
- Nix flake profile install `nix profile install github:thericecold/kaizen`

### Flake Input Installation
1. Add this to your inputs `kaizen.url = "github:thericecold/kaizen";`
2. Install package
``` nix
{ inputs, pkgs, ... }: {
  environment.systemPackages = [
    inputs.kaizen.packages.${pkgs.system}.default
  ];
}
```
OR
install with home manager
``` nix
{ inputs, ... }: {
  imports = [ inputs.kaizen.homeManagerModules.default; ];
  programs.kaizen.enable = true;
}
```

## Manual Installation
> [!NOTE]
> I highly recommend the nix installation to not worry about the dependencies.
#### Dependencies
- [hyprland](https://github.com/hyprwm/Hyprland) - Dynamic Tiling Manager Wayland Compositor
- [ags](https://github.com/aylur/ags) - A extensive gtk shell
- [gvfs](https://wiki.gnome.org/Projects/gvfs) Virtual Filesystem support library
- [cava](https://github.com/karlstav/cava) - Audio visualizer
- [gromit-mpx](https://github.com/bk138/gromit-mpx) - Annotation Tool
- [matugen](https://github.com/InioX/matugen) - Color generation tool
- [hyprpicker](https://github.com/hyprwm/hyprpicker) - Wayland Color Picker
- [swww](https://github.com/LGFae/swww) - Animated Wallpaper Daemon
- [grim](https://sr.ht/~emersion/grim/) - Screenshot tool
- [slurp](https://github.com/emersion/slurp) - Region Selector
- [swappy](https://github.com/jtheoof/swappy) - Snapshot editing tool
- [ydotool](https://github.com/ReimuNotMoe/ydotool) - Command-line automation tool
- [brightnessctl](https://github.com/Hummer12007/brightnessctl) - Read and control brightness
- [cliphist](https://github.com/sentriz/cliphist) - Clipboard history manager
- [hyprshade](https://github.com/loqusion/hyprshade) - Hyprland shade configuration tool
- [wl-screenrec](https://github.com/russelltg/wl-screenrec) - High performance screen recorder

#### Setup configuration with ags
``` bash
git clone https://github.com/thericecold/kaizen
cp -r kaizen/desktop ~/.config/ags
ags -c ~/.config/ags/config.js
```

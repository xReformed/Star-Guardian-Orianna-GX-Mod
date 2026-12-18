<p align="center">
  <img src="icon_512.png" alt="Star Guardian Orianna" width="160">
</p>

<h1 align="center">Star Guardian Orianna — Opera GX Mod</h1>

<p align="center">
  Starlit wallpapers, a blue theme, a neon cursor and soft starlight shaders for Opera GX.
</p>

---

## Features

| Part | What it adds |
| --- | --- |
| **Wallpaper** | Animated dark wallpaper and a static light wallpaper |
| **Theme** | *Star Guardian Blue* accent colors for dark and light mode |
| **Cursor** | *Neon Arrow* pointer and hand cursor |
| **Shaders** | *Starlight* (animated), *Fallen Star* (animated) and *Nightfall* (static) |
| **Font** | Nunito SemiBold for browser headers |
| **App icon** | Star Guardian Orianna app icon |
| **Web styles** | *Focus glow*: a pulsing blue glow on text boxes, blue text selection, a soft glow when you hover over buttons and linked images, and star-blue scrollbars. It changes only colors and glows, never page layout. |

## Installation

### Load from source (for testing or development)

1. Download or clone this repository.
2. In Opera GX, open `opera://mods/manage`.
3. Turn on **Developer mode**.
4. Click **Load unpacked mod folder** and select the `sg-orianna-gx` folder.
5. Pick the wallpaper, theme, cursor and shader you want from the GX Mods settings.

## Optional addon: click and typing sparkles

If you want more effects, download the
[Star Guardian Orianna GX Mod Addon](https://github.com/xReformed/sg-click-sparkles).
It adds:

- **Click sparkles:** a burst of blue stars wherever you click
- **Typing sparkles:** a small twinkle on each letter as you type it
- **On/off switches:** a toolbar popup with a switch for each effect

The effects also work inside embedded parts of pages, such as comment boxes and video players,
and turn themselves off when your system's "reduce motion" setting is on.

To install it:

1. Download or clone the addon:
   ```
   git clone https://github.com/xReformed/sg-click-sparkles.git
   ```
2. In `opera:extensions` (with **Developer mode** on), click **Load unpacked** and select the
   `sg-click-sparkles` folder.
3. Click the puzzle-piece icon at the top right of Opera GX and pin
   **Star Guardian Orianna GX Mod Addon**. Click its star icon to switch effects on or off.

See the [addon's README](https://github.com/xReformed/sg-click-sparkles#readme) for settings
you can adjust.

## Project structure

```
sg-orianna-gx/
├── manifest.json    # Mod definition: lists every part the mod loads
├── icon_512.png     # Mod icon
├── app_icon/        # Browser app icon
├── cursor/          # Neon Arrow cursor and its preview
├── fonts/           # Nunito font files and their license (OFL.txt)
├── shader/          # Starlight, Nightfall and Fallen Star shaders
├── wallpaper/       # Dark (animated) and light wallpapers
├── webmodding/      # focus-glow.css, applied to all websites
├── keyboard/        # Keyboard sounds from the template (not used yet)
├── music/           # Background music from the template (not used yet)
└── sound/           # Browser sounds from the template (not used yet)
```

To change what the mod loads, edit `manifest.json`.

## Credits

- Mod by **xReformed**
- Built from the Opera GX Mod Template
- [Nunito](https://github.com/googlefonts/nunito) font by The Nunito Project Authors, licensed under the SIL Open Font License 1.1 (see `fonts/OFL.txt`)

## Disclaimer

This is an unofficial fan project. It is not endorsed by or affiliated with Riot Games. *Star Guardian*, *Orianna* and *League of Legends* are trademarks of Riot Games, Inc.

## License

See [`license.txt`](license.txt).

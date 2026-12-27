<p align="center"><img src="docs/logo.png" alt="ZhiThemes logo" width="200"></p>

# ZhiThemes — PS5 14.XX Fork

> [!IMPORTANT]
> **Unofficial modified fork** of [**ZhiThemes by Zhi**](https://github.com/itsRealZhi/ZhiThemes) (`v0.1.1-alpha`, build 451), updated to run on **PS5 firmware 14.00 – 14.42** (tested and confirmed working on **14.40** with `elnino` + `kstuff-ng`).
>
> All credit for ZhiThemes goes to **Zhi** ([itsRealZhi/ZhiThemes](https://github.com/itsRealZhi/ZhiThemes)). This fork makes **no functional changes** to the theme engine, web editor, or ShellUI features — it only updates the build toolchain/SDK so it works on 14.XX firmwares.

**Custom themes for the real PS5 Home screen.** Made by **Zhi**.

This is not an app that looks like the PS5 menu. ZhiThemes changes the **real ShellUI**, the actual Home you use every day: your games row, your folders (**folders** on the PS5 Home), the top bar, the game hub, Settings and Trophies. You keep using your PS5 like always, it just looks the way you want.

> **No system files are changed.** Everything happens in memory. Reboot without the payload and your PS5 is 100% stock again.

<p align="center"><img src="docs/images/loop.gif" alt="ZhiThemes themes running on a PS5" width="100%"></p>

## What changed in this fork (vs. upstream `v0.1.1-alpha`)

- **PS5 14.00 – 14.42 support:** compiled against the latest [`ps5-payload-dev/sdk`](https://github.com/ps5-payload-dev/sdk) (including commits `d981b98` for **14.40** and `dfcd88c` for **14.42** kernel offsets).
- **Fork version label:** identifies itself as `0.1.1-alpha-14xx-fork` in notifications, the web editor, and logs (while preserving the `"ZhiThemes by Zhi"` attribution per `NOTICE`).
- **Upstream auto-updater disabled:** background update checks against `itsRealZhi/ZhiThemes` are disabled in `zt_update.cpp` so upstream releases without 14.40/14.42 support do not overwrite this fork.
- **Automated CI builds:** added [`.github/workflows/build.yml`](.github/workflows/build.yml) to build both `ZhiThemes.elf` (release) and `ZhiThemes-diag.elf` (diagnostic) on Ubuntu 24.04 with LLVM/Clang 18 and fresh `ps5-payload-dev/sdk`.

## Firmware compatibility

### Confirmed working

- [x] PS5 firmware **14.40** (confirmed working with `elnino` + [`kstuff-ng`](https://github.com/EchoStretch/kstuff-ng))
- [x] PS5 firmware **9.00 – 13.60** (upstream)
- [x] PS5 firmware **4.03, 6.02, 7.00** (upstream)

### Built-in SDK support (untested in this fork)

- [ ] PS5 firmware **14.00 – 14.23, 14.42** (kernel offsets included from `ps5-payload-dev/sdk`; reports welcome)

> [!NOTE]
> If something does not apply on your firmware, enable **Debug mode** in the editor (`Info > Logs`) and attach the generated report from **Report a problem…** to an issue.

## What it can do

- **Game folders on the Home, built from scratch:** group your games, give each folder a name, an icon and mosaic covers, and open it right there in the games row.
- **Vertical 2:3 covers** like a real game library, or square tiles, and a **Steam-style wide tile** for the focused game. Up to **20 games** in the row.
- **Custom covers, backgrounds and logos per game**, uploaded or searched on **SteamGridDB** straight from the editor.
- **Animated covers and backgrounds**: the focused game moves, and animated game backgrounds can be found on motionbgs.com from the editor.
- **Custom wallpaper**: a picture or an `.mp4` video (fills the screen) playing behind the Home, Settings and Trophies, plus 23 particle styles (snow, sakura, rain, starfield…).
- **Custom system font**, applied without a reboot.
- **Customizable top bar**: tabs with names or icons, extra tabs (*Recently played*, *Favourites*, *Never played*), and buttons for **Power**, **Trophies** and **controller battery**.
- **Focus frame**, colours, game logos, custom clock, animated avatar, animations, and themed **Settings** and **Trophies**.
- **28 system languages** for ZhiThemes menus and messages.
- **Live web editor** on `http://<PS5-IP>:4444` from any PC, phone or tablet on the same network.

<p align="center">
  <img src="docs/images/home.png" alt="A themed PS5 Home" width="49%">
  <img src="docs/images/steam-tile.png" alt="Steam-style wide tile on the focused game" width="49%">
</p>
<p align="center">
  <img src="docs/images/folderClosed.png" alt="A game folder on the Home" width="49%">
  <img src="docs/images/folderOpen.png" alt="An open game folder" width="49%">
</p>
<p align="center">
  <img src="docs/images/Settings.png" alt="Themed Settings" width="49%">
  <img src="docs/images/trophies.png" alt="Themed Trophies" width="49%">
</p>

## Requirements

- A jailbroken PS5 with **`kstuff` / `kstuff-ng`** loaded and an ELF loader (e.g. `elfldr` / Payload Manager).
- **Do not run alongside other HEN payloads** (such as `etaHEN`, `OnionHEN`, `AniketosHEN`, etc.) — they also hook ShellUI and will conflict. Use `kstuff` / `kstuff-ng` + an ELF loader only.
- A PC, phone or tablet on the same network as the PS5, with a web browser.

## Installation & Quick Start

1. Download **`ZhiThemes.elf`** from [**Releases**](https://github.com/Paloxa/ZhiThemes-14.XX/releases) (or the latest build artifact in [**Actions**](https://github.com/Paloxa/ZhiThemes-14.XX/actions)).
2. Send `ZhiThemes.elf` to your PS5 after loading `kstuff` / `kstuff-ng`.
3. After a few seconds the PS5 shows **"Welcome to ZhiThemes 0.1.1-alpha-14xx-fork … Open `<PS5-IP>:4444`"**.
4. Open `http://<PS5-IP>:4444` in your browser to customize your theme, or press **Options** on any tile on the Home and open **🎨 ZhiThemes > Themes** to install `.ztheme` packs from USB.
5. **Autoload:** add `ZhiThemes.elf` to your Payload Manager autostart or `autoload.txt` **after** `kstuff-ng` (with a 3–5 s delay). Your themes and settings stay saved in `/data/ZhiThemes/`, and Rest Mode preserves the active theme.

> **Safe mode:** if a theme ever breaks the Home, ZhiThemes disables it after two crashes within 3 minutes — or plug in a USB drive containing an empty file `ZhiThemes/no_theme`.

## Building from source

GitHub Actions automatically builds `ZhiThemes.elf` and `ZhiThemes-diag.elf` on every push to `main` (see [`.github/workflows/build.yml`](.github/workflows/build.yml)).  
For local Linux / WSL2 builds, see [docs/BUILDING.md](docs/BUILDING.md) — make sure to use **LLVM/Clang 18** and a recent `ps5-payload-dev/sdk` with 14.40/14.42 support.

## Documentation

| | |
|---|---|
| [docs/INSTALL.md](docs/INSTALL.md) | Install, remove, files on the PS5 |
| [docs/THEMES.md](docs/THEMES.md) | Make, save and share themes (`.ztheme`) |
| [docs/LOGS.md](docs/LOGS.md) | Logs, debug mode, reporting problems |
| [docs/BUILDING.md](docs/BUILDING.md) | Build `ZhiThemes.elf` from source |
| [CHANGELOG.md](CHANGELOG.md) | Upstream version history |

## Credits and license

- **Original project:** **ZhiThemes by Zhi** — https://github.com/itsRealZhi/ZhiThemes ([Support Zhi on Ko-fi](https://ko-fi.com/zhi))
- Built on [OnionHEN](https://github.com/aydencharles/onionHEN) by aydencharles and contributors, with features adapted from [AniketosHEN](https://git.etawen.dev/Alex0/AniketosHEN) by xS3Cx and contributors (GPL-3.0). See [CREDITS.md](CREDITS.md).
- PS5 14.00–14.42 kernel offsets via [`ps5-payload-dev/sdk`](https://github.com/ps5-payload-dev/sdk).

ZhiThemes is free software under the **GNU GPL v3** ([LICENSE](LICENSE)), with an additional term under section 7(b) ([NOTICE](NOTICE)): forks and redistributions must keep the author attribution **"ZhiThemes by Zhi"** and clearly state that they are modified versions.

Not affiliated with or endorsed by Sony Interactive Entertainment. "PlayStation" and "PS5" are trademarks of their owners. Use at your own risk.

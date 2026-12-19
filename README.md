# Beijing Subway · Line 1

A 3D railway simulator of the classic Beijing Subway Line 1 (Pingguoyuan to Sihui East, plus the western mountain climb to Fushouling and Gaojing, Gucheng Depot, and Sihui Depot) for macOS (Apple Silicon & Intel) and Windows (x64).

## Download & Install

- **macOS (Apple Silicon & Intel):** Download **`Beijing-Line-1-v0.8.0-macOS.zip`** from the [Latest Release (v0.8.0)](https://github.com/Hyperloop001/beijing-subway-public/releases/latest).
  Unzip it and open **Beijing Line 1.app**. If macOS Gatekeeper warns that the app is from an unidentified developer, right-click **Beijing Line 1.app** → **Open** (or run `xattr -cr "Beijing Line 1.app"` in Terminal).
- **Windows (x64):** Download **`Beijing-Line-1-v0.8.0-Windows.zip`** from the [Latest Release (v0.8.0)](https://github.com/Hyperloop001/beijing-subway-public/releases/latest).
  Unzip it and run **Beijing Line 1/Beijing Line 1.exe** (keep `Beijing Line 1.pck` in the same folder). If Windows SmartScreen warns about an unrecognized app, click **More info** → **Run anyway**.

## Releases

| Version | Date | Download | Notes |
| --- | --- | --- | --- |
| **v0.8.0** | 2026-12-19 | [macOS](https://github.com/Hyperloop001/beijing-subway-public/releases/download/v0.8.0/Beijing-Line-1-v0.8.0-macOS.zip) · [Windows](https://github.com/Hyperloop001/beijing-subway-public/releases/download/v0.8.0/Beijing-Line-1-v0.8.0-Windows.zip) | Add Windows (x64) release alongside macOS universal, bundled Noto Sans SC font, and Delete/Backspace emergency brake |
| **v0.7.2** | 2026-12-19 | [Beijing-Line-1-v0.7.2-macOS.zip](https://github.com/Hyperloop001/beijing-subway-public/releases/tag/v0.7.2) | Improve control labels and remove L hotkey |
| **v0.7.1** | 2026-12-18 | [Beijing-Line-1-v0.7.1-macOS.zip](https://github.com/Hyperloop001/beijing-subway-public/releases/tag/v0.7.1) | macOS universal release (Apple Silicon & Intel) |
| **v0.7** | 2026-12-18 | [Beijing-Line-1-v0.7-macOS.zip](https://github.com/Hyperloop001/beijing-subway-public/releases/tag/v0.7) | Initial public macOS universal release (Apple Silicon & Intel) |

## Getting Started

Adjust **Volume** and **Graphics** on the main menu, then select **Enter game** or press **Return**.

- **First trip:** You start on Gucheng road 6 with inspection sets **J01** and **J02** coupled together (cab **J011** selected). Press **1** for the cab, then **G** for automatic driving or **A** to pull out manually.
- **Passenger trains:** Open **M → Trains** and choose a cab (such as **S4011** in Sihui bay 24), press **M** to close the map, and press **G** to depart.
- **Jump anywhere:** Press **N** to place your train at any of the 25 stations or free depot sidings.
- **Pause / Menu:** Press **P** to pause movement, or **Esc** to return to the main menu.

## Controls

| Key or gesture | Action |
| --- | --- |
| `1–5` / `C` | Cab, orbit, chase, trackside, free flight / cycle cameras |
| `R` / Middle click | Reset camera view |
| Left drag / `Shift` + drag | Orbit or look around / pan focus along train & adjust height |
| Scroll / Right drag / `+` / `−` | Camera distance or seat position / optical zoom |
| Arrow keys, `Q` / `E` | Fly in free camera, lower / raise (`Shift` for speed) |
| `A` / `D` / `X` / `Delete` or `Backspace` | Power / brake / coast / emergency brake |
| `W` / `S` / `B` | Direction (Fwd / N / Rev) in coast / switch cab (while stopped) |
| `T` / `G` | Open or close doors (while stopped) / auto drive |
| `J` | Toggle next track switch |
| `Z` / `H` (`Shift + H`) | Toggle power for selected set / cycle head and tail lamps |
| `Space` / `V` | Horn / mute |
| `M` | **Control Map** — switches, couplers, change trains (zoom in to couple/uncouple) |
| `N` | **Locations** — view all stations & depots and place current train there |
| `F` / `P` / `Tab` | Hide HUD / pause / sim speed (`×1`, `×2`, `×4`) |
| `F1` or `/` / `Esc` | Show or hide controls / confirm return to main menu |

## Highlights

- **25 stations:** All 23 classic Line 1 stations from Pingguoyuan to Sihui East (30.44 km) with individual station finishes, plus Fushouling (52) and Gaojing (53) on the western climb.
- **Two full depots:** Gucheng Depot (15 shed roads, staff station 16–17, maintenance hall 18–20) and Sihui Depot (four-track throat, reversing roads, bays 17–26).
- **Fleet & coupling:** Two 3-car inspection sets (`J01`, `J02`) and seven 6-car DKZ4 passenger sets (`S401`–`S429`) with working cabs, per-car power/doors, and free coupling/uncoupling on the live map.
- **Signals, lighting & audio:** Three-aspect block signalling, Beijing day/night clock, tunnel/station lighting transitions, and synthesized VVVF traction, air brakes, horn, rail joints, and curve squeal.

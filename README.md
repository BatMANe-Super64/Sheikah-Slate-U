# Sheikah Slate U

**Dual-Screen Experience for Breath of the Wild.**

*An unofficial Wii U Aroma plugin by Super64.*

With Hyrule on the TV, the GamePad becomes Sheikah Slate.
With Sheikah Effects.

Sheikah Slate U transforms the Wii U GamePad into the responsive, interactive piece of Sheikah technology that the gamepad was always meant to be. Navigate the world, manage equipment and use the Slate's abilities with a second screen that adapts naturally to gameplay.

[Download Sheikah Slate U — latest release](https://github.com/BatMANe-Super64/Sheikah-Slate-U/releases/latest) · [Release history](https://github.com/BatMANe-Super64/Sheikah-Slate-U/releases)

[![Support Super64 on Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/super64)

If you enjoy Sheikah Slate U and would like to support its continued development, donations are always appreciated and entirely optional.

## Features

### Live Sheikah Slate map
- Full-screen, live 854×480 GamePad presentation using the game's native terrain and markers.
- Native 854×480 internal map render target, with a fixed resolution across zoom levels to avoid render-target reallocations during zoom transitions.
- Higher-resolution native terrain textures across all four zoom levels, providing clearer landforms, buildings, roads and contour lines without artificial sharpening.
- Balanced terrain texture sizes from farthest to closest zoom: 200×200, 560×560, 2000×2000 and 2000×2000.
- Corrected map aspect ratio and improved full-screen GamePad coverage.
- Stable map presentation during wider zoom transitions, with retained map frames preventing intermittent placeholder flicker.
- Touch-controlled zoom, interactive landmarks and destination selection.
- Retains the last outdoor map inside mapless shrines so you always know where you entered.
- Returns to the live map automatically after leaving interiors or menus.
- Live player position and heading indicator on the north-up map.
- Native terrain contours, roads, water, landmarks and elevation detail for genuinely useful navigation.
- GamePad map zoom follows the native minimap, with adjacent-level changes and no unwanted jump to the widest view.
- Touch **+ / −** controls change zoom directly on the GamePad.
- Native map-marker identities drive location selection, including shrines, towers, villages and stables where supported.
- Live glowing pins and custom stamps are displayed alongside native landmarks.
- Configurable GamePad breathing: Off (100% brightness), Soft (75–100%), Reduced (50–100%) or Original, with Off preventing idle fading to black.

### Touchscreen pins and stamps
- Tap empty terrain on the live GamePad map to open the native full-screen map, automatically navigate to the tapped location and open the pin/stamp selection dialogue.
- Select pin and stamp types directly with the touchscreen; native controller selection remains available.
- Tap a supported existing glowing pin to navigate toward its location in the full-screen map for route planning.
- Placed markers appear on the live map after returning to gameplay.
- If a fast-travel destination is already selected, tapping empty terrain cancels that selection instead of opening the placement dialogue.
- Smooth automatic cursor steering and deceleration at all four live-map zoom levels, including improved departure from the player marker and passage around nearby landmark selection points.

### Touchscreen fast travel
- Tap an eligible travel destination directly on the GamePad map.
- Press **A** to travel or **B** to cancel.
- The native travel confirmation interface is suppressed during Slate-initiated travel, keeping the TV focused on gameplay.
- The game still enforces its own travel eligibility and restrictions.
- A single confirmation on the GamePad completes the warp without a second on-TV confirmation.
- Touch empty terrain to clear the selected destination, just like pressing **B**.
- Native travel confirmation artwork and selection highlights are suppressed for Slate travel, rather than obscuring the adventure.
- Selecting a new destination after cancellation remains possible.

### Touchscreen inventory
- Open the inventory with **+** and interact with it directly on the GamePad.
- Tap weapons, bows, arrows, shields or armour to equip them.
- Native action verification is retained; the intervening Equip dialogue is visually suppressed for automatic equipment.
- Ordinary controller-operated inventory menus remain available.
- Press **B** to return to gameplay.
- Inventory screens are mirrored to the GamePad while the original TV inventory and live Link equipment preview remain available.
- Tap an inventory slot to select the item directly, without navigating the grid with the D-pad.
- One-tap equipment covers weapons, bows, arrows, shields and armour; tapping already equipped gear is not an automatic unequip action.

### Interactive fullscreen map
- Open the world map with **−** on the GamePad.
- The map opens at its closest zoom level, extending the live map experience.
- Touch locations to move the native map selection.
- Touch-based map positioning works through the native map interface, making the full-screen map feel like a continuation of the live Slate map.
- Improved cursor tracking and smooth deceleration for touchscreen navigation.

### Dual input — touchscreen and native controls
- Both the fullscreen world map and inventory support touch interaction **alongside the original physical controls**.
- Native buttons, D-pad and analogue sticks remain available for map navigation, inventory selection and ordinary menu actions.
- Switch naturally between touch and physical input without changing modes or disabling either input method.

### A responsive Slate
- Blue sensor pulses follow the native sensor's activity.
- Rune-specific colour feedback for Magnesis, Stasis, Cryonis and both Remote Bombs.
- Held bombs pulse; detonation produces an immediate blue flash followed by a longer fade.
- Activating the Camera rune mirrors the live view to the GamePad for photography.
- Loading screens are mirrored during supported transitions, with the live map returning automatically.

### Cinematic loading and scene transitions
- **Mirrored loading screens on the GamePad**, including initial save loading and fast travel, during supported native loading sequences.
- Loading presentation transitions back to the live map as gameplay resumes, rather than leaving the TV mirror on the GamePad.
- Eliminated marker-layer flickering when returning from the full-screen map or inventory.
- Shrine entry and exit preserve navigation context with the last outdoor map when no live interior map is available.
- The original “Touch here to play on the GamePad” screen is replaced by the Slate experience when the plugin is active.
- Native touchscreen switching to GamePad-only gameplay is suppressed, while touchscreen map and inventory interaction remain available.

### Sheikah Sensor
- Blue map pulses respond to the native sensor activity with timing tuned on real hardware to the audible sensor beeps.
- The pulse rate adapts to the sensor's activity, helping the player narrow down tracked targets.
- When detection stops, the Slate returns to its configured GamePad brightness and breathing setting.

### Sheikah Effects — Rune feedback
| Rune | GamePad response |
| --- | --- |
| Round Remote Bomb | Blue pulsing while held; immediate blue flash on detonation |
| Square Remote Bomb | Blue pulsing while held; immediate blue flash on detonation |
| Magnesis | Magenta pulsing during supported use |
| Stasis | Golden-yellow pulsing during supported use |
| Cryonis | Cyan pulsing during supported use |
| Camera | Live camera view mirrored to the GamePad while active |

Both bomb detonation flashes use a sustained 650 ms envelope with an immediate full-strength blue impact and smooth fade.

### Optional Slate Pro HUD
Enjoy a less cluttered TV while keeping the live interactive map on the GamePad. Enable **Slate Pro HUD (game HUD:PRO)** in Aroma and leave the game's own HUD setting on **Normal**. The plugin hides selected native HUD elements without disabling the underlying map and sensor logic.
- The TV minimap is suppressed in Slate Pro HUD mode while the native map source remains live on the GamePad.
- Sensor and rune feedback continue on the Slate.
- The option can be toggled in Aroma without changing the game's own HUD settings.

### Aroma integration
- Enable or disable Sheikah Slate U exclusively through the Aroma plugin configuration menu.
- Automatic activation at title launch once enabled, including supported early loading transitions.
- Persistent enable, Slate Pro HUD and GamePad breathing preferences across launches.
- Initial “Sheikah Slate U : active” notification; temporary test options, diagnostic recording, SD trace writers and diagnostic filesystem hooks are removed.

## Installation

1. You need a Wii U running **Aroma** and a compatible Wii U copy of *The Legend of Zelda: Breath of the Wild* updated to v208.
2. Download the latest build artifact and extract `SheikahSlateU.wps`.
3. Remove any older `MapProbe.wps` or duplicate Sheikah Slate U plugin from your SD card.
4. Copy **only** `SheikahSlateU.wps` to `sd:/wiiu/environments/aroma/plugins/`.
5. Start Aroma, open its plugin configuration menu (**L + Down + Minus** on the GamePad), and enable **Sheikah Slate U**.
6. Launch Breath of the Wild. An activation notification confirms the plugin is enabled.

The plugin is disabled on first use and remembers your enabled, Pro HUD and GamePad breathing preferences across sessions.

## Controls

| Input | Action |
| --- | --- |
| Touch **+ / −** on the live GamePad map | Zoom in / out |
| Tap an eligible destination | Select a fast-travel destination |
| **A / B** | Confirm / cancel selected travel |
| Tap empty map terrain (travel selected) | Cancel the travel selection |
| Tap empty map terrain (no travel selection) | Open the full-screen map at the tapped location and select a pin or stamp |
| Tap a supported glowing pin | Navigate to its location in the full-screen map |
| Tap a pin or stamp type | Select it in the native placement dialogue |
| Physical **−** | Open interactive fullscreen world map |
| Physical **+** | Open touchscreen inventory |
| Tap supported equipment | Equip the selected item |
| **B** | Return from the native menu |

All normal in-game controls and native manual inventory choices remain available. The fullscreen map and inventory retain native button and joystick navigation alongside touchscreen interaction.

## How it works

Sheikah Slate U builds on the game's existing native UI and rendering pipeline. Instead of rendering Hyrule a second time, it redirects and reuses the native map target, native marker draws and the existing GamePad presentation path.

- No separate full-map rendering pass.
- No GPU readback or continuous framebuffer-to-CPU texture conversion.
- No continuous marker enumeration for touch selection.
- Fixed native 854×480 map target with native cache handoff reuse where possible.
- Higher-detail terrain selected from existing game texture families through the native resource-selection path; no custom map assets or separate terrain renderer.
- Native equipment and travel validation, rather than direct save-data or inventory modifications.
- No diagnostic SD log output or trace-recording shortcuts in the release build.
- Reuses native menu and loading scan presentation with existing game-owned input handling.
- Fixed map resolution avoids reallocations and render-target changes during ordinary zooming.
- Real-hardware testing reported no noticeable gameplay slowdown in normal live-map use.

The native GamePad-resolution map target has a higher raster workload than the original 192×192 map, and higher-resolution terrain textures may increase resource usage. Zoom-control artwork uses a small amount of existing-pipeline drawing. The aim is a smooth, low-overhead experience, not a claim that all rendering is free.

## Compatibility

- Wii U hardware, Aroma / WUPS.
- Designed for the Wii U v208 game update; native signature checks protect unsupported executable layouts.
- Real-hardware tested throughout development. Other regions, languages and every dungeon state have not all been individually verified.
- One-tap equipment currently verifies the native English Equip option. Other languages are not guaranteed.
- **v0.1.22 regression testing: PASS on real Wii U hardware.** All implemented features passed the final hardware test.
- v0.1.23 removes the temporary in-game activation shortcut; the saved Aroma setting exclusively controls activation.
- v0.1.25 resolves a critical NPC dialogue bug, restoring D-pad choice navigation and A confirmation.
- v0.1.84 hardware testing confirmed smooth automatic cursor navigation at all four live-map zoom levels and improved terrain quality with no noticeable gameplay slowdown.
- v0.1.86 removes temporary diagnostic and logging features from the release configuration.

This is a standalone plugin; Quick Resolution is not required. The two plugins can complement each other.

## Known limitations

**To enable Pro Mode HUD, do not use the in-game HUD setting.** Instead, enable it through the Sheikah Slate U Aroma plugin configuration menu. Leave the game's HUD setting on Normal.

- Dedicated Divine Beast map behaviour is not yet fully tested.
- The game may decline travel or equipment actions when its native restrictions apply.
- Visual transitions may vary with game state; unsupported layouts fall back to safer native behaviour.

## Credits

Developed by **Super64**.

Built using the Wii U homebrew ecosystem, Aroma, WUPS, WUT and FunctionPatcher, with research informed by the Wii U GUI documentation in [Cemu graphic packs](https://github.com/cemu-project/cemu_graphic_packs) and [WiiXLaunch BOTW](https://github.com/BladesawStudios/wiixlaunch-botw).

Special thanks to the [ZeldaRET Breath of the Wild decompilation project](https://github.com/zeldaret/botw) and its contributors for their invaluable reverse-engineering research.

**License:** GPL-3.0.

Sheikah Slate U is an independent homebrew project. It is not affiliated with, endorsed by, or distributed by Nintendo. No game files are included.

---

**The GamePad is no longer a secondary display. It's your Sheikah Slate.**

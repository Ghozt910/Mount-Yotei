# Mount Yotei

### by: Ghozt910

**v0.1.5b · Beta**

A controller-operated PS5 mod menu for **Ghost of Yōtei**. Customize gameplay, manage inventory, adjust the world and record cinematic camera shots from one combined ELF.

![Mount Yotei main menu in live gameplay](main-menu.png)

*Real gameplay capture from the 10.01 development console, December 14, 2026. The screenshot shows the interface, not verification of every option.*

## What changed since v0.1.0b

- **Ghost Flowers (NG+):** Inventory → Resources, below Flowers and above Sake. Includes custom amount controls, the 999,999 lock and All resources support. The live menu/balance and offline amount checks passed; currency was not changed during the live check.
- **Charm descriptions:** all 125 listed charms have effect descriptions. Long help cycles through readable whole-word pages every six seconds.
- **Experimental Ghozt Walker:** guided destination/NPC following, nearby combat handoff, route resumption, arrival/obstruction stopping, manual-input pause and R2 stop. Current-objective information is connected to the guided planner. Full story/Platinum completion is unfinished.
- **Auto Fight:** changes to excessive guarding, counter windows, pressure dodges, target validation, guarded approach and bounded weapon-selector recovery. Newest tactics still need broader hostile-encounter testing.
- **Startup/menu fixes:** renderer-port collision fix, protocol consistency checks and expanded resource/status validation.

Read the full [release notes](RELEASE-NOTES.md) and [feature status](FEATURE-STATUS.md).

## Working and unfinished features

✅ = observed or tester-confirmed; 🟡 = implemented with limits; ❌ = unfinished.

| Status | Feature | Current scope |
| --- | --- | --- |
| ✅ | Menu / controls / appearance | Touchpad surface double-tap, navigation, resizing, fonts and complete closing checked. |
| ✅ | Money / resources | Custom amounts and refills tested. Ghost Flowers added for NG+; unavailable balances show --. |
| ✅ | Ammo / no reload | Tested with Tanegashima, Tanzutsu, Hankyu and Yumi. |
| ✅ | Techniques / Ghost Stance | Altar/Wolf learning and Stance refill confirmed. |
| ✅ | Clock / time | Digital/analog clock, position, size, fitted background and time selection checked. |
| ✅ | Character visuals | Clean removes mud; character and equipped gear fade together. |
| ✅ | FOV / cinematic camera / Spyglass | User confirmed working. |
| ✅ | Graphics overrides | 50 FPS reported in testing; actual performance depends on the scene. |
| ✅ | Custom-pin Travel | Working with tested destinations and OFF/ON behavior; improvements remain planned. |
| ✅ | Rain / wind / transitions | Rain, strong wind, splashes and gradual weather/camera stopping confirmed. |
| 🟡 | Unlocks / map reveal | Story prerequisites and individual entries still need checks. Reveal Map can fail on the first press and succeed on the second. |
| 🟡 | Auto Fight | Attacks, R2 stop and unarmed-to-Katana recovery observed. Latest guard/recovery tactics need more live checks. |
| 🟡 | Ghozt Walker guided mode | Goal/NPC following and arrival stopping observed. Interactions, climbing, choices and some destinations require help. |
| 🟡 | Movement / other player options | Super Jump, Super Run, No clip, routes, Spirit, slow motion, detection and frost need broader coverage. |
| ❌ | Full completion automation | Automatic story, side quests, offline DLC and Platinum completion are unfinished. |
| ❌ | Advanced combat | Item-aware throwables, dropped-weapon pickup, every-technique tactics and reliable unprotected survival are unfinished or unverified. |
| ❌ | Requested snow / lightning | White accumulation over ground, trees and roofs, and reliable thick sky-wide 1–2 second lightning are unfinished. |

## Loading guide and gameplay showcase

[**Watch the Skylar-narrated showcase on YouTube**](https://youtu.be/4K89vWErdsQ) · [Download the MP4](https://github.com/Ghozt910/Mount-Yotei/releases/download/v0.1.0b/Mount-Yotei-v0.1.0b-Skylar-Showcase.mp4)

The 7:51 video demonstrates the earlier v0.1.0b release: loading, controls, movement, visual effects, inventory, weather, cameras and Spyglass. Narration: **Cartesia Skylar – Friendly Guide (Sonic 3.6)**. Auto Fight and Ghozt Walker are menu previews in that recording. It is not a demonstration of every v0.1.5b change.

## Compatibility

Game build: **PPSA26344 / 02.002.000**. Firmware **10.01** was development-tested;
**FAT 7.01** is user-reported working; firmware **13.60** has additional live tests.
Other combinations remain unverified.


| Component | Tested scope |
| --- | --- |
| PS5 FAT, firmware 7.01 | User reported the menu working; detailed feature checks pending |
| PS5, firmware 10.01 | Development-tested configuration |
| PS5 Pro, firmware 13.60 | Selected menu, movement, visual and camera demonstrations recorded |
| Firmware 13.60, additional tests | Standalone startup/menu, guided movement and Travel tested on selected consoles |
| Game | PPSA26344 / 02.002.000 |

These tests do not establish every model, feature or firmware between those versions. Other combinations, including full Slim-specific coverage, remain unverified. An existing compatible homebrew environment, ELF loader and debug service are required and are not included.

## Quick start

1. Start your debug service and open the supported game in normal gameplay.
2. Load **Mount-Yotei-v0.1.5b.elf** with your existing loader.
3. **Double-tap the touchpad surface** to open/close. Do not click it down. The old L1 + Square opener is disabled.
4. **D-pad** selects/changes values, **X** applies, **Circle** returns or closes from the main page.
5. **R2 stops Auto Fight, Ghozt Walker, auto movement and cinematic camera modes.**

See [HOW-TO-LOAD.md](HOW-TO-LOAD.md). Use Settings → Stop and unload mod before replacing an active instance.

## Menu sections

- **Player:** health, combat, stealth, movement, techniques and character effects.
- **Inventory:** money, resources, ammunition, category/individual equipment unlocks and shop stock.
- **Auto:** walking, running, horse riding, Auto Fight and experimental Ghozt Walker.
- **World:** time, weather and map options.
- **Misc:** camera, cinematic shots, Spyglass and Travel.
- **Settings:** menu appearance, clock/waypoint displays, controls, graphics and saved preferences.

## Important beta limits

Unlock actions can change inventory/progress; back up your save first. A named option or passing offline test does not prove every story state works. Explicit time changes can cause exposure flashes; wet-ground/water effects are inconsistent. **Save settings stores mod preferences; automatic GAME saving is not included.** Ghozt Walker is not a start-to-Platinum player.

## Credits and license

Project direction, menu design and gameplay testing: **Ghozt910**. Development assistance: **OpenAI Codex**.

See [CREDITS.md](CREDITS.md), [BUILDING.md](BUILDING.md), [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) and [LICENSE](LICENSE). Code is GPL-3.0-or-later; third-party material retains its own terms. Independent project; not affiliated with Sony Interactive Entertainment or Sucker Punch Productions.

## Report a bug

[Open a GitHub bug report](https://github.com/Ghozt910/Mount-Yotei/issues/new?template=bug_report.yml). Include your firmware, console model, game build, reproduction steps and expected/actual behavior. A screenshot or short clip helps; remove private addresses and account details.

## Support

Enjoy my mod menus? ☕ Support my work and help keep the updates coming. Thanks for your support! 👻

[![Support on Ko-fi](assets/ko-fi-support.svg)](https://ko-fi.com/ghozt910)

Scan the QR code to support **Ghozt910** on Ko-fi:

<a href="https://ko-fi.com/ghozt910"><img src="assets/ko-fi-qr.png" alt="Scan to support Ghozt910 on Ko-fi" width="220" height="220"></a>

## Download ELF

Download **Mount-Yotei-v0.1.5b.elf**, its corresponding source ZIP and SHA256SUMS from the [v0.1.5b beta release](https://github.com/Ghozt910/Mount-Yotei/releases/tag/v0.1.5b).

This update uses tested internal build **0.128**, renamed without changing the binary. The [v0.1.0b release](https://github.com/Ghozt910/Mount-Yotei/releases/tag/v0.1.0b) remains available.

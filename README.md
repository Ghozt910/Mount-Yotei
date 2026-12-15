# Mount Yotei

### by: Ghozt910

**v0.1.0b · Beta**

A controller-operated PS5 mod menu for **Ghost of Yōtei**. Customize gameplay, manage inventory, adjust the world and record cinematic camera shots from one combined ELF.

![Mount Yotei main menu in live Ghost of Yōtei gameplay](main-menu.png)

*Real capture of this beta running on the 10.01 development console, December 14, 2026. Cropped to the gameplay area; the menu image illustrates the interface, not verification of every option.*

## Download

Get **Mount-Yotei-v0.1.0b.elf** from the [v0.1.0b beta release](https://github.com/Ghozt910/Mount-Yotei/releases/tag/v0.1.0b). The release also provides checksums and corresponding source.

**Beta status:** some features are still experimental. Included menu options do not mean every behavior has passed live testing.

## Loading guide and gameplay showcase

[**Watch the Skylar-narrated showcase on YouTube**](https://youtu.be/4K89vWErdsQ) · [Download the MP4](https://github.com/Ghozt910/Mount-Yotei/releases/download/v0.1.0b/Mount-Yotei-v0.1.0b-Skylar-Showcase.mp4)

This 7:51 video explains loading and controls, then demonstrates character movement, visual effects, inventory choices, weather, cinematic cameras and Spyglass in real PS5 gameplay. Narration: **Cartesia Skylar – Friendly Guide (Sonic 3.6)**. Auto Fight and Ghozt Walker are menu previews here; unfinished features are labelled. The video checksum is included in the release as `Showcase-SHA256SUMS.txt`.

## What works and what does not

**✅ Confirmed** means observed during development or confirmed by the tester. **🟡 Beta** means implemented but partly tested or limited. **❌ Unfinished** means it should not be relied on as a working feature.

| Status | Feature | What downloaders should expect |
| --- | --- | --- |
| ✅ | Menu and basic controls | Touchpad surface double-tap opener; D-pad, X and Circle navigation. |
| ✅ | Money and resources | Custom amount editors and refill options were tested. |
| ✅ | Unlimited ammo / no reload | Tested with Tanegashima, Tanzutsu, Hankyu and Yumi. |
| ✅ | Altar / Wolf techniques | The tester successfully learned both types with the reward options enabled. |
| ✅ | Clock / time selection | Digital and analog clocks; position, size and background controls; select time then press X. |
| ✅ | Menu appearance | Size/layout fixes, fonts and enabled-value styling were checked. |
| ✅ | Clean character / visual invisibility | Clean removed mud; Atsu and attached equipment faded together. |
| ✅ | Ghost Stance | The tester confirmed the refill working. |
| ✅ | Auto Fight recovery | A live trial switched from unarmed to Katana and resumed attacks; R2 stop was confirmed. |
| ✅ | Basic weather / cinematic transitions | Rain, strong wind, rain splashes and gradual weather/camera stop were confirmed. |
| 🟡 | Auto Fight tactics | Guard/heal logic exists; timing, survival and varied encounters need more live checks. |
| 🟡 | Movement / auto routes | Super Jump, Super Run, No clip and auto travel need broader testing; navigating every obstacle is not guaranteed. |
| 🟡 | Unlocks / map reveal | Story prerequisites, individual entries, shop locations and fresh-New-Game behavior can still limit results. |
| 🟡 | FOV / cinematic shots / Spyglass | Implemented; some shots, lens behavior and extended zoom limits need more testing. |
| 🟡 | Graphics frame-cap overrides | Raising the cap was observed; a fixed 50 or 60 FPS is not guaranteed. |
| 🟡 | Other player / world options | Spirit, aim slow motion, detection suppression, frost persistence and some weather effects need further checks. |
| ❌ | Ghozt Walker | Full story play and Platinum completion are not implemented. |
| ❌ | Advanced combat automation | Item-aware throwables, dropped-weapon retrieval and all-technique tactics are unfinished. |
| ❌ | Snow accumulation / specified lightning | White snow covering ground, trees and roofs, plus reliable sky-wide 1–2 second lightning, are unfinished. |
| ❌ | Travel to any custom pin | Arbitrary pinned-location fast travel is not confirmed working; the game can still require a valid destination. |

These results are feature-specific. **The 7.01 report confirms the menu works on that console; it does not verify every row above on 7.01.** See [FEATURE-STATUS.md](FEATURE-STATUS.md) for test scope and known issues.

## Compatibility

| Component | Tested configuration |
| --- | --- |
| PS5 FAT, firmware 7.01 | User reported working on December 14, 2026; detailed feature checks pending |
| PS5, firmware 10.01 | Live-tested development configuration |
| PS5 Pro, firmware 13.60 | Menu and selected movement, visual and camera demonstrations recorded December 15, 2026; full feature checks pending |
| Game title ID | PPSA26344 |
| Game version | 02.002.000 |

PS5 Slim 13.60 tests are pending. The Pro 13.60 showcase verifies selected demonstrations, not every feature. Other firmware and game builds are **not verified**; the tested versions do not establish support for every version between them. You need an existing compatible homebrew environment, an ELF loader and a running debug service. They are not included in this download.

## Menu sections

- **Player:** health and protection, combat and aiming, stealth, movement, techniques and character effects.
- **Inventory:** custom money/resource amounts, ammunition and category or individual equipment unlocks.
- **Auto:** walking, running, horse riding and experimental Auto Fight.
- **World:** time, freeze time, weather and map options.
- **Misc:** camera controls, cinematic shots, Spyglass zoom and Travel.
- **Settings:** menu appearance, clock and waypoint displays, controls, graphics and saved preferences.

## Quick start

1. Start your debug service and open the supported game in normal gameplay.
2. Send or load **Mount-Yotei-v0.1.0b.elf** using your existing ELF loader.
3. **Double-tap the touchpad surface** to open or close the menu. Do not press the touchpad down.
4. Navigate with the **D-pad**, press **X** to apply and **Circle** to return. Circle closes the menu from its main page.
5. **R2 stops Auto Fight, automatic movement and cinematic camera modes.**

See [HOW-TO-LOAD.md](HOW-TO-LOAD.md) for the full loading guide. The old L1 + Square opener is disabled.

## Auto Fight update

The controller keeps a validated opponent selected, chooses heavy attacks in response to block intent, checks low health and available Spirit, and tries alternate weapon-selector slots when Atsu is unarmed.

Live testing verified an automatic **unarmed → Katana** switch followed by resumed attacks while the physical controller was released. Defensive timing and healing still need further live checks.

## Known limits

- Precise parries, unblockable-attack handling, throwable selection, dropped-weapon retrieval and all-technique tactics are unfinished or unverified.
- **Ghozt Walker full story/Platinum automation is not implemented.**
- White snow coverage on ground, trees and roofs is unfinished. Weather and time-change transitions remain experimental.
- Custom-pin Travel and fresh-New-Game unlock behavior are not guaranteed across all locations and story states.
- Unlock actions can change saved inventory or progress. Keep a backup before using them.

The public release label is **v0.1.0b**. Its ELF is the tested internal build **0.114**, unchanged by the public filename.

## Credits and license

Project direction, menu design and gameplay testing: **Ghozt910**. Development assistance: **OpenAI Codex**.

The renderer and loader reuse open-source homebrew components. See [CREDITS.md](CREDITS.md), the retained upstream notices and [LICENSE](LICENSE). Code is distributed under **GPL-3.0-or-later**; third-party material retains its own terms.

This is an independent project, not affiliated with Sony Interactive Entertainment or Sucker Punch Productions. Ghost of Yōtei and PlayStation names belong to their respective owners.

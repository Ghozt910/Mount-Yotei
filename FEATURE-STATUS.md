# v0.1.5b feature status

by: Ghozt910

Internal build 0.128. Status reflects development observations and tester reports through December 16, 2026. No claim is made that every option was retested on every console.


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


## Detailed changes and remaining checks


- **Ghost Flowers (NG+):** added under Inventory → Resources, directly
  below Flowers and above Sake. Supports custom amounts and the 999,999
  lock, and is included in All resources. The list now has 15 resource
  groups plus All resources, with all 16 rows visible at the tested size.
  Amount/lock behavior passes offline checks; the live menu and balance
  were verified without changing the user's currency.
- **Charm effects:** all 125 listed charm choices now explain their actual
  effects using the installed English descriptions. Values supplied only
  at runtime are omitted and the help refers users to Gear for those values.
- **Readable long help:** long descriptions cycle through whole-word
  pages every six seconds inside the tray. Changing the highlighted
  option resets the page. Both pages were observed in gameplay.
- **Experimental Ghozt Walker guided mode:** follows the game's tracked
  destination, supports nearby-hostile combat handoff and route resumption,
  stops at arrival or repeated obstruction, pauses for manual controls and
  game interfaces, and stops with R 2. Following goals/NPCs and arrival
  stopping were observed live. Interactions and climbing remain assisted.
- **Current-objective reader:** identifies the active objective and connects
  it to the guided planner, with checks for changed player/profile/load
  state. Objective-change checks reduce reuse of an old destination; some
  objectives still need better target selection. No quest/trophy completion
  is inferred from merely arriving at a point.

## Auto Fight improvements — experimental

These changes are implemented and pass offline regressions. Their newest
defensive and recovery behavior still needs more hostile-encounter testing.

- Damage taken while guarding can trigger a short directional dodge.
- Escape pulses respond to overlapping attacks and sustained pressure
  while disarmed or low on health. Cooldowns prevent continuous dodge spam.
- Defeated or invalid-health targets are rejected sooner; a dead/invalid
  player does not receive combat inputs.
- Guard timing allows a short strike-commitment window between attacks.
- A sustained single attack flag can allow a bounded counter opportunity
  instead of monopolizing guard. New threats or damage restore defense.
- Atsu can approach a distant target while guarding, within obstruction bounds.
- Disarm recovery tries the previously observed R 2+Square weapon slot first.
- An opened weapon selector can finish despite an attack flag. Actual damage
  cancels selection; the interrupted choice gets one retry.
- The weapon wheel releases when the game confirms an armed state.
  Attempts remain bounded and the game retains ownership/availability checks.
- Help explains when Enemies become allies or Undetected may prevent normal
  enemy targeting. Those settings are preserved rather than silently changed.
- Stop/R 2 cleanup releases pending automatic inputs and weapon selection,
  including combat-camera cleanup.

## Startup and menu fixes

- Fixed a renderer-port collision that could prevent a replacement build
  from displaying its menu while an older renderer remained resident.
- Added startup/protocol-version consistency checks.
- Updated menu status, help and packet validation for guided Walker mode
  and the expanded resource list.
- Unavailable resource counts display as --. A Ghost-Flowers-only request
  fails if that currency is unavailable in the active profile.
- Existing saved resource locks retain their meaning and scope after the
  new resource is added and moved.

## Newly confirmed working

These options already existed in v 0.1.0 b; their status is updated here.

- **FOV, cinematic camera and Spyglass:** user-confirmed working.
- **Graphics overrides:**50 FPS reported in the user's test. A constant
  rate in every scene is not established.
- **Custom-pin Travel:** working, with multiple live destinations and
  OFF/ON button behavior checked. Further improvement remains planned.
- **Firmware 13.60:** standalone startup/menu, guided movement and Travel
  tested on selected consoles. This does not establish every model or firmware.

## Known issues / unfinished

- **Reveal Map:** the first press can report unavailable; the second press
  reports the map revealed. This first-press issue remains open.
- **Ghozt Walker:** full automatic story, side quests, offline DLC and
  Platinum completion remain unfinished. Climbing, interactions, dialogue
  choices and some destination handling still require help.
- **Advanced combat:** precise parries, reliable survival without protection,
  item-aware throwables, dropped-weapon pickup and every-technique tactics
  are not established working.
- **Weather:** actual white coverage over ground, trees and roofs, plus
  reliable thick sky-wide lightning lasting 1–2 seconds, remain unfinished.
  Wet-ground/water-ripple consistency and time-change exposure flashes
  still need work.
- **Unlocks:** individual story-gated merchant/dye-house locations, remaining
  sword-kit acquisition paths and complete fresh-New-Game/persistence
  coverage remain unfinished or incompletely verified.
- Automatic GAME saving is not included. Save settings stores mod preferences.

## Compatibility and validation

Game build: **PPSA26344 / 02.002.000**. Firmware **10.01** was development-tested;
**FAT 7.01** is user-reported working; firmware **13.60** has additional live tests.
Other combinations remain unverified.

The current combined build passes the full offline regression suite and
was loaded on the test PS 5. Previous mods remain included. These results
do not establish every feature in every story state or on every console.

Please report firmware, game version, feature name and reproduction steps. Keep save backups before inventory/progression actions.

## Report a bug

Found a problem? [Open a GitHub bug report](https://github.com/Ghozt910/Mount-Yotei/issues/new?template=bug_report.yml). Include firmware, console model, game build, steps to reproduce and what happened. Remove private addresses or account details from screenshots.

# v0.1.0b feature status

by: Ghozt910

This is a beta release of internal build 0.114. Status reflects development observations and tester reports through December 14, 2026. It is not a claim that every feature was retested on every console.

## Confirmed behavior

- **Menu:** the touchpad surface double-tap opener and closing gesture were confirmed. Circle returns through submenus and closes from the main page. Resizing and complete closing were checked after the overlapping-panel fix.
- **Money/resources:** the tester confirmed separate controls working, including custom amount entry. The number pad provides on-console entry instead of needing an external keyboard.
- **Ammo/no reload:** the tester confirmed unlimited ammo and immediate next-shot behavior for the four ranged weapons listed in README.md.
- **Techniques:** both an altar technique and a Wolf technique were learned during the live reward-option test.
- **Clock/time:** digital and analog clocks, clock positioning, fitted background, size and background adjustment were confirmed. Left/Right selects a time; X applies it. Normal progression with freeze OFF was confirmed.
- **Appearance:** the tester confirmed Clean removes applied mud. Visual invisibility and held Left/Right adjustment affected Atsu and attached gear together. Enemy-alliance behavior was accepted by the tester; it also makes those enemies unavailable as normal hostile targets.
- **Ghost Stance:** the tester confirmed the refill working.
- **Auto Fight:** attack inputs and R2 stop were confirmed. A later controller-released trial automatically tried weapon-selector alternatives, changed the native unarmed state to Katana and resumed attacks. All three confirmed hostiles were dead after the encounter; a companion wolf participated, so every kill is not attributed solely to Auto Fight.
- **Weather/camera:** falling rain, stronger wind and rain splashes were confirmed. Weather OFF gradually fades. Cinematic stopping eased back with a brief fade that cleared. Aerial movement and its quick return were confirmed smoother after fixes, though later framing preferences still need refinement.
- **Frame cap:** the tester observed the Quality override return to about 30 FPS when OFF and rise above 30 when ON. Rendering workload still limits actual FPS.

## Implemented, with limited or incomplete live verification

- God/infinite-health and Spirit code have native-state and offline checks. Those checks do not establish every combat scenario or firmware combination.
- Auto Fight has stable-target selection, block-intent-based heavy attacks, low-health/Spirit checks and bounded weapon-selector attempts. Precise defense, heal timing and survival need more live checks. It is not a professional human combat player.
- Auto walking/running/riding provide Waypoint/Wander choices. Routes can get blocked; universal obstacle avoidance or mission navigation is not established.
- Super Jump, Super Run and No clip have 0–5 controls and native movement checks. Further varied-terrain and physical-controller testing is needed.
- Aim slow motion, detection suppression, frost persistence, gameplay FOV, combat camera, mixed camera sequences and extended Spyglass zoom still have limited or uneven live coverage. A visible option alone is not proof of its effect.
- Unlock categories and individual selections use named catalog entries. Story/shop conditions can remain; not every entry or New Game state has been verified. Unlocking inventory is not the same as completing its associated mission.
- Map reveal/quest-icon behavior has required fixes and is not verified for every quest or story state.

## Unfinished or known limitations

- **Ghozt Walker:** no full story or Platinum-completion automation.
- **Combat:** no confirmed dropped-weapon retrieval, item-aware throwable selection or use of every learned technique. Reliable handling of unblockable attacks is not established.
- **Travel:** custom map pins can still have a greyed-out Travel button. The mod does not establish a valid destination for every arbitrary pin.
- **Weather:** white accumulation over all ground, roofs, houses and plants is unfinished. Requested frequent, thick, sky-wide lightning lasting 1–2 seconds is not reliably working. Wet surfaces/ripples have had inconsistent results even when rain/splashes were visible.
- **Time:** explicit time changes previously caused white flashes or blue/orange exposure shifts. The time-freeze cutscene guard has code/tests, but the reported 3 PM white-cutscene scenario still needs a full live regression check.
- **Graphics:** no guarantee of fidelity/RT rendering at a locked 50/60 FPS.
- **Firmware:** 10.01 is the development-tested configuration; FAT 7.01 is user-reported working. Pro 13.60 and Slim 13.60 remain pending. Other versions are unverified.

Please include firmware, game version, feature name and the steps that failed when reporting a beta issue. Keep save backups before inventory/progression actions.

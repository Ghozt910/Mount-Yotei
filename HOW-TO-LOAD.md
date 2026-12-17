# How to load Mount Yotei v0.1.5b

by: Ghozt910

## Before loading

- Confirm the supported game build is installed: **PPSA26344 / 02.002.000**. Firmware **10.01** was used for live development testing; the user also reported the menu working on a **PS5 FAT with 7.01**. Detailed feature checks on 7.01 remain pending.
- Start your usual homebrew environment, ELF loader and debug service. This release does not install them.
- Open Ghost of Yōtei and return to **normal gameplay**. Close the map, Photo Mode and the game's pause menus.
- Keep a backup of your save before using inventory or unlock actions.

## Load the ELF

1. Download **Mount-Yotei-v0.1.5b.elf** from [Releases](https://github.com/Ghozt910/Mount-Yotei/releases/tag/v0.1.5b).
2. Use your existing payload loader's **Upload / Send ELF** control to select the file and send it to your PS5. If you use a PC sender, enter your own PS5's address and your loader's configured port.
3. Alternatively, if you already use ChickHEN's payload folder, place the ELF in **/data/chickHEN/payloads/** and launch it from that loader.
4. Wait for the **Mount Yotei / by: Ghozt910** loaded notification. Load one instance at a time.
5. Double-tap the **touchpad surface** to open the menu. A touchpad click is a different input.

If your controller is connected through GWEN on the PC, keep its game window focused when using touch gestures.

## Default controls

| Action | Input |
| --- | --- |
| Open / close menu | Double-tap the touchpad surface |
| Select a row | D-pad Up / Down |
| Change a value or choice | D-pad Left / Right |
| Apply / toggle | X |
| Return to parent page | Circle |
| Close from the main page | Circle |
| Stop Auto Fight, movement or cinematic camera | R2 |

Custom button assignments can change navigation controls. L1 + Square is not the default opener.

## Use inventory and unlock actions

- Money and resources have custom amount editors; choose the amount and apply it.
- Equipment unlocks are grouped by category and include individual item choices.
- Unlock buttons are one-time actions. Wait for completion before pressing again; large categories can take time.
- Story prerequisites and available shop locations can still limit what a particular game screen offers.

## Save settings and stop

Use **Settings → Save settings** to store your preferences. **Load saved settings on start** controls whether they are restored after loading the menu again.

Use **Settings → Stop and unload mod** when finished. After restarting the PS5 or reopening the game, start the required services and load the ELF again.

## If it does not open

1. Check the title ID, game version and running debug service.
2. Return to normal gameplay and wait for loading or a cutscene to finish.
3. Touch the pad twice without clicking or swiping it.
4. If another copy is active, unload it before sending a replacement. Do not repeatedly send duplicate ELFs.
5. Report your firmware, game version and the exact symptom with any beta feedback.

## Verify the download

Compare the file's SHA256 with **SHA256SUMS.txt** from the same release. Public release **v0.1.5b** uses internal build **0.128**.

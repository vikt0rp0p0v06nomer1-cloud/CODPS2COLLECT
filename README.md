# Call of Duty: World at War – Final Fronts (PS2)

Android ARM64 launcher and emulator frontend for the PlayStation 2 release of **Call of Duty: World at War – Final Fronts**.

This build is intentionally limited to this one title. The library filters the selected game folder and displays only an image whose detected title contains “World at War” or “Final Fronts”. Use a legally obtained PS2 disc image and your own PlayStation 2 BIOS; neither is bundled in the APK.

## Touch controls
- Left analog: normalized 360-degree movement, smooth diagonals and proportional input.
- Right analog: camera control.
- L1: aim; R1: fire.
- L2: non-lethal grenade; R2: frag grenade.
- L3: run; R3: melee.
- Cross: jump; Circle: crouch; Square: interact; Triangle: switch weapon; Select: objectives.

The controls are sent as standard PlayStation 2 pad inputs. Some in-game actions may need to be reassigned in the game's own control options if the disc region or game revision uses a different default layout.

## Build
GitHub Actions builds the ARM64 Android APK. Open the Actions tab and download the artifact from a successful run.

**[ENG - English](https://github.com/Backlumen/Backlumen-Menu-VCS/blob/main/README.md)** | **[RU - Русский](https://github.com/Backlumen/Backlumen-Menu-VCS/blob/main/README.ru.md)**

# Backlumen Menu for GTA VCS

## Verify the ZIP before installing

Download the ZIP and get its expected SHA256 from the [official release](https://github.com/Backlumen/Backlumen-Menu-VCS/releases/tag/v0.1.1). Before extracting the archive or running anything from it, open PowerShell in your download folder and run this command.

```powershell
(Get-FileHash -Algorithm SHA256 -LiteralPath ".\Backlumen-Menu-GTA-VCS-0.1.1-PC-x64-EN-RU.zip").Hash
```

Expected SHA256 for the official 0.1.1 ZIP

```text
4286B86CA0364071177B41CD0D60B5801926A389792BAC1C1FF5186F0768193F
```

Compare all 64 characters with the SHA256 on the official release page. If the hashes differ, do not extract or run the contents. Download the ZIP again from the official release. Use the checksum from the official page even if the ZIP was forwarded to you.

[VirusTotal report for the official 0.1.1 ZIP](https://www.virustotal.com/gui/file/4286b86ca0364071177b41cd0d60b5801926a389792bac1c1ff5186f0768193f?nocache=1)

---

Trainer for GTA VCS 20th Anniversary Edition on Windows x64, single player. The menu is in English.

[Download 0.1.1](https://github.com/Backlumen/Backlumen-Menu-VCS/releases/tag/v0.1.1)

## Fixes in 0.1.1

| Area | Change |
| --- | --- |
| Crosshair | Automatic vertical correction uses the camera FOV, aspect ratio and HUD scale. |
| Airbreak and camera | Mouse steering reads GTA VCS DirectInput movement. The cursor guard blocks game-driven cursor jumps when the game loses focus. |
| Minimap visibility | Choose a contrasting player arrow color so it stays visible over white parts of the minimap. Orange is the default. |
| Red balloons | Teleport loads the outdoor scene, requests the model when needed and waits up to 10 seconds for the actual balloon. Balloons 53 and 54 require entering Vice Point Mall first. |
| Stability | The game uses its existing fallback for out-of-range sector indices. The trainer checks coordinates and entity handles before moving, spawning or removing entities. Recent operations are recorded in Operations.log. |

The compatibility checker and offline tests passed on the supported build. Exact bullet impacts and balloon spawning still depend on gameplay and the current save.

## Features

- Player health, armor, outfits, money and adjustable wanted level from 0 to 6.
- Vehicle, pedestrian and object spawning, despawn and saved vehicle locations. Unlock all cars opens the doors of all vehicles currently loaded by the game.
- Bulletproof tyres, vehicle damage protection, repairs and paint.
- Weapons and ammo, with No Recoil and No Spread options. Weapon-specific spread can remain.
- Mouse-controlled Airbreak, free camera, HUD, weather, time and traffic controls.
- **Options > Info Displays > Player blip color**. Use **NumPad 4/6** to cycle through orange, cyan, lime, magenta, red and white. Keep your choice with **Trainer Settings > Save settings**.
- 105 map destinations, 99 red balloons, custom teleports and key bindings.

## Screenshots

Captured from the menu renderer offline.

| Main menu | Movement | Teleports |
| --- | --- | --- |
| ![Backlumen main menu](screenshots/main.png) | ![Airbreak and mouse settings](screenshots/movement.png) | ![Teleport and red balloon menu](screenshots/teleports.png) |

## Install

1. Extract the verified ZIP with **7-Zip** or Windows. This archive has no password. Follow **INSTALL_EN.txt** and run **BacklumenCheck.exe** against **gta_vcs.exe**.
2. Copy **scripts/BacklumenVCS.asi** into the game's **scripts** folder. If you already have a working x64 ASI Loader, keep it. For a first installation, the included **Loader/dinput8.dll** goes next to **gta_vcs.exe**.

**About > GitHub repository** opens this repository in your browser.

**F7** opens the menu. **F6** toggles Airbreak. Use **NumPad 8/2** to navigate, **4/6** to adjust values, **5** to select and **0** to go back.

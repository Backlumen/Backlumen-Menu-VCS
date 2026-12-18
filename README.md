**[ENG - English](https://github.com/Backlumen/Backlumen-Menu-VCS/blob/main/README.md)** | **[RU - Русский](https://github.com/Backlumen/Backlumen-Menu-VCS/blob/main/README.ru.md)**

# Backlumen Menu for GTA VCS

## Verify the ZIP before installing

Download the ZIP and get its expected SHA256 from the [official release](https://github.com/Backlumen/Backlumen-Menu-VCS/releases/tag/v0.1.3). Before extracting the archive or running anything from it, open PowerShell in your download folder and run this command.

```powershell
(Get-FileHash -Algorithm SHA256 -LiteralPath ".\Backlumen-Menu-GTA-VCS-0.1.3-PC-x64-EN-RU.zip").Hash
```

For the diagnostic build, use its ZIP filename in the command above.

`Backlumen-Menu-GTA-VCS-0.1.3-PC-x64-EN-RU.zip`

```text
D498A3EA289CF91A9503635C10380EA67D7E6239DCB98C611F072882ED964C2E
```

[VirusTotal report for the standard ZIP](https://www.virustotal.com/gui/file/d498a3ea289cf91a9503635c10380ea67d7e6239dcb98c611f072882ed964c2e?nocache=1)

`Backlumen-Menu-GTA-VCS-0.1.3-PC-x64-EN-RU-Wine-Diagnostics.zip`

```text
76EBD94690F6063508487C988A1DA3D0E670A7657B1C1821B785FADF2EE713C1
```

[VirusTotal report for Wine Diagnostics](https://www.virustotal.com/gui/file/76ebd94690f6063508487c988a1da3d0e670a7657b1c1821b785fadf2ee713c1?nocache=1)

Compare all 64 characters with the SHA256 on the official release page. If the hashes differ, do not extract or run the contents. Download the ZIP again from the official release. Use the checksum from the official page even if the ZIP was forwarded to you.

---

Trainer for GTA VCS 20th Anniversary Edition on Windows x64, single player. The menu is in English.

[Download 0.1.3](https://github.com/Backlumen/Backlumen-Menu-VCS/releases/tag/v0.1.3) | [Troubleshooting](#troubleshooting)

## New in 0.1.3

- **Super Speed** and **Super Jump** have separate switches in **Options > Movement** and **Options > Player / Helpful**. Both start off. Adjust each from 50% to 400%. Use the movement keys (WASD by default) and the game's jump button. 100% is normal.
- **NumPad 4** switches an option off, **6** switches it on and **5** toggles it. Holding a direction no longer flips switches repeatedly. Arrow navigation is optional under **Trainer Settings > Arrow keys in menu**.
- Aimed downward shots in Airbreak can reach up to 300 units. The trainer preserves the original direction and records sampled shots in `Operations.log`.
- **Wine Diagnostics** uses per-pixel transparency and records the display driver and overlay state in `WineDiagnostics.log`. Choose the standard ZIP for Windows. Wine compatibility still needs confirmation.

[Full feature list in English](feature_list.md#english)

## Game fixes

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

## Troubleshooting

If F7 does nothing, switch GTA VCS to **windowed mode**, load a save, make sure the game window has focus and press F7 when you can move your character. If the menu opens but navigation does nothing, check **Num Lock**.

Check the newest startup entries in `%LOCALAPPDATA%\Backlumen Menu\VCS\Backlumen.log`. Under Wine, look inside the **same prefix used to run the game**, in `drive_c/users/<user>/AppData/Local/Backlumen Menu/VCS/`.

| What you see | What to check next |
| --- | --- |
| No fresh Backlumen.log and no ASI in the Wine loader trace | Check that the supplied x64 `dinput8.dll` is next to `gta_vcs.exe`, and `BacklumenVCS.asi` is in the game's `scripts` folder. If you already use an ASI loader, check its settings before adding another one. |
| `Rejected` or `Script tick installation failed` | Run `BacklumenCheck.exe` on the same `gta_vcs.exe` you launch. Include the exact log line when reporting the issue. |
| `Ready. Waiting for player.` but F7 shows nothing | Startup passed. Retry in windowed mode with the game focused. If it still fails under Wine, report the runner, display session (X11 or Wayland) and whether you used fullscreen or windowed mode. |
| A red balloon does not appear after teleport | Enable Airbreak and stay near the location while the trainer waits for the game's balloon script. Check the message on screen. Balloons 53 and 54 require entering Vice Point Mall first. |

### CachyOS and Wine

Wine compatibility is unconfirmed. A DLL override can help load the ASI, while the separate Windows menu overlay can still fail to display. If you launch through Bottles, Lutris or Steam, add `WINEDEBUG=+loaddll` to that launcher for one test. Keep its existing Wine runner and prefix. For a plain Wine installation, run the following from the folder containing `gta_vcs.exe`, with the game's usual prefix selected.

```bash
WINEDLLOVERRIDES='dinput8=n,b' WINEDEBUG=+loaddll \
  wine ./gta_vcs.exe > backlumen-wine.log 2>&1
grep -Ei 'dinput8|BacklumenVCS\.asi' backlumen-wine.log
```

`dinput8=n,b` makes Wine try the supplied DLL first. If you use other DLL overrides, keep them in the launcher settings. See the [Wine manual](https://man.archlinux.org/man/wine.1.en).

### Report a bug

[Open a GitHub issue](https://github.com/Backlumen/Backlumen-Menu-VCS/issues/new) with the release version, your launcher and runner if applicable, and the steps to reproduce the issue. Include the last 15 lines of Backlumen.log and any Wine loader lines for `dinput8` or `BacklumenVCS.asi`. For crashes after trainer actions, include the last relevant lines of `Operations.log` from the same folder. Remove private paths or usernames before posting.

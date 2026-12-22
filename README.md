**[ENG - English](README.md)** | **[RU - Русский](README.ru.md)**

# Shad0w Menu 1.0.3 for GTA VCS

PC x64 · 20th Anniversary Edition · Single player · [All features](FEATURES_EN.md) · [Squad & Fort Baxter](SQUAD_AND_FORT.md#en)

<a id="check"></a>

## Check the ZIP before you extract it

Choose **Windows x64** for normal play. **Wine Diagnostics** adds logging for troubleshooting the panel under Wine.

**[Download 1.0.3](https://github.com/Shad0wWorks/Shad0w-Menu-VCS/releases/tag/v1.0.3)**

| ZIP | SHA-256 | VirusTotal |
| --- | --- | --- |
| [Windows x64](https://github.com/Shad0wWorks/Shad0w-Menu-VCS/releases/download/v1.0.3/Shad0w-Menu-GTA-VCS-1.0.3-PC-x64-EN-RU.zip) | `3132dfab567f7439363d0038133e64683c0decf4b1afd21cfd206c77b2ff1d7a` | [Report 0/64](https://www.virustotal.com/gui/file/3132dfab567f7439363d0038133e64683c0decf4b1afd21cfd206c77b2ff1d7a) |
| [Wine Diagnostics](https://github.com/Shad0wWorks/Shad0w-Menu-VCS/releases/download/v1.0.3/Shad0w-Menu-GTA-VCS-1.0.3-PC-x64-EN-RU-Wine-Diagnostics.zip) | `1d10af8ce6327d9e0b686452d11ed429bbf8717e005a6550367c2d61a39ed0ab` | [Report 0/68](https://www.virustotal.com/gui/file/1d10af8ce6327d9e0b686452d11ed429bbf8717e005a6550367c2d61a39ed0ab) |

> These reports cover the ZIP archives. Scan the extracted files separately.

Open PowerShell in your download folder. Compare all 64 characters of your ZIP's hash with the matching row above. **If they differ, stop and download a fresh copy.**

```powershell
Get-FileHash -Algorithm SHA256 -Path ".\Shad0w-Menu-GTA-VCS-1.0.3-PC-x64-EN-RU*.zip"
```

On Linux, run `sha256sum Shad0w-Menu-GTA-VCS-1.0.3-*.zip`. The `SHA256SUMS.txt` inside each ZIP covers the extracted files.

## What's new in 1.0.3

I renamed the trainer **Shad0w Menu** and moved squad controls under **Miscellaneous > Shad0w Bot**. You can open the latest GitHub release from the main menu and the repository from About.

Open **F7 > Trainer Settings > Game fixes**. All 11 fixes start **ON** in new profiles. Existing choices are preserved. Turn off individual fixes that overlap with another patch, or use **All game fixes**. **Mixed** means only some are enabled. If **Auto-save** is off, select **Save trainer settings**. Restart GTA VCS to apply the changes. **Vertical mouse fix** also changes immediately in **FOV & mouse**.

Keep **Land Mine** on unless another patch handles placement. The original game can crash when you use a mine. Turning off **Minimap arrow** also disables its outline. **Police helicopter** includes the pursuit model, paint and searchlight controls. Save protection stays active.

[![Game fixes](screenshots/fixes.png)](screenshots/fixes.png)

| Shad0w Menu | Shad0w Bot |
| --- | --- |
| [![Shad0w Menu](screenshots/main.png)](screenshots/main.png) | [![Shad0w Bot](screenshots/squad.png)](screenshots/squad.png) |

## Shad0w Bot - your first patrol

Open **F7 > Miscellaneous > Shad0w Bot** on foot outside a mission. Enable **Early recruitment** before the story unlock or **Any faction** for police, soldiers and rival gangs. Close the menu, aim at a nearby character within 12 m and press **RMB + Caps Lock**. A popup confirms each recruit. The three bars above the radar track health and armour.

| Action | How to use it |
| --- | --- |
| Give an order | Aim at a person or vehicle and tap **Alt** while holding **RMB**. Recruits also defend the squad. Dismiss them before missions that require following a red target. |
| Share a weapon | Both on foot, aim at a recruit within 12 m and press **Shift + G**. Passengers keep their own SMG. The fallback is a Scorpion. |
| Tune drive-by fire | Set rate and accuracy separately. New profiles start at **30%** and **50%**. After four seconds without a target, passengers sit back until the next opportunity. |
| Manage the team | Recruit Lance, mute his dialogue, heal all wounded members for $2,000 or regroup surviving members after death or arrest. |

## Explore the menu

| Section | What you can do |
| --- | --- |
| [Player](FEATURES_EN.md#en-3) and [Movement](FEATURES_EN.md#en-4) | Pick an outfit or character model, set health, armour and wanted limits, tune speed and jumps, fly with Airbreak. |
| [Weapons](FEATURES_EN.md#en-5) | Select weapons and packs, bind hotkeys, adjust spread and recoil, drop a mine pickup or aim a mine with RMB. |
| [Vehicles](FEATURES_EN.md#en-6) and [Spawn & manage](FEATURES_EN.md#en-7) | Use Pay 'n' Spray, change protection and tyres, manage vehicles, characters and objects. **Shift + L** locks or unlocks the selected car. |
| [Teleports](FEATURES_EN.md#en-8) and [World](FEATURES_EN.md#en-9) | Visit 105 locations and 99 red balloons, save destinations, change time and weather, restore pickups and control the police searchlight. |
| [Graphics](FEATURES_EN.md#graphics) | Choose PS2, PSP, Cinema or LSD, adjust bloom and add grain or trails. |
| [Camera & HUD](FEATURES_EN.md#en-10) and [Radio](FEATURES_EN.md#en-11) | Choose the original or Rect Classic radar, adjust FOV, customise the player arrow and use **Alt + wheel** for stations on foot. GPS follows mission colours. Your pink pin clears within 12 m. |
| [Miscellaneous](FEATURES_EN.md#en-12) and [Trainer Settings](FEATURES_EN.md#en-13) | Set Fort Baxter gate and barracks access separately, equip Army Fatigues, manage recruits, change bindings and save preferences. |

**[Game fixes](FEATURES_EN.md#en-1)** cover the frame-dependent meter in Kill Phil, crosshair alignment, vertical mouse input, Alt + Tab, Vic's voice, mine placement, detached vehicle lights and police helicopters after pilot loss. The Phil meter still counts down.

## Install or update

1. Close the game, back up your saves and extract the verified ZIP outside the game folder. Drag `gta_vcs.exe` onto `Shad0wCheck.exe`. Continue only if it reports **Signatures matched**.
2. Move the previous trainer ASI out of the game folder, even if its filename differs. Copy `scripts/Shad0wVCS.asi` into the game’s `scripts` folder.
3. For a first install without a loader, put `Loader/dinput8.dll` next to `gta_vcs.exe`. Never overwrite another DLL. Use only one variant at a time. See the [Wine guide](WINE_DIAGNOSTICS.md).
4. Load a save. Press **F7** when you can move. **F3** searches the open menu. **F6** toggles Airbreak. Use **WASD + mouse** to fly.

To keep your profile, close the game and copy `settings.ini`, `teleports.txt`, `saved-locations.txt` and `screen-format.txt` from the previous VCS profile folder to `%LOCALAPPDATA%\Shad0w Menu\VCS`. Keep any newer files.

| Menu | NumPad | Alternative |
| --- | --- | --- |
| Move | 8 / 2 | PgUp / PgDn |
| Change a value | 4 / 6 | Optional arrow keys |
| Select / back | 5 / 0 | Enter / Backspace |

<a id="game"></a>

## Gameplay and menu gallery

Gameplay shots show the 1.0.0 test build. Click a picture for the full image. The menu previews below use the release build.

| Fort Baxter | Kill Phil |
| --- | --- |
| [![Fort Baxter](screenshots/game/fort-baxter.png)](screenshots/game/fort-baxter.png) | [![Kill Phil](screenshots/game/kill-phil.png)](screenshots/game/kill-phil.png) |

<details>
<summary>4 more gameplay screenshots</summary>

| GPS to a manual pin | Airbreak over the docks |
| --- | --- |
| [![GPS to a manual pin](screenshots/game/gps.png)](screenshots/game/gps.png) | [![Airbreak over the docks](screenshots/game/flight.png)](screenshots/game/flight.png) |

| Red target marker | Aiming down |
| --- | --- |
| [![Red target marker](screenshots/game/mission.png)](screenshots/game/mission.png) | [![Aiming down](screenshots/game/aim.png)](screenshots/game/aim.png) |

</details>

<a id="gallery"></a>

<details>
<summary>Menu previews rendered offline in 1.0.3</summary>

| Graphics | Trainer Settings |
| --- | --- |
| [![Graphics](screenshots/graphics.png)](screenshots/graphics.png) | [![Trainer Settings](screenshots/settings.png)](screenshots/settings.png) |

| Main menu | Shad0w Bot |
| --- | --- |
| [![Main menu](screenshots/main.png)](screenshots/main.png) | [![Shad0w Bot](screenshots/squad.png)](screenshots/squad.png) |

| Fort Baxter | Miscellaneous |
| --- | --- |
| [![Fort Baxter](screenshots/fort.png)](screenshots/fort.png) | [![Miscellaneous](screenshots/misc.png)](screenshots/misc.png) |

| Weapons | World |
| --- | --- |
| [![Weapons](screenshots/weapons.png)](screenshots/weapons.png) | [![World](screenshots/world.png)](screenshots/world.png) |

| Movement | Airbreak controls |
| --- | --- |
| [![Movement](screenshots/movement.png)](screenshots/movement.png) | [![Airbreak controls](screenshots/airbreak.png)](screenshots/airbreak.png) |

| Vehicles | Teleports |
| --- | --- |
| [![Vehicles](screenshots/vehicles.png)](screenshots/vehicles.png) | [![Teleports](screenshots/teleports.png)](screenshots/teleports.png) |

| Skins | Radio |
| --- | --- |
| [![Skins](screenshots/skins.png)](screenshots/skins.png) | [![Radio](screenshots/radio.png)](screenshots/radio.png) |

[Offload menu](screenshots/offload.png) · [Camera & HUD](screenshots/display.png) · [Kill Phil](screenshots/game/kill-phil.png)

</details>

## Troubleshooting

If F7 does nothing, switch GTA VCS to **windowed mode**, load a save, make sure the game window has focus and press F7 when you can move your character. If the menu opens but navigation does nothing, check **Num Lock**.

Check the newest startup entries in `%LOCALAPPDATA%\Shad0w Menu\VCS\Shad0w.log`. Under Wine, look inside the **same prefix used to run the game**, in `drive_c/users/<user>/AppData/Local/Shad0w Menu/VCS/`.

| What you see | What to check next |
| --- | --- |
| No fresh Shad0w.log and no ASI in the Wine loader trace | Check that the supplied x64 `dinput8.dll` is next to `gta_vcs.exe`, and `Shad0wVCS.asi` is in the game's `scripts` folder. If you already use an ASI loader, check its settings before adding another one. |
| `Rejected` or `Script tick installation failed` | Run `Shad0wCheck.exe` on the same `gta_vcs.exe` you launch. Include the exact log line when reporting the issue. |
| `Ready. Waiting for player.` but F7 shows nothing | Startup passed. Retry in windowed mode with the game focused. If it still fails under Wine, report the runner, display session (X11 or Wayland) and whether you used fullscreen or windowed mode. |
| A red balloon does not appear after teleport | Enable Airbreak and stay near the location while the trainer waits for the game's balloon script. Check the message on screen. Balloons 53 and 54 require entering Vice Point Mall first. |

### CachyOS and Wine

Wine compatibility is unconfirmed. A DLL override can help load the ASI, while the separate Windows menu overlay can still fail to display. If you launch through Bottles, Lutris or Steam, add `WINEDEBUG=+loaddll` to that launcher for one test. Keep its existing Wine runner and prefix. For a plain Wine installation, run the following from the folder containing `gta_vcs.exe`, with the game's usual prefix selected.

```bash
WINEDLLOVERRIDES='dinput8=n,b' WINEDEBUG=+loaddll \
  wine ./gta_vcs.exe > shad0w-wine.log 2>&1
grep -Ei 'dinput8|Shad0wVCS\.asi' shad0w-wine.log
```

`dinput8=n,b` makes Wine try the supplied DLL first. If you use other DLL overrides, keep them in the launcher settings. See the [Wine manual](https://man.archlinux.org/man/wine.1.en).

### Report a bug

Include the release version, your launcher and runner if applicable, and the steps to reproduce the issue. Include the last 15 lines of Shad0w.log and any Wine loader lines for `dinput8` or `Shad0wVCS.asi`. For crashes after trainer actions, include the last relevant lines of `Operations.log` from the same folder. Remove private paths or usernames before posting.

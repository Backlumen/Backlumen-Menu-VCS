# Shad0w Menu 1.0.3 - GTA VCS

[English](#english) | [Русский](#русский)

## English

[English](FEATURES_EN.md) / [Русский](FEATURES_RU.md) / [Polski](FEATURES_PL.md) · [Gameplay screenshots](README.md#game) · [Menu gallery](README.md#gallery)

**[Squad and Fort Baxter guide](SQUAD_AND_FORT.md#en)** · [Give orders](SQUAD_AND_FORT.md#en-orders) · [Gate and barracks settings](SQUAD_AND_FORT.md#en-fort) · [New features](SQUAD_AND_FORT.md#en-new)

Single player on PC x64. Press **F7** and choose a section. Names match the English panel. Use a separate save when testing missions. This reference describes the code and offline checks. In-game behavior still needs verification.

[Game fixes](#en-1) / [Controls](#en-2)

[Player](#en-3) / [Movement](#en-4) / [Weapons](#en-5) / [Vehicles](#en-6) / [Spawn & manage](#en-7)

[Teleports](#en-8) / [World](#en-9) / [Camera & HUD](#en-10) / [Graphics](#graphics) / [Radio](#en-11) / [Miscellaneous](#en-12) / [Trainer Settings](#en-13)

<a id="en-1"></a>

## Game fixes

Open **F7 > Trainer Settings > Game fixes**. All 11 fixes start **ON** in new profiles. Existing choices are preserved. Turn off individual fixes that overlap with another patch, or use **All game fixes**. **Mixed** means only some are enabled. If **Auto-save** is off, select **Save trainer settings**. Restart GTA VCS to apply the changes. **Vertical mouse fix** also changes immediately in **FOV & mouse**.

Keep **Land Mine** on unless another patch handles placement. The original game can crash when you use a mine. Turning off **Minimap arrow** also disables its outline. **Police helicopter** includes the pursuit model, paint and searchlight controls. Save protection stays active.

| Control | How it works |
| --- | --- |
| **Vic's dialogue** | In free roam and Vigilante, after 20 seconds of silence the trainer retries eligible voice events through the game's own selector. After 35 seconds, hitting an opponent can request a combat line. The game still decides when a line plays. |
| **Kill Phil (REN_C3)** | The blue Phil meter lost 0.25 points per script loop even without a hit. Faster updates shortened the rescue window. The patch scales the drain to 7.5 points per game second, using 30 updates per second as the reference. The meter still runs down. Real damage and the mission failure rules still apply. The patch checks the mission and instruction bytes in memory and skips Part 2. It leaves main.scm intact. |
| **Crosshair** | Shots could land above or below the aiming dot. The automatic vertical correction follows field of view, aspect ratio and HUD scale. Weapon spread can still affect impacts. Check impact marks on a wall. |
| **Vertical mouse fix** | Adjust vertical sensitivity in Camera & HUD > FOV & mouse. Game mouse Y starts at 63%. Use 100% for normal input. This optional correction affects the regular game camera only. |
| **Alt + Tab** | When the game loses focus, the cursor guard blocks attempts by the game to move the pointer into a corner or back to the game window. It releases control on focus changes. |
| **Minimap arrow** | Other icons could cover the player. The minimap draws the arrow last. Its outline and color are separate preferences. The pause map keeps its own icon order. |
| **Land Mine** | The original attack could crash during animation lookup. The guard intercepts placement before that step. It applies even with map supplies off. An explosion is attributed to Vic while his original actor handle is valid. The game decides kills and wanted stars. |
| **Vehicle lights** | After the driver died, a car or bike could leave lights suspended in the street. Stale light points now follow the original vehicle's position and rotation while its handle is valid. The five VCPD WinterGreen beacons use the bike's current position after the rider falls. |
| **Police helicopter** | A helicopter could keep firing after losing its pilot. The pursuit controller detects the loss of a known pilot and starts the game's crash sequence. The player's vehicle and special script slots are excluded. The separate POLMAV crew check also handles police passengers and attached gunners outside those slots. |
| **Sector bounds** | A negative world-sector index could reach an invalid lookup. The bounds check sends invalid indices to the game's fallback. It cannot repair corrupted saves or missing map data. |
| **NPC look target** | An NPC reacting to a threat could try to look at an entity already cleared by the game. The guard skips that call if the actor or target is null. |

<a id="en-2"></a>

## Controls

| Control | How it works |
| --- | --- |
| **F7 / F3** | Open or close while walking or driving. With the panel open, F3 finds a control by name. Select a match to jump to it without running it. Use the catalog search for models. The logo and version remain visible while the game is in focus. |
| **NumPad 8 / 2 / 4 / 6 / 5 / 0** | Move up/down, edit left/right, select and go back. Turn on Num Lock. Select again within 3 seconds to confirm a protected action. Only the open menu reserves the keypad and Esc. |
| **PgUp / PgDn / Home / End** | Move one row up or down, jump to the first or last item. Enter selects, Backspace returns or deletes a character, Delete clears text, Esc cancels or goes back. The footer shows active bindings above the fixed shortcuts. |
| **N/A / Unavailable** | A required game feature or signature could not be verified. Some rows only appear in the right context, such as a vehicle, active squad or supported shop. |

<a id="en-3"></a>

## Player

| Control | How it works |
| --- | --- |
| **Skins** | Vic's outfits lists 14 outfits. Character models has Search name or ID, All characters, Police & emergency, Gangs, Story & special and Civilians. Choose among 146 models. Use on foot in free roam with flight off and Game camera. Current skin shows the model. Restore Vic returns to the previous Vic outfit or the default. |
| **Health & armour** | Choose HP (1-9999) or Armour (0-9999), then Set health or Set armour. Health loop restores HP to the chosen floor. No health gain blocks increases instead. Extinguish fire puts out flames. Ignite player and Kill player require confirmation. |
| **Wanted level** | Wanted level sets stars, Clear wanted level removes them. Change Max Most Wanted Level with 4/6 from 0 to 6, then press 5 to apply it. Keep max stars and Never wanted are mutually exclusive. Set 6 stars now raises the cap when needed. Restore game limit releases the override. Everyone ignores player changes NPC attention. |
| **Money / Perks** | Set Amount, then Add money or Remove money. Perks provides Never tired, Fast reload, Free healthcare and Free jail for stamina, reload time, hospital and arrest fees. |
| **God Mode / Visible** | Protect Vic from damage. Visible hides with 4, shows with 6 and toggles with 5. |
| **Open save menu** | On foot outside missions, confirm twice and select a slot. Vic resumes at an unlocked safehouse. The trainer checks the save routine and safehouse data before opening the dialog. If unavailable, use a regular save point. |

<a id="en-4"></a>

## Movement

| Control | How it works |
| --- | --- |
| **Super Speed / Super Jump** | Enable each switch independently. On-foot speed and Jump force range from 50% to 400%. 100% is normal. Use movement keys for speed and the game's jump button for takeoff. The jump multiplier affects impulse, so twice the force may give more than twice the height. |
| **Airbreak / F6** | Fly on foot or in a vehicle. WASD moves, the mouse steers, Up/Down changes height, Left/Right turns. Middle click levels pitch. On foot hold RMB to aim, LMB to fire. The game takes over aiming. Downward shots can be realigned to the camera and extended for altitude. |
| **Airbreak controls** | Mouse steering, Follow flight camera and Invert mouse Y set mouse behavior. Adjust Mouse sensitivity, Vertical sensitivity vs X (100% matches both axes), Airbreak speed and Turn speed. Middle Mouse Fly enables a separate hold-to-fly control outside Airbreak. |
| **Quake / Half-Life movement** | Enable movement switches to alternate movement physics. Presets offers Half-Life 1 and 2, mixed, BHop and Surf variants. Auto hop repeats jumps while holding JumpKey (H). Velocity HUD shows speed. Speed cap applies Limit. |
| **Movement tuning** | Steps sets simulation subdivisions. Mode 0 BHop 1 HL1 2 ABH 3 Mix selects the jump style. Tune Acceleration x 0.1, Air accel x 0.1 and Friction x 0.1, plus Jump gravity, Jump height, Move speed and Sprint speed. |

<a id="en-5"></a>

## Weapons

| Control | How it works |
| --- | --- |
| **Give Weapons / Set Active Weapon** | Give an item from the 36-entry catalog or switch to one already owned. Weapon Packs offers Street, Heavy and Full loadout. Remove all weapons cancels queued grants and clears the inventory after confirmation. |
| **Ammo & aiming** | Ammo on spawn sets 1-25000 rounds for new grants. Full ammo and Full clip refill once. Unlimited ammo and No reload repeat these actions. No Recoil suppresses camera shake, including other sources. No Spread sets accuracy to 100. Pellet spread can remain. |
| **Weapon keys / Weapon hotkeys** | Assign keys by weapon name, then enable Weapon hotkeys to give weapons with those keys. Save settings stores bindings. |
| **Spawn mine pickup** | On foot, drop three unarmed mines 2.5 m ahead, even with map supplies off. Up to eight packs can exist. Their two glow layers use grenade colors. Walk over one or press E with the menu closed to replace another throwable. Packs disappear beyond 180 m. |
| **Land Mine** | Equip a mine. Aim at the ground with RMB. Mint means valid, red means blocked. Press LMB to place it or use LMB alone for quick placement. Move more than 3 m away. It arms after 1.4 seconds and can hit Vic. Up to eight deployed mines expire after 3 minutes or beyond 180 m. |
| **Ammu-Nation - Tear Gas x3  $250** | When Land Mine and Tear Gas is enabled, visit an eligible shop on foot in Ocean Beach, Vice Point or Downtown. Confirm the purchase in Weapons. Use pickups or Give Weapons for mines. |

<a id="en-6"></a>

## Vehicles

| Control | How it works |
| --- | --- |
| **Car God Mode / Health loop** | Protect the current ride or restore its health to 1000 while it is still intact. Repair car performs a full repair for supported cars and bikes, otherwise restores HP. Out of Car exits the vehicle. |
| **Pay 'n' Spray** | Use from the driver's seat of a car or bike. Repairs, repaints and temporarily suppresses pursuit under garage rules. Keep $100 available unless service is free. The charge applies during pursuit or below 970 HP. |
| **Doors, engine & body** | Extinguish vehicle stops fire. Toggle Engine, Visible or Collision. Lock doors blocks entry, Lock both ways also blocks exit, Unlock releases the lock. Flip upright rights the vehicle. Explode vehicle requires confirmation. |
| **Body effects** | Use the paired on/off actions for Comedy controls (erratic handling), Heavy, Siren, Strong body and Watertight. Results depend on the vehicle class. |
| **Driving** | Enable Turbo and hold Shift, set Turbo amount. Superbrake uses Ctrl and Brake strength. Fast Cornering uses Traction x 0.1. Gravity modifier applies Vertical impulse. Hydraulics uses H and Jump. Enable `Air Control  /  Alt` and hold Alt to rotate in the air. Stop cancels motion. |
| **Spin & bursts / Flying cars** | Spin continuously at Spin speed or use Spin burst X, Y or Z once. For flight enable Flying cars, lift with Up, move with WASD, turn with Left/Right and descend with Down. Adjust Speed, Acceleration and Lift or apply Cruise preset or Sport preset. Land before switching off. |
| **Paint / Vehicle Flags** | Choose Primary or Secondary from Color palette, or use a model pair from Carcols Entries. Bulletproof tyres, Strong vehicle and Damage immunity are independent. Body deformation can still occur. Unset means a saved slot lacks that flag. |
| **Warp** | Set Warp distance from 1 to 500 m. Warp forward or Warp backward moves the vehicle along its heading. Check the landing area first. |
| **Garage & saved locations** | Select current car tracks a live vehicle. In Selected vehicle use Vehicle Flags, Teleport to car, Warp into car, Repair, Engine, Bring car or Forget selected car. Enter from outside. A removed car must be selected again. |
| **Save vehicle location / Saved vehicles** | Store 32 vehicle slots separately from teleports. Reopen a slot for Teleport here, Route here, Vehicle Flags, Spawn copy nearby, Spawn at saved position (stand 4-150 m away), Rename or Delete slot. Saved flags apply to that copy. |

<a id="en-7"></a>

## Spawn & manage

| Control | How it works |
| --- | --- |
| **Vehicles / Characters / Objects** | Model List contains 109 vehicles, 146 characters or 356 objects. Search by name or number, use Manual input by ID or Recent Models. The engine can reject unsuitable models. Spawned traffic may disappear at a distance. |
| **Vehicles / Characters** | Enter spawned vehicle and experimental Remote control exclude each other. In Spawn Options choose Weapon, Accuracy (0-100), God Mode and either Bodyguards or Stand still. Clone player as civilian uses a supported Vic outfit. |
| **Select Object / Edit Selected** | Choose Select a spawned object if none is selected. Move step uses decimetres and Rotate step uses degrees. Move or Rotate on X, Y and Z. Reset rotation, Make dynamic, Make static, Collision on, Collision off, Go to object and Remove object apply to the selected prop. |
| **Spawned entities / Despawn** | Select a car for its controls, a character to move next to them or an object to edit it. Under Despawn confirm Choose one, Despawn cars, Despawn pedestrians, Despawn objects or Despawn all. Occupied vehicles and stale references are skipped. |

<a id="en-8"></a>

## Teleports

| Control | How it works |
| --- | --- |
| **Locations / Red Balloons** | Teleport to one of 105 destinations. For 99 balloons enable Airbreak first. Arrive 8 m away at the balloon's height. Wait up to 10 seconds for the game to create it. Visit Vice Point Mall for 53 and 54. [x] means collected, [ ] outstanding, [?] unknown. |
| **Saved Teleports / Save Teleport** | Save a named position in one of 32 slots. Confirm to overwrite. Select a saved point for Teleport here, Route here, Rename, coordinates or Delete slot. Return to previous position goes back to the last stored origin. |
| **Enter XYZ** | Set X, Y, Z and Step (1-500 dm). Select an axis for numeric input. Teleport moves Vic, Route here places a waypoint. Step is shared with the object editor. |
| **GPS destinations** | Choose a location to navigate without teleporting. Route here also works from saved vehicle slots. Both commands enable GPS route and use the game's own waypoint. On the pause map press G for the screen center or Delete to clear the pin. |

<a id="en-9"></a>

## World

| Control | How it works |
| --- | --- |
| **Nearby vehicles & people** | Set Area radius (1-240 m). Cars never locked repeatedly unlocks nearby traffic except manual locks. Rainbow traffic cycles paint. Forcefield pushes vehicles away, Gravity field pulls them closer. Set Strength for either. |
| **Area actions** | Confirm Clear cars in area, Clear peds in area, Explode nearby cars, Kill nearby peds or Kill nearby cops. Area actions may affect allies and mission actors. Use a separate save. |
| **Restored content / Land Mine and Tear Gas** | Enabled by default. Outside missions find three-mine packs in Fort Baxter, Escobar Airport, Viceport, Downtown, Vice Point, Ocean Beach, Starfish Island and Prawn Island. Tear gas is in Washington Beach. Walk up to collect, use E to swap. Supplies return after two minutes. |
| **VCN tower Maverick / Island VCPD colors** | Both default to on. Approach the empty VCN roof pad in Downtown outside missions. Police helicopters keep their spawn island colors, gold over white in the west and green over white in the east. Pursuits request POLMAV with a CHOPPER fallback after 3 seconds. The 500 HP cap and 350 bullet damage crash threshold apply independently of paint. |
| **VCPD searchlight** | ON (default) lets the game control the pursuit searchlight. OFF keeps it dark, including on replacement helicopters and in later pursuits. The red navigation light stays under game control. |
| **VCPD** | Squad gunfire, including drive-by hits, counts toward pursuit helicopter damage. An attack order alone deals no damage. |
| **Time** | Edit Time by the minute or choose 00:00, 06:00, 12:00, 18:00 or 22:00. Freeze time and Sync system time exclude each other. Time scale applies Speed (5-500%) to simulation. Change clock speed sets One game minute (50-60000 ms). |
| **Traffic & crowds / Weather** | Enable Traffic multiplier or Ped multiplier, then set Traffic or Pedestrians from 0% to 300%. Select Sunny, Cloudy, Rainy, Foggy, Extra sunny or Hurricane to lock weather. Freeze selected weather toggles the lock. Release returns control to the game. |
| **Mission Loader / Unlock all cars** | Confirm one of 90 scripts while idle on foot outside missions. Launching a script does not prepare story prerequisites. Fail current mission requests failure. Use a separate save. Unlock all cars unlocks currently loaded vehicles once. |

<a id="en-10"></a>

## Camera & HUD

| Control | How it works |
| --- | --- |
| **Camera** | Free Camera moves with movement keys and R/F for pitch. Set Free camera speed, Mouse look and Disable player control. Lock Camera holds a view. Go to free camera teleports to the free or locked camera. Game camera restores the regular view. |
| **Top Down / Rear chase / Front chase** | Top down height and Dynamic height control the overhead view. Chase distance applies to the front and rear views. |
| **FOV & mouse** | For Vertical mouse fix and Game mouse Y see Game fixes. Camera FOV shows N/A when unavailable. Override FOV sets FOV degrees. Scale FOV multiplies this or the game's angle by FOV scale (30-200%). Current FOV shows the result limited to 20-130 degrees. Disable both to restore dynamic FOV. |
| **HUD & radar** | Player blip color defaults to orange for visibility over white areas. Select Default game blip to let the game or another mod set the color. Player blip outline adds a thin black edge by default. Minimap style selects Vanilla or Rect Classic. Health & armour bars controls the two strips on Rect Classic. With bars hidden the frame has a uniform color. |
| **Radar zoom / Radar range** | Leave Radar zoom off for automatic range. Rect Classic goes from 260 on foot to 380 at speed. Enable Radar zoom for a fixed Radar range (40-500). Higher values show more streets. |
| **GPS route / Clear GPS pin** | Enabled by default on both radars and the pause map. A recognized mission target takes priority and supplies the line color. A manual pin uses bright pink (#FF43AB). On arrival within 12 m the active manual pin clears automatically. Mission markers remain under script control. Clear GPS pin removes the manual pin. Routes follow roads in both directions and may cross story barriers. |
| **Info displays** | Player stats shows HP, armour, money and stars. Current weapon shows weapon ID and ammo. Current car shows model, health and paint. Speedometer uses km/h. Coordinates includes heading. Time and balloons shows clock and count. Framerate shows script ticks and milliseconds. Only slow frames limits it to below 30 ticks/s. |
| **Nearby entities** | Show the nearest Vehicles, Pedestrians and Objects. Select individual types and set Range (5-300 m). Turning all types off also hides the list. |

## Graphics

Before loading a save, open **Settings > Graphics > Screen Format** in the game's main menu. Use the arrows to select **Fullscreen Windowed** and press **Enter**. The borderless window fills the current monitor. Choose the monitor's native resolution to avoid scaling. The game stores Windowed and the plugin remembers the borderless choice in `%LOCALAPPDATA%\Shad0w Menu\VCS\screen-format.txt`. Select **Windowed** or **Fullscreen** and confirm to switch back.

Turn on **Scene effects** in **F7 > Graphics**. Switch it off to compare the original scene without losing your settings. This independent D3D9 pass draws before the HUD. It takes inspiration from [SkyGfx-VCS](https://github.com/gta191977649/SkyGfx-VCS) and works with the game's own materials and reflections.

| Control | How it works |
| --- | --- |
| Colour preset / Colour strength | Neutral leaves the palette alone. PS2 adds warmth, PSP boosts cool colours and Cinema pairs cool shadows with warm highlights. LSD animates hue and bends the image. Strength controls the mix. |
| LSD speed | 0% freezes the cycle. Colour strength adjusts the entire LSD effect. |
| LSD pulse / LSD neon | Pulse makes parts of the scene grow and shrink in waves. Neon adds pink and cyan fringes. Both affect only the rendered scene. Models, collisions and the HUD stay unchanged. |
| Radiosity / Bloom | Radiosity uses the game's time and weather lighting. Bloom adds a soft halo to highlights. Set either to zero to disable it. |
| Sharpen / Vignette / Film grain | Enhance edges, darken corners or add animated noise independently. |
| Trails / Trail strength | Mix in the previous frame. History clears when switching styles or resetting the device. |
| YCbCr display / Reset graphics | Simulate limited video range. Confirm the reset twice to restore only this page and disable the effects. |

<a id="en-11"></a>

## Radio

Vehicles use the game's own station display, including police cars. On foot the native font draws localized station names. The trainer label is a fallback if the game's text functions are unavailable.

| Control | How it works |
| --- | --- |
| **Sync stations** | Carry stations between vehicles without switching on the radio when you get out. Enable Unlock service radio for emergency vehicles. Synced vehicles follow the station clock. |
| **Match car volume** | Use the game's music volume on foot. The slider shows Auto. Turn this off to restore your manual level. Station sync is independent. |
| **On-foot radio / On-foot volume** | Turn walking playback on separately. Older profiles keep the last station and start with playback off. Volume ranges from 0 to 100% and starts at 35%. |
| **Mute police chatter** | Mutes dispatch calls and radio static on foot and in vehicles. Sirens, dialogue and music keep their normal volume. Off by default. The menu remembers your choice. |
| **Unlock service radio** | Use the game's station controls or pick a station here in police cars, ambulances, fire trucks and other vehicles that use police dispatch. Taxi radio stays unchanged. Off by default. Saved separately from Mute police chatter. |
| **On-foot scroll / Wheel mode** | With the menu closed use Alt + wheel for stations and the wheel alone for weapons by default. Both changes both at once. Lock station keeps weapons on the wheel. Lock weapon keeps radio only. Disable On-foot scroll to stop wheel switching. |
| **Station selection** | Choose Flash FM, V-Rock, Paradise FM, VCPR, Vice City For Lovers, Wave 103, Fresh 105 FM, Radio Espantoso or Emotion 98.3. Selecting a station on foot starts playback. Each station starts at a random point when you launch the game. Tune back in to hear the current broadcast. The game stream and local MP3 fallback share the same clock. Cars use the in-game radio and Turn car radio off. A popup shows station changes. |

<a id="en-12"></a>

## Miscellaneous

| Control | How it works |
| --- | --- |
| **Fort Baxter / Access** | Choose Game default, Always open, Skin #000 or the combined #000 / #011 rule. Apply to selects Gate + barracks, Gate only or Barracks only. Approach the gate in free roam. Enter barracks on foot and use the save icon. Missions suspend access. Army Fatigues equips #000. Check Current skin and Access status. |
| **Soldiers** | Follow access uses the access rule. Always friendly and Game default override it. Check Military status. Recruit soldiers through Any faction regardless of attitude. A patrol can transfer command to another soldier. |
| **Shad0w Bot** | By default, on foot outside missions, Recruit henchman selects the closest eligible recruit. Early recruitment also allows civilians before the gang unlock. Aim to recruit with RMB + Caps Lock while the menu is closed. Mission actors are excluded. Wait for the confirmation popup. Up to three existing allies can join. Dismiss henchman releases the selected member. |
| **Squad sprint** | Enable this in Miscellaneous > Shad0w Bot to sprint to the car, approach a target or catch up with Vic. Recruits react to drive-by attacks on the car. They can draw a random melee weapon against a nearby enemy and switch back to a firearm for distant targets. |
| **Recruit in missions** | Hire nearby ambient NPCs during missions. Scripted actors stay protected. Spawn Lance Vance also works in recognised missions without story Lance, including Vigilante. Both characters must be on foot for recruitment. |
| **Spawn Lance Vance** | On foot in free roam, select **Spawn Lance Vance**. Lance (#137) appears near Vic with 150 HP and 150 armour. He uses one of three slots. Neither Early recruitment nor Any faction is required. Only one Lance can join at a time. When a mission needs Lance, the trainer removes its copy from the squad. You can spawn him again after the mission. To rehire the same dismissed Lance while he is still nearby, aim at him within 12 m and press RMB + Caps Lock. He keeps his current health and armour. |
| **Lance voice** | Select **OFF** to mute Lance in the car and in combat. The setting saves automatically. With **ON**, volume and stereo position follow Lance. Lance joins in stages so the game can initialize his movement on the first spawn. |
| **Order attack** | Hold RMB over a person or vehicle and tap Alt within 100 m. A visible attacker targeting the group can interrupt the order. Recruits resume the order, react to hits and red targets, and try to reach a clear line of sight. They may attack someone a mission asks you to follow. Dismiss them before such tasks. Vigilante permits squad damage to marked suspects. |
| **Squad behavior** | Green squares mark recruits. Joining gives 150 HP and 150 armour. They retain a usable firearm or get the selected SMG, with ammo replenishment. Boarding takes priority when Vic drives. A follower over 100 m behind can warp into a free passenger seat. On foot a distant member can regroup outside combat. Drive-by uses an SMG. Bike passengers avoid firing through Vic. Explosions remain dangerous. |
| **Any faction** | starts off. Enable it and use **RMB + Caps Lock** in free roam to recruit soldiers, police, emergency workers or rival gang members. Once accepted, they drop their previous target and take Vic's gang role while keeping their model. Dismissal restores their original faction. |
| **Default SMG** | equips unarmed recruits and passengers who lack an SMG. Passengers keep their own SMG even if they use a rifle on foot. Pick **Scorpion** (default), Uzi, Silenced Ingram or MP5. |
| **Copy weapon** | supports pistols, shotguns, SMGs, rifles and sniper rifles. Both characters must be on foot within 12 m. Close the menu, aim at a recruit with **RMB** and press **Shift + G**. The popup identifies the member and weapon. Vic keeps his ammo. A copied SMG takes priority in vehicles. Other copied guns return on foot. |
| **Squad health** | shows each recruit's number above the radar with pink health and cyan armour. Health turns red at 25% or below. Opening the panel hides the bars. |
| **Regroup on respawn** | brings survivors back after death or arrest. If the game removes a living recruit during respawn, the trainer tries to recreate them at the hospital or police station with the same model, weapon, health and armour. |
| **Drive-by fire rate** | adjusts passenger fire from 10% to 100% in steps of 10 percentage points. New profiles start at 30%. Existing profiles keep their saved value. The setting saves automatically. |
| **Drive-by accuracy** | Set passenger aim from 10% to 100% in steps of 10. The default is 50%. Recruits regain their previous accuracy on foot. Passengers keep their own SMG if they have one. After four seconds without a target they sit back inside the car. They lean out again when a target is available. |
| **Heal squad** | Spend $2000 once to restore all wounded recruits to 150 HP. Armour stays unchanged. There is no charge if nobody needs healing. |
| **Vehicle locks** | Target car shows the current vehicle or one in front of Vic. Select Car doors or press Shift + L. Door lock icon controls the HUD indicator. Red means locked, green means unlocked. |

<a id="en-13"></a>

## Trainer Settings

In the F7 main menu, confirm **Offload menu** twice to disable the trainer until you restart GTA VCS. This dismisses your squad. Save any settings you want to keep first.

| Control | How it works |
| --- | --- |
| **Controls** | Menu & movement keys changes panel, flight, TurboKey, BrakeKey and JumpKey bindings. Arrow keys in menu adds arrow navigation. Move up / down and Select / back show fixed alternatives. Select a binding, press a key, Delete to clear an optional binding or Esc to cancel. Conflicting required keys are rejected. |
| **Custom shortcuts** | Bind Refill (health and armour), Fix (vehicle), ClearStars, SpawnLast (vehicle), FreeCam, GoToSlot1, StopAll (disable modifiers), NextPackage (balloon), SaveCar (select current vehicle) and PaySpray. Save settings persists bindings. |
| **Size & position** | Width (320-720), Rows (6-25), Font (14-26), Left and Top change panel size and position. |
| **Auto-save / Save trainer settings** | Turning Auto-save off saves that choice. Later changes last for this session until you save manually or turn Auto-save back on. Confirm Reset to defaults twice to save factory settings, including Auto-save ON. Saved cars and locations remain. |
| **Load settings incl. toggles / Reload values and keys** | Load the full profile or reload only values and bindings while retaining current toggles, camera mode and station. Disable modifiers stops active modifiers. Confirm Reset to defaults to replace current configuration. |
| **Diagnostics** | Model ID shows model name and loading status. Inspect Player handle, Car handle, Model, Weapon, Magazine size, Remote car, Mission state, Save menu, Mouse delta, Balloons and Engine tick. Save menu reports unavailable, busy, exit car or ready. |
| **About** | Check the Shad0w Menu version, platform, project origin and signature status. **GitHub repository** opens the Shad0wWorks project. **GitHub release** on the main menu opens the latest release. |
| **Profile and logs** | In %LOCALAPPDATA%\Shad0w Menu\VCS, settings.ini stores preferences, teleports.txt stores saved positions and saved-locations.txt stores vehicles. Shad0w.log records startup. Operations.log records actions. Only the diagnostic build adds WineDiagnostics.log for F7, focus, player and drawing checks. Wine support needs separate testing. |

## Русский

[English](FEATURES_EN.md) / [Русский](FEATURES_RU.md) / [Polski](FEATURES_PL.md) · [Снимки из игры](README.md#game) · [Галерея меню](README.md#gallery)

**[Отряд и Форт Бакстер](SQUAD_AND_FORT.md#ru)** · [Приказы](SQUAD_AND_FORT.md#ru-orders) · [Ворота и казарма](SQUAD_AND_FORT.md#ru-fort) · [Новые функции](SQUAD_AND_FORT.md#ru-new)

Для одиночной игры на ПК x64. Нажмите **F7** и выберите раздел. Названия пунктов даны как в английском меню. Для проверки миссий используйте отдельное сохранение. Описание основано на коде и автономных тестах. Поведение в игре требует проверки.

[Исправления ошибок игры](#ru-1) / [Управление](#ru-2)

[Player](#ru-3) / [Movement](#ru-4) / [Weapons](#ru-5) / [Vehicles](#ru-6) / [Spawn & manage](#ru-7)

[Teleports](#ru-8) / [World](#ru-9) / [Camera & HUD](#ru-10) / [Graphics](#graphics) / [Radio](#ru-11) / [Miscellaneous](#ru-12) / [Trainer Settings](#ru-13)

<a id="ru-1"></a>

## Исправления ошибок игры

Откройте **F7 > Trainer Settings > Game fixes**. В новом профиле все 11 исправлений включены. Сохранённые настройки остаются в силе. Отключите отдельные исправления, если их уже вносит другой патч, или выберите **All game fixes**. **Mixed** означает, что включена только часть исправлений. Если **Auto-save** выключен, выберите **Save trainer settings**. Перезапустите GTA VCS. Чувствительность **Vertical mouse fix** меняется сразу и доступна также в **FOV & mouse**.

Оставьте **Land Mine** включённым, если другой патч не исправляет установку мин. Иначе игра может вылететь. Вместе с **Minimap arrow** отключается обводка. **Police helicopter** включает замену модели, окраску и управление прожектором. Защита сохранений остаётся активной.

| Пункт | Как пользоваться |
| --- | --- |
| **Реплики Вика** | В свободной игре и в Vigilante после 20 секунд тишины трейнер повторяет выбор подходящей реплики через звуковую систему игры. После 35 секунд попадание по противнику может вызвать боевую реплику. Момент воспроизведения определяет игра. |
| **Kill Phil (REN_C3)** | Синяя шкала Фила теряла 0,25 пункта за проход скрипта даже без попаданий. Чем чаще выполнялся скрипт, тем меньше времени оставалось на спасение. Теперь шкала теряет 7,5 пункта за игровую секунду. За основу взяты 30 обновлений в секунду. Урон и условия провала сохранены. Проверяются миссия и код команды в памяти. Вторая часть и файл main.scm остаются без изменений. |
| **Crosshair** | Попадания могли уходить выше или ниже точки прицела. Автокоррекция по вертикали учитывает угол обзора, пропорции экрана и масштаб интерфейса. Разброс оружия сохраняется. Оценивайте следы на стене, а не вспышку у ствола. |
| **Vertical mouse fix** | Настройте чувствительность по вертикали в Camera & HUD > FOV & mouse. Начальное значение Game mouse Y равно 63%. При 100% сохраняется исходная чувствительность. Поправка действует только для обычной камеры. |
| **Alt + Tab** | Когда окно теряет фокус, защита блокирует попытки игры перетащить указатель в угол экрана или обратно в окно игры. |
| **Minimap arrow** | Другие значки могли закрывать игрока. Стрелка на мини-карте рисуется последней. Контур и цвет настраиваются отдельно. Порядок значков на карте паузы сохранён. |
| **Land Mine** | При установке мины игра могла вылететь во время поиска анимации. Защита перехватывает действие до этого шага и работает даже при отключённых припасах. Пока исходный персонаж доступен, источником взрыва считается Вик. Убийства и розыск учитывает игра. |
| **Vehicle lights** | После гибели водителя огни машины или мотоцикла могли оставаться в воздухе. Застывшие огни следуют за положением и поворотом исходного транспорта, пока он существует. После падения водителя пять маячков VCPD WinterGreen следуют за мотоциклом. |
| **Police helicopter** | Вертолёт мог продолжать стрелять после гибели пилота. При потере отслеживаемого пилота погони запускается штатное падение. Транспорт игрока и специальные слоты скриптов исключены. Для остальных POLMAV отдельно проверяется гибель полицейских пассажиров и прикреплённых стрелков. |
| **Sector bounds** | Отрицательный индекс сектора мог привести к обращению за пределами карты. Проверка направляет такие индексы в запасную ветку игры. Повреждённые сохранения и отсутствующие данные карты она не восстанавливает. |
| **NPC look target** | При реакции на угрозу персонаж мог повернуться к уже удалённой цели. Защита пропускает команду, если персонаж или цель отсутствует. |

<a id="ru-2"></a>

## Управление

| Пункт | Как пользоваться |
| --- | --- |
| **F7 / F3** | Открыть или закрыть меню на ходу и за рулём. В меню F3 ищет пункт по названию. Выбор результата открывает нужную строку без её запуска. Модели ищите внутри каталога. Логотип и версия видны, пока игра в фокусе. |
| **NumPad 8 / 2 / 4 / 6 / 5 / 0** | Вверх/вниз, уменьшить/увеличить, выбрать и вернуться. Включите Num Lock. Для подтверждения повторите выбор за 3 секунды. Цифровой блок и Esc перехватываются только в открытом меню. |
| **PgUp / PgDn / Home / End** | Переместиться на строку или к началу и концу списка. Enter выбирает, Backspace возвращает или удаляет символ, Delete очищает текст, Esc отменяет или возвращает назад. Внизу видны текущие клавиши и постоянные сочетания. |
| **N/A / Unavailable** | Не удалось проверить нужную функцию игры или сигнатуру. Часть строк появляется только при подходящих условиях, например в машине, в магазине или с отрядом. |

<a id="ru-3"></a>

## Player

| Пункт | Как пользоваться |
| --- | --- |
| **Skins** | Vic's outfits содержит 14 костюмов. В Character models доступны Search name or ID (поиск по имени или номеру) и группы All characters, Police & emergency, Gangs, Story & special и Civilians. Всего 146 моделей. Меняйте облик пешком вне миссий, с обычной камерой и без полёта. Current skin показывает модель. Restore Vic возвращает последнюю одежду Вика или стандартную. |
| **Health & armour** | Выберите HP (1-9999) или Armour (0-9999) и примените Set health или Set armour. Health loop поддерживает минимум здоровья. Альтернатива No health gain запрещает его рост. Extinguish fire тушит огонь. Ignite player и Kill player требуют подтверждения. |
| **Wanted level** | Wanted level меняет звёзды, Clear wanted level снимает розыск. Клавишами 4/6 задайте Max Most Wanted Level от 0 до 6 и нажмите 5. Keep max stars и Never wanted исключают друг друга. Set 6 stars now поднимает лимит при необходимости. Restore game limit возвращает управление игре. Everyone ignores player меняет реакцию NPC. |
| **Money / Perks** | Укажите Amount и выберите Add money или Remove money. В Perks доступны бесконечная выносливость Never tired, быстрая перезарядка Fast reload, бесплатная больница Free healthcare и освобождение без оплаты Free jail. |
| **God Mode / Visible** | Защита Вика от урона. В Visible клавиша 4 скрывает, 6 показывает, 5 переключает. |
| **Open save menu** | Вне миссии выйдите из машины, дважды подтвердите действие и выберите слот. После загрузки Вик появится в доступном убежище. Перед открытием меню трейнер проверяет процедуру сохранения и данные убежища. Если функция недоступна, используйте обычную точку сохранения. |

<a id="ru-4"></a>

## Movement

| Пункт | Как пользоваться |
| --- | --- |
| **Super Speed / Super Jump** | Включаются отдельно. On-foot speed и Jump force меняются от 50% до 400%, норма 100%. Используйте клавиши движения и игровую кнопку прыжка. Меняется импульс, поэтому удвоенная сила может дать больше чем двойную высоту. |
| **Airbreak / F6** | Полёт пешком или в машине. WASD перемещает, мышь задаёт направление, стрелки вверх/вниз меняют высоту, влево/вправо поворачивают. Средняя кнопка выравнивает наклон. Пешком удерживайте ПКМ для прицеливания и нажимайте ЛКМ для выстрела. Прицелом управляет игра. При стрельбе вниз траектория и дальность могут корректироваться. |
| **Airbreak controls** | Mouse steering, Follow flight camera и Invert mouse Y задают управление мышью. Настройте Mouse sensitivity, Vertical sensitivity vs X (100% уравнивает оси), Airbreak speed и Turn speed. Middle Mouse Fly позволяет летать при удержании средней кнопки вне Airbreak. |
| **Quake / Half-Life movement** | Enable movement включает другую физику движения. В Presets есть Half-Life 1 и 2, смешанные варианты, BHop и Surf. Auto hop повторяет прыжки при удержании JumpKey (H). Velocity HUD показывает скорость, Speed cap применяет Limit. |
| **Movement tuning** | Steps задаёт число шагов расчёта. Mode 0 BHop 1 HL1 2 ABH 3 Mix выбирает стиль прыжка. Acceleration x 0.1, Air accel x 0.1 и Friction x 0.1 задаются в десятых долях. Также доступны Jump gravity, Jump height, Move speed и Sprint speed. |

<a id="ru-5"></a>

## Weapons

| Пункт | Как пользоваться |
| --- | --- |
| **Give Weapons / Set Active Weapon** | Выдайте предмет из 36 позиций или переключитесь на имеющийся. В Weapon Packs доступны Street, Heavy и Full loadout. Remove all weapons после подтверждения отменяет очередь выдачи и очищает инвентарь. |
| **Ammo & aiming** | Ammo on spawn задаёт 1-25000 патронов при выдаче. Full ammo и Full clip разово пополняют запас и магазин. Unlimited ammo и No reload делают это постоянно. No Recoil подавляет тряску камеры, в том числе от других источников. No Spread устанавливает точность 100. Разлёт дроби может сохраниться. |
| **Weapon keys / Weapon hotkeys** | Назначьте клавиши по названиям оружия и включите Weapon hotkeys для выдачи по кнопке. Save settings сохраняет привязки. |
| **Spawn mine pickup** | Пешком создайте упаковку из трёх мин в 2,5 м впереди, даже если припасы на карте отключены. Лимит восемь упаковок. Два слоя свечения используют цвета гранаты. Подойдите к упаковке или нажмите E при закрытом меню для замены другого метательного оружия. Дальше 180 м упаковки исчезают. |
| **Land Mine** | Выберите мину и наведите ПКМ на землю. Мятный прицел разрешает установку, красный запрещает. Нажмите ЛКМ для установки или используйте только ЛКМ для быстрой установки. Отойдите более чем на 3 м. Через 1,4 секунды мина взводится и опасна для Вика. До восьми мин исчезают через 3 минуты или на расстоянии свыше 180 м. |
| **Ammu-Nation - Tear Gas x3  $250** | Включите Land Mine and Tear Gas и зайдите пешком в магазин в Ocean Beach, Vice Point или Downtown. Подтвердите покупку трёх газовых гранат в Weapons. Мины в этих магазинах не продаются. |

<a id="ru-6"></a>

## Vehicles

| Пункт | Как пользоваться |
| --- | --- |
| **Car God Mode / Health loop** | Защитите текущий транспорт или поддерживайте здоровье на уровне 1000 до уничтожения. Repair car полностью ремонтирует поддерживаемые машины и мотоциклы, остальным восстанавливает HP. Out of Car позволяет выйти. |
| **Pay 'n' Spray** | За рулём машины или мотоцикла активируйте ремонт, перекраску и временную приостановку розыска по правилам гаража. Нужно иметь $100, если услуга платная. Деньги списываются при розыске или здоровье транспорта ниже 970. |
| **Doors, engine & body** | Extinguish vehicle тушит огонь. Переключайте Engine, Visible и Collision. Lock doors запрещает вход, Lock both ways также выход, Unlock снимает блокировку. Flip upright переворачивает машину на колёса. Explode vehicle требует подтверждения. |
| **Body effects** | Парные команды on/off включают и отключают Comedy controls (необычное управление), Heavy, Siren, Strong body и Watertight. Результат зависит от класса транспорта. |
| **Driving** | Включите Turbo, удерживайте Shift и настройте Turbo amount. Superbrake использует Ctrl и Brake strength. Fast Cornering меняет Traction x 0.1. Gravity modifier задаёт Vertical impulse. Для Hydraulics используйте H и Jump. Для поворота в воздухе включите `Air Control  /  Alt` и удерживайте Alt. Stop останавливает движение. |
| **Spin & bursts / Flying cars** | Включите Spin со скоростью Spin speed или дайте импульс Spin burst X, Y либо Z. Включите Flying cars. Вверх поднимает, WASD перемещает, влево/вправо поворачивают, вниз снижает. Настройте Speed, Acceleration и Lift или выберите Cruise preset либо Sport preset. Перед отключением приземлитесь. |
| **Paint / Vehicle Flags** | Выберите Primary или Secondary в Color palette либо пару цветов модели из Carcols Entries. Bulletproof tyres, Strong vehicle и Damage immunity независимы. Кузов всё ещё может деформироваться. Unset означает, что флаг не записан в слоте. |
| **Warp** | Задайте Warp distance от 1 до 500 м. Warp forward и Warp backward перемещают транспорт вдоль его оси. Заранее проверьте место назначения. |
| **Garage & saved locations** | Select current car запоминает машину в мире. В Selected vehicle доступны Vehicle Flags, Teleport to car, Warp into car, Repair, Engine, Bring car и Forget selected car. Садитесь в выбранную машину пешком. После её исчезновения выберите другую. |
| **Save vehicle location / Saved vehicles** | Доступно 32 слота для машин отдельно от телепортов. В слоте есть Teleport here, Route here, Vehicle Flags, Spawn copy nearby, Spawn at saved position (встаньте на расстоянии 4-150 м), Rename и Delete slot. Сохранённые флаги применяются к копии. |

<a id="ru-7"></a>

## Spawn & manage

| Пункт | Как пользоваться |
| --- | --- |
| **Vehicles / Characters / Objects** | Model List содержит 109 моделей транспорта, 146 персонажей или 356 объектов. Используйте Search по названию или номеру, Manual input by ID или Recent Models. Движок может отклонить неподходящую модель. Транспорт может исчезнуть вдали. |
| **Vehicles / Characters** | Enter spawned vehicle и экспериментальный Remote control исключают друг друга. В Spawn Options выберите Weapon, Accuracy (0-100), God Mode и один из режимов Bodyguards или Stand still. Clone player as civilian использует поддерживаемый костюм Вика. |
| **Select Object / Edit Selected** | Если нет выделенного объекта, нажмите Select a spawned object. Move step задаётся в дециметрах, Rotate step в градусах. Move и Rotate действуют по X, Y и Z. Для выбранного объекта доступны Reset rotation, Make dynamic, Make static, Collision on, Collision off, Go to object и Remove object. |
| **Spawned entities / Despawn** | Выберите машину для управления, персонажа для перехода к нему или объект для редактирования. В Despawn выберите Choose one, Despawn cars, Despawn pedestrians, Despawn objects или Despawn all и подтвердите удаление. Занятые машины и устаревшие ссылки пропускаются. |

<a id="ru-8"></a>

## Teleports

| Пункт | Как пользоваться |
| --- | --- |
| **Locations / Red Balloons** | Телепорт в одно из 105 мест. Для 99 шаров сначала включите Airbreak. Вик окажется в 8 м от шара на его высоте. Подождите до 10 секунд, пока игра создаст шар. Для 53 и 54 войдите в Vice Point Mall. [x] означает собран, [ ] остался, [?] статус неизвестен. |
| **Saved Teleports / Save Teleport** | Сохраните именованную точку в одном из 32 слотов. Подтвердите перезапись. У точки доступны Teleport here, Route here, Rename, координаты и Delete slot. Return to previous position возвращает на предыдущую позицию. |
| **Enter XYZ** | Настройте X, Y, Z и Step (1-500 дм). Выберите ось для ввода числа. Teleport перемещает Вика, Route here ставит метку. Шаг общий с редактором объектов. |
| **GPS destinations** | Выберите место для прокладки маршрута без телепортации. Route here работает и в слотах машин. Обе команды включают GPS route и используют игровую метку. На карте паузы G ставит метку в центре экрана, Delete удаляет её. |

<a id="ru-9"></a>

## World

| Пункт | Как пользоваться |
| --- | --- |
| **Nearby vehicles & people** | Задайте Area radius (1-240 м). Cars never locked открывает машины рядом, кроме запертых вручную. Rainbow traffic меняет окраску. Forcefield отталкивает машины, Gravity field притягивает. Сила задаётся в Strength. |
| **Area actions** | Подтвердите Clear cars in area, Clear peds in area, Explode nearby cars, Kill nearby peds или Kill nearby cops. Действия в области могут затронуть союзников и участников миссии. Используйте отдельное сохранение. |
| **Restored content / Land Mine and Tear Gas** | По умолчанию включено. Вне миссий ищите упаковки по три мины в Fort Baxter, аэропорту Escobar, Viceport, Downtown, Vice Point, Ocean Beach, на Starfish Island и Prawn Island. Газ находится в Washington Beach. Подойдите для подбора, E заменяет оружие. Припасы возвращаются через две минуты. |
| **VCN tower Maverick / Island VCPD colors** | Обе опции включены изначально. Вне миссии подойдите к свободной площадке VCN в Downtown. Окраска полиции зависит от острова появления. На западе середина золотая, на востоке зелёная, низ белый. Для погони запрашивается POLMAV, через 3 секунды возможен запасной CHOPPER. Предел 500 HP и падение при 350 единицах урона от пуль действуют независимо от окраски. |
| **VCPD searchlight** | ON (по умолчанию) оставляет управление прожектором игре. OFF отключает прожектор полицейских вертолётов, в том числе при смене вертолёта и в следующих погонях. Красный навигационный огонь работает как обычно. |
| **VCPD** | Попадания бойцов отряда по полицейскому вертолёту засчитываются и при стрельбе из машины. Сама команда атаковать урона не наносит. |
| **Time** | Меняйте Time по минутам или выберите 00:00, 06:00, 12:00, 18:00 либо 22:00. Freeze time и Sync system time несовместимы. Time scale применяет Speed (5-500%) к симуляции. Change clock speed задаёт One game minute (50-60000 мс). |
| **Traffic & crowds / Weather** | Включите Traffic multiplier или Ped multiplier и настройте Traffic либо Pedestrians от 0% до 300%. Выбор Sunny, Cloudy, Rainy, Foggy, Extra sunny или Hurricane фиксирует погоду. Freeze selected weather переключает фиксацию, Release возвращает управление игре. |
| **Mission Loader / Unlock all cars** | Подтвердите один из 90 скриптов, стоя пешком вне миссий. Запуск скрипта не подготавливает сюжетные условия. Fail current mission запрашивает провал задания. Используйте отдельное сохранение. Unlock all cars разово открывает загруженные машины. |

<a id="ru-10"></a>

## Camera & HUD

| Пункт | Как пользоваться |
| --- | --- |
| **Camera** | Free Camera перемещается клавишами движения, R/F меняют наклон. Настройте Free camera speed, Mouse look и Disable player control. Lock Camera фиксирует вид. Go to free camera перемещает к свободной или зафиксированной камере. Game camera возвращает обычный вид. |
| **Top Down / Rear chase / Front chase** | Top down height и Dynamic height настраивают высоту вида сверху. Chase distance задаёт дистанцию камеры спереди и сзади. |
| **FOV & mouse** | Vertical mouse fix и Game mouse Y описаны в разделе исправлений. При недоступности Camera FOV показывает N/A. Override FOV задаёт FOV degrees. Scale FOV умножает этот или игровой угол на FOV scale (30-200%). Current FOV показывает результат в пределах 20-130 градусов. Отключите обе опции для динамического угла. |
| **HUD & radar** | Player blip color изначально оранжевый для видимости на белом фоне. Выберите Default game blip, чтобы цвет задавала игра или другой мод. Player blip outline добавляет тонкий чёрный контур. Minimap style выбирает Vanilla или Rect Classic. Health & armour bars управляет двумя полосами Rect Classic. Без полос рамка одноцветная. |
| **Radar zoom / Radar range** | Отключите Radar zoom для автоматического масштаба. В Rect Classic радиус меняется от 260 пешком до 380 на скорости. Включите Radar zoom для фиксированного Radar range (40-500). Чем больше значение, тем больше улиц видно. |
| **GPS route / Clear GPS pin** | Изначально включено на обоих радарах и карте паузы. Цель миссии имеет приоритет и задаёт цвет линии. Ручная метка даёт ярко-розовую линию (#FF43AB). При сближении до 12 м активная ручная метка удаляется. Метками миссии управляет скрипт. Clear GPS pin удаляет ручную метку. Маршрут учитывает дороги в обе стороны и может проходить через сюжетные блокировки. |
| **Info displays** | Player stats показывает HP, броню, деньги и звёзды. Current weapon показывает ID и патроны. Current car выводит модель, здоровье и цвета. Speedometer показывает км/ч. Coordinates включает направление. Time and balloons выводит время и счётчик шаров. Framerate показывает частоту скрипта и миллисекунды, Only slow frames ограничивает вывод значениями ниже 30 обновлений/с. |
| **Nearby entities** | Список ближайшего транспорта Vehicles, персонажей Pedestrians и объектов Objects. Выберите типы и Range (5-300 м). Отключение всех типов скрывает список. |

## Graphics

Перед загрузкой сохранения откройте **Settings > Graphics > Screen Format** в главном меню игры. Стрелками выберите **Fullscreen Windowed** и нажмите **Enter**. Окно без рамки займёт весь экран текущего монитора. Чтобы избежать масштабирования, выберите родное разрешение монитора. Игра сохраняет режим Windowed, а плагин запоминает выбор окна без рамки в `%LOCALAPPDATA%\Shad0w Menu\VCS\screen-format.txt`. Чтобы вернуться, выберите **Windowed** или **Fullscreen** и подтвердите выбор.

Включите **Scene effects** в **F7 > Graphics**. Выключите для сравнения с исходным изображением. Значения сохранятся. Эффекты на основе идей [SkyGfx-VCS](https://github.com/gta191977649/SkyGfx-VCS) обрабатывают сцену до вывода интерфейса. Материалы и отражения остаются штатными.

| Настройка | Действие |
| --- | --- |
| Colour preset / Colour strength | Neutral сохраняет палитру. PS2 добавляет тёплые тона, PSP усиливает холодные цвета, Cinema сочетает холодные тени и тёплый свет. LSD плавно меняет оттенки и искажает изображение. Настройте силу эффекта ползунком. |
| LSD speed | 0% останавливает цикл. Colour strength регулирует силу всего эффекта LSD. |
| LSD pulse / LSD neon | Участки изображения волнообразно растут и сжимаются. Второй ползунок добавляет розовые и бирюзовые контуры. Модели, коллизии и интерфейс остаются без изменений. |
| Radiosity / Bloom | Свечение с учётом времени суток и погоды и мягкий ореол вокруг ярких участков. Каждый эффект можно отключить значением 0. |
| Sharpen / Vignette / Film grain | Резкость, затемнение по краям и зернистость плёнки. |
| Trails / Trail strength | Добавляет след предыдущего кадра. При смене стиля или сбросе устройства история очищается. |
| YCbCr display / Reset graphics | Имитация ограниченного видеодиапазона. Двойное подтверждение сбрасывает только настройки графики и выключает эффекты. |

<a id="ru-11"></a>

## Radio

В транспорте, включая полицейские машины, название станции выводит сама игра. Пешком используется игровой шрифт и перевод из игры. Если функции вывода текста недоступны, пешком появится уведомление меню.

| Пункт | Как пользоваться |
| --- | --- |
| **Sync stations** | Переносит станцию между машинами. При выходе из машины выключенное радио не включается. Для спецтранспорта включите Unlock service radio. Синхронизированные машины используют часы радиостанции. |
| **Match car volume** | Радио пешком использует громкость музыки в машине. Ползунок показывает Auto. При отключении вернётся прежняя громкость. Синхронизация станций работает отдельно. |
| **On-foot radio / On-foot volume** | Включайте радио пешком отдельно. В старых профилях станция сохранена, а радио пешком изначально выключено. Громкость от 0 до 100%, по умолчанию 35%. |
| **Mute police chatter** | Отключает сообщения диспетчера и шум полицейской рации пешком и в транспорте. Громкость сирен, диалогов и музыки не меняется. По умолчанию опция выключена. Меню запоминает ваш выбор. |
| **Unlock service radio** | Позволяет слушать обычные станции в полицейских машинах, скорой помощи, пожарных машинах и другом транспорте с полицейской рацией. Переключайте станции штатными клавишами игры или выбирайте их здесь. Радио такси не меняется. По умолчанию выключено. Настройка сохраняется отдельно от Mute police chatter. |
| **On-foot scroll / Wheel mode** | При закрытом меню по умолчанию Alt + колесо меняет станции, колесо без Alt меняет оружие. Both меняет оба сразу. Lock station оставляет смену оружия, Lock weapon только радио. Отключите On-foot scroll для отмены смены станций колёсиком. |
| **Station selection** | Выберите Flash FM, V-Rock, Paradise FM, VCPR, Vice City For Lovers, Wave 103, Fresh 105 FM, Radio Espantoso или Emotion 98.3. Пешком выбор станции включает радио. При запуске игры каждая станция начинает эфир со случайного места. Вернувшись на станцию, вы услышите текущий момент передачи. У игрового радио и запасного MP3 общие часы. В машине работает штатное радио и Turn car radio off. При смене появляется уведомление. |

<a id="ru-12"></a>

## Miscellaneous

| Пункт | Как пользоваться |
| --- | --- |
| **Fort Baxter / Access** | Выберите Game default, Always open, Skin #000 или режим для #000 и #011. В Apply to выберите Gate + barracks, Gate only или Barracks only. Подъезжайте к воротам вне заданий. В казарму войдите пешком и используйте значок сохранения. Во время миссий доступ приостанавливается. Army Fatigues надевает форму #000. Проверьте Current skin и Access status. |
| **Soldiers** | Follow access следует правилам доступа. Always friendly и Game default меняют это поведение. Результат виден в Military status. Для набора солдат включите Any faction независимо от отношения армии. Патруль может передать командование другому бойцу. |
| **Shad0w Bot** | По умолчанию пешком вне миссий Recruit henchman выбирает ближайшего доступного кандидата. Early recruitment позволяет нанимать и гражданских до открытия банды. Для Aim to recruit закройте меню, прицельтесь ПКМ и нажмите Caps Lock. Персонажи заданий исключены. Дождитесь уведомления. Можно взять до трёх существующих союзников. Dismiss henchman отпускает выбранного бойца. |
| **Squad sprint** | Включите в Miscellaneous > Shad0w Bot, чтобы бойцы спринтом догоняли Вика, бежали к цели или к машине. Бойцы реагируют на обстрел машины Вика пассажирами. Против врага рядом они могут взять случайное оружие ближнего боя, а затем вернуться к стрельбе по дальним целям. |
| **Recruit in missions** | Позволяет нанимать прохожих во время заданий. Сценарные персонажи защищены. В распознанных миссиях без сюжетного Лэнса, включая Vigilante, доступен Spawn Lance Vance. Выйдите из машины перед наймом. |
| **Spawn Lance Vance** | Вне миссии выйдите из машины и выберите **Spawn Lance Vance**. Рядом с Виком появится Лэнс (#137) со 150 единицами здоровья и 150 единицами брони. Он занимает одно из трёх мест. Early recruitment и Any faction не требуются. В отряде может быть только один Лэнс. В начале миссии с участием Лэнса трейнер убирает его копию из отряда. После миссии Лэнса можно вызвать снова. Чтобы снова принять Лэнса после увольнения, пока он рядом, наведите на него прицел с расстояния до 12 м и нажмите ПКМ + Caps Lock. Здоровье и броня сохраняются. |
| **Lance voice** | Выберите **OFF**, чтобы отключить реплики Лэнса в машине и в бою. Выбор сохраняется автоматически. При **ON** громкость и направление звука зависят от положения Лэнса. Лэнс вступает в отряд поэтапно, чтобы игра успела запустить его движение при первом появлении. |
| **Order attack** | Удерживайте ПКМ на персонаже или машине в пределах 100 м и нажмите Alt. Видимый противник, угрожающий группе, может прервать приказ. Бойцы возвращаются к приказу, реагируют на попадания и красные цели, ищут открытую линию огня. Они могут атаковать цель слежки. Перед такими заданиями распустите отряд. В Vigilante группа может наносить урон отмеченным подозреваемым. |
| **Squad behavior** | Зелёные квадраты обозначают бойцов. При вступлении каждый получает 150 HP и 150 брони. Сохраняется подходящее огнестрельное оружие, иначе выдаётся выбранный пистолет-пулемёт. Запас патронов пополняется. Когда Вик за рулём, посадка важнее боя. Отставший более чем на 100 м боец может переместиться на свободное место. Пешком вне боя группа может воссоединиться. Для стрельбы из транспорта используется пистолет-пулемёт. На мотоцикле пассажир избегает стрельбы через Вика. Взрывы по-прежнему опасны. |
| **Any faction** | по умолчанию выключено. Включите и нажмите **ПКМ + Caps Lock** вне миссии, чтобы нанять солдата, полицейского, медика, пожарного или члена другой банды. После вступления боец забывает прежнюю цель и получает роль члена банды Вика. Внешность сохраняется. При увольнении возвращается прежняя фракция. |
| **Default SMG** | даёт оружие безоружным бойцам и пассажирам без пистолета-пулемёта. В машине боец сохраняет свой пистолет-пулемёт, даже если пешком использует винтовку. По умолчанию это **Scorpion**. Также доступны Uzi, Silenced Ingram и MP5. |
| **Copy weapon** | копирует пистолет, дробовик, пистолет-пулемёт, автомат или снайперскую винтовку. Оба персонажа должны быть пешком в пределах 12 м. Закройте меню, наведите прицел на бойца с помощью **ПКМ** и нажмите **Shift + G**. В сообщении появятся номер бойца и оружие. Патроны Вика сохраняются. Скопированный пистолет-пулемёт имеет приоритет в машине, остальное оружие возвращается после выхода. |
| **Squad health** | показывает над радаром номер бойца, розовую полоску здоровья и бирюзовую полоску брони. При 25% здоровья и ниже полоска становится красной. При открытом меню полоски скрыты. |
| **Regroup on respawn** | возвращает выживших бойцов после гибели или ареста Вика. Если при возрождении игра удалит живого бойца, меню попытается восстановить его у больницы или полицейского участка с той же моделью, оружием, запасом здоровья и брони. |
| **Drive-by fire rate** | меняет темп стрельбы пассажиров от 10% до 100% с шагом в 10 процентных пунктов. В новом профиле темп равен 30%. В существующем профиле сохраняется выбранное значение. Настройка сохраняется автоматически. |
| **Drive-by accuracy** | Точность пассажиров от 10% до 100% с шагом в 10 пунктов. По умолчанию 50%. После выхода из машины восстанавливается прежняя точность. Пассажиры сохраняют свой пистолет-пулемёт, если он у них есть. Через четыре секунды без цели они садятся обратно в салон. Когда появляется цель, они снова высовываются из окна. |
| **Heal squad** | За $2000 восстанавливает здоровье всех раненых бойцов до 150 HP. Броня не меняется. Если лечение никому не нужно, деньги не списываются. |
| **Vehicle locks** | Target car показывает текущую машину или машину перед Виком. Выберите Car doors или нажмите Shift + L. Door lock icon включает индикатор. Красный означает закрыто, зелёный открыто. |

<a id="ru-13"></a>

## Trainer Settings

В главном меню F7 дважды подтвердите **Offload menu**, чтобы отключить трейнер до перезапуска GTA VCS. Отряд будет распущен. Сначала сохраните нужные настройки.

| Пункт | Как пользоваться |
| --- | --- |
| **Controls** | Menu & movement keys меняет клавиши меню, полёта, TurboKey, BrakeKey и JumpKey. Arrow keys in menu разрешает навигацию стрелками. Move up / down и Select / back показывают постоянные варианты. Выберите строку и нажмите клавишу. Delete очищает необязательную привязку, Esc отменяет. Конфликты обязательных клавиш отклоняются. |
| **Custom shortcuts** | Назначьте Refill (здоровье и броня), Fix (ремонт), ClearStars, SpawnLast (транспорт), FreeCam, GoToSlot1, StopAll (отключить модификаторы), NextPackage (шар), SaveCar (выбрать текущую машину) и PaySpray. Save settings записывает клавиши. |
| **Size & position** | Width (320-720), Rows (6-25), Font (14-26), Left и Top задают размер и положение панели. |
| **Auto-save / Save trainer settings** | Выключение автосохранения запоминается. Дальнейшие изменения действуют до выхода из игры, если не сохранить их вручную или снова не включить Auto-save. Дважды подтвердите Reset to defaults для записи исходных настроек с включённым Auto-save. Машины и точки телепорта сохраняются. |
| **Load settings incl. toggles / Reload values and keys** | Загрузите профиль целиком или только значения и клавиши с сохранением переключателей, режима камеры и станции. Disable modifiers отключает модификаторы. Подтвердите Reset to defaults для возврата к исходным настройкам. |
| **Diagnostics** | Model ID показывает имя и загрузку модели. Доступны Player handle, Car handle, Model, Weapon, Magazine size, Remote car, Mission state, Save menu, Mouse delta, Balloons и Engine tick. Save menu сообщает о недоступности, занятости, необходимости выйти из машины или готовности. |
| **About** | Версия Shad0w Menu, платформа, основа проекта и статус сигнатур. **GitHub repository** открывает страницу проекта Shad0wWorks. **GitHub release** в главном меню открывает последний релиз. |
| **Profile and logs** | В %LOCALAPPDATA%\Shad0w Menu\VCS файл settings.ini хранит параметры, teleports.txt точки, saved-locations.txt машины. Shad0w.log записывает запуск, Operations.log действия. Только диагностическая сборка добавляет WineDiagnostics.log для проверки F7, фокуса, игрока и отрисовки. Совместимость с Wine проверяется отдельно. |

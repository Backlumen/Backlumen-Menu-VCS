# Shad0w Menu 1.0.3 - GTA VCS - User guide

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

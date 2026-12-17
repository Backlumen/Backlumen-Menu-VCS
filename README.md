# Backlumen Menu for GTA VCS

Trainer for GTA VCS 20th Anniversary Edition on Windows x64, single player. The menu is in English.
Трейнер для GTA VCS 20th Anniversary Edition на Windows x64, для одиночной игры. Меню на английском.

[Download 0.1.1 / Скачать 0.1.1](https://github.com/Backlumen/Backlumen-Menu-VCS/releases/tag/v0.1.1) · [Русский](#русский)

## Fixes in 0.1.1

| Area | Change |
| --- | --- |
| Crosshair | Automatic vertical correction uses the camera FOV, aspect ratio and HUD scale. |
| Airbreak and camera | Mouse steering reads GTA VCS DirectInput movement. The cursor guard blocks game-driven cursor jumps when the game loses focus. |
| Red balloons | Teleport loads the outdoor scene, requests the model when needed and waits up to 10 seconds for the actual balloon. Balloons 53 and 54 require entering Vice Point Mall first. |
| Stability | The game uses its existing fallback for out-of-range sector indices. The trainer checks coordinates and entity handles before moving, spawning or removing entities. Recent operations are recorded in Operations.log. |

The compatibility checker and offline tests passed on the supported build. Exact bullet impacts and balloon spawning still depend on gameplay and the current save.

## Features

- Player health, armor, outfits, money and adjustable wanted level from 0 to 6.
- Vehicle, pedestrian and object spawning, despawn and saved vehicle locations.
- Bulletproof tyres, vehicle damage protection, repairs and paint.
- Weapons and ammo, with No Recoil and No Spread options. Weapon-specific spread can remain.
- Mouse-controlled Airbreak, free camera, HUD, weather, time and traffic controls.
- 105 map destinations, 99 red balloons, custom teleports and key bindings.

## Screenshots / Скриншоты

Rendered directly from the game menu's UI code offline. / Снимки интерфейса сделаны вне игры.

| Main menu / Главное меню | Movement / Движение | Teleports / Телепорты |
| --- | --- | --- |
| ![Backlumen main menu](screenshots/main.png) | ![Airbreak and mouse settings](screenshots/movement.png) | ![Teleport and red balloon menu](screenshots/teleports.png) |

## Install

1. Download the ZIP from the [official release](https://github.com/Backlumen/Backlumen-Menu-VCS/releases/tag/v0.1.1) and verify its SHA256 **before extracting it or running anything from it**. In the download folder, run this PowerShell command.

   ```powershell
   (Get-FileHash -Algorithm SHA256 -LiteralPath ".\Backlumen-Menu-GTA-VCS-0.1.1-PC-x64-EN-RU-AES.zip").Hash
   ```

   Compare all 64 characters with the SHA256 on the official release page. This helps detect a ZIP that someone replaced or tampered with, including a replacement containing malware. If the hashes differ, discard the ZIP and download it again from the official release.
2. Extract the verified ZIP with **7-Zip**, follow **INSTALL_EN.txt** and run **BacklumenCheck.exe** against **gta_vcs.exe**.
3. Copy **scripts/BacklumenVCS.asi** into the game's **scripts** folder. If you already have a working x64 ASI Loader, keep it. For a first installation, the included **Loader/dinput8.dll** goes next to **gta_vcs.exe**.

**F7** opens the menu. **F6** toggles Airbreak. Use **NumPad 8/2** to navigate, **4/6** to adjust values, **5** to select and **0** to go back.

## Русский

### Исправления в 0.1.1

- Вертикальная коррекция прицела автоматически учитывает угол обзора, пропорции экрана и масштаб интерфейса.
- Airbreak и свободная камера используют данные DirectInput. Защита курсора блокирует его перемещение игрой после потери фокуса.
- При телепорте к красному шару загружается сцена на открытом воздухе. При необходимости запрашивается модель, после чего трейнер ждёт до 10 секунд появления объекта. Для шаров 53 и 54 сначала войдите в Vice Point Mall.
- Для неверных индексов секторов используется штатная обработка выхода за границы карты. Трейнер проверяет координаты и идентификаторы объектов, а последние операции записывает в Operations.log.

Проверки совместимости и тесты вне игры пройдены. Точки попадания и появление шаров зависят от игрового режима и сохранения.

### Возможности

- Здоровье, броня, деньги, смена одежды и розыск от 0 до 6 звёзд.
- Создание и удаление машин, персонажей и объектов, сохранение местоположений машин.
- Защита шин и транспорта, ремонт и окраска.
- Оружие, боеприпасы, No Recoil и No Spread. У отдельных видов оружия часть разброса может сохраняться.
- Airbreak с управлением мышью, свободная камера, HUD, погода, время и трафик.
- 105 мест на карте, 99 красных шаров, свои точки телепорта и клавиши управления.

### Установка

1. Скачайте ZIP с [официальной страницы релиза](https://github.com/Backlumen/Backlumen-Menu-VCS/releases/tag/v0.1.1). Проверьте SHA256 **до распаковки и запуска любых файлов из архива**. В папке загрузки выполните в PowerShell следующую команду.

   ```powershell
   (Get-FileHash -Algorithm SHA256 -LiteralPath ".\Backlumen-Menu-GTA-VCS-0.1.1-PC-x64-EN-RU-AES.zip").Hash
   ```

   Сверьте все 64 символа с суммой SHA256 на официальной странице релиза. Так можно выявить подмену или изменение архива, в том числе подмену файлом с вредоносным кодом. Если суммы не совпадают, удалите ZIP и скачайте его заново с официальной страницы релиза.
2. Распакуйте проверенный ZIP через **7-Zip** и следуйте инструкции **INSTALL_RU.txt**. Перед установкой проверьте **gta_vcs.exe** с помощью **BacklumenCheck.exe**.
3. Скопируйте **scripts/BacklumenVCS.asi** в папку **scripts** игры. Если загрузчик ASI для x64 уже работает, оставьте его. При первой установке скопируйте **Loader/dinput8.dll** рядом с **gta_vcs.exe**.

**F7** открывает меню. **F6** включает Airbreak. На цифровой клавиатуре **8/2** перемещают курсор, **4/6** меняют значения, **5** подтверждает выбор, **0** возвращает назад.

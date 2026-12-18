# Backlumen Menu 0.1.4 - GTA VCS

[English](#english) | [Русский](#русский)

## English

Windows x64, single player. Open the menu with **F7**. The Wine diagnostics build adds logging for testing and does not establish Wine compatibility.

The Backlumen Menu logo and version stay in the top-left corner whenever the game window is in the foreground, including when the menu is closed.

| Area | Features |
| --- | --- |
| Navigation | **F3** finds a feature in the open menu. Select a result to jump to the control. Only the open menu reserves NumPad. |
| Player | Health, armor, money, god mode, protections, stamina and fast reload. **Player > Skins** lists 14 Vic outfits and 146 character models. Change on foot outside missions with flight off and the normal camera. Use **Restore Vic** to switch back. **Player > Visible** uses 4 to hide, 6 to show and 5 to toggle. |
| On foot | **Movement** has independent **Super Speed** and **Super Jump** switches. Set each to 50-400%. 100% is normal. Use the trainer movement keys (WASD by default) and the game's jump button. Jump force changes takeoff speed. Airbreak and vehicle hydraulics have separate settings. |
| Wanted level | Set the level from 0 to 6 stars, hold the configured maximum, clear wanted status or enable Never Wanted. |
| Weapons | 36 inventory entries, loadouts, ammo, No Reload, No Recoil and No Spread. Additional weapon-specific spread can remain. |
| Crosshair | Automatic vertical correction accounts for camera FOV, aspect ratio and HUD scale. Verify actual shot impacts in gameplay. |
| Airbreak | **F6** toggles flight on foot or in a car. Use WASD and the mouse, arrow keys for height and rotation, and the middle mouse button to level out. On foot, hold the right mouse button to aim and use the left to fire. The game controls the weapon camera while you aim or shoot. Under **Movement > Airbreak controls**, **Vertical sensitivity vs X** defaults to 100% for equal angular gain on both axes. |
| Vehicles | Repair, turbo, braking, handling, gravity and flight options. Set tyre protection, strong vehicle and damage resistance separately. Strong vehicle does not guarantee a deformation-free body. Unlock all cars acts on currently loaded vehicles. |
| Spawning | Catalogs of 109 vehicle models, 146 pedestrians and 356 objects, with search, manual ID, recent entries and despawn. The game can reject some models. Despawn checks handles and skips occupied vehicles. |
| Saved locations | 105 map destinations, 99 red balloons, custom teleports and saved vehicle positions. Balloon teleports require Airbreak. The game creates the real balloons, and balloons 53 and 54 require Vice Point Mall. |
| World and camera | Time, weather, traffic, pedestrians, FOV, free camera, radar range and HUD displays. Choose a player blip color under **Camera & HUD > HUD & radar** to keep it visible on white areas of the minimap. |
| Radio | **Radio** offers nine stations on foot using local MP3 files in the game's Audio directory. Stop on-foot radio closes playback. Entering a vehicle returns radio control to the game. Playback uses the Windows MCI audio device and requires MP3 support in the runtime. No audio files are included. |
| Wheel mode | Enable **Radio > On-foot scroll** and close the menu. **Both** changes weapon and station together. **Lock station** allows weapon changes only. **Lock weapon** allows station changes only. In **Alt + wheel**, scroll for weapons and hold Alt while scrolling for stations. Radio off sits between the first and last stations. |
| Minimap and aim | The minimap draws the player arrow after other icons. In Airbreak, a downward shot can be realigned to the camera. Check impacts in game and look for `realigned=1` in Operations.log. |
| Missions | 90 selectable script entries. Mission Loader does not set up all story conditions. Use a separate save for testing. |
| Diagnostics and settings | Configurable keys, HUD layout, saved settings, Operations.log, validated entity coordinates and a sector bounds guard. Open the release page from **Main menu > GitHub release** or the project page from **Trainer Settings > About > GitHub repository**. The diagnostic build records F7, player readiness, focus and overlay status in WineDiagnostics.log. |

## Русский

Windows x64, одиночная игра. Меню открывается клавишей **F7**. Диагностическая сборка добавляет журнал для проверки под Wine. Совместимость с Wine пока не подтверждена.

Логотип Backlumen Menu и номер версии остаются в левом верхнем углу, пока окно игры активно, даже при закрытом меню.

| Раздел | Возможности |
| --- | --- |
| Навигация | **F3** открывает поиск в меню. Выберите результат, чтобы перейти к настройке. NumPad занят трейнером только при открытом меню. |
| Игрок | Здоровье, броня, деньги, бессмертие, защита, выносливость и быстрая перезарядка. В **Player > Skins** есть 14 костюмов Вика и 146 моделей персонажей. Меняйте их пешком вне миссий с обычной камерой и без полёта. **Restore Vic** возвращает Вика. В **Player > Visible** нажмите 4, чтобы скрыть персонажа, 6, чтобы показать, или 5, чтобы переключить режим. |
| Передвижение пешком | В **Movement** доступны отдельные переключатели **Super Speed** и **Super Jump**. Диапазон от 50 до 400%, обычное значение 100%. Используйте клавиши движения трейнера (по умолчанию WASD) и штатную кнопку прыжка. Jump force меняет начальную скорость прыжка. Полёт и гидравлика машины настраиваются отдельно. |
| Розыск | Уровень от 0 до 6 звёзд, удержание выбранного максимума, сброс розыска и режим Never Wanted. |
| Оружие | 36 позиций инвентаря, наборы, боеприпасы, No Reload, No Recoil и No Spread. У отдельных видов оружия часть разброса может сохраняться. |
| Прицел | Автоматическая коррекция по вертикали учитывает угол обзора, пропорции экрана и масштаб интерфейса. Точки попадания нужно проверять в игре. |
| Airbreak | **F6** включает полёт пешком или в машине. WASD и мышь управляют полётом, стрелки меняют высоту и поворот, средняя кнопка мыши выравнивает угол. В полёте без машины удерживайте правую кнопку мыши для прицеливания и нажимайте левую для стрельбы. На это время управление камерой переходит к игре. В **Movement > Airbreak controls** параметр **Vertical sensitivity vs X** по умолчанию равен 100%, что даёт одинаковую угловую чувствительность по обеим осям. |
| Транспорт | Ремонт, турбо, торможение, управляемость, гравитация и полёт. Отдельные параметры защиты шин, прочности и устойчивости к повреждениям. Прочный кузов всё ещё может деформироваться. Unlock all cars открывает двери загруженных машин. |
| Создание объектов | Каталоги 109 моделей транспорта, 146 персонажей и 356 объектов, поиск, ввод ID, недавние позиции и удаление. Игра может отклонить некоторые модели. При удалении проверяется идентификатор, занятый транспорт пропускается. |
| Телепорты | 105 мест на карте, 99 красных шаров, свои точки и сохранённые позиции машин. Перед телепортом к шару включите Airbreak. Шары создаёт игровой скрипт. Для шаров 53 и 54 войдите в торговый центр Vice Point Mall. |
| Мир и камера | Время, погода, движение, пешеходы, угол обзора, свободная камера, радиус радара и показатели HUD. Цвет стрелки игрока меняется через **Camera & HUD > HUD & radar**, чтобы она выделялась на белых участках мини-карты. |
| Радио | **Radio** позволяет слушать девять станций пешком из локальных MP3-файлов папки Audio. Пункт Stop on-foot radio останавливает воспроизведение. После посадки радио снова управляется игрой. Для воспроизведения нужна поддержка MP3 в устройстве Windows MCI. Музыка в архив не включена. |
| Колесо мыши | Включите **Radio > On-foot scroll** и закройте меню. **Both** меняет оружие и станцию вместе. **Lock station** оставляет смену оружия, **Lock weapon** - смену станции. В режиме **Alt + wheel** колесо меняет оружие, а с Alt - станцию. Между первой и последней станциями радио выключается. |
| Мини-карта и прицел | Стрелка игрока рисуется поверх остальных значков мини-карты. В Airbreak при стрельбе вниз трейнер может выровнять направление выстрела по камере. Проверьте попадания в игре и запись `realigned=1` в Operations.log. |
| Миссии | 90 доступных скриптов. Mission Loader не выставляет все сюжетные условия. Для проверки используйте отдельное сохранение. |
| Диагностика и настройки | Назначение клавиш, настройка HUD, сохранение настроек, Operations.log, проверка координат и защита границ секторов. Страница релиза открывается через **Main menu > GitHub release**, страница проекта через **Trainer Settings > About > GitHub repository**. Диагностическая сборка записывает F7, готовность игрока, фокус окна и состояние меню в WineDiagnostics.log. |

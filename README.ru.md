**[ENG - English](https://github.com/Backlumen/Backlumen-Menu-VCS/blob/main/README.md)** | **[RU - Русский](https://github.com/Backlumen/Backlumen-Menu-VCS/blob/main/README.ru.md)**

# Backlumen Menu 1.0.0 для GTA VCS

PC x64 · 20th Anniversary Edition · Одиночная игра · [Релиз](https://github.com/Backlumen/Backlumen-Menu-VCS/releases/tag/v1.0.0) · [Все функции](FEATURES_RU.md) · [Отряд и Форт Бакстер](SQUAD_AND_FORT.md#ru)

<a id="check"></a>

## Проверьте ZIP до распаковки

Скачайте один архив со [страницы релиза](https://github.com/Backlumen/Backlumen-Menu-VCS/releases/tag/v1.0.0). Для обычной игры выберите **Windows x64**. Сборка **Wine Diagnostics** записывает в журнал нажатия клавиш управления меню и работу окна под Wine.

| Архив | SHA-256 | VirusTotal |
| --- | --- | --- |
| [Windows x64](https://github.com/Backlumen/Backlumen-Menu-VCS/releases/download/v1.0.0/Backlumen-Menu-GTA-VCS-1.0.0-PC-x64-EN-RU.zip) | `f668c6ebbd97732af5e67e3cf523b16515ea175a4462f2f3f8ac65d7a54d1ae3` | [Отчёт](https://www.virustotal.com/gui/file/f668c6ebbd97732af5e67e3cf523b16515ea175a4462f2f3f8ac65d7a54d1ae3) |
| [Wine Diagnostics](https://github.com/Backlumen/Backlumen-Menu-VCS/releases/download/v1.0.0/Backlumen-Menu-GTA-VCS-1.0.0-PC-x64-EN-RU-Wine-Diagnostics.zip) | `de615e92565adb7174859e9fc7484e29f1661a337b28e4c56e4ae7a0adca6910` | [Отчёт](https://www.virustotal.com/gui/file/de615e92565adb7174859e9fc7484e29f1661a337b28e4c56e4ae7a0adca6910) |

> **VirusTotal на момент публикации** - ZIP для Windows 0/64, ZIP для Wine 0/65. Microsoft пометил оба плагина как `Trojan:Win32/Wacatac.B!ml`. CrowdStrike Falcon пометил оба плагина и утилиту проверки как `Win/malicious_confidence_60% (D)`. **Автор проекта считает эти срабатывания ложными (false positive).** Подтверждения от производителей антивирусов пока нет. В проверенном отчёте загрузчика срабатываний не было. Оставьте антивирус включённым. Если он блокирует файл, остановите установку.
>
> [Windows ASI 2/60](https://www.virustotal.com/gui/file/3f9add6b2cb214258d3e45cc58d89535b51775a093ccc57cd0495202f1524ba9) · [Wine ASI 2/69](https://www.virustotal.com/gui/file/23cbac9dc2ea182439b55883ae3c5fef99bfe4fd9df8b60c5e0b81713d156e8c) · [BacklumenCheck.exe 1/69](https://www.virustotal.com/gui/file/5a0eab723fd5bfef3e68af20c7b010e8d5e967473b6b953913e6aedf153ee749) · [dinput8.dll](https://www.virustotal.com/gui/file/f85af01776718fada6c3fb555b47d85239c3e81e0221f4af479983e5afa85776)

Откройте PowerShell в папке загрузок. Сравните все 64 символа полученной суммы со строкой своего архива в таблице. **Если суммы отличаются, остановите установку и скачайте файл заново.**

```powershell
Get-FileHash -Algorithm SHA256 -Path ".\Backlumen-Menu-GTA-VCS-1.0.0-PC-x64-EN-RU*.zip"
```

В Linux выполните `sha256sum Backlumen-Menu-GTA-VCS-1.0.0-*.zip`. В [SHA256SUMS.txt](https://github.com/Backlumen/Backlumen-Menu-VCS/releases/download/v1.0.0/SHA256SUMS.txt) указаны суммы архивов. Список внутри ZIP относится к распакованным файлам. Отчёты VirusTotal относятся к архивам. Отдельные файлы могут требовать дополнительной проверки.

![Три шкалы отряда, маршрут GPS и пассажиры, стреляющие из окон патрульной машины](screenshots/game/squad-drive-by.png)

## Первый патруль

Выйдите из машины вне миссии и откройте **F7 > Miscellaneous > Recruitment & squad**. Включите **Early recruitment**, чтобы набирать людей до сюжетной разблокировки, или **Any faction**, чтобы принимать полицейских, военных и членов других банд. Закройте меню, подойдите к персонажу на расстояние до 12 м, прицельтесь и нажмите **ПКМ + Caps Lock**. Появится подтверждение. Три шкалы над радаром показывают здоровье и броню бойцов.

| Действие | Как пользоваться |
| --- | --- |
| Отдать приказ | Удерживая **ПКМ**, наведите прицел на человека или машину и нажмите **Alt**. Бойцы также защищают отряд. Перед миссиями со слежкой за красной целью распустите отряд. |
| Передать копию оружия | Оба персонажа должны быть пешком. Прицельтесь в бойца с расстояния до 12 м и нажмите **Shift + G**. В машине бойцы сохраняют свой пистолет-пулемёт. Если его нет, по умолчанию получают Scorpion. |
| Настроить огонь из машины | Темп и точность регулируются отдельно. В новом профиле они равны **30%** и **50%**. Через четыре секунды без цели пассажиры возвращаются в салон и ждут следующей цели. |
| Управлять отрядом | Пригласите Лэнса, отключите его реплики, вылечите всех раненых за $2 000 или соберите выживших после гибели или ареста Вика. |

## Разделы меню

| Раздел | Возможности |
| --- | --- |
| [Player](FEATURES_RU.md#ru-3) и [Movement](FEATURES_RU.md#ru-4) | Меняйте одежду и модель героя, здоровье, броню, предел розыска, скорость и высоту прыжка. Летайте в режиме Airbreak. |
| [Weapons](FEATURES_RU.md#ru-5) | Выбирайте оружие и наборы, назначайте клавиши, регулируйте разброс и отдачу, создавайте набор мин. Для прицеливания с миной удерживайте ПКМ. |
| [Vehicles](FEATURES_RU.md#ru-6) и [Spawn & manage](FEATURES_RU.md#ru-7) | Используйте Pay 'n' Spray, защищайте кузов и шины, создавайте транспорт, персонажей и объекты. **Shift + L** запирает или отпирает выбранную машину. |
| [Teleports](FEATURES_RU.md#ru-8) и [World](FEATURES_RU.md#ru-9) | Посетите 105 мест и 99 красных шаров, сохраняйте точки, меняйте время и погоду, возвращайте предметы на карту и управляйте прожектором полицейского вертолёта. |
| [Camera & HUD](FEATURES_RU.md#ru-10) и [Radio](FEATURES_RU.md#ru-11) | Выберите обычный радар или Rect Classic, настройте угол обзора и стрелку игрока. Пешком переключайте станции через **Alt + колесо мыши**. GPS использует цвет цели миссии. Розовая метка исчезает в радиусе 12 м. |
| [Miscellaneous](FEATURES_RU.md#ru-12) и [Trainer Settings](FEATURES_RU.md#ru-13) | Настройте доступ к воротам и казарме Форта Бакстер, наденьте форму Army Fatigues, управляйте отрядом, меняйте клавиши и сохраняйте настройки. |

**[Исправления игры](FEATURES_RU.md#ru-1)** затрагивают зависимость шкалы Фила от частоты кадров в Kill Phil, прицел, чувствительность мыши по вертикали, Alt + Tab, реплики Вика, установку мин, зависшие огни транспорта и полицейские вертолёты после гибели пилота. Шкала Фила продолжает убывать.

## Установка и обновление

1. Закройте игру, сделайте копию сохранений и распакуйте проверенный ZIP в отдельную папку. Перетащите `gta_vcs.exe` на `BacklumenCheck.exe`. Продолжайте только после сообщения **Signatures matched**.
2. Скопируйте `scripts/BacklumenVCS.asi` в папку `scripts` игры. При обновлении сохраните копию старого ASI за пределами игры и замените только плагин. Оставьте загрузчик и настройки.
3. При первой установке без загрузчика поместите `Loader/dinput8.dll` рядом с `gta_vcs.exe`. Не перезаписывайте существующую DLL. Устанавливайте только одну сборку. См. [инструкцию для Wine](WINE_DIAGNOSTICS.md).
4. Загрузите сохранение. Когда сможете двигаться, нажмите **F7**. **F3** открывает поиск в меню. **F6** переключает Airbreak. Управление полётом через **WASD + мышь**.

| Действие | NumPad | Другие клавиши |
| --- | --- | --- |
| Вверх / вниз | 8 / 2 | PgUp / PgDn |
| Изменить значение | 4 / 6 | Стрелки при включённой настройке |
| Выбрать / назад | 5 / 0 | Enter / Backspace |

<a id="game"></a>

## Снимки из игры и меню

Кадры из игры сняты в тестовой версии 1.0.0. Нажмите на снимок, чтобы открыть его в полном размере. Меню показано в версии релиза.

| Отряд и здоровье бойцов | Vigilante на VCPD Cheetah |
| --- | --- |
| [![Отряд и здоровье бойцов](screenshots/game/squad-on-foot.png)](screenshots/game/squad-on-foot.png) | [![Vigilante на VCPD Cheetah](screenshots/game/vcpd-cheetah.jpg)](screenshots/game/vcpd-cheetah.jpg) |

<details>
<summary>Ещё 10 снимков из игры</summary>

| Стрельба по мотоциклам | Погоня под дождём |
| --- | --- |
| [![Стрельба по мотоциклам](screenshots/game/vigilante.png)](screenshots/game/vigilante.png) | [![Погоня под дождём](screenshots/game/vigilante-rain.png)](screenshots/game/vigilante-rain.png) |

| Золотой полицейский Maverick | Форт Бакстер |
| --- | --- |
| [![Золотой полицейский Maverick](screenshots/game/maverick.png)](screenshots/game/maverick.png) | [![Форт Бакстер](screenshots/game/fort-baxter.png)](screenshots/game/fort-baxter.png) |

| Подбор мин | Прицел при установке мины |
| --- | --- |
| [![Подбор мин](screenshots/game/mine-pickup.png)](screenshots/game/mine-pickup.png) | [![Прицел при установке мины](screenshots/game/mine-aim.png)](screenshots/game/mine-aim.png) |

| Маршрут к своей метке | Airbreak над портом |
| --- | --- |
| [![Маршрут к своей метке](screenshots/game/gps.png)](screenshots/game/gps.png) | [![Airbreak над портом](screenshots/game/flight.png)](screenshots/game/flight.png) |

| Красная метка цели | Прицеливание вниз |
| --- | --- |
| [![Красная метка цели](screenshots/game/mission.png)](screenshots/game/mission.png) | [![Прицеливание вниз](screenshots/game/aim.png)](screenshots/game/aim.png) |

</details>

<a id="gallery"></a>

<details>
<summary>Меню 1.0.0 в автономном режиме</summary>

| Main menu | Recruitment & squad |
| --- | --- |
| [![Main menu](screenshots/main.png)](screenshots/main.png) | [![Recruitment & squad](screenshots/squad.png)](screenshots/squad.png) |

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

[Камера и HUD](screenshots/display.png) · [Kill Phil](screenshots/game/kill-phil.png)

</details>

## Решение проблем

Если F7 ничего не делает, переключите GTA VCS в **оконный режим**, загрузите сохранение, активируйте окно игры и нажмите F7, когда сможете управлять персонажем. Если меню открывается, но клавиши навигации не работают, проверьте **Num Lock**.

Откройте свежие записи запуска в `%LOCALAPPDATA%\Backlumen Menu\VCS\Backlumen.log`. В Wine ищите журнал **в том же префиксе, в котором запускается игра**, по пути `drive_c/users/<user>/AppData/Local/Backlumen Menu/VCS/`.

| Что вы видите | Что проверить |
| --- | --- |
| В Backlumen.log нет свежих записей, а в журнале Wine нет ASI | Проверьте, что прилагаемый x64-файл `dinput8.dll` находится рядом с `gta_vcs.exe`, а `BacklumenVCS.asi` лежит в папке `scripts` игры. Если загрузчик ASI уже установлен, проверьте его настройки перед добавлением второго загрузчика. |
| `Rejected` или `Script tick installation failed` | Запустите `BacklumenCheck.exe` для того же `gta_vcs.exe`, который вы используете для запуска игры. В сообщении об ошибке приведите точную строку из журнала. |
| `Ready. Waiting for player.`, но F7 ничего не показывает | Плагин запустился. Повторите проверку в активном окне игры в оконном режиме. Если под Wine меню по-прежнему не видно, укажите версию Wine или Proton, тип сеанса (X11 или Wayland) и режим окна. |
| Красный шар не появился после телепорта | Включите Airbreak и оставайтесь рядом с точкой, пока трейнер ждёт появления шара. Проверьте сообщение на экране. Для шаров 53 и 54 сначала войдите в Vice Point Mall. |

### CachyOS и Wine

Совместимость с Wine пока не подтверждена. Переопределение DLL может помочь загрузить ASI, но отдельное окно меню всё равно может не отобразиться. Если вы запускаете игру через Bottles, Lutris или Steam, добавьте `WINEDEBUG=+loaddll` в настройки запуска на одну проверку. Сохраните тот же префикс и версию Wine или Proton. При прямом запуске через Wine выполните следующие команды в папке с `gta_vcs.exe`, используя обычный префикс игры.

```bash
WINEDLLOVERRIDES='dinput8=n,b' WINEDEBUG=+loaddll \
  wine ./gta_vcs.exe > backlumen-wine.log 2>&1
grep -Ei 'dinput8|BacklumenVCS\.asi' backlumen-wine.log
```

`dinput8=n,b` задаёт приоритет прилагаемой DLL. Если в лаунчере уже настроены другие переопределения DLL, сохраните их. См. [руководство Wine](https://man.archlinux.org/man/wine.1.en).

### Как сообщить об ошибке

[Создайте задачу на GitHub](https://github.com/Backlumen/Backlumen-Menu-VCS/issues/new). Укажите версию релиза, лаунчер, версию Wine или Proton, если используете их, и шаги для воспроизведения. Приложите последние 15 строк Backlumen.log и строки журнала Wine с `dinput8` или `BacklumenVCS.asi`. Если игра упала после команды трейнера, приложите последние связанные строки из `Operations.log` в той же папке. Перед отправкой удалите из журналов личные пути или имена пользователей.

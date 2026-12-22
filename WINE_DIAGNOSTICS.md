# Wine diagnostics for Shad0w Menu 1.0.3

[Shad0wWorks - 1.0.3](https://github.com/Shad0wWorks/Shad0w-Menu-VCS/releases/tag/v1.0.3)

## English

GTA VCS x64 - Wine Diagnostics. For a first installation, follow INSTALL_EN.txt.
Leave your current dinput8.dll, prefix and launch options unchanged. This build uses
per-pixel transparency and associates the panel with the game window under Wine.
Compatibility with Wine staging 11.2 on Wayland still needs confirmation.

Run `sha256sum Shad0w-Menu-GTA-VCS-1.0.3-PC-x64-EN-RU-Wine-Diagnostics.zip` and compare
the entire value with the SHA256 provided separately for this ZIP. Stop if it differs.
After extraction you can run `sha256sum -c SHA256SUMS.txt` from the extracted directory.

1. Close GTA VCS. Verify the SHA256 of this diagnostic ZIP against the value supplied with it.
2. Move the previous trainer ASI outside the game folder even if its filename differs. Install scripts/Shad0wVCS.asi from this ZIP. Keep your existing ASI loader if it already loads the trainer.
3. Launch with the same Wine prefix and runner, switch to windowed mode, load a save and tap F7 after gaining control of the character.
4. Wait five seconds. Check for the logo at the top left and the menu. Take a screenshot, then tap F7 again.
5. Optional Airbreak test - press F6, aim an M16 down at the street from Z around 103 and fire. The trainer extends downward shots up to 300 units and realigns steep shots if the direction diverges by more than 3 degrees. Press F6 again after descending.
6. Send a screenshot and the latest session from WineDiagnostics.log and Shad0w.log. Include Operations.log if you tried Airbreak. The usual folder inside your Wine prefix is `drive_c/users/<user>/AppData/Local/Shad0w Menu/VCS/`. To roll back, close the game and restore your original ASI.

How to read WineDiagnostics.log

| Entry | Meaning |
| --- | --- |
| diagnostics started wine=1 | The ASI started and detected Wine. |
| raw F7 down | The overlay thread observed the key even if the script tick did not handle it. |
| first script tick | The frame callback ran. |
| frame focus=... actorReady=... f7Edge=... | The input gate and loaded-player state at the time of the key press. |
| menu toggled / frame published menuRows=... | The menu state changed and a frame with menu rows was sent to the overlay. |
| overlay source ... | Shows whether the overlay got menu rows, HUD content or just the logo and version. If you see the logo only after pressing F7, send the log and mention that the logo was visible. |
| overlay ... | Shows why the frame was hidden or whether GDI creation, UpdateLayeredWindow or SetWindowPos failed or accepted the frame. A successful API result still needs visual confirmation. |
| panel mode=alpha | Wine accepted the per-pixel layer. The same line shows loaded driver modules, visibility, owner, stacking and window coordinates as reported by Wine. |
| panel mode=key | The original color key path was used. |
| air shot ... | Operations.log samples the angle to the camera in degrees, original and final range, and collision result. |

The trace records F7 and whether the configured menu shortcut fired, focus state and rendering results. It does not record typed input or send logs anywhere. The diagnostic build and the on-foot radio still need testing on CachyOS. Native uses the game stream. File plays local station MP3s through Windows MCI.

## Русский

GTA VCS x64 - Wine Diagnostics. При первой установке следуйте инструкции INSTALL_RU.txt.
В этой сборке окно меню привязано к окну игры и использует попиксельную прозрачность.
Работу в Wine staging 11.2 под Wayland ещё нужно проверить.

1. Выполните `sha256sum Shad0w-Menu-GTA-VCS-1.0.3-PC-x64-EN-RU-Wine-Diagnostics.zip` и сравните всю сумму с полученной отдельно для этого архива. При несовпадении не устанавливайте архив.
2. Закройте игру. Сохраните старый ASI вне папки игры. Замените только `scripts/Shad0wVCS.asi`. Оставьте прежние dinput8.dll, префикс Wine и параметры запуска.
3. Запустите игру в окне, загрузите сохранение и нажмите F7. Через пять секунд проверьте логотип слева вверху и меню. Сделайте скриншот и снова нажмите F7.
4. По желанию проверьте Airbreak. Нажмите F6, поднимитесь до Z около 103 и выстрелите из M16 вниз по улице. Дальность при стрельбе вниз увеличена максимум до 300 единиц. Спуститесь и нажмите F6 ещё раз.
5. Пришлите скриншот и последние записи из WineDiagnostics.log и Shad0w.log. Если проверяли стрельбу, приложите Operations.log. Папка в префиксе Wine обычно находится по пути `drive_c/users/<user>/AppData/Local/Shad0w Menu/VCS/`. Для отката закройте игру и верните прежний ASI.

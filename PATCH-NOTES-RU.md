# Экспериментальный TrueKeys 0.6.3: камера PengVIn 0.3.3 (#300)

Это не официальный релиз FiveNine. Изменения локальны, исходный PengVIn не заменяется.

Основа: [TrueKeys v0.6.3](https://github.com/FiveNine/truekeys/releases/tag/v0.6.3). Известный дефект: [#300](https://github.com/FiveNine/truekeys/issues/300). Формат переходника камеры сверялся с PengVIn 0.3.3, commit `868b0c824a88fde6517187d9b02a0397a2e3ffbc`, `crates/rico/src/turn.rs::install`.

## Что сделано

На поддерживаемом Linux-хосте TrueKeys проверяет точную структуру переходника камеры PengVIn, его изначальный адрес назначения и исполняемую область. Если распознаёт ожидаемый переходник, дополнительно сохраняет его и встраивает обработку TrueKeys после него. Это позволяет использовать `camera = native` вместо автоматического `direct` с сохранением уже установленной логики PengVIn. Незнакомые переходники не заменяются. Обычный путь Windows не меняется. Графика, драйверы и FG (Frame Generation) не меняются.

Это не буквально передача сырого ввода мыши PengVIn: ввод по-прежнему принимает TrueKeys, а дельты добавляются в штатном обновлении камеры через существующий переходник PengVIn. Цель — непрерывное двумерное движение без использования `direct`.

## Установка и обратный переход

1. Закрыть игру. Скопировать свой `truekeys.ini` в безопасную папку на случай отката.
2. Запустить экспериментальный Linux-установщик (обычный интерфейс TrueKeys): `chmod +x truekeys-pengvin-camera-0.6.3 && ./truekeys-pengvin-camera-0.6.3`.
3. В Install выбрать существующую папку игры, оставить галочку I use PengVIn, нажать Update (или Reinstall). Сохраняются пользовательские бинды; оригинальные DLL хранятся так же, как в официальном TrueKeys.
4. В `truekeys.ini` в разделе `[mouse]` поставить `camera = native`, `sensitivity = 1.0` или своё значение, в `[options]` поставить `log = on`. В `~/.config/PengVIn/config.toml` под `[input]` должны быть `keyboard_mouse = false`, `keyboard_to_title = true`, `mouse_capture = true`. Не включать встроенные бинды PengVIn одновременно.
5. Запустить игру как раньше. Для проверки лучше первый раз без других модов PengVIn; режим Frame Generation оставить таким, каким он был. Быстро повернуть камеру по диагонали, протестировать бездействие, меню и ходьбу.
6. В свежем `truekeys-run*.log` при успешном распознавании должна появиться строка `MOUSE PengVIn 0.3.3 aggregator chained (experimental Issue #300 compatibility patch)` и при движении `MOUSE 1s (native)`. Если вместо этого лог сообщает `falls back to direct`, версия/сборка хоста отличается или переходник не удалось распознать. Это не гарантирует отсутствие визуальных артефактов: реальный тест нужен на ПК.

При сбоях закрыть игру и запустить [официальный TrueKeys 0.6.3](https://github.com/FiveNine/truekeys/releases/tag/v0.6.3), Update/Reinstall с PengVIn. При необходимости вернуть сохранённый truekeys.ini. Не удалять оригинальные DLL вручную.

## Проверки

Компиляция обоих runtime DLL (`pengvin` и `standin`), 264 теста исходников (207 controls + 12 host + 45 runtime). Два новых теста проверяют формат переходника и чтение относительных вызовов. Проверить игру и графический рендер без локального запущенного PengVIn невозможно; это экспериментальный патч, не подтверждённый игровой фикс.

## Сборка исходников

Rust 1.98.1 и цель `x86_64-pc-windows-msvc`, Pillow для скрипта ресурсов, зависимости как в upstream README.

```
cargo build --locked --release -p truekeys-runtime --features standin --target-dir target/standin
cargo build --locked --release -p truekeys-runtime --features pengvin --target-dir target/pengvin
python3 tools/build_icon_library.py
cd installer
cargo build --locked --release --target x86_64-unknown-linux-gnu
```

GPL v3, лицензия и источники включены. Никакие файлы игры в комплект не входят.

# GTA VI — Universal Radio

![Platform](https://img.shields.io/badge/Platform-Windows-blue)
![Language](https://img.shields.io/badge/Language-Rust-orange)
![Version](https://img.shields.io/badge/Version-1.0.2-blue)
![License](https://img.shields.io/badge/License-Other-lightgrey)
![Spotify](https://img.shields.io/badge/Spotify-Not%20Required-brightgreen)

**Listen to your own music through GTA VI's in-game radio from virtually any audio source.**

Universal Radio is a modified version of [GTA VI Spotify Radio](https://github.com/c4k3ss/GTA-VI-Spotify-Radio) that introduces virtual audio cable support and removes the mandatory Spotify playback dependency.

Unlike simply playing music in the background, this modification routes your audio through the game's radio system, preserving in-game audio effects and spatial sound.

No Spotify installation, API keys or additional music service authentication within the mod are required.

---

## Contents

- [Features](#features)
- [Supported Audio Sources](#supported-audio-sources)
- [How It Works](#how-it-works)
- [Requirements](#requirements)
- [Download](#download)
- [Installation](#installation)
- [Configuration](#configuration)
- [Known Limitations](#known-limitations)
- [Troubleshooting](#troubleshooting)
- [Русская версия](#русская-версия)
- [Credits / Благодарности](#credits--благодарности)
- [License](#license)
- [Philosophy / О проекте](#philosophy--о-проекте)
- [Disclaimer](#disclaimer)

---

## Features

- Custom music through the in-game radio station.
- Universal audio capture using VB-CABLE.
- No mandatory Spotify dependency.
- Support for browsers and desktop music players.
- Support for local music files.
- In-game spatial audio and vehicle acoustics.
- Natural audio attenuation when leaving a vehicle.
- Configurable playback volume.
- Original radio stations remain functional.
- 48 kHz stereo floating-point audio capture.

## Supported Audio Sources

| Application | Support |
|---|---|
| SoundCloud | Tested |
| YouTube | Via virtual audio cable |
| YouTube Music | Via virtual audio cable |
| Yandex Music | Via virtual audio cable |
| VK Music | Via virtual audio cable |
| Spotify | Via virtual audio cable |
| Apple Music | Via virtual audio cable |
| AIMP | Via virtual audio cable |
| VLC | Via virtual audio cable |
| foobar2000 | Via virtual audio cable |
| Internet Radio | Via virtual audio cable |
| Local MP3, FLAC and WAV files | Via compatible player |

Any application capable of routing its audio output to a virtual audio device should work.

Only SoundCloud has been individually tested so far.

## How It Works

```text
Music Player / Browser
          ↓
      CABLE Input
          ↓
    VB-Audio Virtual Cable
          ↓
      CABLE Output
          ↓
     Universal Radio
          ↓
     GTA VI Radio System
          ↓
   Headphones / Speakers
```

## Requirements

- Compatible GTA VI game build.
- Windows.
- Compatible VODKA mod loader.
- VB-Audio Virtual Cable.

## Download

Download the latest version from the [Releases](https://github.com/complimente/gta6-universalradio-vcable/releases/latest) page.

Download VB-CABLE from the official website:

https://vb-audio.com/Cable/

## Installation

1. Download the latest release.
2. Install a compatible VODKA mod loader.
3. Remove the original Spotify Radio mod if previously installed.
4. Extract `vi_radio.asi` and `vi_radio.toml` into `vodka/mods/`.
5. Install VB-Audio Virtual Cable.
6. Restart your computer.
7. Open your preferred music application.
8. Set its audio output device to `CABLE Input (VB-Audio Virtual Cable)`.
9. Start playing music.
10. Launch the game.
11. Enter a vehicle and select the Spotify radio station.

The original Spotify station name and icon are currently preserved.

## Configuration

Edit `vi_radio.toml` using any text editor.

```toml
capture_device = "CABLE Output"

auto_update = "off"

volume_db = 3

pause_on_start = false
continuous_playback = false

normalize_local_files = false
album_art = false
controller_skip = false

world_radios = false
```

`auto_update = "off"` is strongly recommended (and enforced by the VB-CABLE build of `vi_radio.asi`) so the upstream GTA VI Spotify Radio updater never replaces this mod with an official release that lacks VB-CABLE support.

### Volume Settings

| Value | Description |
|---|---|
| -6 | Reduced volume |
| 0 | Default volume |
| 3 | Slightly louder |
| 6 | Increased volume |
| 8 | High volume |
| 10 | Maximum gain |

Recommended values: `3` to `6`.

Restart the game after changing the configuration.

## Known Limitations

- Track metadata is not available in virtual cable mode.
- Album artwork is not available in virtual cable mode.
- Music playback is controlled through the external application.
- Controller track switching is not supported in cable mode.
- Compatibility depends on the game build.
- Intended for single-player use.

## Troubleshooting

### No audio

Make sure your music application is using:

`CABLE Input (VB-Audio Virtual Cable)`

And the configuration contains:

```toml
capture_device = "CABLE Output"
auto_update = "off"
```

Check `vi_radio.log` in `vodka/mods/`. If you see `beat: Spotify is not running; waiting` and `spotify=not running` with no `cable:` lines (even though the Windows volume meter moves when music is playing), an official upstream version of GTA VI Spotify Radio overwrote `vi_radio.asi`. Replace `vi_radio.asi` with the VB-CABLE build from this repository, set `auto_update = "off"` in `vi_radio.toml`, and remove `vi_radio_update.txt` (and `vi_radio.asi.old` / `vi_radio.asi.new` if present).

### Double audio

Disable "Listen to this device" in the recording device properties of CABLE Output.

### Audio distortion

Decrease the `volume_db` value.

### No music outside the game

This is expected when audio is routed through the virtual cable.

Change your music application's output device back to your headphones or speakers to restore normal playback.

---

## Русская версия 🇷🇺

### GTA VI — Своя музыка на радио из любого приложения

Модификация позволяет слушать собственную музыку через внутриигровую радиостанцию GTA VI практически из любого приложения или браузера.

В отличие от оригинальной модификации GTA VI Spotify Radio, данная версия не требует установленного и запущенного Spotify.

Для передачи звука используется виртуальный аудиокабель VB-CABLE.

Музыка воспроизводится непосредственно через игровой аудиомикшер, благодаря чему сохраняются эффекты автомобильной акустики, пространственное звучание и естественное приглушение музыки при выходе из автомобиля.

### Возможности

- Воспроизведение собственной музыки через игровое радио.
- Поддержка браузеров и музыкальных проигрывателей.
- Отсутствие обязательной привязки к Spotify.
- Поддержка локальных музыкальных файлов.
- Сохранение игровых звуковых эффектов.
- Регулировка громкости через конфигурационный файл.
- Сохранение стандартных радиостанций.
- Отсутствие необходимости вводить логины, пароли и API-ключи в модификацию.

### Установка

1. Скачайте последнюю версию модификации в разделе [Releases](https://github.com/complimente/gta6-universalradio-vcable/releases/latest).
2. Установите совместимый загрузчик модов VODKA.
3. Удалите оригинальную версию Spotify Radio, если она установлена.
4. Поместите `vi_radio.asi` и `vi_radio.toml` в папку `vodka/mods/`.
5. Скачайте и установите [VB-CABLE](https://vb-audio.com/Cable/).
6. Перезагрузите компьютер.
7. Запустите музыкальное приложение или браузер.
8. Выберите устройство вывода `CABLE Input (VB-Audio Virtual Cable)`.
9. Включите музыку.
10. Запустите игру.
11. Сядьте в автомобиль и выберите радиостанцию Spotify.

### Настройка через Windows

Если музыкальное приложение не поддерживает самостоятельный выбор устройства вывода:

1. Запустите воспроизведение музыки.
2. Откройте параметры Windows.
3. Перейдите в Система → Звук → Микшер громкости.
4. Найдите нужное приложение.
5. Выберите устройство вывода CABLE Input.
6. При необходимости перезапустите приложение.

**Важно:** не устанавливайте CABLE Input устройством вывода по умолчанию для всей системы.

Устройство вывода игры должно оставаться вашими наушниками или колонками.

### Настройка громкости

Откройте файл `vi_radio.toml`.

```toml
volume_db = 3
```

Рекомендуемое значение — от 3 до 6.

Максимальное значение — 10.

Если появляются искажения звука, уменьшите значение громкости.

### Частые вопросы

#### Почему внезапно пропал звук в игре, хотя ползунок громкости в Windows двигается?

Проверьте файл `vi_radio.log` в папке `vodka/mods/`. Если в свежих сессиях нет строк `cable:`, но есть `beat: Spotify is not running; waiting` и `spotify=not running`, значит встроенный автоапдейтер перезаписал `vi_radio.asi` официальной версией `0.3.4` от `c4k3ss/GTA-VI-Spotify-Radio` (без поддержки VB-CABLE). Музыка при этом продолжает идти в `CABLE Input`, поэтому индикатор громкости в Windows двигается, но игре нечего захватывать с `CABLE Output`.

Чтобы исправить:
1. Замените `vi_radio.asi` в `vodka/mods/` на файл из этого репозитория (в нём автообновление отключено).
2. Добавьте в `vi_radio.toml` строку `auto_update = "off"`.
3. Удалите `vi_radio_update.txt` (а также `vi_radio.asi.old` и `vi_radio.asi.new`, если они есть).
4. Убедитесь, что музыкальное приложение по-прежнему выводит звук на `CABLE Input (VB-Audio Virtual Cable)`, а в `vi_radio.toml` задано `capture_device = "CABLE Output"`.

#### Нужно ли устанавливать Spotify?

Нет. В режиме виртуального кабеля Spotify не требуется.

#### Можно ли слушать музыку из YouTube?

Да, если направить звук браузера через виртуальный аудиокабель.

#### Можно ли слушать скачанную музыку?

Да, через любой совместимый музыкальный проигрыватель.

#### Почему радиостанция называется Spotify?

Название и иконка остались от оригинальной модификации.

#### Как переключать музыку?

Через приложение, из которого воспроизводится музыка.

#### Почему музыка слышна дважды?

Отключите функцию «Прослушивать с данного устройства» в свойствах CABLE Output.

---

## Credits / Благодарности

Based on the original GTA VI Spotify Radio project.

- Original project: [GTA VI Spotify Radio](https://github.com/c4k3ss/GTA-VI-Spotify-Radio)
- Virtual audio cable: [VB-Audio](https://vb-audio.com/Cable/)

Special thanks to the original developer for making this project possible.

## License

This project is distributed under the terms described in [LICENCE](LICENCE).

It is a modified version of GTA VI Spotify Radio. All rights to the original source code belong to their respective authors, and the original project remains subject to its original license and copyright notices.

## Philosophy / О проекте

Free access. No mandatory Telegram subscriptions.
No advertising redirects. No unnecessary registrations.

Бесплатное распространение.
Никаких обязательных подписок на Telegram-каналы,
рекламных ссылок и дополнительных регистраций.

## Disclaimer

This is an unofficial community modification and is not affiliated with
Rockstar Games, Take-Two Interactive, Spotify, SoundCloud or VB-Audio.

This project does not provide access to copyrighted music or bypass
music service subscriptions. It only routes existing audio playback.

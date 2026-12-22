# Исходники ZORYA

<p align="center"><a href="README.md">English</a> | Русский</p>

Здесь написано, где взять исходный код ZORYA и как собрать её самому. Что такое ZORYA и как поставить готовую сборку, написано на [главной странице](https://github.com/ARTEMKA-bit-blip/Zorya/blob/main/README.ru.md).

<p align="center">
  <img src="assets/screenshot-steamos.png" alt="ZORYA 2.3.3 для SteamOS" width="880">
</p>

## Где взять

Исходники лежат в каждом релизе рядом с программой:

- `ZORYA-2.3.4-source.tar.xz`: вся ZORYA, включая скрипты, которые собирают ZIP для SteamOS.
- `cordial-521f327460e8edbd49de2cb755f2b0e58eede1e3-source.tar.xz`: Cordial ровно той ревизии, из которой собрано игровое ядро, вместе с подмодулями.

Скачать можно в [Releases](https://github.com/ARTEMKA-bit-blip/Zorya/releases/latest).

## Сборка

Понадобятся git, clang, Rust 1.89+, pkgconf и пакеты для разработки Qt 6, GTK 4, libadwaita и WebKitGTK 6.0. Дальше:

```
bash setup.sh
```

Скрипт сам скачает Cordial и библиотеки Cargo. Можно и через `build-and-install.desktop`.

Полезные команды:

| Что | Команда |
|---|---|
| Проверить без установки | `bash run.sh --check` |
| Запустить из папки | `bash run.sh` |
| Запустить без стартовой анимации | `bash run.sh --no-intro` |
| Тесты | `python3 -m unittest discover -s tests` |
| Собрать ZIP для SteamOS | `python3 -I tools/steamos_kit.py <файл.zip>` |

Есть и рецепт пакета для Arch: `packaging/aur/PKGBUILD`.

## Что где лежит

- `ui/`: интерфейс на QML. Цвета и шрифты в `Theme.qml`, стартовая анимация в `StarIntro.qml`.
- `src/main.cpp`: оболочка `bin/zorya` на Qt. `run.sh` сам её пересобирает, если файл поменялся.
- `control.py`: профили, APK и запуск сеансов.
- `steamos/`: всё, чем отличается сборка для SteamOS: английский текст, геймпад, номер версии. Накладывается поверх копии файлов.
- `bin/remix-client`, `bin/remix-runtime`: игровое ядро, собранное из Cordial. Ревизия записана в `bin/upstream.sha`, хеши в `bin/runtime.json`.
- `branding/`: иконка. Исходник `zorya.svg`, генератор `mkicon.py` и PNG всех размеров.

## Игровое ядро

Ядро собирается из Cordial ревизии 521f327460e8edbd49de2cb755f2b0e58eede1e3. Свои изменения ZORYA вносит во время сборки через `tools/window_brand.py` и файлы `tools/*.rs`. `build-runtime.sh` заменяет в готовых файлах домашнюю папку на `/build`, а папку проекта на `/build/zorya`, чтобы внутрь не попадали пути с компьютера, где шла сборка.

## Версии

Версия записана в `VERSION`, история изменений в `CHANGELOG.md`. Сейчас сборок две: обычная Linux 2.3.2 на русском и SteamOS 2.3.4 на английском. Номер SteamOS-сборки задан в `steamos/adapt.py`.

## Лицензия

GPL-3.0-or-later. Если распространяешь сборку, прикладывай к ней исходники, скрипты сборки и все свои изменения, а авторство Cordial сохраняй. Тексты лицензий лежат в `LICENSE` и `third_party/`.

Спасибо [Cordial](https://github.com/luohoa97/cordial) (игровое ядро, GPL-3.0-or-later), TuxBlox (подключение к Discord, GPL-3.0-or-later) и soblox-rpc от BlankHtmlPage (название и иконка игры, MIT).

Проект не связан с Roblox Corporation и не одобрен ею.

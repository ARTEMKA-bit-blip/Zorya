<p align="center">
  <img src="assets/banner-steamos-ru.svg" alt="ZORYA для SteamOS" width="100%">
</p>

<p align="center"><a href="README.md">English</a> | Русский</p>

<p align="center"><a href="https://github.com/ARTEMKA-bit-blip/Zorya/blob/main/README.ru.md">← Обычная версия для Linux</a></p>

Версия ZORYA для Steam Deck и SteamOS 3.9. Тот же лаунчер, что и для Linux, только в отдельной сборке: в неё вложены libadwaita и WebKitGTK, которых нет в SteamOS.

> **Бета.** Проверено на копии SteamOS 3.9.8: установка, лаунчер, веб-окно. На самом Steam Deck, с игрой и в игровом режиме пока не проверено. Если попробуешь, напиши в Issues, что получилось.

<p align="center">
  <img src="assets/screenshot.png" alt="Окно ZORYA" width="880">
</p>

## Что скачать

`ZORYA-<версия>-steamos-x86_64.zip` из раздела [Releases](https://github.com/ARTEMKA-bit-blip/Zorya/releases/latest). Обычный `linux-x86_64.zip` на SteamOS не подойдёт.

APK Roblox (x86_64) в комплект не входит, его указываешь сам.

## Установка

1. Перейди в режим рабочего стола.
2. Распакуй ZIP в домашнюю папку.
3. Открой в этой папке Konsole и выполни:

```
python3 -I local_kit.py launch
```

4. В открывшемся окне нажми кнопку установки.

Пароль, `sudo` и отключение защиты системы от записи не нужны: программа лежит в домашней папке.

## Что важно знать

- Сборка рассчитана на пользователя `deck`, стандартного на Steam Deck.
- В игровом режиме игра открывается через X11, а на X11 веб-окна Roblox, включая вход в аккаунт, недоступны. В аккаунт заходи в режиме рабочего стола.
- Всё остальное (профили, мульти-запуск, режимы ресурсов, мониторинг, Discord) такое же, как в [обычной версии](https://github.com/ARTEMKA-bit-blip/Zorya/blob/main/README.ru.md).

## Лицензия

GPL-3.0-or-later. Основано на [Cordial](https://github.com/luohoa97/cordial). Вложенные библиотеки распространяются под своими лицензиями (LGPL-2.1 и другие), их тексты и ссылки на исходники лежат в сборке в папке `lib/steamos`.

Проект не связан с Roblox Corporation и Valve и не одобрен ими.

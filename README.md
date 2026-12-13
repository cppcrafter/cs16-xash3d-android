# CS 1.6 для новых Android: CS16Client + Xash3D FWGS (arm64)

Готовые APK собираются в GitHub Actions и лежат в разделе
[**Releases**](../../releases):

* `Xash3D-FWGS-0.21-arm64.apk` — движок Xash3D FWGS (ставить первым);
* `CS16Client-1.35-arm64.apk` — клиент Counter-Strike 1.6;
* `CSVR-1.0.7-arm64.apk` — VR-порт на OpenXR для Quest/Pico (не для телефона).

[![Android arm64 build](https://github.com/cppcrafter/cs16-xash3d-android/actions/workflows/build.yml/badge.svg)](https://github.com/cppcrafter/cs16-xash3d-android/actions/workflows/build.yml)

## Что это

Репозиторий-сборщик, а не форк исходников. Workflow сам клонирует апстримы
на закреплённых коммитах, применяет минимальные патчи и собирает три APK:

| Компонент | Апстрим | Коммит |
|---|---|---|
| CS16Client | [FWGS/cs16-client](https://github.com/FWGS/cs16-client) | `78601ea8` |
| Xash3D FWGS | [FWGS/xash3d-fwgs](https://github.com/FWGS/xash3d-fwgs) | `f31b8c3b` |
| CSVR (VR) | [Team-Beef-Studios/CSVR](https://github.com/Team-Beef-Studios/CSVR) | `e34cd2e9` |

Сборка идёт в параллельных джобах, поэтому не упирается в место на диске:

* **client** — JDK 21, Android SDK 36, NDK 28.2, Gradle-сборка клиента;
* **engine** — JDK 21, Android SDK 35/36, NDK 29, Waf/CMake-сборка движка
  (SDL2, hlsdk-portable, mainui, nanogl, gl4es);
* **vr** — JDK 21, Android SDK 34, NDK 27.2, сборка OpenXR-порта CSVR;
* **release** — забирает артефакты и публикует релиз.

## Патчи

* [`patches/0001-cs16-client-arm64-only.patch`](patches/0001-cs16-client-arm64-only.patch) —
  оставляет только `arm64-v8a` вместо `armeabi-v7a + arm64-v8a + x86`.
* [`patches/0001-xash3d-arm64-only.patch`](patches/0001-xash3d-arm64-only.patch) —
  то же для движка.
* [`patches/0002-xash3d-gyro-default-on.patch`](patches/0002-xash3d-gyro-default-on.patch) —
  включает гироскоп по умолчанию (`gyro_enable 1`). Апстримный движок уже
  умеет гироскоп через SDL, но по умолчанию он выключен.
* [`patches/0002-cs16-gyro-button.patch`](patches/0002-cs16-gyro-button.patch) +
  `overlay/touch/gfx/gyro.png` — кнопка-переключатель гироскопа на сенсорном
  экране CS16Client.
* [`patches/0002-mainui-show-newgame.patch`](patches/0002-mainui-show-newgame.patch) —
  показывает **New Game** (локальная игра с ботами) в меню движка. CS 1.6
  помечена в `liblist.gam` как multiplayer-only, из-за чего пункт скрывался.
* [`patches/0002-csvr-mainui-newgame.patch`](patches/0002-csvr-mainui-newgame.patch) —
  то же для меню CSVR.
* [`patches/0003-csvr-16k-gradle.patch`](patches/0003-csvr-16k-gradle.patch) и
  [`patches/0004-csvr-16k-engine.patch`](patches/0004-csvr-16k-engine.patch) —
  выравнивание нативных библиотек CSVR под 16 КБ страницы (CMake и Waf).
* [`patches/0007-vr-stereo-patch.patch`](patches/0007-vr-stereo-patch.patch) —
  включение минимального стерео-режима (`vr_stereo`, `vr_ipd`, `vr_eye_offset`).

Дополнительно workflow правит сломанный сабмодуль: апстрим Xash3D ссылается на
коммит `nanogl`, которого больше нет в репозитории `FWGS/nanogl`. Workflow
клонирует актуальный `nanogl` (`cf7ccf7`) и пинованный `gl4es` (`a025615b`),
без этого конфигурация движка падает.

Совместимость с новыми телефонами обеспечивается актуальными NDK
(16 КБ страницы памяти), `targetSdk 35/36` и сборкой под arm64. VR-сборка
использует NDK 27.2 и тоже выровнена под 16 КБ страницы.

## Гироскоп

Движок открывает системный гироскоп через SDL и умеет крутить камеру.
По умолчанию включён; на сенсорном экране есть кнопка с иконкой гироскопа,
она переключает `gyro_enable`. Настройки чувствительности и мёртвых зон есть
в меню: **Touch options → Gyroscope**.

Консольные cvar:

| Cvar | По умолчанию | Что делает |
|---|---|---|
| `gyro_enable` | `1` | вкл/выкл гироскоп |
| `gyro_yaw` | `1.0` | чувствительность поворота влево/вправо |
| `gyro_pitch` | `1.0` | чувствительность вверх/вниз |
| `gyro_roll` | `0.0` | наклон камеры (0 — выключено) |
| `gyro_yaw_deadzone` | `0.5` | мёртвая зона, град/с |
| `gyro_pitch_deadzone` | `0.5` | мёртвая зона, град/с |
| `gyro_debug` | `0` | отладочные полоски на экране |

Если гироскоп мешает — `gyro_enable 0` в консоли или кнопкой на экране.

## Стерео-режим (без CSVR)

В движке добавлен минимальный стерео-режим (фиксированное разделение
экрана на левый/правый глаз, без headtracking). Включить в консоли:

```
vr_stereo 1      # включить разделение на два голые
vr_ipd 0.06      # интерпупиллярное расстояние (по умолчанию ~63mm)
vr_eye_offset 0. # тонкая настройка смешка
```

После пересборки APK этот режим заработает. Для полного VR с
OpenXR/трекингом используйте отдельный `CSVR-1.0.7-arm64.apk`.

## Синглплеер

В главном меню появился пункт **New Game**: это локальный listen-сервер,
интернет не нужен. В APK клиента уже входят ReGameDLL и боты YaPB, поэтому
локальная игра идёт с ботами. Выбираете карту — начинаете матч.

## VR (CSVR)

`CSVR-1.0.7-arm64.apk` — это [CSVR](https://github.com/Team-Beef-Studios/CSVR),
полноценный VR-порт CS 1.6 на OpenXR: стерео-рендер, 6DoF-трекинг головы,
контроллеры, хватание оружия. Ставится на Quest 2/3/Pro и Pico; на обычном
телефоне без OpenXR-рантайма приложение не запустится — для телефона
используйте пару Xash3D FWGS + CS16Client выше. Собственные библиотеки CSVR
(движок, клиент, меню, сервер) выровнены под 16 КБ страницы; предсобранный
OpenXR loader взят из апстрима как есть.

## Установка

1. Установите `Xash3D-FWGS-0.21-arm64.apk`.
2. Установите `CS16Client-1.35-arm64.apk`.
3. Создайте папку `xash` во внутренней памяти телефона.
4. Скопируйте в неё папки `valve` и `cstrike` из лицензионной
   Counter-Strike 1.6 (Steam → `steamapps/common/Half-Life`).
5. Запустите **CS16Client**, выберите папку `xash` и разрешите доступ ко всем
   файлам (Android 11+).
6. Играйте. Для локальной игры с ботами — **New Game**.

Игровые данные в APK не входят и не могут входить: нужна своя лицензионная
копия CS 1.6.

## Подпись

Все три APK подписываются одним ключом, который хранится в секретах репозитория
(`KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`).
Если у вас уже стояли официальные CS16Client / Xash3D FWGS, перед установкой
их нужно удалить: Android не разрешает обновление приложения с другой подписью.
Папка `xash` и настройки при удалении APK не удаляются.

## Ручной запуск сборки

Actions → **Android arm64 build** → **Run workflow**. На push в `main`
обновляется релиз `continuous`; на тег `v*` создаётся отдельный релиз.

## Лицензии

Скрипты и патчи этого репозитория — MIT. CS16Client, Xash3D FWGS и CSVR
распространяются под их собственными лицензиями (GPL и др.), смотрите апстримы.
Counter-Strike 1.6 и её файлы — собственность Valve.

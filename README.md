# CS 1.6 для новых Android: CS16Client + Xash3D FWGS (arm64)

Готовые APK собираются в GitHub Actions и лежат в разделе
[**Releases**](../../releases):

* `Xash3D-FWGS-0.21-arm64.apk` — движок Xash3D FWGS (ставить первым);
* `CS16Client-1.35-arm64.apk` — клиент Counter-Strike 1.6.

[![Android arm64 build](https://github.com/cppcrafter/cs16-xash3d-android/actions/workflows/build.yml/badge.svg)](https://github.com/cppcrafter/cs16-xash3d-android/actions/workflows/build.yml)

## Что это

Репозиторий-сборщик, а не форк исходников. Workflow сам клонирует апстримы
на закреплённых коммитах, применяет минимальные патчи и собирает два APK:

| Компонент | Апстрим | Коммит |
|---|---|---|
| CS16Client | [FWGS/cs16-client](https://github.com/FWGS/cs16-client) | `78601ea8` |
| Xash3D FWGS | [FWGS/xash3d-fwgs](https://github.com/FWGS/xash3d-fwgs) | `f31b8c3b` |

Сборка идёт в двух параллельных джобах, поэтому не упирается в место на диске:

* **client** — JDK 21, Android SDK 36, NDK 28.2, Gradle-сборка клиента;
* **engine** — JDK 21, Android SDK 35/36, NDK 29, Waf/CMake-сборка движка
  (SDL2, hlsdk-portable, mainui, nanogl, gl4es);
* **release** — забирает артефакты, подписывает и публикует релиз.

## Патчи

* [`patches/0001-cs16-client-arm64-only.patch`](patches/0001-cs16-client-arm64-only.patch) —
  оставляет только `arm64-v8a` вместо `armeabi-v7a + arm64-v8a + x86`.
* [`patches/0001-xash3d-arm64-only.patch`](patches/0001-xash3d-arm64-only.patch) —
  то же для движка.

Дополнительно workflow правит сломанный сабмодуль: апстрим Xash3D ссылается на
коммит `nanogl`, которого больше нет в репозитории `FWGS/nanogl`. Workflow
клонирует актуальный `nanogl` (`cf7ccf7`) и пинованный `gl4es` (`a025615b`),
без этого конфигурация движка падает.

Других изменений в исходники не вносится. Совместимость с новыми телефонами
обеспечивается актуальными NDK (16 КБ страницы памяти), `targetSdk 35/36` и
сборкой под arm64.

## Установка

1. Установите `Xash3D-FWGS-0.21-arm64.apk`.
2. Установите `CS16Client-1.35-arm64.apk`.
3. Создайте папку `xash` во внутренней памяти телефона.
4. Скопируйте в неё папки `valve` и `cstrike` из лицензионной
   Counter-Strike 1.6 (Steam → `steamapps/common/Half-Life`).
5. Запустите **CS16Client**, выберите папку `xash` и разрешите доступ ко всем
   файлам (Android 11+).
6. Играйте.

Игровые данные в APK не входят и не могут входить: нужна своя лицензионная
копия CS 1.6.

## Подпись

Оба APK подписываются одним ключом, который хранится в секретах репозитория
(`KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`).
Если у вас уже стояли официальные CS16Client / Xash3D FWGS, перед установкой
их нужно удалить: Android не разрешает обновление приложения с другой подписью.
Папка `xash` и настройки при удалении APK не удаляются.

## Ручной запуск сборки

Actions → **Android arm64 build** → **Run workflow**. На push в `main`
обновляется релиз `continuous`; на тег `v*` создаётся отдельный релиз.

## Лицензии

Скрипты и патчи этого репозитория — MIT. CS16Client и Xash3D FWGS
распространяются под их собственными лицензиями (GPL и др.), смотрите апстримы.
Counter-Strike 1.6 и её файлы — собственность Valve.

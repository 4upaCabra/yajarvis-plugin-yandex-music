<p align="center">
  <a href="https://github.com/newfpv/yajarvis-plugin-yandex-music/releases/latest"><img src="assets/hero.png" alt="Яндекс Музыка — официальный плагин YaJarvis. Поиск треков, «Моя волна» как в приложении, «Мне нравится» и плейлисты — прямо на колонке." width="100%"></a>
</p>

<p align="center">
  <a href="#установка"><img src="assets/btn-install.png" height="44" alt="Установить из панели"></a>&nbsp;&nbsp;
  <a href="https://github.com/newfpv/yajarvis-plugin-yandex-music/releases/latest"><img src="assets/btn-release.png" height="44" alt="Последний релиз"></a>&nbsp;&nbsp;
  <a href="https://docs.neewfpv.com/yajarvis/"><img src="assets/btn-wiki.png" height="44" alt="Открыть Вики"></a>
</p>

<p align="center">
  <a href="https://github.com/newfpv/yajarvis-plugin-yandex-music/releases/latest"><img src="https://img.shields.io/github/v/release/newfpv/yajarvis-plugin-yandex-music?style=flat-square&amp;label=release&amp;color=23232e&amp;labelColor=14141b" alt="Последний релиз"></a>
  <a href="https://github.com/newfpv/yajarvis-plugin-yandex-music/actions/workflows/release.yml"><img src="https://img.shields.io/github/actions/workflow/status/newfpv/yajarvis-plugin-yandex-music/release.yml?style=flat-square&amp;label=build&amp;color=23232e&amp;labelColor=14141b" alt="Сборка"></a>
  <a href="https://github.com/newfpv/yajarvis-plugin-yandex-music/stargazers"><img src="https://img.shields.io/github/stars/newfpv/yajarvis-plugin-yandex-music?style=flat-square&amp;color=23232e&amp;labelColor=14141b" alt="Звёзды"></a>
  <img src="https://img.shields.io/badge/Lua_5.4-23232e?style=flat-square&amp;labelColor=14141b" alt="Lua">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-23232e?style=flat-square&amp;labelColor=14141b" alt="Лицензия MIT"></a>
</p>

<br>

<p align="center">
  <img src="assets/features.png" alt="Возможности плагина «Яндекс Музыка»" width="100%">
</p>

## Возможности

- Поиск и воспроизведение треков, альбомов и исполнителей.
- «Моя волна» с настройкой характера, настроения и языка.
- Весь раздел «Мне нравится» и ваши плейлисты.
- Качество high (до 320 кбит/с) или normal (192 кбит/с). Нужна подписка Яндекс Плюс.

## Установка

1. Откройте панель колонки с [YaJarvis](https://github.com/newfpv/YaJarvis) 0.10.35 или новее.
2. «Плагины» → «Каталог» → «Яндекс Музыка» → «Установить».

Колонка сама скачает архив из [последнего релиза](https://github.com/newfpv/yajarvis-plugin-yandex-music/releases/latest), сверит контрольную сумму
и будет обновлять плагин, когда выйдет новая версия.

## Настройки

| Настройка | Что делает | По умолчанию |
|---|---|---|
| **OAuth-токен Яндекс Музыки** | Вставьте OAuth-токен (y0_...) или всю ссылку после входа по https://oauth.yandex.ru/authorize?response_type=token&client_id=23cabbbdc6cd418abb4b39c32c41195d | — |
| **Качество звука** | high — до 320 кбит/с MP3, normal — 192 кбит/с. | high |
| **Моя волна: характер** | Как «Настроить волну» в приложении: default — по умолчанию, discover — незнакомое, popular — популярное, favorite — любимое (больше лайкнутых). | default |
| **Моя волна: настроение** | all — любое, active — бодрое, fun — весёлое, calm — спокойное, sad — грустное. | all |
| **Моя волна: язык** | any — любой, russian — русский, not-russian — иностранный. | any |

## Для разработчиков

```sh
luac -p main.lua                  # проверка синтаксиса (Lua 5.4)
```

Выпуск версии: поднимите `version` в `plugin.json`, поставьте тег `v<версия>` и отправьте его —
GitHub Actions соберёт архив, `SHA256SUMS` и опубликует релиз. Каталог плагинов берёт версию из
[`plugins/index.json`](https://github.com/newfpv/YaJarvis/blob/main/plugins/index.json) ядра — обновите её там же.

<p align="center"><sub>Официальный плагин <a href="https://github.com/newfpv/YaJarvis">YaJarvis</a> · MIT</sub></p>

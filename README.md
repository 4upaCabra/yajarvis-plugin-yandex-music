# Яндекс Музыка

**Официальный плагин [YaJarvis](https://github.com/newfpv/YaJarvis)** · Lua · v1.1.3

Поиск треков, «Моя волна» как в приложении, «Мне нравится» и плейлисты — прямо на колонке.

[![release](https://img.shields.io/github/v/release/newfpv/yajarvis-plugin-yandex-music?color=23232e&labelColor=14141b&style=flat-square)](https://github.com/newfpv/yajarvis-plugin-yandex-music/releases/latest)
[![build](https://img.shields.io/github/actions/workflow/status/newfpv/yajarvis-plugin-yandex-music/release.yml?label=build&color=23232e&labelColor=14141b&style=flat-square)](https://github.com/newfpv/yajarvis-plugin-yandex-music/actions)
[![license](https://img.shields.io/badge/license-MIT-23232e?color=23232e&labelColor=14141b&style=flat-square)](LICENSE)

## Что умеет

- Поиск и воспроизведение треков, альбомов и исполнителей.
- «Моя волна» с настройкой характера, настроения и языка.
- Весь раздел «Мне нравится» и ваши плейлисты.
- В очереди видно до 50 следующих треков. «Моя волна» пополняет список во время воспроизведения.
- Меняйте порядок треков за ручку слева. Кнопка повтора переключает повтор списка, повтор трека и обычное воспроизведение.
- Качество high (до 320 кбит/с) или normal (192 кбит/с). Нужна подписка Яндекс Плюс.

## Примеры

| Скажите | Что будет |
|---|---|
| «Включи мою волну» | Играет «Моя волна» |
| «Включи Кино — Группа крови» | Нашёл и включил |
| «Включи мне нравится» | Весь раздел по очереди |

## Установка

1. Откройте панель колонки с YaJarvis 0.10.35 или новее.
2. **Плагины → Каталог → Яндекс Музыка → Установить.**

Колонка скачает архив из [последнего релиза](https://github.com/newfpv/yajarvis-plugin-yandex-music/releases/latest), сверит `SHA256SUMS` и дальше будет обновлять плагин сама.

## Настройки

| Настройка | Что делает | По умолчанию |
|---|---|---|
| OAuth-токен Яндекс Музыки | Вставьте OAuth-токен (y0_...) или всю ссылку после входа по https://oauth.yandex.ru/authorize?response_type=token&client_id=23cabbbdc6cd418abb4b39c32c41195d | — |
| Качество звука | high — до 320 кбит/с MP3, normal — 192 кбит/с. | high |
| Моя волна: характер | Как «Настроить волну» в приложении: default — по умолчанию, discover — незнакомое, popular — популярное, favorite — любимое (больше лайкнутых). | default |
| Моя волна: настроение | all — любое, active — бодрое, fun — весёлое, calm — спокойное, sad — грустное. | all |
| Моя волна: язык | any — любой, russian — русский, not-russian — иностранный. | any |

## Доступ

- Права: `network` — доступ в интернет, `storage` — своё хранилище, `timers` — таймеры, `commands` — быстрые фразы без ИИ.
- Сеть только к: `api.music.yandex.net`, `*.yandex.net`, `*.yandex.ru`.

## Как устроен

```
plugin.json      манифест: id, версия, права, настройки
main.lua         код плагина (Lua 5.4)
.github/         сборка и релиз по тегу
```

## Разработка

```sh
luac -p main.lua   # проверить синтаксис (Lua 5.4)
```

**Выпуск версии.** Поднимите `version` в `plugin.json` и отправьте тег:

```sh
git tag v1.2.3 && git push origin v1.2.3
```

GitHub Actions соберёт архив и `SHA256SUMS` и опубликует релиз. Версию в каталоге обновите в
[`plugins/index.json`](https://github.com/newfpv/YaJarvis/blob/main/plugins/index.json) ядра.

Свой плагин можно начать с этого репозитория — как писать плагины, рассказано в [PLUGIN-AGENT.md](https://github.com/newfpv/YaJarvis/blob/main/docs/PLUGIN-AGENT.md).

## Лицензия

MIT

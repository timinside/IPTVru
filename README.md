# IPTVru

Собственный список IPTV для Беларуси (и не только). Репозиторий: [timinside/IPTVru](https://github.com/timinside/IPTVru).

## Подключение

1. Скопируйте raw-ссылку на нужный плейлист.
2. В плеере откройте «Добавить плейлист/URL» (VLC: `Медиа` → `Открыть URL…`, `Ctrl+N`).
3. Вставьте ссылку и запустите воспроизведение.

**Проверенные плееры:** VLC, SMPlayer/Celluloid, TELEVIZO (Android), Hypnotix, OTT Navigator.

> Некоторые каналы могут не работать в вашем регионе/у провайдера. Стабильность не гарантируется.

## Плейлисты

| Файл | Назначение | Raw-ссылка |
|---|---|---|
| `IPTVbyEPG3.m3u` | Основной (BY, с EPG, компактный) | `https://raw.githubusercontent.com/timinside/IPTVru/main/IPTVbyEPG3.m3u` |
| `IPTVbyEPG.m3u` | BY с EPG (расширенный) | `https://raw.githubusercontent.com/timinside/IPTVru/main/IPTVbyEPG.m3u` |
| `IPTVby.m3u` | BY без привязки к EPG-варианту | `https://raw.githubusercontent.com/timinside/IPTVru/main/IPTVby.m3u` |
| `IPTV_all.m3u` | Сводный/большой список | `https://raw.githubusercontent.com/timinside/IPTVru/main/IPTV_all.m3u` |
| `IPRadio.m3u` | Радио | `https://raw.githubusercontent.com/timinside/IPTVru/main/IPRadio.m3u` |

EPG/логотипы: плейлисты используют теги `tvg-id`/`tvg-logo`/`tvg-chno`, совместимые с `https://iptvx.one/EPG` (где это поддерживается плеером).

## Папка `/old`

В `old/` лежат **устаревшие/архивные** версии плейлистов и материалы, оставленные для истории и совместимости (не поддерживаются как основной вариант):

- `old/IPTVru.m3u` — старый основной плейлист.
- `old/IPTVstable.m3u8` — старый «стабильный» плейлист.
- `old/IPTVmir.m3u8` — старый «мировой» плейлист.
- `old/IPTVххх.m3u` — старый тестовый плейлист.
- `old/IPTVdonor.m3u` — донор/исходник.
- `old/README.md` — прежний README (от старой структуры/апстрима).

Для повседневного использования берите плейлисты из корня репозитория, а не из `/old`.

## Чёрный список

Временно заблокированные/нерабочие каналы: [blacklist.md](blacklist.md)

## Юридическая информация

В репозитории **не хранятся видеофайлы** — только ссылки на общедоступные URL потоков, опубликованные правообладателями или доступные в открытом доступе. Если ссылка нарушает ваши права, создайте Issue/PR — ссылка будет удалена. Удаление ссылки из плейлиста не удаляет контент с исходного сервера (для этого обращайтесь к хостинг-провайдеру источника).

## Лицензия

[![CC0](http://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](LICENSE)

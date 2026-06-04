# magnitolochka-assets

Артефакты-«базы данных» для приложения [magnitolochka](https://github.com/monosniper/magnitolochka):
векторные тайлы карты, маршрутные тайлы, поисковый индекс, geojson-оверлеи и
бинари сторонних сервисов. Приложение скачивает их при первичной установке и
обновлении из **релизов** этого репозитория (см. `manifest.json` в каждом релизе).

Сам репозиторий пустой — всё лежит в ассетах релизов (GitHub Releases).

## Состав релиза

Каждый релиз содержит `manifest.json` (описание артефактов: путь, sha256, размер,
версия) и сами файлы. Подробный формат — в основном репозитории: `docs/provisioning.md`.

## Лицензии и атрибуции

Данные получены из OpenStreetMap и других открытых источников. Полный список —
в `ATTRIBUTION.md` (приложен к каждому релизу), кратко:

- **© OpenStreetMap contributors** — данные карты/маршрутов/поиска/оверлеев,
  лицензия **ODbL 1.0** (https://www.openstreetmap.org/copyright).
- **© OpenMapTiles** — схема тайлов (https://openmaptiles.org/).
- **Natural Earth** (public domain), **water polygons** (osmdata, ODbL).
- **Foursquare Open Source Places** — часть POI, Apache 2.0.
- **Meilisearch** — MIT. **Valhalla** — см. лицензию проекта.
- Камеры — открытые материалы УБДД МВД РУз (информационно).

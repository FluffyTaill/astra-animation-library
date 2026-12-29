# Правила публикации / Contribution rules

Подача заявки добровольна. Отправляйте только то, что создали сами или имеете право распространять под выбранной лицензией. Для переработки указывайте исходного автора, источник и изменения; убедитесь, что исходная лицензия допускает выбранную лицензию. Не загружайте личные данные или чужие работы без разрешения. Заявки и вложения GitHub публичны.

## Модератору
- Проверить согласие, имя/псевдоним, лицензию и исходное авторство.
- Принимать только самостоятельные .vrma (GLB с VRMC_vrm_animation), без вложенных моделей, внешних ресурсов, скриптов/исполняемого кода. Максимальный размер 10 MiB. ZIP только как транспорт для заявки; не публиковать ZIP в каталоге.
- Проверить файл декодером VRMA и проиграть его на тестовом аватаре. Контент не должен вводить в заблуждение о происхождении.
- Выбрать уникальный ASCII id, разместить `animations/<id>/<filename>.vrma` и `CREDITS.md` рядом (точное авторство, лицензия, исходный источник, изменения).
- Посчитать SHA-256 и размер файла в байтах; измерить длительность в секундах. Добавить запись в `catalog.json` только после проверки. Никаких автоматических слияний заявок.
- Если автор просит снять работу или обнаружено нарушение, убрать запись и файл после проверки запроса. Обратите внимание: история Git и уже скачанные копии не отзываются автоматически. Для персональных данных или серьёзных нарушений может потребоваться отдельное обращение к GitHub.

## Machine-readable catalog
`schemaVersion: 1`, array `entries`. Each entry:
- `id`: unique lowercase ASCII slug.
- `title`, `description`, `author`: public plain text.
- `license`: CC0-1.0, CC-BY-4.0, or CC-BY-SA-4.0.
- `file`: repository-relative path, exactly `animations/<id>/<filename>.vrma`, ASCII safe name.
- `sha256`: 64 lowercase hex characters, checksum of exact file bytes.
- `size`: exact byte count; 1–10,485,760.
- `duration`: seconds, positive number if known.
- `tags`: optional short category labels (e.g. idle, dance, emotion).
- `sourceUrl`: optional public HTTPS attribution/original-work link; never a source from which the plugin should automatically download.

Only the maintainer's reviewed `main` branch is read by the plugin. The plugin validates the catalog and each file before preview/import; metadata from a contributor does not itself prove authorship. CC licenses apply per work, not to the underlying Anim Studio plugin or unrelated files.

## Attribution
Use the credited author and source link when sharing or adapting a work according to its chosen license; clearly indicate modifications. The credit “Created with Anim Studio by Taill” refers to the editor, not ownership of a user's animation.

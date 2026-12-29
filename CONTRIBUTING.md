# Правила публикации / Contribution rules

Подача заявки добровольна. Отправляйте только то, что создали сами или имеете право распространять под выбранной лицензией. Для переработки указывайте исходного автора, источник и изменения; убедитесь, что исходная лицензия допускает выбранную лицензию. Не загружайте личные данные или чужие работы без разрешения. Заявки и вложения GitHub публичны.

## Модератору
- Проверить согласие, имя/псевдоним, лицензию и исходное авторство.
- Принимать отдельные работы или коллекции из 1–10 самостоятельных .vrma (GLB с VRMC_vrm_animation), без вложенных моделей, внешних ресурсов, скриптов/исполняемого кода. Максимум 10 MiB на VRMA, 20 MiB на коллекцию (как ZIP, так и распакованные файлы). ZIP только как транспорт для заявки; не публиковать ZIP в каталоге. Безопасно проверять архив, запрещать произвольные пути, дубли и посторонние файлы.
- Проверить файл декодером VRMA и проиграть его на тестовом аватаре. Контент не должен вводить в заблуждение о происхождении.
- Выбрать уникальный ASCII id, разместить `animations/<id>/<filename>.vrma` и `CREDITS.md` рядом (точное авторство, лицензия, исходный источник, изменения).
- Для коллекций ZIP содержит manifest.json schemaVersion:2 с collection {id,title}, entries с archiveFile (animations/<id>.vrma) и паспортами будущих публичных записей. Сверить хеши, авторство и лицензию каждого клипа; перенести одобренные файлы в публичные paths из поля file. Не сохранять archiveFile в catalog.json.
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
- `collection`: optional object with `id` (unique lowercase ASCII slug for the collection) and `title` (public name); the same collection id must always have the same title, at most 10 entries and 20 MiB in total.
- `sourceUrl`: optional public HTTPS attribution/original-work link; never a source from which the plugin should automatically download.

Only the maintainer's reviewed `main` branch is read by the plugin. The plugin validates the catalog and each file before preview/import; metadata from a contributor does not itself prove authorship. CC licenses apply per work, not to the underlying Anim Studio plugin or unrelated files.

## Attribution
Use the credited author and source link when sharing or adapting a work according to its chosen license; clearly indicate modifications. The credit “Created with Anim Studio by Taill” refers to the editor, not ownership of a user's animation.

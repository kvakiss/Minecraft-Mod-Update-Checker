# Minecraft Mod Update Checker

[Русский](#русский) | [English](#english)

---

## Русский

Однофайловое веб-приложение для проверки обновлений модов Minecraft через публичный **Modrinth API**, автоматического распознавания `.jar` файлов, экспорта отчетов и упаковки обновленных модов в единый **ZIP-архив** прямо в браузере.

### Основные возможности

- **Загрузка модов двумя способами:**
  - Drag & Drop, выбор отдельных `.jar` файлов или целой папки `mods`.
  - Ручной ввод списка модов (по одному на строку) и быстрая загрузка примера.
- **Умный парсер имен файлов (`parseJarFilename`):**
  - Извлекает название мода и его текущую версию из имени `.jar`, отрезая суффиксы загрузчиков и версий Minecraft (включая `mc26.1`, `fabric-1.21.4`, `neoforge`, `forge`, `quilt` и др.).
  - Позволяет отредактировать распознанное название или удалить лишний файл перед проверкой.
- **Гибкий выбор версий и загрузчиков:**
  - Поддержка версий Minecraft от классических (`1.7.10`) до `26.x` (включая `26.4`), а также поле **«Своя версия...»** для ручного ввода.
  - Фильтр загрузчиков: `Все загрузчики`, `Fabric`, `Forge`, `NeoForge`, `Quilt`.
- **Проверка через Modrinth API:**
  - Поиск проекта и подбор актуальной версии под выбранную игру и загрузчик.
  - Повторные попытки при ограничении запросов (`429`), индикатор прогресса и сводная статистика.
- **Фильтры и экспорт:**
  - Фильтры результатов: `Все`, `Только обновленные`, `Не найдены`.
  - Копирование списка в буфер обмена.
  - Экспорт отчетов в **TXT** и **JSON** (с метаданными проверки, предыдущей и новой версиями, ссылками на скачивание).
- **Скачивание одним ZIP-архивом:**
  - Кнопка **«Скачать ZIP»** загружает доступные `.jar` файлы с Modrinth и упаковывает их в `minecraft-<версия>-<загрузчик>-mods.zip` с помощью **JSZip**, обходя проблемы с блокировкой множественных загрузок браузером.

### Запуск и использование

1. Откройте `Minecraft-Mod-Update-Checker.html` в любом современном браузере (требуется доступ к интернету для загрузки Tailwind CSS, JSZip и запросов к Modrinth API).
2. Перетащите `.jar` файлы / папку `mods` или вставьте список модов в текстовое поле.
3. Выберите версию Minecraft (или укажите свою) и загрузчик.
4. Нажмите **«Проверить обновления»**.
5. При необходимости скопируйте список, сохраните отчет в `TXT`/`JSON` или нажмите **«Скачать ZIP»**.

### Ограничения и особенности

- При массовой упаковке в ZIP некоторые зеркала или файлы могут не загрузиться из-за сетевых ошибок или политик CORS — приложение сообщит о количестве неуспешных загрузок.
- Все запросы выполняются на стороне клиента напрямую к `api.modrinth.com`.

### Авторство

`продукция kvakiss • большая часть продукта сделана ИИ`

---

## English

A single-file web application for checking Minecraft mod updates via the public **Modrinth API**, automatically parsing `.jar` filenames, exporting reports, and bundling updated mods into a single **ZIP archive** right in the browser.

### Key Features

- **Two ways to add mods:**
  - Drag & drop, pick individual `.jar` files, or select an entire `mods` folder.
  - Enter mod names manually (one per line) or load a sample list.
- **Smart filename parser (`parseJarFilename`):**
  - Extracts the mod name and current version from `.jar` filenames while stripping loader and Minecraft version suffixes (including `mc26.1`, `fabric-1.21.4`, `neoforge`, `forge`, `quilt`, etc.).
  - Lets you edit detected names or remove entries before running a check.
- **Flexible version & loader selection:**
  - Includes Minecraft versions from classics (`1.7.10`) up to `26.x` (including `26.4`), plus a **Custom version** input.
  - Loaders: `All loaders`, `Fabric`, `Forge`, `NeoForge`, `Quilt`.
- **Modrinth API checks:**
  - Searches projects and resolves the latest matching version for the selected Minecraft version and loader.
  - Includes `429` retry handling, a progress bar, and summary counters.
- **Filtering & exports:**
  - Filter results: `All`, `Updated only`, `Not found`.
  - Copy the updated list to the clipboard.
  - Export reports as **TXT** and **JSON** (including check metadata, previous/new versions, and download URLs).
- **One-click ZIP download:**
  - **Download ZIP** fetches available `.jar` files from Modrinth and packages them into `minecraft-<version>-<loader>-mods.zip` using **JSZip**, avoiding browser multi-download blocks.

### Getting Started

1. Open `Minecraft-Mod-Update-Checker.html` in any modern browser (internet access is required for Tailwind CSS, JSZip, and Modrinth API requests).
2. Drop `.jar` files / a `mods` folder or paste mod names into the text area.
3. Choose the target Minecraft version (or enter a custom one) and loader.
4. Click **Check updates**.
5. Copy the list, export `TXT`/`JSON`, or click **Download ZIP**.

### Notes & Limitations

- During ZIP bundling, individual downloads may fail due to network errors or CORS restrictions; the app reports how many files could not be included.
- All API calls run client-side against `api.modrinth.com`.

### Credits

`produced by kvakiss • most of the product was made with AI`

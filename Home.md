# RimWorld Mod Manager

[English](#english) | [Русский](#русский)

## English

A mod and load order manager for RimWorld 1.6 (Unity) and 1.7 (Waylith). Runs on Windows, no installation needed. The interface is in English, Russian and Chinese.

![RimWorld Mod Manager](https://raw.githubusercontent.com/wiki/Kansikoru/rimworld-mod-manager/images/preview.png)

**Download:** [the latest release](https://github.com/Kansikoru/rimworld-mod-manager/releases/latest) — the `rimworld-mod-manager.exe` file.

### Getting started

1. Run `rimworld-mod-manager.exe`. The program finds the game folder, the Workshop mods folder and `ModsConfig.xml` by itself. If something isn't found, open **Settings** → "Folders and files" and press "Detect paths automatically" or "Browse...".
2. On the **Mods** tab turn on the mods you want, press "Auto-Sort", then "Save Order" — only then does the game see the changes.
3. Press "Play".

### The window

- The tabs are in the side bar on the left, under the "Play" button, grouped into "Library" and "Tools". Next to Mods, Modpacks and Saves you see how many there are; the Workshop item shows how many mods have updates. On the first start only **Mods** and **Workshop** are shown; turn on Modpacks, Saves, Translations, Optimizer and Log Analyzer in **Settings** → "Tabs".
- **Ctrl+K** (or the search button above Settings) searches the whole program: tabs, settings sections, modpacks, saves and actions such as "Auto-sort", "Save the order", "Play", "Rescan mods", "Analyze the log", "Check mod updates".
- "Report a bug" and "Suggest an idea" are in **Settings** → "App".

### Pages

| Page | About |
|---|---|
| [Mods and Sorting](Mods-and-Sorting) | Mod lists, filters, colours, dependencies, load order, undo, updates and previous versions |
| [Modpacks](Modpacks) | Several mod lists, import and export, Steam collections, merging and comparing |
| [Saves](Saves) | Which mods each save was made with, and how to enable the mods exactly as in it |
| [Workshop and SteamCMD](Workshop-and-SteamCMD) | The Workshop tab, downloading mods without the Steam client |
| [Translations](Translations) | Finding translations for all active mods at once |
| [Texture Optimizer](Texture-Optimizer) | Converting textures to DDS, a size limit, rollback |
| [Log Analyzer and Broken Mod Search](Log-Analyzer-and-Broken-Mod-Search) | Reading Player.log, loading time, finding the culprit step by step |
| [Companion Mod](Companion-Mod) | The program's tiny mod: exact loading time and data from the game |
| [Settings](Settings) | Paths, launch, tabs, rules database, "Settings in a file" |
| [Troubleshooting](Troubleshooting) | What to do when something goes wrong |

### Where the program keeps its data

Settings, cache and backups are in `%LOCALAPPDATA%\RimWorldModManager`. Modpacks are in the game's `ModLists` folder, so the game's own mod menu shows them too.

### Found a bug?

[Open an issue](https://github.com/Kansikoru/rimworld-mod-manager/issues/new?template=bug_report.yml) — the form asks for everything needed. Only bugs of the program itself are handled there. If the game crashes because of mods, start with [Log Analyzer and Broken Mod Search](Log-Analyzer-and-Broken-Mod-Search).

---

## Русский

Менеджер модов и порядка загрузки для RimWorld 1.6 (Unity) и 1.7 (Waylith). Работает под Windows, установка не нужна. Интерфейс на русском, английском и китайском.

![RimWorld Mod Manager](https://raw.githubusercontent.com/wiki/Kansikoru/rimworld-mod-manager/images/preview.png)

**Скачать:** [последний релиз](https://github.com/Kansikoru/rimworld-mod-manager/releases/latest) — файл `rimworld-mod-manager.exe`.

### С чего начать

1. Запустите `rimworld-mod-manager.exe`. Программа сама найдёт папку игры, папку модов Workshop и `ModsConfig.xml`. Если что-то не нашлось — откройте **Настройки** → «Папки и файлы» и нажмите «Определить пути автоматически» или «Обзор...».
2. На вкладке **Моды** включите нужные моды, нажмите «Авто-сортировка», затем «Сохранить порядок» — только после этого игра увидит изменения.
3. Нажмите «Играть».

### Окно программы

- Вкладки — в боковой панели слева, под кнопкой «Играть», в группах «Библиотека» и «Инструменты». Рядом с «Модами», «Сборками» и «Сохранениями» видно, сколько их; у Workshop — сколько модов можно обновить. При первом запуске видны только **Моды** и **Workshop**; «Сборки», «Сохранения», «Переводы», «Оптимизацию» и «Анализатор логов» включите в **Настройках** → «Вкладки».
- **Ctrl+K** (или кнопка поиска над «Настройками») — поиск по всей программе: вкладки, разделы настроек, сборки, сохранения и действия вроде «Авто-сортировка», «Сохранить порядок», «Играть», «Пересканировать моды», «Анализировать лог», «Проверить обновления модов».
- «Нашёл баг» и «Есть идея» — в **Настройках** → «Программа».

### Разделы

| Страница | О чём |
|---|---|
| [Моды и сортировка](Моды-и-сортировка) | Списки модов, фильтры, цвета, зависимости, порядок загрузки, отмена правок, обновления и прошлые версии |
| [Сборки](Сборки) | Несколько списков модов, импорт и экспорт, коллекции Steam, объединение и сравнение |
| [Сохранения](Сохранения) | С какими модами сделан каждый сейв и как включить моды ровно как в нём |
| [Workshop и SteamCMD](Workshop-и-SteamCMD) | Вкладка Workshop, загрузка модов без клиента Steam |
| [Переводы](Переводы) | Поиск переводов сразу для всех активных модов |
| [Оптимизатор текстур](Оптимизатор-текстур) | Конвертация текстур в DDS, ограничение размера, откат |
| [Анализатор логов и поиск сломанного мода](Анализатор-логов-и-поиск-сломанного-мода) | Разбор Player.log, время загрузки, поиск виновника по шагам |
| [Мод-компаньон](Мод-компаньон) | Маленький мод программы: точное время загрузки и данные из игры |
| [Настройки](Настройки) | Пути, запуск, вкладки, база правил, «Настройки в файле» |
| [Частые проблемы](Частые-проблемы) | Что делать, если что-то пошло не так |

### Где программа хранит данные

Настройки, кэш и бэкапы лежат в `%LOCALAPPDATA%\RimWorldModManager`. Сборки — в папке игры `ModLists`, поэтому их видно и в меню модов самой игры.

### Нашли ошибку?

[Создайте issue](https://github.com/Kansikoru/rimworld-mod-manager/issues/new?template=bug_report.yml) — форма сама спросит всё нужное. Здесь разбираются только ошибки самой программы. Если игра вылетает из-за модов, начните со страницы [Анализатор логов и поиск сломанного мода](Анализатор-логов-и-поиск-сломанного-мода).

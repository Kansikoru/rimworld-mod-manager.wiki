# RimWorld Mod Manager

[English](#english) | [Русский](#русский)

## English

Use RimWorld Mod Manager to enable mods and set their load order in RimWorld 1.6 and 1.7. The interface is available in English, Russian and Simplified Chinese.

![RimWorld Mod Manager](https://raw.githubusercontent.com/wiki/Kansikoru/rimworld-mod-manager/images/preview.png)

### Download

Choose the file for your system from the [latest release](https://github.com/Kansikoru/rimworld-mod-manager/releases/latest).

- **Windows** — run `rimworld-mod-manager.exe`. No installation is required.
- **Linux** — download the `.AppImage` file, allow it to run as a program in the file properties, then open it. A `.tar.gz` archive is also available.
- **macOS (experimental)** — extract the macOS `.zip` and open `RimWorldModManager.app`. The app is unsigned. See the [first launch instructions](https://github.com/Kansikoru/rimworld-mod-manager#download) if macOS blocks it.

### Getting started

1. Check that the manager found RimWorld, your Workshop mods and `ModsConfig.xml`. If a path is missing, open **Settings → Folders and files** and select **Detect paths automatically** or **Browse...**.
2. Open **Mods**, enable the mods you want and click **Auto-Sort**.
3. Click **Save Order** to apply your changes to RimWorld, then **Play**.

### The window

The sidebar shows **Mods** and **Workshop** by default. To show more tabs, open **Settings → Tabs**. The numbers count your active mods, modpacks, saves and downloaded collections.

Press **Ctrl+K** to find a tab, setting, modpack, save or action. To report a bug or suggest a feature, open **Settings → App**.

When a new version of the manager is out, a badge appears under **Play**. Click it to see what is new and to [update](Settings#updating-the-program).

### Separate windows

You can drag any window of the manager outside the program, for example to a second monitor. You can detach a tab as well. Point at its name in the sidebar and click the arrow on the right, or right-click the tab and choose **Open in its own window**. Close that window to put the tab back. **Settings** always stays in the main window.

The [mod card](Mods-and-Sorting#mod-details-and-relations) can be detached too, with a large picture of the mod.

![The Saves tab and the mod card in windows of their own](https://raw.githubusercontent.com/wiki/Kansikoru/rimworld-mod-manager/images/windows-en.png)

In Steam Deck's Game Mode, the windows open inside the program.

### Pages

| Page | About |
|---|---|
| [Mods and Sorting](Mods-and-Sorting) | Mod lists, filters, colours, notes, dependencies, load order, undo, updates and earlier versions |
| [Modpacks](Modpacks) | Several mod lists, import and export, Steam collections, merging and comparing |
| [Saves](Saves) | How to restore the mod list and load order from a save, RimSaves folders |
| [Workshop and SteamCMD](Workshop-and-SteamCMD) | The Workshop tab, downloading mods without the Steam client |
| [Translations](Translations) | Finding translations for all active mods at once |
| [Texture Optimizer](Texture-Optimizer) | Converting textures to DDS, a size limit, rollback |
| [Log Analyzer and Broken Mod Search](Log-Analyzer-and-Broken-Mod-Search) | Reading Player.log, loading time, identifying the mod that causes a crash |
| [Companion Mod](Companion-Mod) | How to measure loading time and collect data from RimWorld |
| [Settings](Settings) | Appearance, paths, launch, tabs, backups, updating the manager, bug report |
| [Troubleshooting](Troubleshooting) | What to do when something goes wrong |

### Where the program keeps its data

The manager stores settings, cache files and backups here by default.

- **Windows** — `%LOCALAPPDATA%\RimWorldModManager`
- **Linux** — `~/.local/share/RimWorldModManager` or `$XDG_DATA_HOME/RimWorldModManager` if set
- **macOS** — `~/Library/Application Support/RimWorldModManager`

Modpacks appear in RimWorld’s mod menu because the manager saves them in the game’s `ModLists` folder.

### Found a bug?

If the manager itself fails, open **Settings → App → Report a bug**, save the report and attach it to a [bug report on GitHub](https://github.com/Kansikoru/rimworld-mod-manager/issues/new?template=bug_report.yml). If RimWorld crashes with mods enabled, start with [Log Analyzer and Broken Mod Search](Log-Analyzer-and-Broken-Mod-Search).

---

## Русский

В RimWorld Mod Manager можно включать моды и менять порядок их загрузки в RimWorld 1.6 и 1.7. Интерфейс доступен на русском, английском и упрощённом китайском.

![RimWorld Mod Manager](https://raw.githubusercontent.com/wiki/Kansikoru/rimworld-mod-manager/images/preview.png)

### Скачать

На [странице последнего релиза](https://github.com/Kansikoru/rimworld-mod-manager/releases/latest) выберите файл для своей системы.

- **Windows** — запустите `rimworld-mod-manager.exe`. Установка не нужна.
- **Linux** — скачайте файл `.AppImage`, в его свойствах разрешите запуск как программы и откройте файл. Также доступен архив `.tar.gz`.
- **macOS (экспериментальная версия)** — распакуйте архив `.zip` для macOS и откройте `RimWorldModManager.app`. У приложения нет цифровой подписи. Если macOS блокирует запуск, см. [инструкцию для Mac](https://github.com/Kansikoru/rimworld-mod-manager/blob/main/README.ru.md).

### С чего начать

1. Проверьте, нашёл ли менеджер папку RimWorld, моды Workshop и файл `ModsConfig.xml`. Если какого-то пути нет, откройте **Настройки → Папки и файлы** и нажмите **Определить пути автоматически** или **Обзор...**.
2. На вкладке **Моды** включите нужные моды и нажмите **Авто-сортировка**.
3. Нажмите **Сохранить порядок**, чтобы применить изменения в игре, а затем **Играть**.

### Окно программы

При первом запуске на боковой панели видны **Моды** и **Workshop**. Остальные вкладки можно включить в разделе **Настройки → Вкладки**. Числа показывают, сколько у вас активных модов, сборок, сохранений и скачанных коллекций.

Нажмите **Ctrl+K**, чтобы найти вкладку, настройку, сборку, сохранение или действие. Сообщить об ошибке или предложить идею можно в разделе **Настройки → Программа**.

Когда выходит новая версия менеджера, под кнопкой **Играть** появляется плашка. Нажмите на неё, чтобы узнать, что нового, и [обновить программу](Настройки#обновление-программы).

### Отдельные окна

Любое окно менеджера можно перетащить за пределы программы, например на второй монитор. Вкладку тоже можно открепить. Наведите указатель на её название в боковой панели и нажмите стрелку справа или щёлкните по вкладке правой кнопкой мыши и выберите **Открыть в отдельном окне**. Закройте это окно, и вкладка вернётся в программу. **Настройки** всегда остаются в главном окне.

Открепить можно и [карточку мода](Моды-и-сортировка#подробности-о-моде-и-связи), там она показывает большую картинку.

![Вкладка «Сохранения» и карточка мода в отдельных окнах](https://raw.githubusercontent.com/wiki/Kansikoru/rimworld-mod-manager/images/windows-ru.png)

В игровом режиме Steam Deck окна открываются внутри программы.

### Разделы

| Страница | О чём |
|---|---|
| [Моды и сортировка](Моды-и-сортировка) | Списки модов, фильтры, цвета, заметки, зависимости, порядок загрузки, отмена правок, обновления и прошлые версии |
| [Сборки](Сборки) | Несколько списков модов, импорт и экспорт, коллекции Steam, объединение и сравнение |
| [Сохранения](Сохранения) | Как восстановить список модов и порядок загрузки из сохранения, папки RimSaves |
| [Workshop и SteamCMD](Workshop-и-SteamCMD) | Вкладка Workshop, загрузка модов без клиента Steam |
| [Переводы](Переводы) | Поиск переводов сразу для всех активных модов |
| [Оптимизатор текстур](Оптимизатор-текстур) | Конвертация текстур в DDS, ограничение размера, откат |
| [Анализатор логов и поиск сломанного мода](Анализатор-логов-и-поиск-сломанного-мода) | Разбор Player.log, время загрузки, поиск мода, из-за которого вылетает игра |
| [Мод-компаньон](Мод-компаньон) | Как измерить время загрузки и получить данные из игры |
| [Настройки](Настройки) | Внешний вид, пути, запуск, вкладки, бэкапы, обновление программы, отчёт об ошибке |
| [Частые проблемы](Частые-проблемы) | Что делать, если что-то пошло не так |

### Где программа хранит данные

По умолчанию менеджер хранит настройки, кэш и резервные копии в следующих папках.

- **Windows** — `%LOCALAPPDATA%\RimWorldModManager`
- **Linux** — `~/.local/share/RimWorldModManager` или `$XDG_DATA_HOME/RimWorldModManager`, если задана переменная `XDG_DATA_HOME`
- **macOS** — `~/Library/Application Support/RimWorldModManager`

Менеджер сохраняет сборки в папке `ModLists`, поэтому они доступны и в меню модов RimWorld.

### Нашли ошибку?

Если ошибка возникла в менеджере, откройте **Настройки → Программа → Нашёл баг**, сохраните отчёт и приложите его к [сообщению на GitHub](https://github.com/Kansikoru/rimworld-mod-manager/issues/new?template=bug_report.yml). Если с включёнными модами вылетает сама игра, начните со страницы [Анализатор логов и поиск сломанного мода](Анализатор-логов-и-поиск-сломанного-мода).

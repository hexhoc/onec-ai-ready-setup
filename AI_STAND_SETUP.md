# Как настроить проект 1С для работы в OpenCode V2

## 1. Что получится

Вы подключите к OpenCode инструменты для работы с XML и BSL, укажете базу разработки и зададите, какие части конфигурации можно изменять. Руководство рассчитано на Windows и XML-выгрузку Конфигуратора 1С:Предприятия 8.3. Для проекта EDT сначала подготовьте отдельную XML-выгрузку.

В примере проект «Управление торговлей» находится в `D:\Projects\UT`, а файловая **база разработки** — в `D:\Bases\UT_DEV`. Это разные каталоги. После настройки проект выглядит так:

```text
D:\Projects\UT\
├── .opencode\
│   ├── skills\
│   ├── rules\
│   └── glossary.md
├── ut\src\Configuration.xml
├── ut.Доработки\src\Configuration.xml
├── .v8-project.json
├── opencode.jsonc
├── AGENTS.md
├── .gitattributes
└── .gitignore
```

Если у вас уже есть XML, в разделе 5 пропустите выгрузку и выполните проверку. Если вы работаете без расширений, пропустите шаги для `Доработки`. Подключение 1C MCP Toolkit в разделе 7 необязательно.

## 2. Проверьте окружение

Понадобятся Windows PowerShell 5.1 или новее, [Git](https://git-scm.com/downloads/win), [Python 3](https://www.python.org/downloads/windows/), [OpenCode V2](https://opencode.ai/docs/) с доступом к модели и платформа 1С с Конфигуратором. Для загрузки компонентов нужен доступ к GitHub.

Откройте PowerShell и выполните:

```powershell
$PSVersionTable.PSVersion
git --version
python --version
opencode --version
Get-ChildItem 'C:\Program Files\1cv8\*\bin\1cv8.exe' | Select-Object FullName
git ls-remote https://github.com/hexhoc/onec-ai-ready-setup.git HEAD
```

Проверьте версии программ. Последняя команда должна вывести хеш и `HEAD`. Если платформа установлена в другом каталоге, найдите в нём `1cv8.exe` и запишите путь к его папке `bin`.

## 3. Подготовьте проект

**Выполняйте блоки по порядку в одном окне PowerShell.** Замените путь на каталог своего проекта 1С. Если папки ещё нет, создайте её. Не используйте в качестве проекта папку этого комплекта или каталог с `1Cv8.1CD`.

```powershell
$Project = 'D:\Projects\UT'
Set-Location -LiteralPath $Project -ErrorAction Stop
Get-Location
Get-ChildItem -Force
```

Если проект уже в Git, посмотрите `git status --short`. Перед повторной установкой сохраните незавершённые изменения.

### Если OpenCode уже настроен

Для чистой установки создайте резервную папку **вне проекта**. В Проводнике перенесите туда существующие `.opencode`, `AGENTS.md`, `opencode.json` и `opencode.jsonc`. В `.opencode` могут быть ваши навыки, плагины и настройки. После установки сравните файлы и перенесите нужные изменения вручную.

Скопируйте `.v8-project.json` в резервную папку, а оригинал оставьте в проекте. Сохраните на месте `.git`, `.gitignore`, `.gitattributes`, исходники и информационные базы.

### Скачайте комплект

Для установочных файлов используйте отдельный временный каталог. Переменные `$Setup` и `$Work` понадобятся до конца инструкции.

```powershell
$Work = Join-Path $env:TEMP ("onec-setup-" + [guid]::NewGuid())
New-Item -ItemType Directory -Path $Work -ErrorAction Stop
$Setup = Join-Path $Work 'setup'
git clone --depth 1 https://github.com/hexhoc/onec-ai-ready-setup.git "$Setup"
```

Если комплект уже скачан, вместо `git clone` присвойте `$Setup` полный путь к папке, в которой лежит этот файл. Убедитесь, что там есть `content`, `AGENTS-TEMPLATE.md` и `.v8-project.example.json`.

## 4. Установите навыки, правила и глоссарий

### 4.1. Навыки для 1С

Скачайте [cc-1c-skills](https://github.com/Nikolay-Shirokov/cc-1c-skills) и установите навыки в текущий проект:

```powershell
$Skills = Join-Path $Project '.opencode\skills'
git clone --depth 1 https://github.com/Nikolay-Shirokov/cc-1c-skills.git "$Work\cc-1c-skills"
python "$Work\cc-1c-skills\scripts\switch.py" opencode --project-dir "$Project"
```

### 4.2. Навык для БСП

Скачайте установщик [1c-ssl-skills](https://github.com/brake71/1c-ssl-skills) и укажите тот же каталог навыков:

```powershell
$Installer = Join-Path $Work 'install-bsp.ps1'
Invoke-WebRequest -UseBasicParsing -Uri 'https://raw.githubusercontent.com/brake71/1c-ssl-skills/main/install.ps1' -OutFile $Installer
powershell.exe -NoProfile -File "$Installer" -Agent OpenCode -Target "$Skills"
```

### 4.3. Правила проекта

Скопируйте правила и глоссарий. Проверьте, что установились инструкции и скрипты:

```powershell
Copy-Item "$Setup\content\rules" '.opencode\rules' -Recurse
Copy-Item "$Setup\content\glossary.md" '.opencode\glossary.md'
Get-Item "$Skills\.cc-1c-skills.json", "$Skills\db-list\SKILL.md", "$Skills\bsp\SKILL.md"
Get-Item "$Skills\db-dump-xml\scripts\db-dump-xml.ps1", "$Skills\cfe-init\SKILL.md"
Get-ChildItem '.opencode\rules' -Filter '*.md' | Measure-Object
```

Ожидаемый результат — все перечисленные файлы найдены, `Count` равен 13. Если файла нет, проверьте вывод соответствующего установщика и путь `$Project`.

## 5. Укажите базу и подготовьте XML

### 5.1. Заполните `.v8-project.json`

Если реестра ещё нет, скопируйте [пример с файловой и серверной базами](./.v8-project.example.json). Если есть, откройте его и дополните нужную запись.

```powershell
if (-not (Test-Path '.v8-project.json')) {
    Copy-Item "$Setup\.v8-project.example.json" '.v8-project.json'
}
notepad.exe .v8-project.json
```

Замените демонстрационные значения своими. Для примера из раздела 1 оставьте только базу `ut_dev` и расширение `Доработки`. Если расширений нет, укажите `"extensions": []`.

| Поле | Что указать |
|---|---|
| `v8path` | Полный путь к `bin` нужной версии 1С. В JSON используйте `\\` или `/` для разделения каталогов. |
| `id`, `name` | Уникальный идентификатор без пробелов и понятное название базы. |
| `type` | Для `file` заполните `path` — каталог с `1Cv8.1CD`. Для `server` вместо `path` укажите `server` и `ref` — сервер и имя базы в кластере. |
| `user`, `password` | Реквизиты 1С, если нужны. В примере `secret://env/UT_STAGE_PASSWORD` ссылается на переменную окружения. |
| `aliases`, `branches` | Необязательные имена базы и шаблоны веток Git. Удалите лишние привязки: совпадение ветки имеет приоритет над `default`. |
| `configSrc` | Каталог XML основной конфигурации, например `ut/src`. |
| `extensions[].name`, `extensions[].src` | Точное имя расширения в 1С и каталог его XML, например `Доработки` и `ut.Доработки/src`. |
| `default` | `id` базы разработки, которую нужно выбирать по умолчанию. |

Сохраните файл в UTF-8. Проверьте JSON и список баз без вывода паролей:

```powershell
$Registry = Get-Content '.v8-project.json' -Raw -Encoding UTF8 | ConvertFrom-Json -ErrorAction Stop
$Registry.databases | Select-Object id, name, type, configSrc
$Registry.default
```

Проверьте, что `default` есть в списке, а идентификаторы и псевдонимы не повторяются. Подробное описание полей находится в `.opencode/skills/db-list/SKILL.md`.

### 5.2. Выберите каталоги исходников

Для новой выгрузки используйте короткое имя конфигурации из строчных латинских букв, цифр и `_`, начиная с буквы. Для расширения добавьте через точку его имя из свойства `Name`, сохранив регистр и кириллицу.

Если выгрузка уже есть, укажите её фактические пути в реестре. В `Configuration.xml` расширения есть свойство `ConfigurationExtensionPurpose`, в основной конфигурации его нет.

### 5.3. Выгрузите недостающие исходники

**Полную выгрузку выполняйте только в новый или пустой каталог.** Если нужно сравнить базу с текущей выгрузкой, выберите отдельный каталог. Для базы с паролем или подключением к хранилищу проще открыть Конфигуратор с привычными реквизитами и выбрать **Конфигурация → Выгрузить конфигурацию в файлы**. Для расширения сначала откройте его конфигурацию в списке расширений.


## 6. Настройте Git

Если это новый самостоятельный проект, выполните `git init` в его корне. В существующем репозитории дополните файлы ниже, сохранив действующие правила.

В `.gitignore` добавьте локальные настройки и служебные файлы. Для каждого `ConfigDumpInfo.xml` укажите точный путь от корня проекта:

```gitignore
/.opencode/
/.metadata/
/.v8-project.json
/build/
/opencode.jsonc
/ut/src/ConfigDumpInfo.xml
/ut.Доработки/src/ConfigDumpInfo.xml
```

В `.gitattributes` задайте окончания строк и отметьте двоичные форматы:

```gitattributes
* text=auto eol=lf
*.xml text eol=lf
*.bsl text eol=lf
*.json text eol=lf
*.md text eol=lf
*.ps1 text eol=lf
*.py text eol=lf
*.png binary
*.jpg binary
*.gif binary
*.zip binary
*.7z binary
*.cf binary
*.cfe binary
*.epf binary
*.erf binary
*.dt binary
*.mxl binary
```

Проверьте, что локальные настройки игнорируются:

```powershell
git check-ignore -v .v8-project.json opencode.jsonc .opencode/skills/
git ls-files -- .v8-project.json opencode.jsonc .opencode/
```

Первая команда должна показать правила для всех трёх путей, вторая — ничего. Если файлы уже отслеживаются, `.gitignore` сам по себе их из индекса не уберёт. Разберитесь с ними до коммита.

## 7. Подключите MCP в OpenCode

### 7.1. Установите BSL Language Server

Если у вас уже есть версия с поддержкой MCP, проверьте путь к EXE и переходите к настройке. Иначе:

1. Скачайте `bsl-language-server_win.zip` со [страницы последнего релиза](https://github.com/1c-syntax/bsl-language-server/releases/latest).
2. Если опубликована SHA-256, сравните её с выводом `Get-FileHash "$HOME\Downloads\bsl-language-server_win.zip" -Algorithm SHA256`.
3. Распакуйте **весь архив** в отдельную папку, например `C:\bsl-language-server`. Сохраните вложенные папки и файлы рядом с EXE.
4. Найдите исполняемый файл и проверьте запуск. Если архив создал вложенную папку, исправьте путь здесь и в следующем примере.

```powershell
Get-ChildItem 'C:\bsl-language-server' -Recurse -Filter 'bsl-language-server.exe'
& 'C:\bsl-language-server\bsl-language-server.exe' --help
```

### 7.2. Создайте `opencode.jsonc`

Сохраните следующий пример в корне проекта. OpenCode сам запускает BSL Language Server через `stdio`. Открывайте в OpenCode корень проекта, чтобы сервер получил его через MCP roots.

В примере **1C MCP Toolkit отключён**. Если он не нужен, оставьте `disabled: true`. Для подключения уже установленного [1C MCP Toolkit](https://github.com/ROCTUP/1c-mcp-toolkit) проверьте URL и замените `true` на `false`. Пример рассчитан на локальный сервер без OAuth.

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "bsl-language-server": {
        "type": "local",
        "command": [
          "C:\\bsl-language-server\\bsl-language-server.exe",
          "mcp", "--protocol", "stdio"
        ],
        "cwd": ".",
        "timeout": { "startup": 120000, "catalog": 60000, "execution": 600000 }
      },
      "1c_mcp_toolkit": {
        "type": "remote",
        "disabled": true,
        "url": "http://127.0.0.1:6003/mcp",
        "oauth": false,
        "timeout": { "startup": 15000, "catalog": 15000, "execution": 120000 }
      }
    }
  },
  "permissions": [
    { "action": "1c_mcp_toolkit_execute_query", "resource": "*", "effect": "ask" },
    { "action": "1c_mcp_toolkit_execute_code", "resource": "*", "effect": "ask" }
  ],
  "agents": {
    "plan": {
      "permissions": [
        { "action": "1c_mcp_toolkit_execute_code", "resource": "*", "effect": "deny" }
      ]
    }
  }
}
```

Выполните `opencode mcp list`. У `bsl-language-server` должен быть статус `connected`. Если подключения нет, проверьте путь к EXE, поддержку команды `mcp` и отсутствие другой настройки с тем же именем в `.opencode/opencode.jsonc`. Подробнее — в [документации OpenCode](https://opencode.ai/docs/mcp-servers).

## 8. Заполните `AGENTS.md`

Создайте в корне проекта рабочий файл из [шаблона](./AGENTS-TEMPLATE.md):

```powershell
if (-not (Test-Path 'AGENTS.md')) {
    Copy-Item "$Setup\AGENTS-TEMPLATE.md" 'AGENTS.md'
}
notepad.exe AGENTS.md
```

Удалите вводную цитату о шаблоне. В разделах «Структура проекта» и «Границы изменений» замените все значения в угловых скобках. Например:

```markdown
- `ut/src` — основная конфигурация «Управление торговлей».
- `ut.Доработки/src` — прикладное расширение «Доработки».
- Основная конфигурация доступна только для чтения.
- Прикладные изменения выполняйте в расширении «Доработки».
```

Перечислите остальные расширения и укажите, какие из них можно менять. Удалите неприменимые пункты. Сохраните ссылки на `.opencode/rules/*.md`: по ним агент выбирает правила для задачи. Реквизиты подключения, имена пользователей и локальные идентификаторы баз оставьте в `.v8-project.json`.

## 9. Проверьте результат

В корне проекта выполните `opencode`. Если проект уже открыт, изменения настроек применяются автоматически; для принудительного обновления используйте `/reload`.

Попробуйте два запроса в режиме Plan:

> Прочитай AGENTS.md. Покажи каталоги основной конфигурации и расширений. Где разрешены изменения?

> Найди непустой BSL-модуль в исходниках. Через BSL Language Server выполни document_symbols и analyze_file. Покажи путь, найденные процедуры и результаты анализа. Файлы не изменяй.

Перед началом разработки проверьте:

- [ ] Агент правильно назвал каталоги и границы изменений.
- [ ] Оба инструмента BSL Language Server вернули результат. Пустой список диагностик допустим.
- [ ] База разработки открывается в Конфигураторе, а пути в реестре совпадают с каталогами XML.
- [ ] Проверки `cf-validate` и, при наличии расширений, `cfe-validate` завершились без ошибок.
- [ ] В `git status --short` нет локального реестра, настроек OpenCode и временных каталогов.

После проверки посмотрите значение `$Work` и удалите через Проводник только созданную для этой установки временную папку `onec-setup-…`. Резервную копию прежних настроек храните отдельно.

### Первый коммит в новом проекте

Замените пути в `git add` своими. Если проект уже имеет историю, используйте принятый в команде порядок внесения изменений.

```powershell
git config user.name
git config user.email
git add -- .gitignore .gitattributes AGENTS.md ut/src ut.Доработки/src
git diff --cached --stat
git status --short
```

Убедитесь, что имя и почта заданы, а в индекс попали только нужные файлы без паролей и локальных реквизитов. Затем выполните:

```powershell
git commit -m "Добавлены XML-исходники 1С и инструкции проекта"
```

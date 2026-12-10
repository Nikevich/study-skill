# Report Formatting Skill

Скил для OpenAI Codex и OpenCode, предназначенный для создания,
форматирования и проверки отчетов по лабораторным и практическим
работам в формате DOCX согласно установленным требованиям
оформления МИЭТ.

## Установка

Скачайте или клонируйте репозиторий:

```bash
git clone https://github.com/Nikevich/study-skill.git
cd study-skill
```

Выполните следующие команды из корневой директории репозитория.

### OpenAI Codex

#### Windows (PowerShell)

```powershell
New-Item -ItemType Directory -Force "$HOME\.agents\skills"
Copy-Item -Path ".\report-formatting" -Destination "$HOME\.agents\skills" -Recurse -Force
```

#### Linux / macOS

```bash
mkdir -p ~/.agents/skills
cp -r report-formatting ~/.agents/skills/
```

### OpenCode

#### Windows (PowerShell)

```powershell
New-Item -ItemType Directory -Force "$HOME\.config\opencode\skills"
Copy-Item -Path ".\report-formatting" -Destination "$HOME\.config\opencode\skills" -Recurse -Force
```

#### Linux / macOS

```bash
mkdir -p ~/.config/opencode/skills
cp -r report-formatting ~/.config/opencode/skills/
```

Если вы уже установили скил в `~/.agents/skills`, повторная
установка для OpenCode не требуется.

После установки перезапустите Codex или OpenCode.
Скил будет доступен глобально во всех проектах текущего
пользователя.

## Использование

### OpenAI Codex

Для явного вызова скила используйте:

```text
$report-formatting
```

Примеры запросов:

```text
$report-formatting
Оформи отчет report.docx согласно требованиям.
```

```text
$report-formatting
Создай отчет по лабораторной работе на основе материалов проекта.
```

```text
$report-formatting
Проверь оформление отчета и исправь обнаруженные нарушения.
```

### OpenCode

Для явного использования скила укажите его название в запросе:

```text
@report-formatting
Оформи отчет report.docx согласно требованиям.
```

```text
@report-formatting
Создай отчет по лабораторной работе на основе материалов проекта.
```

```text
@report-formatting
Проверь оформление отчета и исправь обнаруженные нарушения.
```

Codex и OpenCode также могут автоматически активировать скил
при выполнении соответствующих задач.

## Возможности

- Создание и форматирование отчетов в DOCX.
- Оформление титульных листов, заголовков и оглавления.
- Настройка автоматической нумерации.
- Оформление таблиц, рисунков, формул и программного кода.
- Проверка соответствия документа требованиям оформления.

## Документация

- [Требования к оформлению отчетов](report-formatting/references/report-formatting.md)
- [Инструкции скила](report-formatting/SKILL.md)
- [Официальная документация Codex Skills](https://developers.openai.com/codex/skills)
- [Официальная документация OpenCode Skills](https://opencode.ai/docs/skills/)
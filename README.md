# Report Formatting Skill for Codex

Скил для OpenAI Codex, предназначенный для создания, форматирования и проверки отчетов по лабораторным и практическим работам в формате DOCX согласно установленным требованиям оформления МИЭТ.

## Установка

Скачайте или клонируйте репозиторий и выполните следующие команды из его корневой директории.

### Windows (PowerShell)

```powershell
New-Item -ItemType Directory -Force "$HOME\.agents\skills"
Copy-Item -Path ".\report-formatting" -Destination "$HOME\.agents\skills" -Recurse -Force
```

### Linux / macOS

```bash
mkdir -p ~/.agents/skills
cp -r report-formatting ~/.agents/skills/
```

После установки перезапустите Codex. Скил будет доступен глобально во всех проектах текущего пользователя.

## Использование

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

Codex также может автоматически активировать скил при выполнении соответствующих задач.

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
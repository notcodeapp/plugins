# NotCode Plugins — Официальный каталог и руководство

Единый репозиторий плагинов, тем, UI-расширений, слэш-команд, AI-скиллов и MCP-серверов для **NotCode IDE** (Windows Desktop и Android).

## Совместимость со всеми IDE

NotCode Marketplace поддерживает единый нормализованный манифест `notcode-plugin.json` и адаптеры импорта из популярных экосистем:

| Источник | Формат | Уровень совместимости | Что реально применяется в NotCode |
| --- | --- | --- | --- |
| **NotCode Native** | `notcode-plugin.json` | `full` | Темы, безопасный CSS (Desktop), UI-карточки, слэш-команды, скиллы, MCP |
| **VS Code / Open VSX** | `package.json`, theme JSON | `theme` / `partial` / `metadata` | Цветовые темы применяются нативно; метаданные, сниппеты и команды адаптируются в скиллы/команды |
| **Claude Code** | `.claude-plugin/plugin.json`, `SKILL.md`, `CLAUDE.md` | `skills` | Инструкции, скиллы и слэш-команды подключаются к ИИ-агенту |
| **Codex / OpenCode** | `AGENTS.md`, `SKILL.md` | `skills` | Правила и рабочие процессы подключаются в системный контекст агента |
| **Cursor** | `.cursorrules` | `skills` | Правила кодирования для фреймворков и языков |
| **MCP Servers** | `mcp.json` | `mcp` | Автоматически добавляет `stdio` / `http` MCP-сервер в настройки NotCode |

> **Честная заметка:** NotCode нативно выполняет декларативные вклады (темы, CSS, UI-карточки, команды, скиллы, MCP). Произвольный Node.js Extension Host код из `.vsix` VS Code не запускается напрямую внутри мобильного Android-приложения — для таких расширений импортируются метаданные, контекстный навык и адаптированные команды.

## Быстрый старт: ваш первый плагин за 2 минуты

Создайте файл `notcode-plugin.json`:

```json
{
  "id": "yourname.my-cool-plugin",
  "name": "My Cool Plugin",
  "version": "1.0.0",
  "publisher": "Your Name",
  "description": "Меняет тему, добавляет команды и скиллы для ИИ-агента.",
  "source": "notcode",
  "compatibility": "full",
  "categories": ["Интерфейс", "Темы", "ИИ-агенты"],
  "license": "MIT",
  "repository": "https://github.com/yourname/my-cool-plugin",
  "contributes": {
    "theme": {
      "name": "Emerald Night",
      "base": "dark",
      "colors": {
        "background": "#0E1412",
        "sidebar": "#0A0F0D",
        "surface": "#16201C",
        "divider": "#263630",
        "text": "#EAF4EE",
        "muted": "#8DA396",
        "accent": "#43EC99",
        "onAccent": "#04140B"
      }
    },
    "css": ".marketplace-card:hover { border-color: rgba(67, 236, 153, 0.55); }",
    "commands": [
      {
        "id": "my.review",
        "slash": "/quick-review",
        "title": "Быстрое ревью",
        "prompt": "Проверь git diff и найди баги, риски безопасности и лишние изменения."
      }
    ],
    "skills": [
      {
        "name": "Project Helper",
        "description": "Правила аккуратных правок",
        "body": "Всегда сначала читай файл, вноси минимальную правку и проверяй тестами."
      }
    ],
    "mcp": [
      {
        "name": "context7",
        "transport": "stdio",
        "command": "npx",
        "args": ["-y", "@upstash/context7-mcp@latest"]
      }
    ],
    "ui": {
      "welcomeHint": "Плагин активен: попробуйте /quick-review",
      "cards": [
        {
          "title": "Быстрое ревью",
          "body": "Запустить /quick-review по текущему diff",
          "actionCommand": "/quick-review"
        }
      ]
    }
  }
}
```

### Что можно менять и добавлять

1. **Изменение интерфейса (`theme`, `css`, `ui`)**
   - `contributes.theme.colors` — переопределяет `background`, `sidebar`, `surface`, `divider`, `text`, `muted`, `accent`, `onAccent` одновременно на **Desktop** и **Android**.
   - `contributes.css` — безопасный CSS для **Windows Desktop** (автоматически фильтруются `<script>`, `@import`, `javascript:`, `expression()` и внешние `url()` кроме `https://` и `data:image/`).
   - `contributes.ui.welcomeHint` и `contributes.ui.cards` — добавляют подсказки и карточки быстрых действий в интерфейсе плагинов.
2. **Слэш-команды (`commands`)** — появляются в автодополнении/списке команд и подставляют готовый промпт ИИ-агенту.
3. **AI-скиллы (`skills`)** — добавляются в контекст системных инструкций ИИ-агента, когда плагин включён.
4. **MCP-серверы (`mcp`)** — подключают внешние инструменты через `stdio` (Desktop) или `http` (Desktop и Android).

## Как добавить свой репозиторий (GitHub или свой домен)

В **NotCode IDE** откройте **MarketPlace → `...` → Добавить репозиторий**:

- **GitHub:** введите `owner/repo` или `https://github.com/owner/repo`. В корне репозитория положите `registry.json` (список плагинов) или одиночный `notcode-plugin.json`.
- **Свой домен (HTTPS):** укажите прямой URL к JSON-индексу, например `https://plugins.example.com/registry.json`. Поддерживается только публичный `https://` (локальные и приватные IP заблокированы).
- **Формат `registry.json`:**

```json
{
  "name": "My Team Registry",
  "version": "1",
  "plugins": [
    {
      "id": "team.helper",
      "name": "Team Helper",
      "version": "1.0.0",
      "publisher": "My Team",
      "description": "Командные скиллы и тема",
      "source": "notcode",
      "compatibility": "full",
      "contributes": { }
    }
  ]
}
```

## Как опубликовать плагин в общий каталог

1. **Через API (подходит разработчикам и ИИ-агентам):**
   ```bash
   curl -X POST https://api.notcodeai.site/api/marketplace/publish \
     -H "Content-Type: application/json" \
     -d @notcode-plugin.json
   ```
   Официальные префиксы (`notcode.`, `anthropic.`, `microsoft.`, `mcp.`) зарезервированы — используйте свой префикс, например `ivan.my-plugin`.
2. **Через Pull Request** в этот репозиторий: добавьте папку в `examples/` и запись в `registry.json`.

## Рекомендации плагинов ИИ-агентом

ИИ-агенты в NotCode умеют советовать подходящие плагины прямо под ответом — в виде полупрозрачной серой плашки с иконкой, названием, описанием и кнопкой **«Установить»**:

- Через инструмент `suggest_plugin(id, name, description, icon, source, version, reason)`
- Либо с помощью fenced-блока ```` ```notcode-plugin ```` с JSON-объектом плагина.

## Документация

- Веб-страница: https://notcodeai.site/plugins.html
- Руководство для ИИ-агентов: [AGENTS.md](./AGENTS.md) и [docs/ai-agents.md](./docs/ai-agents.md)
- JSON Schema: [schema/notcode-plugin.schema.json](./schema/notcode-plugin.schema.json)
- Примеры плагинов: [examples/](./examples/)

## Лицензия

MIT

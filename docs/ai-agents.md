# Документация для ИИ-агентов: разработка и публикация плагинов NotCode

Этот документ предназначен для автономных ИИ-агентов (включая встроенный агент NotCode, Claude Code, Codex, Cursor, OpenCode), которые создают или публикуют плагины для NotCode.

## 1. Архитектура плагинов

Плагин NotCode — декларативный JSON-манифест `notcode-plugin.json`, который работает одновременно на **Windows Desktop (Tauri + React)** и **Android (Jetpack Compose)**.

### Поля верхнего уровня

| Поле | Тип | Обязательно | Описание |
| --- | --- | --- | --- |
| `id` | `string` | да | Уникальный ID формата `author.plugin-name` (3–80 символов) |
| `name` | `string` | да | Человекочитаемое название |
| `version` | `string` | да | Семантическая версия (`1.0.0`) |
| `publisher` | `string` | да | Автор или организация |
| `description` | `string` | да | Короткое описание (1–2 предложения) |
| `icon` / `icon_url` | `string` | нет | `https://...` или `data:image/svg+xml;charset=utf-8,...` |
| `source` | `string` | нет | `notcode`, `claude`, `codex`, `opencode`, `cursor`, `vscode`, `mcp` |
| `compatibility` | `string` | нет | `full`, `theme`, `skills`, `mcp`, `partial`, `metadata` |
| `categories` | `string[]` | нет | До 5 категорий (`Темы`, `Интерфейс`, `ИИ-агенты`, `Git и VCS`, `MCP серверы`, ...) |
| `license` | `string` | нет | Например `MIT`, `Apache-2.0` |
| `repository` | `string` | нет | HTTPS-ссылка на репозиторий |
| `homepage` | `string` | нет | HTTPS-ссылка на сайт или документацию |
| `issues` | `string` | нет | HTTPS-ссылка на багтрекер |
| `readme_md` | `string` | нет | Markdown для вкладки «Подробности» |
| `features_md` | `string` | нет | Markdown для вкладки «Возможности» |
| `changelog_md` | `string` | нет | Markdown для вкладки «Изменения» |
| `contributes` | `object` | да | Вклады в интерфейс, команды, скиллы и MCP |

## 2. Как менять интерфейс NotCode

1. **Цветовая тема (`contributes.theme`):**
   ```json
   "theme": {
     "name": "My Theme",
     "base": "dark",
     "colors": {
       "background": "#14181C",
       "sidebar": "#101317",
       "surface": "#1D2228",
       "divider": "#343B42",
       "text": "#E6EDF3",
       "muted": "#8B949E",
       "accent": "#43EC99",
       "onAccent": "#04140B"
     }
   }
   ```
   Эти токены применяются к обоим клиентам (Desktop и Android).

2. **Кастомный CSS на Desktop (`contributes.css`):**
   Разрешены обычные CSS-правила без `<script>`, `</style>`, `@import`, `javascript:`, `expression()`. Ограничение длины — 12 000 символов.

3. **UI-подсказки и карточки (`contributes.ui`):**
   ```json
   "ui": {
     "welcomeHint": "Команда /audit доступна",
     "cards": [
       { "title": "Аудит", "body": "Проверить изменения на уязвимости", "actionCommand": "/audit" }
     ]
   }
   ```

## 3. Конвертация плагинов из других IDE

- **Claude Code (`SKILL.md`, `CLAUDE.md`):** перенеси текст инструкций в `contributes.skills[].body`, а быстрые действия в `contributes.commands[]`.
- **Codex (`AGENTS.md`) / Cursor (`.cursorrules`):** аналогично перенеси в `contributes.skills[]`.
- **MCP (`mcp.json`):** перенеси серверы в `contributes.mcp[]` (`name`, `transport`, `command`, `args`, `url`).
- **VS Code / Open VSX (`package.json` + theme JSON):** отобрази `colors` из темы в `contributes.theme.colors`, метаданные репозитория в верхние поля, а полезные сценарии в `commands`/`skills`.

## 4. API каталога NotCode Marketplace

- Список и поиск: `GET https://api.notcodeai.site/api/marketplace/plugins?q=&source=&category=&sort=&include_openvsx=1`
- Детали плагина: `GET https://api.notcodeai.site/api/marketplace/plugins/{id}`
- Репозитории: `GET/POST https://api.notcodeai.site/api/marketplace/repos`
- Синхронизация: `POST https://api.notcodeai.site/api/marketplace/repos/sync`
- Живой поиск Open VSX: `GET https://api.notcodeai.site/api/marketplace/openvsx?q=dracula`
- Публикация плагина: `POST https://api.notcodeai.site/api/marketplace/publish`

## 5. Безопасность

- Никогда не включай API-ключи, токены, пароли или приватные URL в манифест, README или примеры.
- Не запрашивай отправку пользовательских файлов на внешние серверы без явного согласия.
- Все внешние ссылки и репозитории обязаны использовать `https://` и публичные домены.

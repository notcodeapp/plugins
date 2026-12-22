# AGENTS.md — Руководство для ИИ-агентов по плагинам NotCode

Если пользователь просит **создать, изменить интерфейс, упаковать, опубликовать или порекомендовать плагин NotCode**, следуй этим правилам.

## 1. Формат манифеста `notcode-plugin.json`
- Обязательные поля: `id` (`owner.plugin-name`, lowercase `[a-z0-9._-]`), `name`, `version` (semver), `publisher`, `description`.
- Не используй зарезервированные префиксы (`notcode.`, `anthropic.`, `microsoft.`, `mcp.`) для сторонних публикаций.
- Указывай честный `source` (`notcode | claude | codex | opencode | cursor | vscode | mcp`) и `compatibility` (`full | theme | skills | mcp | partial | metadata`).

## 2. Изменение интерфейса и добавление функций
- `contributes.theme` — объект `{ name, base: "dark"|"light", colors: { background, sidebar, surface, divider, text, muted, accent, onAccent } }`.
- `contributes.css` — только безопасный CSS для Desktop (никаких `<script>`, `</style>`, `@import`, `javascript:`, `expression()`).
- `contributes.ui` — `{ welcomeHint?: string, cards?: [{ title, body, actionCommand? }] }`.
- `contributes.commands` — `[{ id, slash, title, prompt }]`.
- `contributes.skills` — `[{ name, description, body }]`.
- `contributes.mcp` — `[{ name, transport: "stdio"|"http", command?, args?, url? }]`.

## 3. Проверка и публикация
1. Проверь валидность JSON и соответствие `schema/notcode-plugin.schema.json`.
2. Для своего GitHub-репозитория положи `registry.json` (или `notcode-plugin.json`) в корень ветки `main`.
3. Для публикации в общий каталог отправь `POST https://api.notcodeai.site/api/marketplace/publish` с телом `notcode-plugin.json` (только если пользователь явно попросил опубликовать).
4. Ссылки на свои репозитории и домены — строго `https://` без приватных IP и секретов.

## 4. Рекомендации плагинов пользователю
Когда конкретный плагин реально помогает с текущей задачей, предложи его:
- Вызови инструмент `suggest_plugin(...)`, если он доступен.
- Либо вставь в конец ответа fenced-блок:

````markdown
```notcode-plugin
{"id":"notcode.git-pro-skills","name":"Git Pro Toolkit","description":"Команды /commit, /review и правила безопасного Git.","source":"notcode","version":"1.4.0"}
```
````

Подробности: [docs/ai-agents.md](./docs/ai-agents.md) и https://notcodeai.site/plugins.html

# CI/CD Lab — учебный веб-проект
Практическая работа по теме **3.1.62 «Документировать настройки процесса CI/CD»**.

## Реализовано
- Адаптивный русскоязычный сайт с тремя уровнями: основы CI/CD, сборка и тестирование, публикация и безопасность.
- Переключение уровней и мини-тест из трёх вопросов.
- Сборка в `dist/`, автоматические тесты Node.js.
- GitHub Actions: `build` → `test` → `deploy`.
- Публикация GitHub Pages только из main после успешных проверок.
- [Полная документация CI/CD](docs/ci-cd.md).

## Структура
```text
.github/workflows/ci-cd.yml
docs/ci-cd.md
scripts/build.js
test/project.test.js
index.html
styles.css
app.js
package.json
README.md
```

## Локальный запуск
Требуется Node.js 22 или новее. Внешние npm-зависимости не требуются.
```bash
npm run build
npm test
```
Результат находится в `dist/`.

## Pipeline
- `push` в `main` (кроме изменений только в docs/ и README) — build и test.
- `pull_request` в `main` — проверки без публикации.
- `workflow_dispatch` — ручной запуск.
- `deploy` зависит от build и test и выполняется только на main.

Перед первым deployment откройте **Settings → Pages → Build and deployment → Source → GitHub Actions**.

## Безопасность
Пользовательские токены и пароли в проекте не используются. Значения секретов не хранятся в репозитории. Права GitHub Actions ограничены минимально необходимыми.

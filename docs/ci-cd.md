# Документация CI/CD учебного веб-проекта
> Тема 3.1.62. Документировать настройки процесса CI/CD. Документ сверяется с фактическим workflow `.github/workflows/ci-cd.yml`.

## 1. Назначение
CI/CD Lab — статический учебный веб-сайт с тремя уровнями обучения, интерактивным переключением разделов и мини-тестом. Pipeline собирает сайт, запускает автоматические тесты и публикует проверенный артефакт в GitHub Pages.

## 2. Расположение файлов
- Workflow: `.github/workflows/ci-cd.yml`
- Входная страница: `index.html`; стили: `styles.css`; логика: `app.js`
- Сборка: `scripts/build.js`; тесты: `test/project.test.js`
- Артефакт: `dist/`; документация: `docs/ci-cd.md`

## 3. Триггеры и ветки
| Событие | Условие | Результат |
|---|---|---|
| push | Ветка main; кроме изменений только в docs/** и README.md | Build и test, затем deploy |
| pull_request | Целевая ветка main | Build и test; deploy запрещён |
| workflow_dispatch | Ручной запуск выбранной ref | Build и test; deploy только для main |
Фильтр paths-ignore применяется к push. Pull request проверяется независимо от этого фильтра.

## 4. Среда выполнения
- Runner: ubuntu-latest.
- Node.js: 22 через actions/setup-node@v4.
- Сторонние npm-зависимости не нужны: используются встроенные модули Node.js.
- Исходный код получает actions/checkout@v4.

## 5. Этапы pipeline
### Job build — Build website
Checkout получает код; Set up Node.js устанавливает Node 22; `npm run build` проверяет входные файлы и ссылки на ресурсы, создаёт dist; actions/upload-pages-artifact@v3 сохраняет dist как артефакт. Ожидаемый выход — index.html, styles.css и app.js в Pages artifact.

### Job test — Run automated tests
Checkout и Node 22; команда `npm test` запускает встроенный Node.js test runner. Проверяются язык HTML и viewport, подключение CSS/JS, три уровня, успешное создание dist и наличие обязательных разделов документации.

### Job deploy — Deploy to GitHub Pages
Запускается после успешных build и test через `needs: [build, test]`. Условие: событие не pull_request, ref — refs/heads/main. Артефакт публикуется через actions/deploy-pages@v4. Pull request не публикует сайт.

## 6. Переменные и секреты
| Имя | Тип | Назначение |
|---|---|---|
| github.ref | Контекст GitHub | Проверка ветки публикации |
| github.event_name | Контекст GitHub | Проверка типа события |
| steps.deployment.outputs.page_url | Output шага | URL сайта после публикации |
Пользовательские repository variables и secrets сейчас не требуются. Значения секретов не записываются в файлы и логи. Встроенный токен GitHub Actions используется в пределах permissions.

## 7. Права доступа
На уровне workflow задано `contents: read`. Для deploy выданы минимальные права: `pages: write` для публикации и `id-token: write` для OIDC-аутентификации Pages. Не добавляйте write-all без необходимости. Не помещайте credentials в исходный код.

## 8. Запуск и проверка
1. Откройте вкладку Actions репозитория.
2. Выберите CI/CD — build, test and deploy.
3. Нажмите Run workflow для ручного запуска и выберите ветку.
4. Откройте workflow run и проверьте jobs Build website и Run automated tests.
5. Для main проверьте Deploy to GitHub Pages и environment github-pages.
6. Откройте URL опубликованного сайта, проверьте навигацию, три уровня и мини-тест.
Локально при Node.js 22 выполните:
```bash
npm run build
npm test
```
Результат сборки находится в dist/.

## 9. Первоначальная настройка GitHub Pages
Откройте Settings → Pages → Build and deployment → Source и выберите GitHub Actions. Без первоначального разрешения Pages deployment может завершиться ошибкой. После настройки отправьте commit в main или выполните ручной запуск на main.

## 10. Диагностика и восстановление
1. Actions → нужный workflow run → failed job → logs.
2. Найдите первый шаг с ошибкой; проверьте ветку, наличие файлов, версию Node.js и команду.
3. Исправьте проблему, локально выполните npm run build и npm test.
4. Сохраните исправление отдельным commit и отправьте его в репозиторий.
5. Повторно проверьте новый run.
Типовые проблемы: Build failed — отсутствует обязательный файл или ссылка CSS/JS; Test failed — assertion сообщает о несоответствии; Deploy skipped — ожидаемо для pull_request и не-main веток; Deploy failed — проверьте Settings → Pages и permissions. Если сайт не обновился, проверьте последний успешный deployment и URL, обновите страницу без кеша. Не публикуйте токены в логах.

## 11. Concurrency и безопасность
В текущем workflow публикация ограничена main и зависит от двух успешных jobs. Не запускайте параллельные ручные публикации при проверке предыдущего deployment. Секреты не используются; при добавлении внешнего сервера создайте secret в Settings → Secrets and variables → Actions, документируйте только имя и назначение.

## 12. Ответственные и актуализация
Владелец: обучающийся / сопровождающий преподаватель. Дата актуализации: 05.12.2026. Версия: 1.0. После изменения событий, веток, команд, Node.js, permissions, окружения или публикации обновите документ, сверив его с YAML. Проверяйте ссылки и повторяйте pipeline.

## 13. Контрольный список по лекции
- [x] Назначение и расположение workflow.
- [x] Триггеры, ветки и фильтры.
- [x] Jobs, шаги, команды и зависимости.
- [x] Среда выполнения и версия Node.js.
- [x] Переменные и секреты без значений.
- [x] Permissions и доступы.
- [x] Публикация, артефакт и проверка URL.
- [x] Диагностика, восстановление и актуализация.

## 14. Источники
- [Workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)
- [Variables](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-variables)
- [Secrets](https://docs.github.com/en/actions/concepts/security/secrets)
- [Monitor workflows](https://docs.github.com/en/actions/how-tos/monitor-workflows)
# Публикация документации (GitHub Pages)

Пользовательская документация StudyCards публикуется на GitHub Pages автоматически
из папки `docs/` репозитория [assdffw/project](https://github.com/assdffw/project).

## Сайт документации

**https://assdffw.github.io/project/**

## Страницы документации

| Файл | Назначение |
|---|---|
| [docs/index.md](https://github.com/assdffw/project/blob/main/docs/index.md) | Что делает продукт, для кого он, ссылки на разделы |
| [docs/quick-start.md](https://github.com/assdffw/project/blob/main/docs/quick-start.md) | Как открыть приложение и выполнить первый сценарий |
| [docs/user-guide.md](https://github.com/assdffw/project/blob/main/docs/user-guide.md) | Основные сценарии: наборы, карточки, повторение, перемешивание, сохранение |
| [docs/faq.md](https://github.com/assdffw/project/blob/main/docs/faq.md) | Типичные проблемы и их решения |

Все страницы связаны относительными ссылками, точка входа — `docs/index.md`.

## Workflow публикации

Файл [`.github/workflows/pages.yml`](https://github.com/assdffw/project/blob/main/.github/workflows/pages.yml):

- **Триггеры:** `push` в ветку `main` и ручной `workflow_dispatch`.
- **Права:** `contents: read`, `pages: write`, `id-token: write`.
- **Concurrency:** группа `pages`, `cancel-in-progress: false` — два деплоя не идут одновременно.
- **Job `build`:** checkout → `configure-pages` → `jekyll-build-pages` (из `./docs` в `./_site`) → `upload-pages-artifact`.
- **Job `deploy`:** окружение `github-pages`, действие `deploy-pages`; адрес сайта берётся из `steps.deployment.outputs.page_url`.

## Зелёный прогон

[Успешный запуск workflow](https://github.com/assdffw/project/actions/runs/50190177112) — коммит `01a94ef`
(«Добавить раздел с оглавлением на главную страницу документации»), оба job завершены успешно.

Этот же коммит подтверждает автообновление: после правки `docs/index.md` и пуша в `main`
workflow запустился сам, а на сайте появился новый раздел «Разделы документации».

## Граница между docs/ и Wiki

- `docs/` — только пользовательская документация: как пользоваться продуктом.
- Wiki — внутренние артефакты проекта: [Requirements](Requirements), [Architecture](Architecture),
  [WBS](WBS), [Estimation](Estimation), [Budget](Budget).

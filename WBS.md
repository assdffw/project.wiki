# Структурная декомпозиция и бэклог (WBS)

Декомпозиция StudyCards выполнена по функционально-архитектурному принципу: продукт делится на MVP и развитие после MVP, затем — на функциональные блоки, затем — на рабочие пакеты (элементы бэклога). Глубина декомпозиции — три уровня.

## 1. Дерево работ

- **1. MVP StudyCards**
  - **1.1 Наборы карточек**
    - 1.1.1 Главная страница и создание набора
    - 1.1.2 Переименование набора
    - 1.1.3 Удаление набора
  - **1.2 Карточки**
    - 1.2.1 Добавление карточки
    - 1.2.2 Просмотр карточек набора
    - 1.2.3 Редактирование карточки
    - 1.2.4 Удаление карточки
  - **1.3 Режим повторения**
    - 1.3.1 Запуск повторения и показ ответа
    - 1.3.2 Перемешивание карточек
    - 1.3.3 Отметка результата повторения
  - **1.4 Данные**
    - 1.4.1 Автосохранение в localStorage
    - 1.4.2 Загрузка и валидация данных при старте
  - **1.5 Качество и документация**
    - 1.5.1 Ручные тест-сценарии
    - 1.5.2 Документация (README и Wiki)
- **2. Развитие после MVP**
  - 2.1 Синхронизация с сервером и аккаунты
  - 2.2 Экспорт и импорт наборов
  - 2.3 Статистика повторений

## 2. Основания декомпозиции

- функциональные блоки продукта: наборы, карточки, повторение;
- архитектурный элемент: хранение данных;
- этапы качества: тестирование и документация;
- релизы: MVP и развитие после MVP.

## 3. Приоритизация MoSCoW

| Элемент WBS | Приоритет | Задача |
|---|---|---|
| 1.1.1 Главная страница и создание набора | Must have | [#2](https://github.com/assdffw/project/issues/2) |
| 1.1.2 Переименование набора | Could have | [#3](https://github.com/assdffw/project/issues/3) |
| 1.1.3 Удаление набора | Should have | [#4](https://github.com/assdffw/project/issues/4) |
| 1.2.1 Добавление карточки | Must have | [#5](https://github.com/assdffw/project/issues/5) |
| 1.2.2 Просмотр карточек набора | Must have | [#6](https://github.com/assdffw/project/issues/6) |
| 1.2.3 Редактирование карточки | Should have | [#7](https://github.com/assdffw/project/issues/7) |
| 1.2.4 Удаление карточки | Should have | [#8](https://github.com/assdffw/project/issues/8) |
| 1.3.1 Запуск повторения и показ ответа | Must have | [#9](https://github.com/assdffw/project/issues/9) |
| 1.3.2 Перемешивание карточек | Could have | [#10](https://github.com/assdffw/project/issues/10) |
| 1.3.3 Отметка результата повторения | Could have | [#11](https://github.com/assdffw/project/issues/11) |
| 1.4.1 Автосохранение в localStorage | Must have | [#12](https://github.com/assdffw/project/issues/12) |
| 1.4.2 Загрузка и валидация данных при старте | Should have | [#13](https://github.com/assdffw/project/issues/13) |
| 1.5.1 Ручные тест-сценарии | Must have | [#14](https://github.com/assdffw/project/issues/14) |
| 1.5.2 Документация (README и Wiki) | Should have | [#15](https://github.com/assdffw/project/issues/15) |
| 2.1 Синхронизация с сервером и аккаунты | Won't have (в MVP) | [#16](https://github.com/assdffw/project/issues/16) |
| 2.2 Экспорт и импорт наборов | Won't have (в MVP) | [#17](https://github.com/assdffw/project/issues/17) |
| 2.3 Статистика повторений | Won't have (в MVP) | [#18](https://github.com/assdffw/project/issues/18) |

## 4. Лейблы бэклога

- **Приоритет (MoSCoW):** `must`, `should`, `could`, `wont`.
- **Основание декомпозиции:** `frontend` (интерфейс), `data` (хранение данных), `testing` (проверка), `docs` (документация).

Все задачи бэклога созданы в GitHub Issues и промаркированы соответствующими лейблами; при создании задача автоматически попадает на Kanban-доску в колонку `Todo` (см. [Development](Development)).

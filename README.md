# JSONPlaceholder API Tests

Небольшой проект с автоматизированными тестами для публичного API [JSONPlaceholder](https://jsonplaceholder.typicode.com), написанными на Python с использованием `pytest` и `requests`.

## 📋 Описание

Проект содержит набор тестов, проверяющих базовые CRUD-операции над ресурсом `users`:

- **GET** — получение пользователя и проверка структуры/значений ответа
- **POST** — создание нового пользователя и проверка ответа
- **PUT** — обновление пользователя и проверка применённых изменений

Тесты также проверяют вложенные структуры (например, `address` с полями `street`, `city`, `zipcode`, `geo`) и корректность типов данных.


## ⚙️ Требования

- Python 3.9+
- Зависимости из `requirements.txt`:
  - `pytest`
  - `requests`

## 🚀 Установка и запуск

### 1. Клонирование репозитория

```bash
git clone https://github.com/miro-afk/autotest.git
cd autotest
```

### 2. Установка зависимостей
```bash
pip install -r requirements.txt\
```

### Запуск тестов
Через pytest:

```bash
python -m pytest test.py -v
```
Или напрямую через Python:

```bash
python test.py
```
## 🔄 CI/CD
Проект настроен на автоматический запуск тестов через GitHub Actions (файл run-tests.yaml).

### Триггеры:

`push` в ветки `main` / `master`

`pull_request` в ветки `main` / `master`

### Workflow выполняет:

Checkout кода

Установку Python 3.9

Установку зависимостей

Запуск `pytest`

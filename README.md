# РобоКаталог

Веб-приложение на Django — каталог статей и новостей о робототехнике.

## Требования

- [Docker](https://docs.docker.com/get-docker/) и [Docker Compose](https://docs.docker.com/compose/install/) установлены на сервере
- Свободные порты: **80** (nginx), **5432** (PostgreSQL внутри контейнера)

## Быстрый старт

### 1. Клонировать репозиторий

```bash
git clone <url-репозитория> robocatalog
cd robocatalog
```

### 2. Создать файл переменных окружения

```bash
cp .env.example .env
```

Отредактируйте `.env` — обязательно задайте свои значения:

```env
POSTGRES_DB=robocatalog
POSTGRES_USER=robocatalog
POSTGRES_PASSWORD=ваш_надёжный_пароль
SECRET_KEY=ваш_секретный_ключ
DJANGO_SETTINGS_MODULE=robocatalog.settings.dev
ALLOWED_HOSTS=localhost,127.0.0.1,ваш_домен
```

> Для генерации SECRET_KEY можно использовать:
> ```bash
> python3 -c "from secrets import token_urlsafe; print(token_urlsafe(50))"
> ```

### 3. Собрать и запустить контейнеры

```bash
docker compose up -d --build
```

Будут запущены 3 контейнера:
- **db** — PostgreSQL 17
- **web** — Django + Gunicorn
- **nginx** — Nginx (проксирует запросы, раздаёт статику)

При первом запуске автоматически выполняются миграции БД и сборка статических файлов.

### 4. Создать суперпользователя (администратора)

```bash
docker compose exec web python manage.py createsuperuser
```

Введите имя пользователя, email и пароль по запросу.

### 5. Открыть сайт

- **Сайт:** http://localhost/
- **Админка:** http://localhost/admin/

## Наполнение контентом

Весь контент добавляется через **админ-панель** (`/admin/`):

| Раздел | Что добавлять |
|--------|---------------|
| **Новости** | Новости о разработках в робототехнике (отображаются на главной) |
| **Статьи** | Статьи каталога (сначала создайте категории) |
| **Категории** | Категории для статей (поддерживают вложенность) |
| **Наша команда** | Карточки участников команды с фото и описанием |

> Не забудьте отметить галочку «Опубликовано» у новостей и статей, чтобы они появились на сайте.

## Структура страниц

| URL | Описание | Доступ |
|-----|----------|--------|
| `/` | Главная страница с новостями | Все |
| `/articles/` | Каталог статей с пагинацией и хлебными крошками | Все |
| `/articles/<slug>/` | Полный текст статьи | Только авторизованные |
| `/team/` | Страница «Наша команда» | Все |
| `/accounts/register/` | Регистрация | Гости |
| `/accounts/login/` | Вход | Гости |
| `/accounts/dashboard/` | Личный кабинет | Авторизованные |
| `/admin/` | Админ-панель | Администраторы |

## Полезные команды

```bash
# Просмотр логов
docker compose logs -f

# Логи конкретного сервиса
docker compose logs -f web

# Перезапуск
docker compose restart

# Остановка
docker compose down

# Остановка с удалением данных БД
docker compose down -v

# Зайти в shell Django
docker compose exec web python manage.py shell

# Создать миграции после изменения моделей
docker compose exec web python manage.py makemigrations

# Применить миграции
docker compose exec web python manage.py migrate
```

## Продакшен

Для развёртывания на боевом сервере:

1. В `.env` установите:
   ```env
   DJANGO_SETTINGS_MODULE=robocatalog.settings.prod
   SECRET_KEY=сгенерированный_надёжный_ключ
   ALLOWED_HOSTS=ваш-домен.ru
   POSTGRES_PASSWORD=надёжный_пароль
   ```

2. Настройте SSL (например, через Certbot + Nginx) — добавьте конфигурацию в `nginx/nginx.conf`.

3. Пересоберите и запустите:
   ```bash
   docker compose up -d --build
   ```

## Технологии

- Python 3.12 / Django 6
- PostgreSQL 17
- Gunicorn
- Nginx
- Docker / Docker Compose
- Bootstrap 5

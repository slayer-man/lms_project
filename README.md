# Платформа онлайн-обучения (LMS) на Django REST Framework

Бэкенд-приложение для управления учебными курсами, уроками и профилями пользователей, разработанное на Django и Django REST Framework.

## Реализованная функциональность

* **Приложение пользователей (`users`):**
  * Кастомная модель `User` с авторизацией по `email` (`USERNAME_FIELD = 'email'`) и дополнительными полями: `phone`, `city`, `avatar`.
  * Эндпоинт просмотра и редактирования профиля пользователя на базе `RetrieveUpdateAPIView` (`/users/<int:pk>/`).
* **Приложение учебных материалов (`materials`):**
  * Модели `Course` (название, превью, описание) и `Lesson` (название, описание, превью, ссылка на видео, связь с курсом через `ForeignKey`).
  * Полный CRUD для курсов на основе `ModelViewSet` (`/courses/`).
  * Полный CRUD для уроков на основе `Generic`-классов (`/lessons/`, `/lessons/create/`, `/lessons/<int:pk>/`, `/lessons/<int:pk>/update/`, `/lessons/<int:pk>/delete/`).

## Стек технологий
* Python 3.15, Django 6.1, Django REST Framework, PostgreSQL, Pillow.

## Установка и запуск

1. **Клонируйте репозиторий и перейдите в папку проекта:**
   ```bash
   git clone https://github.com/slayer-man/lms_project.git
   cd lms_project
   ```

2. **Создайте и активируйте виртуальное окружение, установите зависимости:**
   ```bash
   python -m venv .venv
   .venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. **Создайте файл `.env` на основе `.env.example`:**
   ```env
   SECRET_KEY=ваш_секретный_ключ
   DEBUG=True

   DB_NAME=lms_db
   DB_USER=postgres
   DB_PASSWORD=ваш_пароль
   DB_HOST=localhost
   DB_PORT=5432
   ```

4. **Примените миграции и запустите сервер:**
   ```bash
   python manage.py migrate
   python manage.py createsuperuser
   python manage.py runserver
   ```

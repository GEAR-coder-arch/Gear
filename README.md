# Gear Platform - v1

Веб-платформа с базовой аутентификацией и структурой сайта.

## Структура проекта

```
gear/
├── backend/          # Django REST API
└── frontend/         # Next.js React приложение
```

## Технологии

### Backend
- Django 4.2.7
- Django REST Framework
- PostgreSQL/SQLite (по умолчанию SQLite для разработки)
- Django CORS Headers
- Pillow (для работы с изображениями)

### Frontend
- Next.js 14
- React 18
- TypeScript
- Tailwind CSS
- Framer Motion (для анимаций)

## Установка и запуск

### Предварительные требования

- Python 3.8+
- Node.js 18+
- npm или yarn

### Backend

1. Перейдите в директорию backend:
```bash
cd backend
```

2. Создайте виртуальное окружение:
```bash
python -m venv venv
source venv/bin/activate  # На Windows: venv\Scripts\activate
```

3. Установите зависимости:
```bash
pip install -r requirements.txt
```

4. Создайте файл `.env` (опционально, для кастомизации настроек):
```bash
# На Linux/Mac
cp .env.example .env

# На Windows
copy .env.example .env
```

5. Выполните миграции:
```bash
python manage.py makemigrations
python manage.py migrate
```

6. Создайте суперпользователя (опционально, для доступа к админ-панели):
```bash
python manage.py createsuperuser
```

7. Создайте директорию для медиафайлов:
```bash
mkdir -p media/avatars
```

8. Запустите сервер разработки:
```bash
python manage.py runserver
```

Backend будет доступен по адресу: http://localhost:8000

**Админ-панель**: http://localhost:8000/admin/

### Frontend

1. Перейдите в директорию frontend:
```bash
cd frontend
```

2. Установите зависимости:
```bash
npm install
```

3. Создайте файл `.env.local` (опционально, если нужно изменить URL API):
```bash
# Создайте файл .env.local и добавьте:
NEXT_PUBLIC_API_URL=http://localhost:8000/api
```

4. Запустите сервер разработки:
```bash
npm run dev
```

Frontend будет доступен по адресу: http://localhost:3000

### Быстрый старт

1. Запустите backend в одном терминале:
```bash
cd backend
source venv/bin/activate  # или venv\Scripts\activate на Windows
python manage.py runserver
```

2. Запустите frontend в другом терминале:
```bash
cd frontend
npm run dev
```

3. Откройте браузер: http://localhost:3000

## Функциональность v1

### Аутентификация
- ✅ Регистрация по номеру телефона с SMS-верификацией
- ✅ Вход по паролю или SMS-коду
- ✅ Загрузка аватара при регистрации
- ✅ Восстановление пароля (заглушка)

### Модели данных
- ✅ CustomUser (расширенная модель пользователя)
  - Номер телефона (уникальный)
  - Аватар
  - Очки (total_points)
  - Уровень (level)
- ✅ UserProfile (дополнительная информация)
  - Биография
  - Местоположение
  - Дата регистрации

### Навигация
- ✅ Верхняя панель: гамбургер-меню, логотип, название "Gear"
- ✅ Нижняя навигация (mobile) / боковая панель (desktop)
- ✅ 5 основных разделов:
  - 🏠 Главная
  - 📊 Статистика
  - 📢 События
  - 💬 Чат
  - 👤 Профиль

### Статические страницы
- ✅ Как это работает
- ✅ О проекте
- ✅ Для партнеров
- ✅ Поддержка / FAQ
- ✅ Политика конфиденциальности

### Дизайн
- ✅ Основной цвет: #4CAF50
- ✅ Шрифты: Inter / Roboto
- ✅ Loader при авторизации
- ✅ Состояния кнопок и форм
- ✅ Адаптивный дизайн (desktop + mobile)

## API Endpoints

### Аутентификация
- `POST /api/auth/send-sms/` - Отправка SMS-кода
- `POST /api/auth/verify-sms/` - Проверка SMS-кода
- `POST /api/auth/register/` - Регистрация пользователя
- `POST /api/auth/login/` - Вход в систему
- `POST /api/auth/logout/` - Выход из системы
- `GET /api/auth/me/` - Получение текущего пользователя

## Примечания

### SMS-верификация
В текущей версии SMS-коды генерируются и возвращаются в ответе API (для разработки). В продакшене необходимо интегрировать реальный SMS-сервис и удалить возврат кода из ответа.

### База данных
По умолчанию используется SQLite для простоты разработки. Для продакшена рекомендуется использовать PostgreSQL.

### Медиафайлы
Загруженные аватары сохраняются в `backend/media/avatars/`. Убедитесь, что директория существует и доступна для записи.

## Разработка

### Структура Frontend
```
frontend/
├── app/                    # Next.js App Router
│   ├── dashboard/         # Защищенные страницы
│   ├── login/             # Страница входа
│   ├── register/          # Страница регистрации
│   └── [static-pages]/    # Статические страницы
├── components/             # React компоненты
└── contexts/              # React Context (AuthContext)
```

### Структура Backend
```
backend/
├── gear_backend/          # Основные настройки Django
├── accounts/              # Приложение аутентификации
│   ├── models.py         # CustomUser, UserProfile
│   ├── views.py          # API endpoints
│   ├── serializers.py    # DRF serializers
│   └── urls.py           # URL routing
└── manage.py
```

## Следующие шаги (v2+)

- Реализация карты на главной странице
- Система событий
- Чат функциональность
- Статистика и аналитика
- Интеграция реального SMS-сервиса
- Система восстановления пароля
- Уведомления


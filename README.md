# MAX Church Media Chat Starter

Премиальный стартовый проект для MAX mini app медиа-служения церкви.

## Что внутри
- MAX mini app frontend на React + TypeScript + Vite
- backend на Node.js + Express + Socket.IO + Prisma
- поддержка текстовых сообщений
- подготовка под фото и видео вложения
- роли пользователей: admin / leader / member
- адаптировано под дальнейшее подключение PostgreSQL и object storage

## Быстрый старт

### 1. Установка зависимостей
```bash
npm install
```

### 2. Переменные окружения
Создай файлы:
- `apps/web/.env`
- `apps/server/.env`

Смотри шаблоны в:
- `apps/web/.env.example`
- `apps/server/.env.example`

### 3. Запуск backend
```bash
npm run dev:server
```

### 4. Запуск frontend
```bash
npm run dev:web
```

## Продакшен-логика
Для реального запуска внутри MAX:
1. залить frontend на HTTPS-хостинг
2. прописать URL mini app в настройках бота MAX
3. подключить PostgreSQL
4. подключить S3 storage для фото и видео
5. включить нормальную серверную проверку initData / JWT / прав

## Важно
Этот starter сделан как качественная основа под доработку.
В нём уже есть премиальная структура и UI, но для боевого продакшена нужно:
- серверная валидация initData из MAX
- хранение файлов в object storage
- лимиты на размер файлов
- белый список MIME-типов
- аудит действий админов
- push / уведомления по необходимости

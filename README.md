# Laravel 12 Docker Environment

Окружение для разработки и продакшена на базе Docker и Docker Compose.

## Требования
- Docker Desktop с WSL 2 (Windows)
- WSL 2 с Ubuntu

## Установка
1. Клонируйте репозиторий
2. Перейдите в папку проекта
3. Запустите окружение:

Для разработки:
  cd .deploy/dev
  docker compose up -d

Для продакшена:
  cd .deploy/prod
  docker compose up -d

4. Установите Laravel (если ещё не установлен):
  docker compose exec -u root php sh
  composer create-project laravel/laravel /var/www/html
  chown -R www-www-data /var/www/html
  exit
  docker compose down && docker compose up -d
  docker compose exec php php artisan key:generate

## Доступ
- Приложение: http://localhost
- phpMyAdmin (только в dev): http://localhost:8080
  Логин: laravel
  Пароль: secret (из .env)

## Структура
- laravel/ — код Laravel
- .deploy/dev/ — окружение разработки
- .deploy/prod/ — окружение продакшена
- .env — переменные окружения

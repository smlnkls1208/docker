FROM php:8.2-fpm-alpine

RUN apk add --no-cache \
    curl git unzip libzip-dev oniguruma-dev \
    freetype-dev libjpeg-turbo-dev libpng-dev \
    && docker-php-ext-install pdo_mysql zip mbstring gd

COPY --from=composer:2.7 /usr/bin/composer /usr/bin/composer

WORKDIR /var/www/html

# В продакшене не меняем права — всё в read-only
USER www-data

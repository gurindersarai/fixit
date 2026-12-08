# Base image: official PHP 8.5 with FPM (FastCGI Process Manager)
FROM php:8.5-fpm

# Install system libraries needed by PHP extensions
RUN apt-get update && apt-get install -y --no-install-recommends \
      git unzip libpq-dev libzip-dev \
    && rm -rf /var/lib/apt/lists/*

# Helper tool that installs PHP extensions reliably
COPY --from=ghcr.io/mlocati/php-extension-installer /usr/bin/install-php-extensions /usr/local/bin/
RUN install-php-extensions pdo_pgsql redis zip

# Composer (PHP package manager), copied from its official image
COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

WORKDIR /var/www/html

# Copy dependency files first so Docker can cache this layer
COPY composer.json composer.lock* ./
RUN composer install --no-interaction --no-scripts --no-autoloader

# Copy the rest of the code and finish the install
COPY . .
RUN composer dump-autoloader --optimize

EXPOSE 9000
CMD ["php-fpm"]
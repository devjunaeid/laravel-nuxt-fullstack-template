FROM composer:latest AS composer


FROM phpswoole/swoole:6.1-php8.4-dev

LABEL authors="devjunaeid"

RUN apt-get update && apt-get install -y \
    git \
    curl \
    unzip \
    zip \
    nano \
    libpq-dev \
    nodejs \
    npm \
    libpng-dev \
    libjpeg-dev \
    libfreetype6-dev \
    libwebp-dev \
    libavif-dev \
    libxpm-dev \
    libpq-dev \
    && rm -rf /var/lib/apt/lists/*


# GD drivers config
RUN docker-php-ext-configure gd \
    --with-freetype \
    --with-jpeg \
    --with-webp \
    --with-xpm \
    --with-avif

# Adding PHP Extension.
RUN docker-php-ext-install \
    pdo_pgsql \
    pgsql \
    pcntl \
    exif \
    gd

# Enabling PHP extension.
RUN docker-php-ext-enable exif gd

# Composer
COPY --from=composer /usr/bin/composer /usr/bin/composer

WORKDIR /var/www/html

EXPOSE 8000

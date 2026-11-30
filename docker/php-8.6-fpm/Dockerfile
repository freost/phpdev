FROM php:8.6-fpm-trixie

COPY --from=ghcr.io/php/pie:bin /pie /usr/local/bin/pie

RUN apt-get update \
    && apt-get install -y --no-install-recommends libtool unzip

# Install mbstring

RUN docker-php-ext-configure mbstring --disable-mbregex \
    && docker-php-ext-install mbstring

# Install PostgreSQL support

RUN apt-get update && apt-get install -y libpq-dev \
	&& docker-php-ext-install pdo_pgsql

# Install MySQL support

RUN docker-php-ext-install pdo_mysql

# Install GD support

RUN apt-get update && apt-get install -y libfreetype6-dev libjpeg62-turbo-dev libpng-dev libwebp-dev libavif-dev \
	&& docker-php-ext-configure gd --with-freetype --with-jpeg --with-webp --with-avif \
	&& docker-php-ext-install -j$(nproc) gd

# Install Imagick support

RUN apt-get update && apt-get install -y imagemagick libmagickwand-dev \
	&& pie install --no-interaction imagick/imagick:dev-master

# Install Vips support

RUN apt-get update && apt-get install -y --no-install-recommends libvips42t64

# Install EXIF support

RUN docker-php-ext-install exif

# Install Xdebug

RUN pie install --no-interaction xdebug/xdebug:3.6.0alpha1

# Install pcntl

RUN docker-php-ext-install pcntl

# Install MongoDB

RUN apt-get update && apt-get install -y libssl-dev \
	&& pie install --no-interaction mongodb/mongodb-extension --with-mongodb-ssl=openssl

# Install APCu

RUN pie install --no-interaction "apcu/apcu:dev-master#fb2c942552a3f5dab7f4dea4afb5cf0831222c57"

# Install FFI

RUN apt-get update && apt-get install -y libffi-dev \
	&& docker-php-ext-install ffi

# Install libexempi

RUN apt-get update && apt-get install -y exempi

# Clean up

RUN apt-get purge -y --auto-remove libtool unzip \
    && rm -rf /var/lib/apt/lists/*

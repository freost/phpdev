FROM php:8.5-fpm

# Install PDO

RUN docker-php-ext-install pdo

# Install PosgreSQL support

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
	&& pecl install imagick \
	&& docker-php-ext-enable imagick

# Install Vips support

RUN apt-get update && apt-get install -y --no-install-recommends libvips42t64

# Install exif support

RUN docker-php-ext-install exif

# Install xdebug

RUN pecl install xdebug \
	&& docker-php-ext-enable xdebug

# Install pcntl

RUN docker-php-ext-configure pcntl --enable-pcntl \
	&& docker-php-ext-install pcntl

# Configure pecl

RUN pecl config-set php_ini "${PHP_INI_DIR}/php.ini"

# Install MongoDB

RUN apt-get update && apt install -y libssl-dev \
	&& pecl install --configureoptions='enable-ssl="yes"' mongodb \
	&& echo "extension=mongodb.so" > "${PHP_INI_DIR}/conf.d/mongo.ini"

# Install APCu

RUN pecl install apcu \
	&& docker-php-ext-enable apcu

# Install FFI

RUN apt-get update && apt-get install -y libffi-dev \
	&& docker-php-ext-install ffi

# Install libexempi

RUN apt-get update && apt-get install -y exempi

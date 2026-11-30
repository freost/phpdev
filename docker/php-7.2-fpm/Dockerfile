FROM php:7.2-fpm

# Install OPcache support

RUN docker-php-ext-install opcache

# Install PosgreSQL support

RUN apt-get update && apt-get install -y libpq-dev \
	&& docker-php-ext-install pdo_pgsql

# Install MySQL support

RUN docker-php-ext-install pdo pdo_mysql

# Install GD support

RUN apt-get update && apt-get install -y libfreetype6-dev libjpeg62-turbo-dev libpng-dev \
	&& docker-php-ext-configure gd --with-freetype-dir=/usr/include/ --with-jpeg-dir=/usr/include/ \
	&& docker-php-ext-install -j$(nproc) gd

# Install exif support

RUN docker-php-ext-install exif

# Install xdebug

RUN pecl install xdebug \
	&& docker-php-ext-enable xdebug

# Install pcntl

RUN docker-php-ext-configure pcntl --enable-pcntl \
	&& docker-php-ext-install pcntl

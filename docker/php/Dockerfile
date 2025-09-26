FROM php:7.1.3-fpm

RUN apt-get install zlib1g-dev -y \
        supervisor \
        git zip \



RUN curl -sS https://getcomposer.org/installer | \
php -- --install-dir=/usr/bin/ --filename=composer

FROM php:8.6-fpm-bookworm AS base
LABEL maintainer="Mark Shust <mark@shust.com>"

ARG APP_ID=1000
RUN groupadd -g "$APP_ID" app \
  && useradd -g "$APP_ID" -u "$APP_ID" -d /var/www -s /bin/bash app

RUN mkdir -p /etc/nginx/html /var/www/html /sock \
  && chown -R app:app /etc/nginx /var/www /usr/local/etc/php/conf.d /sock

RUN curl -fsSL https://deb.nodesource.com/setup_24.x | bash -

RUN apt-get update && apt-get install -y \
    cron \
    default-mysql-client \
    git \
    gnupg \
    gzip \
    libbz2-dev \
    libfreetype6-dev \
    libicu-dev \
    libjpeg62-turbo-dev \
    libmagickwand-dev \
    libmcrypt-dev \
    libonig-dev \
    libpng-dev \
    libsodium-dev \
    libssh2-1-dev \
    libwebp-dev \
    libxslt1-dev \
    libzip-dev \
    lsof \
    mailutils \
    msmtp \
    nodejs \
    procps \
    rsync \
    strace \
    vim \
    zip \
    zlib1g-dev \
  && rm -rf /var/lib/apt/lists/*

RUN docker-php-ext-configure \
    gd --with-freetype --with-jpeg --with-webp \
  && docker-php-ext-install \
    bcmath \
    bz2 \
    calendar \
    exif \
    ftp \
    gd \
    gettext \
    intl \
    mbstring \
    mysqli \
    pcntl \
    pdo_mysql \
    soap \
    sockets \
    sodium \
    sysvmsg \
    sysvsem \
    sysvshm \
    xsl \
    zip

## PHP 8.6 images no longer ship PECL, so PECL extensions are installed with
## PIE (https://github.com/php/pie). swoole is omitted until a release supports
## PHP 8.6 (it is installed but not enabled in the other PHP images).
COPY --from=ghcr.io/php/pie:1.6.1-bin /pie /usr/bin/pie

RUN for ext in \
    phpredis/phpredis:6.4.0RC2 \
    pecl/ssh2:1.6.1; \
  do pie install --skip-enable-extension "$ext" || exit 1; done \
  && rm -rf /root/.pie /root/.cache

## imagick 3.8.1 does not compile on PHP 8.6 (XtOffsetOf was removed). The fix
## is on master (Imagick/imagick#795) but not yet released, so build from a
## pinned commit. Switch back to PIE (imagick/imagick) once 3.8.2+ is out.
RUN git clone https://github.com/Imagick/imagick.git /usr/src/imagick \
  && cd /usr/src/imagick \
  && git checkout 892c82d3 \
  && phpize \
  && ./configure \
  && make -j"$(nproc)" \
  && make install \
  && rm -rf /usr/src/imagick \
  && docker-php-ext-enable \
    imagick \
    redis \
    ssh2

## The official PHP 8.6 images are built thread-safe (ZTS), which needs the
## ZTS build of the Blackfire probe.
RUN version=$(php -r "echo PHP_MAJOR_VERSION.PHP_MINOR_VERSION, PHP_ZTS ? '-zts' : '';") \
    && architecture=$(uname -m) \
    && curl -A "Docker" -o /tmp/blackfire-probe.tar.gz -D - -L -s https://blackfire.io/api/v1/releases/probe/php/linux/$architecture/$version \
    && mkdir -p /tmp/blackfire \
    && tar zxpf /tmp/blackfire-probe.tar.gz -C /tmp/blackfire \
    && mv /tmp/blackfire/blackfire-*.so $(php -r "echo ini_get ('extension_dir');")/blackfire.so \
    && rm -rf /tmp/blackfire /tmp/blackfire-probe.tar.gz

## php-spx 0.4.x stops at PHP 8.5. PHP 8.6 support is on the unreleased v0.5
## branch, so build from a pinned commit until a 0.5 release is tagged.
## v0.5 compiles with -march=native unless CI=true, which ties the binary to
## the build machine's CPU (under QEMU it crashes real arm64 hosts with
## "Illegal instruction"), so build it portable.
RUN git clone --branch v0.5 https://github.com/NoiseByNorthwest/php-spx.git /usr/lib/php-spx \
    && cd /usr/lib/php-spx \
    && git checkout ef1155c0 \
    && phpize \
    && CI=true ./configure \
    && make \
    && make install

RUN curl -sS https://getcomposer.org/installer | \
  php -- --version=2.10.3 --install-dir=/usr/local/bin --filename=composer

COPY conf/blackfire.ini $PHP_INI_DIR/conf.d/blackfire.ini
COPY conf/spx.ini $PHP_INI_DIR/conf.d/spx.ini
COPY conf/msmtprc /etc/msmtprc
COPY conf/php.ini $PHP_INI_DIR
COPY conf/php-fpm.conf /usr/local/etc/
COPY conf/www.conf /usr/local/etc/php-fpm.d/

USER app:app
VOLUME /var/www
WORKDIR /var/www/html

FROM base AS xdebug
USER root
## Xdebug 3.6.0alpha1 is the first Xdebug release that supports PHP 8.6.
RUN pie install --skip-enable-extension xdebug/xdebug:3.6.0alpha1 \
  && rm -rf /root/.pie /root/.cache \
  && docker-php-ext-enable xdebug \
  && sed -i 's|^listen = .*|listen = /sock/phpfpm-xdebug.sock|' /usr/local/etc/php-fpm.conf
COPY conf/php-xdebug.ini $PHP_INI_DIR/conf.d/
USER app:app

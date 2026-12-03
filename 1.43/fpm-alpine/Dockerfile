FROM php:8.3-fpm-alpine

# System dependencies
RUN set -eux; \
	\
	apk add --no-cache \
		git \
		imagemagick \
		# Required for SyntaxHighlighting
		python3 \
	;

# Install the PHP extensions we need
RUN set -eux; \
	\
	apk add --no-cache --virtual .build-deps \
		$PHPIZE_DEPS \
		icu-dev \
		lua5.1-dev \
		oniguruma-dev \
		unzip \
	; \
	\
	docker-php-ext-install -j "$(nproc)" \
		calendar \
		intl \
		mbstring \
		mysqli \
		opcache \
	; \
	\
	curl -fsSL https://github.com/php/pie/releases/download/1.6.1/pie.phar -o /tmp/pie.phar; \
	echo 'e99400532e25cd3b65cb7b6688df93c9296a689f01bb0a4471869a3cbbac83ba /tmp/pie.phar' | sha256sum -c -; \
        \
        php /tmp/pie.phar install --no-cache \
                apcu/apcu:5.1.28 \
                wikimedia/luasandbox:4.1.4; \
        rm -f /tmp/pie.phar; \
	docker-php-ext-enable \
		apcu \
		luasandbox \
	; \
	\
	runDeps="$( \
		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local/lib/php/extensions \
			| tr ',' '\n' \
			| sort -u \
			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' \
	)"; \
	apk add --no-network --virtual .mediawiki-phpext-rundeps $runDeps; \
	apk del --no-network .build-deps

# set recommended PHP.ini settings
# see https://secure.php.net/manual/en/opcache.installation.php
RUN { \
		echo 'opcache.memory_consumption=128'; \
		echo 'opcache.interned_strings_buffer=8'; \
		echo 'opcache.max_accelerated_files=4000'; \
		echo 'opcache.revalidate_freq=60'; \
		echo 'opcache.fast_shutdown=1'; \
	} > /usr/local/etc/php/conf.d/opcache-recommended.ini

# SQLite Directory Setup
RUN set -eux; \
	mkdir -p /var/www/data; \
	chown -R www-data:www-data /var/www/data

# Version
ENV MEDIAWIKI_MAJOR_VERSION=1.43
ENV MEDIAWIKI_VERSION=1.43.13

# MediaWiki setup
RUN set -eux; \
	apk add --no-cache --virtual .fetch-deps \
		bzip2 \
		gnupg \
	; \
	\
	curl -fSL "https://releases.wikimedia.org/mediawiki/${MEDIAWIKI_MAJOR_VERSION}/mediawiki-${MEDIAWIKI_VERSION}.tar.gz" -o mediawiki.tar.gz; \
	curl -fSL "https://releases.wikimedia.org/mediawiki/${MEDIAWIKI_MAJOR_VERSION}/mediawiki-${MEDIAWIKI_VERSION}.tar.gz.sig" -o mediawiki.tar.gz.sig; \
	export GNUPGHOME="$(mktemp -d)"; \
	# gpg key from https://www.mediawiki.org/keys/keys.txt
	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys \
		# Tim Starling
		D7D6767D135A514BEB86E9BA75682B08E8A3FEC4 \
		# Brooke Vibber
		441276E9CCD15F44F6D97D18C119E1A64D70938E \
		# Tim Starling
		F7F780D82EBFB8A56556E7EE82403E59F9F8CD79 \
		# Sam Reed
		1D98867E82982C8FE0ABC25F9B69B3109D3BB7B0 \
		# Atieno Njira
		E059C034E7A430583C252F4AA8F734246D73B586 \
		# Bartosz Dziewoński
		28F0A2111D0356C957F216D37633A61EAF85FFF4 \
		# Yiannis Giannelos
		7759DE19A22260232F251342FC4D45E75D14112B \
		# Ariel T. Glenn
		F64EBF5F20996AB514F198A873F146FECF9D333C \
		# Otto Šleger
		8BDE2BFEFA6A7C45C3DE3938752BB44798547827 \
	; \
	gpg --batch --verify mediawiki.tar.gz.sig mediawiki.tar.gz; \
	tar -x --strip-components=1 -f mediawiki.tar.gz; \
	gpgconf --kill all; \
	rm -rf "$GNUPGHOME" mediawiki.tar.gz.sig mediawiki.tar.gz; \
	chown -R www-data:www-data extensions skins cache images; \
	\
	apk del --no-network .fetch-deps

CMD ["php-fpm"]

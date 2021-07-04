# Composer

Image pour composer sur PHP cli debian (workaround sur le bug présent avec alpine)

```
FROM php:cli

RUN apt-get -y update
RUN apt-get -y install git unzip

COPY --from=composer:latest /usr/bin/composer /usr/local/bin/composer

WORKDIR /app
VOLUME /app
```
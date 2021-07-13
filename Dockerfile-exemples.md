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

# Python

Image pour installer des dépendances (fichier requirements.txt) puis le script python
```
FROM python:3

WORKDIR /usr/src/app

COPY requirements.txt ./
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

CMD [ "python", "./your-daemon-or-script.py" ]
```
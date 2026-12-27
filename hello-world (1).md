# Docker: hello-world на Nginx

## Цель

Собрать образ с минимальным статическим сайтом на веб-сервере Nginx и запустить его в контейнере Docker.

## Структура каталога

```
hello-world/
├── Dockerfile
└── index.html
```

## Dockerfile

```dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
```

Пояснения:
- `FROM nginx:alpine` — базовый образ Nginx на Alpine Linux (лёгкий, ~25 МБ);
- `COPY index.html ...` — копирование страницы в стандартную директорию Nginx;
- `EXPOSE 80` — документируем порт, который слушает Nginx внутри контейнера.

## index.html

```html
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <title>Hello World</title>
</head>
<body>
    <h1>Hello, World!</h1>
    <p>Статический сайт, запущенный в Docker-контейнере на Nginx.</p>
</body>
</html>
```

## Сборка и запуск

```bash
docker build -t hello-world .
docker run -d -p 8080:80 --name hello-container hello-world
```

Пояснения:
- `docker build -t hello-world .` — сборка образа с именем `hello-world` из текущего каталога;
- `docker run -d -p 8080:80` — запуск контейнера в фоновом режиме с пробросом порта 8080 хоста на порт 80 контейнера;
- `--name hello-container` — имя контейнера для удобства управления.

## Проверка

```bash
docker ps
```

В выводе должен появиться контейнер `hello-container` со статусом `Up` и пробросом портов `0.0.0.0:8080->80/tcp`.

![docker ps](screens/02-ps.png)

Сборка образа:

![docker build](screens/01-build.png)

## Ожидаемый результат

Открываем в браузере `http://localhost:8080`:

![страница в браузере](screens/03-browser.png)

## Вывод

Собран Docker-образ со статическим сайтом на Nginx, контейнер запущен и доступен по адресу `http://localhost:8080`. Освоены команды `docker build` и `docker run` с пробросом портов.

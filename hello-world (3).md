# Docker: Hello World на Nginx

## Цель работы

Собрать Docker-образ со статическим сайтом на веб-сервере Nginx и запустить контейнер так, чтобы страница открывалась в браузере.

## Структура каталога

```
hello-world/
├── Dockerfile
└── index.html
```

## Содержимое файлов

### index.html

```html
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <title>Hello World</title>
</head>
<body>
    <h1>Hello World!</h1>
    <p>Статический сайт на Nginx в Docker-контейнере.</p>
</body>
</html>
```

### Dockerfile

```dockerfile
FROM nginx:latest

COPY index.html /usr/share/nginx/html/index.html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

Пояснение строк:

- `FROM nginx:latest` — базовый образ с уже установленным веб-сервером Nginx;
- `COPY index.html /usr/share/nginx/html/index.html` — копирует нашу страницу в стандартный каталог Nginx, откуда он отдаёт файлы;
- `EXPOSE 80` — документирует, что контейнер слушает порт 80;
- `CMD ["nginx", "-g", "daemon off;"]` — запускает Nginx на переднем плане, чтобы контейнер не завершался.

## Сборка и запуск

В терминале, в папке проекта:

```bash
docker build -t hello-world .
docker run -d -p 8080:80 --name hello-container hello-world
```

- `-d` — запуск в фоновом режиме;
- `-p 8080:80` — порт 8080 хоста перенаправляется на порт 80 контейнера;
- `--name hello-container` — имя контейнера.

## Проверка работы

```bash
docker ps
```

В списке должен появиться контейнер `hello-container` со статусом `Up ...` и пробросом портов `0.0.0.0:8080->80/tcp`.

Открываем в браузере:

```
http://localhost:8080
```

## Ожидаемый результат

В браузере отображается страница с заголовком **Hello World!** и подписью «Статический сайт на Nginx в Docker-контейнере».

## Вывод

В ходе работы собран Docker-образ со статическим сайтом на базе Nginx, контейнер запущен с пробросом портов и страница успешно открывается в браузере.

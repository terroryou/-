# Hello World — Docker (Nginx)

## Цель работы

Собрать и запустить Docker-образ со статическим сайтом на веб-сервере Nginx, открыть его в браузере.

## Структура каталога

```
hello-world/
├── Dockerfile
└── index.html
```

## Содержимое файлов

### Dockerfile

```dockerfile
FROM nginx:latest

COPY index.html /usr/share/nginx/html/index.html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

Пояснение:
- `FROM nginx:latest` — базовый образ с уже установленным Nginx;
- `COPY index.html ...` — копируем нашу страницу в стандартную директорию Nginx;
- `EXPOSE 80` — объявляем, что контейнер слушает порт 80;
- `CMD` — запускает Nginx на переднем плане (без этого контейнер сразу завершится).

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
    <p>Статический сайт на Nginx, развёрнутый в Docker.</p>
</body>
</html>
```

## Сборка и запуск

Находясь в каталоге с файлами, выполняем:

```bash
docker build -t hello-world .
docker run -d -p 8080:80 --name hello-container hello-world
```

Проверяем, что контейнер работает:

```bash
docker ps
```

В списке должна появиться строка с именем `hello-container` и пробросом портов `0.0.0.0:8080->80/tcp`.

## Ожидаемый результат

Открываем в браузере:

```
http://localhost:8080
```

На странице отображается заголовок **Hello World!** и строка о статическом сайте на Nginx.

## Вывод

В ходе работы собран Docker-образ со статическим сайтом на базе веб-сервера Nginx, запущен контейнер с пробросом порта 8080 и выполнена проверка работы сайта в браузере.

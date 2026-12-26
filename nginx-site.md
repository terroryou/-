# nginx-site — nginx в Docker

## Структура проекта

```
base/
└── docker/
    └── dockerfile/
        ├── Dockerfile
        └── index.html
```

## 1. Dockerfile

Файл `base/docker/dockerfile/Dockerfile`:

```dockerfile
FROM nginx:alpine

COPY index.html /usr/share/nginx/html/index.html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

## 2. Страница

Файл `base/docker/dockerfile/index.html`:

```html
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <title>nginx-site</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
            background: #f5f5f5;
        }
        h1 { color: #333; }
    </style>
</head>
<body>
    <h1>nginx работает! 🚀</h1>
</body>
</html>
```

## 3. Сборка и запуск

Выполнить в папке `base/docker/dockerfile`:

```bash
docker build -t nginx-site .
docker run -d -p 8080:80 --name nginx-site nginx-site
```

## 4. Проверка

Открыть в браузере: <http://localhost:8080>

Должна отобразиться страница с надписью **«nginx работает! 🚀»**.

Полезные команды:

```bash
docker ps                 # проверить, что контейнер запущен
docker stop nginx-site    # остановить контейнер
docker rm nginx-site      # удалить контейнер
```

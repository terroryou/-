# Docker Hello World

## Что это

Минимальный пример работы с Docker: собираем свой образ из `Dockerfile` и запускаем контейнер, который печатает «Hello, World!».

## Структура проекта

```
base/
└── docker/
    └── dockerfile/
        ├── hello-world.md   <- этот файл
        └── Dockerfile
```

## Dockerfile

Создайте рядом с этим файлом `Dockerfile`:

```dockerfile
FROM ubuntu:latest

CMD ["echo", "Hello, World!"]
```

Пояснения:

- `FROM ubuntu:latest` — базовый образ, от которого собирается наш. Можно взять и более лёгкий: `FROM alpine:latest`.
- `CMD ["echo", "Hello, World!"]` — команда, которую выполняет контейнер при старте. Формат JSON-массива (exec-форма) — предпочтительный.

## Сборка образа

Из директории `base/docker/dockerfile/` выполните:

```bash
docker build -t hello-world .
```

- `-t hello-world` — имя (тег) образа;
- `.` — контекст сборки, то есть текущая директория, где лежит `Dockerfile`.

## Запуск контейнера

```bash
docker run hello-world
```

В терминале появится:

```
Hello, World!
```

## Полезные команды

```bash
docker images            # список локальных образов
docker ps -a             # список всех контейнеров, включая остановленные
docker rm <container_id> # удалить контейнер
docker rmi hello-world   # удалить образ
```

## Вариант с альпийским образом (меньше вес)

```dockerfile
FROM alpine:latest

CMD ["echo", "Hello, World!"]
```

Alpine весит около 5 МБ против ~75 МБ у Ubuntu — для таких простых примеров обычно выбирают его.

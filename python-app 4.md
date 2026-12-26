# Создаем структуру и файлы

```bash
mkdir -p my-python-app && touch my-python-app/Dockerfile my-python-app/app.py && cd my-python-app
```

## Редактируем app.py

```python
print("Hello from Python in Docker! 🐍")
```

## Редактируем Dockerfile

```dockerfile
# Используем официальный образ Python 3 (slim-версия для меньшего размера)
FROM python:3-slim

# Устанавливаем рабочую директорию внутри контейнера
WORKDIR /app

# Копируем файл приложения в контейнер
COPY app.py .

# Запускаем приложение
CMD ["python", "app.py"]
```

Проверяем содержимое файлов:

```text
[hectogrox@arch ~]$ cat app.py
print("Hello from Python in Docker! 🐍")

[hectogrox@arch my-python-app]$ cat Dockerfile
# Используем официальный образ Python 3 (slim-версия для меньшего размера)
FROM python:3-slim

# Устанавливаем рабочую директорию внутри контейнера
WORKDIR /app

# Копируем файл приложения в контейнер
COPY app.py .

# Запускаем приложение
CMD ["python", "app.py"]
```

# Собираем и запускаем контейнер

```bash
docker build -t my-python-app .
```

Вывод сборки:

```text
[hectogrox@arch my-python-app]$ docker build -t my-python-app .
DEPRECATED: The legacy builder is deprecated and will be removed in a future release.
            Install the buildx component to build images with BuildKit:
            https://docs.docker.com/go/buildx/

Sending build context to Docker daemon  3.072kB
Step 1/4 : FROM python:3-slim
3-slim: Pulling from library/python
88dca29f05d3: Pulling fs layer
95e67d9a68c4: Pulling fs layer
e3c946af71e0: Pulling fs layer
3d3ade54257f: Pulling fs layer
88dca29f05d3: Download complete
e3c946af71e0: Download complete
95e67d9a68c4: Download complete
7bb9dbc8eff1: Download complete
08fbf79154e5: Download complete
95e67d9a68c4: Pull complete
e3c946af71e0: Pull complete
3d3ade54257f: Download complete
3d3ade54257f: Pull complete
88dca29f05d3: Pull complete
Digest: sha256:614f36057c9e5cc2d5e0f537d9e6986170e27bc010d05aefe969ab3e11da9f5f
Status: Downloaded newer image for python:3-slim
 ---> 614f36057c9e
Step 2/4 : WORKDIR /app
 ---> Running in 933c5a69f4e6
 ---> Removed intermediate container 933c5a69f4e6
 ---> 4d09f554d633
Step 3/4 : COPY app.py .
 ---> 712b8a647f42
Step 4/4 : CMD ["python", "app.py"]
 ---> Running in 08afdde5b5b9
 ---> Removed intermediate container 08afdde5b5b9
 ---> 6d1f8701d795
Successfully built 6d1f8701d795
Successfully tagged my-python-app:latest
[hectogrox@arch my-python-app]$
```

```bash
docker run --rm my-python-app
```

Вывод запуска:

```text
[hectogrox@arch my-python-app]$ docker run --rm my-python-app
Hello from Python in Docker! 🐍
[hectogrox@arch my-python-app]$
```

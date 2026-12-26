# Создаем структуру и файлы

```bash
mkdir -p simple_flask_app && touch simple_flask_app/app.py simple_flask_app/requirements.txt simple_flask_app/Dockerfile simple_flask_app/.dockerignore && cd simple_flask_app
```

## Редактируем requirements.txt

```
Flask==3.0.0
```

## Редактируем Dockerfile

```dockerfile
# Базовый образ — официальный легковесный Python
FROM python:3.11-slim
# Устанавливаем рабочую директорию внутри контейнера
WORKDIR /app
# Копируем файл с зависимостями сначала (используем кэш слоёв)
COPY requirements.txt .
# Устанавливаем зависимости
RUN pip install --no-cache-dir -r requirements.txt
# Копируем остальные файлы проекта
COPY . .
# Указываем, какой порт будет слушать приложение внутри контейнера
EXPOSE 5000
# Команда для запуска приложения
CMD ["python", "app.py"]
```

## Редактируем .dockerignore

```
__pycache__
*.pyc
.git
.env
```

## Редактируем app.py

```python
from flask import Flask

# Создаём экземпляр приложения
app = Flask(__name__)

# Определяем маршрут для главной страницы
@app.route('/')
def hello():
    return "Hello, Docker! Привет из Flask!"

# Эндпоинт для проверки работоспособности (healthcheck)
@app.route('/health')
def health():
    return {"status": "healthy"}, 200

# Запускаем приложение, если файл выполняется напрямую
if __name__ == '__main__':
    # Важно: слушаем на всех интерфейсах (0.0.0.0), чтобы контейнер был доступен снаружи
    app.run(host='0.0.0.0', port=5000, debug=True)
```

![flask-python1](images/dockerfile/flask-python/flask-python1.png)

# Собираем создаем и запускаем контейнер

```bash
docker build -t my-flask-app .
```

```
[hectogrox@arch simple_flask_app]$ docker build -t my-flask-app .
DEPRECATED: The legacy builder is deprecated and will be removed in a future release.
        Install the buildx component to build images with BuildKit:
        https://docs.docker.com/go/buildx/

Sending build context to Docker daemon  3.072kB
Step 1/7 : FROM python:3.11-slim
3.11-slim: Pulling from library/python
88dca29f05d3: Pull complete
e3c946af71e0: Pull complete
95e67d9a68c4: Pull complete
3d3ade54257f: Pull complete
7bb9dbc8eff1: Pull complete
08fbf79154e5: Pull complete
Digest: sha256:614f36057c9e5cc2d5e0f537d9e6986170e27bc010d05aefe969ab3e11da9f5f
Status: Downloaded newer image for python:3.11-slim
 ---> 5f79a5c9657f
Step 2/7 : WORKDIR /app
 ---> Running in 933c5a69f4e6
 ---> Removed intermediate container 933c5a69f4e6
 ---> 4d09f554d633
Step 3/7 : COPY requirements.txt .
 ---> 712b8a647f42
Step 4/7 : RUN pip install --no-cache-dir -r requirements.txt
 ---> Running in b82b7fb84b13
Collecting Flask==3.0.0 (from -r requirements.txt (line 1))
  Downloading Flask-3.0.0-py3-none-any.whl.metadata (3.8 kB)
Collecting Werkzeug==3.1.3 (from -r requirements.txt (line 1))
  Downloading Werkzeug-3.1.3-py3-none-any.whl.metadata (4.9 kB)
Collecting jinja2==3.1.2 (from -r requirements.txt (line 1))
  Downloading jinja2-3.1.2-py3-none-any.whl.metadata (2.9 kB)
Collecting itsdangerous==2.2.0 (from -r requirements.txt (line 1))
  Downloading itsdangerous-2.2.0-py3-none-any.whl.metadata (2.9 kB)
Collecting click==8.1.8 (from -r requirements.txt (line 1))
  Downloading click-8.1.8-py3-none-any.whl.metadata (1.0 kB)
Collecting blinker==1.9.0 (from -r requirements.txt (line 1))
  Downloading blinker-1.9.0-py3-none-any.whl.metadata (1.6 kB)
Collecting MarkupSafe==3.0.2 (from -r requirements.txt (line 1))
  Downloading MarkupSafe-3.0.2-cp311-cp311-manylinux_2_17_x86_64.manylinux2014_x86_64.whl.metadata (2.7 kB)
Downloading Werkzeug-3.1.3-py3-none-any.whl (99.8 kB)
   ━━━━━━━━━━━━━━━━━━━━━━━━ 99.8/99.8 kB 4.8 MB/s eta 0:00:00
Downloading jinja2-3.1.2-py3-none-any.whl (126.2 kB)
   ━━━━━━━━━━━━━━━━━━━━━━━━ 126.2/126.2 kB 3.4 MB/s eta 0:00:00
Downloading itsdangerous-2.2.0-py3-none-any.whl (134.9 kB)
   ━━━━━━━━━━━━━━━━━━━━━━━━ 134.9/134.9 kB 5.9 MB/s eta 0:00:00
Downloading click-8.1.8-py3-none-any.whl (98.2 kB)
   ━━━━━━━━━━━━━━━━━━━━━━━━ 98.2/98.2 kB 4.5 MB/s eta 0:00:00
Downloading blinker-1.9.0-py3-none-any.whl (8.6 kB)
   ━━━━━━━━━━━━━━━━━━━━━━━━ 8.6/8.6 kB 6.6 MB/s eta 0:00:00
Downloading Flask-3.0.0-py3-none-any.whl (85.9 kB)
   ━━━━━━━━━━━━━━━━━━━━━━━━ 85.9/85.9 kB 2.1 MB/s eta 0:00:00
Downloading MarkupSafe-3.0.2-cp311-cp311-manylinux_2_17_x86_64.manylinux2014_x86_64.whl (22 kB)
   ━━━━━━━━━━━━━━━━━━━━━━━━ 22.4/22.4 kB 29.8 MB/s eta 0:00:00
Collecting itsdangerous (from itsdangerous->-r requirements.txt (line 1))
  Downloading itsdangerous-2.2.0-py3-none-any.whl.metadata (1.9 kB)
Installing collected packages: MarkupSafe, jinja2, itsdangerous, click, blinker, Werkzeug, jinja2, Flask
Successfully installed Flask-3.0.0 blinker-1.9.0 click-8.1.8 itsdangerous-2.2.0 jinja2-3.1.6 markupsafe-3.0.2 Werkzeug-3.1.6
[notice] A new release of pip is available: 26.0.1 -> 26.3.1
[notice] To update, run: pip install --upgrade pip
 ---> Removed intermediate container b82b7fb84b13
 ---> 5f79a5c9657f
Step 6/7 : EXPOSE 5000
 ---> Running in fb633c88d851
 ---> Removed intermediate container fb633c88d851
 ---> bbe8ae43c62b
Step 7/7 : CMD ["python", "app.py"]
 ---> Running in d0e4e31c6873
 ---> Removed intermediate container d0e4e31c6873
 ---> b1b39706795a
Successfully built b1b39706795a
Successfully tagged my-flask-app:latest
[hectogrox@arch simple_flask_app]$
```

![flask-python2](images/dockerfile/flask-python/flask-python2.png)

```bash
docker run -d --name my-running-app -p 8082:5000 my-flask-app
```

```
[hectogrox@arch simple_flask_app]$ docker run -d --name my-running-app -p 8082:5000 my-flask-app
e7da14e65f3eacbf77545cc946447c3b3b8637f24e73ab42b2932b7a41f22f6c
[hectogrox@arch simple_flask_app]$
```

## Прoвряем работу

Проверить работу контейнера можно по пути [http://localhost:8082](http://localhost:8082)

![flask-python3](images/dockerfile/flask-python/flask-python3.png)

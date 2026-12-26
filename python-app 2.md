# Nginx-сайт в Docker — python-app

## Что это

Простейший веб-сервер на Python (Flask), упакованный в Docker-контейнер.
Приложение отвечает на HTTP-запросы по порту **8080** и отдаёт страницу
«Привет! Python-приложение работает в Docker».

## Что в папке

| Файл | Назначение |
| --- | --- |
| `Dockerfile` | Инструкция по сборке Docker-образа |
| `app.py` | Веб-приложение на Flask |
| `requirements.txt` | Список зависимостей Python |

## Dockerfile

```dockerfile
FROM python:3.12-alpine

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

EXPOSE 8080

CMD ["python", "app.py"]
```

## app.py

```python
from flask import Flask

app = Flask(__name__)

@app.route('/')
def index():
    return '<h1>Привет! Python-приложение работает в Docker</h1>'

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=8080)
```

## requirements.txt

```text
flask
```

## Как собрать и запустить

Все команды выполняются из папки `base/docker/dockerfile`.

### 1. Сборка образа

```bash
docker build -t python-app .
```

### 2. Запуск контейнера

```bash
docker run -d --name python-app -p 8080:8080 python-app
```

### 3. Проверка

Откройте в браузере <http://localhost:8080> — должна открыться страница
«Привет! Python-приложение работает в Docker».

Или проверьте из консоли:

```bash
curl http://localhost:8080
```

## Что происходит

1. **FROM python:3.12-alpine** — берём готовый образ с Python версии 3.12
   (alpine — минимальная сборка, образ занимает меньше места).
2. **WORKDIR /app** — внутри контейнера создаём рабочую папку `/app`.
3. **COPY requirements.txt .** и **RUN pip install** — копируем список
   зависимостей и устанавливаем их. Слой с зависимостями идёт до копирования
   кода, поэтому при изменении только кода зависимости не переустанавливаются.
4. **COPY app.py .** — копируем код приложения в контейнер.
5. **EXPOSE 8080** — сообщаем, что приложение слушает порт 8080.
6. **CMD ["python", "app.py"]** — команда, которая запускается при старте
   контейнера.

Флаг `-p 8080:8080` при запуске связывает порт 8080 контейнера с портом 8080
на вашем компьютере, поэтому страница открывается на localhost.

## Остановка и удаление

```bash
docker stop python-app
docker rm python-app
docker rmi python-app
```

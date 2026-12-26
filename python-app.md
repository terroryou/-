# Python-приложение в Docker

## Состав

Папка содержит три файла:

- `Dockerfile` — собирает образ на `python:3.12-slim`;
- `app.py` — мини-приложение на Flask, отвечает на запросы на порту 5000;
- `requirements.txt` — зависимости приложения.

## Dockerfile

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

EXPOSE 5000

CMD ["python", "app.py"]
```

## app.py

```python
from flask import Flask

app = Flask(__name__)

@app.route("/")
def hello():
    return "Hello from Docker!\n"

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

## requirements.txt

```
flask==3.0.3
```

## Сборка и запуск

Из папки, где лежит `Dockerfile`:

```bash
docker build -t python-app .
docker run -d -p 8080:5000 --name python-app python-app
```

## Проверка

Открыть в браузере: http://localhost:8080

Должна отобразиться строка `Hello from Docker!`

Остановить и удалить контейнер:

```bash
docker stop python-app
docker rm python-app
```

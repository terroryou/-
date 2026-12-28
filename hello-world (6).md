# Dockerfile — hello-world

## Создаем структуру и файл

### Создаем структуру

```bash
mkdir -p hello-world && touch hello-world/Dockerfile && cd hello-world
```

Далее создаем файл Dockerfile например в моем случае с помощью neovim

Содержимое Dockerfile:

```dockerfile
FROM alpine:latest

CMD ["echo", "Привет, Docker!"]
```

## Создаем контейнер и запускаем

### Запускаем билд

```bash
docker build -t hello-world .
```

Вывод:

```bash
[hectogrox@arch hello-world]$ docker build -t hello-world
DEPRECATED: The legacy builder is deprecated and will be removed in a future release.
Install the buildx component to build images with BuildKit:
https://docs.docker.com/go/buildx/
Sending build context to Docker daemon  2.048kB
Step 1/2 : FROM alpine:latest
latest: Pulling from library/alpine
da0a1c98e295: Pulling fs layer
3110d30f97bb: Download complete
19992df94a42: Download complete
da0a1c98e295: Pull complete
Digest: sha256:deacde40308b959536d03736c06b3d40e090189155a25fe244ec5c606cf9dc2e
Status: Downloaded newer image for alpine:latest
 ---> deacde40308b
Step 2/2 : CMD ["echo", "Привет, Docker!"]
 ---> Running in 0182093ce231
 ---> Removed intermediate container 0182093ce231
 ---> 7e23ba74be8c
Successfully built 7e23ba74be8c
Successfully tagged hello-world:latest
```

### Запускаем сам контейнер

```bash
docker run --rm hello-world
```

Вывод:

```bash
[hectogrox@arch hello-world]$ docker run --rm hello-world
Привет, Docker!
```

# Лабораторная работа №3 (Docker)

**Выполнила:** Слесаренко В.А.  
**Окружение:** Windows 11, Docker Desktop (backend WSL 2, Ubuntu)

---

## Задача 1. Установка Docker, образ `custom-nginx` и Docker Hub

Установлены Docker и Docker Compose (через Docker Desktop с WSL 2). Скачан базовый образ `nginx:1.21.1`, созданы файлы `index.html` и `Dockerfile` с заменой дефолтной индекс-страницы `/usr/share/nginx/html/index.html`, собран образ `custom-nginx:1.0.0` и отправлен в публичный репозиторий Docker Hub с тегом `1.0.0`.

```bash
docker pull nginx:1.21.1
mkdir -p ~/custom-nginx && cd ~/custom-nginx

cat > index.html <<'EOF'
<html>
<head>
Hey, ZGU!
</head>
<body>
<p>I will be IT Engineer!</p>
</body>
</html>
EOF

cat > Dockerfile <<'EOF'
FROM nginx:1.21.1
COPY index.html /usr/share/nginx/html/index.html
EOF

docker build -t custom-nginx:1.0.0 .
docker login
docker tag custom-nginx:1.0.0 viviktorka/custom-nginx:1.0.0
docker push viviktorka/custom-nginx:1.0.0
```

**Ссылка на репозиторий Docker Hub:**  
https://hub.docker.com/repository/docker/viviktorka/custom-nginx/general

---

## Задача 2. Запуск контейнера, переименование и проверка

Контейнер запущен в фоне с именем `Slesarenko-VA-custom-nginx-t2`, опубликован на `127.0.0.1:8080`, затем переименован без удаления в `custom-nginx-t2`.

```bash
docker run -d --name Slesarenko-VA-custom-nginx-t2 -p 127.0.0.1:8080:80 custom-nginx:1.0.0
docker rename Slesarenko-VA-custom-nginx-t2 custom-nginx-t2
docker ps

date +"%d-%m-%Y %T.%N %Z" ; sleep 0.150 ; docker ps ; ss -tlpn | grep 127.0.0.1:8080 ; docker logs custom-nginx-t2 -n1 ; docker exec -it custom-nginx-t2 base64 /usr/share/nginx/html/index.html

curl http://127.0.0.1:8080
```

**Результат:** контейнер работает, порт `127.0.0.1:8080->80/tcp` проброшен, `ss` показывает `LISTEN 127.0.0.1:8080`, `base64` возвращает закодированную HTML-страницу, `curl` отдаёт `Hey, ZGU! I will be IT Engineer!`.

![Консоль Задачи 2](<task2/2026-12-19_22-46-00.png>)
![Проверка страницы](<task2/2026-12-19_22-49-31.png>)

---

## Задача 3. `attach`, Ctrl-C, смена порта и анализ проблемы

1. **Подключение к потокам и нажатие `Ctrl-C`:**
```bash
docker attach custom-nginx-t2
# нажата комбинация Ctrl-C
docker ps -a
```
**Почему контейнер остановился:** `docker attach` подключает терминал к стандартным потокам главного процесса контейнера и по умолчанию пробрасывает сигналы (`--sig-proxy=true`). Нажатие `Ctrl-C` отправило сигнал `SIGINT` процессу `nginx` (PID 1). Nginx завершился, и контейнер перешёл в статус `Exited`. Чтобы выйти из `attach` без остановки контейнера, нужно использовать `Ctrl-P`, затем `Ctrl-Q`.

2. **Перезапуск и вход в интерактивный терминал `bash`:**
```bash
docker start custom-nginx-t2
docker exec -it custom-nginx-t2 bash
```

3. **Установка редактора и правка конфигурации:**
В образе `nginx:1.21.1` используется Debian 10 (buster), репозитории которого перенесены в архив. Внутри контейнера репозитории переключены на `archive.debian.org`, установлен `nano`, а в `/etc/nginx/conf.d/default.conf` порт `listen 80;` заменён на `listen 81;` (также поправлена IPv6-строка `listen [::]:81;`).
```bash
cp /etc/apt/sources.list /etc/apt/sources.list.bak
sed -i 's|deb.debian.org|archive.debian.org|g; s|security.debian.org|archive.debian.org|g' /etc/apt/sources.list
sed -i '/buster-updates/d; /buster\/updates/d' /etc/apt/sources.list
apt-get update
apt-get install -y nano
nano /etc/nginx/conf.d/default.conf
```

4. **Проверка внутри контейнера:**
```bash
nginx -s reload
curl http://127.0.0.1:80 ; curl http://127.0.0.1:81
```
**Результат:** порт `80` вернул `Connection refused`, порт `81` отдал HTML-страницу `Hey, ZGU!`.

5. **Выход и проверка с хоста:**
```bash
exit
ss -tlpn | grep 127.0.0.1:8080
docker port custom-nginx-t2
curl http://127.0.0.1:8080
```
**Суть проблемы:** проброс портов `-p 127.0.0.1:8080:80` задаётся при создании контейнера и не меняется автоматически. `docker port` по-прежнему показывает `80/tcp -> 127.0.0.1:8080`, а nginx внутри контейнера теперь слушает порт `81`, порт `80` закрыт. Поэтому запросы с хоста на `127.0.0.1:8080` завершаются ошибкой `curl: (56) Recv failure: Connection reset by peer`.

6. **Удаление запущенного контейнера без остановки:**
```bash
docker rm -f custom-nginx-t2
docker ps -a
```
Ключ `-f` (`--force`) принудительно удаляет работающий контейнер.

![attach и docker ps -a](task3/1.png)
![Правка конфига и curl внутри контейнера](task3/2.png)
![Проверка с хоста](task3/3.png)
![Удаление контейнера](task3/4.png)

---

## Задача 4. Два контейнера с общим volume

Создан каталог `~/docker-task4`, запущены два контейнера с монтированием текущего каталога `$(pwd)` в `/data`:

```bash
mkdir -p ~/docker-task4 && cd ~/docker-task4
docker run -d --name centos-task4 -v "$(pwd)":/data centos:7 sleep infinity
docker run -d --name debian-task4 -v "$(pwd)":/data debian:latest sleep infinity
docker ps

docker exec centos-task4 bash -c 'echo "Hello from CentOS container" > /data/file_centos.txt'
echo "Hello from Ubuntu host" > file_host.txt
ls -la

docker exec debian-task4 ls -la /data
docker exec debian-task4 cat /data/file_centos.txt
docker exec debian-task4 cat /data/file_host.txt
```

**Результат:** оба контейнера видят общий bind-mount каталог `/data`. Файлы, созданные внутри первого контейнера (`file_centos.txt`) и на хосте (`file_host.txt`), доступны и читаемы во втором контейнере (`Hello from CentOS container`, `Hello from Ubuntu host`).

![Консоль Задачи 4 — часть 1](task4/1.png)
![Консоль Задачи 4 — часть 2](task4/2.png)

---

## Задача 5. Compose, локальный registry и Portainer

### 1. Создание файлов и приоритет `compose.yaml`
Созданы `/tmp/ZGU/docker/task/compose.yaml` (сервис `portainer`) и `docker-compose.yaml` (сервис `registry`).
При выполнении `docker compose up -d` Compose вывел предупреждение `Found multiple config files... Using /tmp/ZGU/docker/task/compose.yaml` и запустил только `portainer`.

**Какой файл был запущен и почему:** запустился `compose.yaml`, так как Docker Compose ищет конфигурационные файлы в порядке приоритета: `compose.yaml` → `compose.yml` → `docker-compose.yaml` → `docker-compose.yml` и останавливается на первом найденном.

### 2. Объединение файлов через `include`
В `compose.yaml` добавлена директива `include: - docker-compose.yaml`. После `docker compose up -d` запустились оба сервиса: `task-portainer-1` и `task-registry-1` (порт `5000`).

### 3. Заливка образа в локальный registry
```bash
curl http://127.0.0.1:5000/v2/
docker tag custom-nginx:1.0.0 127.0.0.1:5000/custom-nginx:latest
docker push 127.0.0.1:5000/custom-nginx:latest
curl http://127.0.0.1:5000/v2/_catalog
```
Результат `_catalog`: `{"repositories":["custom-nginx"]}`.

### 4. Настройка Portainer (особенности Windows / WSL 2)
- В задании указан `https://127.0.0.1:9000`, однако HTTP-интерфейс Portainer на порту `9000` работает по HTTP (HTTPS — на `9443`), поэтому использовался адрес `http://127.0.0.1:9000`.
- В Docker Desktop на Windows режим `network_mode: host` не пробрасывает порты в сеть Windows, поэтому в `compose.yaml` настроен явный проброс портов `9000:9000` и `9443:9443`.
- Получен `setup_token` из логов (`docker logs task-portainer-1 | grep setup_token`), создан администратор `admin`, подключено локальное окружение `local`.

### 5. Деплой стека через Portainer
Через **Stacks → Add stack → Web editor** задеплоен стек `nginx-stack`:
```yaml
version: '3'

services:
  nginx:
    image: 127.0.0.1:5000/custom-nginx
    ports:
      - "9090:80"
```
Проверка `curl http://127.0.0.1:9090` вернула страницу `Hey, ZGU! I will be IT Engineer!`.

### 6. Inspect контейнера
В Portainer открыт контейнер `nginx-stack-nginx-1` → **Inspect** → **<> Tree** → развёрнуто поле **Config**. Сделан скриншот от поля `AppArmorProfile` до `Driver` (`overlayfs`).

### 7. Удаление манифеста, предупреждение и остановка проекта
После удаления `compose.yaml` (`rm compose.yaml`) и выполнения `docker compose up -d` появилось предупреждение:
`WARN Found orphan containers (task-portainer-1) for this project... run with --remove-orphans`.

**Суть предупреждения:** после удаления `compose.yaml` в текущем проекте остался только `docker-compose.yaml` с сервисом `registry`. Контейнер `task-portainer-1` больше не описан в текущем проекте и стал «сиротским» (orphan container).

Выполнено предложенное действие и остановка проекта одной командой:
```bash
docker compose up -d --remove-orphans
docker compose down
```

### Итоговый `compose.yaml`

```yaml
version: "3"
include:
  - docker-compose.yaml

services:
  portainer:
    image: portainer/portainer-ce:latest
    ports:
      - "9000:9000"
      - "9443:9443"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
```

### Файл `docker-compose.yaml`

```yaml
version: "3"
services:
  registry:
    image: registry:2

    ports:
    - "5000:5000"
```

![Консоль Задачи 5 — часть 1](task5/1.png)
![Консоль Задачи 5 — часть 2](task5/2.png)
![Консоль Задачи 5 — часть 3](task5/3.png)
![Portainer Inspect](<task5/2026-12-20_02-16-02.png>)
![Portainer Stack](task5/stack.png)

# Лабораторная работа №7

Работа посвящена изучению технологии работы с контейнерами

## Часть 1. Docker

### Шаг 1
*Добавьте в код* `Dockerfile` *, который позволит запустить web-приложение с исходным кодом в каталоге* `app/` *через docker.*

```dockerfile
FROM python

WORKDIR /app

RUN apt-get update && apt-get install -y build-essential 

COPY . .

RUN pip install --no-cache-dir -r app/requirements.txt
```

### Шаг 2
*Выполните запуск контейнера с этим приложением.*

Для начала соберем этот контейтер:
```sh
docker build . -t part1
```
Вывод:
```
[+] Building 34.4s (10/10) FINISHED                                                        docker:default
 => [internal] load build definition from Dockerfile                                                 0.0s
 => => transferring dockerfile: 237B                                                                 0.0s
 => [internal] load metadata for docker.io/library/python:latest                                     0.5s
 => [internal] load .dockerignore                                                                    0.0s
 => => transferring context: 2B                                                                      0.0s
 => [1/5] FROM docker.io/library/python:latest@sha256:0ba001803c72c128063cfa88863755f905cefabe73c02  0.1s
 => => resolve docker.io/library/python:latest@sha256:0ba001803c72c128063cfa88863755f905cefabe73c02  0.0s
 => [internal] load build context                                                                    0.0s
 => => transferring context: 548B                                                                    0.0s
 => CACHED [2/5] WORKDIR /app                                                                        0.0s
 => CACHED [3/5] RUN apt-get update && apt-get install -y build-essential                            0.0s
 => [4/5] COPY . .                                                                                   0.1s
 => [5/5] RUN pip install --no-cache-dir -r app/requirements.txt                                    15.9s
 => exporting to image                                                                              17.6s 
 => => exporting layers                                                                             13.2s 
 => => exporting manifest sha256:e1c2d0423f6544dd3b5416f3a5f4667aa88f93bb9e3efe568faf0f84d89397b1    0.0s 
 => => exporting config sha256:4722a3339d0a0128ec0faeddaef8f9b79f9497de1deea9a2324ff253de4ed433      0.0s 
 => => exporting attestation manifest sha256:1bdd123f3b403893143705c2be6a12116dfca20fe1e596df2e3fa8  0.0s 
 => => exporting manifest list sha256:5ffe04ff2807c8a143da35e7cac476e576e55ec1ebc36b1b0944323464e68  0.0s 
 => => naming to docker.io/library/part1:latest                                                      0.0s
 => => unpacking to docker.io/library/part1:latest                                                   4.3s
```

Теперь запустим его
```sh
docker run -d --name app3 -p 5000:5000 part1
```
В консоль выведется айди этого контейнера
```
1c18f6e766bdc9365fba76a1d02fc6caa41c29afd65c02b97b9b0e32b849d57e
```
### Шаг 3
*Скопируйте из консоли в каталог* `/home/` *контейнера файл `README.md`.*

```sh
docker cp README.md app3:/home/
```
Вывод:
```
Successfully copied 171B (transferred 2.05kB) to app3:/home/
```

### Шаг 4
*Подключитесь к терминалу контейнера с приложением в интерактивном режиме. Проверьте, что скопированный файл находится в нужном каталоге.*

Входим в интерактивный режим:
```sh
docker exec -it app3 /bin/bash
```
Теперь в консоли контейнера можем вводить любые команты, в том числе:
```
root@1c18f6e766bd:/app# ls /home
README.md
```

### Шаг 5
*Выйдите из интерактивного режима.*

Это можно сделать с помощью escape-последовательности Ctrl+P, Ctrl+Q.

### Шаг 6
*Остановите котейнер с приложением.*
```sh
docker stop app3
```

## Часть 2. Docker compose
### Шаг 1
*Создайте файл `docker-compose.yml` таким образом, чтобы совместно с описанным в части 1 контейнером работала бы база данных mysql. Файл инициализации БД в каталоге `db/init.sql`. Также пропишите порт подключения к приложению.*

```yaml
services:
  web:
    build: .
    container_name: python_backend
    ports:
      - "5000:5000"
    depends_on:
      db:
        condition: service_healthy
    environment:
      DB_HOST: ${DB_HOST}
      DB_USER: ${DB_USER}
      DB_PASSWORD: ${DB_PASSWORD}
      DB_NAME: ${DB_NAME}
    env_file:
      - .env

  db:
    image: mysql:8.0
    container_name: database
    restart: always
    command: --character-set-server=utf8mb4 --collation-server=utf8mb4_unicode_ci
    environment:
      MYSQL_ROOT_PASSWORD: ${DB_ROOT_PASSWORD}
      MYSQL_DATABASE: ${DB_NAME}
      MYSQL_USER: ${DB_USER}
      MYSQL_PASSWORD: ${DB_PASSWORD}
    env_file:
      - .env
    ports:
      - "3306:3306"
    volumes:
      - db_data:/var/lib/mysql
      - ./db:/docker-entrypoint-initdb.d
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost", "-u", "root", "-p${DB_ROOT_PASSWORD}"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  db_data:
```

Переменные окружения поместим в файл `.env` и обязательно "загитигнорим".

### Шаг 2
*Запустите связку web-приложение - БД.*

Перед повторными запусками надо обязательно прописывать 
```
docker compose down -v
```
чтобы очищать все файлы потенциально неправильно загрузившейся БД. А запуск выполняется командой 
```
docker compose up --build
```

<details>

<summary> Вывод </summary>

```
[+] Building 1.0s (12/12) FINISHED                                                                                                            
 => [internal] load local bake definitions                                                                                               0.0s
 => => reading from stdin 546B                                                                                                           0.0s
 => [internal] load build definition from Dockerfile                                                                                     0.0s
 => => transferring dockerfile: 237B                                                                                                     0.0s
 => [internal] load metadata for docker.io/library/python:3.9-slim                                                                       0.6s
 => [internal] load .dockerignore                                                                                                        0.0s
 => => transferring context: 2B                                                                                                          0.0s
 => [1/5] FROM docker.io/library/python:3.9-slim@sha256:2d97f6910b16bd338d3060f261f53f144965f755599aab1acda1e13cf1731b1b                 0.0s
 => => resolve docker.io/library/python:3.9-slim@sha256:2d97f6910b16bd338d3060f261f53f144965f755599aab1acda1e13cf1731b1b                 0.0s
 => [internal] load build context                                                                                                        0.0s
 => => transferring context: 204B                                                                                                        0.0s
 => CACHED [2/5] WORKDIR /app                                                                                                            0.0s
 => CACHED [3/5] RUN apt-get update && apt-get install -y build-essential                                                                0.0s
 => CACHED [4/5] COPY app/ .                                                                                                             0.0s
 => CACHED [5/5] RUN pip install --no-cache-dir -r requirements.txt                                                                      0.0s
 => exporting to image                                                                                                                   0.1s
 => => exporting layers                                                                                                                  0.0s
 => => exporting manifest sha256:d72e7b66f73564fe53b77fb35d28a633645b0c758f9a226f5f4d5b3f60a2a2a4                                        0.0s
 => => exporting config sha256:69e6832ca2b5192b3f0e6663123c0ce279c12aeff533ebb9a46426276e15cda1                                          0.0s
 => => exporting attestation manifest sha256:6e9da16cb2a251b24936c16f06446127cbda6fa5408dd3a8b4e8281c8464f59d                            0.0s
 => => exporting manifest list sha256:cc8a7012ed2879dc51ab5f8cc1a7a11ff520097c3e33b9706b0d99aba6d5712e                                   0.0s
 => => naming to docker.io/library/dhw-web:latest                                                                                        0.0s
 => => unpacking to docker.io/library/dhw-web:latest                                                                                     0.0s
 => resolving provenance for metadata file                                                                                               0.0s
[+] up 5/5
 ✔ Image dhw-web            Built                                                                                                         1.1s
 ✔ Network dhw_default      Created                                                                                                       0.1s
 ✔ Volume dhw_db_data       Created                                                                                                       0.0s
 ✔ Container database       Created                                                                                                       0.2s
 ✔ Container python_backend Created                                                                                                       0.1s
Attaching to database, python_backend
Container database Waiting 
database  | 2026-05-09 08:51:04+00:00 [Note] [Entrypoint]: Entrypoint script for MySQL Server 8.0.46-1.el9 started.
database  | 2026-05-09 08:51:04+00:00 [Note] [Entrypoint]: Switching to dedicated user 'mysql'
database  | 2026-05-09 08:51:04+00:00 [Note] [Entrypoint]: Entrypoint script for MySQL Server 8.0.46-1.el9 started.
database  | 2026-05-09 08:51:05+00:00 [Note] [Entrypoint]: Initializing database files
database  | 2026-05-09T08:51:05.094083Z 0 [Warning] [MY-011068] [Server] The syntax '--skip-host-cache' is deprecated and will be removed in a future release. Please use SET GLOBAL host_cache_size=0 instead.
database  | 2026-05-09T08:51:05.094259Z 0 [System] [MY-013169] [Server] /usr/sbin/mysqld (mysqld 8.0.46) initializing of server in progress as process 80
database  | 2026-05-09T08:51:05.107257Z 1 [System] [MY-013576] [InnoDB] InnoDB initialization has started.
database  | 2026-05-09T08:51:06.199217Z 1 [System] [MY-013577] [InnoDB] InnoDB initialization has ended.
database  | 2026-05-09T08:51:09.028815Z 6 [Warning] [MY-010453] [Server] root@localhost is created with an empty password ! Please consider switching off the --initialize-insecure option.
database  | 2026-05-09 08:51:14+00:00 [Note] [Entrypoint]: Database files initialized
database  | 2026-05-09 08:51:14+00:00 [Note] [Entrypoint]: Starting temporary server
database  | 2026-05-09T08:51:14.647122Z 0 [Warning] [MY-011068] [Server] The syntax '--skip-host-cache' is deprecated and will be removed in a future release. Please use SET GLOBAL host_cache_size=0 instead.
database  | 2026-05-09T08:51:14.649580Z 0 [System] [MY-010116] [Server] /usr/sbin/mysqld (mysqld 8.0.46) starting as process 124
database  | 2026-05-09T08:51:14.680208Z 1 [System] [MY-013576] [InnoDB] InnoDB initialization has started.
database  | 2026-05-09T08:51:15.045134Z 1 [System] [MY-013577] [InnoDB] InnoDB initialization has ended.
database  | 2026-05-09T08:51:15.486715Z 0 [Warning] [MY-010068] [Server] CA certificate ca.pem is self signed.
database  | 2026-05-09T08:51:15.486810Z 0 [System] [MY-013602] [Server] Channel mysql_main configured to support TLS. Encrypted connections are now supported for this channel.
database  | 2026-05-09T08:51:15.492200Z 0 [Warning] [MY-011810] [Server] Insecure configuration for --pid-file: Location '/var/run/mysqld' in the path is accessible to all OS users. Consider choosing a different directory.
database  | 2026-05-09T08:51:15.535770Z 0 [System] [MY-011323] [Server] X Plugin ready for connections. Socket: /var/run/mysqld/mysqlx.sock
database  | 2026-05-09T08:51:15.535975Z 0 [System] [MY-010931] [Server] /usr/sbin/mysqld: ready for connections. Version: '8.0.46'  socket: '/var/run/mysqld/mysqld.sock'  port: 0  MySQL Community Server - GPL.
database  | 2026-05-09 08:51:15+00:00 [Note] [Entrypoint]: Temporary server started.
database  | '/var/lib/mysql/mysql.sock' -> '/var/run/mysqld/mysqld.sock'
database  | Warning: Unable to load '/usr/share/zoneinfo/iso3166.tab' as time zone. Skipping it.
database  | Warning: Unable to load '/usr/share/zoneinfo/leap-seconds.list' as time zone. Skipping it.
database  | Warning: Unable to load '/usr/share/zoneinfo/leapseconds' as time zone. Skipping it.
database  | Warning: Unable to load '/usr/share/zoneinfo/tzdata.zi' as time zone. Skipping it.
database  | Warning: Unable to load '/usr/share/zoneinfo/zone.tab' as time zone. Skipping it.
database  | Warning: Unable to load '/usr/share/zoneinfo/zone1970.tab' as time zone. Skipping it.
database  | 2026-05-09 08:51:20+00:00 [Note] [Entrypoint]: Creating database lab7
database  | 2026-05-09 08:51:20+00:00 [Note] [Entrypoint]: Creating user Mimokeki
database  | 2026-05-09 08:51:20+00:00 [Note] [Entrypoint]: Giving user Mimokeki access to schema lab7
database  | 
database  | 2026-05-09 08:51:20+00:00 [Note] [Entrypoint]: /usr/local/bin/docker-entrypoint.sh: running /docker-entrypoint-initdb.d/init.sql
database  | 
database  | 
database  | 2026-05-09 08:51:20+00:00 [Note] [Entrypoint]: Stopping temporary server
database  | 2026-05-09T08:51:20.970805Z 14 [System] [MY-013172] [Server] Received SHUTDOWN from user root. Shutting down mysqld (Version: 8.0.46).
database  | 2026-05-09T08:51:22.411536Z 0 [System] [MY-010910] [Server] /usr/sbin/mysqld: Shutdown complete (mysqld 8.0.46)  MySQL Community Server - GPL.
database  | 2026-05-09 08:51:22+00:00 [Note] [Entrypoint]: Temporary server stopped
database  | 
database  | 2026-05-09 08:51:22+00:00 [Note] [Entrypoint]: MySQL init process done. Ready for start up.
database  | 
database  | 2026-05-09T08:51:23.318611Z 0 [Warning] [MY-011068] [Server] The syntax '--skip-host-cache' is deprecated and will be removed in a future release. Please use SET GLOBAL host_cache_size=0 instead.
database  | 2026-05-09T08:51:23.321055Z 0 [System] [MY-010116] [Server] /usr/sbin/mysqld (mysqld 8.0.46) starting as process 1
database  | 2026-05-09T08:51:23.333707Z 1 [System] [MY-013576] [InnoDB] InnoDB initialization has started.
database  | 2026-05-09T08:51:23.703872Z 1 [System] [MY-013577] [InnoDB] InnoDB initialization has ended.
database  | 2026-05-09T08:51:24.096288Z 0 [Warning] [MY-010068] [Server] CA certificate ca.pem is self signed.
database  | 2026-05-09T08:51:24.096364Z 0 [System] [MY-013602] [Server] Channel mysql_main configured to support TLS. Encrypted connections are now supported for this channel.
database  | 2026-05-09T08:51:24.102448Z 0 [Warning] [MY-011810] [Server] Insecure configuration for --pid-file: Location '/var/run/mysqld' in the path is accessible to all OS users. Consider choosing a different directory.
database  | 2026-05-09T08:51:24.146778Z 0 [System] [MY-011323] [Server] X Plugin ready for connections. Bind-address: '::' port: 33060, socket: /var/run/mysqld/mysqlx.sock
database  | 2026-05-09T08:51:24.146940Z 0 [System] [MY-010931] [Server] /usr/sbin/mysqld: ready for connections. Version: '8.0.46'  socket: '/var/run/mysqld/mysqld.sock'  port: 3306  MySQL Community Server - GPL.
Container database Healthy 
python_backend  |  * Serving Flask app 'app'
python_backend  |  * Debug mode: off
python_backend  | WARNING: This is a development server. Do not use it in a production deployment. Use a production WSGI server instead.
python_backend  |  * Running on all addresses (0.0.0.0)
python_backend  |  * Running on http://127.0.0.1:5000
python_backend  |  * Running on http://172.20.0.3:5000
python_backend  | Press CTRL+C to quit
python_backend  | 172.20.0.1 - - [09/May/2026 08:51:28] "GET / HTTP/1.1" 200 -
```

</details>

### Шаги 3 и 4
*Проверьте подключение к приложению*
Это можно сделать прописав команду `curl` или зайдя в браузер, можно сделать и то, и то

![Скриншот работы](screen.png)
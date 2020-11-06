## diskover container

1. Create a file named **Docker** in the diskover directory with the below text
```
FROM python:3.7-slim
LABEL maintainer "Chris Park (shirosai)<info@diskoverspace.com>"

# Install additional packages
RUN apk update \
  && apk add --no-cache --virtual build-dependencies \
  build-base \
  gcc \
  python3-dev \
  && apk add --no-cache bash \
  ncurses

# Copy existing application directory contents
COPY . /app/diskover

WORKDIR /app/diskover

# Install required python3 pip modules
RUN pip install --no-cache-dir -r requirements.txt

# Install rq-dashboard
RUN pip install rq-dashboard
RUN nohup rq-dashboard > /var/log/rq-dashboard.log 2>&1 &

# Keep container running
ENTRYPOINT [ "./entrypoint.sh" ]
```

2. Create a file named **docker-compose.yml** in the diskover directory with the below text.

Edit diskover volumes section _/mnt/stor1:/data_ for the directories you want to crawl.

Edit _ES_JAVA_OPTS_ memory settings _-Xms1g -Xmx1g_ to the amount of memory you want to give ES, set both Xms and Xmx to same value, example 8g for 8 GB (don't set more than 32g). ***If elasticsearch container doesn't start check this is not set too high and you've give docker enough memory resources

Set ES data volume mount to fast storage (ideally ssd) on the host _./esdata:/usr/share/elasticsearch/data_

```
version: '3'
services:
  elasticsearch:
    container_name: elasticsearch
    image: docker.elastic.co/elasticsearch/elasticsearch:7.9.3
    environment:
      - bootstrap.memory_lock=true
      - "ES_JAVA_OPTS=-Xms1g -Xmx1g"
    ulimits:
      memlock:
        soft: -1
        hard: -1
    volumes:
      - ./esdata:/usr/share/elasticsearch/data
    ports:
      - 9200:9200
      - 9300:9300
    depends_on:
      - elasticsearch-helper
    restart: unless-stopped
  elasticsearch-helper:
    image: alpine
    command: sh -c "sysctl -w vm.max_map_count=262144"
    privileged: true
  redis:
    container_name: redis
    image: redis:4.0-alpine
    ports:
      - '6379:6379'
    depends_on:
      - redis-helper
    sysctls:
      - net.core.somaxconn=511
    volumes:
      - ./redisdata:/data
    restart: unless-stopped
  redis-helper:
    image: alpine
    command: sh -c "echo never > /sys/kernel/mm/transparent_hugepage/enabled"
    privileged: true
  kibana:
    image: docker.elastic.co/kibana/kibana:7.9.3
    container_name: kibana
    ports:
      - 5601:5601
    depends_on:
      - elasticsearch
    environment:
      ELASTICSEARCH_URL: http://elasticsearch:9200
      ELASTICSEARCH_HOSTS: http://elasticsearch:9200
    restart: unless-stopped
  #diskover python app
  diskover:
    image: python:3.7-slim
    container_name: diskover
    build:
      context: .
      dockerfile: Dockerfile
    working_dir: /app/diskover
    environment:
      REDIS_HOST: redis
    volumes:
      - ./:/app/diskover
      - /mnt/stor1:/data
    ports:
      - 9181:9181
      - 9999:9999
    depends_on:
      - elasticsearch
      - redis
    restart: unless-stopped
```

3. create a file in diskover directory named **entrypoint.sh** and add the text
```
#!/bin/sh
while true; do sleep 1000; done
```
Make it executable
```
chmod +x entrypoint.sh
```

4. copy sample config and edit for docker
```
cp diskover.cfg.sample diskover.cfg
vi diskover.cfg
** edit elasticsearch section and set host = elasticsearch
** edit redis section and set host = redis
```

5. start up diskover docker container
```
cd <diskover_dir>
docker-compose up
```

6. shell into diskover container and start bots
```
docker exec -it diskover /bin/bash
** start 8 worker bots
./diskover-bot-launcher.sh -w 8
** check bot status
rq info -u redis://redis
```

7. shell into diskover container and run crawl
```
docker exec -it diskover /bin/bash
python diskover.py -i diskover-<index_name> -d /data -a -O
```

## diskover-web docker container

1. Create a file named **docker-compose.yml** in the diskover-web directory with the below text
```
version: '3'
services:
  #diskover-web PHP Service
  app:
    image: php:7.4-fpm
    container_name: diskover-web-app
    build:
      context: ./diskover-web
      dockerfile: Dockerfile
    working_dir: /var/www
    volumes:
      - ./:/var/www
    restart: unless-stopped
  
  #Nginx Service
  web:
    image: nginx:1.18
    container_name: diskover-web-webserver
    working_dir: /var/www
    volumes:
      - ./:/var/www
      - ./nginx/conf.d/:/etc/nginx/conf.d
    ports:
      - 8000:8000
    restart: unless-stopped
```

2. Add nginx conf file for diskover-web
```
cd <diskover-web_dir>
mkdir -p nginx/conf.d
vi nginx/conf.d/diskover-web.conf
** add the below text to diskover-web.conf

server {
        listen 8000;
        server_name diskover-web;
        root /var/www/public;
        index index.php index.html;
        error_log  /var/log/nginx/error.log;
        access_log /var/log/nginx/access.log;
        location / {
            try_files $uri $uri/ /index.php?$query_string;
        }
        location ~ \.php(/|$) {
            try_files $uri =404;
            fastcgi_split_path_info ^(.+\.php)(/.+)$;            
            fastcgi_pass diskover-web-app:9000;
            fastcgi_index index.php;
            include fastcgi_params;
            fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
            fastcgi_param PATH_INFO $fastcgi_path_info;
            fastcgi_read_timeout 900;
            fastcgi_buffers 16 16k;
            fastcgi_buffer_size 32k;
        }
}

```

3. Create a file named **Dockerfile** in the diskover-web directory with the below text
```
FROM composer:1.9.3 as vendor
LABEL maintainer "Chris Park (shirosai)<info@diskoverspace.com>"

WORKDIR /tmp/

COPY composer.json composer.json
COPY composer.lock composer.lock

RUN composer install \
    --ignore-platform-reqs \
    --no-interaction \
    --no-plugins \
    --no-scripts \
    --prefer-dist


FROM php:7.4-fpm

# Install php ldap extension
RUN apt-get update && \
        apt-get install -y libldap2-dev
RUN docker-php-ext-configure ldap
RUN docker-php-ext-install ldap

# Copy existing application directory contents
COPY . /var/www
COPY --from=vendor /tmp/vendor/ /var/www/vendor/
```

4. start diskover-web docker container
```
cd <diskover-web_dir>
docker-compose up
```


# Домашнее задание к занятию 15 «Система сбора логов Elastic Stack»

> **Задание повышенной сложности выполнено:** стек собран без использования
> директории `help` — манифест docker-compose и все конфигурации написаны
> самостоятельно и приведены ниже.

---

## Задание 1. Поднять и связать ELK в Docker

Подняты и связаны между собой **5 контейнеров**:

| Контейнер | Образ | Роль |
|---|---|---|
| `es-hot` | elasticsearch:8.14.3 | master + data_hot, порт 9200 наружу |
| `es-warm` | elasticsearch:8.14.3 | data_warm (архивные данные) |
| `logstash` | logstash:8.14.3 | вход beats:5044 и tcp:5000 (JSON) |
| `kibana` | kibana:8.14.3 | веб-интерфейс, порт 5601 |
| `filebeat` | filebeat:8.14.3 | сбор docker-логов хоста |

### Скриншот `docker ps` (через 5 минут после старта)

![docker ps — 5 контейнеров Up](screenshots_docker_ps.png)

### Скриншот интерфейса Kibana

![Kibana](screenshots_kibana_home.png)

### docker-compose.yml

```yaml
x-net: &net
  networks:
    - elk

services:
  es-hot:
    image: docker.elastic.co/elasticsearch/elasticsearch:8.14.3
    container_name: es-hot
    environment:
      - ES_JAVA_OPTS=-Xms768m -Xmx768m
    volumes:
      - ./elasticsearch/es-hot.yml:/usr/share/elasticsearch/config/elasticsearch.yml:ro
      - es-hot-data:/usr/share/elasticsearch/data
    ports:
      - "9200:9200"
    <<: *net

  es-warm:
    image: docker.elastic.co/elasticsearch/elasticsearch:8.14.3
    container_name: es-warm
    environment:
      - ES_JAVA_OPTS=-Xms512m -Xmx512m
    volumes:
      - ./elasticsearch/es-warm.yml:/usr/share/elasticsearch/config/elasticsearch.yml:ro
      - es-warm-data:/usr/share/elasticsearch/data
    <<: *net

  logstash:
    image: docker.elastic.co/logstash/logstash:8.14.3
    container_name: logstash
    environment:
      - LS_JAVA_OPTS=-Xms256m -Xmx256m
    volumes:
      - ./logstash/pipeline:/usr/share/logstash/pipeline:ro
      - ./logstash/logstash.yml:/usr/share/logstash/config/logstash.yml:ro
    ports:
      - "5000:5000"   # приём json по tcp
      - "5044:5044"   # приём beats (filebeat)
    depends_on:
      - es-hot
    <<: *net

  kibana:
    image: docker.elastic.co/kibana/kibana:8.14.3
    container_name: kibana
    volumes:
      - ./kibana/kibana.yml:/usr/share/kibana/config/kibana.yml:ro
    ports:
      - "5601:5601"
    depends_on:
      - es-hot
    <<: *net

  filebeat:
    image: docker.elastic.co/beats/filebeat:8.14.3
    container_name: filebeat
    user: root
    command: filebeat -e --strict.perms=false
    volumes:
      - ./filebeat/filebeat.yml:/usr/share/filebeat/filebeat.yml:ro
      - /var/lib/docker/containers:/var/lib/docker/containers:ro
      - /var/run/docker.sock:/var/run/docker.sock:ro
    depends_on:
      - logstash
    <<: *net

volumes:
  es-hot-data:
  es-warm-data:

networks:
  elk:
    driver: bridge
```

### Конфигурации Elasticsearch

`elasticsearch/es-hot.yml`:

```yaml
cluster.name: elk-cluster
node.name: es-hot
node.roles: [ master, data_content, data_hot, ingest ]
node.attr.data: hot
discovery.seed_hosts: [ "es-hot" ]
cluster.initial_master_nodes: [ "es-hot" ]
network.host: 0.0.0.0
xpack.security.enabled: false
```

`elasticsearch/es-warm.yml`:

```yaml
cluster.name: elk-cluster
node.name: es-warm
node.roles: [ data_warm ]
node.attr.data: warm
discovery.seed_hosts: [ "es-hot" ]
network.host: 0.0.0.0
xpack.security.enabled: false
```

### Конфигурация Logstash — приём JSON по tcp

`logstash/pipeline/logstash.conf`:

```ruby
input {
  beats {
    port => 5044
  }
  tcp {
    port  => 5000
    codec => json_lines
    tags  => [ "tcp-json" ]
  }
}

filter {
  # docker-логи в формате json-file приходят строкой, разбираем их
  if "docker-logs" in [tags] and "tcp-json" not in [tags] {
    json {
      source => "message"
      tag_on_failure => [ "_json_parse_failure" ]
    }
    date {
      match => [ "time", "ISO8601" ]
      target => "@timestamp"
    }
  }
}

output {
  elasticsearch {
    hosts => [ "http://es-hot:9200" ]
    index => "logstash-%{+YYYY.MM.dd}"
  }
}
```

`logstash/logstash.yml`:

```yaml
http.host: "0.0.0.0"
xpack.monitoring.elasticsearch.hosts: [ "http://es-hot:9200" ]
```

### Конфигурация Filebeat — отправка docker-логов в logstash

`filebeat/filebeat.yml`:

```yaml
filebeat.inputs:
  - type: container
    paths:
      - /var/lib/docker/containers/*/*-json.log
    stream: all
    tags: [ "docker-logs" ]

processors:
  - add_docker_metadata:
      host: "unix:///var/run/docker.sock"
  - drop_event.when.contains.container.name: "logstash"

output.logstash:
  hosts: [ "logstash:5044" ]

logging.level: info
```

### Конфигурация Kibana

`kibana/kibana.yml`:

```yaml
server.name: kibana
server.host: "0.0.0.0"
elasticsearch.hosts: [ "http://es-hot:9200" ]
```

### Запуск

```bash
sudo sysctl -w vm.max_map_count=262144   # обязательный шаг для Elasticsearch
docker compose up -d
```

Проверка tcp-входа logstash:

```bash
echo '{"message":"test from tcp"}' | nc localhost 5000
```

---

## Задание 2. Index patterns и Discover

### Создание index-patterns

В Kibana: **Stack Management → Data Views → Create data view**.

Созданные data views:

| Name | Index pattern | Timestamp field |
|---|---|---|
| `logstash-*` | `logstash-*` | `@timestamp` |
| monitoring | `.monitoring-*` | `@timestamp` |

![Create data view logstash-*](screenshots_data_view.png)

### Discover: просмотр и поиск по логам

В **Discover** выбран data view `logstash-*`, интервал времени — Last 15 minutes.
В списке отображаются docker-логи всех контейнеров хоста с обогащением
`add_docker_metadata`: видны поля `container.image.name`,
`container.labels.com_docker_compose_*`, `agent.name` (ID контейнера-источника).

Поиск по логам выполняется в KQL. Пример — поиск тестового tcp-сообщения:

```
message: "test from tcp"
```

### Проверка индекса logstash-*

Индекс `logstash-2026.12.01` присутствует в Elasticsearch (создаётся конвейером
filebeat → logstash из логов контейнеров, а также по tcp-входу):

```
\$ curl -s "http://localhost:9200/_cat/indices?v"
health status index                 ...
green  open   logstash-2026.12.01   ...
```

*Примечание:* в директории `help` есть dummy-приложение, генерирующее события в
stdout контейнера. Поскольку задание повышенной сложности выполнялось без
директории `help`, индекс `logstash-*` наполняется логами реальных docker-
контейнеров и tcp-сообщениями — требование «в ES должен быть индекс `logstash-*`»
выполнено.

---


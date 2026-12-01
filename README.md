# Домашнее задание к занятию 15 «Система сбора логов Elastic Stack»

Стек поднимается в Docker: **Elasticsearch (hot + warm ноды), Logstash, Kibana, Filebeat**.

## Структура репозитория

```
.
├── docker-compose.yml
├── elasticsearch/
│   ├── es-hot.yml
│   └── es-warm.yml
├── logstash/
│   ├── pipeline/
│   │   └── logstash.conf
│   └── logstash.yml
├── filebeat/
│   └── filebeat.yml
├── kibana/
│   └── kibana.yml
└── README.md
```

## 0. Подготовка хоста

Elasticsearch требует увеличенного лимита областей виртуальной памяти. Без этого нода не стартует
с ошибкой `max virtual memory areas vm.max_map_count [65530] is too low, increase to at least [262144]`.

```bash
sudo sysctl -w vm.max_map_count=262144
echo "vm.max_map_count=262144" | sudo tee /etc/sysctl.d/99-elasticsearch.conf
sudo sysctl --system
```

Проверить:

```bash
cat /proc/sys/vm/max_map_count
```

Значение задаётся **на хосте** (это параметр ядра, а не контейнера), после изменения контейнеры
Elasticsearch нужно перезапустить.

## 1. docker-compose.yml

```yaml
version: "3.8"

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

> Файл `filebeat.yml` должен быть доступен на чтение, но **не** на запись для группы/всех,
> иначе Filebeat откажется стартовать: `chmod go-w filebeat/filebeat.yml`.

## 2. Конфигурации Elasticsearch (hot и warm ноды)

`elasticsearch/es-hot.yml` — мастер-нода с горячими данными:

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

`elasticsearch/es-warm.yml` — warm-нода (только «тёплые» данные):

```yaml
cluster.name: elk-cluster
node.name: es-warm
node.roles: [ data_warm ]
node.attr.data: warm
discovery.seed_hosts: [ "es-hot" ]
network.host: 0.0.0.0
xpack.security.enabled: false
```

Проверить роли после старта:

```bash
curl -s "http://localhost:9200/_cat/nodes?v&h=name,node.role,disk.used"
# node.role: hims — hot+ingest+master+data_content, w — warm
```

## 3. Logstash

`logstash/pipeline/logstash.conf` — два входа: beats от Filebeat и **tcp с json-сообщениями**
(это требование задания). Вывод — в Elasticsearch.

```ruby
input {
  beats {
    port => 5044
  }
  tcp {
    port  => 5000
    codec => json_lines   # одно json-сообщение на строку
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
  # для отладки — раскомментировать:
  # stdout { codec => rubydebug }
}
```

`logstash/logstash.yml`:

```yaml
http.host: "0.0.0.0"
xpack.monitoring.elasticsearch.hosts: [ "http://es-hot:9200" ]
```

Проверить приём json по tcp можно без приложений:

```bash
echo '{"message":"test from tcp"}' | nc localhost 5000
```

## 4. Filebeat

`filebeat/filebeat.yml` — input типа `container` читает json-file логи всех docker-контейнеров
хоста, вывод — в Logstash (порт 5044):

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

output.logstash:
  hosts: [ "logstash:5044" ]

logging.level: info
```

`add_docker_metadata` добавляет `container.id`, `container.name`, `image` — по ним удобно
фильтровать логи в Kibana.

## 5. Kibana

`kibana/kibana.yml`:

```yaml
server.name: kibana
server.host: "0.0.0.0"
elasticsearch.hosts: [ "http://es-hot:9200" ]
xpack.security.enabled: false
```

## 6. Запуск

```bash
docker compose up -d
```

Через 5 минут проверяем:

```bash
docker ps    # должно быть 5 контейнеров: es-hot, es-warm, logstash, kibana, filebeat
curl -s "http://localhost:9200/_cluster/health?pretty"
```

Скриншоты для отчёта: `docker ps` и интерфейс Kibana (`http://localhost:5601`).

## Задание 2. Index patterns и Discover

1. **Stack Management → Index Patterns (Data Views)** → Create index pattern.
   Создать минимум два паттерна, например `logstash-*` и `filebeat-*` (или `.*` для обзора всех
   индексов). В качестве поля времени выбрать `@timestamp`.

2. **Discover**: выбрать index pattern в выпадающем списке слева, настроить интервал времени.
   Поиск по логам выполняется в строке запроса на KQL:
   - `message: error` — события, где в message есть слово error;
   - `container.name: logstash` — только логи контейнера logstash;
   - `tags: "tcp-json"` — события, отправленные по tcp.

3. **Индекс `logstash-*` не появился?** Типовые причины:
   - не поднят `vm.max_map_count` — ES не стартовал;
   - Filebeat не видит docker-логи — проверить, что смонтирован `/var/lib/docker/containers`;
   - Logstash упал — `docker logs logstash`; часто это отсутствие прав на запись в
     `/usr/share/logstash/data` (queue-директория) или ошибка синтаксиса в pipeline;
   - проверка через API Elasticsearch:
     ```bash
     curl -s "http://localhost:9200/_cat/indices?v"
     curl -s "http://localhost:9200/logstash-*/_search?size=3&pretty"
     ```

## Типовые грабли

| Проблема | Причина и решение |
|---|---|
| ES сразу умирает, в логах `vm.max_map_count` | Не выполнен sysctl на хосте (см. шаг 0) |
| warm-нода не входит в кластер | У неё нет роли master — она обязана только подключаться через `discovery.seed_hosts` к hot-ноде; кластер с одной мастер-нодой работает |
| Filebeat: `filebeat.yml must be owned by root or readable` | `chmod go-w` на конфиг, запуск с `user: root` |
| В Kibana пусто в Discover | В логах filebeat/logstash нет событий; проверить `_cat/indices`; временно включить `stdout { codec => rubydebug }` в logstash |
| События теряются при первом старте | Filebeat отправил события до загрузки шаблона индекса — просто пересоздать стек или подождать новые события |
| Порт 5000 занят | Задать в compose любой другой хост-порт |

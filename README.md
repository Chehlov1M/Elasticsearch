# Учебный стенд ELK (Elasticsearch + Logstash + Kibana) на Docker Compose

Централизованный сбор и анализ логов Docker-контейнеров: filebeat читает логи всех контейнеров с хоста, отправляет их в Logstash, тот парсит и складывает в Elasticsearch, а Kibana предоставляет интерфейс для поиска и визуализации. Дополнительно настроен TCP-вход на порту 5000 для приёма структурированных сообщений (JSON) напрямую.

## Архитектура

    ┌─────────────┐    beats (5044)    ┌──────────┐    HTTP 9200    ┌─────────┐
    │  filebeat   │ ─────────────────▶ │ logstash │ ──────────────▶ │ es-hot  │◀──┐
    └─────────────┘                    └──────────┘                 └─────────┘   │
           ▲                          ▲  ▲ 5000 (tcp, JSON)            ▲           │
           │                          │                               │ HTTP 9200 │
    docker.sock +                     │                               │       ┌───┴─────┐
    /var/lib/docker/containers        └───────────────────────────────┼───────│ kibana  │
                                      (monitoring)                    └───────└─────────┘

    Дополнительно: es-warm (узел только с ролью data_warm, кластер elk-cluster)

## Состав

- **Elasticsearch 8.14.3** — две ноды: `es-hot` (master, data_hot, порт 9200 наружу) и `es-warm` (data_warm, только внутри сети);
- **Logstash 8.14.3** — вход beats:5044 и tcp:5000 (codec json_lines), вывод в индекс `logstash-%{+YYYY.MM.dd}`;
- **Filebeat 8.14.3** — чтение JSON-логов Docker (`*-json.log`) + `add_docker_metadata`;
- **Kibana 8.14.3** — веб-интерфейс на порту 5601.


## Запуск

```bash
# 1. Настройка системы (обязательно для Elasticsearch)
sudo sysctl -w vm.max_map_count=262144

# 2. Запуск стека
docker compose up -d

# 3. Проверка (через 2–3 минуты)
docker ps
curl -s "http://localhost:9200/_cluster/health?pretty"
```

Kibana доступна на http://localhost:5601 (первая загрузка может занять 1–2 минуты).

## Проверка конвейера

Тестовое сообщение через TCP-вход:

```bash
echo '{"message":"test from tcp"}' | nc localhost 5000
```

Затем в Kibana: Stack Management → Data Views → Create data view
(Name: `logstash-*`, Index pattern: `logstash-*`, Timestamp field: `@timestamp`),
после чего в Discover (интервал Last 15 minutes) появится событие — его можно найти
KQL-запросом `message: "test from tcp"`.

Индексы и состояние кластера:

```bash
curl -s "http://localhost:9200/_cat/indices?v"
```

## Возникшие проблемы и их решение

### 1. Kibana падает с ошибкой валидации конфигурации

**Симптом:** контейнер kibana в статусе `Exited (1)`, в логах:
`FATAL Error: [config validation of [xpack.security].enabled]: definition for this key is missing`.

**Причина:** в Kibana 8.x ключ `xpack.security.enabled` в конфиге не поддерживается —
настройка безопасности задаётся только на стороне Elasticsearch.

**Решение:** удалить строку `xpack.security.enabled: false` из `kibana/kibana.yml`
(в конфигах Elasticsearch она остаётся — там она отключает аутентификацию):

```bash
sed -i '/xpack.security.enabled/d' kibana/kibana.yml
docker compose up -d kibana
```

### 2. Петля обратной связи filebeat → logstash

**Симптом:** logstash стабильно работает 1–2 минуты, после чего тонет в шторме
`Error parsing json` и завершается (в том числе по OOM, exit code 137). Логи растут
экспоненциально: каждое сообщение содержит предыдущее.

**Причина:** filebeat собирает логи ВСЕХ контейнеров, включая сам logstash.
Logstash пишет свои сообщения в stdout не в формате JSON, наш json-фильтр не может
их распарсить и пишет WARN в свой же лог — который снова собирает filebeat. Замкнутый
круг с лавинообразным ростом.

**Решение:** отбрасывать события из контейнера logstash на стороне filebeat:

```yaml
processors:
  - add_docker_metadata:
      host: "unix:///var/run/docker.sock"
  - drop_event.when.contains.container.name: "logstash"
```

После правки конфига: `docker compose restart filebeat`.

**Диагностика:** счётчик свежих ошибок за последние 3 минуты —
`docker logs logstash --since 3m 2>&1 | grep -c "Error parsing json"`. Значение `0`
и стабильный статус `Up` подтверждают, что петля разорвана.

### 3. Очистка индексов после инцидента

За время существования петли в индексы попал мусор (вложенные сообщения с
нарастающими кавычками). Чистый перезапуск индексации:

```bash
curl -X DELETE "localhost:9200/logstash-*"
echo '{"message":"test from tcp"}' | nc localhost 5000
```

## Остановка

```bash
docker compose down        # тома с данными Elasticsearch сохраняются
docker compose down -v     # ПОЛНОСТЬЮ удалить и данные (осторожно)
```

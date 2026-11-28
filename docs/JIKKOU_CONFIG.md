path: ~/projects/pg-cdc/docs/JIKKOU_CONFIG.md
descripton:
Конфигурация jikkou: два файла с разными ролями.
contexts.json выбирает активную конфигурацию, application.conf описывает подключение к Connect.


----------

Цепочка загрузки: `JIKKOUCONFIG` (env в compose) → `contexts.json` → поле `configFile` → `application.conf` → `clusters[]`.
Манифесты коннекторов ссылаются на имя кластера из `application.conf` через label `kafka.jikkou.io/connect-cluster`.

## Выбор конфигурации (contexts.json)

```bash
cat docker/jikkou/contexts.json
```
```json
{
  "currentContext": "local",
  "local": {
    "configFile": "/work/application.conf",
    "configProps": {}
  }
}
```

JSON-файл контекстов — аналог kubeconfig. `currentContext` указывает активный контекст,
`configFile` — путь к HOCON-конфигу внутри контейнера. Позволяет переключаться между
окружениями (`jikkou config use-context`), не правя сам HOCON.
Путь к этому файлу задаётся переменной `JIKKOUCONFIG` в docker-compose.yml.

## Подключение к кластерам (application.conf)

```bash
cat docker/jikkou/application.conf
```
```bash
jikkou {
  # Отключаем провайдеры, которые нам не нужны,
  # чтобы CLI не пытался коннектиться к Kafka/Schema Registry
  provider.kafka.enabled = false
  provider.schemaregistry.enabled = false

  provider.kafkaconnect {
    enabled = true
    type = io.jikkou.kafka.connect.KafkaConnectExtensionProvider
    config = {
      clusters = [
        {
          name = "local"                    # это имя пойдёт в label манифестов
          url = "http://connect:8083"       # docker-сеть, не localhost!
          authMethod = none
        }
      ]
    }
  }
}
```

HOCON-конфиг провайдеров. Ключевые моменты:
- `type` обязателен — без него jikkou регистрирует провайдер с **отключёнными** расширениями (контроллер и коллектор не работают);
- `provider.kafka.enabled = false` и `schemaregistry.enabled = false` — иначе CLI ждёт брокер на localhost:9092 и падает по таймауту;
- `clusters[].name` — то самое имя, которое указывается в label манифестов;
- `url` использует docker-сеть (`connect`), а не `localhost` — jikkou работает в контейнере.
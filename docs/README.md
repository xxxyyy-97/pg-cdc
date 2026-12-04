# Архитектура и инфраструктура pg-cdc

> [!CAUTION]
> Все файлы в этом каталоге сгенерированы автоматически.
> Не редактируйте их вручную!
> > Чтобы обновить документацию, ознакомьтесь с  [docs-gen](https://github.com/xxxyyy-97/docs-gen), измените исходные файлы или `docs.yml`, затем запустите:
> >
> > ```bash
> > uv run docs-gen --config docs/docs.yml
> > ```

Этот набор документов предоставляет полный технический контекст системы 
Change Data Capture на базе PostgreSQL, Kafka и Debezium.

Используйте его как источник истины при работе с LLM-агентами.

## Содержание

| Файл | Описание |
| --- | --- |
| [INFRASTRUCTURE.md](./INFRASTRUCTURE.md) | в этом файле раскрыта инфраструктура проекта. |
| [DEBEZIUM.md](./DEBEZIUM.md) | В этом файле описаны debezium-коннекторы. |
| [JOURNAL.md](./JOURNAL.md) | Журнал cdc.orders_hist: смысл полей, выбор версии строки, готовые запросы. DDL журнала — в INFRAS... |
| [JIKKOU_CONFIG.md](./JIKKOU_CONFIG.md) | Конфигурация jikkou: два файла с разными ролями. contexts.json выбирает активную конфигурацию, ap... |
| [JIKKOU_OPS.md](./JIKKOU_OPS.md) | Управление debezium-коннекторами через jikkou (GitOps): жизненный цикл, статус, дрейф. Манифесты:... |
| [PROJECT_TREE.md](./PROJECT_TREE.md) | в этом файле сохранена структура проекта pg-cdc. |

---
*Последняя генерация: 2026-12-04 16:13*
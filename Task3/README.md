# Task3. Целевая архитектура данных и аналитическая платформа

## Что в решении

- Целевая архитектура данных через 12 месяцев.
- Сравнение DWH на PostgreSQL, Data Lakehouse и Data Mesh.
- Обоснование гибридного подхода.
- Роль Apache Iceberg и Trino.
- Пайплайны данных, включая batch, CDC и streaming.
- Аналитическая модель «звезда».
- Доменные data products.

## Ключевое решение

Выбран **гибридный подход**:

- **DWH** — согласованные данные, регламентированная отчётность, BI;
- **Data Lakehouse** — история, события, ML; объектное хранилище — документы, выгрузки, архивы (слой хранения Lakehouse);
- **Data Mesh-элементы** — 3–5 доменных data products, федеративное управление и контракты;
- **MDM** — золотые записи клиентов и справочников;
- **DataHub** — каталог, lineage, владельцы;
- **Airflow** — оркестрация batch/ELT;
- **Kafka/CDC** — изменения и события.

## Состав

- `target-data-architecture.md`
- `architecture-options.md`
- `dwh-lakehouse.md`
- `data-pipelines.md`
- `analytical-model.md`
- `data-products.md`
- `diagrams/`

# Управление потоками данных

| Источник | Приёмник | Сущность | Действие | Формат | Частота | Тип обмена | SLA | Владелец | Контроль качества | Безопасность | Мониторинг |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Клиент | FU/RB CRM | Обращение | Create | JSON | Near real-time | Sync | 5 мин | Клиентский домен | Обязательные поля, дубли | TLS, RBAC | Лаг, ошибки |
| RB CRM | MDM | Клиент | Create/Update/Deduplicate | JSON | Near real-time | Async | 5 мин | Data Office | Дубли, обязательные поля, ИНН | TLS, маскирование, RBAC | Лаг, ошибки, дубли |
| FU CRM | MDM | Клиент | Update/Enrich | JSON | Near real-time | Async | 5 мин | CRM-домен | Формат телефона/email, дубли | TLS, RBAC | Лаг, отклонённые записи |
| MDM | FU/RB CRM | Клиент | Read/Update | JSON | Near real-time | Async | 5 мин | Data Office | Полнота золотой записи | TLS, RBAC | Доставка, ошибки |
| RB Core | DWH | Договор, счёт, платёж | Create/Update | Avro/JSON | 15 мин | CDC | 15 мин | Core-домен | Сверка количества и сумм | mTLS, RBAC | Лаг CDC, расхождения |
| FU Core | DWH | Договор, счёт, платёж | Create/Update | Avro/JSON | 15 мин | CDC | 15 мин | Core-домен | Сверка количества и сумм | mTLS, RBAC | Лаг CDC, расхождения |
| FU/RB Cards | DWH / S3 archive | Карта, карточная операция | Create | Avro/JSON | 1 мин | Streaming | 5 мин | Cards-домен | Уникальность operation_id | TLS, токенизация | Лаг, ошибки схемы |
| FU/RB Loans | DWH | Кредит, платёж | Create/Update | Avro/JSON | 1 час | CDC/Batch | 1 час | Loans-домен | Сверка портфеля | mTLS, RBAC | Свежесть, расхождения |
| MDM/reference | DWH, CRM, Core | Продукт, справочник | Read/Update | JSON | 1 час | Async/Batch | 1 час | Data Office | Полнота маппинга | TLS, RBAC | Ошибки маппинга |
| DWH | BI | Витрины | Read | SQL/Parquet | По расписанию | Batch | 08:00 | BI-домен | Сверка метрик | RBAC, маскирование | SLA, ошибки |
| BI | Регулятор | Регуляторная отчётность | Aggregate | XML/CSV | По регламенту | Batch | По регламенту | Финансовый департамент | Полнота, контрольные суммы | Шифрование, аудит | Статус выгрузки |
| Integration Layer | DataHub | Метаданные, lineage | Create/Update | JSON | Near real-time | Async | 15 мин | Data Office | Полнота метаданных | RBAC | Ошибки каталога |
| CRM | DataHub | Метаданные обращений, lineage | Create/Update | JSON | Near real-time | Async | 15 мин | Клиентский домен | Полнота метаданных и lineage | RBAC | Ошибки каталога |

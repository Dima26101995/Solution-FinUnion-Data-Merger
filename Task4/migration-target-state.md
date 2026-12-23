# Целевое состояние после миграции (12 месяцев)

| Вопрос | Что описать |
|---|---|
| Какие системы остаются | FU Core, FU Cards, FU Loans, FU CRM, MDM Customer Hub, Consent Service, Integration Layer, Kafka, DWH, Data Lakehouse (S3 + Iceberg + Trino), Airflow, BI + семантический слой, DataHub |
| Какие системы выводятся | RB Core, RB Cards, RB Loans, RB CRM, RB DWH, RB BI, legacy point-to-point-интеграции; после сверки — перевод в read-only и вывод |
| Какие данные мигрируются | Клиенты, контакты, согласия, справочники, продукты и тарифы, договоры, счета, карты, операции, кредиты, платежи, обращения; исторические данные RB DWH и архивы |
| Какие потоки переключаются | Потоки RB CRM/Core/Cards/Loans → Integration Layer/Kafka → MDM/DWH/Lakehouse переводятся на FU CRM/Core/Cards/Loans → Integration Layer/Kafka → MDM/DWH/Lakehouse; золотая запись MDM → CRM; отчётность RB DWH/BI → DWH/BI; метаданные → DataHub |
| Какие критерии подтверждают завершение | Единый `customer_id` в MDM; дубли не выше порога; все счета и договоры сопоставлены с клиентом; управленческая и регуляторная отчётность сверена; история доступна в DWH/Lakehouse; BI-метрики совпадают с эталоном; data products имеют контракты и SLA; RB-системы не являются мастером; DataHub содержит владельцев и lineage; ПДн защищены, доступ ролевой; legacy выведен и не получает новых запросов |

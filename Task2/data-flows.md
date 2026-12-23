# Основные потоки данных

Промежуточное состояние — 3 месяца. Потоки между системами-источниками и целевыми компонентами идут через Integration Layer; прямые чтения чужих БД запрещены. Внутренние процессы на DFD (агрегация, архивирование, синхронизация справочников, сбор метаданных) — часть обработки данных.

| № | Источник | Приёмник | Сущности | Действие | Режим | Зачем нужен |
|---|---|---|---|---|---|---|
| 0 | Клиент | FU/RB CRM | Обращение | Create | Sync | Вход обращения через процесс «Принять обращение» |
| 1 | RB CRM | MDM Customer Hub | Клиент | Create / Update / Deduplicate | Async, near real-time | Золотая запись клиентов RetailBank |
| 2 | FU CRM | MDM Customer Hub | Клиент, контакты | Update / Enrich | Async, near real-time | Актуализация и обогащение клиентского профиля |
| 3 | MDM Customer Hub | FU CRM, RB CRM | Клиент, золотая запись | Read / Update | Async, near real-time | Единый профиль для менеджеров |
| 4 | RB Core | DWH | Договор, счёт, платёж | Create / Update | CDC / batch | Управленческая отчётность по RetailBank |
| 5 | FU Core | DWH | Договор, счёт, платёж | Create / Update | CDC / batch | Управленческая отчётность по FinUnion |
| 6 | FU/RB Cards | DWH / S3 archive | Карта, карточная операция | Create | Streaming / CDC | История операций; Lakehouse — в целевом состоянии |
| 7 | FU/RB Loans | DWH | Кредит, платёж | Create / Update | CDC / batch | Кредитный портфель и риск |
| 8 | MDM / reference hub | DWH, CRM, Core | Продукт, справочник | Read / Update | Async / batch | Единые коды и продукты |
| 9 | DWH | BI | Витрины | Read | Batch | Дашборды и управленческая отчётность |
| 10 | BI | Регулятор | Регуляторная отчётность | Aggregate | Batch | Внешняя отчётность; BI формирует отчёт из витрин DWH |
| 11 | Integration Layer | DataHub | Метаданные, lineage | Create / Update | Async | Каталог, владельцы, происхождение |
| 12 | CRM | DataHub | Метаданные обращений, lineage | Create / Update | Async | Каталог и lineage по обращениям |



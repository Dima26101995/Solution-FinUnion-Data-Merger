# BIAN-маппинг

BIAN используется как отраслевая референсная модель: помогает унифицировать терминологию, определить границы владения, найти пересечения между FinUnion и RetailBank и подготовить целевые домены и data products. Это не обязательная схема "один к одному".

| Сущность | Возможная область BIAN | Зачем это нужно |
|---|---|---|
| Клиент | Party Data Management | Единый подход к клиентским данным и границам клиентского домена |
| Договор | Customer Agreement | Унификация договорных отношений |
| Счёт | Current Account / Savings Account / Term Deposit | Единая модель счетов и продуктов |
| Карта | Card Management / Card Authorisation | Границы карточного домена |
| Кредит | Consumer Loan / Corporate Loan | Унификация кредитных продуктов и портфеля |
| Операция | Position Keeping / Transaction Processing | Единая модель операций и остатков |
| Платёж | Payment Execution / Payment Order | Границы платёжного домена |
| Продукт | Product Directory / Product Inventory | Единый продуктовый каталог и тарифы |
| Согласие | Party Consent / Party Data Management | Управление согласиями и коммуникациями |
| Обращение | Servicing Order | Клиентский сервис и обращения |

Справочник относится к Reference Data и не включён в 10 строк как поддерживающая сущность.

## Как BIAN помогает

1. **Терминология.** FinUnion и RetailBank называют одинаковые объекты по-разному; BIAN даёт общий язык.
2. **Границы владения.** Домены помогают понять, какая команда отвечает за клиента, счёт, карту, кредит и платёж.
3. **Пересечения.** Сопоставление показывает, где системы дублируют функции: FU Core/RB Core -> Current Account, FU Cards/RB Cards -> Card Management, FU CRM/RB CRM -> Party Data Management, FU Loans/RB Loans -> Consumer/Corporate Loan.
4. **Целевые домены и data products.** На основе BIAN определяются будущие домены и продукты данных: Customer 360, Accounts, Cards, Loans, Payments.

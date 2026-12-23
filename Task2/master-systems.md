# Мастер-системы

| Сущность | Источники As-Is | Мастер-система на 3 месяца | Целевая мастер-система | Связь с BIAN | Обоснование |
|---|---|---|---|---|---|
| Клиент | FU CRM, RB CRM, FU Core, RB Core, FU Cards, RB Cards, FU Loans, RB Loans | MDM Customer Hub | MDM Customer Hub | Party Data Management | Нужна золотая запись и дедупликация клиентов |
| Договор | FU Core, RB Core, FU Loans, RB Loans | FU Core / RB Core (каждый для своих) | FU Core | Customer Agreement | Нельзя объединить все договоры одним шагом |
| Счёт | FU Core, RB Core | FU Core / RB Core (каждый для своих) | FU Core | Current Account | Финансовая корректность и ACID |
| Карта | FU Cards, RB Cards | FU Cards / RB Cards | FU Cards | Card Management | Профильные карточные системы |
| Кредит | FU Loans, RB Loans | FU Loans / RB Loans | FU Loans | Consumer/Corporate Loan | Профильные кредитные системы |
| Операция | FU Core, RB Core, FU Cards, RB Cards | Профильные системы (Core/Cards) | FU Core / FU Cards | Position Keeping | Операционные факты нельзя переписывать в MDM |
| Платёж | FU Core, RB Core, FU Cards, RB Cards | Профильные системы (Core/Cards) | FU Core / FU Cards | Payment Execution | Платёжное поручение ведётся в Core/Cards |
| Продукт | FU Core, RB Core, FU Cards, FU Loans, продуктовые каталоги FU/RB | MDM / продуктовый каталог | MDM / продуктовый каталог | Product Directory | Нужна единая продуктовая линейка |
| Согласие | FU CRM, RB CRM | FU CRM / RB CRM (контур согласий) | Consent Service | Party Consent | Юридически значимое основание обработки ПДн |
| Обращение | FU CRM, RB CRM | FU CRM / RB CRM (каждая для своих) | FU CRM | Servicing Order | Переходный период, единая CRM позже |
| Справочник | FU CRM, RB CRM, FU Core, RB Core, FU Cards, RB Cards, FU Loans, RB Loans, продуктовые каталоги | MDM / reference hub | MDM / reference hub | Reference Data | Единые коды и значения |

MDM назначен мастером только для клиента, продукта и справочников. Счета, карты, кредиты и операции остаются в профильных банковских системах. BIAN-домены определяют границы: Party Data Management — клиентские данные, Current Account / Card Management / Consumer Loan — счётные, карточные и кредитные, Payment Execution — платёжные.

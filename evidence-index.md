# Указатель свидетельств

Первичный источник — выданный с заданием статический пакет «Практикум». Нумерация сохранена. [Реестр выводов](report.md#5-реестр-выводов)

| Пункт | Что проверить в исходном материале | Связь |
|---|---|---|
| E1 | Состав системы, пределы middleware, группы, владельцы и роли | Схема, матрица, R1–R3, R7 |
| E2.1 | Сессия, ответ 401, удаление при выходе | Раздел 4, Q1 |
| E2.2 | Между поиском по ID и ответом 200 нет проверки прав | R1, R8 |
| E2.3 | Условие teacher и передача grade | R2, R3 |
| E3.1 | Склейка title с текстом SQL | R4 |
| E3.2 | Передача title в innerHTML | R5 |
| E3.3 | Лимит, внутреннее имя, обработчик выдачи | Q2 |
| E4.1 | Полный обработчик POST, сессия и SameSite | R6, Q3 |
| E4.2 | Контракт PATCH и семантика updateUser | R7 |
| E4.3 | Поля примера ответа, ограничения HTTPS и CORS | R8 |
| E4.4 | Заявление об ограничении частоты | Q4 |
| E5.1 | Состав записи по шаблону журнала | R9, R10 |
| E5.2 | Доступность формы, доля 5xx и период копирования | R11, Q5–Q6 |
| E5.3 | Состав проверок CI | R12 |

## Методические материалы OWASP

Справочные рекомендации поясняют меры защиты. Факты о модели взяты только из E1–E5.

- [Авторизация](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
- [Параметризация SQL](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
- [Вывод данных и XSS](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
- [Защита от CSRF](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
- [Безопасность REST](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html)
- [Журналирование](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)

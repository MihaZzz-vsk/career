# Опыт работы

<a id="erp"></a>
## ERP-система бронирования для деловой авиации

**Компания ПО для деловой авиации (NDA)** | *более 10 лет (2016 – н.в.)*

- **Роль**: Senior-разработчик backend, desktop и Web API
- **О проекте**: сквозная разработка backend и desktop для комплексной ERP-системы, автоматизирующей бронирование рейсов, управление флотом и внутренние операции компании.
- **Ключевой вклад**: построил полный слой доступа к данным (DAL) и менеджеры бизнес-логики, разработал два RESTful Web API для мобильных приложений, сопровождал desktop-клиент, писал скрипты миграций для SQL Server, автоматизировал фоновые задачи через Windows Services и разрабатывал отчёты на SSRS.

---
*Главные дашборды: бронирование и биллинг*
![Dashboards](./assets/mosquito/mosquito-1.png)

---
*Редактор биллинга для котировок*
![Billing Quotation](./assets/mosquito/mosquito-2.png)

---
*Добавление строк инвойса через Flight Wizard*
![Flight Wizard](./assets/mosquito/mosquito-3.png)


---
<a id="rest-api"></a>
# Перенос legacy-интеграции с бухгалтерией на .NET 8 REST API

- **Роль**: Senior .NET Backend Developer
- **О проекте**: миграция legacy-интеграции с бухгалтерской системой, построенной на WCF, в современный RESTful Web API на .NET 8.0 с архитектурой Clean Architecture.
- **Ключевой вклад**: заменил устаревшие WCF-сервисы и проприетарные библиотеки на развязанный REST API, сохранив полную совместимость с legacy-базой бухгалтерии для новых проектов компании.

```mermaid
graph LR
    A[New Company Apps] -->|REST / JSON| B[.NET 8 Web API<br/>Clean Architecture]
    C[Aviation ERP] -->|REST / JSON| B
    B -->|Legacy Libraries / Adapters| D[(Legacy Accounting DB)]
```

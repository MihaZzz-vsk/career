# Work Experience

<a id="erp"></a>
## ERP System for Private Aviation Booking

**Private Aviation Software Company (NDA)** | *10+ years (2016 – Present)*

- **Role**: Senior Backend, Desktop & Web API Developer
- **Overview**: End-to-end backend and desktop development for a comprehensive ERP system automating flight bookings, fleet management, and internal operations.
- **Key Contributions**: Built the full DAL and business logic managers, created two RESTful Web APIs for mobile apps, maintained the desktop client, authored SQL Server migration scripts, automated jobs via Windows Services, and developed SSRS reports.

---
*Main Dashboards: booking and billing*
![Dashboards](./assets/mosquito/mosquito-1.png)

---
*Billing editor for quotations*
![Billing Quotation](./assets/mosquito/mosquito-2.png)

---
*Add invoice lines form Flight Wizard*
![Flight Wizard](./assets/mosquito/mosquito-3.png)


---
<a id="rest-api"></a>
# Legacy Accounting Integration Port to .NET 8 REST API

- **Role**: Senior .NET Backend Developer
- **Overview**: Migrated a legacy WCF-based accounting integration to a modern RESTful Web API built with .NET 8.0 and Clean Architecture.
- **Key Contributions**: Replaced outdated WCF services and proprietary libraries with a decoupled REST API while preserving full compatibility with the legacy accounting database for new company projects.

```mermaid
graph LR
    A[New Company Apps] -->|REST / JSON| B[.NET 8 Web API<br/>Clean Architecture]
    C[Aviation ERP] -->|REST / JSON| B
    B -->|Legacy Libraries / Adapters| D[(Legacy Accounting DB)]
```

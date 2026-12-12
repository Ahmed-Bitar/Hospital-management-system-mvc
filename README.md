# Hospital Management System (ASP.NET Core MVC)

A full-stack **Hospital Management System** developed using **ASP.NET Core MVC** and **Entity Framework Core**, designed to streamline hospital operations, patient medical records, appointments, and role-based staff workflows.

## Key Modules & Features
- **Authentication & Role-Based Access Control:** Dedicated management workflows for **Admins**, **Doctors**, and **Nurses**.
- **Appointment Scheduling:** Manage patient appointments and doctor schedules.
- **Medical & Surgical Records:** Track patient medical history, surgical operations, post-surgery patient conditions, birth records, and prescriptions.
- **Reporting:** Generate operational and medical reports.
- **Database & Persistence:** Built with **Entity Framework Core** and **SQL Server** using Code-First Migrations.

## Tech Stack
- **Framework:** ASP.NET Core MVC (.NET)
- **Language:** C#
- **ORM & Database:** Entity Framework Core, SQL Server
- **Frontend:** Razor Views, HTML5, CSS3, Bootstrap

## Project Structure
- `Controllers/` — MVC controllers handling appointments, medical records, surgeries, prescriptions, reports, and role management.
- `Models/` — Domain entities and view models.
- `Dbcontext/` & `Migrations/` — EF Core database context and schema migrations.
- `Servis/` — Business logic and service layer implementations.

## Getting Started

### Prerequisites
- [.NET SDK](https://dotnet.microsoft.com/download)
- SQL Server (LocalDB or SQL Server Express/Developer)

### Setup & Run
1. **Clone the repository:**
   ```bash
   git clone [https://github.com/Ahmed-Bitar/hospital-management-system-mvc.git](https://github.com/Ahmed-Bitar/hospital-management-system-mvc.git)
   cd hospital-management-system-mvc

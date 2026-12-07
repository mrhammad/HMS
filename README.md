# HMS: Hospital Management System

HMS is a desktop **Hospital Management System** for running a hospital's or clinic's day-to-day operations from one application, from patient registration through billing and reporting.

## Planned modules

- **Patients**: registration, demographics and medical history
- **Appointments**: doctor schedules and OPD bookings
- **IPD / Admissions**: wards, beds, admission and discharge
- **Doctors & staff**: profiles, departments and duty rosters
- **Pharmacy**: medicine stock, dispensing and purchases
- **Laboratory**: test orders and results
- **Billing**: invoices, payments and insurance
- **Reports**: dashboards and operational reports

## Tech stack

- C# / WPF desktop application (`net8.0-windows`)
- JSON file-based data storage, with the option to move to SQL Server later
- Solution: `AsapErpClone.sln` (project in `src/AsapErpClone.Wpf`)

> This project started from the [AsapErpClone](https://github.com/mrhammad/AsapErpClone) WPF starter, which provides the navigation shell and module structure that HMS builds on.

## Getting started

1. Install the [.NET 8 SDK](https://dotnet.microsoft.com/download) on Windows.
2. Clone the repository and open `AsapErpClone.sln` in Visual Studio 2022, or run:

   ```bash
   dotnet run --project src/AsapErpClone.Wpf
   ```

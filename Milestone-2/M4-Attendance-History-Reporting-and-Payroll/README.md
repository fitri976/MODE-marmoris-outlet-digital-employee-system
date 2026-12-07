# M4 - Attendance History, Reporting and Payroll

**Project:** M.O.D.E. (Marmoris Outlet Digital Employee-system)
**Module owner:** Muhammad Amsyar Hadif Bin Md Nazim
**Milestone:** 2 - System Design

## Use case diagram

![Module use case diagram](Use-Case-Diagram.png)

## Use case descriptions

| Use case | Actors | Description | Related FR |
|---|---|---|---|
| View and filter attendance records | Manager / Admin | Filter attendance by employee, outlet and date range within the retention period. | FR13, FR26 |
| Correct attendance record | Manager / Admin | Correct a record with a required reason and retain the change history. | FR14 |
| Generate monthly attendance and actual-hour summary | Manager / Admin | Generate attendance and actual working-hour totals; include overtime calculation. | FR29 |
| Calculate employee overtime | Manager / Admin | Automatically calculate overtime from verified actual hours and agreed overtime rules. | FR37 |
| Export attendance report | Manager / Admin | Export filtered attendance data in the approved file format. | FR30 |
| Configure pay rates and pay periods | Manager / Admin | Save authorised configurations for employee pay rates and payroll periods. | FR35 |
| Calculate employee pay | Manager / Admin | Calculate pay using verified actual hours, pay rates and agreed payroll rules. | FR32 |
| Review / generate payroll summaries | Manager / Admin | Display or generate payroll summaries for the selected pay period. | FR33 |

## Interface design

The screens below are proposed mock-ups, not implemented software. Values displayed are illustrative.

| Screen | Purpose | Related FR | Mock-up |
|---|---|---|---|
| S14 - Attendance Summary | Filter records and view monthly attendance, actual hours and overtime; export reports. | FR13, FR26, FR29, FR30, FR37 | [View mock-up](interfaces/S14-Attendance-Summary.png) |
| S15 - Correct Record | Correct a record with a reason and keep an audit trail. | FR14 | [View mock-up](interfaces/S15-Correct-Record.png) |
| S16 - Payroll Summary | Review calculated pay and generate payroll summaries. | FR32, FR33 | [View mock-up](interfaces/S16-Payroll-Summary.png) |
| S17 - Pay Rates and Periods | Configure employee pay rates and pay periods. | FR35 | [View mock-up](interfaces/S17-Pay-Rates-and-Periods.png) |

## Requirements coverage

FR13, FR14, FR26, FR29, FR30, FR32, FR33, FR35, FR37

## Integration notes

Payroll uses verified actual working hours rather than scheduled hours alone. Retention periods, export formats and calculation rules follow stakeholder-approved policies.

Source: Milestone 2 system design report, version (5); interface and diagram images reproduced from the group report. Review the documentation against the final submitted report before committing.

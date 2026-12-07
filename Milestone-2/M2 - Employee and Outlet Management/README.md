# M2 - Employee and Outlet Management

**Project:** M.O.D.E. (Marmoris Outlet Digital Employee-system)  
**Module owner:** Muhammad Fitri Bin Mt Asuri  
**Milestone:** 2 - System Design

## Use case diagram

![Module use case diagram](Use-Case-Diagram.png)

## Use case descriptions

| Use case | Actors | Description | Related FR |
| --- | --- | --- | --- |
| Log in with authorised account | Employee / Crew, Manager / Admin | Authenticate the staff account and provide role-based access; reject invalid credentials. | FR05 |
| View own employee profile | Employee / Crew | Display the employee’s own profile information. | FR07 |
| View authorised employee profiles | Manager / Admin | Display employee profiles within the manager’s permissions. | FR07 |
| Add / update / deactivate employee account | Manager / Admin | Save employee account details and status; retain associated historical records according to the retention policy. | FR06 |
| Manage outlet details and status | Manager / Admin | Add or update registered outlet details and operating status. | FR20 |

## Interface design

The screens below are proposed mock-ups, not implemented software. Values displayed are illustrative.

| Screen | Purpose | Related FR | Mock-up |
| --- | --- | --- | --- |
| S1 - Login | Authenticate staff and redirect them according to their role. Shared across modules. | FR05 | [View mock-up](mockups/S1-Login.png) |
| S7 - Employee List | View authorised employee profiles and filter by outlet or account status. | FR07 | [View mock-up](mockups/S7-Employee-List.png) |
| S8 - Add / Edit Employee | Create, edit or deactivate an employee account. | FR06 | [View mock-up](mockups/S8-Add-Edit-Employee.png) |
| S8B - My Profile | Display personal employee profile information. | FR07 | [View mock-up](mockups/S8B-My-Profile.png) |
| S8C - Outlet Management | Manage registered outlet details and status. | FR20 | [View mock-up](mockups/S8C-Outlet-Management.png) |

## Requirements coverage

FR05, FR06, FR07, FR20

## Integration notes

Login is shared across all modules. Employee and outlet records are referenced by attendance, scheduling and reporting.

---

Source: Milestone 2 system design report, version (5); interface and diagram images reproduced from the group report. Review the documentation against the final submitted report before committing.

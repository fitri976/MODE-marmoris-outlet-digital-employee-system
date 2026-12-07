# M3 - Shift Scheduling and Leave Management

**Project:** M.O.D.E. (Marmoris Outlet Digital Employee-system)
  
**Module owner:** Muhamad Asyraf Fitri Bin Amri

**Milestone:** 2 - System Design

## Use case diagram

![Module use case diagram](Use-Case-Diagram.png)

## Use case descriptions

| Use case | Actors | Description | Related FR |
|---|---|---|---|
| Create / update employee shifts by date | Manager / Admin | Assign or revise employee shifts; check scheduling constraints and calculate scheduled hours. | FR08 |
| Configure three daily shifts and times | Manager / Admin | Configure start and end times of the three daily shifts. | FR15 |
| Adjust shift times around prayers | Manager / Admin | Manually adjust shift timing around prayer times. | FR18 |
| Check scheduling constraints | Manager / Admin | Warn about overlapping shifts, configured hour limits and conflicts with approved leave. | FR10, FR17, FR36 |
| Calculate daily and weekly scheduled hours | Manager / Admin | Calculate scheduled hours from planned shift times and schedule records. | FR16, FR19 |
| View own work schedule | Employee / Crew | Display only the employee’s own assigned work schedule. | FR09 |
| Submit leave request | Employee / Crew | Submit valid leave dates and a reason; record a pending request. | FR11 |
| View own leave status | Employee / Crew | Display the status of the employee’s own leave requests. | FR11 |
| Approve / reject leave and record decision | Manager / Admin | Record an authorised manager’s leave approval or rejection. | FR12 |

## Interface design

The screens below are proposed mock-ups, not implemented software. Values displayed are illustrative.

| Screen | Purpose | Related FR | Mock-up |
|---|---|---|---|
| S9 - Shift Roster | Display schedules, scheduled hours and scheduling warnings. | FR08, FR10, FR16, FR17, FR19, FR36 | [View mock-up](interfaces/S9-Shift-Roster.png) |
| S10 - Create / Edit Shift | Create or edit shifts and adjust times around prayers. Displayed hours are illustrative; operational limits apply. | FR08, FR15, FR16, FR18 | [View mock-up](interfaces/S10-Create-Edit-Shift.png) |
| S11 - My Schedule | Show an employee’s own assigned shifts and weekly scheduled hours. | FR09, FR19 | [View mock-up](interfaces/S11-My-Schedule.png) |
| S12 - Request Leave | Submit leave dates and reason and review request status. | FR11 | [View mock-up](interfaces/S12-Request-Leave.png) |
| S13 - Leave Requests | Review and decide leave requests; approved leave is used during shift scheduling validation. | FR12, FR36 | [View mock-up](interfaces/S13-Leave-Requests.png) |

## Requirements coverage

FR08, FR09, FR10, FR11, FR12, FR15, FR16, FR17, FR18, FR19, FR36

## Integration notes

Scheduled hours are based on planned shifts; actual working hours for reports and payroll come from verified attendance records.

Source: Milestone 2 system design report, version (5); interface and diagram images reproduced from the group report. Review the documentation against the final submitted report before committing.

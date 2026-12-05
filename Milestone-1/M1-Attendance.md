# M1 – Attendance Management

**Project:** M.O.D.E. (Marmoris Outlet Digital Employee System)
**Milestone:** 1

## Module overview

QR attendance, fingerprint attendance, outlet verification and employee attendance history.

## Functional requirements

| ID | Functional requirement | Basis |
| --- | --- | --- |
| FR01 | The system shall allow employees to open the QR scanner using one button on the main dashboard. | R: F02, F04 |
| FR02 | The system shall allow employees to record clock-in and clock-out timestamps through outlet QR scanning. | R: F01, F02 |
| FR03 | The system shall display a success or error message for attendance attempts, including invalid or duplicate attempts. | P: F04, F08 |
| FR04 | The system shall allow employees to view their own attendance history. | P: F03, F09 |
| FR21 | The system shall verify that a scanned QR code matches an active configured outlet. | R: F08 |
| FR22 | The system shall verify physical presence at the authorised outlet using the stakeholder-approved method; a QR code alone does not establish presence. | R: F08 |
| FR23 | The system shall reject attendance attempts that fail approved outlet-verification rules and display a reason. | P: F08 |
| FR24 | The system shall record the verified outlet for each attendance event. | P: F08 |
| FR31 | The system shall allow employees to clock in and out using a compatible fingerprint scanner at an authorised outlet. | D: F11 |
| FR34 | The system shall allow an authorised manager to enrol employees for fingerprint verification using the approved device. | D: F11 |

**Basis:** R = responds to reported needs; O = observed functionality; P = proposed improvement; D = approved project scope.

The requirement IDs and basis codes correspond to the consolidated Milestone 1 report.

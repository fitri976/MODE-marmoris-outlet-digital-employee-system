# M1 - Attendance Management

**Project:** M.O.D.E. (Marmoris Outlet Digital Employee-system)
**Module owner:** Sayed Muhammad Afif Farhan Bin Sayed Abdullah
**Milestone:** 2 - System Design

## Use case diagram

![Module use case diagram](Use-Case-Diagram.png)

## Use case descriptions

| Use case | Actors | Description | Related FR |
|---|---|---|---|
| Record QR clock-in / clock-out | Employee / Crew | Open the scanner with one action; scan the outlet QR code. Validate the outlet and physical presence, then record the timestamp and verified outlet. Display success or a rejection reason. | FR01, FR02, FR03, FR21, FR22, FR23, FR24 |
| Validate active outlet QR | Employee / Crew | Check whether the scanned QR code matches an active registered outlet. This is included in QR attendance. | FR21 |
| Verify physical presence at authorised outlet | Employee / Crew | Verify presence using the stakeholder-approved method before recording attendance. This is included in QR and fingerprint attendance. | FR22 |
| Record fingerprint clock-in / clock-out | Employee / Crew, Fingerprint Terminal | Verify identity and presence at an authorised outlet using the external terminal; record the event or display an error. | FR03, FR22, FR23, FR24, FR31 |
| View own attendance history | Employee / Crew | Display the employee’s own attendance records, including recorded times. | FR04 |
| Enrol employee fingerprint | Manager / Admin, Fingerprint Terminal | Register an employee’s fingerprint through the compatible terminal; display the enrolment result. | FR34 |

## Interface design

The screens below are proposed mock-ups, not implemented software. Values displayed are illustrative.

| Screen | Purpose | Related FR | Mock-up |
|---|---|---|---|
| S2 - Scanner Home | Open the QR scanner directly with one tap after login. | FR01 | [View mock-up](interfaces/S2-Scanner-Home.png) |
| S3 - Camera Permission | Explain camera access and allow the employee to grant permission. | FR01 | [View mock-up](interfaces/S3-Camera-Permission.png) |
| S3B - Presence Check | Check physical presence at an authorised outlet; the technical method remains subject to approval. | FR22 | [View mock-up](interfaces/S3B-Presence-Check.png) |
| S4 - Scan Success | Confirm a successful QR clock-in and display verified outlet and time. | FR02, FR03, FR21, FR22, FR24 | [View mock-up](interfaces/S4-Scan-Success.png) |
| S4B - Clock-out Result | Confirm clock-out and display recorded hours and overtime. | FR02, FR03, FR24, FR37 | [View mock-up](interfaces/S4B-Clock-out-Result.png) |
| S5 - Scan Error | Show the reason for an invalid or duplicate attendance attempt and allow retry. | FR03, FR21, FR22, FR23 | [View mock-up](interfaces/S5-Scan-Error.png) |
| S6 - Attendance History | Show personal attendance records, hours and overtime. | FR04, FR37 | [View mock-up](interfaces/S6-Attendance-History.png) |
| S6B - Fingerprint Terminal Attendance | Show the attendance interaction on the external fingerprint terminal, not the phone sensor. | FR03, FR22, FR23, FR24, FR31 | [View mock-up](interfaces/S6B-Fingerprint-Terminal-Attendance.png) |
| S6C - Enrol Fingerprint | Guide authorised managers through fingerprint enrolment using the external terminal. | FR34 | [View mock-up](interfaces/S6C-Enrol-Fingerprint.png) |

## Requirements coverage

FR01, FR02, FR03, FR04, FR21, FR22, FR23, FR24, FR31, FR34

## Integration notes

Authentication and account permissions are handled by [M2](../M2 - Employee-and-Outlet-Management/README.md). Attendance records support [M4](../M4-Attendance-History-Reporting-and-Payroll/README.md). The external fingerprint terminal is separate from the mobile phone.

Source: Milestone 2 system design report, version (5); interface and diagram images reproduced from the group report. Review the documentation against the final submitted report before committing.

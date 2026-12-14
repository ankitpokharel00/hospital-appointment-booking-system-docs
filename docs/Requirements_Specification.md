# Software Requirements Specification (SRS) — Version 1.1

**Project:** Hospital Appointment Booking System  
**Current Version:** V-1.1 (Updated Post-Sprint 2 Integration Testing — Resolves `BUG-01`)  

## 1. Functional Requirements (V-1.1)

| Req ID | User Story / Bug | Requirement Description | Priority |
| :--- | :--- | :--- | :--- |
| **FR-01** | US-01 | The system shall allow users to register and authenticate with Role-Based Access Control (`Patient`, `Doctor`, `Receptionist`, `Admin`). | High |
| **FR-02** | US-02 | Patients shall search and filter doctors by medical specialty, hospital department, and available consultation date. | High |
| **FR-03** | US-03 | Administrators shall create, read, update, and delete (`CRUD`) doctor profiles, departments, and recurring consultation time slots. | High |
| **FR-04** | US-04 | Patients and receptionists shall view an interactive time-slot calendar displaying real-time slot availability (`Available`, `Locked`, `Booked`). | High |
| **FR-05** | US-05 | Upon selecting an available slot, the system shall place a **5-minute temporary lock** on that slot to prevent concurrent double-booking. | High |
| **FR-06** | US-06 | Upon confirmation (online payment or pay-at-desk selection), the system shall generate a digital pass with a unique Booking ID (`APT-XXXX`) and QR code. | High |
| **FR-07** | US-07 | Patients and receptionists shall view appointment history and cancel or reschedule bookings at least **4 hours** prior to the scheduled time, immediately releasing the slot back to the available pool. | Medium |
| **FR-08** | US-08 | Doctors shall view their daily appointment queue and update patient visit statuses to `Completed` or `No-Show`. | Medium |
| **FR-09** | US-09 | The system shall dispatch automated email/SMS booking confirmations and 24-hour pre-visit reminders. | Low |
| **FR-10** | US-10 | Administrators shall view and export daily appointment volume, cancellation rates, and department utilization reports. | Low |
| **FR-11** | **BUG-01 (Added in V-1.1)** | When fewer than **60 seconds** remain on the 5-minute temporary slot lock timer (`FR-05`), the UI shall display a high-contrast visual countdown warning banner alerting the user before automatic slot release. | High |

## 2. Non-Functional Requirements
- **NFR-01 (Concurrency & Integrity):** Slot lock transactions must be atomic so two users cannot lock the same slot simultaneously.
- **NFR-02 (Performance):** Doctor search and calendar slot queries must respond within **1.5 seconds** under normal load.
- **NFR-03 (Security):** Passwords must be hashed (bcrypt/Argon2) and API endpoints protected via role-scoped JWT tokens.
- **NFR-04 (Usability):** Mobile-responsive interface readable on both desktop clinic terminals and patient smartphones.

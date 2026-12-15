# Document Title: Non-Functional Requirements Specification
# Document ID: DOC-02
# Version: V-1.0
# Project: Hospital Appointment Booking System
# Author: Yelin Htet
# Stakeholder: IT Infrastructure & Security Lead
# Reviewed By: Ankit Pokharel
# Approved By: Gaman Aryal
# Created On: 2026-11-10
# Last Updated: 2026-11-12
# Status: Approved
# Change Description: Baseline non-functional specifications (NFR-01 to NFR-05).

| NFR ID | Category | Specification |
| :--- | :--- | :--- |
| NFR-01 | Concurrency | Slot lock transactions must be atomic so two patients cannot lock or double-book the same slot simultaneously. |
| NFR-02 | Performance | Doctor search and interactive slot calendar queries must respond within 1.5 seconds under normal outpatient traffic. |
| NFR-03 | Security | Passwords must be hashed using bcrypt/Argon2 and all endpoints protected via role-scoped JWT tokens over HTTPS. |
| NFR-04 | Availability | System must maintain 99.5% uptime during outpatient clinic operating hours (07:00 – 20:00). |
| NFR-05 | Usability | Responsive web interface compatible with desktop reception terminals and patient mobile browsers. |

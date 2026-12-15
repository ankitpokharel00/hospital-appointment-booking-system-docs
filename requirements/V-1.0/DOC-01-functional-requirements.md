# Document Title: Functional Requirements Specification
# Document ID: DOC-01
# Version: V-1.0
# Project: Hospital Appointment Booking System
# Author: Yelin Htet
# Stakeholder: Outpatient Department & Hospital Administration
# Reviewed By: Ankit Pokharel
# Approved By: Gaman Aryal
# Created On: 2026-11-10
# Last Updated: 2026-11-12
# Status: Approved
# Change Description: Initial baseline functional requirements (FR-01 to FR-10) for Sprint 1 and Sprint 2.

| Req ID | Linked US | Requirement Description | Priority | Sprint |
| :--- | :--- | :--- | :--- | :--- |
| FR-01 | US-01 | Users can register and authenticate with Role-Based Access Control (`Patient`, `Doctor`, `Receptionist`, `Admin`). | High | SP-1 |
| FR-02 | US-02 | Patients can search and filter doctors by medical specialty, department, and consultation date. | High | SP-1 |
| FR-03 | US-03 | Administrators can create, read, update, and delete (`CRUD`) doctor profiles, departments, and recurring time slots. | High | SP-1 |
| FR-04 | US-04 | Patients and receptionists can view an interactive real-time slot calendar (`Available`, `Locked`, `Booked`). | High | SP-1 |
| FR-05 | US-05 | System places an atomic 5-minute temporary lock on a selected slot during appointment confirmation. | High | SP-2 |
| FR-06 | US-06 | System confirms bookings (online payment or pay-at-desk) and generates a unique Booking ID (`APT-XXXX`) and QR code pass. | High | SP-2 |
| FR-07 | US-07 | Patients and receptionists can view booking history and cancel or reschedule at least 4 hours prior to visit time. | Medium | SP-2 |
| FR-08 | US-08 | Doctors can view their daily appointment queue and mark patient visits as `Completed` or `No-Show`. | Medium | SP-2 |
| FR-09 | US-09 | System dispatches automated email/SMS booking confirmations and 24-hour pre-visit reminders. | Low | SP-2 |
| FR-10 | US-10 | Administrators can view and export daily appointment volume, cancellation rates, and department utilization reports. | Low | SP-2 |

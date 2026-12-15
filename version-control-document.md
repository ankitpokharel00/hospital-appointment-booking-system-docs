# Document Title: Master Version Control Document
# Document ID: VCD-01
# Version: V-1.1
# Project: Hospital Appointment Booking System
# Author: Ankit Pokharel
# Stakeholder: Hospital Operations & Clinical Administration
# Reviewed By: Yelin Htet, Sujal Nepal
# Approved By: Gaman Aryal
# Created On: 2026-11-12
# Last Updated: 2026-12-15
# Status: Approved
# Change Description: Updated traceability and version logs to V-1.1 following resolution of BUG-01 (FR-11 slot-lock expiration warning).

## 1. Artifact Version History
| Artifact ID | File Path | Version | Author | Reviewer | Date | Change Summary |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| DOC-01 | `requirements/V-1.0/DOC-01-functional-requirements.md` | V-1.0 | Yelin Htet | Ankit Pokharel | 2026-11-12 | Initial baseline functional requirements (`FR-01` to `FR-10`). |
| DOC-02 | `requirements/V-1.0/DOC-02-non-functional-requirements.md` | V-1.0 | Yelin Htet | Ankit Pokharel | 2026-11-12 | Initial non-functional requirements (`NFR-01` to `NFR-05`). |
| DOC-03 | `requirements/V-1.0/DOC-03-stakeholder-analysis.md` | V-1.0 | Ankit Pokharel | Yelin Htet | 2026-11-12 | Stakeholder register and Power/Interest classification (`SH-01` to `SH-05`). |
| DOC-04 | `requirements/V-1.0/DOC-04-requirement-gathering-techniques.md` | V-1.0 | Ankit Pokharel | Sujal Nepal | 2026-11-12 | Patient surveys, staff interviews, and clinic workflow analysis. |
| D-UC-01..02 | `design/V-1.0/D-UC-01.png`, `D-UC-02.png` | V-1.0 | Ankit Pokharel | Yelin Htet | 2026-11-24 | Initial Use Case Diagrams for Patient/Receptionist & Doctor/Admin. |
| D-CL-01 | `design/V-1.0/D-CL-01.png` | V-1.0 | Sujal Nepal | Ankit Pokharel | 2026-11-24 | Domain Class Diagram (`User`, `Doctor`, `TimeSlot`, `Appointment`, `Payment`). |
| D-SQ-01..02 | `design/V-1.0/D-SQ-01.png`, `D-SQ-02.png` | V-1.0 | Sujal Nepal | Yelin Htet | 2026-11-24 | Sequence Diagrams for Slot Lock Booking and 4-Hour Cancellation. |
| D-ACT-01..02 | `design/V-1.0/D-ACT-01.png`, `D-ACT-02.png` | V-1.0 | Yelin Htet | Sujal Nepal | 2026-11-24 | Activity Diagrams for Patient Booking and Doctor Daily Queue. |
| DOC-05 | `testing/V-1.0/DOC-05-test-cases.xlsx` | V-1.0 | Sujal Nepal | Ankit Pokharel | 2026-12-05 | Baseline test cases across Unit, Integration, System, and UAT (`BUG-01` identified). |
| DOC-06 | `testing/V-1.0/DOC-06-test-summary-matrix.xlsx` | V-1.0 | Sujal Nepal | Yelin Htet | 2026-12-05 | Baseline V-1.0 test summary matrix (17/18 passed, 1 defect logged). |
| DOC-01 | `requirements/V-1.1/DOC-01-functional-requirements.md` | V-1.1 | Sujal Nepal | Ankit Pokharel | 2026-12-06 | Added `FR-11` (60-second visual countdown warning banner on slot lock) resolving `BUG-01`. |
| D-CL-01 | `design/V-1.1/D-CL-01-V1.1.png` | V-1.1 | Ankit Pokharel | Sujal Nepal | 2026-12-06 | Updated `TimeSlot` class methods with `triggerExpiryWarning()` for `FR-11`. |
| DOC-05 / DOC-06 | `testing/V-1.1/DOC-05-test-cases-v1.1.xlsx`, `DOC-06-test-summary-matrix-v1.1.xlsx` | V-1.1 | Sujal Nepal | Ankit Pokharel | 2026-12-07 | Re-executed `TC-T-201-02` & added `TC-T-201-03`; 18/18 test cases passing. |

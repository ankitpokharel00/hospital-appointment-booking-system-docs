# Document Title: Functional Requirements Specification (V-1.1 Update)
# Document ID: DOC-01
# Version: V-1.1
# Project: Hospital Appointment Booking System
# Author: Sujal Nepal
# Stakeholder: Outpatient Department & QA Lead
# Reviewed By: Ankit Pokharel
# Approved By: Gaman Aryal
# Created On: 2026-12-06
# Last Updated: 2026-12-06
# Status: Approved
# Change Description: Added FR-11 in V-1.1 to resolve QA defect BUG-01 (missing 60-second expiration warning banner on slot lock).

| Req ID | Linked US / Bug | Requirement Description | Priority | Sprint |
| :--- | :--- | :--- | :--- | :--- |
| FR-01..10 | US-01..US-10 | All baseline V-1.0 functional requirements retained without modification. | High–Low | SP-1 / SP-2 |
| FR-11 | US-05 / BUG-01 | When fewer than 60 seconds remain on the 5-minute temporary slot lock timer (`FR-05`), the UI shall display a high-contrast visual countdown warning banner alerting the user prior to automatic slot release. | High | SP-2 (V-1.1) |

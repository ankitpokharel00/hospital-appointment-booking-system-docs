# Version Control & Change Management Log

**Repository:** `https://github.com/ankitpokharel00/hospital-appointment-booking-system-docs`  
**Agile Board:** `https://trello.com/b/JTs6OkCB/hospital-appointment-booking-system-agile-board`  

## 1. Document Revision History

| Version | Date | Author | Summary of Changes | Approved By |
| :--- | :--- | :--- | :--- | :--- |
| **V-1.0** | 2026-11-12 | Ankit Pokharel (`@ankitpokharel00`) & Yelin Htet (`@yelinhtet333`) | Initial baseline SRS (`FR-01` to `FR-10`, `NFR-01` to `NFR-04`) and Stakeholder Analysis committed to `main`. | Team (`AP`, `SN`, `YH`) |
| **V-1.1** | 2026-12-06 | Sujal Nepal (`@sujalnepal9-ops`) & Ankit Pokharel (`@ankitpokharel00`) | Added `FR-11` (60-second visual expiration warning banner on slot lock) via PR `#1` (`fix/fr-11-slot-lock-warning`) to resolve QA defect `BUG-01` (`TC-T-201-02`). | Ankit Pokharel (`@ankitpokharel00`) |

## 2. Branching & Pull Request Workflow
- **`main`:** Protected baseline branch holding approved release documentation (`V-1.0` $\rightarrow$ `V-1.1`).
- **`fix/fr-11-slot-lock-warning`:** Short-lived feature/bugfix branch created after Sprint 2 Integration Testing identified `BUG-01`, merged into `main` via Pull Request `#1`.

## 3. Requirements-to-Trello Traceability Matrix

| Trello Card ID | Sprint | Assignee | Requirement ID | Status |
| :--- | :--- | :--- | :--- | :--- |
| `US-01` / `T-101` | Sprint 1 | `AP` | `FR-01` | Done |
| `US-02` / `T-102` | Sprint 1 | `YH` | `FR-02` | Done |
| `US-03` / `T-103` | Sprint 1 | `AP` | `FR-03` | Done |
| `US-04` / `T-104` | Sprint 1 | `SN` | `FR-04` | Done |
| `US-05` / `T-201` | Sprint 2 | `SN` | `FR-05`, `FR-11` | Done |
| `US-06` / `T-202` | Sprint 2 | `AP` | `FR-06` | Done |
| `US-07` / `T-203` | Sprint 2 | `YH` | `FR-07` | Done |
| `US-08` / `T-204` | Sprint 2 | `YH` | `FR-08` | Done |
| `US-09` / `T-205` | Sprint 2 | `AP` | `FR-09` | Done |
| `US-10` / `T-206` | Sprint 2 | `SN` | `FR-10` | Done |
| `BUG-01` | QA & Bugs | `SN` | `FR-11` (`V-1.1`) | Resolved |

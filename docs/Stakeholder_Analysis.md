# Stakeholder Analysis & Engagement Matrix

**Project:** Hospital Appointment Booking System  
**Document Version:** V-1.0  

## 1. Stakeholder Register & Power/Interest Classification

| ID | Stakeholder Group | Role / Interest in System | Power | Interest | Engagement Strategy |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **SH-01** | **Patients** | Search doctors by specialty, lock and book time slots, pay fees, receive QR passes & reminders, cancel/reschedule ($\ge$ 4 hrs prior). | Low | High | Keep informed via intuitive UI, clear countdown timers, and automated SMS/Email alerts. |
| **SH-02** | **Doctors** | View daily outpatient queue, track real-time visit statuses (`Completed` / `No-Show`), manage consultation schedules. | High | High | Manage closely; incorporate schedule accuracy and queue clarity feedback during Sprint reviews. |
| **SH-03** | **Hospital Receptionists** | Assist walk-in/phone patients with slot selection, handle pay-at-desk verification via QR pass (`APT-XXXX`), process rescheduling. | Medium | High | Consult regularly to ensure fast calendar lookup and minimal desk bottlenecks. |
| **SH-04** | **Hospital Administrators** | Perform CRUD operations on doctors, departments, and time slots; audit daily utilization, cancellation rates, and revenue reports. | High | High | Manage closely; approve baseline requirements (`V-1.0`) and change requests (`V-1.1`). |
| **SH-05** | **IT & Security Compliance Team** | Enforce Role-Based Access Control (RBAC), data encryption, and audit logging for sensitive patient scheduling data. | High | Medium | Keep satisfied by adhering to security NFRs and conducting pre-release access reviews. |

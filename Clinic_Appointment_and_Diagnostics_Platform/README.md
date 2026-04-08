# Clinic Appointment and Diagnostics Platform

### This is a database schema design for the Clinic Appointment and Diagnostics Platform.

![Diagram Export](./Image/diagram-export-4-8-2026-7_38_31-PM.svg)

## Here are the tables and their relationships:

### Tables

1. **Person**
2. **Specialization**
3. **Appointments**
4. **Consultations**
5. **Diagnostics**
6. **Tests**
7. **Reports**
8. **Payments**

### Relationships

- One person can have multiple appointments (one to many)
- One person (doctor) can have multiple specializations (one to many)
- One person (doctor) can have multiple appointments (one to many)
- One person (patient) can have a single appointment (one to one)
- One appointment can have one consultation (one to one)
- One consultation can have multiple diagnostics (one to many)
- One test can be associated with multiple diagnostics (one to many)
- One diagnostics can have multiple reports (one to many)
- One consultation can have single payment (one to one)
- One test can have single payment (one to one)


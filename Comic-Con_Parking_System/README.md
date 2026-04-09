# Comic-Con Parking System

### This is a database schema design for the Comic-Con Parking System.

![Diagram Export](./Images/diagram-export-4-9-2026-10_38_43-PM.svg)

## Here are the tables and their relationships:

### Tables

1. **Vehicles**
2. **Vehicle_Types**
3. **Ticket**
4. **Parking_Spots**
5. **Parking_Access**
6. **Reserved_Spots**
7. **Payments**

### Relationships

- One vehicle type can be associated with many vehicles.
- One vehicle can have multiple tickets (parking sessions).
- One parking spot can be assigned to many tickets over time.
- One ticket can have multiple payments.
- One parking spot can be reserved for multiple access categories.
- One access category can be applied to multiple parking spots.
# Smart Elevator Control

### This is a database schema design for the Smart Elevator Control.

![Diagram Export](./Image/diagram-export-4-10-2026-7_09_35-PM.svg)

## Here are the tables and their relationships:

### Tables

1. **Buildings**
2. **Elevators**
3. **Floors**
4. **Elevator_Serve_Floor**
5. **Ride_Request**
6. **Ride_Allocation**
7. **Ride_logs**
8. **Maintenance_Logs**

### Relationships

- One building can have multiple elevators.
- One elevator can serve multiple floors.
- One floor can be served by multiple elevators.
- One ride request can be allocated to one elevator.
- One elevator can have multiple ride allocations.
- One maintenance log can be associated with one elevator.
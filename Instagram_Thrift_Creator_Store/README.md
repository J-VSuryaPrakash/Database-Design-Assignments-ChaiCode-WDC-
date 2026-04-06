# Instagram Thrift Creator Store

### This is a database schema design for the Instagram Thrift Creator Store.

![Diagram Export](./Image/diagram-export-4-6-2026-10_06_04-PM.svg)

## Here are the tables and their relationships:

### Tables

1. **Customers**
2. **Address**
3. **Products**
4. **Variants**
5. **Inventory**
6. **Orders**
7. **OrderItems**
8. **OrderHistory**
9. **Payments**

### Relationships

- A customer can have multiple addresses (one-to-many)
- A customer can place multiple orders (one-to-many)
- An address can be used in multiple orders (one-to-many)
- A product can have multiple variants (one-to-many)
- Each variant has one inventory record (one-to-one)
- An order can have multiple order items (one-to-many)
- An order can have multiple history entries (one-to-many)
- An order can have multiple payments (one-to-many)
- A variant can appear in multiple order items (one-to-many)


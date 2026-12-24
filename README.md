# Billing-Invoice-Management-System

A Java-based billing and invoice management application developed for the Software Engineering project.

## Overview
Briefly describe the system (creating invoices, managing items/customers, calculating totals/taxes, saving/exporting records).

## SOLID Principles Applied
- **SRP (Single Responsibility Principle):** Separate invoice data models from calculation logic, persistence/repositories, and UI/controllers.
- **OCP (Open/Closed Principle):** Support new discount, tax, or payment rules via interfaces/strategies without modifying existing invoice classes.
- **LSP (Liskov Substitution Principle):** Ensure all invoice/payment/item subtypes can replace their base types without breaking behavior.
- **ISP (Interface Segregation Principle):** Split focused interfaces (e.g., printable, exportable, payable) instead of one large interface.
- **DIP (Dependency Inversion Principle):** High-level billing services depend on abstractions (repositories/services) rather than concrete implementations.

## Design Patterns Used
- **Factory / Factory Method:** Instantiating invoice or payment types cleanly based on input.
- **Strategy:** Swapping tax, discount, or payment calculation algorithms.
- **Repository / DAO:** Isolating data access logic from business rules.

# Insurance Policy Management System

A simple **Python-based simulation** of an insurance policy management system that demonstrates object-oriented programming concepts with three core classes: `Policyholder`, `Product`, and `Payment`.

This project models real-world insurance operations including:
- Registering policyholders
- Creating insurance products
- Processing payments
- Assigning products to policyholders
- Viewing account details
- Managing account status (active/suspended)
- Payment reminders and late penalties

---

## Features

| Feature | Description |
|-------|-----------|
| **Policyholder Management** | Register, suspend, reactivate policyholders |
| **Product Catalog** | Create and manage insurance products (Life, Home, Motor, Health) |
| **Payment Processing** | Record payments with automatic due dates and status |
| **Account Overview** | View full policyholder portfolio and payment history |
| **Reminders & Penalties** | Automated reminders and 10% penalty for overdue payments |

---

## Classes Overview

### 1. `Policyholder`
Manages individual customers:
- `register()`, `suspend()`, `reactivate()`
- `add_product(product, payment)`
- `get_details()` – formatted account summary

### 2. `Product`
Represents insurance offerings:
- Name, premium, status
- `create()`, `update()`, `suspend()`

### 3. `Payment`
Handles transactions:
- Auto-generated payment date and 30-day due date
- `process_payment()`
- `send_reminder()` – warns 7 days before or on due date
- `apply_penalty()` – adds 10% if overdue and unpaid

---

## Demo Output Example

```text
Product Life Insurance successfully created.
...
Policyholder Okoh Chigozie successfully registered.
...
Payment of $600.0 processed successfully on 2025/10/24.
...
Product Life Insurance added to Okoh Chigozie's account.

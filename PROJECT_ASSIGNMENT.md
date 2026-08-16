# Electricity Bill Management System — Assigned Project Specification

## Project Status

**Complete and implementation-ready.** This document formally assigns all functional, technical, database, testing, and demonstration requirements to the existing GridBill Electricity Bill Management System. No project decisions are required from the student/user.

## Project Goal

Build and demonstrate a complete web-based Electricity Bill Management System for an electricity board. The system manages customer accounts, meter readings, electricity consumption, progressive tariff billing, payments, receipts, bill history, dashboard analytics, and reports.

## Chosen Technical Implementation

| Area | Assigned decision |
| --- | --- |
| Application framework | Next.js 16 App Router with React 19 and TypeScript |
| Database | PostgreSQL |
| Database ORM | Drizzle ORM |
| UI | Responsive electricity-board-themed GridBill operator portal |
| Authentication | Signed HTTP-only session cookie with salted `scrypt` password hashes |
| Primary operator role | Administrator |
| Demo administrator username | `admin` |
| Demo administrator password | `Admin@123` |
| Default fixed charge | ₹75.00 per bill |
| Tax rate | 5% applied to energy charge plus fixed charge |
| Bill due period | 21 days after the recorded meter-reading date |
| Bill identifiers | `EB-YYYY-#####` |
| Receipt identifiers | `RCP-YYYY-#####` |
| Customer IDs | Internal primary key plus readable `CUST-...` customer code |
| Meter numbers | Unique board-style identifiers such as `MP-EL-48021` |

## Required User Journey

The application supports the complete working flow below without additional configuration by the user:

1. Sign in as the administrator.
2. Add, search, edit, or delete a customer.
3. Record the previous and current meter readings with a reading date.
4. Automatically calculate consumed electricity units.
5. Generate an electricity bill from the unbilled reading.
6. Apply progressive tariff charges, fixed charge, and tax.
7. Print or download the generated bill.
8. Record an exact settlement against a pending bill.
9. Automatically mark the bill as Paid and issue a unique receipt.
10. Print or download the receipt.
11. View dashboard metrics, customer records, billing history, payment ledger, pending bills, and month-wise reports.

## Electricity Tariff Policy

The system uses **progressive slab calculation**, not a single rate for all units.

| Consumption slab | Rate |
| --- | ---: |
| 0–100 units | ₹1.50 per unit |
| 101–200 units | ₹2.50 per unit |
| 201–500 units | ₹4.00 per unit |
| Above 500 units | ₹6.00 per unit |

### Worked Example: 250 units

- First 100 units × ₹1.50 = ₹150.00
- Next 100 units × ₹2.50 = ₹250.00
- Remaining 50 units × ₹4.00 = ₹200.00
- Energy charge = ₹600.00
- Fixed charge = ₹75.00
- Tax at 5% of ₹675.00 = ₹33.75
- **Final payable total = ₹708.75**

The same tariff engine is used for the live bill preview, persisted bill records, printable bills, and downloadable bill documents.

## Database Assignment

The PostgreSQL schema contains the following normalized tables and relationships:

| Table | Assigned responsibility |
| --- | --- |
| `users` | Administrator username, password hash, display name, role, timestamps |
| `customers` | Customer code, name, service address, phone, email, unique meter number |
| `meter_readings` | Customer link, previous/current readings, calculated units, reading date |
| `bills` | Customer and source-reading links, tariff charges, totals, bill status, due date |
| `payments` | Bill link, payment amount/method/reference/date, unique receipt number |

### Data Integrity Rules

- Primary keys exist on every table.
- Foreign keys enforce customer → readings → bills → payments relationships.
- Username, customer code, meter number, bill number, billed reading, payment bill, and receipt number are unique where required.
- One meter reading can create only one bill.
- One bill can have only one payment.
- Payment settlement and bill status update occur in a database transaction.
- Deleting a demonstration customer removes its linked operational data through configured cascading rules.

## Functional Validation Assignment

The completed system validates these conditions server-side:

- Customer name, address, phone, email, and meter number are required.
- Phone numbers must use an accepted number format.
- Email addresses must use a valid email format.
- Meter numbers are unique.
- Current reading must be greater than previous reading.
- A new previous reading cannot be lower than the consumer’s latest recorded current reading.
- Consumption is always positive for a submitted reading.
- Fixed charge and tax inputs cannot be negative.
- A reading cannot be billed twice.
- A payment amount must be positive and exactly equal to the bill total.
- A paid bill cannot receive another payment.
- Paid bills cannot be deleted.

## Included Demonstration Data

First login against an empty PostgreSQL database automatically creates:

- One `admin` user
- Five electricity consumers
- Five historic meter readings
- Five electricity bills using the official progressive tariff
- Two completed payments and three pending bills

This allows dashboard, report, payment, search, and billing-history features to be demonstrated immediately.

## Test Cases for Viva / Demonstration

| Test | Expected result |
| --- | --- |
| Sign in with `admin / Admin@123` | Admin dashboard opens securely |
| Search a consumer by name, code, or meter | Matching record appears |
| Register duplicate meter number | Server rejects the request |
| Save a lower current reading | Server rejects the invalid reading |
| Record a valid meter reading | Units are calculated and shown in history |
| Bill 250 consumed units | Progressive slab result follows the worked example |
| Generate a second bill for one reading | Duplicate bill prevention is shown |
| Enter a payment lower than bill total | Payment validation rejects it |
| Settle a pending bill at the exact total | Bill becomes Paid and a receipt is created |
| Pay an already paid bill again | Duplicate payment prevention is shown |
| Use bill-history search | Search works by bill number, customer code, or meter number |
| Select a month in reports | Month-wise billing, payment, and pending-bill figures update |
| Print/download a bill or receipt | Official document is generated in the browser |

## Installation and Run Assignment

1. Install Node.js 20+ and PostgreSQL 14+.
2. Run `npm install`.
3. Configure `.env` with `DATABASE_URL` and an appropriate production `SESSION_SECRET`.
4. Run `npx drizzle-kit push` to apply the database schema.
5. Run `npm run dev`.
6. Open `http://localhost:3000` and sign in using the supplied demo credentials.

The detailed configuration, schema overview, installation steps, production notes, and test guidance are also maintained in [`README.md`](./README.md).

## Acceptance Criteria

This project is accepted when the following full workflow works end-to-end:

**Login → Customer → Meter Reading → Bill Calculation → Bill Generation → Printable/Downloadable Bill → Payment → Receipt → Dashboard → Search → Reports → Bill History**

The current GridBill implementation fulfills this assigned scope with a responsive professional UI, PostgreSQL persistence, server-side validation, error handling, realistic sample data, and documentation suitable for a final-year college project submission.

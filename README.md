# GridBill — Electricity Bill Management System

A complete full-stack Electricity Bill Management System for an electricity board. The project is built for a final-year/college demonstration while retaining real operational safeguards: authenticated administrator access, PostgreSQL persistence, unique identifiers, progressive tariffs, duplicate-payment protection, printable documents, and month-wise reporting.

## Features

- **Secure administrator login** using a signed, HTTP-only session cookie and salted password hashing.
- **Customer management** — create, search, edit, and delete consumers with unique meter numbers and complete contact details.
- **Meter reading history** — record date-stamped readings, auto-calculate consumption, and reject invalid or backward readings.
- **Progressive tariff engine** — applies slab pricing accurately:
  - 0–100 units: ₹1.50/unit
  - 101–200 units: ₹2.50/unit
  - 201–500 units: ₹4.00/unit
  - Above 500 units: ₹6.00/unit
- **Bill generation** — unique bill number, calculation breakdown, fixed charge, tax, due date, print-ready consumer bill, downloadable official bill file, and one bill per reading.
- **Payments** — exact amount validation, one payment per bill, payment method/reference, unique receipt number, printable/downloadable receipt, and automatic Paid status.
- **Dashboard & reports** — customer/bill/payment KPIs, total units, revenue, pending collections, searchable bill history, payment ledger, and month-wise reports.
- **Sample data** — the first successful login seeds five realistic customers, readings, bills, and sample payments.

## Technology Stack

- Next.js 16 (App Router) + React 19 + TypeScript
- PostgreSQL
- Drizzle ORM and Drizzle Kit
- Tailwind CSS v4 base integration with a custom responsive visual system

## Installation & Configuration

### Prerequisites

- Node.js 20 or later
- PostgreSQL 14 or later
- npm

### 1. Install dependencies

```bash
npm install
```

### 2. Configure environment variables

Create/update `.env` in the project root:

```env
DATABASE_URL=postgresql://postgres:postgres@127.0.0.1:5432/app_db
SESSION_SECRET=replace-this-with-a-long-random-production-secret
```

Create the database if needed:

```sql
CREATE DATABASE app_db;
```

### 3. Create database tables

```bash
npx drizzle-kit push
```

### 4. Run the application

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Demo Login

| Field | Value |
| --- | --- |
| Username | `admin` |
| Password | `Admin@123` |

The administrator and demonstration data are created automatically on the first login against an empty database.

## Data Model

| Table | Purpose |
| --- | --- |
| `users` | Administrator credentials and roles |
| `customers` | Consumer identity, contact, service address, and unique meter number |
| `meter_readings` | Previous/current readings, calculated consumption, date, and history |
| `bills` | Unique bill, source reading, tariff components, total, due date, and status |
| `payments` | One settlement per bill, method/reference, date, and unique receipt |

Relationships are enforced with primary keys and foreign keys. The database has unique constraints for username, customer code, meter number, bill number, billed reading, payment bill, and receipt number.

## Validation & Business Rules

1. All essential customer fields are required; email and phone formats are validated.
2. Meter numbers are unique across all customer accounts.
3. Current meter reading must be greater than the previous reading.
4. New readings cannot start below the consumer’s last saved current reading.
5. Units are always calculated as `current reading − previous reading`.
6. Tariffs are progressive rather than applying a single rate to all units.
7. A meter reading can generate only one bill.
8. Paid bills cannot be deleted.
9. Payment must be positive and match the bill total exactly.
10. One database-constrained payment is allowed for each bill; status becomes Paid atomically.

## Suggested Demonstration Test Cases

| # | Action | Expected result |
| --- | --- | --- |
| 1 | Log in with `admin / Admin@123` | Dashboard loads with sample data |
| 2 | Add a customer with a new meter | Customer appears in registry with unique code |
| 3 | Add the same meter number again | Request is blocked with a duplicate-meter message |
| 4 | Submit current reading lower than previous | Validation error; no reading stored |
| 5 | Submit a valid reading | Units are calculated and history is updated |
| 6 | Generate a bill for 250 units | Slabs calculate as 100×1.50 + 100×2.50 + 50×4.00, before fixed/tax charges |
| 7 | Generate another bill from that reading | Duplicate-bill request is blocked |
| 8 | Pay a pending bill for an incorrect amount | Exact-amount validation blocks payment |
| 9 | Pay it for the displayed total | Bill switches to Paid and a unique receipt is issued |
| 10 | Submit another payment for the same bill | Duplicate payment is blocked |
| 11 | Search with a bill number, customer ID, or meter | Matching bill history is displayed |
| 12 | Select a month under Reports | Billing, revenue, pending, and payment report refresh |

## Project Structure

```text
src/
  app/                    # App Router page and route handlers
    api/                  # Auth, customers, readings, bills, payments, reports
  components/
    electricity-portal.tsx # Responsive operator interface
  db/
    schema.ts             # Drizzle PostgreSQL schema and constraints
  lib/
    auth.ts               # Password/session security
    tariff.ts             # Progressive tariff calculations
    seed.ts               # First-run demo records
    data.ts               # Dashboard/bill queries
    validation.ts         # Server validation helpers
```

## Production Notes

- Set a strong unique `SESSION_SECRET` before deployment.
- Run behind HTTPS so cookies use the `Secure` flag in production.
- Back up PostgreSQL routinely and protect access to `DATABASE_URL`.
- The supplied delete action cascades operational records for demonstration flexibility. A real utility should generally soft-delete consumers to retain regulatory history.

## Build Validation

```bash
npx next typegen
npm exec tsc -- --noEmit
npm run build
```

---

GridBill is designed as a complete project demonstration: create a consumer, enter their reading, generate the progressive-tariff bill, collect payment, print bill/receipt, and inspect the month-wise report.

# EasyCar data governance starter set: Reservations & Rentals

A minimum viable governance pilot for one business domain of EasyCar, a car rental company. It defines what is in scope, what the key terms mean, how data quality is tested, how fields are classified and who is accountable. The quality rules run against the data, and the results are reported below.

| # | Deliverable | Where |
|---|---|---|
| 1 | Domain and key assets | [Section 1](#1-domain-and-key-assets) |
| 2 | Business glossary | [Section 2](#2-business-glossary) |
| 3 | Data quality rules and results | [Section 3](#3-data-quality-rules) |
| 4 | Field-level classification | [Section 4](#4-field-level-classification) |
| 5 | Ownership | [Section 5](#5-ownership) |
| 6 | Governance charter outline (stretch) | [docs/governance-charter.md](docs/governance-charter.md) |

## Main findings

- All four quality rules pass on the 2,000 reservations in the extract.
- `dim_customers.phone` is blank for all 500 customers, so it can't be used for customer contact.
- 166 reservations start before an earlier reservation of the same car has ended. They may be double bookings or cancelled reservations. The data can't tell us which.
- `fact_reservations` has no status field. Cancellations, no-shows and completed rentals can't be identified until one is added.

## 1. Domain and key assets

**Domain:** Reservations & Rentals

| Asset | What it represents | Rows | Primary consumers |
|---|---|---:|---|
| `fact_reservations` | One row per reservation, with car, customer, branches, dates, payment method and amount | 2,000 | BI, Finance, Operations |
| `dim_customers` | Customer master data, including personal data | 500 | BI, Customer Support |
| `dim_cars` | Vehicle fleet, with model, year and category | 200 | BI, Fleet Operations |

```mermaid
erDiagram
    dim_customers ||--o{ fact_reservations : "customer_id"
    dim_cars ||--o{ fact_reservations : "car_id"
```

## 2. Business glossary

### Reservation

**Definition:** A recorded agreement to rent one car to one customer between a start date and an end date. Each reservation is one row in `fact_reservations`, identified by `id`. It counts from its `booking_date`, whether or not the car is later picked up.

- **Includes:** a reservation booked today for a pickup next month.
- **Excludes:** a price quote or website search that was never saved as a reservation. A reservation is also not proof of a completed rental.
- **Owner role:** Head of Reservations

### One-way rental

**Definition:** A reservation whose return branch differs from its pickup branch. The test is `pickup_branch_id <> return_branch_id`. It is used for fleet repositioning and pricing analysis. Until a status field exists, it describes the planned route, not a confirmed return.

- **Includes:** pickup at branch 3 and return at branch 9.
- **Excludes:** pickup and return at the same branch, however far the car was driven.
- **Owner role:** Head of Fleet Operations
- **In the extract:** 1,818 of 2,000 reservations (90.9%)

### Booking lead time

**Definition:** The number of calendar days between making a reservation and its scheduled start. The formula is `start_date - booking_date`. It is measured in days because the source stores dates without times. It is used for demand forecasting and branch staffing.

- **Includes:** a reservation booked on 11 January for 24 January, which has a lead time of 13 days.
- **Excludes:** the length of the rental itself, which is `total_days`.
- **Owner role:** Head of Reservations
- **In the extract:** 1 to 30 days, median 16

## 3. Data quality rules

All rules apply to `fact_reservations`.

| ID | Dimension | Field | Rule | Threshold | Severity | Owner role |
|---|---|---|---|---:|---|---|
| DQ-01 | Completeness | `customer_id` | Value is not null or blank | 99.95% | P1 | Reservations Analytics Lead |
| DQ-02 | Validity | `payment_method` | Value is one of `Bank Transfer`, `Credit Card`, `Debit Card`, `PayPal` | 99.9% | P2 | Head of Reservations |
| DQ-03 | Uniqueness | `id` | Value appears exactly once | 100% | P1 | Data Platform Lead |
| DQ-04 | Validity | `start_date`, `end_date` | `end_date >= start_date` | 99.9% | P2 | Head of Reservations |

The allowed set in DQ-02 is taken from the values in the extract. The Head of Reservations should confirm it.

**Severity:** P1 blocks reporting until fixed. P2 is fixed within the current reporting cycle. P3 goes to the backlog.

### Results

| ID | Rule | Rows passed | Pass rate | Threshold | Result |
|---|---|---:|---:|---:|---|
| DQ-01 | `customer_id` is present | 2,000 / 2,000 | 100.00% | 99.95% | Pass |
| DQ-02 | `payment_method` is in the allowed set | 2,000 / 2,000 | 100.00% | 99.9% | Pass |
| DQ-03 | `id` is unique | 2,000 / 2,000 | 100.00% | 100% | Pass |
| DQ-04 | `end_date >= start_date` | 2,000 / 2,000 | 100.00% | 99.9% | Pass |

Other observations (no threshold set):

- Customers with a blank `phone`: 500 / 500
- Reservations overlapping an earlier one of the same car: 166 / 2,000

### Reproduce the results

The script needs Python 3.8 or later and no extra packages. Place the CSV files in `data/` as described in [data/README.md](data/README.md), then run:

```bash
python scripts/run_dq_checks.py
```

It exits with code 1 if any rule misses its threshold, so it can be used as a pipeline check.

## 4. Field-level classification

**Levels:** Public (can be published), Internal (employees), Confidential (role-based access), Restricted (named individuals only).

### `fact_reservations`

| Field | Classification | Handling note |
|---|---|---|
| `id` | Internal | Has no meaning outside EasyCar; safe in internal reports |
| `customer_id` | Confidential | Links to personal data; drop or pseudonymise in wide-access extracts |
| `car_id` | Internal | Fleet key; no personal data |
| `pickup_branch_id`, `return_branch_id` | Internal | Safe in aggregate; shows a person's movements when joined to a customer |
| `start_date`, `end_date`, `booking_date` | Internal | Safe in aggregate; treat as Confidential when joined to a customer |
| `payment_method` | Internal | Holds the method only; reclassify if card or account details are ever added |
| `total_days` | Internal | Derived from the dates; safe for internal analytics |
| `total_amount` | Confidential | Commercially sensitive revenue data; limit to Finance and approved BI users |

### `dim_customers`

| Field | Classification | Handling note |
|---|---|---|
| `id` | Confidential | Same key as `customer_id`; same handling |
| `name`, `email`, `phone` | Confidential | Identifies a person directly; role-based access and limited export |
| `date_of_birth` | Restricted | Identity theft risk; share an age band instead |
| `driver_license_number` | Restricted | Government-issued identifier; mask by default, encrypt at rest and log access |

### `dim_cars`

| Field | Classification | Handling note |
|---|---|---|
| `id` | Internal | Fleet key; no personal data |
| `license_plate` | Confidential | Can be traced to a renter when joined to reservations |
| `model`, `year`, `category` | Public | Describes the cars offered to customers |

## 5. Ownership

These are role placeholders, to be confirmed when EasyCar formalises its RACI.

| Asset | Data Owner (business) | Data Steward | Data Custodian |
|---|---|---|---|
| `fact_reservations` | Head of Reservations | Reservations Analytics Lead | Data Platform Lead |
| `dim_customers` | Head of Customer Experience | CRM Data Steward | Data Platform Lead |
| `dim_cars` | Head of Fleet Operations | Fleet Analyst | Data Platform Lead |

## Next steps

1. Add a `status` field to `fact_reservations`, then define Cancellation and No-show in the glossary.
2. Find out why `dim_customers.phone` is empty: a failed load, or numbers never collected.
3. Review the overlapping reservations with Fleet Operations and add a rule for them.

## Repository structure

```text
.
├── README.md
├── data/
│   └── README.md
├── docs/
│   └── governance-charter.md
└── scripts/
    └── run_dq_checks.py
```

## Context

Lab assignment for Module 1, Data Governance Foundations, by Dr. Florian Detzel (bi-academy.org). EasyCar is the course's case study.
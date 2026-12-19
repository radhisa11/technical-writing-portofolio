# Functional Specification Document (FSD)
## Waste Bank System: Household Waste Deposit Module

> **Note:** This is a fictional sample created for portfolio purposes. All names, data, and business rules are illustrative and do not represent any real company or client.

---

## 1. Document Control

| Field | Detail |
|---|---|
| Document ID | FSD-WBS-001 |
| Version | 1.0 |
| Status | Draft for Review |
| Author | Radhisa Ramadhani |
| Last Updated | 2026-12-19 |

**Revision history**

| Version | Date | Author | Description |
|---|---|---|---|
| 0.1 | 2026-12-10 | Radhisa Ramadhani | Initial draft |
| 1.0 | 2026-12-19 | Radhisa Ramadhani | Added business rules and acceptance criteria |

---

## 2. Introduction

### 2.1 Purpose
This document describes the functional requirements of the **Household Waste Deposit** module of the Waste Bank System. It is intended for developers, QA testers, and business stakeholders as the shared reference for what the module must do.

### 2.2 Scope

**In scope**
- Registering waste bank members
- Recording waste deposits by waste category and weight
- Calculating deposit value automatically
- Viewing member balance and deposit history
- Monthly deposit report for administrators

**Out of scope**
- Cash withdrawal and payment gateway integration
- Waste pickup scheduling
- Mobile push notifications

### 2.3 Definitions

| Term | Meaning |
|---|---|
| Waste bank | A community facility where members deposit sorted waste in exchange for balance |
| Member | A resident registered in the waste bank |
| Officer | Waste bank staff who weigh and record deposits |
| Admin | User who manages master data and reports |
| Deposit | One transaction of waste submitted by a member |

---

## 3. Business Overview

### 3.1 Problem Statement
Deposits are currently recorded in paper notebooks. This causes calculation errors, slow balance checks, and no reliable monthly reporting.

### 3.2 Objectives
1. Replace manual recording with a digital system.
2. Calculate deposit value automatically and consistently.
3. Give members transparent access to their balance and history.
4. Produce monthly reports in under one minute.

### 3.3 User Roles

| Role | Description | Main Permissions |
|---|---|---|
| Member | Registered resident | View own balance and history |
| Officer | Waste bank staff | Register members, record deposits |
| Admin | System manager | Manage waste categories and prices, view and export reports |

---

## 4. Process Flow and Use Case
## 4.1 Flow Diagram

```mermaid
flowchart TD
    A[Member brings sorted waste] --> B[Officer searches member]
    B --> C{Member found?}
    C -- No --> D[Officer registers new member]
    D --> E
    C -- Yes --> E[Officer selects waste category and enters weight]
    E --> F[System calculates deposit value]
    F --> G[Officer confirms deposit]
    G --> H[System saves transaction and updates balance]
    H --> I[System shows deposit receipt]
```

## 4.2 Use Case Diagram
![use case diagram](images/waste-bank-system.drawio.png)


*Figure 1. Use Case Diagram*

---

## 5. Functional Requirements

### FR-001 Member Registration

| Item | Detail |
|---|---|
| Actor | Officer |
| Description | The system shall allow an officer to register a new member. |
| Priority | High |

**Requirements**
- FR-001.1: The system shall require full name, address, and phone number.
- FR-001.2: The system shall generate a unique member ID (format: `WB-YYYY-NNNN`).
- FR-001.3: The system shall reject a phone number that is already registered.

### FR-002 Record Waste Deposit

| Item | Detail |
|---|---|
| Actor | Officer |
| Description | The system shall allow an officer to record a deposit for a registered member. |
| Priority | High |

**Requirements**
- FR-002.1: The system shall allow the officer to search a member by member ID, name, or phone number.
- FR-002.2: The system shall allow one deposit to contain multiple waste categories.
- FR-002.3: The system shall calculate `subtotal = weight (kg) × price per kg` for each item.
- FR-002.4: The system shall calculate the deposit total as the sum of all subtotals.
- FR-002.5: The system shall add the deposit total to the member balance after confirmation.
- FR-002.6: The system shall generate a receipt containing date, officer name, items, and total.

### FR-003 View Balance and History

| Item | Detail |
|---|---|
| Actor | Member, Officer |
| Description | The system shall display the current balance and deposit history. |
| Priority | Medium |

**Requirements**
- FR-003.1: The system shall display the member's current balance.
- FR-003.2: The system shall list deposits sorted from newest to oldest.
- FR-003.3: The system shall allow filtering history by date range.
- FR-003.4: A member shall only see their own data.

### FR-004 Manage Waste Categories and Prices

| Item | Detail |
|---|---|
| Actor | Admin |
| Description | The system shall allow the admin to maintain waste categories and prices. |
| Priority | Medium |

**Requirements**
- FR-004.1: The system shall allow the admin to add, edit, and deactivate a category.
- FR-004.2: A price change shall apply only to new deposits, not to past transactions.

### FR-005 Monthly Deposit Report

| Item | Detail |
|---|---|
| Actor | Admin |
| Description | The system shall generate a monthly deposit report. |
| Priority | Medium |

**Requirements**
- FR-005.1: The system shall summarize total weight and total value per waste category.
- FR-005.2: The system shall list the top 10 members by deposit weight.
- FR-005.3: The system shall allow export to PDF and Excel.

---

## 6. Business Rules

| ID | Rule |
|---|---|
| BR-01 | Weight is recorded in kilograms with a maximum of two decimal places. |
| BR-02 | Minimum weight per item is 0.1 kg. |
| BR-03 | Only active waste categories can be selected in a new deposit. |
| BR-04 | A confirmed deposit cannot be edited. Corrections are made through a reversal entry by an admin. |
| BR-05 | A member ID cannot be deleted once it has transactions. |

---

## 7. Data Requirements

### 7.1 Data Dictionary

**Table: `members`**

| Column | Type | Required | Description |
|---|---|---|---|
| member_id | VARCHAR(12) | Yes | Primary key, format `WB-YYYY-NNNN` |
| full_name | VARCHAR(100) | Yes | Member's full name |
| address | TEXT | Yes | Residential address |
| phone | VARCHAR(15) | Yes | Unique phone number |
| balance | DECIMAL(12,2) | Yes | Current balance, default 0 |
| created_at | DATETIME | Yes | Registration timestamp |

**Table: `waste_categories`**

| Column | Type | Required | Description |
|---|---|---|---|
| category_id | INT | Yes | Primary key |
| name | VARCHAR(50) | Yes | Category name (for example: Plastic Bottle) |
| price_per_kg | DECIMAL(10,2) | Yes | Current price per kilogram |
| is_active | BOOLEAN | Yes | Whether the category can be selected |

**Table: `deposits`**

| Column | Type | Required | Description |
|---|---|---|---|
| deposit_id | INT | Yes | Primary key |
| member_id | VARCHAR(12) | Yes | Foreign key to `members` |
| officer_id | INT | Yes | User who recorded the deposit |
| total_value | DECIMAL(12,2) | Yes | Sum of all item subtotals |
| created_at | DATETIME | Yes | Deposit timestamp |

**Table: `deposit_items`**

| Column | Type | Required | Description |
|---|---|---|---|
| item_id | INT | Yes | Primary key |
| deposit_id | INT | Yes | Foreign key to `deposits` |
| category_id | INT | Yes | Foreign key to `waste_categories` |
| weight_kg | DECIMAL(6,2) | Yes | Weight in kilograms |
| price_per_kg | DECIMAL(10,2) | Yes | Price at the time of deposit |
| subtotal | DECIMAL(12,2) | Yes | `weight_kg × price_per_kg` |

---

## 8. Non-Functional Requirements

| Area | Requirement |
|---|---|
| Performance | Saving a deposit shall complete within 3 seconds. |
| Security | Users must log in. Access is restricted by role. |
| Availability | The system shall be available 99% of operating hours. |
| Audit | Every deposit shall record the officer and timestamp. |
| Usability | An officer shall be able to record a deposit in under 2 minutes. |

---

## 9. Acceptance Criteria

| ID | Scenario | Expected Result |
|---|---|---|
| AC-01 | Officer registers a member with a phone number that already exists | System shows an error and does not save the member |
| AC-02 | Officer records 2.50 kg of plastic at 3,000/kg | Subtotal is 7,500 and is added to the member balance |
| AC-03 | Officer enters a weight of 0.05 kg | System rejects the input (BR-02) |
| AC-04 | Admin changes a category price | Past deposits keep their old price, new deposits use the new price |
| AC-05 | Member opens history | Member sees only their own deposits |

---

## 10. Assumptions and Open Issues

**Assumptions**
- Officers have a stable internet connection at the waste bank.
- Prices are set by the admin and are not negotiated per transaction.

**Open issues**

| No. | Issue | Owner | Status |
|---|---|---|---|
| 1 | Should members be able to withdraw balance in this phase? | Product Owner | Open |
| 2 | Is a printed receipt required, or is a digital receipt enough? | Stakeholder | Open |

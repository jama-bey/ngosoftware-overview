# NGOsoftware

**Projects, donor accounts, invoices and reports for NGOs – in one portal.**
Website: [ngosoftware.app](https://ngosoftware.app)

NGOsoftware is a system for NGOs: run programmes, report to donors and keep the books in one place. Every organisation gets its own portal with its own name, logo, users and reports.

> The source code is private. This repository describes what the software does.

## Programmes and donors

| | |
|---|---|
| **Activity registers** | One register per donor. Record what was done each day, with a different activity on any row, review it by day, week or month, and attach photos, PDFs or Drive links as evidence. Ramadan has its own registers. |
| **Donor accounts and statements** | Activities and costs are billed to the donor's account, payments received are set against them, and statements come in English or Turkish: in full, or as a one-page summary with the balance due. |
| **Donor invoices and receipts** | Numbered invoices and receipts with letterhead, signature and stamp boxes, downloaded as PDF in one click. |
| **Closure reports** | Reports with sections filled in from the project type: challenges, lessons learned, handover and outstanding issues, with photos and documents attached. |
| **Programmes** | Orphan sponsorship, cataract operations, water wells and beneficiary lists, each with its own records, evidence and donor reports. |
| **Qurbani season** | Agreements, animals, payments, distribution and costs per country, with two-person approval for payments. |

## Finance and administration

| | |
|---|---|
| **Books** | Double-entry books built from the records: trial balance, income and expenditure, balance sheet, cash flow, funds by donor and bank reconciliation, with a period close. |
| **Budgets from a price list** | A catalogue of the services delivered, each with a code, price and admin fee. Enter quantities and the budget is calculated. |
| **Supplier payments** | Supplier invoices recorded from the catalogue, showing what is left of every budget. |
| **Staff and payroll** | Staff list, staff ID cards and monthly payroll. |
| **Assets** | Asset register with barcode labels, showing who holds each item and where it is. |
| **Letters and certificates** | Invitation letters, reference letters, handover certificates and receipts with the organisation's own numbering. |

## Built-in controls

- User roles per organisation (Super Admin, Admin, Editor, Viewer) and access per module
- Sensitive changes wait in an **Approvals inbox** before they are saved
- Every change and deletion is kept in an activity record; deleted lists can be restored
- Duplicate money records (receipts, bills, payments) are refused by the server

## Technology

Node.js · Fastify · PostgreSQL (Neon) · Cloudflare · GitHub Actions · Playwright end-to-end tests

## Contact

Jama Abdi Jama · jamaabdi188@gmail.com · Mogadishu, Somalia

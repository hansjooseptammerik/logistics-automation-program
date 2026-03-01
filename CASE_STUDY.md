# Case Study – Logistics Automation Program

## Background

Small and mid-sized logistics companies often rely on manual processes:

- Orders received via PDF email
- Data manually copied into Excel
- Duplicate orders created accidentally
- Routes planned in spreadsheets
- No structured job lifecycle tracking

This results in time loss, human errors and operational inefficiencies.

---

## Objective

Design a system that:

- Automatically extracts structured data from PDF documents
- Supports Excel and Google Sheets ingestion
- Prevents duplicate job creation
- Implements a controlled job lifecycle
- Enables route-based planning
- Separates Manager and Worker operational views

---

## Technical Approach

Backend:
- FastAPI
- Hash-based duplicate detection
- Controlled state transitions
- Modular ingestion layer

Frontend:
- React + Vite
- Component-based architecture
- Role-based UI rendering
- Localization support (ET/EN)

Data Flow:

External Source → Parsing → Validation → Duplicate Detection → State Machine → Route Assignment → Worker View

---

## Key Automation Concepts Demonstrated

- Semi-structured document parsing
- Workflow state machine enforcement
- Duplicate prevention safeguards
- Route grouping logic
- Role separation
- Localization architecture
- Automation-ready ingestion layer

---

## Scalability Potential

This architecture can scale to:

- PostgreSQL database integration
- JWT authentication
- Multi-tenant SaaS model
- Live Google Sheets API integration
- AI-based route optimization
- Enterprise ERP integration

---

## Portfolio Notice

This repository contains a restricted demo version.
The production implementation is not publicly available.

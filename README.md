# Logistics Automation Program (Portfolio Demo)

A workflow automation system designed to process business orders from multiple data sources and convert them into structured, route-ready job entities.

This repository represents a restricted demo version of a larger logistics automation system built for real-world operational workflows.

---

## Core Capabilities

- PDF to structured job parsing (demo invoices)
- Excel (.xlsx) to structured job ingestion
- Google Sheets integration-ready architecture
- Duplicate detection (hash + reference validation)
- Job lifecycle state machine
- Route-based job grouping
- Worker vs Manager operational separation
- Localization (ET / EN)
- Route sheet export

---

## Problem This Solves

Many logistics and service companies still:

- Receive orders via PDF email attachments
- Manually copy data into Excel
- Accidentally create duplicate jobs
- Plan routes in spreadsheets
- Lack structured job lifecycle tracking

This system demonstrates how those manual processes can be automated into a structured workflow engine.

---

## Architecture Overview

The system is ingestion-agnostic and modular.

Data Flow:

External Source (PDF / Excel / Google Sheets)
        ↓
Parsing Layer
        ↓
Validation Layer
        ↓
Duplicate Detection
        ↓
State Machine Engine
        ↓
Route Planner
        ↓
Worker Assignment

Frontend:
- React
- Vite
- TailwindCSS
- i18n architecture

Backend (Demo):
- FastAPI
- File hash validation
- Restricted parsing engine

---

## Data Ingestion Layer

PDF Import
- Extracts client information, address, phone, product lines and quantities
- Duplicate prevention logic
- Designed for semi-structured vendor documents

Excel Import (.xlsx)
- Structured spreadsheet ingestion
- Row-to-job conversion
- Column validation
- Duplicate detection safeguards

Google Sheets (Integration-Ready Design)
- API-based ingestion supported
- Suitable for shared operational sheets
- Enables automation without changing company workflow tools

Public repository contains limited connectors for demonstration purposes only.

---

## Job Lifecycle Logic

Jobs move through controlled states:

New → Ready → In Progress → In Route → Done / Cancelled

State transitions are guarded to prevent invalid workflow movement.

---

## What’s Included

- Frontend UI
- Restricted demo backend
- Two demo invoices for testing
- Route planning structure
- Worker view
- Localization system
- Export view

---

## What’s Intentionally Not Included

To protect the original commercial implementation, this public version does not include:

- Production-grade parsing engine
- Vendor-specific extraction logic
- Full edge-case rule sets
- Real database integration
- Full route optimization logic
- SaaS multi-tenant support

This is a portfolio-safe demonstration build.

---

## Demo Mode Restrictions

This GitHub demo is intentionally restricted:

- Only bundled demo files can be imported
- Backend validates imports using SHA-256 allowlist
- No external PDF ingestion
- No real vendor integrations
- No production secrets included

---

## Quick Start

Frontend:

```bash
npm install
npm run dev
```

Backend (PDF Parsing Demo):

```bash
cd backend
python -m venv .venv

# Windows:
.venv\Scripts\activate

# macOS/Linux:
source .venv/bin/activate

pip install -r requirements.txt
uvicorn app:app --reload --port 8000
```

The frontend expects the backend via Vite proxy configuration.

---

## Portfolio Context

This project was developed as part of a real-world logistics automation initiative.

The architecture demonstrates:

- Workflow system design
- Parsing engine thinking
- Duplicate prevention strategies
- Controlled state machine implementation
- Role-based operational separation
- Localization handling
- Scalable backend design concepts

---

## License

This repository is published under a Custom All Rights Reserved License.

- Commercial usage prohibited
- Redistribution prohibited
- Derivative works prohibited
- Full implementation available privately upon request

See LICENSE for details.

---

## Contact

For inquiries related to:

- PDF data extraction
- Excel or Google Sheets automation
- Workflow digitization
- Logistics systems
- Business process automation

Contact:

Hans Joosep T.

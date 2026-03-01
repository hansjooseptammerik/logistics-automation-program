# Logistics Automation Program (GitHub Demo)

A **local-first logistics workflow demo** showcasing:
- PDF → structured order parsing (demo invoices)
- Duplicate detection (file hash + reference)
- Orders → Routes → Worker view workflow
- Exports (route sheet)
- i18n (ET/EN)

This repository is published as a **portfolio/demo** for automation work (Upwork, client demos).

## What’s included

- **Frontend:** React + Vite + Tailwind
- **Backend (optional):** FastAPI PDF parser **limited to bundled demo PDFs only**
- **Demo invoices:** two sample PDFs used in the UI import flow

## What’s intentionally NOT included

To protect the original commercial project, this public demo **does not include**:
- production-grade parsing logic for real vendor PDFs
- full rule-set / edge-case handling
- vendor-specific heuristics

## Quick start

### 1) Frontend

```bash
npm install
npm run dev
```

### 2) Backend (PDF parsing)

In a second terminal:

```bash
cd backend
python -m venv .venv
# Windows: .venv\\Scripts\\activate
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app:app --reload --port 8000
```

The frontend expects the backend on the same origin in dev via Vite proxy (see `vite.config.*`).

## Demo mode restrictions

This GitHub demo is intentionally restricted:
- Only the bundled PDFs in `public/demo/` can be imported
- The backend verifies imports by **SHA-256 allowlist**

## License

This repository is **All Rights Reserved**. See `LICENSE`.

---

If you want a private live demo or a walkthrough video, contact: **Hans Joosep T.**

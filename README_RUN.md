# Automatsiooni Programm UI (v20)

## Backend (FastAPI)
Windows PowerShell:

```powershell
cd backend
python -m venv .venv
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1

pip install -r requirements.txt
python -m uvicorn app:app --reload --host 127.0.0.1 --port 8000
```

Backend runs at: http://127.0.0.1:8000

## Frontend (Vite)
Open a NEW terminal at project root:

```powershell
npm install
npm run dev
```

Frontend runs at: http://localhost:5173

### Notes
- If you already have a `.venv` folder from an older version, you can delete `backend\.venv` and re-run the commands.
- If PowerShell blocks scripts, the `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` line is enough (only for this terminal).

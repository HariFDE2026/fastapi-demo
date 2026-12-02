# CLAUDE.md - vpro/fastapi

Context for resuming work in this folder. Read this first.

## About the user
- Data engineer learning Python, ETL tooling, OOP, NumPy/pandas/matplotlib, and FastAPI + MongoDB.
- Prefers short, plain explanations with simple examples, and code with comments.
- Runs Windows 11, PowerShell, VS Code. Python 3.13.

## Project
FastAPI + MongoDB Atlas user-authentication API (`main.py`): `POST /register` and `POST /login` (returns a JWT, 30 min expiry).
Details and flow diagrams: [main_explained.md](main_explained.md).

## Folder
| File | Notes |
|---|---|
| `main.py` | the working app (edited and fixed; use this one) |
| `main1.py` | older copy, hard-coded Mongo URL (different cluster) and JWT secret, with bugs. Do not commit. Offer to delete or clean it. |
| `.env` | `MONGO_URL` and `SECRET_KEY`. Git-ignored. **Never print its values.** |
| `requirements.txt` | fastapi, uvicorn, pymongo, pwdlib[argon2], PyJWT, python-dotenv |
| `main_explained.md` | walkthrough with diagrams |

## Run
```powershell
cd C:\Users\hsika\Desktop\FrontEnd\vpro\fastapi
C:\Users\hsika\Desktop\FrontEnd\venv\Scripts\Activate.ps1
uvicorn main:app --reload
```
Swagger: http://127.0.0.1:8000/docs. Venvs on this machine: `FrontEnd\venv`, `FrontEnd\.venv`, `vpro\backend\venv`. Use `python -m pip`.

## State at end of last session
- `main.py` fixed: DuplicateKeyError import, MONGO_URL and SECRET_KEY startup checks, `raise HTTPException` (not `return`), removed bare `except`.
- Atlas connection verified from this machine (ping OK). `college_db.users` has the unique `username` index and **0 documents**, so no registration has ever succeeded.
- **Open issue:** the user could not register through Swagger. Cause still unknown. Needed: HTTP status and response body from Swagger, plus the uvicorn terminal output. Checklist: invalid JSON (422), server not running or stale page, Execute not clicked, Atlas IP allow-list, or running `main1:app` (other cluster) instead of `main:app`.
- User said they forgot their Atlas account password (reset via cloud.mongodb.com "forgot password" or Google/GitHub sign-in). The database user `admin` is separate.
- User chose to keep the same Mongo credentials as given (weak `admin`/`admin`). Recommend changing, but do not change without being asked.

## Pending / next steps
1. Diagnose the Swagger registration failure (see above).
2. Add a protected `GET /students` endpoint with `HTTPBearer` + `Depends` (sample code is in `main_explained.md` section 7). `Students` and `format_student` are already defined.
3. Clean or delete `main1.py`.
4. Harden: stronger Mongo password, restrict Atlas Network Access, password rules.
5. Optional: `ObjectId` lookups use `from bson import ObjectId` (bson ships with pymongo).
6. Unfinished from earlier: add OOP Examples 32-37 to `..\backend\python_notes.md`; the "Q1 (Jan-Mar) report" request never got a data source or format.

## Related files elsewhere
- `..\backend\python_notes.md`: Python notes, sections 1-11.
- `..\backend\vibe_graphs.py`: matplotlib 2x4 dashboard.
- `..\backend\matplotlib_test.py`: user's bar-chart practice.

## Conventions
- Explain before changing; ask before deleting files.
- Keep secrets out of code, docs and chat.
- Line endings in `main.py` are CRLF.

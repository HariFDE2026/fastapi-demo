---
title: FastAPI + MongoDB auth - session notes
tags: [python, fastapi, mongodb, jwt, learning]
created: 2026-11-26
status: in-progress
---

# FastAPI + MongoDB auth - session notes

Copy this file into your Obsidian vault. Links use `[[wikilink]]` style, so they resolve once matching notes exist.

## Summary
A small API with `POST /register` and `POST /login`. Passwords are hashed with Argon2, users are stored in MongoDB Atlas, and login returns a JWT valid for 30 minutes. Full walkthrough: [[main_explained]].

## Flow (login)
```
client -> POST /login {username, password}
       -> find user in MongoDB
       -> verify Argon2 hash
       -> 401 if no match / else JWT (sub, exp 30 min, HS256)
       -> client stores token, sends "Authorization: Bearer <token>"
```

## Concepts learned
- [[Pydantic BaseModel]]: describes request JSON, automatic 422 on bad input.
- [[Password hashing]]: one-way and salted; `hash()` and `verify()`.
- [[JWT]]: header.payload.signature; payload is readable, not secret; signed with `SECRET_KEY`.
- [[MongoDB unique index]]: the database rejects duplicates, so `DuplicateKeyError` becomes HTTP 409.
- [[HTTP status codes]]: 200 ok, 401 wrong credentials, 409 duplicate, 422 bad body, 500 server error.
- [[ObjectId]]: `from bson import ObjectId` (bson ships with pymongo); convert with `str()` for JSON.
- `raise HTTPException` sends the error; `return HTTPException` does not.
- `.env` plus `load_dotenv()` keeps secrets out of code; missing `MONGO_URL` makes `MongoClient(None)` connect to localhost.

## Bugs found and fixed in main.py
- [x] missing `DuplicateKeyError` import
- [x] `MONGO_URL` missing leading to a silent localhost fallback
- [x] no `SECRET_KEY` check
- [x] `return HTTPException` changed to `raise`
- [x] bare `except:` swallowed errors

## Open items
- [ ] Swagger `/register` fails for the user. Collect the status code, response body and uvicorn output.
- [ ] Add protected `GET /students` (`HTTPBearer`, `Depends`).
- [ ] Delete or clean `main1.py` (hard-coded URL and secret).
- [ ] Replace the weak Mongo password, restrict Atlas Network Access.
- [ ] Add OOP Examples 32-37 to [[python_notes]].

## Run
```powershell
cd C:\Users\hsika\Desktop\FrontEnd\vpro\fastapi
C:\Users\hsika\Desktop\FrontEnd\venv\Scripts\Activate.ps1
uvicorn main:app --reload
```
Swagger: http://127.0.0.1:8000/docs

## Related
- [[python_notes]]: Python and OOP notes
- [[vibe_graphs]]: matplotlib dashboard

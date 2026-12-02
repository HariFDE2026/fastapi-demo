# main.py explained

A walkthrough of `vpro/fastapi/main.py`: what it does, how the pieces connect (with flow diagrams), a top-to-bottom explanation of every block, and how to run and test it.
[[new link]]
Contents
1. What this application does
2. Graphical flows
3. How to run it
4. Code explained from top to bottom
5. Key concepts
6. How to test it (Swagger)
7. What is not implemented yet
8. Security notes
9. Troubleshooting
10. Files in this folder

---

## 1. What this application does

[[new link]]


| Endpoint | Purpose |
|---|---|
| `POST /register` | create a new user account (username and password) |
| `POST /login` | check the credentials and return a **JWT access token** |

No endpoint uses the token yet. The student code (`Students`, `format_student`, the `students` collection) and the token imports (`Depends`, `HTTPBearer`) are set up for the next step but are not used.

---

## 2. Graphical flows

### 2.1 Big picture (architecture)

```
  Client (Swagger /docs, React app, curl)
        |
        |  JSON over HTTP  (POST /register, POST /login)
        v
  +--------------------------------------------+
  |  FastAPI app  (main.py, run by uvicorn)    |
  |                                            |
  |   Pydantic model  Users   -> validates JSON|
  |   pwdlib (Argon2)         -> hash / verify |
  |   PyJWT                   -> create token  |
  |   HTTPException           -> error replies |
  +--------------------------------------------+
        |
        |  pymongo (MongoClient)
        v
  +--------------------------------------------+
  |  MongoDB Atlas (cloud)                     |
  |   database  college_db                     |
  |     collection  users     (unique username)|
  |     collection  students  (not used yet)   |
  +--------------------------------------------+
```

### 2.2 What happens when the server starts

```
  uvicorn main:app --reload
        |
        v
  import main.py  (runs top to bottom, once)
        |
        v
  load_dotenv()  -> reads .env into environment variables
        |
        v
  MONGO_URL set? ----no----> RuntimeError, app does not start
        | yes
        v
  SECRET_KEY set? ---no----> RuntimeError, app does not start
        | yes
        v
  MongoClient(MONGO_URL)  -> prepares the connection
        |
        v
  users.create_index("username", unique=True)
        |   (first real contact with Atlas)
        |-- Atlas unreachable / wrong login --> wait ~30 s, ServerSelectionTimeoutError
        v
  define models, helper, password_hash
        |
        v
  app = FastAPI()  +  register the 2 routes
        |
        v
  Server ready: http://127.0.0.1:8000   (Swagger at /docs)
```

### 2.3 POST /register flow

```
  Client sends  { "username": "ram", "password": "ram@123" }
        |
        v
  FastAPI + Pydantic: body matches model Users?
        |--- no ---> 422 Unprocessable Entity (automatic)
        | yes
        v
  hashed = password_hash.hash("ram@123")      -> "$argon2id$v=19$..."
        |
        v
  users.insert_one({ username, password: hashed })
        |
        |--- username already in collection (unique index)
        |         -> DuplicateKeyError
        |         -> HTTPException 409 "user name already existed"
        | ok
        v
  200  { "message": "Registration Successful !!!" }
```

### 2.4 POST /login flow

```
  Client sends  { "username": "ram", "password": "ram@123" }
        |
        v
  Body matches model Users? --no--> 422
        | yes
        v
  existed_user = users.find_one({ "username": "ram" })
        |
        v
  existed_user is None ?  ----yes----+
        | no                         |
        v                            |
  password_hash.verify(plain, stored_hash)                 
        |--- does not match ---------+
        | matches                    |
        v                            v
  build JWT:                   raise HTTPException 401
    sub = "ram"                "username or password not matches"
    exp = now + 30 minutes     (same message for both cases)
  sign with SECRET_KEY (HS256)
        |
        v
  200  { message, access_token: "eyJ...", token_type: "bearer" }
```

### 2.5 End-to-end user journey

```
  Register          Login                      Later calls (next step, not built yet)
  --------          -----                      ---------------------------------------
  POST /register -> POST /login -> token  ->   GET /students
  stores hash       checks hash    (30 min)    Header: Authorization: Bearer <token>
                    returns JWT                 get_current_user decodes the token
                                                valid   -> endpoint runs
                                                invalid -> 401
```

---

## 3. How to run it

```powershell
cd C:\Users\hsika\Desktop\FrontEnd\vpro\fastapi
C:\Users\hsika\Desktop\FrontEnd\venv\Scripts\Activate.ps1
uvicorn main:app --reload
```

- Open `http://127.0.0.1:8000/docs` for the interactive Swagger page.
- `main:app` means: file `main.py`, variable `app`. (`main1:app` would run the other file.)
- `--reload` restarts the server when you save the file.
- `.env` must be in the same folder (`vpro/fastapi/.env`) and contain `MONGO_URL` and `SECRET_KEY`. It is git-ignored.

---

## 4. Code explained from top to bottom

Line numbers refer to the current `main.py`.

### 4.1 Imports (lines 1 to 33)

```python
from fastapi import FastAPI,HTTPException,Depends          # line 5
```
- `FastAPI`: the framework class. One object of it is your web app.
- `HTTPException`: raised to stop a request and send an error status (401, 409, ...).
- `Depends`: will run a helper (like a token check) before an endpoint. **Not used yet.**

```python
from pymongo import MongoClient                            # line 9
from pymongo.errors import DuplicateKeyError               # line 12
```
- `MongoClient`: connects Python to MongoDB Atlas.
- `DuplicateKeyError`: the error MongoDB raises when a value that must be unique already exists. Used in `/register`.

```python
import os                                                  # line 15
from dotenv import load_dotenv                             # line 18
```
- `os.getenv("NAME")` reads an environment variable.
- `load_dotenv()` reads the `.env` file and puts its lines into environment variables. The comment on line 14 ("loads the .env file") describes `os`, but the real loading is done by `load_dotenv`.

```python
from pwdlib import PasswordHash                            # line 22
import jwt                                                 # line 25
```
- `PasswordHash`: hashes and verifies passwords.
- `jwt`: from the pip package **PyJWT**. Creates and reads tokens.

```python
from datetime import datetime,timedelta,timezone           # line 28
```
- Used to compute the token expiry time (now + 30 minutes, in UTC).

```python
from fastapi.security import HTTPBearer,HTTPAuthorizationCredentials   # line 31
from pydantic import BaseModel                                           # line 33
```
- `HTTPBearer` and `HTTPAuthorizationCredentials` will read the `Authorization: Bearer ...` header. **Not used yet.**
- `BaseModel`: base class for describing the shape of JSON data.

### 4.2 Configuration and startup checks (lines 36 to 45)

```python
load_dotenv()                                  # 36  loads .env into memory
MONGO_URL = os.getenv("MONGO_URL")             # 37  read the DB address
if not MONGO_URL:                              # 39
    raise RuntimeError("MONGO_URL is not set, check the .env file")   # 40
SECRET_KEY = os.getenv("SECRET_KEY")           # 42  read the token-signing secret
if not SECRET_KEY:                             # 43
    raise RuntimeError("SECRET_KEY is not set, check the .env file")  # 44
client = MongoClient(MONGO_URL)                # 45  connection object
```

Why the two `if` checks matter:
- `os.getenv` returns `None` if the variable is missing. `MongoClient(None)` would then silently connect to a database **on your own computer**, and you would wonder why Atlas stays empty. The check turns that into a clear startup error.
- `jwt.encode` cannot sign without a key, so a missing `SECRET_KEY` would only fail later inside `/login`. Failing at startup is easier to debug.
- Secrets live in `.env`, not in code, so they are not pushed to GitHub.

### 4.3 Database and collection (lines 47 to 52)

```python
db = client["college_db"]            # 48  database (created on first write)
collection = db["students"]          # 50  students collection (not used yet)
users = db["users"]                  # 51  users collection
users.create_index("username",unique=True)   # 52
```
- A MongoDB **database** holds **collections** (like tables), which hold **documents** (like rows, shaped as JSON).
- `create_index(..., unique=True)` tells MongoDB: no two documents may have the same `username`. This is enforced by the database itself, so it is safe even when two registration requests arrive at the same moment.
- Creating an index is safe to repeat. If it already exists, nothing happens.
- This line is the first real network call. If Atlas cannot be reached (wrong password, your IP not allowed), the app waits about 30 seconds and then fails with `ServerSelectionTimeoutError`.

### 4.4 Data models (lines 54 to 62)

```python
class Users(BaseModel):
    username: str
    password: str

class Students(BaseModel):
    name: str
    age: int
    course : str
```
- A model describes the JSON an endpoint accepts. When an endpoint has a parameter typed `Users`, FastAPI:
  1. reads the request body,
  2. checks both fields exist and are strings,
  3. gives you a ready object (`user.username`, `user.password`),
  4. replies **422** automatically if the body is wrong,
  5. shows the expected body in Swagger.
- `Students` is defined for a future endpoint and is unused.

### 4.5 Helper function (lines 64 to 69)

```python
def format_student(student):
    student["id"] = str( student.pop("_id") )
    return student
```
- MongoDB adds an `_id` field of type `ObjectId`, which cannot be turned into JSON.
- `student.pop("_id")` removes it from the dict and returns it, `str(...)` converts it to text, and the result is stored under a new key `id`.
- Not used yet. It is for returning student records.

### 4.6 Password hasher (lines 71 to 72)

```python
password_hash = PasswordHash.recommended()
```
- Creates a hasher using the recommended algorithm, **Argon2**.
- Argon2 is deliberately slow and adds a random **salt**, so a leaked database is very hard to crack, and two users with the same password get different hashes.
- Two methods are used: `.hash(plain)` and `.verify(plain, stored_hash)`.

### 4.7 The app object (lines 75 to 80)

```python
app = FastAPI()
```
- `app` is what uvicorn runs (`main:app`). The decorators `@app.post(...)`, `@app.get(...)`, `@app.put(...)`, `@app.delete(...)` attach functions to URLs and HTTP methods.

### 4.8 POST /register (lines 82 to 90)

```python
@app.post("/register")                                    # 83  URL + method
def register(user:Users):                                 # 84  body must match Users
    hashed_password = password_hash.hash( user.password ) # 85  plain -> Argon2 hash
    try:                                                  # 86
        users.insert_one({"username":user.username,"password":hashed_password})  # 87
    except DuplicateKeyError:                             # 88  username already exists
        raise HTTPException(status_code=409,detail="user name already existed")  # 89
    return {"message":"Registration Successful !!!"}      # 90
```
Step by step:
1. **Line 83:** `POST /register` runs this function.
2. **Line 84:** FastAPI turns the JSON body into `user`.
3. **Line 85:** the password is hashed. The plain password is never stored.
4. **Line 87:** a document is inserted into `users`.
5. **Lines 88-89:** if the unique index rejects it, return **409 Conflict**. Only this specific error is caught, so other problems (database down) still show up as real errors.
6. **Line 90:** success reply, status 200.

A stored document looks like:
```json
{
  "_id": "ObjectId(...)",
  "username": "ram",
  "password": "$argon2id$v=19$m=65536,t=3,p=4$...(long hash)"
}
```

### 4.9 POST /login (lines 92 to 112)

```python
@app.post("/login")                                                    # 93
def login(user:Users):                                                 # 94
    existed_user = users.find_one({"username":user.username})          # 95
    if existed_user is None or not password_hash.verify(
            user.password, existed_user["password"]):                  # 97
        raise HTTPException(status_code=401,
                            detail="username or password not matches") # 99

    token = jwt.encode({                                               # 102
        "sub":existed_user["username"],                                # 103
        "exp":datetime.now(timezone.utc) + timedelta(minutes=30)},     # 104
        SECRET_KEY,                                                    # 105
        algorithm="HS256")                                             # 106

    return {                                                           # 108
        "message" : "login successful !!!",
        "access_token" : token,
        "token_type" : "bearer"
    }
```
Step by step:
1. **Line 95:** `find_one` returns the user document, or `None` if there is no such username.
2. **Line 97:** reject if the user is missing **or** the password does not match the stored hash. The `or` short-circuits, so `existed_user["password"]` is only touched when the user exists.
3. **Line 99:** `raise` (not `return`) makes FastAPI send a real **401** response. The same message is used for both failures so an attacker cannot learn which usernames exist.
4. **Lines 102-106:** build the JWT.
   - `sub` (subject) = who the token is for,
   - `exp` (expiry) = 30 minutes from now, in UTC,
   - signed with `SECRET_KEY` using HS256.
5. **Lines 108-112:** return the token. `token_type: "bearer"` tells the client to send it as `Authorization: Bearer <token>`.

---

## 5. Key concepts

### Password hashing
- A hash is one-way: you can check a password against it, but you cannot recover the password.
- Argon2 includes a random salt inside the hash string.
- `verify` re-hashes the typed password with the stored salt and compares.

### JWT (JSON Web Token)
```
  eyJhbGciOi...   .   eyJzdWIiOiJyYW0i...   .   SflKxwRJSM...
  \_ header _/        \_ payload (sub, exp) _/    \_ signature _/
```
- The payload is only **encoded**, not encrypted. Anyone can read it, so never put secrets in it.
- The signature is made with `SECRET_KEY`. Nobody can change the payload without breaking the signature.
- HS256 is **symmetric**: the same secret signs and verifies, so keep it private.
- After 30 minutes the token expires and the user logs in again.

### HTTP status codes used
| Code | Where | Meaning |
|---|---|---|
| 200 | register, login | success |
| 401 | login | wrong username or password |
| 409 | register | username already exists |
| 422 | both | JSON body missing a field or wrong type (automatic) |
| 500 | both | unexpected error, for example the database is unreachable; the terminal shows the traceback |

---

## 6. How to test it (Swagger)

1. Open `http://127.0.0.1:8000/docs`.
2. `POST /register` -> **Try it out**, body:
   ```json
   { "username": "ram", "password": "ram@123" }
   ```
   Expected: 200 and `Registration Successful !!!`.
3. Run the same request again. Expected: **409**.
4. `POST /login` with the same body. Expected: 200 with an `access_token`.
5. `POST /login` with a wrong password. Expected: **401**.
6. In Atlas: **Database -> Browse Collections -> college_db -> users**. The password should start with `$argon2`.
7. Optional: paste the token into <https://jwt.io> to see `sub` and `exp`.

If Swagger fails, note the **status code**, the **response body**, and the **uvicorn terminal output**. They identify the cause.

---

## 7. What is not implemented yet

- No endpoint **uses** the token. Nothing is protected.
- No student CRUD endpoints.
- No logout or refresh token. A token simply expires.
- No rules for username or password strength (an empty password is accepted).

### Suggested next step: a protected endpoint
```python
security = HTTPBearer()

def get_current_user(creds: HTTPAuthorizationCredentials = Depends(security)):
    try:
        payload = jwt.decode(creds.credentials, SECRET_KEY, algorithms=["HS256"])
    except jwt.PyJWTError:
        raise HTTPException(status_code=401, detail="invalid or expired token")
    return payload["sub"]

@app.get("/students")
def list_students(current_user: str = Depends(get_current_user)):
    return [format_student(s) for s in collection.find()]
```

```
  GET /students  + header "Authorization: Bearer <token>"
        |
        v
  Depends(security)          -> pulls the token out of the header
        |
        v
  get_current_user           -> jwt.decode(token, SECRET_KEY)
        |--- bad signature / expired / missing --> 401, endpoint never runs
        | valid
        v
  list_students runs         -> returns the students
```

---

## 8. Security notes

- The database login in `MONGO_URL` is `admin` / `admin`, which is very weak. Change it in Atlas (Database Access) and update `.env`.
- Restrict Atlas **Network Access** to your own IP instead of allowing everywhere.
- Never hard-code the URL or `SECRET_KEY` in Python files. `main1.py` does, so do not commit it as it is.
- Keep `.env` in `.gitignore`.
- Use HTTPS when deployed, because passwords travel in the request body.

---

## 9. Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `RuntimeError: MONGO_URL is not set` | `.env` missing or not in this folder | put `.env` next to `main.py`; run from `vpro/fastapi` |
| Hangs about 30 s, then `ServerSelectionTimeoutError` | your IP is not allowed in Atlas, or no internet | Atlas -> Network Access -> add your IP |
| `Authentication failed` | wrong database username or password in `MONGO_URL` | fix the URL in `.env` |
| `ModuleNotFoundError` | wrong virtual environment | activate `FrontEnd\venv`, then `python -m pip install -r requirements.txt` |
| 422 in Swagger | invalid or incomplete JSON body | send both fields with double quotes |
| Users not visible in Atlas | different cluster, or server started from another file | run `uvicorn main:app`, and check the cluster named in `.env` |

---

## 10. Files in this folder

| File | Notes |
|---|---|
| `main.py` | the application described here |
| `main1.py` | older copy with the MongoDB URL and secret key hard-coded and weaker login code; do not commit it |
| `.env` | secrets (git-ignored) |
| `requirements.txt` | packages to install |
| `main_explained.md` | this document |

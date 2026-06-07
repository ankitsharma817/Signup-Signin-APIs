# Signup / Signin APIs

A production-ready authentication microservice built with **FastAPI**, **PostgreSQL**, and **JWT**. Provides secure user registration, login, and token refresh endpoints.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | FastAPI |
| Database | PostgreSQL |
| ORM | SQLAlchemy (async) |
| Auth | JWT (python-jose) |
| Password Hashing | bcrypt (passlib) |
| Validation | Pydantic v2 |
| Server | Uvicorn |

---

## Project Structure

```
signup-signin-api/
├── app/
│   ├── main.py                  # App entry point, CORS, lifespan
│   ├── config.py                # Environment settings
│   ├── database.py              # Async DB engine & session
│   ├── core/
│   │   └── security.py          # JWT & bcrypt utilities
│   ├── models/
│   │   └── user.py              # User database model
│   ├── schemas/
│   │   └── auth.py              # Pydantic request/response schemas
│   ├── services/
│   │   └── auth_service.py      # Business logic
│   └── routers/
│       └── auth.py              # Route definitions
├── requirements.txt
├── .env.example
└── .gitignore
```

---

## Getting Started

### Prerequisites

- Python 3.11+
- PostgreSQL running locally or remotely

### 1. Clone the repository

```bash
git clone https://github.com/ankitsharma817/Signup-Signin-APIs.git
cd Signup-Signin-APIs/signup-signin-api
```

### 2. Create a virtual environment

```bash
python -m venv .venv

# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

```bash
cp .env.example .env
```

Edit `.env` with your values:

```env
DATABASE_URL=postgresql+asyncpg://postgres:password@localhost:5432/auth_db
SECRET_KEY=your-super-secret-key-change-in-production
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
REFRESH_TOKEN_EXPIRE_DAYS=7
```

### 5. Run the server

```bash
uvicorn app.main:app --reload
```

The API will be available at `http://localhost:8000`

---

## API Endpoints

### Base URL: `/api/v1`

#### Health Check

```
GET /health
```

---

#### Signup

```
POST /api/v1/auth/signup
```

**Request Body:**
```json
{
  "email": "user@example.com",
  "username": "john_doe",
  "password": "Secret123"
}
```

**Password Rules:** Min 8 characters, at least 1 uppercase letter, at least 1 digit.

**Response `201`:**
```json
{
  "message": "Account created successfully",
  "user": {
    "id": 1,
    "email": "user@example.com",
    "username": "john_doe",
    "is_active": true
  }
}
```

---

#### Login

```
POST /api/v1/auth/login
```

**Request Body:**
```json
{
  "email": "user@example.com",
  "password": "Secret123"
}
```

**Response `200`:**
```json
{
  "access_token": "<jwt-access-token>",
  "refresh_token": "<jwt-refresh-token>",
  "token_type": "bearer"
}
```

---

#### Refresh Token

```
POST /api/v1/auth/refresh
```

**Request Body:**
```json
{
  "refresh_token": "<jwt-refresh-token>"
}
```

**Response `200`:**
```json
{
  "access_token": "<new-jwt-access-token>",
  "refresh_token": "<new-jwt-refresh-token>",
  "token_type": "bearer"
}
```

---

## Interactive Docs

Once running, visit:

- **Swagger UI:** http://localhost:8000/docs
- **ReDoc:** http://localhost:8000/redoc

---

## Error Responses

| Status | Meaning |
|---|---|
| `400` | Validation error (invalid input) |
| `401` | Invalid credentials or expired token |
| `403` | Account disabled |
| `409` | Email or username already exists |

---

## License

MIT

# COMP3123 Assignment 2 - Employee Management App (MERN)

Full stack employee management app. Users sign up, log in and manage **their own** employees: list, add, view, update, delete, search by department or position, and upload a profile picture.

- **Student:** Ramtin Loghmani (101595929)
- **Course:** COMP3123 Full Stack Development I, George Brown Polytechnic
- **Repository:** https://github.com/RamtinLm/101595929_comp3123_assignment2_reactjs
- **Deployment:** Docker Compose (MongoDB, mongo-express, backend, frontend)

---

## Table of Contents

1. [Technologies](#technologies)
2. [Architecture](#architecture)
3. [Project Structure](#project-structure)
4. [Run with Docker (recommended)](#run-with-docker-recommended)
5. [Run locally without Docker](#run-locally-without-docker)
6. [Configuration](#configuration)
7. [API](#api)
8. [Authentication and Authorization](#authentication-and-authorization)
9. [Security](#security)
10. [Frontend](#frontend)
11. [Logging and Health Check](#logging-and-health-check)
12. [Testing](#testing)
13. [Sample Test Credentials](#sample-test-credentials)
14. [Known Limitations](#known-limitations)

---

## Technologies

| Layer | Tools |
|---|---|
| Backend | Node.js, Express 5, MongoDB, Mongoose 9, JWT (`jsonwebtoken`), `bcryptjs`, `express-validator`, Helmet, `express-rate-limit`, Multer, `cors` |
| Frontend | React 19, Vite, `react-router-dom`, Axios, Material UI (MUI) |
| Deployment | Docker, Docker Compose, nginx (serves the React build), mongo-express |
| Testing | Postman |

The frontend uses **Vite** instead of Create React App (CRA is deprecated). `npm run dev` starts the dev server on port 3000 and `npm run build` creates the production build in `frontend/dist`.

---

## Architecture

```
 Browser (http://localhost:3000)
   │  React app (served by nginx)
   │
   │  Axios: REST + JSON / multipart, "Authorization: Bearer <JWT>"
   ▼
 Backend (http://localhost:8081)  Express API
   │  CORS -> Helmet -> rate limit -> auth -> validation -> controller
   │  /uploads -> profile pictures (Docker volume)
   │
   │  Mongoose
   ▼
 MongoDB (service "mongo", port 27017, only inside the Docker network)
   ▲
   │
 mongo-express (http://localhost:8082)  DB viewer
```

- The **frontend never talks to MongoDB**. Only the backend has the database connection.
- The browser calls the backend at `http://localhost:8081` (a host port). The backend reaches the database by its Compose service name `mongo`.
- The frontend and backend are on different origins (`:3000` and `:8081`), so the backend allows the frontend origin with **CORS**.

---

## Project Structure

```
101595929_comp3123_assignment2_reactjs/
├── docker-compose.yml          # 4 services: mongo, mongo-express, backend, frontend
├── .env.example                # variables for Docker Compose
├── README.md
├── postman/
│   ├── 101595929_comp3123_assignment2.postman_collection.json
│   └── test-files/             # images used by the upload tests
├── backend/
│   ├── Dockerfile
│   ├── .env.example            # variables for running without Docker
│   ├── server.js               # app setup, middleware order, routes
│   ├── config/                 # db.js, cors.js, paths.js
│   ├── routes/                 # userRoutes.js, employeeRoutes.js
│   ├── controllers/            # userController.js, employeeController.js
│   ├── models/                 # UserModel.js, EmployeeModel.js
│   ├── middleware/             # auth, validate, rateLimiter, upload, requestLogger, errorHandler
│   ├── validators/             # express-validator rules
│   ├── services/               # tokenService, employeeService (ownership), fileService (pictures)
│   ├── utils/                  # logger, AppError, escapeRegex
│   ├── uploads/                # stored profile pictures (not committed)
│   └── logs/                   # app.log (not committed)
└── frontend/
    ├── Dockerfile              # build with Node, serve with nginx
    ├── nginx.conf              # SPA fallback for React Router
    ├── .env.example
    └── src/
        ├── api/                # axiosClient.js (instance + interceptors), authApi.js, employeeApi.js
        ├── context/            # AuthContext (session), NotificationContext (toasts)
        ├── components/         # Navbar, Layout, ProtectedRoute, PublicOnlyRoute, EmployeeForm,
        │                       # EmployeeAvatar, SearchBar, ConfirmDialog, PageState, AuthCard, PasswordField
        ├── pages/              # Login, Signup, EmployeeList, AddEmployee, EmployeeDetails,
        │                       # EditEmployee, NotFound
        ├── hooks/              # useDebounce
        └── utils/              # validation, errors, format, session, imageUrl
```

---

## Run with Docker (recommended)

Requirements: Docker Desktop.

```bash
# 1. Clone
git clone https://github.com/RamtinLm/101595929_comp3123_assignment2_reactjs.git
cd 101595929_comp3123_assignment2_reactjs

# 2. Environment variables (then edit .env and set real values)
cp .env.example .env

# 3. Build and start everything
docker compose up --build
```

| What | URL |
|---|---|
| Frontend | http://localhost:3000 |
| Backend API | http://localhost:8081 |
| Health check | http://localhost:8081/health |
| mongo-express | http://localhost:8082 (login from `ME_USERNAME` / `ME_PASSWORD`) |

Useful commands:

```bash
docker compose ps                 # all services should be "healthy"
docker compose logs -f backend    # backend logs
docker compose down               # stop (data is kept)
docker compose down -v            # stop and DELETE all data (database + pictures)
```

### Services

| Service | Image | Ports | Notes |
|---|---|---|---|
| `mongo` | `mongo:8` | none | Named volume `mongo-data`. Not exposed to the host on purpose: only the backend needs it |
| `mongo-express` | `mongo-express` | `8082:8081` | Web UI for the database, protected with basic auth |
| `backend` | built from `backend/Dockerfile` | `8081:8081` | Health check on `/health`. Volume `uploads-data` for pictures. `backend/logs` mounted from the host |
| `frontend` | built from `frontend/Dockerfile` | `3000:80` | React build served by nginx |

- The backend connects with `mongodb://mongo:27017/comp3123_assignment2` (service name, not `localhost`).
- `VITE_API_URL` is `http://localhost:8081` because the **browser** calls the API, and the browser cannot resolve Docker service names.
- Uploaded pictures are **persisted** in the `uploads-data` volume, so they survive `docker compose down` and rebuilds.
- Start order is controlled with health checks: `mongo` healthy -> `backend` healthy -> `frontend`.
- Secrets are never written in `docker-compose.yml` or the Dockerfiles. Compose reads them from the root `.env` (not committed).

---

## Run locally without Docker

Requirements: Node.js 20+ and a MongoDB database (for example MongoDB Atlas).

```bash
# Backend (terminal 1)
cd backend
cp .env.example .env      # set MONGODB_URI, JWT_SECRET, CORS_ORIGIN
npm install
npm run dev               # http://localhost:8081

# Frontend (terminal 2)
cd frontend
cp .env.example .env      # VITE_API_URL=http://localhost:8081
npm install
npm run dev               # http://localhost:3000
```

---

## Configuration

### Root `.env` (Docker Compose)

| Variable | Example | Purpose |
|---|---|---|
| `JWT_SECRET` | long random string | Signs and verifies JWTs. Required |
| `JWT_EXPIRES_IN` | `1h` | Token lifetime |
| `CORS_ORIGIN` | `http://localhost:3000` | The only browser origin allowed to call the API |
| `AUTH_RATE_LIMIT_MAX` | `10` | Login / signup requests per IP per 15 minutes |
| `API_RATE_LIMIT_MAX` | `300` | All `/api` requests per IP per 15 minutes |
| `VITE_API_URL` | `http://localhost:8081` | Backend URL used by the browser (build time) |
| `ME_USERNAME` / `ME_PASSWORD` | `admin` / random | mongo-express login |

`MONGODB_URI`, `DB_NAME` and `PORT` are set in `docker-compose.yml` because they are not secrets.

### `backend/.env` (without Docker)

| Variable | Example | Purpose |
|---|---|---|
| `PORT` | `8081` | API port |
| `MONGODB_URI` | `mongodb+srv://...` | MongoDB connection string. Required |
| `DB_NAME` | `comp3123_assignment2` | Database name (default `comp3123_assignment2`) |
| `JWT_SECRET` | long random string | Required |
| `JWT_EXPIRES_IN` | `1h` | Token lifetime |
| `CORS_ORIGIN` | `http://localhost:3000` | Allowed frontend origin (comma-separated list allowed). Required |
| `AUTH_RATE_LIMIT_MAX` | `10` | Login / signup limit |
| `API_RATE_LIMIT_MAX` | `300` | General API limit |

### `frontend/.env`

| Variable | Example | Purpose |
|---|---|---|
| `VITE_API_URL` | `http://localhost:8081` | Backend base URL |

Everything in the frontend `.env` is **public**: Vite puts it into the JavaScript bundle. No secrets go there.

---

## API

Base paths: `/api/v1/user` and `/api/v1/emp`. Every employee route needs `Authorization: Bearer <jwt>`.

| # | Method | Endpoint | Success | Purpose |
|---|---|---|---|---|
| 1 | POST | `/api/v1/user/signup` | 201 | Register a new user |
| 2 | POST | `/api/v1/user/login` | 200 | Log in with username or email + password, returns a JWT |
| 3 | GET | `/api/v1/emp/employees` | 200 | List the logged in user's employees |
| 4 | POST | `/api/v1/emp/employees` | 201 | Create an employee (JSON or multipart with picture) |
| 5 | GET | `/api/v1/emp/employees/{eid}` | 200 | Get one employee |
| 6 | PUT | `/api/v1/emp/employees/{eid}` | 200 | Update an employee (JSON or multipart with picture) |
| 7 | DELETE | `/api/v1/emp/employees?eid=xxx` | 204 | Delete an employee (and its picture) |
| 8 | GET | `/api/v1/emp/employees/search` | 200 | Search by department and/or position |
| - | GET | `/health` | 200 | Health check |
| - | GET | `/uploads/{file}` | 200 | Stored profile picture |

### Employee fields

`first_name`, `last_name`, `email`, `position`, `salary`, `date_of_joining` (YYYY-MM-DD), `department`, `profile_picture` (set by the server, for example `/uploads/3f2b...e1.png`, or `null`), plus `user` (owner id), `created_at`, `updated_at`.

### Response format

```json
{ "status": true, "message": "Employees retrieved successfully", "count": 1, "employees": [ { "...": "..." } ] }
```

Errors always look the same:

```json
{ "status": false, "message": "Validation failed", "errors": [ { "field": "email", "message": "Email format is invalid" } ] }
```

### Search API

```
GET /api/v1/emp/employees/search?department=Engineering&position=Developer
```

- `department`, `position` or both. Case-insensitive, partial match.
- Always filtered by the logged in user first, so it can never return another user's employees.
- User text is **escaped** before it is used in the `$regex` query (`.*` is treated as text, not a pattern).
- Validated: strings only, 1 to 100 characters, unknown or repeated parameters rejected (400). At least one of the two is required (400).
- No match returns `200` with `"employees": []`.
- The route is defined **before** `/employees/:eid`, so `search` is not treated as an id.

### Profile picture upload

- `POST` and `PUT` accept `multipart/form-data` with the normal fields plus a file in the field `profile_picture`.
- Only JPEG, PNG and WebP. The type is checked twice: the declared MIME type, then the real file signature (magic bytes), so a text file renamed to `.png` is rejected (400).
- Maximum size 2 MB (413 if larger).
- Multer keeps the file in memory. It is written to disk **only after** validation and the ownership check pass, so rejected requests never leave files behind.
- File names are random UUIDs (`crypto.randomUUID()`); the original name is never used. Deleting uses only the base name, so no path traversal.
- Replacing a picture deletes the old file. Deleting an employee deletes its file.
- Only the path is stored in MongoDB, never the image bytes.
- Files are served by `express.static` at `/uploads` (no directory listing, no dotfiles).

### Status codes

| Code | When |
|---|---|
| 200 / 201 / 204 | Success |
| 400 | Validation failed, bad id, wrong file type, malformed JSON or form data |
| 401 | Missing, invalid or expired token, wrong login |
| 403 | Employee belongs to another user |
| 404 | Employee or route not found |
| 409 | Duplicate username, user email, or employee email (per user) |
| 413 | Picture larger than 2 MB, or JSON body too large |
| 429 | Rate limit reached |
| 500 | Unexpected error (details only in the log) |

---

## Authentication and Authorization

**Signup:** the password is hashed with bcrypt (cost 10) in a Mongoose pre-save hook. Passwords are never returned (`select: false` and removed in `toJSON`).

**Login:** username or email + password. On success the backend returns a JWT (HS256, signed with `JWT_SECRET`, expires after `JWT_EXPIRES_IN`). The payload only has the user id and username.

**Frontend session:**
- The token is stored in `localStorage` and in React Context (`AuthContext`), so the session survives a page refresh.
- An Axios **request interceptor** adds `Authorization: Bearer <token>` to every request.
- An Axios **response interceptor** handles `401` on protected requests: it clears the session and redirects to `/login` with a "session expired" message. A `401` from the login request itself (wrong password) is shown on the form instead.
- On startup the app checks the token's `exp` and drops an expired token.
- Logout clears the token and user and navigates with `replace`, so the browser Back button cannot reopen protected pages.
- The token is never logged to the console.

**Trade-off:** `localStorage` is readable by JavaScript, so an XSS bug could steal the token. An `httpOnly`, `Secure`, `SameSite` cookie would hide it from JavaScript but needs cookie handling and CSRF protection on the backend. This project keeps `localStorage` (allowed by the assignment) and reduces XSS risk by never rendering raw HTML.

**Ownership (server side):**
- The auth middleware sets `req.user` **only** from the verified token. A user id in the request body is never trusted (`checkExact` rejects a `user` field).
- Every query filters by `{ user: req.user.id }` (list, search, update, delete).
- Single employee routes call `getOwnedEmployee()`: `404` if it does not exist, `403` if it belongs to someone else. The frontend shows both as "Employee not found or you do not have access".

---

## Security

| Area | How |
|---|---|
| Passwords | bcrypt hash, never returned or logged |
| JWT | HS256 with a secret from the environment, algorithm pinned on verify, expiry |
| Helmet | Security headers. `crossOriginResourcePolicy: cross-origin` so the frontend can show `/uploads` images |
| Rate limiting | Login and signup: `AUTH_RATE_LIMIT_MAX` (10) per 15 min per IP. All `/api`: `API_RATE_LIMIT_MAX` (300 in Docker) per 15 min. Returns 429 JSON |
| CORS | Only `CORS_ORIGIN` is allowed, no wildcard. Methods GET, POST, PUT, DELETE, OPTIONS. Headers `Content-Type`, `Authorization`. Runs before the rate limiter so 401 / 429 responses are readable by the frontend |
| Validation | `express-validator` on every body, param and query. `isString` blocks NoSQL operator injection, `checkExact` blocks unknown fields (mass assignment). The frontend repeats the same rules for usability |
| Search | Regex input escaped, owner filter always applied |
| Uploads | Type allow-list + magic bytes, 2 MB limit, random names, no path traversal, no SVG (can contain scripts), stored outside MongoDB |
| Environment | Secrets only in `.env` files that are not committed. `.env.example` files document every variable |
| Docker | Backend runs as the non-root `node` user, MongoDB is not exposed to the host, `.dockerignore` keeps `.env` out of images |

---

## Frontend

### Routes

| Route | Screen | Access |
|---|---|---|
| `/login` | Login | Public (logged in users are sent to `/employees`) |
| `/signup` | Signup | Public (logged in users are sent to `/employees`) |
| `/employees` | Employee list with search | Logged in |
| `/employees/add` | Add employee | Logged in |
| `/employees/:id` | Employee details | Logged in |
| `/employees/:id/edit` | Update employee | Logged in |
| `/` | Redirects to `/employees` | |
| `*` | 404 Not Found | |

`ProtectedRoute` redirects logged out users to `/login`. `PublicOnlyRoute` redirects logged in users away from login and signup.

### Main components

- **AuthContext:** token + user state, `login()`, `logout()`, registers the 401 handler.
- **NotificationContext:** MUI Snackbar toasts for success and failure.
- **EmployeeForm:** shared by Add and Update. Controlled inputs, client validation, picture picker with preview (`URL.createObjectURL`), type and size check, backend field errors shown under each input.
- **EmployeeListPage:** MUI table (thumbnail, name, position, department, actions), loading / empty / error states, delete confirmation dialog, search bar.
- **SearchBar + useDebounce:** waits 400 ms after typing before calling the backend search API. Clear button returns to the full list. Old requests are cancelled with `AbortController`.
- **EmployeeAvatar:** shows the stored picture or a placeholder icon.

### Axios setup

`src/api/axiosClient.js` creates one instance with `baseURL = VITE_API_URL + /api/v1` and the two interceptors. No default `Content-Type` is set, so Axios sends JSON for objects and `multipart/form-data` with the correct boundary for `FormData`. All endpoints live in `authApi.js` and `employeeApi.js`.

### Error handling in the UI

| Case | What the user sees |
|---|---|
| Wrong login (401) | "Invalid username/email or password" on the form |
| User exists (409) | Message under the username or email field |
| Validation (400) | Message under each field |
| Session expired / invalid (401) | Redirect to `/login` with a "session expired" toast |
| Other user's or missing employee (403 / 404) | "Employee not found" screen |
| Rate limit (429) | The backend message, for example "Too many login attempts, please try again in 15 minutes" |
| Server down / network | "Cannot reach the server" |
| Bad picture (400 / 413 / client check) | Message under the picture picker |

Raw error objects and stack traces are never shown.

### Formatting

Salaries use `Intl.NumberFormat` (CAD). `date_of_joining` is formatted in UTC so the date does not shift a day in Toronto; `created_at` and `updated_at` are shown in local time.

### Responsive and accessible

MUI layout with breakpoints: the navbar switches to icons on phones and the table hides less important columns. All inputs have labels and helper text, icon buttons have `aria-label`s, dialogs have titles and descriptions, and everything works with the keyboard.

---

## Logging and Health Check

- Logs go to `backend/logs/app.log` (in Docker this folder is mounted from the host) and the console.
- Logged: every request (method, path, status, time, IP), logins, signups, failed logins, auth failures, ownership violations, validation failures (field names only), uploads and deletes of pictures, rate limit hits, errors.
- **Not logged:** passwords, request bodies, tokens, the JWT secret.

Health check:

```
GET http://localhost:8081/health
```

```json
{ "status": "ok", "message": "API is running", "uptime": "42s", "timestamp": "2026-12-01T15:00:00.000Z", "database": "connected" }
```

Docker uses it as the backend health check.

---

## Testing

### Postman

1. Import `postman/101595929_comp3123_assignment2.postman_collection.json`.
2. Postman **Settings > General > Working directory**: choose the `postman/test-files` folder (needed for the upload requests).
3. Create the 2 MB+ test file once (it is not committed):
   ```bash
   head -c 2500000 /dev/urandom > postman/test-files/too-big.png
   ```
4. Start with an **empty database** (`docker compose down -v` then `docker compose up --build`) and run the whole collection in order.

The collection covers signup, login, CRUD, validation errors, JWT errors, the two-user ownership test, search (including escaping and ownership), picture upload (success, wrong type, fake image, too large, replace, delete), CORS and the rate limit (run last).

### Two-user test through the UI

Users `usera` and `userb` each create employees. Each user only sees and finds their own employees, and opening or editing the other user's employee by URL (`/employees/<id>`) shows "Employee not found".

---

## Sample Test Credentials

Test accounts only (created by the Postman collection or by hand):

| Username | Email | Password |
|---|---|---|
| `usera` | `usera@example.com` | `Test1234!` |
| `userb` | `userb@example.com` | `Test1234!` |

---

## Known Limitations

- Pictures are served publicly at unguessable random URLs (no auth on `/uploads`), so anyone with the exact link can view a picture.
- The JWT is stored in `localStorage` (see the trade-off above). There is no refresh token, users log in again after `JWT_EXPIRES_IN`.
- The rate limiter keeps its counters in memory, so they reset when the backend restarts.
- There is no option to remove a picture without uploading a new one.
- The employee list is not paginated.

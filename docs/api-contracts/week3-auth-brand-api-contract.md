# Week 3 Frontend–Backend API Contract: Authentication & Multi-Brand Management

**Project:** AI Social Media Trend, Budget & Auto-Posting Manager  
**Document Status:** Draft v1.0 — Ready for Frontend & Backend Intern Review  
**Target Milestone:** Week 3 (Authentication & Multi-Brand Foundation)  
**Approved Stack:**
- **Frontend:** React, Vite, Tailwind CSS, Redux Toolkit
- **Backend:** Node.js, Express.js, REST APIs
- **Database:** PostgreSQL with Prisma ORM
- **Authentication:** JWT (`Authorization: Bearer <token>`) and `bcrypt`

---

## 1. Repository Context & Source-of-Truth Notes

Before drafting this contract, the existing repository was inspected:

1. **No Existing API Contract:** `docs/api-contracts/` did not exist, and no duplicate contract files were found in `docs/`, `frontend/`, or `backend/`.
2. **Existing Documentation:** The repository currently contains high-level placeholders (`README.md`, `docs/project-documentation/README.md`, `docs/research/README.md`, `docs/wireframes/README.md`, `backend/README.md`, `frontend/README.md`, `frontend/LOGIN-UI-WORKFLOW-TEST.md`) and workflow rules (`.agents/skills/specflow/SKILL.md`). No detailed PRD, Prisma schema, or application source code has been added yet.
3. **Approved Decisions Applied:**
   - **PostgreSQL + Prisma ORM** is the database stack (any older references to MongoDB are superseded and excluded).
   - **Unlimited brands per user:** One user can create and manage any number of brands with **no fixed 3-brand limit** (any older 3-brand limit references are superseded and excluded).
   - **Brand-level ownership & data isolation:** Every brand-scoped resource must belong to the authenticated user and enforce strict ownership checks on the backend.
   - **Modular Monolith architecture:** Keep endpoints simple, RESTful, and free of unnecessary complexity.
4. **Proposed Technical Details:** Because detailed field lists, token lifetimes, and validation thresholds are not yet defined in repository PRDs or Prisma schemas, any specific design choices below are clearly labeled **[Proposed for Team Confirmation]** so both interns can agree before coding begins.

---

## 2. Agreed Common API Response Format

> **[Proposed for Team Confirmation]** Using a consistent JSON envelope across every endpoint makes Redux Toolkit async thunks and Express error middleware much simpler to write and debug.

### Success Response Envelope

```json
{
  "success": true,
  "message": "Short human-readable description of the result",
  "data": {}
}
```

- `success` (`boolean`): Always `true` for `2xx` responses.
- `message` (`string`): Clear status message suitable for logs or optional toast notifications.
- `data` (`object`): Endpoint-specific payload (e.g., `user`, `token`, `brand`, `brands`).

### Error Response Envelope

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Human-readable error summary",
    "details": [
      {
        "field": "email",
        "message": "Please provide a valid email address"
      }
    ]
  }
}
```

- `success` (`boolean`): Always `false` for `4xx` and `5xx` responses.
- `error.code` (`string`): Stable machine-readable code (e.g., `VALIDATION_ERROR`, `INVALID_CREDENTIALS`, `UNAUTHORIZED`, `EMAIL_ALREADY_EXISTS`, `INTERNAL_SERVER_ERROR`).
- `error.message` (`string`): Safe user-facing summary (never expose stack traces or database internals in production).
- `error.details` (`array`, optional): Included for `400` validation errors so the React form can highlight specific inputs; omit or pass `[]` when not field-specific.

### Recommended Base URL & Versioning

- **Local Development Base URL:** `http://localhost:5000` *(Proposed — configured via Vite env `VITE_API_BASE_URL` on frontend and `PORT` on backend)*
- **API Prefix:** `/api` (all Week 3 routes live under `/api/auth/*` and `/api/brands/*`).

---

## 3. Authentication & Multi-Brand Architecture Overview

### 3.1 JWT Authentication Flow

1. **Sign Up or Log In:** The user submits credentials on the React UI to `POST /api/auth/register` or `POST /api/auth/login`.
2. **Password Security (`bcrypt`):**
   - On registration, the backend hashes the plaintext password using `bcrypt` before saving to PostgreSQL via Prisma. Plaintext passwords are never stored or logged.
   - On login, the backend compares the submitted password against the stored `passwordHash` using `bcrypt.compare`.
3. **Token Issuance (JWT):** Upon successful authentication, the backend signs a JWT containing minimal identity claims (e.g., `{ sub: user.id, email: user.email }`) using `JWT_SECRET` and returns it to the frontend.
   - **[Proposed for Team Confirmation]:** Token expiration of `7d` (or `24h`) for Week 3 development, with token stored in `localStorage` under a shared key (e.g., `auth_token`) and synced in Redux Toolkit `authSlice`. *(Alternative: `httpOnly` cookie — requires CORS credential setup instead of `Authorization` header.)*
4. **Authenticated Requests:** For every protected endpoint (`GET /api/auth/me`, `GET /api/brands`, `POST /api/brands`), the frontend attaches:
   ```http
   Authorization: Bearer <jwt_token>
   ```
5. **Session Hydration on Page Refresh:** When the React app loads and a token exists in storage, it dispatches a thunk calling `GET /api/auth/me` to verify the token and load the current user into Redux state.
6. **Backend Verification Middleware:** An Express `authenticate` middleware extracts the Bearer token, verifies signature and expiry with `jsonwebtoken`, fetches the user from PostgreSQL by `id`, and attaches `req.user = { id, email, name }`.
7. **Expired or Invalid Tokens:** If the token is missing, malformed, expired, or the user no longer exists, the backend returns `401 Unauthorized`. The frontend clears the stored token and Redux auth state, then redirects to `/login`.

```text
[React + Redux Toolkit]                     [Express.js API]                     [PostgreSQL + Prisma]
         |                                         |                                      |
         |--- POST /api/auth/login --------------->|--- findUnique(email) --------------->|
         |                                         |<-- user + passwordHash --------------|
         |                                         |--- bcrypt.compare() + jwt.sign()     |
         |<-- 200 { success, data: { token, user }}|                                      |
         |                                         |                                      |
         |--- GET /api/auth/me (Bearer token) ---->|--- verify JWT + findUnique(id) ----->|
         |<-- 200 { success, data: { user }} ------|                                      |
         |                                         |                                      |
         |--- GET /api/brands (Bearer token) ----->|--- findMany({ where: { userId }}) -->|
         |<-- 200 { success, data: { brands }} ----|                                      |
```

### 3.2 User-to-Brand Relationship (PostgreSQL + Prisma)

- **Relationship Type:** **One-to-Many (`1:N`)** — One `User` can create and own **unlimited** `Brand` records.
- **Database Association:** Each `Brand` row stores a required foreign key `userId` referencing `User.id` (with `ON DELETE CASCADE` or controlled deletion behavior — *[Proposed for Team Confirmation]*).
- **No Brand Cap:** There is **no** application-level or database-level limit of 3 brands. Do not add `maxBrands` checks or array-size caps.
- **Why `1:N` for Week 3:** Keeping a direct `Brand.userId -> User.id` foreign key fits a Modular Monolith and avoids premature complexity. If team/agency sharing across multiple users is added in a later week, a `BrandMember` join table can be introduced without breaking Week 3 endpoints.

### 3.3 How the Frontend Retrieves and Selects a Brand

1. **Fetch Owned Brands:** Immediately after successful login/registration (or after `GET /api/auth/me` succeeds on page reload), Redux Toolkit calls `GET /api/brands`.
2. **Store in Redux State (`brandSlice`):**
   - `brands`: array of brand objects returned by `GET /api/brands`
   - `selectedBrandId`: ID of the currently active brand (string/UUID) or `null`
   - `loading` / `error`: request lifecycle status
3. **Brand Selection Rules** *(Proposed for Team Confirmation)*:
   - **0 brands returned:** Set `selectedBrandId = null` and prompt the user in the UI to create their first brand (`POST /api/brands`).
   - **1 or more brands returned:** Check if a previously saved `selectedBrandId` (e.g., from `localStorage`) still exists in the returned `brands` list. If yes, keep it selected; otherwise, default to `brands[0].id`.
   - **Switching brands:** Selecting another brand in the navbar/sidebar brand switcher updates `selectedBrandId` in Redux (and persists it locally) so subsequent brand-scoped views load data for that brand.
   - **Creating a new brand:** When `POST /api/brands` returns `201 Created`, append `data.brand` to `brands` in Redux and set `selectedBrandId = data.brand.id` so the user immediately works inside their newly created brand.

### 3.4 How the Backend Verifies Brand Ownership & Data Isolation

Even though Week 3 only exposes `GET /api/brands` and `POST /api/brands`, both interns should follow these strict rules from Day 1 so Week 4+ brand-scoped APIs stay secure:

1. **Never Trust Client-Supplied `userId`:**
   - Do **not** accept `userId` in `POST /api/brands` request bodies or query parameters.
   - Always derive the owner exclusively from `req.user.id` (populated by the verified JWT middleware).
2. **Scope All Queries by `req.user.id`:**
   - `GET /api/brands` must always query `where: { userId: req.user.id }`.
   - `POST /api/brands` must always set `data: { ..., userId: req.user.id }`.
3. **Pattern for Future Brand-Scoped Endpoints (`/api/brands/:brandId/...`):**
   - Check that the requested `brandId` exists **and** satisfies `brand.userId === req.user.id` (or query `findFirst({ where: { id: brandId, userId: req.user.id } })`).
   - **[Proposed for Team Confirmation]:** If the brand does not exist or belongs to another user, return **`404 Not Found`** (`"Brand not found"`) rather than `403 Forbidden`, preventing users from probing whether another user's brand ID exists.

---

## 4. Week 3 API Specifications

### API 1: Register User

- **Purpose:** Create a new user account with a securely hashed password (`bcrypt`) and return user details (and optionally an initial JWT) so the user can access the platform.
- **HTTP Method and Endpoint:** `POST /api/auth/register`
- **Authentication Requirement:** Public (no JWT required).

#### Request Headers

```http
Content-Type: application/json
Accept: application/json
```

#### Request Body

```json
{
  "name": "Aisha Khan",
  "email": "aisha@example.com",
  "password": "StrongPassword123!"
}
```

| Field | Type | Required | Notes |
| :--- | :--- | :--- | :--- |
| `name` | `string` | Yes | User's display/full name. *(Proposed field name vs. `fullName` — confirm with frontend.)* |
| `email` | `string` | Yes | Normalized (trimmed + lowercased) on backend before uniqueness check. |
| `password` | `string` | Yes | Plaintext over HTTPS; hashed with `bcrypt` before saving. Frontend handles `confirmPassword` UI matching. |

#### Successful Response JSON (`201 Created`)

> **[Proposed for Team Confirmation]:** Returning `token` on registration automatically signs the user in after creating their account. If the team prefers redirecting to `/login` after registration instead, `token` can be omitted.

```json
{
  "success": true,
  "message": "User registered successfully",
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "expiresIn": "7d",
    "user": {
      "id": "clx9u2k1a000008l43k9z1abc",
      "name": "Aisha Khan",
      "email": "aisha@example.com",
      "createdAt": "2026-12-14T10:00:00.000Z"
    }
  }
}
```

#### Error Response JSON

**`400 Bad Request` (Validation Error):**
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid registration input",
    "details": [
      {
        "field": "password",
        "message": "Password must be at least 8 characters long"
      }
    ]
  }
}
```

**`409 Conflict` (Duplicate Email):**
```json
{
  "success": false,
  "error": {
    "code": "EMAIL_ALREADY_EXISTS",
    "message": "An account with this email already exists"
  }
}
```

#### Validation Rules *(Proposed for Team Confirmation)*

- `name`: Required, trimmed string, minimum 2 characters, maximum 100 characters.
- `email`: Required, valid email format, maximum 255 characters, trimmed and converted to lowercase.
- `password`: Required, minimum 8 characters, maximum 128 characters. *(Confirm whether uppercase/number/special-character complexity rules are required for Week 3.)*
- Reject/ignore unexpected sensitive fields like `id`, `role`, or `passwordHash`.

#### Expected HTTP Status Codes

| Status Code | Meaning |
| :--- | :--- |
| `201 Created` | Account created successfully. |
| `400 Bad Request` | Missing or invalid input fields. |
| `409 Conflict` | Email is already registered. |
| `500 Internal Server Error` | Unexpected server or database failure. |

#### Frontend Integration Notes

- Validate `name`, `email`, `password`, and `confirmPassword` in the React form before submitting, while still displaying `error.details` returned by the API.
- Trim `name` and `email` before dispatching the Redux register thunk.
- If `data.token` is returned, store the token, populate `authSlice.user`, and trigger `GET /api/brands` (which will initially return `[]` for a brand-new user) before routing to brand onboarding.
- Never store the raw password in Redux state.

#### Backend Implementation Notes

- Normalize `email = email.trim().toLowerCase()` before checking `User` uniqueness and saving.
- Hash password using `bcrypt` with cost factor `10` or `12` *(Proposed: `10` for dev speed, `12` for production)*.
- Select only safe fields (`id`, `name`, `email`, `createdAt`) when returning the user; **never** return `passwordHash`.
- Handle Prisma unique constraint error (`P2002` on `email`) cleanly and map it to `409 Conflict`.

---

### API 2: Login User

- **Purpose:** Authenticate an existing user by email and password and issue a JWT for subsequent authenticated API calls.
- **HTTP Method and Endpoint:** `POST /api/auth/login`
- **Authentication Requirement:** Public (no JWT required).

#### Request Headers

```http
Content-Type: application/json
Accept: application/json
```

#### Request Body

```json
{
  "email": "aisha@example.com",
  "password": "StrongPassword123!"
}
```

| Field | Type | Required | Notes |
| :--- | :--- | :--- | :--- |
| `email` | `string` | Yes | Trimmed and lowercased on backend before lookup. |
| `password` | `string` | Yes | Verified against stored `bcrypt` hash. |

#### Successful Response JSON (`200 OK`)

```json
{
  "success": true,
  "message": "Login successful",
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "expiresIn": "7d",
    "user": {
      "id": "clx9u2k1a000008l43k9z1abc",
      "name": "Aisha Khan",
      "email": "aisha@example.com",
      "createdAt": "2026-12-14T10:00:00.000Z"
    }
  }
}
```

#### Error Response JSON

**`400 Bad Request` (Missing/Malformed Input):**
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Email and password are required",
    "details": [
      {
        "field": "email",
        "message": "Please provide a valid email address"
      }
    ]
  }
}
```

**`401 Unauthorized` (Wrong Email or Password):**
```json
{
  "success": false,
  "error": {
    "code": "INVALID_CREDENTIALS",
    "message": "Invalid email or password"
  }
}
```

#### Validation Rules *(Proposed for Team Confirmation)*

- `email`: Required, valid email format, trimmed and lowercased.
- `password`: Required, non-empty string.

#### Expected HTTP Status Codes

| Status Code | Meaning |
| :--- | :--- |
| `200 OK` | Credentials verified; JWT and user profile returned. |
| `400 Bad Request` | Missing email/password or invalid email format. |
| `401 Unauthorized` | Email not found or password does not match. |
| `500 Internal Server Error` | Unexpected server or database failure. |

#### Frontend Integration Notes

- Disable the submit button while login is pending to avoid duplicate requests.
- Display `error.message` directly (do not expect the backend to reveal whether the email exists).
- On `200 OK`, save `data.token`, store `data.user` in Redux `authSlice`, and immediately fetch `GET /api/brands` to populate the brand switcher/dashboard.

#### Backend Implementation Notes

- Look up user by normalized `email` in PostgreSQL via Prisma.
- Always return the same generic `401` message (`"Invalid email or password"`) whether the email is missing or the password fails `bcrypt.compare`, preventing email enumeration.
- Sign JWT with `JWT_SECRET` from environment variables (`process.env.JWT_SECRET`); never hardcode secrets.
- Never include `passwordHash` in the response payload or JWT claims.

---

### API 3: Get Current Authenticated User

- **Purpose:** Validate the caller's JWT and return the currently authenticated user's profile so the frontend can restore and verify session state on page load or refresh.
- **HTTP Method and Endpoint:** `GET /api/auth/me`
- **Authentication Requirement:** Required (`Bearer <token>`).

#### Request Headers

```http
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Accept: application/json
```

#### Request Body

None (`GET` request).

#### Successful Response JSON (`200 OK`)

```json
{
  "success": true,
  "message": "Authenticated user fetched successfully",
  "data": {
    "user": {
      "id": "clx9u2k1a000008l43k9z1abc",
      "name": "Aisha Khan",
      "email": "aisha@example.com",
      "createdAt": "2026-12-14T10:00:00.000Z",
      "updatedAt": "2026-12-14T10:00:00.000Z"
    }
  }
}
```

#### Error Response JSON

**`401 Unauthorized` (Missing, Invalid, or Expired Token):**
```json
{
  "success": false,
  "error": {
    "code": "UNAUTHORIZED",
    "message": "Authentication required or token is invalid/expired"
  }
}
```

#### Validation Rules

- `Authorization` header must be present and follow the `Bearer <token>` format.
- JWT must pass signature verification and not be expired.
- The `userId` (`sub`) inside the JWT must resolve to an existing `User` row in PostgreSQL.

#### Expected HTTP Status Codes

| Status Code | Meaning |
| :--- | :--- |
| `200 OK` | Token is valid and user profile is returned. |
| `401 Unauthorized` | Missing header, invalid/expired token, or user record not found. |
| `500 Internal Server Error` | Unexpected server or database failure. |

#### Frontend Integration Notes

- Call `GET /api/auth/me` on initial app boot whenever a stored token is present.
- Show an app-level loading indicator until `GET /api/auth/me` resolves so protected routes do not flash or redirect prematurely.
- If `401` is returned, clear the stored token, reset Redux `auth` and `brand` slices, and redirect to `/login`.

#### Backend Implementation Notes

- Protect this route with the shared `authenticate` middleware.
- Query PostgreSQL via Prisma using `req.user.id` with explicit field selection (`id`, `name`, `email`, `createdAt`, `updatedAt`) so `passwordHash` is never loaded or serialized.

---

### API 4: List Authenticated User's Brands

- **Purpose:** Retrieve all brand accounts owned by the authenticated user (with no fixed limit on brand count) so the frontend can display the user's brands and populate the brand selector.
- **HTTP Method and Endpoint:** `GET /api/brands`
- **Authentication Requirement:** Required (`Bearer <token>`).

#### Request Headers

```http
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Accept: application/json
```

#### Request Body

None (`GET` request).

#### Successful Response JSON (`200 OK`)

**When the user owns multiple brands:**
```json
{
  "success": true,
  "message": "Brands fetched successfully",
  "data": {
    "brands": [
      {
        "id": "clx9v0abc000108l499aa1111",
        "userId": "clx9u2k1a000008l43k9z1abc",
        "name": "Aqlonix Coffee",
        "industry": "Food & Beverage",
        "description": "Specialty coffee roaster targeting urban creators",
        "websiteUrl": "https://aqlonixcoffee.example.com",
        "timezone": "Asia/Karachi",
        "createdAt": "2026-12-14T10:15:00.000Z",
        "updatedAt": "2026-12-14T10:15:00.000Z"
      },
      {
        "id": "clx9v0def000208l488bb2222",
        "userId": "clx9u2k1a000008l43k9z1abc",
        "name": "Aqlonix Studio",
        "industry": "Design Agency",
        "description": "Boutique branding and digital design studio",
        "websiteUrl": null,
        "timezone": "UTC",
        "createdAt": "2026-12-14T10:20:00.000Z",
        "updatedAt": "2026-12-14T10:20:00.000Z"
      }
    ],
    "total": 2
  }
}
```

**When the user has not created any brands yet (`200 OK`):**
```json
{
  "success": true,
  "message": "Brands fetched successfully",
  "data": {
    "brands": [],
    "total": 0
  }
}
```

#### Error Response JSON

**`401 Unauthorized`:**
```json
{
  "success": false,
  "error": {
    "code": "UNAUTHORIZED",
    "message": "Authentication required or token is invalid/expired"
  }
}
```

#### Validation Rules

- Must have a valid `Authorization: Bearer <token>` header.
- Do **not** accept a `userId` query parameter to read another user's brands; always filter by `req.user.id`.
- *(Proposed for Team Confirmation)*: No pagination required in Week 3 (return full array for the user), with default sort order `createdAt ASC` (oldest/first brand first) or `createdAt DESC` (newest first).

#### Expected HTTP Status Codes

| Status Code | Meaning |
| :--- | :--- |
| `200 OK` | Returns `brands` array (empty array `[]` if user has 0 brands) and `total`. |
| `401 Unauthorized` | Missing, invalid, or expired JWT. |
| `500 Internal Server Error` | Unexpected server or database failure. |

#### Frontend Integration Notes

- Call `GET /api/brands` after login/register and on session restore (`GET /api/auth/me`).
- Store `data.brands` in Redux `brandSlice`.
- Handle `brands.length === 0` gracefully as a normal empty state (show "Create your first brand" UI, not an error banner).
- Support rendering 1, 3, 10, or more brands in the brand switcher UI without hardcoded limits or layout breakage.

#### Backend Implementation Notes

- Query PostgreSQL via Prisma with strict ownership filter: `where: { userId: req.user.id }`.
- Never impose a 3-brand cap or slice/limit results to 3.
- Return `200 OK` with `brands: []` when the user owns zero brands (do not return `404`).

---

### API 5: Create Brand

- **Purpose:** Create a new brand associated with the authenticated user. A user can call this endpoint to create as many brands as needed (unlimited brands).
- **HTTP Method and Endpoint:** `POST /api/brands`
- **Authentication Requirement:** Required (`Bearer <token>`).

#### Request Headers

```http
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Content-Type: application/json
Accept: application/json
```

#### Request Body

> **[Proposed for Team Confirmation]:** `name` is required. `industry`, `description`, `websiteUrl`, and `timezone` are proposed optional starter fields aligned with the platform's content/scheduling features — confirm whether all or a subset should be included in Week 3.

```json
{
  "name": "Aqlonix Coffee",
  "industry": "Food & Beverage",
  "description": "Specialty coffee roaster targeting urban creators",
  "websiteUrl": "https://aqlonixcoffee.example.com",
  "timezone": "Asia/Karachi"
}
```

| Field | Type | Required | Notes |
| :--- | :--- | :--- | :--- |
| `name` | `string` | Yes | Brand display name. |
| `industry` | `string \| null` | No | Proposed optional field (niche/category for trend & AI context). |
| `description` | `string \| null` | No | Proposed optional short brand summary. |
| `websiteUrl` | `string \| null` | No | Proposed optional brand website URL. |
| `timezone` | `string` | No | Proposed optional IANA timezone (e.g., `"UTC"`, `"Asia/Karachi"`), defaults to `"UTC"` if omitted. |

#### Successful Response JSON (`201 Created`)

```json
{
  "success": true,
  "message": "Brand created successfully",
  "data": {
    "brand": {
      "id": "clx9v0abc000108l499aa1111",
      "userId": "clx9u2k1a000008l43k9z1abc",
      "name": "Aqlonix Coffee",
      "industry": "Food & Beverage",
      "description": "Specialty coffee roaster targeting urban creators",
      "websiteUrl": "https://aqlonixcoffee.example.com",
      "timezone": "Asia/Karachi",
      "createdAt": "2026-12-14T10:15:00.000Z",
      "updatedAt": "2026-12-14T10:15:00.000Z"
    }
  }
}
```

#### Error Response JSON

**`400 Bad Request` (Validation Error):**
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid brand input",
    "details": [
      {
        "field": "name",
        "message": "Brand name is required and must be between 2 and 100 characters"
      }
    ]
  }
}
```

**`401 Unauthorized`:**
```json
{
  "success": false,
  "error": {
    "code": "UNAUTHORIZED",
    "message": "Authentication required or token is invalid/expired"
  }
}
```

**`409 Conflict` *(Optional — only if duplicate brand names per user are disallowed)*:**
```json
{
  "success": false,
  "error": {
    "code": "BRAND_NAME_EXISTS",
    "message": "You already have a brand with this name"
  }
}
```

#### Validation Rules *(Proposed for Team Confirmation)*

- `name`: Required, trimmed string, minimum 2 characters, maximum 100 characters.
- `industry`: Optional, trimmed string, maximum 100 characters (or `null`).
- `description`: Optional, trimmed string, maximum 500 characters (or `null`).
- `websiteUrl`: Optional, valid `http://` or `https://` URL, maximum 255 characters (or `null`/empty string normalized to `null`).
- `timezone`: Optional string, valid IANA timezone identifier; defaults to `"UTC"` if omitted.
- **No brand count limit:** Do **not** reject requests when a user already has 3 or more brands.
- Ignore or reject any client-supplied `userId` or `id` field; `userId` must always be assigned on the server from `req.user.id`.

#### Expected HTTP Status Codes

| Status Code | Meaning |
| :--- | :--- |
| `201 Created` | Brand created and linked to authenticated user. |
| `400 Bad Request` | Invalid or missing fields. |
| `401 Unauthorized` | Missing, invalid, or expired JWT. |
| `409 Conflict` | *(If enabled)* User already owns a brand with the same name. |
| `500 Internal Server Error` | Unexpected server or database failure. |

#### Frontend Integration Notes

- Do **not** send `userId` in the `POST /api/brands` payload; the backend reads it from the JWT.
- Convert empty optional inputs (`""`) to `null` or omit them so URL/length validators do not reject blank optional fields.
- On `201 Created`, append `data.brand` to Redux `brandSlice.brands`, set `selectedBrandId = data.brand.id`, and close the modal/onboarding form.
- Never show a "max 3 brands reached" message or disable the "Add Brand" button based on brand count.

#### Backend Implementation Notes

- Use `authenticate` middleware to resolve `req.user.id`.
- Create the `Brand` record in PostgreSQL via Prisma with `userId: req.user.id`.
- Do **not** count existing brands to enforce any limit.
- *(If unique brand name per user is chosen)*: Add a composite uniqueness check/index on `(userId, name)` (case-insensitive check or normalized comparison) — never a global unique constraint on `name` alone, because two different users must be able to create brands with the same name.

---

## 5. Endpoint Summary Table

| # | Method & Path | Auth | Request Body | Success Status | Primary Purpose |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `POST /api/auth/register` | Public | `name`, `email`, `password` | `201 Created` | Create user account (`bcrypt` hash) |
| 2 | `POST /api/auth/login` | Public | `email`, `password` | `200 OK` | Authenticate user & issue JWT |
| 3 | `GET /api/auth/me` | Bearer JWT | None | `200 OK` | Verify token & fetch current user |
| 4 | `GET /api/brands` | Bearer JWT | None | `200 OK` | List all brands owned by current user |
| 5 | `POST /api/brands` | Bearer JWT | `name`, optional metadata | `201 Created` | Create a new brand for current user (unlimited) |

---

## 6. Decisions Requiring Confirmation from Both Interns

Please review and confirm these proposed choices together before writing backend routes, Prisma schemas, or Redux thunks:

1. **Common JSON Envelope:** Confirm the `{ success, message, data }` / `{ success, error: { code, message, details } }` response wrapper across all endpoints.
2. **Register Response (`token` included vs. login separately):** Should `POST /api/auth/register` return a JWT immediately (auto-login) or return only `user` and redirect to Login?
3. **User Name Field (`name` vs. `fullName`):** Confirm whether the user profile field should be `name` across Prisma, Express, and React forms.
4. **Password Complexity Rules:** Confirm whether minimum 8 characters is sufficient for Week 3 or if uppercase/number/symbol rules are required.
5. **JWT Lifetime & Storage:** Confirm `7d` (or `24h`) expiry and `Authorization: Bearer <token>` with `localStorage` vs. `httpOnly` cookies.
6. **Optional Brand Fields in `POST /api/brands`:** Confirm keeping `{ name, industry, description, websiteUrl, timezone }` vs. starting with `{ name }` only.
7. **Duplicate Brand Names per User:** Should one user be allowed to have two brands with the same name, or return `409 Conflict` on duplicate `(userId, name)`?
8. **Brand List Sort Order:** Should `GET /api/brands` return brands oldest-first (`createdAt ASC`) or newest-first (`createdAt DESC`)?
9. **Unauthorized Brand Access Status Code (Week 4+ prep):** Confirm returning `404 Not Found` vs. `403 Forbidden` when a user accesses a brand ID they do not own.
10. **Local Dev Backend Port & API Base URL:** Confirm `http://localhost:5000` (or another port) for Vite proxy / `VITE_API_BASE_URL`.

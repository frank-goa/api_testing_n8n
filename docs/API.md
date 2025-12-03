# API Reference — API Practice Project

This document describes the HTTP API provided by this repository (Express demo server). It includes available endpoints, authentication methods, request/response examples, and quick usage tips for Postman and curl.

Base URL
- Default local base URL: `http://localhost:3000`
- You can change the port with `PORT` env var. The Postman environment `QA.postman_environment.json` contains `base_url`.

Authentication
- JWT: obtain a token with `POST /auth/login-jwt` and send header `Authorization: Bearer <token>` on protected routes. Tokens expire in 1 hour.
- Cookie: obtain a cookie session with `POST /auth/login-cookie`; this sets a `sessionId` httpOnly cookie (demo value: `dummy-session-id`) and is used by cookie-protected routes.
- Demo credentials:
  - username: `testuser`
  - password: `password123`

Global notes
- Data is persisted to `data/students.json` for demo purposes. Not intended for production.
- JWT secret is read from `JWT_SECRET` env var (defaults to `super-secret-key-change-me`).
- CORS: the server reflects request origin and allows credentials.

Quickstart (run server)
```bash
npm install
# optionally set env vars: PORT, JWT_SECRET
npm start
```

Health & testing routes
- GET /health
  - Description: health check
  - Auth: none
  - Success (200):
    {
      "status": "ok",
      "timestamp": "2025-..."
    }

- GET /test/headers
  - Description: echoes request headers
  - Auth: none
  - Success (200): { message, headers }

- GET /test/set-cookie
  - Description: sets a demo cookie `demoCookie` (httpOnly)
  - Auth: none

- GET /test/get-cookies
  - Description: returns parsed cookies from the request
  - Auth: none

Auth endpoints
- POST /auth/login-jwt
  - Description: login and receive a JWT token
  - Body (application/json):
    {
      "username": "testuser",
      "password": "password123"
    }
  - Success (200):
    {
      "message": "Login successful. Use this token in Authorization header.",
      "token": "<jwt-token>",
      "howToUse": "Add header: Authorization: Bearer <token>"
    }
  - Errors: 400 for missing fields, 401 for invalid credentials

- GET /auth/me
  - Description: test route validated by JWT
  - Auth: JWT (Authorization header)
  - Success (200): { message, user }

- POST /auth/login-cookie
  - Description: login and receive a cookie-based session (`sessionId`)
  - Body: same shape as `/auth/login-jwt`
  - Success (200): sets `sessionId` cookie and returns a message

- GET /auth/me-cookie
  - Description: test route validated by cookie session
  - Auth: cookie (must include `sessionId` cookie)

- POST /auth/logout-cookie
  - Description: clears the `sessionId` cookie

Students endpoints (CRUD)
Base path: `/students`

Public routes
- GET /students
  - Description: list all students
  - Auth: none
  - Success (200):
    {
      "count": N,
      "data": [ { id, name, age, email, isActive }, ... ]
    }

- GET /students/:id
  - Description: get student by numeric `id`
  - Auth: none
  - Errors: 400 if id not a number; 404 if not found

Protected (JWT) routes — require `Authorization: Bearer <token>`
- POST /students
  - Description: create a new student
  - Body (application/json):
    {
      "name": "Alice",
      "age": 21,
      "email": "alice@example.com",
      "isActive": true
    }
  - Validation: `name` (string), `age` (positive number), `email` (string), `isActive` (boolean)
  - Success (201): { message: "Student created", student: { ... } }
  - Errors: 400 validation failure (details array); 409 duplicate email

- PUT /students/:id
  - Description: replace a student record (all fields required)
  - Body: same as POST
  - Errors: 400 invalid id or validation errors; 404 not found; 409 duplicate email

- PATCH /students/:id
  - Description: partial update — only supplied fields are changed
  - Body: any subset of create fields
  - Errors: 400 invalid field types; 404 not found; 409 duplicate email

- DELETE /students/:id
  - Description: delete a student by id
  - Success (200): { message: "Student deleted", student: { ... } }

Protected test routes on students
- GET /students/protected/cookie-only
  - Description: cookie-auth protected route (requires valid `sessionId` cookie)

- GET /students/protected/jwt-only
  - Description: JWT-auth protected route (requires `Authorization` header)

Error handling
- 400: Bad Request — validation or malformed id
- 401: Unauthorized — missing/invalid JWT or session cookie
- 404: Not Found — route or resource missing
- 409: Conflict — duplicate email on create/update

Examples

Login (JWT) and use token with curl
```bash
# Get token
curl -s -X POST http://localhost:3000/auth/login-jwt \
  -H "Content-Type: application/json" \
  -d '{"username":"testuser","password":"password123"}' | jq

# Use token to create student (replace <TOKEN>)
curl -s -X POST http://localhost:3000/students \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <TOKEN>" \
  -d '{"name":"Bob","age":30,"email":"bob@example.com","isActive":true}' | jq
```

Cookie login (Postman)
- POST /auth/login-cookie with same JSON body. Postman will store the `sessionId` cookie and send it on subsequent requests. Use the Cookies tab to inspect.

Postman notes
- Use the `API_postman_collection.json` collection and `QA.postman_environment.json` environment in the repo.
- The collection uses `{{base_url}}` — set that in the environment or use `npm run test:newman` which passes `--env-var base_url=http://localhost:3000`.

Repository pointers
- Server entry: `server.js`
- Students routes: `routes/students.js`
- Data file: `data/students.json`
- Postman collection: `API_postman_collection.json`

Security & Production notes
- This project is for learning and testing Postman/Newman. It uses an in-file JSON data store and a demo JWT secret. Do not use this setup in production.

--
Generated on 2025-12-02

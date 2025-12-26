# Auth App

Simple Node.js authentication API using Express, Mongoose and JWT.

## Features
- User registration (password hashing)
- Login (JWT generation)
- Protected profile route (Bearer token middleware)

## Setup
1. Copy `.env.example` to `.env` and set values:

```
MONGO_URI=mongodb+srv://<user>:<pass>@cluster.example/mydb
JWT_SECRET=<your_secret>
PORT=5000
```

2. Install dependencies:

```bash
npm install
```

3. Run locally:

```bash
npm run dev
# or
npm start
```

## API Endpoints
Base path: `/api/users`

- `POST /register` — Register a new user
  - Body: `{ "username": "john", "email": "john@example.com", "password": "secret" }`
  - Response (201): `{ message, token, user }`

- `POST /login` — Login and receive JWT
  - Body: `{ "email": "john@example.com", "password": "secret" }`
  - Response (200): `{ token }`

- `GET /profile` — Get current user info (protected)
  - Header: `Authorization: Bearer <token>`
  - Response (200): `{ id, username, email }`

## Testing with Postman
A Postman collection is included: `postman_collection.json`. Import it into Postman and update the environment variable `baseUrl` and `token` as needed.

## Deployment
Deploy to Render or any Node.js hosting. Ensure environment variables are set in the deployment platform.

## Notes
- Passwords are hashed with `bcryptjs` before saving.
- JWT tokens expire after 1 hour by default.


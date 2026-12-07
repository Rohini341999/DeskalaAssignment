# Deskala — Candidate Management API

![Node.js](https://img.shields.io/badge/Node.js-Express-339933)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248)
![JWT](https://img.shields.io/badge/Auth-JWT-orange)

A REST API for a candidate login and registration workflow, built for the Deskala
assignment. Users can register, log in, create candidate records, list candidates, and
delete records.

> **Status:** backend API only. The repository contains no frontend implementation.

---

## Features

- User registration with bcrypt password hashing.
- JWT-based login.
- Candidate CRUD: create, list, record a result, delete.
- Mongoose models for users and candidates.
- Environment-based configuration with `dotenv`.
- CORS enabled for a separate frontend.

## Tech stack

- Node.js, Express 4
- MongoDB + Mongoose 6
- bcrypt, jsonwebtoken
- dotenv, cors, nodemon

## API

| Method | Endpoint | Purpose |
|--------|----------|---------|
| POST | `/api/register` | Register a user |
| POST | `/api/userLogin` | Log in and receive a JWT |
| POST | `/api/createNewCandidate` | Create a candidate |
| GET | `/api/displayAllCandidates` | List candidates |
| POST | `/api/candidateResult` | Store a candidate result |
| DELETE | `/api/delete` | Delete a candidate |

## Run it

```bash
cd backend
npm install
cp .env.example .env      # then fill in your values
npm run dev
```

`.env` keys:

| Key | Purpose |
|-----|---------|
| `CONNECT_APPLICATION_STRING` | MongoDB connection string |
| `JWT_SECRET` | Secret used to sign login tokens |
| `PORT` | HTTP port (default `8000`) |

The server refuses to start if `CONNECT_APPLICATION_STRING` or `JWT_SECRET` is
missing, so there are no silent fallback credentials.

## Security notes

- Earlier commits contained a MongoDB Atlas URI and personal scratch notes. If you
  cloned the old history, **rotate that database user and password** — removing the
  file now does not erase the old commits.
- `JWT_SECRET` now comes from the environment; generate a long random value.
- Add request validation and rate limiting before exposing the API.

## Repository contents

```
.
├── backend/
│   ├── index.js
│   ├── .env.example       # copy to .env
│   ├── models/            # user + candidate schemas
│   └── server.js
└── Deskala-Design.pdf     # assignment brief
```

## Author

**Rohini Koli**

- GitHub: [@Rohini341999](https://github.com/Rohini341999)

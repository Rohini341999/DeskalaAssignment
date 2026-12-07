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
# create .env with:
# CONNECT_APPLICATION_STRING=mongodb://...
# DATABASE=...
# PORT=5000
npm run dev
```

## Security notes

- A live-looking MongoDB Atlas URI was committed in `backend/.env`. **Rotate that
  database user immediately** and keep `.env` out of version control.
- The JWT secret is hardcoded; move it to an environment variable.
- Add request validation and rate limiting before exposing the API.

## Repository contents

```
.
├── backend/
│   ├── index.js
│   ├── server.js
│   ├── models/            # user + candidate schemas
│   └── .env               # remove from git and rotate credentials
└── Deskala-Design.pdf     # assignment brief
```

## Author

**Rohini Koli**

- GitHub: [@Rohini341999](https://github.com/Rohini341999)

# Password Manager — Backend

A REST API for a full-stack password management application, built with Node.js, Express, TypeScript, and MongoDB. This repository contains the backend services, authentication, password-record management, and administrative APIs.

**Frontend:** [password-manager-react](https://github.com/engbaraakhamaysa/password-manager-react)

## Features

- User registration and login with JWT-based authentication.
- Account profile management and password changes.
- CRUD operations for user-owned password records.
- Encryption and decryption of saved password values on the server.
- Role-based administrative access and user management.
- Request validation and separate controller, service, model, and route layers.
- Jasmine and Supertest authentication tests.
- Docker Compose configurations for development, testing, and production-oriented deployment.

## Tech Stack

Node.js, Express.js, TypeScript, MongoDB, Mongoose, JWT, bcrypt, Jasmine, Supertest, and Docker.

## Architecture

~~~mermaid
flowchart LR
    U[React frontend] --> A[Express routes]
    A --> M[Authentication and validation middleware]
    M --> C[Controllers]
    C --> S[Services]
    S --> D[Mongoose models / MongoDB]
~~~

## Getting Started

### 1. Install dependencies

~~~bash
git clone https://github.com/engbaraakhamaysa/password-manager-node.git
cd password-manager-node
npm ci
~~~

### 2. Configure environment variables

Use the included `.env.example` as a reference and create a local `.env` file.

~~~dotenv
PORT=5000
MONGO_URI=mongodb://localhost:27017/password_manager
JWT_SECRET=your_local_jwt_secret
ENCRYPTION_KEY=your_local_encryption_secret
CLIENT_URL=http://localhost:3000
~~~

Replace the example secrets with your own local development values and configure a MongoDB instance that you control. Do not commit secrets or use real account passwords as sample records.

### 3. Run locally

~~~bash
npm run dev
~~~

The default API listens at `http://localhost:5000`. The root route returns a health message.

### Docker

The repository includes a development Compose file. When running MongoDB inside Compose, configure `MONGO_URI` for the `mongodb` service and its configured credentials instead of localhost.

~~~bash
docker compose up -d --build
~~~

See [docker.md](docker.md) for the additional test and production-oriented configurations.

## API Overview

Protected endpoints require a bearer JWT in the Authorization header.

| Method | Endpoint | Purpose |
| --- | --- | --- |
| POST | `/api/auth/register` | Register |
| POST | `/api/auth/login` | Login |
| GET | `/api/users/profile` | Read own profile |
| PUT | `/api/users/profile` | Update own profile |
| PATCH | `/api/users/change-password` | Change account password |
| DELETE | `/api/users/account` | Delete own account |
| GET | `/api/password` | List own password records |
| POST | `/api/password` | Create a password record |
| GET | `/api/password/:id` | Read a password record |
| PUT | `/api/password/:id` | Update a password record |
| DELETE | `/api/password/:id` | Delete a password record |
| GET | `/api/admin/users` | List users (admin) |
| GET | `/api/admin/users/:id` | Read a user (admin) |
| PUT | `/api/admin/users/:id` | Update a user (admin) |
| DELETE | `/api/admin/users/:id` | Delete a user (admin) |
| PATCH | `/api/admin/users/:id/status` | Update user status (admin) |

## Project Structure

~~~text
src/
├── app.ts
├── server.ts
├── config/
├── controllers/
├── middleware/
├── models/
├── routes/
├── service/
├── types/
├── utils/
└── validators/
tests/
~~~

## Scripts

| Command | Purpose |
| --- | --- |
| `npm run dev` | Development server |
| `npm run build` | Compile TypeScript |
| `npm start` | Start compiled server |
| `npm test` | Run Jasmine tests |

Use an isolated test environment and database when testing.

## Project Status

This is a learning and portfolio project, not a security-audited password vault. Saved password values are encrypted and decrypted by the server; this is not a zero-knowledge design. Use only demonstration data, and review authentication, encryption, key management, HTTPS, and deployment configuration before considering real-world use.

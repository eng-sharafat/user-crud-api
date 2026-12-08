# User CRUD REST API

A RESTful CRUD API for managing users, built with Node.js, Express, TypeScript, Prisma, and MongoDB.

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Database Model](#database-model)
- [API Endpoints](#api-endpoints)
- [Request Examples](#request-examples)
- [Response Format](#response-format)
- [Available Scripts](#available-scripts)

## Features

- Create, read, update, and delete users
- MongoDB ObjectId validation
- Prisma ORM integration
- Unique email enforcement
- Non-negative integer age validation
- Normalized names and email addresses
- Centralized Express 404 and error handling
- Modular route, controller, service, and configuration structure

## Tech Stack

| Technology | Purpose |
|---|---|
| Node.js | JavaScript runtime |
| Express.js | HTTP server and routing |
| TypeScript | Static typing |
| Prisma ORM | MongoDB data access |
| MongoDB | Database |
| tsx | Development execution and file watching |
| dotenv | Environment configuration |

## Project Structure

```text
user-crud-api/
├── prisma/
│   └── schema.prisma
├── src/
│   ├── config/
│   │   └── prisma.ts
│   ├── modules/
│   │   └── user/
│   │       ├── user.interface.ts
│   │       ├── user.service.ts
│   │       ├── user.controller.ts
│   │       └── user.route.ts
│   ├── app.ts
│   └── server.ts
├── .env.example
├── .gitignore
├── package.json
├── package-lock.json
├── tsconfig.json
└── README.md
```

## Prerequisites

- Node.js 18 or newer
- npm
- A MongoDB database, such as MongoDB Atlas or a local MongoDB instance

## Getting Started

1. Clone the repository and enter the project directory:

   ```bash
   git clone <repository-url>
   cd user-crud-api
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Create a local environment file:

   ```bash
   cp .env.example .env
   ```

4. Add your MongoDB connection string and port to `.env`.

5. Generate the Prisma client and start the development server:

   ```bash
   npm run dev
   ```

The API is available at `http://localhost:5000` by default.

## Environment Variables

Create a `.env` file in the project root.

| Variable | Required | Description | Example |
|---|---:|---|---|
| `PORT` | No | HTTP server port | `5000` |
| `DATABASE_URL` | Yes | MongoDB connection string | `mongodb+srv://username:password@cluster.mongodb.net/user_crud_db` |

Example `.env`:

```env
PORT=5000
DATABASE_URL="mongodb+srv://username:password@cluster.mongodb.net/user_crud_db"
```

## Database Model

The Prisma `User` model is defined in [`prisma/schema.prisma`](prisma/schema.prisma).

| Field | Type | Constraints | Description |
|---|---|---|---|
| `id` | `String` | MongoDB ObjectId, primary key | Unique user identifier |
| `name` | `String` | Required | User name |
| `email` | `String` | Required, unique | Normalized email address |
| `age` | `Int` | Required, non-negative | User age |

## API Endpoints

Base URL:

```text
http://localhost:5000
```

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/` | Check that the API is running |
| `POST` | `/api/users` | Create a user |
| `GET` | `/api/users` | Get all users |
| `GET` | `/api/users/:id` | Get a user by MongoDB ObjectId |
| `PATCH` | `/api/users/:id` | Update one or more user fields |
| `DELETE` | `/api/users/:id` | Delete a user |

## Request Examples

### Check API status

```bash
curl http://localhost:5000/
```

### Create a user

```bash
curl -X POST http://localhost:5000/api/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Sharafat Hossain","email":"Sharafat@example.com","age":25}'
```

### Get all users

```bash
curl http://localhost:5000/api/users
```

### Get a user by ID

```bash
curl http://localhost:5000/api/users/<24-character-object-id>
```

### Update a user

```bash
curl -X PATCH http://localhost:5000/api/users/<24-character-object-id> \
  -H "Content-Type: application/json" \
  -d '{"name":"Updated Name","age":26}'
```

### Delete a user

```bash
curl -X DELETE http://localhost:5000/api/users/<24-character-object-id>
```

## Response Format

Successful responses include a `success` field and may include a `message`, `count`, or `data` field.

```json
{
  "success": true,
  "message": "User created successfully",
  "data": {
    "id": "507f1f77bcf86cd799439011",
    "name": "Sharafat Hossain",
    "email": "sharafat@example.com",
    "age": 25
  }
}
```

Error responses use this format:

```json
{
  "success": false,
  "message": "User not found"
}
```

Common HTTP status codes:

| Status | Meaning |
|---|---|
| `200` | Request succeeded |
| `201` | User created |
| `400` | Invalid request body or MongoDB ObjectId |
| `404` | Resource or route not found |
| `409` | Email address already exists |
| `500` | Internal server error |

## Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the TypeScript server with file watching |
| `npm run build` | Generate Prisma Client and compile TypeScript to `dist/` |
| `npm start` | Run the compiled server from `dist/server.js` |
| `npm install` | Install dependencies and generate Prisma Client |

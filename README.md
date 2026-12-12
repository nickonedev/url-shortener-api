# URL Shortener API

> A REST API that turns long links into short codes, redirects visitors and counts every visit, with a React client for creating links.

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-C21325?style=for-the-badge&logo=jest&logoColor=white)

## Overview

Send a long URL, get back a 6-character code. Anyone who opens the short link is redirected to the original address, and each visit increments an access counter that can be read from a statistics endpoint. Links can also be updated or deleted.

## How it works

```mermaid
flowchart LR
    A[React client] -->|POST /shorten| B[Express API]
    B -->|nanoid 6-char code| C[(MongoDB)]
    D[Visitor] -->|GET /shorten/:code| B
    B -->|accessCount + 1| C
    B -->|302 redirect| E[Original URL]
```

## Features

- **Short codes** generated with `nanoid` and protected by a unique index in MongoDB.
- **Redirects** to the original URL, counting each visit.
- **Full CRUD**: create, read, update and delete short links.
- **Usage statistics**: access count and timestamps per link.
- **Input validation**: requests without a valid URL string are rejected with `400`.
- **React + Vite client** for creating and opening short links.
- **Endpoint tests** with Jest and Supertest, with the database layer mocked.

## Tech stack

| Layer | Technology |
| --- | --- |
| Backend | Node.js, Express |
| Database | MongoDB (Atlas), Mongoose |
| IDs | nanoid |
| Frontend | React, Vite |
| Testing | Jest, Supertest |

## API endpoints

| Method | Endpoint | Description | Success |
| --- | --- | --- | --- |
| POST | `/shorten` | Create a short link | `201` |
| GET | `/shorten/:shortCode` | Redirect to the original URL | `302` |
| PUT | `/shorten/:shortCode` | Change the original URL | `200` |
| DELETE | `/shorten/:shortCode` | Delete the short link | `204` |
| GET | `/shorten/:shortCode/stats` | Get the access count | `200` |

### Create a short link

```http
POST /shorten
Content-Type: application/json

{ "url": "https://example.com/a/very/long/path" }
```

```json
{
  "id": "6769c6f2a1b2c3d4e5f60718",
  "url": "https://example.com/a/very/long/path",
  "shortCode": "aB3xK9",
  "createdAt": "2024-12-26T00:00:00.000Z",
  "updatedAt": "2024-12-26T00:00:00.000Z"
}
```

### Get statistics

```http
GET /shorten/aB3xK9/stats
```

```json
{
  "id": "6769c6f2a1b2c3d4e5f60718",
  "url": "https://example.com/a/very/long/path",
  "shortCode": "aB3xK9",
  "createdAt": "2024-12-26T00:00:00.000Z",
  "updatedAt": "2024-12-26T00:00:00.000Z",
  "accessCount": 10
}
```

## Getting started

### Prerequisites

- Node.js and npm
- A MongoDB connection string (local or MongoDB Atlas)

### Installation

```bash
git clone https://github.com/nickonedev/url-shortener-api.git
cd url-shortener-api
npm install
cd frontend && npm install
```

### Environment variables

`.env` in the project root:

```env
MONGO_URI=mongodb://localhost:27017/url-shortener
```

`frontend/.env`:

```env
VITE_API_URL=http://localhost:3000
```

### Run

```bash
npm start                    # API on http://localhost:3000
```

```bash
cd frontend && npm run dev   # client on http://localhost:5173
```

### Tests

```bash
npm test
```

## Author

**Nick Sanchez**, Backend Developer
[GitHub](https://github.com/nickonedev) · [LinkedIn](https://www.linkedin.com/in/nick-sanchez-277990314/)

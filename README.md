# Mugisha Bookstore API

Express and MongoDB API for managing books in Mugisha's bookstore.

## Project Structure

```text
Bookstore/
├── models/
│   └── Book.js
├── routes/
│   └── bookRoutes.js
├── .env.example
├── .gitignore
├── README.md
├── package-lock.json
├── package.json
└── server.js
```

## Setup

Install dependencies:

```bash
npm install
```

Create a `.env` file using `.env.example` as a guide:

```bash
PORT=3000
MONGO_URI=mongodb://127.0.0.1:27017/mugisha_bookstore
```

Start the server:

```bash
npm start
```

For development with automatic restart:

```bash
npm run dev
```

## Routes

```text
POST   /api/books
GET    /api/books
GET    /api/books/:id
PUT    /api/books/:id
DELETE /api/books/:id
```

## Book Fields

```json
{
  "title": "Book title",
  "author": "Author name",
  "price": 10000
}
```

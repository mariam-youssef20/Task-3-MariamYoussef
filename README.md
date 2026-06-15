# Digital Closet Database Integration

## Project Overview

Digital Closet Database Integration is the third phase of the Digital Closet application. This project upgrades the backend from temporary in-memory storage to a fully persistent PostgreSQL database.

The application provides secure user authentication, clothing management, outfit management, and random outfit generation through RESTful APIs built with Node.js and Express.js.

This project demonstrates backend development, database design, SQL integration, authentication, authorization, CRUD operations, and API testing.

---

## Features

### Authentication

* User Registration
* User Login
* Password Hashing using bcryptjs
* JWT Authentication
* Protected Routes

### Clothing Management

* Add Clothing Items
* View Clothing Items
* Update Clothing Items
* Delete Clothing Items

### Outfit Management

* Save Custom Outfits
* View Saved Outfits
* Random Outfit Generator

### Database Integration

* PostgreSQL Database
* Persistent Data Storage
* Relational Database Design
* Secure SQL Queries using Parameterized Statements

---

## Tech Stack

### Backend

* Node.js
* Express.js

### Database

* PostgreSQL
* pg

### Authentication

* JWT (jsonwebtoken)
* bcryptjs

### Development Tools

* Nodemon
* dotenv
* CORS
* Postman

---

## Project Structure

backend/

├── config/

│   └── db.js

├── controllers/

│   ├── authController.js

│   ├── clothesController.js

│   └── outfitController.js

├── middleware/

│   └── authMiddleware.js

├── routes/

│   ├── authRoutes.js

│   ├── clothesRoutes.js

│   └── outfitRoutes.js

├── .env

├── package.json

└── server.js

---

## Database Schema

### Users Table

```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    username VARCHAR(100) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Clothing Items Table

```sql
CREATE TABLE clothing_items (
    id SERIAL PRIMARY KEY,
    user_id INTEGER REFERENCES users(id) ON DELETE CASCADE,
    name VARCHAR(255) NOT NULL,
    category VARCHAR(100) NOT NULL,
    color VARCHAR(100),
    season VARCHAR(100),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Saved Outfits Table

```sql
CREATE TABLE saved_outfits (
    id SERIAL PRIMARY KEY,
    user_id INTEGER REFERENCES users(id) ON DELETE CASCADE,
    top_id INTEGER,
    bottom_id INTEGER,
    shoes_id INTEGER,
    jacket_id INTEGER,
    accessories TEXT[],
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

## Installation

### Clone Repository

```bash
git clone YOUR_REPOSITORY_URL
```

### Navigate to Project

```bash
cd digital-closet-backend
```

### Install Dependencies

```bash
npm install
```

---

## Environment Variables

Create a .env file in the root directory.

```env
PORT=5000

DB_HOST=localhost
DB_PORT=5432
DB_NAME=digital-closet
DB_USER=postgres
DB_PASSWORD=your_password

JWT_SECRET=your_secret_key
```

---

## Run Project

Development Mode

```bash
npm run dev
```

Production Mode

```bash
npm start
```

---

## API Endpoints

### Authentication

Register User

```http
POST /api/auth/register
```

Login User

```http
POST /api/auth/login
```

### Clothing

Get Clothes

```http
GET /api/clothes
```

Add Clothing

```http
POST /api/clothes
```

Update Clothing

```http
PUT /api/clothes/:id
```

Delete Clothing

```http
DELETE /api/clothes/:id
```

### Outfits

Save Outfit

```http
POST /api/outfits
```

Get Saved Outfits

```http
GET /api/outfits
```

Generate Random Outfit

```http
GET /api/outfits/generate
```

---

## Testing

The API was tested using Postman.

Tested scenarios include:

* User Registration
* User Login
* JWT Authorization
* Clothing CRUD Operations
* Outfit Creation
* Outfit Retrieval
* Random Outfit Generation
* Validation Errors
* Unauthorized Access
* Database Persistence

---

## Learning Outcomes

This project demonstrates:

* REST API Development
* PostgreSQL Integration
* SQL Database Design
* Authentication & Authorization
* Password Hashing
* JWT Security
* CRUD Operations
* Backend Architecture
* Error Handling
* API Testing

---

## Future Improvements

* Cloudinary Image Upload
* React Frontend Integration
* AI Outfit Recommendations
* AI Virtual Try-On
* Weather-Based Outfit Suggestions
* Outfit Calendar Planner

---

## Author

Mariam

Digital Closet Internship Project – Project 3

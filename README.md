# Node MySQL CRUD API with MVC

This is a basic CRUD API using:

- Node.js
- Express.js
- MySQL
- MVC pattern

## Project Structure

```text
src/
  config/
    db.js
  controllers/
    userController.js
  models/
    userModel.js
  routes/
    userRoutes.js
  app.js
server.js
sql/
  schema.sql
```

## MVC Flow

- Route receives the request.
- Controller handles request/response logic.
- Model talks to MySQL.
- Database stores the data.

## Setup

1. Install packages:

```bash
npm install
```

2. Create a `.env` file by copying `.env.example`.

3. Run this SQL in MySQL:

```sql
CREATE DATABASE IF NOT EXISTS crud_mvc_db;
USE crud_mvc_db;

CREATE TABLE IF NOT EXISTS users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  email VARCHAR(100) NOT NULL UNIQUE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

4. Update `.env`:

```env
PORT=5000
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=crud_mvc_db
```

5. Start the server:

```bash
npm run dev
```

## API Endpoints

### 1. Get all users

- Method: `GET`
- URL: `http://localhost:5000/api/users`

### 2. Get single user

- Method: `GET`
- URL: `http://localhost:5000/api/users/1`

### 3. Create user

- Method: `POST`
- URL: `http://localhost:5000/api/users`
- Body:

```json
{
  "name": "Rahul",
  "email": "rahul@example.com"
}
```

### 4. Update user

- Method: `PUT`
- URL: `http://localhost:5000/api/users/1`
- Body:

```json
{
  "name": "Rahul Sharma",
  "email": "rahulsharma@example.com"
}
```

### 5. Delete user

- Method: `DELETE`
- URL: `http://localhost:5000/api/users/1`

## Important Node + MySQL Notes

- Install `mysql2` to connect Node.js with MySQL.
- Use `dotenv` so database credentials stay in `.env`.
- Use `express.json()` to read JSON body from Postman.
- Use `?` placeholders in SQL queries to avoid SQL injection.
- `createPool()` is better than creating a new connection for every request.

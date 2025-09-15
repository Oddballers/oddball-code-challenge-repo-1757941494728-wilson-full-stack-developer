# oddball-code-challenge-repo-1757941494728-wilson-full-stack-developer

# Coding Challenge

## Problem Description
Sarah, as part of the hiring process for the Full Stack Developer position, we have designed a coding challenge appropriate for a senior level candidate. This challenge will test your ability to create a RESTful API with authentication and database integration, focusing on security and error handling.

## Requirements
- Build a RESTful API for user registration and login.
- Implement JWT-based authentication.
- Create a PostgreSQL database schema for storing user data.
- Ensure the API handles errors gracefully.
- Follow security best practices in your implementation.

## Technical Specifications  
- Use Node.js with Express for the backend.
- Use PostgreSQL as the database.
- Implement input validation.
- Include error handling for both server and client errors.
- Use environment variables for sensitive information.

## Starter Files

### File 1: `server.js`
```javascript
const express = require('express');
const bodyParser = require('body-parser');
const jwt = require('jsonwebtoken');
const { Pool } = require('pg');
require('dotenv').config();

const app = express();
const port = process.env.PORT || 3000;
const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
});

app.use(bodyParser.json());

app.post('/register', async (req, res) => {
  const { username, password } = req.body;
  // Intentional bug: No password hashing
  const result = await pool.query('INSERT INTO users(username, password) VALUES($1, $2) RETURNING id', [username, password]);
  res.status(201).json({ userId: result.rows[0].id });
});

app.post('/login', async (req, res) => {
  const { username, password } = req.body;
  const result = await pool.query('SELECT * FROM users WHERE username=$1', [username]);
  // Intentional bug: No password verification
  if (result.rows.length > 0) {
    const token = jwt.sign({ id: result.rows[0].id }, process.env.JWT_SECRET, { expiresIn: '1h' });
    res.json({ token });
  } else {
    res.status(401).json({ message: 'Invalid credentials' });
  }
});

app.listen(port, () => {
  console.log(`Server running on port ${port}`);
});
```

### File 2: `db.js`  
```javascript
const { Pool } = require('pg');

const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
});

const createUsersTable = async () => {
  const query = `
    CREATE TABLE IF NOT EXISTS users (
      id SERIAL PRIMARY KEY,
      username VARCHAR(50) UNIQUE NOT NULL,
      password VARCHAR(255) NOT NULL
    )`;
  await pool.query(query);
};

createUsersTable().catch(err => console.error('Error creating table:', err));

module.exports = pool;
```

### File 3: `README.md`
```markdown
# User Authentication API

## Setup Instructions
1. Clone the repository.
2. Run `npm install` to install dependencies.
3. Set up your PostgreSQL database and update the `.env` file with your connection string:
   ```
   DATABASE_URL=your_database_url
   JWT_SECRET=your_jwt_secret
   ```
4. Run the server using `node server.js`.
5. Use Postman or another tool to test the endpoints.

## API Endpoints
- POST /register - Register a new user
- POST /login - Log in a user and receive a JWT token
```

## Sample Data
You can use the following sample data for testing:

```csv
username,password
user1,password123
user2,password456
```

## Evaluation Criteria
- Code quality and structure.
- Proper implementation of RESTful principles.
- Handling of errors and security concerns.
- Correctness of the authentication mechanism.
- Overall functionality of the API.

## Submission Instructions
Please submit your solution as a zip file containing all relevant files. Ensure that the zip file includes:
- `server.js`
- `db.js`
- `README.md`
- Any additional files needed to run your application.

Your submission should be complete and runnable without additional instructions.
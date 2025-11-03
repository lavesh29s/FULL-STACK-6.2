<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Logging & Bearer Token Demo</title>
  <style>
    body { font-family: sans-serif; padding: 20px; }
    input { display: block; margin: 10px 0; width: 200px; }
    button { padding: 8px 12px; }
    #status { margin-top: 15px; color: green; }
    #error  { margin-top: 15px; color: red;   }
  </style>
</head>
<body>
  <h1>Demo: Request Logging + Bearer Token Auth</h1>
  
  <h2>Login (to get token)</h2>
  <input type="text" id="username" placeholder="Username">
  <input type="password" id="password" placeholder="Password">
  <button id="loginBtn">Login</button>

  <h2>Call Protected Route</h2>
  <button id="secureBtn" disabled>Call /api/secure</button>

  <div id="status"></div>
  <div id="error"></div>

  <script>
    let token = null;
    const statusDiv = document.getElementById('status');
    const errorDiv  = document.getElementById('error');

    document.getElementById('loginBtn').addEventListener('click', async () => {
      statusDiv.textContent = '';
      errorDiv.textContent  = '';
      const username = document.getElementById('username').value;
      const password = document.getElementById('password').value;

      try {
        const res = await fetch('http://localhost:5000/api/auth/login', {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({ username, password })
        });
        const data = await res.json();
        if (!res.ok) throw new Error(data.message || 'Login failed');
        token = data.token;
        statusDiv.textContent = 'Login successful. Token acquired.';
        document.getElementById('secureBtn').disabled = false;
      } catch (err) {
        errorDiv.textContent = err.message;
      }
    });

    document.getElementById('secureBtn').addEventListener('click', async () => {
      statusDiv.textContent = '';
      errorDiv.textContent  = '';
      if (!token) {
        errorDiv.textContent = 'No token – please login first.';
        return;
      }
      try {
        const res = await fetch('http://localhost:5000/api/secure', {
          method: 'GET',
          headers: { 'Authorization': 'Bearer ' + token }
        });
        const data = await res.json();
        if (!res.ok) throw new Error(data.message || 'Request failed');
        statusDiv.textContent = 'Protected data: ' + JSON.stringify(data);
      } catch (err) {
        errorDiv.textContent = err.message;
      }
    });
  </script>
</body>
</html>
require('dotenv').config();
const express     = require('express');
const bodyParser  = require('body-parser');
const cors        = require('cors');
const jwt         = require('jsonwebtoken');

const app = express();
app.use(cors());
app.use(bodyParser.json());

// Simple in-memory user store (for demo only)
const users = [
  { id: 1, username: 'alice', password: 'password123' },
  { id: 2, username: 'bob',   password: 'secret456'   }
];

// Middleware #1: Logging all requests
app.use((req, res, next) => {
  const now = new Date().toISOString();
  console.log(`[${now}] ${req.method} ${req.originalUrl}`);
  next();
});

// Route: Login --> issue token
app.post('/api/auth/login', (req, res) => {
  const { username, password } = req.body;
  const user = users.find(u => u.username === username && u.password === password);
  if (!user) {
    return res.status(401).json({ message: 'Invalid credentials' });
  }
  const token = jwt.sign({ userId: user.id, username: user.username }, process.env.JWT_SECRET || 'VerySecretKey', {
    expiresIn: '1h'
  });
  res.json({ token });
});

// Middleware #2: Bearer Token Authentication
function authenticateBearerToken(req, res, next) {
  const authHeader = req.headers['authorization'];
  if (!authHeader) {
    return res.status(401).json({ message: 'Missing Authorization header' });
  }
  const parts = authHeader.split(' ');
  if (parts.length !== 2 || parts[0] !== 'Bearer') {
    return res.status(401).json({ message: 'Invalid Authorization format' });
  }
  const token = parts[1];
  jwt.verify(token, process.env.JWT_SECRET || 'VerySecretKey', (err, payload) => {
    if (err) {
      return res.status(403).json({ message: 'Invalid or expired token' });
    }
    req.user = payload; // attach user info to request
    next();
  });
}

// Protected route
app.get('/api/secure', authenticateBearerToken, (req, res) => {
  res.json({ message: `Hello ${req.user.username}, you accessed a protected route!`, user: req.user });
});

// Start server
const PORT = process.env.PORT || 5000;
app.listen(PORT, () => console.log(`Server running on port ${PORT}`));

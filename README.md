# oddball-code-challenge-repo-1773342547636-sampson-senior-front-end-dev

# Coding Challenge

## Problem Description
Bryce, this coding challenge is for a **senior front end dev** position and is designed at a **senior level**. Your task is to connect a React Native client to a lightweight backend that runs in Docker and uses basic authentication. The goal is to demonstrate practical front-end integration skills, debugging ability, API consumption, secure credential handling, and clean architecture choices that fit a mobile app workflow.

You will be given starter files for:
- a small Dockerized backend with basic auth
- a lightweight SQLite-backed API
- a React Native login screen that should authenticate against the backend

This challenge is intended to be completable in **90 minutes**. Focus on correctness, clarity, and maintainable implementation rather than polish.

## Requirements
- Run the backend locally in Docker.
- Use the provided basic-auth backend to authenticate from the React Native app.
- Implement login from the mobile client using username and password.
- On successful authentication:
  - show a success state
  - display the authenticated user payload returned by the API
- On failed authentication:
  - show an error state
  - avoid crashing or hanging the app
- Keep the solution scoped to technologies relevant to a senior front end dev / senior React Native workflow.
- Do not add unrelated infrastructure or features.

## Technical Specifications
- Front end: React Native
- Backend: Node.js + Express
- Auth: HTTP Basic Auth
- Database: SQLite
- Containerization: Docker + Docker Compose
- Timebox: 90 minutes
- You may refactor starter code as needed.
- You may install minimal supporting packages if necessary.
- The backend should expose:
  - `GET /health`
  - `POST /login`
- The `POST /login` endpoint should validate credentials using Basic Auth and return a JSON payload for the authenticated user.
- The React Native app should:
  - collect username and password
  - call the backend
  - send credentials correctly using Basic Auth
  - render response or error state
- Assume local development only.

## Starter Files

### File 1: `docker-compose.yml`
```yaml
version: "3.8"

services:
  api:
    build: ./backend
    container_name: bryce-auth-api
    ports:
      - "3001:3001"
    environment:
      PORT: 3001
      DB_PATH: /app/data/app.db
    volumes:
      - ./backend/data:/app/data
```

### File 2: `backend/server.js`
```javascript
const express = require('express');
const sqlite3 = require('sqlite3').verbose();
const path = require('path');

const app = express();
app.use(express.json());

const PORT = process.env.PORT || 3001;
const DB_PATH = process.env.DB_PATH || path.join(__dirname, 'data', 'app.db');

const db = new sqlite3.Database(DB_PATH);

db.serialize(() => {
  db.run(`
    CREATE TABLE IF NOT EXISTS users (
      id INTEGER PRIMARY KEY AUTOINCREMENT,
      username TEXT UNIQUE NOT NULL,
      password TEXT NOT NULL,
      name TEXT NOT NULL,
      role TEXT NOT NULL
    )
  `);

  db.run(
    `INSERT OR IGNORE INTO users (id, username, password, name, role)
     VALUES (1, 'bryce', 'letmein123', 'Bryce Candidate', 'senior front end dev')`
  );
});

function parseBasicAuth(header) {
  if (!header) return null;

  const [type, encoded] = header.split(' ');
  if (type !== 'Basic') return null;

  const decoded = Buffer.from(encoded, 'base64').toString('utf8');
  const [username, password] = decoded.split(':');

  return { username, password };
}

app.get('/health', (req, res) => {
  res.json({ ok: true, service: 'auth-api' });
});

app.post('/login', (req, res) => {
  const authHeader = req.headers.authorization;
  const credentials = parseBasicAuth(authHeader);

  if (!credentials) {
    return res.status(401).json({ error: 'Missing or invalid authorization header' });
  }

  db.get(
    'SELECT id, username, password, name, role FROM users WHERE username = ?',
    [credentials.username],
    (err, row) => {
      if (err) {
        return res.status(500).json({ error: 'Database error' });
      }

      if (!row) {
        return res.status(401).json({ error: 'Invalid credentials' });
      }

      if (row.password !== credentials.password) {
        return res.status(403).json({ error: 'Invalid credentials' });
      }

      return res.json({
        authenticated: true,
        user: {
          id: row.id,
          username: row.username,
          name: row.name,
          role: row.role
        }
      });
    }
  );
});

app.listen(3000, () => {
  console.log(`API listening on port ${PORT}`);
});
```

### File 3: `App.js`
```javascript
import React, { useMemo, useState } from 'react';
import { SafeAreaView, View, Text, TextInput, Button, StyleSheet } from 'react-native';

const API_BASE_URL = 'http://localhost:3001';

export default function App() {
  const [username, setUsername] = useState('bryce');
  const [password, setPassword] = useState('letmein123');
  const [loading, setLoading] = useState(false);
  const [message, setMessage] = useState('');
  const [user, setUser] = useState(null);

  const authHeader = useMemo(() => {
    return 'Basic ' + btoa(`${username}:${password}`);
  }, [username, password]);

  const handleLogin = async () => {
    setLoading(true);
    setMessage('');

    try {
      const response = await fetch(`${API_BASE_URL}/login`, {
        method: 'GET',
        headers: {
          'Content-Type': 'application/json',
          Authorization: authHeader
        }
      });

      const data = await response.json();

      if (response.ok) {
        setUser(data);
        setMessage('Login successful');
      } else {
        setUser(null);
        setMessage(data.message || 'Login failed');
      }
    } catch (error) {
      setUser(null);
      setMessage('Network request failed');
    } finally {
      setLoading(false);
    }
  };

  return (
    <SafeAreaView style={styles.container}>
      <Text style={styles.title}>Bryce Auth Challenge</Text>

      <View style={styles.form}>
        <Text>Username</Text>
        <TextInput
          value={username}
          onChangeText={setUsername}
          autoCapitalize="none"
          style={styles.input}
        />

        <Text>Password</Text>
        <TextInput
          value={password}
          onChangeText={setPassword}
          secureTextEntry={false}
          style={styles.input}
        />

        <Button title={loading ? 'Signing in...' : 'Sign In'} onPress={handleLogin} />
      </View>

      {message ? <Text style={styles.message}>{message}</Text> : null}

      {user ? (
        <View style={styles.result}>
          <Text style={styles.resultTitle}>Authenticated User</Text>
          <Text>{JSON.stringify(user.user, null, 2)}</Text>
        </View>
      ) : null}
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    padding: 24,
    justifyContent: 'center'
  },
  form: {
    gap: 12,
    marginVertical: 16
  },
  title: {
    fontSize: 24,
    fontWeight: '600'
  },
  input: {
    borderWidth: 1,
    borderColor: '#999',
    padding: 10,
    borderRadius: 6
  },
  message: {
    marginTop: 16,
    fontSize: 16
  },
  result: {
    marginTop: 24,
    padding: 12,
    borderWidth: 1,
    borderColor: '#ddd'
  },
  resultTitle: {
    fontWeight: '700',
    marginBottom: 8
  }
});
```

## Sample Data (if applicable)
Sample seeded user in the SQLite database:

```csv
id,username,password,name,role
1,bryce,letmein123,Bryce Candidate,senior front end dev
```

## Evaluation Criteria
- Correctly runs and debugs the Dockerized backend
- Correctly integrates React Native with the backend auth flow
- Correct use of HTTP Basic Auth
- Handles success and failure states clearly
- Produces clean, readable, maintainable front-end code
- Makes sensible tradeoffs within the 90-minute timebox
- Demonstrates senior-level debugging and integration skills
- Avoids unnecessary complexity

## Submission Instructions
Please submit:
1. A zip file or Git repository containing your completed solution
2. Updated source files
3. A short `README.md` including:
   - setup steps
   - how to run backend and app
   - any assumptions made
   - any improvements you would make with more time

Preferred submission contents:
- `App.js`
- backend files
- `docker-compose.yml`
- `README.md`

If submitting as a zip, name it:
`bryce-senior-frontend-challenge.zip`
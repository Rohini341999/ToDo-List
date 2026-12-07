# ToDo List — React + Flask + MongoDB

![React](https://img.shields.io/badge/React-17-61DAFB)
![Flask](https://img.shields.io/badge/Flask-API-000000)
![MongoDB](https://img.shields.io/badge/MongoDB-PyMongo-47A248)
![JWT](https://img.shields.io/badge/Auth-JWT-orange)

A full-stack to-do application with user registration, JWT login, and per-user task
CRUD. The backend is a small Flask API using PyMongo; the frontend is a Create React App
client with protected routes.

---

## Features

- Register and log in with email/username and password.
- Passwords hashed with **Flask-Bcrypt**.
- JWT access tokens via **Flask-JWT-Extended**.
- Create, list, update, and delete tasks.
- React Router pages: landing, login, register, profile, to-do list.
- Axios client with token handling.

## Tech stack

| Layer | Technology |
|-------|------------|
| Frontend | React 17, React Router 5, Axios, Bootstrap |
| Backend | Flask, Flask-PyMongo, Flask-Bcrypt, Flask-JWT-Extended, Flask-CORS |
| Database | MongoDB (`reactloginreg`) |

## Repository layout

```
.
├── mongo.py                 # Flask API
└── sundaytry/               # React app
    ├── src/
    │   ├── components/      # Login, Register, Profile, Todo, NavBar
    │   ├── List.js
    │   └── ListFunctions.js
    └── package.json
```

## API

| Method | Endpoint | Purpose |
|--------|----------|---------|
| POST | `/register` | Create a user |
| POST | `/login` | Return a JWT |
| GET | `/api/tasks` | List tasks |
| POST | `/api/tasks` | Create a task |
| PUT | `/api/tasks/<id>` | Update a task |
| DELETE | `/api/tasks/<id>` | Delete a task |

## Run it

**Backend**

```bash
pip install flask flask-pymongo flask-bcrypt flask-jwt-extended flask-cors
# MongoDB must be running on localhost:27017
export JWT_SECRET_KEY="$(python -c 'import secrets; print(secrets.token_hex(32))')"
export MONGO_URI="mongodb://localhost:27017/reactloginreg"
python mongo.py
```

The API listens on Flask's default port (5000).

**Frontend**

```bash
cd sundaytry
npm install
npm start          # http://localhost:3000
```

## Security notes

- `JWT_SECRET_KEY` and `MONGO_URI` come from the environment. If the key is not set, the
  app falls back to a clearly marked development secret and prints a warning.
- Tokens are stored client-side; for production prefer httpOnly cookies and refresh
  tokens.
- The committed `debug.log` and `.eslintcache` are development artefacts.

## Author

**Rohini Koli**

- GitHub: [@Rohini341999](https://github.com/Rohini341999)

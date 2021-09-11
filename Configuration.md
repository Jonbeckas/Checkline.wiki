# Frontend

1. Open the `assets/config-prod.json` file
1. Set backendUrl to your backend url
e.g.

```json
{
  "backendUrl": "https://backend.example.com"
}

```

# Backend
1. Open the `config.json` file
1. Exmple Configuration

```json
{
  "database": {
    "host": "localhost",
    "port": 3306,
    "username": "root",
    "password": "password",
    "database": "checkline"
  },
  "jwtSecret": "fuckthispassword",
  "port": 8000,
  "runners": {
    "states": [
      "Logged in",
      "Logged out",
      "Injured",
      "Injured logged out"
    ]
  },
  "admin": {
    "username": "admin",
    "firstname": "firstname",
    "name": "name"
  },
  "adminGroup": {
    "name": "AdminGroup"
  }
}

```

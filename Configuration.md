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
  "jwtSecret": "fuckthispassword", //Password for jwt token, could be any secret string
  "port": 8000, // backend port
  "runners": {
    "states": [ // all states a runner could have
      "Logged in",
      "Logged out",
      "Injured",
      "Injured logged out"
    ]
  },
  "admin": { // default user that is automaticly generated
    "username": "admin",
    "firstname": "firstname",
    "name": "name"
  },
  "adminGroup": {
    "name": "AdminGroup" // name for the default grgoup with the CENGIN_ADMIN permission
  }
}

```

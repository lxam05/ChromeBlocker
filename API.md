# API Contract

## Base URL
`http://localhost:3001` (development)

## Authentication
All endpoints except `/api/auth/*` require a Bearer token in the Authorization header:
```
Authorization: Bearer <jwt_token>
```

## Endpoints

### POST /api/auth/signup
Create a new user account.

**Request:**
```json
{
  "email": "user@example.com",
  "password": "password123"
}
```

**Response (201):**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": 1,
    "email": "user@example.com"
  }
}
```

**Errors:**
- 400: Missing email/password, user already exists, password too short
- 500: Server error

---

### POST /api/auth/login
Login with email and password.

**Request:**
```json
{
  "email": "user@example.com",
  "password": "password123"
}
```

**Response (200):**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": 1,
    "email": "user@example.com"
  }
}
```

**Errors:**
- 400: Missing email/password
- 401: Invalid credentials
- 500: Server error

---

### GET /api/rules
Get all rules for the authenticated user.

**Response (200):**
```json
{
  "rules": [
    {
      "id": 1,
      "pattern": "youtube.com/shorts",
      "created_at": "2024-01-01T00:00:00.000Z"
    }
  ]
}
```

**Errors:**
- 401: Unauthorized
- 500: Server error

---

### POST /api/rules
Add a new rule.

**Request:**
```json
{
  "pattern": "youtube.com/shorts"
}
```

**Response (201):**
```json
{
  "rule": {
    "id": 1,
    "pattern": "youtube.com/shorts",
    "created_at": "2024-01-01T00:00:00.000Z"
  }
}
```

**Errors:**
- 400: Missing/invalid pattern
- 401: Unauthorized
- 500: Server error

---

### DELETE /api/rules/:id
Delete a rule.

**Response (200):**
```json
{
  "message": "Rule deleted"
}
```

**Errors:**
- 400: Invalid rule ID
- 401: Unauthorized
- 404: Rule not found
- 500: Server error

---

### GET /api/settings
Get user settings.

**Response (200):**
```json
{
  "enabled": true
}
```

**Errors:**
- 401: Unauthorized
- 500: Server error

---

### POST /api/settings/enabled
Update the enabled setting.

**Request:**
```json
{
  "enabled": true
}
```

**Response (200):**
```json
{
  "enabled": true
}
```

**Errors:**
- 400: Invalid enabled value
- 401: Unauthorized
- 500: Server error

---

### POST /api/events/blocked
Record a block event (increment today's count).

**Response (200):**
```json
{
  "message": "Block event recorded"
}
```

**Errors:**
- 401: Unauthorized
- 500: Server error

---

### GET /api/events/today
Get today's block count.

**Response (200):**
```json
{
  "count": 5
}
```

**Errors:**
- 401: Unauthorized
- 500: Server error

---

### GET /api/sync
Extension endpoint: Get rules + settings + stats in one call.

**Response (200):**
```json
{
  "rules": [
    {
      "id": 1,
      "pattern": "youtube.com/shorts"
    }
  ],
  "enabled": true,
  "blockedCountToday": 5
}
```

**Errors:**
- 401: Unauthorized
- 500: Server error


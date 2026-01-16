# Project Structure

```
Blocker/
├── server/                    # Backend API
│   ├── src/
│   │   ├── config/
│   │   │   └── database.js    # DB connection
│   │   ├── middleware/
│   │   │   └── auth.js        # JWT verification
│   │   ├── routes/
│   │   │   ├── auth.js        # Signup, login
│   │   │   ├── rules.js       # CRUD rules
│   │   │   ├── settings.js    # Toggle enabled
│   │   │   └── events.js      # Block events
│   │   ├── models/
│   │   │   └── index.js       # DB models/queries
│   │   └── server.js          # Express app entry
│   ├── schema.sql             # Postgres schema
│   ├── package.json
│   └── .env.example
│
├── web/                       # React dashboard
│   ├── src/
│   │   ├── components/
│   │   │   ├── Login.jsx
│   │   │   ├── Signup.jsx
│   │   │   ├── Dashboard.jsx
│   │   │   └── Instructions.jsx
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── api.js             # API client
│   ├── index.html
│   ├── package.json
│   └── vite.config.js
│
├── extension/                 # Chrome extension
│   ├── manifest.json
│   ├── popup/
│   │   ├── popup.html
│   │   ├── popup.js
│   │   └── popup.css
│   ├── background/
│   │   └── background.js      # Blocking logic
│   ├── blocked/
│   │   ├── blocked.html
│   │   └── blocked.js
│   └── shared/
│       └── api.js             # API client + storage
│
└── README.md                  # Setup instructions
```


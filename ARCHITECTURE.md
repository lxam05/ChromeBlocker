# Architecture Summary

## High-Level Overview

**Three-component system:**
1. **Backend API** (Node.js + Express + Postgres): Handles authentication, rule storage, and stats
2. **Web Dashboard** (React + Vite): User registration, login, and rule management UI
3. **Chrome Extension** (Manifest V3): Local blocking logic that syncs rules from backend

## Data Flow

1. User signs up/logs in via web dashboard → receives JWT token
2. User creates rules in dashboard → stored in Postgres
3. User installs extension → logs in with same credentials → receives JWT
4. Extension syncs rules from backend → caches in chrome.storage
5. Extension listens to navigation events → checks URL against cached patterns
6. On match (if enabled) → redirects to blocked.html page
7. Extension optionally pings backend to increment blocked count

## Tech Stack

- **Backend**: Node.js, Express, PostgreSQL, JWT (jsonwebtoken), bcrypt
- **Frontend**: React 18, Vite, React Router
- **Extension**: Manifest V3, vanilla JavaScript
- **Auth**: JWT bearer tokens
- **Matching**: Simple substring matching (URL.includes(pattern))


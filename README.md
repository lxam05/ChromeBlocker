# URL Blocker

A Chrome Extension that blocks user-defined URLs, with a web dashboard for managing blocking rules.

## Architecture

- **Backend**: Node.js + Express + PostgreSQL API
- **Frontend**: React + Vite web dashboard
- **Extension**: Chrome Extension (Manifest V3)

## Prerequisites

- Node.js 18+ and npm
- PostgreSQL database
- Chrome browser (for extension)

## Setup

### 1. Database Setup

Create a PostgreSQL database:

```bash
createdb blocker
```

Run the schema:

```bash
psql blocker < server/schema.sql
```

### 2. Backend Setup

```bash
cd server
npm install
```

Create a `.env` file:

```env
PORT=3001
DATABASE_URL=postgresql://localhost:5432/blocker
JWT_SECRET=your-super-secret-jwt-key-change-in-production
CORS_ORIGIN=http://localhost:5173
```

Start the server:

```bash
npm start
# or for development with auto-reload:
npm run dev
```

The API will be available at `http://localhost:3001`

### 3. Web Dashboard Setup

```bash
cd web
npm install
npm run dev
```

The dashboard will be available at `http://localhost:5173`

### 4. Chrome Extension Setup

1. Open Chrome and navigate to `chrome://extensions/`
2. Enable "Developer mode" (toggle in top right)
3. Click "Load unpacked"
4. Select the `extension` folder from this project
5. The extension should now be installed

**Note**: You may need to create simple icon files (`icon16.png`, `icon48.png`, `icon128.png`) in the `extension` folder, or remove the icon references from `manifest.json`. For MVP testing, Chrome will work without icons.

## Usage

### 1. Create an Account

1. Open the web dashboard at `http://localhost:5173`
2. Click "Sign up" and create an account
3. You'll be automatically logged in

### 2. Add Blocking Rules

1. In the dashboard, enter a URL pattern (e.g., `youtube.com/shorts`)
2. Click "Add Pattern"
3. Make sure "Blocking Enabled" is toggled on

### 3. Sign In to Extension

1. Click the extension icon in your Chrome toolbar
2. Enter your email and password (same credentials as the dashboard)
3. Click "Login"
4. Click "Sync Rules" to fetch your rules from the server

### 4. Test Blocking

1. Try navigating to a URL that matches your pattern
2. You should be redirected to a "Blocked" page
3. The blocked count will increment in your dashboard

## API Endpoints

### Authentication
- `POST /api/auth/signup` - Create account
- `POST /api/auth/login` - Login

### Rules
- `GET /api/rules` - Get all rules (requires auth)
- `POST /api/rules` - Add rule (requires auth)
- `DELETE /api/rules/:id` - Delete rule (requires auth)

### Settings
- `GET /api/settings` - Get settings (requires auth)
- `POST /api/settings/enabled` - Toggle blocking (requires auth)

### Events
- `POST /api/events/blocked` - Record block event (requires auth)
- `GET /api/events/today` - Get today's block count (requires auth)

### Extension Sync
- `GET /api/sync` - Get rules + settings + stats (requires auth)

## Database Schema

- **users**: User accounts (id, email, password_hash, created_at)
- **rules**: Blocking patterns (id, user_id, pattern, created_at)
- **settings**: User settings (user_id, enabled, updated_at)
- **block_events**: Daily block counts (id, user_id, date, count)

## Testing

### Test the Backend

```bash
# Sign up
curl -X POST http://localhost:3001/api/auth/signup \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"password123"}'

# Login (save the token)
curl -X POST http://localhost:3001/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"password123"}'

# Add a rule (use token from login)
curl -X POST http://localhost:3001/api/rules \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -d '{"pattern":"youtube.com/shorts"}'

# Get rules
curl http://localhost:3001/api/rules \
  -H "Authorization: Bearer YOUR_TOKEN"
```

### Test the Extension

1. Sign up and add rules in the dashboard
2. Install the extension (see Setup step 4)
3. Log in to the extension using the popup
4. Sync rules
5. Try navigating to a URL that matches a rule (e.g., `https://www.youtube.com/shorts/...`)
6. You should be redirected to the blocked page

## Development Notes

- The extension uses simple substring matching: if the URL contains the pattern, it's blocked
- Rules are cached locally in `chrome.storage`, so blocking works offline
- The extension syncs rules when you click "Sync Rules" in the popup
- Block events are recorded asynchronously (won't fail if server is down)

## Security Notes

- Passwords are hashed using bcrypt
- JWT tokens expire after 30 days
- All API endpoints (except auth) require authentication
- CORS is configured to only allow the web dashboard origin
- Change `JWT_SECRET` in production!

## Troubleshooting

- **Extension not blocking**: Make sure "Blocking Enabled" is on in the dashboard, and rules are synced
- **Can't login to extension**: Verify the backend is running and check browser console for errors
- **Rules not syncing**: Check that you're logged in and the backend is accessible
- **CORS errors**: Make sure `CORS_ORIGIN` in `.env` matches your web dashboard URL


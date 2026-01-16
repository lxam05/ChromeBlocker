# Screen Time Feature - Changes Summary

## Files Changed/Added

### Database
- **NEW**: `server/schema_migration_stats.sql` - Migration script

### Backend (server/)
- **MODIFIED**: `server/src/models/index.js` - Added stats functions, updated settings
- **MODIFIED**: `server/src/routes/settings.js` - Added trackingEnabled support
- **NEW**: `server/src/routes/stats.js` - Stats API routes
- **MODIFIED**: `server/src/server.js` - Added stats routes, updated sync endpoint

### Extension (extension/)
- **MODIFIED**: `extension/manifest.json` - Added `idle` permission
- **MODIFIED**: `extension/background/background.js` - Complete rewrite with tracking logic
- **MODIFIED**: `extension/shared/api.js` - Updated setCachedRules signature
- **MODIFIED**: `extension/popup/popup.js` - Updated to handle trackingEnabled

### Web Dashboard (web/)
- **MODIFIED**: `web/package.json` - Added chart.js dependencies
- **MODIFIED**: `web/src/api.js` - Added stats endpoints
- **NEW**: `web/src/components/ScreenTime.jsx` - Charts component
- **MODIFIED**: `web/src/components/Dashboard.jsx` - Added ScreenTime component
- **MODIFIED**: `web/src/App.css` - Added screen time styles

## Quick Setup

1. **Database Migration:**
   ```bash
   psql $DATABASE_URL < server/schema_migration_stats.sql
   ```

2. **Install Web Dependencies:**
   ```bash
   cd web
   npm install
   ```

3. **Reload Extension:**
   - Go to `chrome://extensions/`
   - Click reload on the extension

4. **Restart Backend** (if running):
   ```bash
   cd server
   npm start
   ```

## Testing Checklist

- [ ] Database migration runs successfully
- [ ] Extension loads without errors
- [ ] Visit a website (e.g., youtube.com) for ~1 minute
- [ ] Switch to another domain (e.g., reddit.com)
- [ ] Verify domain stats appear in chrome.storage.local (dev tools)
- [ ] Verify stats sync to backend (check database or API)
- [ ] Verify charts appear in dashboard
- [ ] Test range selector (Today/7d/30d)
- [ ] Verify only domains stored (not full URLs)


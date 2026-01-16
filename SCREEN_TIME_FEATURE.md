# Screen Time Tracking Feature

## Summary

Added comprehensive screen time tracking to the URL Blocker extension. The extension now tracks:
- **Active time** per domain (only when window focused, user not idle, on http/https URLs)
- **Opens** (domain changes/entries)
- All data is domain-level only (no full URLs stored for privacy)

## Database Changes

Run the migration to add the new table and update settings:

```bash
psql $DATABASE_URL < server/schema_migration_stats.sql
```

This adds:
- `tracking_enabled` column to `settings` table
- `domain_daily_stats` table for storing aggregated stats

## Backend Changes

### New Endpoints
- `POST /api/stats/sync` - Extension syncs stats to backend
- `GET /api/stats?range=today|7d|30d` - Get chart-ready aggregated stats

### Updated Endpoints
- `GET /api/settings` - Now returns `trackingEnabled` flag
- `POST /api/settings` - Can update both `enabled` and `trackingEnabled`
- `GET /api/sync` - Now includes `trackingEnabled` in response

## Extension Changes

### New Permissions
- Added `idle` permission to manifest.json (for detecting user idle state)

### Background Tracking Logic
The extension tracks time and opens in the background service worker:

**Tracking Rules:**
- Only tracks when: window focused AND user not idle AND URL is http/https
- Stops tracking when: window loses focus, user goes idle, tab changes, domain changes
- Domain normalization: strips leading "www." (www.youtube.com → youtube.com)
- Stores data locally in chrome.storage.local with 30-day retention
- Syncs to backend periodically and on meaningful updates

**Event Listeners:**
- `chrome.tabs.onActivated` - Tab switches
- `chrome.tabs.onUpdated` - URL changes
- `chrome.windows.onFocusChanged` - Window focus changes
- `chrome.idle.onStateChanged` - User idle/active state
- `chrome.tabs.onRemoved` - Tab closes

## Dashboard Changes

### New Component: ScreenTime.jsx
- Displays two bar charts:
  1. Top domains by time (minutes)
  2. Top domains by opens
- Range selector: Today / 7 Days / 30 Days
- Integrated into main Dashboard component

### New Dependencies
- Added `chart.js` and `react-chartjs-2` for charting

## Testing Steps

1. **Run Database Migration:**
   ```bash
   psql $DATABASE_URL < server/schema_migration_stats.sql
   ```

2. **Install Dependencies:**
   ```bash
   cd web && npm install
   ```

3. **Reload Extension:**
   - Go to `chrome://extensions/`
   - Reload the extension
   - Make sure tracking is enabled (default: true)

4. **Test Tracking:**
   - Visit youtube.com, wait ~1 minute
   - Visit reddit.com
   - Switch tabs/windows
   - Check that stats are being tracked
   - Verify in dashboard charts that domains appear

5. **Verify Privacy:**
   - Check browser storage: only domains (youtube.com), not full URLs
   - Check database: only domain-level aggregates

6. **Test Sync:**
   - Extension syncs stats automatically every 5 seconds after updates
   - Also syncs every 60 seconds
   - Verify stats appear in dashboard after sync

## File Changes

### New Files
- `server/schema_migration_stats.sql` - Database migration
- `server/src/routes/stats.js` - Stats API routes
- `web/src/components/ScreenTime.jsx` - Charts component

### Modified Files
- `server/schema.sql` - (migration file created instead)
- `server/src/models/index.js` - Added stats functions, updated settings
- `server/src/routes/settings.js` - Added trackingEnabled support
- `server/src/server.js` - Added stats routes, updated sync endpoint
- `extension/manifest.json` - Added idle permission
- `extension/background/background.js` - Complete rewrite with tracking
- `extension/shared/api.js` - Updated setCachedRules signature
- `extension/popup/popup.js` - Updated to handle trackingEnabled
- `web/package.json` - Added chart.js dependencies
- `web/src/api.js` - Added stats endpoints
- `web/src/components/Dashboard.jsx` - Added ScreenTime component
- `web/src/App.css` - Added screen time styles

## Notes

- Tracking is enabled by default for all users
- Stats are stored locally first, then synced to backend
- Old stats (>30 days) are automatically cleaned up
- Extension works offline - stats cached locally until backend is available
- All tracking respects the `trackingEnabled` setting


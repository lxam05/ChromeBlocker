# Screen Time Tracking Debug Guide

## Quick Checklist

1. **Extension Reloaded?**
   - Go to `chrome://extensions/`
   - Find "URL Blocker" extension
   - Click the reload icon (circular arrow)
   - This is required after code changes

2. **Extension Logged In?**
   - Click the extension icon in Chrome toolbar
   - Make sure you're logged in (not on the login screen)
   - If not logged in, tracking works locally but won't sync to backend

3. **Tracking Enabled?**
   - By default, tracking is enabled
   - Check in the extension popup or dashboard settings

4. **Check Extension Console for Errors:**
   - Go to `chrome://extensions/`
   - Find "URL Blocker"
   - Click "service worker" or "background page" link
   - Check console for any errors

5. **Check Browser Storage:**
   - Open Chrome DevTools (F12)
   - Go to Application tab → Storage → Local Storage
   - Look for keys like `domainStats_2024-01-XX` (today's date)
   - If these exist, tracking is working locally

6. **Visit a Website:**
   - Navigate to a regular website (e.g., youtube.com)
   - Stay on it for at least 10-20 seconds
   - Switch to another domain (e.g., reddit.com)
   - Wait a minute for sync

## Common Issues

### No data in dashboard
- **Cause**: Extension not logged in OR stats not synced
- **Fix**: Login to extension, wait 1 minute for sync, refresh dashboard

### Tracking not working at all
- **Cause**: Extension not reloaded OR service worker crashed
- **Fix**: Reload extension, check service worker console for errors

### Stats in storage but not in dashboard
- **Cause**: Sync not happening (extension not logged in or backend down)
- **Fix**: Check extension is logged in, check backend is running


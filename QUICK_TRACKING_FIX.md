# Quick Fix for Tracking Not Working

## Step-by-Step Fix

1. **Reload the Extension** (IMPORTANT!)
   - Go to `chrome://extensions/`
   - Find "URL Blocker"
   - Click the reload icon (circular arrow) 🔄
   - This is required after code changes

2. **Login to Extension**
   - Click the extension icon in Chrome toolbar
   - Login with your credentials (same as dashboard)
   - Click "Sync Rules" button
   - Make sure you see your rules (not the login screen)

3. **Check Extension Console for Errors**
   - In `chrome://extensions/`, find "URL Blocker"
   - Click "service worker" or "background page" (should be a link)
   - Check the console for any errors
   - If you see errors, share them

4. **Test Tracking**
   - Visit a website (e.g., youtube.com)
   - Stay on it for 30 seconds
   - Visit another website (e.g., reddit.com)
   - Wait 1-2 minutes for sync

5. **Check if Data is Being Tracked Locally**
   - Open Chrome DevTools (F12 or Cmd+Option+I)
   - Go to Application tab → Storage → Local Storage → `chrome-extension://...`
   - Look for keys like `domainStats_YYYY-MM-DD` (today's date)
   - If you see these keys with data, tracking is working locally

6. **Check Dashboard**
   - Go to your dashboard
   - Refresh the page
   - Check the Screen Time section
   - Data should appear after sync (1-2 minutes)

## If Still Not Working

- Make sure backend server is running (`npm start` in server directory)
- Check browser console (F12) for errors on the dashboard
- Check extension service worker console for errors
- Verify you're logged into the extension (not just the dashboard)


# Fixing Server Errors

## Issue: HTML Error Response

If you're seeing "Server returned non-JSON response: <!DOCTYPE html>", this means:

1. **Server needs to be restarted** - The new routes won't work until the server is restarted
2. **Database migration not run** - The tables don't exist yet

## Steps to Fix

1. **Run the database migration:**
   ```bash
   psql $DATABASE_URL < server/schema_migration_limits_focus.sql
   ```

2. **Restart your backend server:**
   - Stop the server (Ctrl+C)
   - Start it again: `cd server && npm start`

3. **Check server logs** - Look for any error messages when starting

4. **Verify routes are working:**
   - Check browser console for the actual error
   - Try accessing `/api/limits` directly (with auth token)

## Common Issues

- **Tables don't exist**: Run the migration first
- **Server not restarted**: New routes won't load until restart
- **Import errors**: Check server console for module errors
- **Database connection**: Verify DATABASE_URL is correct


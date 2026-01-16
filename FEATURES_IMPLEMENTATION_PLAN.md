# Features Implementation Plan

This document outlines the implementation of:
1. Daily limits per domain
2. Soft vs Hard block modes
3. Focus mode

## Database Schema

Run migration:
```bash
psql $DATABASE_URL < server/schema_migration_limits_focus.sql
```

## Implementation Status

### ✅ Completed
- Database schema (migration file created)
- Backend models for domain limits, focus mode, soft block bypasses

### 🔄 In Progress
- Backend routes for limits and focus mode
- Extension blocking logic updates
- Dashboard UI components

### 📋 Remaining
- Soft block warning page
- Extension integration
- Dashboard UI for limits and focus mode

## Feature Details

### 1. Daily Limits
- Set daily time limit per domain (e.g., 30 min/day for youtube.com)
- When limit reached, automatically block domain
- Show countdown/remaining time in dashboard
- Uses existing blocking infrastructure

### 2. Soft vs Hard Blocks
- **Soft mode**: Show warning page with "Continue for 5 minutes" option
- **Hard mode**: No bypass (current behavior)
- Setting stored in user settings

### 3. Focus Mode
- Temporary global block (except allowlist)
- Duration: 25/50/90 minutes
- One-button toggle in dashboard/extension
- Blocks all domains not in allowlist

## Next Steps

1. Complete backend routes
2. Update extension blocking logic
3. Create soft block warning page
4. Add dashboard UI components
5. Test end-to-end


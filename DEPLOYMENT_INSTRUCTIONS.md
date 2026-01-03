# Deployment Instructions - Session Timeout Fix

## What Changed
This deployment includes a fix for the session timeout issue that was causing unexpected logouts. Users will now stay logged in for much longer periods with a better user experience.

## Key Changes Summary
- Session timeout: **7 days of inactivity** (was 30 minutes)
- Maximum session age: **15 days** (was 24 hours)  
- Keep-alive frequency: **Every 6 hours** (was 10 minutes)
- Automatic session maintenance every hour (was every 5 minutes)

## Files Modified
1. `src/lib/session-manager.ts` - Session timeout configuration
2. `src/routes/apis/auth-apis.ts` - Cookie expiration settings
3. `src/hooks/useSessionMonitor.ts` - Activity tracking frequency
4. `src/components/ProtectedRoute.tsx` - Activity tracker initialization

## Pre-Deployment Checklist

- [ ] All modified files build without errors
- [ ] No TypeScript compilation errors
- [ ] Activity tracker is properly imported in ProtectedRoute
- [ ] Session API endpoints are accessible
- [ ] Database has sessionSchema table

## Deployment Steps

### 1. Build the Project Locally
```bash
pnpm install
pnpm build
```

### 2. Test Locally
```bash
pnpm dev
# Test login/logout functionality
# Verify session cookie is created with 15-day expiration
```

### 3. Deploy to Vercel
```bash
# Commit your changes
git add .
git commit -m "fix: extend session timeout to 15 days with 7-day inactivity"

# Push to your repository (GitHub, GitLab, etc.)
git push origin main

# Vercel should auto-deploy, or manually deploy:
vercel --prod
```

### 4. Post-Deployment Testing

**In the deployed environment:**

1. **Test Login**
   - Log in to the application
   - Check browser DevTools → Application → Cookies
   - Verify `sessionId` cookie exists
   - Check the cookie expiration date (should be ~15 days from now)

2. **Test Activity Tracking**
   - Work in the application normally (click, type, scroll)
   - Open browser DevTools → Network tab
   - Filter for "keep-alive" requests
   - Every 6 hours of activity, you should see a POST request to `/api/session/keep-alive`
   - If no activity for 6 hours, no request will be made

3. **Test Session Persistence**
   - Log in
   - Close the browser completely
   - Reopen and navigate to your app
   - You should still be logged in (session persisted)

4. **Monitor Error Logs**
   - Check Vercel deployment logs for any session-related errors
   - Look for warnings about session cleanup
   - Verify no unexpected logouts in user feedback

## Rollback Plan

If you need to rollback to the previous configuration:

### Quick Rollback (5 minutes)
```bash
git revert <commit-hash>
git push origin main
# Vercel will auto-redeploy
```

### Manual Rollback
Revert the timeout values in `src/lib/session-manager.ts` to:
```typescript
const SESSION_TIMEOUT_MS = 30 * 60 * 1000;          // 30 minutes
const SESSION_MAX_AGE_MS = 24 * 60 * 60 * 1000;     // 24 hours
```

And in `src/routes/apis/auth-apis.ts`:
```typescript
maxAge: 86400,  // 24 hours
```

## Monitoring After Deployment

### What to Monitor
1. **Session-related errors** in your error tracking (Sentry, DataDog, etc.)
2. **Database growth** - `sessionSchema` table size
3. **User reports** of unexpected logouts
4. **API performance** - keep-alive endpoint response times

### Metrics to Track
- Number of active sessions
- Session expiration distribution
- Keep-alive success rate
- Logout frequency

## Database Cleanup (Optional)

If needed, manually clean up old sessions:
```sql
-- Delete sessions older than 15 days
DELETE FROM "sessionSchema" WHERE "expiresAt" < NOW() - INTERVAL '15 days';

-- View session statistics
SELECT 
  COUNT(*) as total_sessions,
  COUNT(*) FILTER (WHERE "expiresAt" > NOW()) as active_sessions,
  COUNT(*) FILTER (WHERE "expiresAt" < NOW()) as expired_sessions
FROM "sessionSchema";
```

## Troubleshooting

### Issue: Users still getting logged out
**Solution:**
1. Verify `useActivityTracker` hook is called in ProtectedRoute
2. Check browser console for JavaScript errors
3. Verify `/api/session/keep-alive` endpoint is working
4. Check that session table has records being updated

### Issue: High database usage
**Solution:**
1. Run the cleanup query above to remove old sessions
2. Verify cleanup interval is set to 1 hour in session-manager.ts
3. Consider increasing keep-alive interval (currently 6 hours)

### Issue: Sessions not persisting after browser restart
**Solution:**
1. Verify sessionSchema table has data
2. Check that httpOnly flag is set correctly
3. Ensure `credentials: 'include'` in API calls

## Performance Expectations

After this deployment:
- ✅ Fewer API calls (keep-alive every 6 hours vs 10 minutes)
- ✅ Lower database load (longer cleanup interval)
- ✅ Better Vercel serverless scaling
- ✅ Significantly improved user experience

## Support

For detailed configuration information, see: `SESSION_TIMEOUT_CONFIG.md`

For a quick summary of changes, see: `SESSION_TIMEOUT_FIX_SUMMARY.md`

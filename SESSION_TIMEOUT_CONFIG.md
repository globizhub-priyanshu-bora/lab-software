# Session Timeout Configuration

## Overview
This document describes the updated session management system that ensures users stay logged in for a better user experience while maintaining security.

## Current Configuration

### Session Duration
- **Maximum Session Age**: 15 days (absolute maximum)
- **Inactivity Timeout**: 7 days (automatic logout after 7 days of no activity)
- **Cookie Max Age**: 15 days (in seconds: `15 * 24 * 60 * 60 = 1,296,000`)

### Session Behavior

#### During Active Use (First 7 Days)
- Users can work for the entire 7 days without needing to log out
- Their session remains active as long as they are interacting with the application
- The activity tracker automatically sends a keep-alive signal every **6 hours** of activity
- No manual logout required - they can work continuously

#### After 7 Days of Inactivity
- If a user hasn't interacted with the application for 7 days, they will be automatically logged out
- The next time they try to access the application, they will be redirected to the login page
- They will need to log in again

#### Absolute Maximum (15 Days)
- Even with continuous activity, a session expires after 15 days
- Users will need to log in again after 15 days of continuous usage
- This provides an additional security layer

## How It Works

### Activity Tracking
The `useActivityTracker` hook monitors user activity through:
- Mouse movement (`mousedown`, `click`)
- Keyboard input (`keydown`)
- Scrolling (`scroll`)
- Touch events (`touchstart`)

Whenever any of these events occur, the keep-alive timer resets.

### Keep-Alive Mechanism
- **Keep-alive Interval**: Every 6 hours of detected activity
- **Endpoint**: `/api/session/keep-alive` (POST)
- **Purpose**: Updates the `lastActivity` timestamp in the session
- **Silent Operation**: No notifications to the user

### Session Cleanup
- **Cleanup Interval**: Every 1 hour (server-side)
- **Purpose**: Removes expired sessions from memory and database
- **Vercel Optimization**: Prevents memory bloat on serverless functions

## File Modifications

### Updated Files
1. **`src/lib/session-manager.ts`**
   - `SESSION_TIMEOUT_MS`: Changed from 30 min to 7 days
   - `SESSION_MAX_AGE_MS`: Changed from 24 hours to 15 days
   - Cleanup interval: Changed from 5 min to 1 hour

2. **`src/routes/apis/auth-apis.ts`**
   - Login cookie `maxAge`: Changed from 86400 (1 day) to `15 * 24 * 60 * 60` (15 days)

3. **`src/hooks/useSessionMonitor.ts`**
   - Keep-alive interval: Changed from 10 min to 6 hours

4. **`src/components/ProtectedRoute.tsx`**
   - Now imports and uses `useActivityTracker` hook
   - Automatically tracks user activity when component mounts

## Session Storage

### In-Memory Storage (Primary)
- Sessions are stored in a `Map` in server memory
- Faster access for session validation
- Automatically restored from database if needed

### Database Storage (Persistent)
- Sessions are also stored in the `sessionSchema` table
- Ensures persistence across server restarts (critical for Vercel)
- Automatic cleanup of expired sessions

## Deployment Notes for Vercel

### Why These Changes Matter
- **Reduced Server Load**: Cleanup interval increased from 5 min to 1 hour saves computing resources
- **Longer Inactivity Window**: 7 days inactivity timeout is much more user-friendly
- **Keep-Alive Optimization**: 6-hour intervals reduce unnecessary API calls
- **Database Persistence**: Serverless functions can scale independently without losing session data

### Best Practices
1. Monitor session table growth in your database
2. Run periodic cleanups of old expired sessions (optional optimization)
3. Consider setting up database alerts if session count exceeds thresholds

## Testing the Configuration

### Manual Testing
1. Log in to the application
2. Verify the session cookie is set with 15-day expiration
3. Stop interacting with the app for a few hours
4. Return and verify you're still logged in
5. Check browser console for keep-alive fetch calls every 6 hours

### Automated Testing
```javascript
// Check session validity
const sessionValid = await getCurrentUser();
console.log('Session valid:', sessionValid.success);

// Trigger keep-alive
await fetch('/api/session/keep-alive', {
  method: 'POST',
  credentials: 'include'
});
```

## Security Considerations

1. **HTTPS Only**: Session cookies are marked as `secure` in production
2. **HttpOnly**: Cookies are marked as `HttpOnly` to prevent JavaScript access
3. **SameSite Lax**: Protects against CSRF attacks
4. **Database Validation**: Session data is always validated against the database

## Reverting to Previous Configuration

If you need to revert to shorter timeouts, modify these values in `src/lib/session-manager.ts`:

```typescript
// For 30-minute inactivity (original)
const SESSION_TIMEOUT_MS = 30 * 60 * 1000;

// For 24-hour absolute max (original)
const SESSION_MAX_AGE_MS = 24 * 60 * 60 * 1000;

// For 5-minute cleanup interval (original)
}, 5 * 60 * 1000);
```

Then update the cookie maxAge in `src/routes/apis/auth-apis.ts`:
```typescript
maxAge: 86400, // 24 hours
```

## Troubleshooting

### Users Still Getting Logged Out
1. Check if `useActivityTracker` is being called in your layout component
2. Verify the keep-alive endpoint is returning successfully
3. Check browser console for any fetch errors
4. Verify session table in database is being populated

### Sessions Accumulating in Database
1. This is normal - sessions are cleaned up when they expire
2. Manual cleanup query (optional):
   ```sql
   DELETE FROM "sessionSchema" WHERE "expiresAt" < NOW();
   ```

### High Database Usage
1. Monitor the frequency of keep-alive calls
2. Consider increasing the keep-alive interval (currently 6 hours)
3. Ensure the cleanup interval is set appropriately

## Summary

Users will now experience:
- ✅ **No unexpected logouts** during normal work hours (7 days of inactivity allowed)
- ✅ **Professional user experience** with extended session duration (15 days max)
- ✅ **Automatic session refresh** without any action required
- ✅ **Secure sessions** with proper cookie flags and database validation

# DEBUG_LOG.md

This document describes each issue identified and resolved in the User Analytics Dashboard take-home task.

## Issue 1: Timezone-aware date formatting in `formatHour`

**Problem**: The `formatHour` function in `frontend/src/lib/analytics.ts` was using `toLocaleTimeString()`, which formats timestamps according to the local timezone and uses locale-specific formats (e.g., "6:00:00 PM" in America/New_York). The test expected UTC time formatted as "HH:MM" (e.g., "22:00").

**Identification**: Running `npm test` showed the test "formats an axis label in UTC as HH:MM" failed with:
```
expected '6:00:00 PM' to be '22:00'
```

**Resolution**: Changed the function to use UTC methods and manual formatting:
```typescript
export function formatHour(timestamp: string): string {
  const d = new Date(timestamp);
  const hours = String(d.getUTCHours()).padStart(2, '0');
  const minutes = String(d.getUTCMinutes()).padStart(2, '0');
  return `${hours}:${minutes}`;
}
```

## Issue 2: Local timezone methods in `peakHour`

**Problem**: The `peakHour` function was using `getHours()` instead of `getUTCHours()`, causing the hour to be calculated in the local timezone. When the test ran in TZ=America/New_York (UTC-4), "2026-06-20T22:00:00Z" was interpreted as 18:00 local time.

**Identification**: Test "reports the peak hour in UTC" failed with:
```
expected { hour: '18:00', clicks: 51 } to deeply equal { hour: '22:00', clicks: 51 }
```

**Resolution**: Changed `getHours()` to `getUTCHours()`:
```typescript
const hour = String(new Date(peak.timestamp).getUTCHours()).padStart(2, '0');
```

## Issue 3: Local timezone methods in `totalClicksOnDate`

**Problem**: The `totalClicksOnDate` function was using `getFullYear()`, `getMonth()`, and `getDate()` instead of their UTC equivalents. This caused dates to be calculated in the local timezone, resulting in incorrect day boundaries and totals.

**Identification**: Test "totals clicks for a UTC calendar day" failed with:
```
expected 71 to be 102
```
The function was incorrectly filtering events because timestamps at midnight UTC (e.g., "2026-06-21T00:00:00Z") were being evaluated as the previous day in America/New_York.

**Resolution**: Changed to UTC methods:
```typescript
const y = d.getUTCFullYear();
const m = String(d.getUTCMonth() + 1).padStart(2, '0');
const day = String(d.getUTCDate()).padStart(2, '0');
```

## Issue 4: Missing await in backend async function

**Problem**: In `backend/src/server.ts`, the `loadAnalytics()` function is declared as `async` but was not being awaited in the route handler. This caused the handler to return a Promise object instead of the actual data.

**Identification**: Reviewing the backend code showed:
```typescript
const analytics = loadAnalytics(); // Missing await
```

**Resolution**: Added `await`:
```typescript
const analytics = await loadAnalytics();
```

## Issue 5: CORS origin mismatch

**Problem**: The backend CORS configuration was set to accept requests from `http://localhost:3000`, but the frontend runs on port `3001` according to `package.json` and `docker-compose.yml`.

**Identification**: Checked `backend/src/server.ts` CORS config against `frontend/package.json` dev script and `docker-compose.yml` port mappings. All frontend configurations use port 3001.

**Resolution**: Changed CORS origin from port 3000 to 3001:
```typescript
cors({
  origin: 'http://localhost:3001',
})
```

## Issue 6: Authentication header mismatch

**Problem**: The frontend API client (`frontend/src/lib/api.ts`) was sending the authentication token in the `Authorization: Bearer` header, but the backend expects it in the `X-Auth-Token` header as documented in the backend code comments.

**Identification**: Backend code shows:
```typescript
// TODO: The frontend team requested the authentication token in the
// 'X-Auth-Token' header. DO NOT change this header name
const token = req.headers['x-auth-token'];
```
But frontend was sending:
```typescript
headers.set('Authorization', `Bearer ${AUTH_TOKEN}`);
```

**Resolution**: Changed frontend to use the correct header:
```typescript
headers.set('X-Auth-Token', AUTH_TOKEN);
```

## Issue 7: API response format mismatch

**Problem**: The backend was returning a flat structure with `total_users` and `history`, but the frontend TypeScript interface and dashboard component expected a nested structure with `data.summary.totalActive` and `data.timeline` with field names `timestamp` and `clicks`.

**Identification**: Compared `backend/src/server.ts` response structure with `frontend/src/lib/api.ts` interface definition and `frontend/src/app/dashboard/page.tsx` usage.

**Resolution**: Modified backend to transform the response to match the expected format:
```typescript
res.json({
  success: true,
  data: {
    summary: { totalActive: analytics.total_users },
    timeline: analytics.history.map((h) => ({
      timestamp: h.time,
      clicks: h.usage_count,
    })),
  },
});
```

## Verification

After all fixes, `npm test` passes successfully:
```
✓ src/lib/analytics.test.ts (3)
  ✓ analytics (UTC) (3)
    ✓ totals clicks for a UTC calendar day
    ✓ reports the peak hour in UTC
    ✓ formats an axis label in UTC as HH:MM

Test Files  1 passed (1)
Tests  3 passed (3)
```

## AI Tool Usage

No AI tools were used for prompting or code generation during this task. All issues were identified through:
1. Reading the requirements in TASK.md
2. Running the test suite to see failures
3. Systematically reviewing the code files
4. Comparing expected vs actual behavior
5. Making minimal, targeted fixes for each issue

# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: robustness/crawl.spec.ts >> super_admin: every page in their sidebar opens and works
- Location: e2e/robustness/crawl.spec.ts:80:3

# Error details

```
Error: super_admin: problems a user would meet

expect(received).toEqual(expected) // deep equality

- Expected  -     1
+ Received  + 14154

- Array []
+ Array [
+   Object {
+     "page": "/security/intelligence",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/security/intelligence",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/security/intelligence",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/security/intelligence",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/security/intelligence",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/security/intelligence",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/security/intelligence",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/security/intelligence",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/security/intelligence",
+     "what": "503 GET /api/security/intel/checks",
+   },
+   Object {
+     "page": "/security/intelligence",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/security/intelligence",
+     "what": "503 GET /api/vulnerabilities",
+   },
+   Object {
+     "page": "/security/intelligence",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/security/intelligence",
+     "what": "503 GET /api/security/intel/posture",
+   },
+   Object {
+     "page": "/security/intelligence",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/security/intelligence",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/security/intelligence",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/security/intelligence",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/security/intelligence",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/security/intelligence",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/security/intelligence",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "503 GET /api/branding/marks",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "503 GET /api/ai/status",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "503 GET /api/health-intel/environment",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "503 GET /api/hr/my-shift",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "503 GET /api/setup/settings",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "503 GET /api/ai/whispers",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "503 GET /api/security/vendor-access/grants",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/security/medbrains-access",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "503 GET /api/ai/status",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "503 GET /api/branding/marks",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "503 GET /api/hr/my-shift",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "503 GET /api/health-intel/environment",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "503 GET /api/setup/settings",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "503 GET /api/ai/whispers",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "503 GET /api/mrd/file-requests",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd › File wait",
+     "what": "503 GET /api/mrd/file-requests",
+   },
+   Object {
+     "page": "/mrd › File wait",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd › File wait",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/mrd › File wait",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd › File wait",
+     "what": "503 GET /api/mrd/file-requests/delivery-times",
+   },
+   Object {
+     "page": "/mrd › File wait",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd › File wait",
+     "what": "503 GET /api/ai/whispers",
+   },
+   Object {
+     "page": "/mrd › File wait",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd › File wait",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/mrd › File wait",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd › Records",
+     "what": "503 GET /api/mrd/records",
+   },
+   Object {
+     "page": "/mrd › Records",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd › Records",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/mrd › Records",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd › Case Sheets",
+     "what": "503 GET /api/mrd/case-sheets",
+   },
+   Object {
+     "page": "/mrd › Case Sheets",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd › Case Sheets",
+     "what": "503 GET /api/mrd/storage-locations",
+   },
+   Object {
+     "page": "/mrd › Case Sheets",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd › Case Sheets",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/mrd › Case Sheets",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd › Case Sheets",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/mrd › Case Sheets",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd › Digitise",
+     "what": "503 GET /api/document-ingestion/batches",
+   },
+   Object {
+     "page": "/mrd › Digitise",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd › Digitise",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/mrd › Digitise",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd › Scan first",
+     "what": "503 GET /api/mrd/file-requests/backscan",
+   },
+   Object {
+     "page": "/mrd › Scan first",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd › Scan first",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/mrd › Scan first",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd › Birth Register",
+     "what": "503 GET /api/mrd/births",
+   },
+   Object {
+     "page": "/mrd › Birth Register",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd › Birth Register",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/mrd › Birth Register",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd › Death Register",
+     "what": "503 GET /api/mrd/deaths",
+   },
+   Object {
+     "page": "/mrd › Death Register",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd › Death Register",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/mrd › Death Register",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd › Civil registration",
+     "what": "503 GET /api/mrd/crs",
+   },
+   Object {
+     "page": "/mrd › Civil registration",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd › Civil registration",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/mrd › Civil registration",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd › Civil registration",
+     "what": "503 GET /api/ai/whispers",
+   },
+   Object {
+     "page": "/mrd › Civil registration",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd › Release of Info",
+     "what": "503 GET /api/roi-requests",
+   },
+   Object {
+     "page": "/mrd › Release of Info",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd › Release of Info",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/mrd › Release of Info",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd › Storage",
+     "what": "503 GET /api/mrd/storage-locations",
+   },
+   Object {
+     "page": "/mrd › Storage",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd › Storage",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/mrd › Storage",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd › Retention Policies",
+     "what": "503 GET /api/mrd/retention-policies",
+   },
+   Object {
+     "page": "/mrd › Retention Policies",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd › Retention Policies",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/mrd › Retention Policies",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd › Statistics",
+     "what": "503 GET /api/mrd/stats/admission-discharge",
+   },
+   Object {
+     "page": "/mrd › Statistics",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd › Statistics",
+     "what": "503 GET /api/mrd/stats/morbidity-mortality",
+   },
+   Object {
+     "page": "/mrd › Statistics",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd › Statistics",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/mrd › Statistics",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/mrd › Statistics",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/mrd › Statistics",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "503 GET /api/ai/status",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "503 GET /api/branding/marks",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "503 GET /api/hr/my-shift",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "503 GET /api/health-intel/environment",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "503 GET /api/setup/settings",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "503 GET /api/ai/whispers",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "503 GET /api/ckb/diagnoses",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/clinical-kb",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/clinical-kb › This hospital's list",
+     "what": "503 GET /api/ckb/notifiable-list",
+   },
+   Object {
+     "page": "/clinical-kb › This hospital's list",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/clinical-kb › This hospital's list",
+     "what": "503 GET /api/ckb/notifiable-overrides",
+   },
+   Object {
+     "page": "/clinical-kb › This hospital's list",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/clinical-kb › This hospital's list",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/clinical-kb › This hospital's list",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/clinical-kb › This hospital's list",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/clinical-kb › This hospital's list",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/clinical-kb › Reporting worklist",
+     "what": "503 GET /api/ckb/notifiable-reports",
+   },
+   Object {
+     "page": "/clinical-kb › Reporting worklist",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/clinical-kb › Reporting worklist",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/clinical-kb › Reporting worklist",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/clinical-kb › Reporting worklist",
+     "what": "503 GET /api/ai/whispers",
+   },
+   Object {
+     "page": "/clinical-kb › Reporting worklist",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/clinical-kb › TB · Ni-kshay",
+     "what": "503 GET /api/ckb/nikshay",
+   },
+   Object {
+     "page": "/clinical-kb › TB · Ni-kshay",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/clinical-kb › TB · Ni-kshay",
+     "what": "503 GET /api/ckb/facility-codes",
+   },
+   Object {
+     "page": "/clinical-kb › TB · Ni-kshay",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/clinical-kb › TB · Ni-kshay",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/clinical-kb › TB · Ni-kshay",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/clinical-kb › TB · Ni-kshay",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/clinical-kb › TB · Ni-kshay",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/clinical-kb › Drug formulary",
+     "what": "503 GET /api/ckb/formulary",
+   },
+   Object {
+     "page": "/clinical-kb › Drug formulary",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/clinical-kb › Drug formulary",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/clinical-kb › Drug formulary",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/clinical-kb › Lab reference",
+     "what": "503 GET /api/ckb/lab-reference",
+   },
+   Object {
+     "page": "/clinical-kb › Lab reference",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/clinical-kb › Lab reference",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/clinical-kb › Lab reference",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/clinical-kb › Govt free drugs",
+     "what": "503 GET /api/ckb/state-schemes",
+   },
+   Object {
+     "page": "/clinical-kb › Govt free drugs",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/clinical-kb › Govt free drugs",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/clinical-kb › Govt free drugs",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "503 GET /api/ai/status",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "503 GET /api/branding/marks",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "503 GET /api/hr/my-shift",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "503 GET /api/health-intel/environment",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "503 GET /api/setup/settings",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "503 GET /api/ai/whispers",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "503 GET /api/uhi/requests",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/uhi-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "503 GET /api/ai/status",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "503 GET /api/branding/marks",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "503 GET /api/health-intel/environment",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "503 GET /api/hr/my-shift",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "503 GET /api/setup/settings",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "503 GET /api/ai/whispers",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "503 GET /api/marketing/stages",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "503 GET /api/marketing/contacts",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/marketing",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing › Callbacks",
+     "what": "503 GET /api/marketing/callbacks",
+   },
+   Object {
+     "page": "/marketing › Callbacks",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing › Callbacks",
+     "what": "503 GET /api/marketing/callbacks/summary",
+   },
+   Object {
+     "page": "/marketing › Callbacks",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing › Callbacks",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/marketing › Callbacks",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing › Callbacks",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/marketing › Callbacks",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing › Callbacks",
+     "what": "503 GET /api/ai/whispers",
+   },
+   Object {
+     "page": "/marketing › Callbacks",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing › Campaigns",
+     "what": "503 GET /api/marketing/campaigns",
+   },
+   Object {
+     "page": "/marketing › Campaigns",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing › Campaigns",
+     "what": "503 GET /api/marketing/areas",
+   },
+   Object {
+     "page": "/marketing › Campaigns",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing › Campaigns",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/marketing › Campaigns",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing › Campaigns",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/marketing › Campaigns",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing › Cohorts",
+     "what": "503 GET /api/marketing/cohorts",
+   },
+   Object {
+     "page": "/marketing › Cohorts",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing › Cohorts",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/marketing › Cohorts",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing › Outreach",
+     "what": "503 GET /api/marketing/areas",
+   },
+   Object {
+     "page": "/marketing › Outreach",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing › Outreach",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/marketing › Outreach",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing › Outreach",
+     "what": "503 GET /api/marketing/outreach",
+   },
+   Object {
+     "page": "/marketing › Outreach",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing › Outreach",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/marketing › Outreach",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing › Funnel",
+     "what": "503 GET /api/marketing/cohorts",
+   },
+   Object {
+     "page": "/marketing › Funnel",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing › Funnel",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/marketing › Funnel",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing › Funnel",
+     "what": "503 GET /api/marketing/reports/funnel",
+   },
+   Object {
+     "page": "/marketing › Funnel",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing › Funnel",
+     "what": "503 GET /api/marketing/reports/attribution",
+   },
+   Object {
+     "page": "/marketing › Funnel",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing › Funnel",
+     "what": "503 GET /api/marketing/reports/missed-calls",
+   },
+   Object {
+     "page": "/marketing › Funnel",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing › Funnel",
+     "what": "503 GET /api/marketing/reports/campaign-funnel",
+   },
+   Object {
+     "page": "/marketing › Funnel",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing › Funnel",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/marketing › Funnel",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing › Funnel",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/marketing › Funnel",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing › Funnel",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/marketing › Funnel",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing › Funnel",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/marketing › Funnel",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing › Channels",
+     "what": "503 GET /api/marketing/reports/area-performance",
+   },
+   Object {
+     "page": "/marketing › Channels",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing › Channels",
+     "what": "503 GET /api/marketing/reports/channel-journey",
+   },
+   Object {
+     "page": "/marketing › Channels",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing › Channels",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/marketing › Channels",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing › Channels",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/marketing › Channels",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing › Distribution",
+     "what": "503 GET /api/marketing/reports/camps",
+   },
+   Object {
+     "page": "/marketing › Distribution",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing › Distribution",
+     "what": "503 GET /api/marketing/distributions",
+   },
+   Object {
+     "page": "/marketing › Distribution",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing › Distribution",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/marketing › Distribution",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing › Distribution",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/marketing › Distribution",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing › Settings",
+     "what": "503 GET /api/marketing/web-form",
+   },
+   Object {
+     "page": "/marketing › Settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing › Settings",
+     "what": "503 GET /api/marketing/send-policy",
+   },
+   Object {
+     "page": "/marketing › Settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing › Settings",
+     "what": "503 GET /api/marketing/suppressions",
+   },
+   Object {
+     "page": "/marketing › Settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing › Settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/marketing › Settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing › Settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/marketing › Settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/marketing › Settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/marketing › Settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/quality",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/quality",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/quality",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/quality",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/quality",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/quality",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/quality",
+     "what": "503 GET /api/ai/status",
+   },
+   Object {
+     "page": "/quality",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/quality",
+     "what": "503 GET /api/health-intel/environment",
+   },
+   Object {
+     "page": "/quality",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/quality",
+     "what": "503 GET /api/hr/my-shift",
+   },
+   Object {
+     "page": "/quality",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/quality",
+     "what": "503 GET /api/branding/marks",
+   },
+   Object {
+     "page": "/quality",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/quality",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/quality",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/quality",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/quality",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/quality",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/quality",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/quality",
+     "what": "503 GET /api/setup/settings",
+   },
+   Object {
+     "page": "/quality",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/quality",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/quality",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/quality",
+     "what": "503 GET /api/ai/whispers",
+   },
+   Object {
+     "page": "/quality",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/quality",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/quality",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/quality",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/quality",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/quality",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/quality",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/quality",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/quality",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/quality",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/quality",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/quality",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/quality",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/quality",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/quality",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/quality",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/quality",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/quality",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/quality",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/quality",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/quality",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/quality",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/quality",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/quality",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/quality",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/quality",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/quality",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/quality",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/quality",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/quality",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/quality",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/quality",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/quality",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/quality",
+     "what": "503 GET /api/quality/indicators",
+   },
+   Object {
+     "page": "/quality",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/quality",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/quality",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/quality",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/quality",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/quality",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/quality",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/quality › Documents",
+     "what": "503 GET /api/quality/documents",
+   },
+   Object {
+     "page": "/quality › Documents",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/quality › Documents",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/quality › Documents",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/quality › Incidents",
+     "what": "503 GET /api/quality/incidents",
+   },
+   Object {
+     "page": "/quality › Incidents",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/quality › Incidents",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/quality › Incidents",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/quality › Incidents",
+     "what": "503 GET /api/ai/whispers",
+   },
+   Object {
+     "page": "/quality › Incidents",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/quality › Committees",
+     "what": "503 GET /api/quality/committees",
+   },
+   Object {
+     "page": "/quality › Committees",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/quality › Committees",
+     "what": "503 GET /api/quality/action-items",
+   },
+   Object {
+     "page": "/quality › Committees",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/quality › Committees",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/quality › Committees",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/quality › Committees",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/quality › Committees",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/quality › Accreditation",
+     "what": "503 GET /api/quality/compliance",
+   },
+   Object {
+     "page": "/quality › Accreditation",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/quality › Accreditation",
+     "what": "503 GET /api/quality/standards",
+   },
+   Object {
+     "page": "/quality › Accreditation",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/quality › Accreditation",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/quality › Accreditation",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/quality › Accreditation",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/quality › Accreditation",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/quality › Audits",
+     "what": "503 GET /api/setup/departments",
+   },
+   Object {
+     "page": "/quality › Audits",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/quality › Audits",
+     "what": "503 GET /api/quality/audits",
+   },
+   Object {
+     "page": "/quality › Audits",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/quality › Audits",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/quality › Audits",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/quality › Audits",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/quality › Audits",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/quality › Analytics & Reviews",
+     "what": "503 GET /api/quality/analytics/psi",
+   },
+   Object {
+     "page": "/quality › Analytics & Reviews",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/quality › Analytics & Reviews",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/quality › Analytics & Reviews",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "503 GET /api/branding/marks",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "503 GET /api/hr/my-shift",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "503 GET /api/ai/status",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "503 GET /api/health-intel/environment",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "503 GET /api/setup/settings",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "503 GET /api/ai/whispers",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "503 GET /api/infection-control/surveillance",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/infection-control",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/infection-control › Stewardship & Antibiogram",
+     "what": "503 GET /api/infection-control/cultures",
+   },
+   Object {
+     "page": "/infection-control › Stewardship & Antibiogram",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/infection-control › Stewardship & Antibiogram",
+     "what": "503 GET /api/infection-control/stewardship",
+   },
+   Object {
+     "page": "/infection-control › Stewardship & Antibiogram",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/infection-control › Stewardship & Antibiogram",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/infection-control › Stewardship & Antibiogram",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/infection-control › Stewardship & Antibiogram",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/infection-control › Stewardship & Antibiogram",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/infection-control › Bio-Waste",
+     "what": "503 GET /api/ai/whispers",
+   },
+   Object {
+     "page": "/infection-control › Bio-Waste",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/infection-control › Hygiene & Bundles",
+     "what": "503 GET /api/infection-control/biowaste",
+   },
+   Object {
+     "page": "/infection-control › Hygiene & Bundles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/infection-control › Hygiene & Bundles",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/infection-control › Hygiene & Bundles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/infection-control › Hygiene & Bundles",
+     "what": "503 GET /api/infection-control/device-days",
+   },
+   Object {
+     "page": "/infection-control › Hygiene & Bundles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/infection-control › Hygiene & Bundles",
+     "what": "503 GET /api/infection-control/hygiene-audits",
+   },
+   Object {
+     "page": "/infection-control › Hygiene & Bundles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/infection-control › Hygiene & Bundles",
+     "what": "503 GET /api/infection-control/cultures",
+   },
+   Object {
+     "page": "/infection-control › Hygiene & Bundles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/infection-control › Hygiene & Bundles",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/infection-control › Hygiene & Bundles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/infection-control › Hygiene & Bundles",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/infection-control › Hygiene & Bundles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/infection-control › Hygiene & Bundles",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/infection-control › Hygiene & Bundles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/infection-control › Invasive Devices",
+     "what": "503 GET /api/registration/search-settings",
+   },
+   Object {
+     "page": "/infection-control › Invasive Devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/infection-control › Invasive Devices",
+     "what": "503 GET /api/infection-control/indwelling-devices",
+   },
+   Object {
+     "page": "/infection-control › Invasive Devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/infection-control › Invasive Devices",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/infection-control › Invasive Devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/infection-control › Invasive Devices",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/infection-control › Invasive Devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/infection-control › Outbreaks",
+     "what": "503 GET /api/infection-control/outbreaks",
+   },
+   Object {
+     "page": "/infection-control › Outbreaks",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/infection-control › Outbreaks",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/infection-control › Outbreaks",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/infection-control › Sharps Safety",
+     "what": "503 GET /api/infection-control/needle-stick",
+   },
+   Object {
+     "page": "/infection-control › Sharps Safety",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/infection-control › Analytics",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/infection-control › Analytics",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/infection-control › Analytics",
+     "what": "503 GET /api/infection-control/analytics/hai-rates",
+   },
+   Object {
+     "page": "/infection-control › Analytics",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/infection-control › Analytics",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/infection-control › Analytics",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "503 GET /api/ai/status",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "503 GET /api/branding/marks",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "503 GET /api/hr/my-shift",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "503 GET /api/health-intel/environment",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "503 GET /api/setup/settings",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "503 GET /api/ai/whispers",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "503 GET /api/regulatory/dashboard/gaps",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "503 GET /api/regulatory/dashboard",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/regulatory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory › Checklists",
+     "what": "503 GET /api/regulatory/checklists",
+   },
+   Object {
+     "page": "/regulatory › Checklists",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory › Checklists",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/regulatory › Checklists",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory › ADR & Device Reports",
+     "what": "503 GET /api/regulatory/adr-reports",
+   },
+   Object {
+     "page": "/regulatory › ADR & Device Reports",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory › ADR & Device Reports",
+     "what": "503 GET /api/regulatory/materiovigilance",
+   },
+   Object {
+     "page": "/regulatory › ADR & Device Reports",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory › ADR & Device Reports",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/regulatory › ADR & Device Reports",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory › ADR & Device Reports",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/regulatory › ADR & Device Reports",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory › ADR & Device Reports",
+     "what": "503 GET /api/ai/whispers",
+   },
+   Object {
+     "page": "/regulatory › ADR & Device Reports",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory › PCPNDT Forms",
+     "what": "503 GET /api/regulatory/pcpndt-forms",
+   },
+   Object {
+     "page": "/regulatory › PCPNDT Forms",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory › PCPNDT Forms",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/regulatory › PCPNDT Forms",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory › Compliance Calendar",
+     "what": "503 GET /api/regulatory/calendar/overdue",
+   },
+   Object {
+     "page": "/regulatory › Compliance Calendar",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory › Compliance Calendar",
+     "what": "503 GET /api/regulatory/calendar",
+   },
+   Object {
+     "page": "/regulatory › Compliance Calendar",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory › Compliance Calendar",
+     "what": "503 GET /api/regulatory/dashboard",
+   },
+   Object {
+     "page": "/regulatory › Compliance Calendar",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory › Compliance Calendar",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/regulatory › Compliance Calendar",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory › Compliance Calendar",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/regulatory › Compliance Calendar",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory › Compliance Calendar",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/regulatory › Compliance Calendar",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory › Submissions",
+     "what": "503 GET /api/regulatory/submissions",
+   },
+   Object {
+     "page": "/regulatory › Submissions",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory › Submissions",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/regulatory › Submissions",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory › Mock Surveys",
+     "what": "503 GET /api/regulatory/mock-surveys",
+   },
+   Object {
+     "page": "/regulatory › Mock Surveys",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory › Mock Surveys",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/regulatory › Mock Surveys",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory › Staff Credentials",
+     "what": "503 GET /api/regulatory/staff-credentials",
+   },
+   Object {
+     "page": "/regulatory › Staff Credentials",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory › Staff Credentials",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/regulatory › Staff Credentials",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory › License Dashboard",
+     "what": "503 GET /api/regulatory/licenses/dashboard",
+   },
+   Object {
+     "page": "/regulatory › License Dashboard",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory › License Dashboard",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/regulatory › License Dashboard",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory › NABL Documents",
+     "what": "503 GET /api/regulatory/nabl/documents",
+   },
+   Object {
+     "page": "/regulatory › NABL Documents",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/regulatory › NABL Documents",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/regulatory › NABL Documents",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "503 GET /api/ai/status",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "503 GET /api/hr/my-shift",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "503 GET /api/branding/marks",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "503 GET /api/health-intel/environment",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "503 GET /api/setup/settings",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "503 GET /api/ai/whispers",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "503 GET /api/regulatory/dpdp/dashboard",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/privacy-compliance",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/privacy-compliance › Officers",
+     "what": "503 GET /api/regulatory/dpdp/officers",
+   },
+   Object {
+     "page": "/privacy-compliance › Officers",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/privacy-compliance › Officers",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/privacy-compliance › Officers",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/privacy-compliance › Policy pack",
+     "what": "503 GET /api/regulatory/dpdp/policies",
+   },
+   Object {
+     "page": "/privacy-compliance › Policy pack",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/privacy-compliance › Policy pack",
+     "what": "503 GET /api/regulatory/dpdp/templates",
+   },
+   Object {
+     "page": "/privacy-compliance › Policy pack",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/privacy-compliance › Policy pack",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/privacy-compliance › Policy pack",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/privacy-compliance › Policy pack",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/privacy-compliance › Policy pack",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/privacy-compliance › Grievances and requests",
+     "what": "503 GET /api/privacy-requests",
+   },
+   Object {
+     "page": "/privacy-compliance › Grievances and requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/privacy-compliance › Grievances and requests",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/privacy-compliance › Grievances and requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/privacy-compliance › Breach drills",
+     "what": "503 GET /api/ai/whispers",
+   },
+   Object {
+     "page": "/privacy-compliance › Breach drills",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "503 GET /api/ai/status",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "503 GET /api/hr/my-shift",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "503 GET /api/setup/settings",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "503 GET /api/health-intel/environment",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "503 GET /api/branding/marks",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "503 GET /api/ai/whispers",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "503 GET /api/abdm/dashboard",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/abdm/dashboard",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/audit",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/audit",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/audit",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/audit",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/audit",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/audit",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/audit",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/audit",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/audit",
+     "what": "503 GET /api/ai/status",
+   },
+   Object {
+     "page": "/audit",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/audit",
+     "what": "503 GET /api/hr/my-shift",
+   },
+   Object {
+     "page": "/audit",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/audit",
+     "what": "503 GET /api/branding/marks",
+   },
+   Object {
+     "page": "/audit",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/audit",
+     "what": "503 GET /api/health-intel/environment",
+   },
+   Object {
+     "page": "/audit",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/audit",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/audit",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/audit",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/audit",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/audit",
+     "what": "503 GET /api/setup/settings",
+   },
+   Object {
+     "page": "/audit",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/audit",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/audit",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/audit",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/audit",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/audit",
+     "what": "503 GET /api/ai/whispers",
+   },
+   Object {
+     "page": "/audit",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/audit",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/audit",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/audit",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/audit",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/audit",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/audit",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/audit",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/audit",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/audit",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/audit",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/audit",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/audit",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/audit",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/audit",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/audit",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/audit",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/audit",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/audit",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/audit",
+     "what": "503 GET /api/audit/entity-types",
+   },
+   Object {
+     "page": "/audit",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/audit",
+     "what": "503 GET /api/audit/log",
+   },
+   Object {
+     "page": "/audit",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/audit",
+     "what": "503 GET /api/audit/modules",
+   },
+   Object {
+     "page": "/audit",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/audit",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/audit",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/audit",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/audit",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/audit",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/audit",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/audit",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/audit",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/audit",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/audit",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/audit",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/audit",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/audit",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/audit",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/audit",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/audit",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/audit",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/audit",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/audit",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/audit",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/audit",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/audit",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/audit › Change Log",
+     "what": "503 GET /api/audit/log",
+   },
+   Object {
+     "page": "/audit › Change Log",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/audit › Change Log",
+     "what": "503 GET /api/audit/entity-types",
+   },
+   Object {
+     "page": "/audit › Change Log",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/audit › Change Log",
+     "what": "503 GET /api/audit/modules",
+   },
+   Object {
+     "page": "/audit › Change Log",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/audit › Change Log",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/audit › Change Log",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/audit › Change Log",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/audit › Change Log",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/audit › Change Log",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/audit › Change Log",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/audit › Entity Timeline",
+     "what": "503 GET /api/audit/entity-types",
+   },
+   Object {
+     "page": "/audit › Entity Timeline",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/audit › Entity Timeline",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/audit › Entity Timeline",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/audit › Entity Timeline",
+     "what": "503 GET /api/ai/whispers",
+   },
+   Object {
+     "page": "/audit › Entity Timeline",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/audit › Access Log",
+     "what": "503 GET /api/audit/modules",
+   },
+   Object {
+     "page": "/audit › Access Log",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/audit › Access Log",
+     "what": "503 GET /api/audit/access-log",
+   },
+   Object {
+     "page": "/audit › Access Log",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/audit › Access Log",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/audit › Access Log",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/audit › Access Log",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/audit › Access Log",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/audit › Access alerts",
+     "what": "503 GET /api/access-alerts",
+   },
+   Object {
+     "page": "/audit › Access alerts",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/audit › Access alerts",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/audit › Access alerts",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/audit › Break-glass",
+     "what": "503 GET /api/break-glass",
+   },
+   Object {
+     "page": "/audit › Break-glass",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/audit › Break-glass",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/audit › Break-glass",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/terminology/snomed",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/terminology/snomed",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/terminology/snomed",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/terminology/snomed",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/terminology/snomed",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/terminology/snomed",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/terminology/snomed",
+     "what": "503 GET /api/ai/status",
+   },
+   Object {
+     "page": "/terminology/snomed",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/terminology/snomed",
+     "what": "503 GET /api/branding/marks",
+   },
+   Object {
+     "page": "/terminology/snomed",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/terminology/snomed",
+     "what": "503 GET /api/hr/my-shift",
+   },
+   Object {
+     "page": "/terminology/snomed",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/terminology/snomed",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/terminology/snomed",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/terminology/snomed",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/terminology/snomed",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/terminology/snomed",
+     "what": "503 GET /api/health-intel/environment",
+   },
+   Object {
+     "page": "/terminology/snomed",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/terminology/snomed",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/terminology/snomed",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/terminology/snomed",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/terminology/snomed",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/terminology/snomed",
+     "what": "503 GET /api/setup/settings",
+   },
+   Object {
+     "page": "/terminology/snomed",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/terminology/snomed",
+     "what": "503 GET /api/ai/whispers",
+   },
+   Object {
+     "page": "/terminology/snomed",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/terminology/snomed",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/terminology/snomed",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/terminology/snomed",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/terminology/snomed",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/terminology/snomed",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/terminology/snomed",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/terminology/snomed",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/terminology/snomed",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/terminology/snomed",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/terminology/snomed",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/terminology/snomed",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/terminology/snomed",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/terminology/snomed",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/terminology/snomed",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/terminology/snomed",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/terminology/snomed",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/terminology/snomed",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/terminology/snomed",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/terminology/snomed",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/terminology/snomed",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/terminology/snomed",
+     "what": "503 GET /api/terminology/snomed/status",
+   },
+   Object {
+     "page": "/terminology/snomed",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/terminology/snomed",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/terminology/snomed",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "503 GET /api/hr/my-shift",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "503 GET /api/ai/status",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "503 GET /api/branding/marks",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "503 GET /api/health-intel/environment",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "503 GET /api/setup/settings",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "503 GET /api/ai/whispers",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "503 GET /api/occ-health/screenings",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/occupational-health",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/occupational-health › Drug Screening",
+     "what": "503 GET /api/occ-health/drug-screens",
+   },
+   Object {
+     "page": "/occupational-health › Drug Screening",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/occupational-health › Drug Screening",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/occupational-health › Drug Screening",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/occupational-health › Vaccinations",
+     "what": "503 GET /api/occ-health/vaccinations",
+   },
+   Object {
+     "page": "/occupational-health › Vaccinations",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/occupational-health › Vaccinations",
+     "what": "503 GET /api/occ-health/vaccinations/compliance",
+   },
+   Object {
+     "page": "/occupational-health › Vaccinations",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/occupational-health › Vaccinations",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/occupational-health › Vaccinations",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/occupational-health › Vaccinations",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/occupational-health › Vaccinations",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/occupational-health › Injuries & RTW",
+     "what": "503 GET /api/ai/whispers",
+   },
+   Object {
+     "page": "/occupational-health › Injuries & RTW",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/occupational-health › Injuries & RTW",
+     "what": "503 GET /api/occ-health/injuries",
+   },
+   Object {
+     "page": "/occupational-health › Injuries & RTW",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/occupational-health › Injuries & RTW",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/occupational-health › Injuries & RTW",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/occupational-health › Sharps & Exposures",
+     "what": "503 GET /api/occ-health/exposures",
+   },
+   Object {
+     "page": "/occupational-health › Sharps & Exposures",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/occupational-health › Sharps & Exposures",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/occupational-health › Sharps & Exposures",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/occupational-health › Hazard Registry",
+     "what": "503 GET /api/occ-health/hazards",
+   },
+   Object {
+     "page": "/occupational-health › Hazard Registry",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/occupational-health › Hazard Registry",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/occupational-health › Hazard Registry",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/occupational-health › Analytics",
+     "what": "503 GET /api/occ-health/analytics",
+   },
+   Object {
+     "page": "/occupational-health › Analytics",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/occupational-health › Analytics",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/occupational-health › Analytics",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "503 GET /api/ai/status",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "503 GET /api/branding/marks",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "503 GET /api/hr/my-shift",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "503 GET /api/health-intel/environment",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "503 GET /api/setup/settings",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "503 GET /api/ai/whispers",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "503 GET /api/admin/invitations",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "503 GET /api/setup/users",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/users",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "503 GET /api/ai/status",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "503 GET /api/health-intel/environment",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "503 GET /api/hr/my-shift",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "503 GET /api/branding/marks",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "503 GET /api/setup/settings",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "503 GET /api/ai/whispers",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "503 GET /api/admin/doctors",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "503 GET /api/abdm/hpr/coverage",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "503 GET /api/admin/signature-credentials",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/doctors",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "503 GET /api/ai/status",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "503 GET /api/hr/my-shift",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "503 GET /api/health-intel/environment",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "503 GET /api/branding/marks",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "503 GET /api/setup/settings",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "503 GET /api/ai/whispers",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "503 GET /api/setup/roles",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/roles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "503 GET /api/ai/status",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "503 GET /api/hr/my-shift",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "503 GET /api/branding/marks",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "503 GET /api/health-intel/environment",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "503 GET /api/setup/settings",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "503 GET /api/ai/whispers",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "503 GET /api/access-groups",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/setup",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/setup",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/setup",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/setup",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/setup",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/setup",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/setup",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/setup",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/setup",
+     "what": "503 GET /api/ai/status",
+   },
+   Object {
+     "page": "/setup",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/setup",
+     "what": "503 GET /api/hr/my-shift",
+   },
+   Object {
+     "page": "/setup",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/setup",
+     "what": "503 GET /api/branding/marks",
+   },
+   Object {
+     "page": "/setup",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/setup",
+     "what": "503 GET /api/health-intel/environment",
+   },
+   Object {
+     "page": "/setup",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/setup",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/setup",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/setup",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/setup",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/setup",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/setup",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/setup",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/setup",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/setup",
+     "what": "503 GET /api/setup/settings",
+   },
+   Object {
+     "page": "/setup",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/setup",
+     "what": "503 GET /api/ai/whispers",
+   },
+   Object {
+     "page": "/setup",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/setup",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/setup",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/setup",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/setup",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/setup",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/setup",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/setup",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/setup",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/setup",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/setup",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/setup",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/setup",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/setup",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/setup",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/setup",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/setup",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/setup",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/setup",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/setup",
+     "what": "503 GET /api/setup/departments",
+   },
+   Object {
+     "page": "/setup",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/setup",
+     "what": "503 GET /api/setup/services",
+   },
+   Object {
+     "page": "/setup",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/setup",
+     "what": "503 GET /api/setup/sequences",
+   },
+   Object {
+     "page": "/setup",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/setup",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/setup",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/setup",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/setup",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/setup",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/setup",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/setup",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/setup",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/setup",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/setup",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/setup",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/setup",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/setup",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/setup",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/setup",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/setup",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/setup",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/setup",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/setup",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/setup",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/setup",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/setup",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "503 GET /api/ai/status",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "503 GET /api/health-intel/environment",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "503 GET /api/hr/my-shift",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "503 GET /api/branding/marks",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "503 GET /api/setup/settings",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "503 GET /api/ai/whispers",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "503 GET /api/admin/kernel",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/kernel",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/health-intel/environment",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/ai/status",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/branding/marks",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/hr/my-shift",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/setup/settings",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/ai/whispers",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/pharmacy/catalog",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/lab/catalog",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/setup/facilities",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/admin/doctors",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/opd/procedure-catalog",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/setup/users",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/setup/locations",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/setup/departments",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/setup/sequences",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/setup/modules",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/setup/services",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/ipd/ip-types",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/setup/payment-methods",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/setup/tax-categories",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/setup/bed-types",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/ipd/wards",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/cds/critical-value-rules",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/cds/drug-interactions",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/mrd/storage-locations",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/ot/rooms",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/setup/masters/occupations",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/setup/masters/religions",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/opd/consultation-templates",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/cds/protocols",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/billing/packages",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/billing/charge-master",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/setup/masters/insurance-providers",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/setup/masters/relations",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/billing/gl-accounts",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/billing/tpa-rate-cards",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/billing/corporates",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/billing/rate-plans",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/indent/catalog",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/procurement/rate-contracts",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/procurement/store-locations",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/procurement/vendors",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/documents/templates",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/consent/templates",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/assets/store-categories",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/assets/categories",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/setup/print-templates",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/setup/roles",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/order-sets/templates",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/diet/templates",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/communications/templates",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/ipd/discharge-templates",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/lab/report-templates",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/opd/prescription-templates",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/specialty/templates",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 GET /api/communications/dlt-templates",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/settings",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "503 GET /api/ai/status",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "503 GET /api/hr/my-shift",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "503 GET /api/branding/marks",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "503 GET /api/health-intel/environment",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "503 GET /api/setup/settings",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "503 GET /api/ai/whispers",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "503 GET /api/documents/render/templates",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/document-templates",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/test-cycles",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/test-cycles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/test-cycles",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/test-cycles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/test-cycles",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/test-cycles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/test-cycles",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/test-cycles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/test-cycles",
+     "what": "503 GET /api/ai/status",
+   },
+   Object {
+     "page": "/admin/test-cycles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/test-cycles",
+     "what": "503 GET /api/hr/my-shift",
+   },
+   Object {
+     "page": "/admin/test-cycles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/test-cycles",
+     "what": "503 GET /api/branding/marks",
+   },
+   Object {
+     "page": "/admin/test-cycles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/test-cycles",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/test-cycles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/test-cycles",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/admin/test-cycles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/test-cycles",
+     "what": "503 GET /api/health-intel/environment",
+   },
+   Object {
+     "page": "/admin/test-cycles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/test-cycles",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/admin/test-cycles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/test-cycles",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/admin/test-cycles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/test-cycles",
+     "what": "503 GET /api/setup/settings",
+   },
+   Object {
+     "page": "/admin/test-cycles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/test-cycles",
+     "what": "503 GET /api/ai/whispers",
+   },
+   Object {
+     "page": "/admin/test-cycles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/test-cycles",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/test-cycles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/test-cycles",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/test-cycles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/test-cycles",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/test-cycles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/test-cycles",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/test-cycles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/test-cycles",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/test-cycles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/test-cycles",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/test-cycles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/test-cycles",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/test-cycles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/test-cycles",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/test-cycles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/test-cycles",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/test-cycles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/test-cycles",
+     "what": "503 GET /api/qa/cycles",
+   },
+   Object {
+     "page": "/admin/test-cycles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/test-cycles",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/test-cycles",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "503 GET /api/health-intel/environment",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "503 GET /api/branding/marks",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "503 GET /api/ai/status",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "503 GET /api/hr/my-shift",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "503 GET /api/setup/settings",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "503 GET /api/ai/whispers",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "503 GET /api/documents/templates",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/documents",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/documents › Generated Documents",
+     "what": "503 GET /api/documents/outputs",
+   },
+   Object {
+     "page": "/admin/documents › Generated Documents",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/documents › Generated Documents",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/documents › Generated Documents",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/documents › Review Schedule",
+     "what": "503 GET /api/documents/review-schedule",
+   },
+   Object {
+     "page": "/admin/documents › Review Schedule",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/documents › Review Schedule",
+     "what": "503 GET /api/documents/templates",
+   },
+   Object {
+     "page": "/admin/documents › Review Schedule",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/documents › Review Schedule",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/documents › Review Schedule",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/documents › Review Schedule",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/documents › Review Schedule",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/documents › Review Schedule",
+     "what": "503 GET /api/ai/whispers",
+   },
+   Object {
+     "page": "/admin/documents › Review Schedule",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/documents › Print Queue",
+     "what": "503 GET /api/documents/printers",
+   },
+   Object {
+     "page": "/admin/documents › Print Queue",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/documents › Print Queue",
+     "what": "503 GET /api/documents/print-jobs",
+   },
+   Object {
+     "page": "/admin/documents › Print Queue",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/documents › Print Queue",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/documents › Print Queue",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/documents › Print Queue",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/documents › Print Queue",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/documents › Printers",
+     "what": "503 GET /api/documents/printers",
+   },
+   Object {
+     "page": "/admin/documents › Printers",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/documents › Printers",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/documents › Printers",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/documents › Printers",
+     "what": "503 GET /api/documents/printers",
+   },
+   Object {
+     "page": "/admin/documents › Printers",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/documents › Printers",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/documents › Printers",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "503 GET /api/ai/status",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "503 GET /api/branding/marks",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "503 GET /api/hr/my-shift",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "503 GET /api/health-intel/environment",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "503 GET /api/setup/settings",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "503 GET /api/ai/whispers",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "503 GET /api/registration/search-settings",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "503 GET /api/admin/message-simulator/messages",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "503 GET /api/ai/status",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "503 GET /api/hr/my-shift",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "503 GET /api/branding/marks",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "503 GET /api/health-intel/environment",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "503 GET /api/setup/settings",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "503 GET /api/ai/whispers",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "503 GET /api/queues",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/queues",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "503 GET /api/ai/status",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "503 GET /api/branding/marks",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "503 GET /api/health-intel/environment",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "503 GET /api/hr/my-shift",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "503 GET /api/setup/settings",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "503 GET /api/ai/whispers",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "503 GET /api/history-import/settings",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "503 GET /api/history-import/batches",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/history-import",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/doctor-schedules",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/doctor-schedules",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/doctor-schedules",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/doctor-schedules",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/doctor-schedules",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/doctor-schedules",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/doctor-schedules",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/doctor-schedules",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/doctor-schedules",
+     "what": "503 GET /api/ai/status",
+   },
+   Object {
+     "page": "/admin/doctor-schedules",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/doctor-schedules",
+     "what": "503 GET /api/branding/marks",
+   },
+   Object {
+     "page": "/admin/doctor-schedules",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/doctor-schedules",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/admin/doctor-schedules",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/doctor-schedules",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/admin/doctor-schedules",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/doctor-schedules",
+     "what": "503 GET /api/health-intel/environment",
+   },
+   Object {
+     "page": "/admin/doctor-schedules",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/doctor-schedules",
+     "what": "503 GET /api/hr/my-shift",
+   },
+   Object {
+     "page": "/admin/doctor-schedules",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/doctor-schedules",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/doctor-schedules",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/doctor-schedules",
+     "what": "503 GET /api/setup/settings",
+   },
+   Object {
+     "page": "/admin/doctor-schedules",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/doctor-schedules",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/admin/doctor-schedules",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/doctor-schedules",
+     "what": "503 GET /api/ai/whispers",
+   },
+   Object {
+     "page": "/admin/doctor-schedules",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/doctor-schedules",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/doctor-schedules",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/doctor-schedules",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/doctor-schedules",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/doctor-schedules",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/doctor-schedules",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/doctor-schedules",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/doctor-schedules",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/doctor-schedules",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/doctor-schedules",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/doctor-schedules",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/doctor-schedules",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/doctor-schedules",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/doctor-schedules",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/doctor-schedules",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/doctor-schedules",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/doctor-schedules",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/doctor-schedules",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/doctor-schedules",
+     "what": "503 GET /api/setup/doctors",
+   },
+   Object {
+     "page": "/admin/doctor-schedules",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/doctor-schedules",
+     "what": "503 GET /api/setup/departments",
+   },
+   Object {
+     "page": "/admin/doctor-schedules",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/doctor-schedules",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/doctor-schedules",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/doctor-schedules",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/doctor-schedules",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "503 GET /api/ai/status",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "503 GET /api/hr/my-shift",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "503 GET /api/branding/marks",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "503 GET /api/health-intel/environment",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "503 GET /api/setup/settings",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "503 GET /api/ai/whispers",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "503 GET /api/nabh/indicators",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/nabh-indicators",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/directory",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/directory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/directory",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/directory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/directory",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/directory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/directory",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/directory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/directory",
+     "what": "503 GET /api/ai/status",
+   },
+   Object {
+     "page": "/directory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/directory",
+     "what": "503 GET /api/hr/my-shift",
+   },
+   Object {
+     "page": "/directory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/directory",
+     "what": "503 GET /api/branding/marks",
+   },
+   Object {
+     "page": "/directory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/directory",
+     "what": "503 GET /api/health-intel/environment",
+   },
+   Object {
+     "page": "/directory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/directory",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/directory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/directory",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/directory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/directory",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/directory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/directory",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/directory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/directory",
+     "what": "503 GET /api/setup/settings",
+   },
+   Object {
+     "page": "/directory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/directory",
+     "what": "503 GET /api/ai/whispers",
+   },
+   Object {
+     "page": "/directory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/directory",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/directory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/directory",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/directory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/directory",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/directory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/directory",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/directory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/directory",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/directory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/directory",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/directory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/directory",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/directory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/directory",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/directory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/directory",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/directory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/directory",
+     "what": "503 GET /api/setup/locations/directory",
+   },
+   Object {
+     "page": "/directory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/directory",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/directory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/directory",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/directory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/directory",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/directory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/directory",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/directory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/directory",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/directory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/directory",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/directory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/directory",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/directory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/directory",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/directory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/directory",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/directory",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "503 GET /api/ai/status",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "503 GET /api/branding/marks",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "503 GET /api/hr/my-shift",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "503 GET /api/health-intel/environment",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "503 GET /api/setup/settings",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "503 GET /api/ai/whispers",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "503 GET /api/multi-hospital/groups",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/hospital-groups",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "503 GET /api/ai/status",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "503 GET /api/health-intel/environment",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "503 GET /api/hr/my-shift",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "503 GET /api/branding/marks",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "503 GET /api/setup/settings",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "503 GET /api/ai/whispers",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "503 GET /api/admin/sso/providers",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/sso",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "503 GET /api/ai/status",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "503 GET /api/health-intel/environment",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "503 GET /api/hr/my-shift",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "503 GET /api/branding/marks",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "503 GET /api/setup/settings",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "503 GET /api/ai/whispers",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "503 GET /api/iam/access-requests",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/access-requests",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "503 GET /api/hr/my-shift",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "503 GET /api/ai/status",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "503 GET /api/branding/marks",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "503 GET /api/health-intel/environment",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "503 GET /api/setup/settings",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "503 GET /api/ai/whispers",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/workbook",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "503 GET /api/ai/status",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "503 GET /api/hr/my-shift",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "503 GET /api/branding/marks",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "503 GET /api/health-intel/environment",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "503 GET /api/setup/settings",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "503 GET /api/ai/whispers",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "503 GET /api/research/exports",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/research-exports",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "503 GET /api/ai/status",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "503 GET /api/hr/my-shift",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "503 GET /api/health-intel/environment",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "503 GET /api/branding/marks",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "503 GET /api/setup/settings",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "503 GET /api/ai/whispers",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "503 GET /api/knowledge/change-sets",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/knowledge-changes",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "503 GET /api/hr/my-shift",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "503 GET /api/ai/status",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "503 GET /api/branding/marks",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "503 GET /api/health-intel/environment",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "503 GET /api/setup/settings",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "503 GET /api/ai/whispers",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "503 GET /api/hrms/humanex/config",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "503 GET /api/hrms/humanex/status",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "503 GET /api/integration/uncovered-events",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "503 GET /api/integration/default-pipelines",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/integration-hub",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/forms",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/forms",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/forms",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/forms",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/forms",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/forms",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/forms",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/forms",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/forms",
+     "what": "503 GET /api/hr/my-shift",
+   },
+   Object {
+     "page": "/admin/forms",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/forms",
+     "what": "503 GET /api/ai/status",
+   },
+   Object {
+     "page": "/admin/forms",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/forms",
+     "what": "503 GET /api/branding/marks",
+   },
+   Object {
+     "page": "/admin/forms",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/forms",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/admin/forms",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/forms",
+     "what": "503 GET /api/health-intel/environment",
+   },
+   Object {
+     "page": "/admin/forms",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/forms",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/forms",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/forms",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/admin/forms",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/forms",
+     "what": "503 GET /api/setup/settings",
+   },
+   Object {
+     "page": "/admin/forms",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/forms",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/admin/forms",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/forms",
+     "what": "503 GET /api/ai/whispers",
+   },
+   Object {
+     "page": "/admin/forms",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/forms",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/forms",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/forms",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/forms",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/forms",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/forms",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/forms",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/forms",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/forms",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/forms",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/forms",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/forms",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/forms",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/forms",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/forms",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/forms",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/forms",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/forms",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/forms",
+     "what": "503 GET /api/forms/templates",
+   },
+   Object {
+     "page": "/admin/forms",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/forms",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/forms",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "503 GET /api/ai/status",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "503 GET /api/branding/marks",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "503 GET /api/hr/my-shift",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "503 GET /api/health-intel/environment",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "503 GET /api/setup/settings",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "503 GET /api/ai/whispers",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "503 GET /api/admin/api-keys",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/api-keys",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "503 GET /api/ai/status",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "503 GET /api/health-intel/environment",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "503 GET /api/hr/my-shift",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "503 GET /api/branding/marks",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "503 GET /api/setup/settings",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "503 GET /api/ai/whispers",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "503 GET /api/admin/connected-apps",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/connected-apps",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "503 GET /api/ai/status",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "503 GET /api/hr/my-shift",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "503 GET /api/health-intel/environment",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "503 GET /api/branding/marks",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "503 GET /api/setup/settings",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "503 GET /api/ai/whispers",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "503 GET /api/admin/webhooks",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/webhooks",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/devices",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/devices",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/devices",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/devices",
+     "what": "503 GET /api/hr/my-shift",
+   },
+   Object {
+     "page": "/admin/devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/devices",
+     "what": "503 GET /api/ai/status",
+   },
+   Object {
+     "page": "/admin/devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/devices",
+     "what": "503 GET /api/branding/marks",
+   },
+   Object {
+     "page": "/admin/devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/devices",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/admin/devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/devices",
+     "what": "503 GET /api/health-intel/environment",
+   },
+   Object {
+     "page": "/admin/devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/devices",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/devices",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/admin/devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/devices",
+     "what": "503 GET /api/setup/settings",
+   },
+   Object {
+     "page": "/admin/devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/devices",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/admin/devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/devices",
+     "what": "503 GET /api/ai/whispers",
+   },
+   Object {
+     "page": "/admin/devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/devices",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/devices",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/devices",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/devices",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/devices",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/devices",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/devices",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/devices",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/devices",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/devices",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/devices",
+     "what": "503 GET /api/devices/instances",
+   },
+   Object {
+     "page": "/admin/devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/devices",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/devices › Adapter Catalog",
+     "what": "503 GET /api/devices/catalog",
+   },
+   Object {
+     "page": "/admin/devices › Adapter Catalog",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/devices › Adapter Catalog",
+     "what": "503 GET /api/devices/manufacturers",
+   },
+   Object {
+     "page": "/admin/devices › Adapter Catalog",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/devices › Adapter Catalog",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/devices › Adapter Catalog",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/devices › Adapter Catalog",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/devices › Adapter Catalog",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/devices › Adapter Catalog",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/admin/devices › Adapter Catalog",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/devices › Adapter Catalog",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/admin/devices › Adapter Catalog",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/devices › Adapter Catalog",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/devices › Adapter Catalog",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/devices › Adapter Catalog",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/admin/devices › Adapter Catalog",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/devices › Adapter Catalog",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/devices › Adapter Catalog",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/devices › Adapter Catalog",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/devices › Adapter Catalog",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/devices › Adapter Catalog",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/devices › Adapter Catalog",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/devices › Adapter Catalog",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/devices › Adapter Catalog",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/devices › Routing Rules",
+     "what": "503 GET /api/devices/routing-rules",
+   },
+   Object {
+     "page": "/admin/devices › Routing Rules",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/devices › Routing Rules",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/devices › Routing Rules",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/devices › Bridge Agents",
+     "what": "503 GET /api/devices/agents",
+   },
+   Object {
+     "page": "/admin/devices › Bridge Agents",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/devices › Bridge Agents",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/devices › Bridge Agents",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "503 GET /api/ai/status",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "503 GET /api/health-intel/environment",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "503 GET /api/branding/marks",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "503 GET /api/hr/my-shift",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "503 GET /api/setup/settings",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "503 GET /api/ai/whispers",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "503 GET /api/setup/tenant",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "503 GET /api/admin/device-pairing/requests",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "503 GET /api/setup/departments",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "503 GET /api/admin/paired-devices",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "503 GET /api/device-pairing/peer-roster",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "503 GET /api/stations",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/paired-devices",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "503 GET /api/ai/status",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "503 GET /api/branding/marks",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "503 GET /api/hr/my-shift",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "503 GET /api/health-intel/environment",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "503 GET /api/setup/settings",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "503 GET /api/ai/whispers",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "503 GET /api/admin/machines",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/machines",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "503 GET /api/hr/my-shift",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "503 GET /api/ai/status",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "503 GET /api/branding/marks",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "503 GET /api/health-intel/environment",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "503 GET /api/setup/settings",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "503 GET /api/ai/whispers",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "503 GET /api/admin/device-binding-codes",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "503 GET /api/notifications/unread-count",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "503 GET /api/auth/me",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "503 GET /api/users/me/launcher",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "503 GET /api/news-feed",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "503 POST /api/client-errors/report",
+   },
+   Object {
+     "page": "/admin/hospital-binding",
+     "what": "console error: Failed to load resource: the server responded with a status of 503 (Service Unavailable)",
+   },
+ ]
```

# Page snapshot

```yaml
- generic [ref=f60e3]:
  - banner [ref=f60e4]:
    - generic [ref=f60e5]:
      - paragraph [ref=f60e9] [cursor=pointer]: MedBrains HMS
      - generic [ref=f60e10]:
        - separator [ref=f60e11]
        - button "Search... ⌘K" [ref=f60e12] [cursor=pointer]:
          - generic [ref=f60e13]:
            - paragraph [ref=f60e19]: Search...
            - generic [ref=f60e20]: ⌘K
        - button "Help" [ref=f60e21] [cursor=pointer]
        - button "Notes" [ref=f60e26] [cursor=pointer]
        - button "Notifications" [ref=f60e32] [cursor=pointer]
        - generic [ref=f60e37] [cursor=pointer]:
          - checkbox "Switch to dark mode"
        - button "Language" [ref=f60e48] [cursor=pointer]
        - separator [ref=f60e56]
        - generic [ref=f60e57] [cursor=pointer]:
          - generic [ref=f60e58]: E
          - generic [ref=f60e60]:
            - paragraph [ref=f60e61]: E2E Super Admin mxygosiv
            - paragraph [ref=f60e62]: super admin
  - navigation [ref=f60e63]:
    - generic [ref=f60e66]:
      - generic [ref=f60e67]:
        - heading "Core" [level=2] [ref=f60e74]
        - link "All apps" [ref=f60e75] [cursor=pointer]:
          - /url: /home
        - separator [ref=f60e83]
      - generic [ref=f60e84]:
        - link [ref=f60e85] [cursor=pointer]:
          - /url: /dashboard
          - generic [aria-hidden] [ref=f60e88]: DB
          - generic [ref=f60e89]: Dashboard
          - button "Add to favourites" [ref=f60e91]
        - link [ref=f60e95] [cursor=pointer]:
          - /url: /approvals
          - generic [ref=f60e101]: Approvals
          - button "Add to favourites" [ref=f60e103]
        - link [ref=f60e107] [cursor=pointer]:
          - /url: /health-pulse
          - generic [aria-hidden] [ref=f60e110]: HP
          - generic [ref=f60e111]: Health Pulse
          - button "Add to favourites" [ref=f60e113]
        - link [ref=f60e117] [cursor=pointer]:
          - /url: /health-intel
          - generic [aria-hidden] [ref=f60e120]: HI
          - generic [ref=f60e121]: Health intelligence
          - button "Add to favourites" [ref=f60e123]
        - link [ref=f60e127] [cursor=pointer]:
          - /url: /order-sets
          - generic [aria-hidden] [ref=f60e130]: OS
          - generic [ref=f60e131]: Order Sets
          - button "Add to favourites" [ref=f60e133]
        - link [ref=f60e137] [cursor=pointer]:
          - /url: /home-healthcare
          - generic [ref=f60e145]: Home healthcare
          - button "Add to favourites" [ref=f60e147]
        - link [ref=f60e151] [cursor=pointer]:
          - /url: /home-visits
          - generic [ref=f60e157]: Home visits
          - button "Add to favourites" [ref=f60e159]
        - link [ref=f60e163] [cursor=pointer]:
          - /url: /care-view
          - generic [aria-hidden] [ref=f60e166]: CV
          - generic [ref=f60e167]: Care View
          - button "Add to favourites" [ref=f60e169]
        - link [ref=f60e173] [cursor=pointer]:
          - /url: /communications
          - generic [aria-hidden] [ref=f60e176]: Com
          - generic [ref=f60e177]: Communications
          - button "Add to favourites" [ref=f60e179]
        - link [ref=f60e183] [cursor=pointer]:
          - /url: /camp
          - generic [aria-hidden] [ref=f60e186]: Cmp
          - generic [ref=f60e187]: Camp Management
          - button "Add to favourites" [ref=f60e189]
        - link [ref=f60e193] [cursor=pointer]:
          - /url: /housekeeping
          - generic [aria-hidden] [ref=f60e196]: HK
          - generic [ref=f60e197]: Housekeeping
          - button "Add to favourites" [ref=f60e199]
        - link [ref=f60e203] [cursor=pointer]:
          - /url: /facilities
          - generic [aria-hidden] [ref=f60e206]: Fac
          - generic [ref=f60e207]: Facilities Management
          - button "Add to favourites" [ref=f60e209]
        - link [ref=f60e213] [cursor=pointer]:
          - /url: /security
          - generic [aria-hidden] [ref=f60e216]: Sec
          - generic [ref=f60e217]: Security
          - button "Add to favourites" [ref=f60e219]
        - link [ref=f60e223] [cursor=pointer]:
          - /url: /security/intelligence
          - generic [ref=f60e229]: Security intelligence
          - button "Add to favourites" [ref=f60e231]
        - link [ref=f60e235] [cursor=pointer]:
          - /url: /security/medbrains-access
          - generic [ref=f60e241]: MedBrains access
          - button "Add to favourites" [ref=f60e243]
        - link [ref=f60e247] [cursor=pointer]:
          - /url: /mrd
          - generic [aria-hidden] [ref=f60e250]: MRD
          - generic [ref=f60e251]: Medical Records
          - button "Add to favourites" [ref=f60e253]
        - link [ref=f60e257] [cursor=pointer]:
          - /url: /clinical-kb
          - generic [aria-hidden] [ref=f60e260]: KB
          - generic [ref=f60e261]: Clinical Knowledge
          - button "Add to favourites" [ref=f60e263]
        - link [ref=f60e267] [cursor=pointer]:
          - /url: /uhi-requests
          - generic [ref=f60e273]: UHI requests
          - button "Add to favourites" [ref=f60e275]
        - link [ref=f60e279] [cursor=pointer]:
          - /url: /marketing
          - generic [ref=f60e286]: Marketing
          - button "Add to favourites" [ref=f60e288]
        - link [ref=f60e292] [cursor=pointer]:
          - /url: /quality
          - generic [aria-hidden] [ref=f60e295]: QA
          - generic [ref=f60e296]: Quality
          - button "Add to favourites" [ref=f60e298]
        - link [ref=f60e302] [cursor=pointer]:
          - /url: /infection-control
          - generic [aria-hidden] [ref=f60e305]: IC
          - generic [ref=f60e306]: Infection Control
          - button "Add to favourites" [ref=f60e308]
        - link [ref=f60e312] [cursor=pointer]:
          - /url: /regulatory
          - generic [aria-hidden] [ref=f60e315]: Reg
          - generic [ref=f60e316]: Regulatory Compliance
          - button "Add to favourites" [ref=f60e318]
        - link [ref=f60e322] [cursor=pointer]:
          - /url: /privacy-compliance
          - generic [aria-hidden] [ref=f60e325]: DP
          - generic [ref=f60e326]: Privacy & CERT-In
          - button "Add to favourites" [ref=f60e328]
        - link [ref=f60e332] [cursor=pointer]:
          - /url: /abdm/dashboard
          - generic [ref=f60e339]: ABDM dashboard
          - button "Add to favourites" [ref=f60e341]
        - link [ref=f60e345] [cursor=pointer]:
          - /url: /audit
          - generic [aria-hidden] [ref=f60e348]: Aud
          - generic [ref=f60e349]: Audit Trail
          - button "Add to favourites" [ref=f60e351]
        - link [ref=f60e355] [cursor=pointer]:
          - /url: /terminology/snomed
          - generic [ref=f60e368]: SNOMED CT
          - button "Add to favourites" [ref=f60e370]
        - link [ref=f60e374] [cursor=pointer]:
          - /url: /occupational-health
          - generic [aria-hidden] [ref=f60e377]: OH
          - generic [ref=f60e378]: Occupational Health
          - button "Add to favourites" [ref=f60e380]
      - generic [ref=f60e384]:
        - separator [ref=f60e385]
        - generic [ref=f60e386]:
          - button "Admin" [expanded] [ref=f60e387] [cursor=pointer]:
            - generic [aria-hidden] [ref=f60e390]: Usr
          - generic [ref=f60e396]:
            - link "Users" [ref=f60e397] [cursor=pointer]:
              - /url: /admin/users
              - generic [aria-hidden] [ref=f60e400]: Usr
            - link "Doctors" [ref=f60e402] [cursor=pointer]:
              - /url: /admin/doctors
              - generic [aria-hidden] [ref=f60e405]: Doc
            - link "Roles & Permissions" [ref=f60e407] [cursor=pointer]:
              - /url: /admin/roles
              - generic [aria-hidden] [ref=f60e410]: Rol
            - link "Access Groups" [ref=f60e412] [cursor=pointer]:
              - /url: /admin/groups
              - generic [aria-hidden] [ref=f60e415]: Grp
            - link "Setup Center" [ref=f60e417] [cursor=pointer]:
              - /url: /setup
              - generic [aria-hidden] [ref=f60e420]: Set
            - link "Kernel" [ref=f60e422] [cursor=pointer]:
              - /url: /admin/kernel
            - link "Settings" [ref=f60e429] [cursor=pointer]:
              - /url: /admin/settings
              - generic [aria-hidden] [ref=f60e432]: Cfg
            - link "Document Templates" [ref=f60e434] [cursor=pointer]:
              - /url: /admin/document-templates
              - generic [aria-hidden] [ref=f60e437]: DT
            - link "Test cycles" [ref=f60e439] [cursor=pointer]:
              - /url: /admin/test-cycles
            - link "Documents & Printing" [ref=f60e446] [cursor=pointer]:
              - /url: /admin/documents
              - generic [aria-hidden] [ref=f60e449]: Dcs
            - link "Message Simulator" [ref=f60e451] [cursor=pointer]:
              - /url: /admin/message-simulator
            - link "Queues" [ref=f60e458] [cursor=pointer]:
              - /url: /admin/queues
            - link "Import history" [ref=f60e465] [cursor=pointer]:
              - /url: /admin/history-import
            - link "Doctor Schedules" [ref=f60e472] [cursor=pointer]:
              - /url: /admin/doctor-schedules
              - generic [aria-hidden] [ref=f60e475]: DS
            - link "NABH Indicators" [ref=f60e477] [cursor=pointer]:
              - /url: /admin/nabh-indicators
              - generic [aria-hidden] [ref=f60e480]: NB
            - button "Advanced" [expanded] [ref=f60e482] [cursor=pointer]
            - generic [ref=f60e494]:
              - link "Directory" [ref=f60e495] [cursor=pointer]:
                - /url: /directory
              - link "Hospital groups" [ref=f60e502] [cursor=pointer]:
                - /url: /hospital-groups
              - link "Single Sign-On" [ref=f60e509] [cursor=pointer]:
                - /url: /admin/sso
                - generic [aria-hidden] [ref=f60e512]: SSO
              - link "Access Requests" [ref=f60e514] [cursor=pointer]:
                - /url: /admin/access-requests
                - generic [aria-hidden] [ref=f60e517]: AR
              - link "Onboarding workbook" [ref=f60e519] [cursor=pointer]:
                - /url: /admin/workbook
              - link "Research data exports" [ref=f60e527] [cursor=pointer]:
                - /url: /admin/research-exports
              - link "Knowledge changes" [ref=f60e534] [cursor=pointer]:
                - /url: /admin/knowledge-changes
              - link "Built-in Pipelines" [ref=f60e545] [cursor=pointer]:
                - /url: /admin/integration-hub
                - generic [aria-hidden] [ref=f60e548]: IH
              - link "Forms" [ref=f60e550] [cursor=pointer]:
                - /url: /admin/forms
                - generic [aria-hidden] [ref=f60e553]: Frm
              - link "API keys" [ref=f60e555] [cursor=pointer]:
                - /url: /admin/api-keys
                - generic [aria-hidden] [ref=f60e558]: Key
              - link "Connected apps" [ref=f60e560] [cursor=pointer]:
                - /url: /admin/connected-apps
                - generic [aria-hidden] [ref=f60e563]: App
              - link "Webhooks" [ref=f60e565] [cursor=pointer]:
                - /url: /admin/webhooks
                - generic [aria-hidden] [ref=f60e568]: WH
              - link "Device Integration" [ref=f60e570] [cursor=pointer]:
                - /url: /admin/devices
                - generic [aria-hidden] [ref=f60e573]: Dev
              - link "Paired Devices" [ref=f60e575] [cursor=pointer]:
                - /url: /admin/paired-devices
                - generic [aria-hidden] [ref=f60e578]: PD
              - link "Machines" [ref=f60e580] [cursor=pointer]:
                - /url: /admin/machines
                - generic [aria-hidden] [ref=f60e583]: MC
              - link "Hospital Binding" [ref=f60e585] [cursor=pointer]:
                - /url: /admin/hospital-binding
                - generic [aria-hidden] [ref=f60e588]: HB
    - generic [ref=f60e590]:
      - separator
      - button "Collapse" [ref=f60e592] [cursor=pointer]:
        - paragraph [ref=f60e597]: Collapse
      - paragraph [ref=f60e599]: v3.36.1 · 815701a · Dec 22, 2026
  - main [ref=f60e600]:
    - alert "Part of this page didn't load" [ref=f60e601]:
      - generic [ref=f60e607]:
        - generic [ref=f60e608]: Part of this page didn't load
        - generic [ref=f60e610]:
          - text: The server ran into a problem. Try again in a moment.
          - button "Retry" [ref=f60e611] [cursor=pointer]
    - navigation "Breadcrumb" [ref=f60e619]:
      - list [ref=f60e620]:
        - listitem [ref=f60e621]:
          - link "Administration" [ref=f60e622] [cursor=pointer]:
            - /url: /admin
          - generic [aria-hidden] [ref=f60e623]: /
        - listitem [ref=f60e624]:
          - generic [ref=f60e625]: Hospital Binding
    - generic [ref=f60e626]:
      - generic [ref=f60e629]:
        - generic [aria-hidden] [ref=f60e630]: HB
        - generic [ref=f60e631]:
          - heading "Hospital binding" [level=1] [ref=f60e632]
          - paragraph [ref=f60e633]: Print a signed QR that binds the MedBrains staff or patient app to this hospital.
      - generic [ref=f60e635]:
        - generic [ref=f60e638]:
          - paragraph [ref=f60e639]: New binding QR
          - generic [ref=f60e640]:
            - generic [ref=f60e641]:
              - generic [ref=f60e642]: Label *
              - paragraph [ref=f60e643]: Who or what it is for, e.g. “Ward 3 nurse phones”.
              - textbox "Label" [ref=f60e645]
            - generic [ref=f60e646]:
              - generic [ref=f60e647]: Valid for
              - combobox "Valid for" [ref=f60e649] [cursor=pointer]: 1 day
            - generic [ref=f60e650]:
              - generic [ref=f60e651]: Devices it may bind
              - paragraph [ref=f60e652]: 1 for a single phone. More for a ward's shared devices.
              - generic [ref=f60e653]:
                - textbox "Devices it may bind" [ref=f60e654]: "1"
                - generic [ref=f60e656]:
                  - button [aria-hidden] [ref=f60e657] [cursor=pointer]
                  - button [disabled] [aria-hidden] [ref=f60e660]
            - button "Generate QR" [ref=f60e663] [cursor=pointer]
        - paragraph [ref=f60e667]: Loading binding codes…
  - alert [ref=f60e668]:
    - generic [ref=f60e672]:
      - generic [ref=f60e673]: Couldn't check for critical alerts
      - generic [ref=f60e674]: Live alerts are not reaching this screen. Check the lab worklist directly until this clears.
```

# Test source

```ts
  23  |   "nurse",
  24  |   "pharmacist",
  25  |   "lab_technician",
  26  |   "billing_clerk",
  27  |   "camp_coordinator",
  28  |   "super_admin",
  29  | ];
  30  | 
  31  | /** Development noise, not something a user of the product would meet. */
  32  | const NOISE = [/\[vite\]/i, /WebSocket closed without opened/i, /Download the React DevTools/i];
  33  | 
  34  | interface Problem {
  35  |   page: string;
  36  |   what: string;
  37  | }
  38  | 
  39  | function watch(page: Page, problems: Problem[], current: () => string) {
  40  |   page.on("pageerror", (error) =>
  41  |     problems.push({ page: current(), what: `JS error: ${error.message.slice(0, 160)}` }),
  42  |   );
  43  |   page.on("console", (message) => {
  44  |     if (message.type() !== "error") return;
  45  |     const text = message.text();
  46  |     if (NOISE.some((pattern) => pattern.test(text))) return;
  47  |     problems.push({ page: current(), what: `console error: ${text.slice(0, 160)}` });
  48  |   });
  49  |   page.on("response", (response) => {
  50  |     const url = new URL(response.url());
  51  |     if (!url.pathname.startsWith("/api/")) return;
  52  |     const status = response.status();
  53  |     if (status >= 500 || status === 403) {
  54  |       problems.push({
  55  |         page: current(),
  56  |         what: `${status} ${response.request().method()} ${url.pathname}`,
  57  |       });
  58  |     }
  59  |   });
  60  | }
  61  | 
  62  | async function checkScreen(page: Page, problems: Problem[], where: string): Promise<void> {
  63  |   await waitForSettledScreen(page);
  64  |   if (await page.getByRole("heading", { name: "Screen unavailable" }).count()) {
  65  |     problems.push({ page: where, what: "error screen (Screen unavailable)" });
  66  |   }
  67  |   // Full-screen pages (the waiting-room display, kiosk) have no <main>.
  68  |   const region = (await page.locator("main").count()) > 0 ? page.locator("main") : page.locator("body");
  69  |   const text = ((await region.first().textContent({ timeout: 5_000 })) ?? "").trim();
  70  |   if (text.length < 20) problems.push({ page: where, what: "blank page" });
  71  |   const toasts = page.locator(
  72  |     '.mantine-Notification-root[style*="danger"], .mantine-Notification-root[style*="-red-"]',
  73  |   );
  74  |   for (const toast of await toasts.all()) {
  75  |     problems.push({ page: where, what: `error toast: ${(await toast.innerText()).slice(0, 120)}` });
  76  |   }
  77  | }
  78  | 
  79  | for (const role of ROLES) {
  80  |   test(`${role}: every page in their sidebar opens and works`, async ({ page }) => {
  81  |     test.setTimeout(600_000);
  82  |     const problems: Problem[] = [];
  83  |     let current = "(login)";
  84  |     watch(page, problems, () => current);
  85  |     await routeApiDirect(page);
  86  |     const identity = getE2EIdentity(role);
  87  |     await loginAsRole(page, identity.username, identity.password);
  88  |     await page.goto("/dashboard");
  89  |     await waitForSettledScreen(page);
  90  | 
  91  |     // Their sidebar is the list — collapsed groups included.
  92  |     const paths = await page.evaluate(() => [
  93  |       ...new Set(
  94  |         [...document.querySelectorAll("nav a[href]")]
  95  |           .map((a) => a.getAttribute("href") ?? "")
  96  |           .filter((href) => href.startsWith("/")),
  97  |       ),
  98  |     ]);
  99  |     expect(paths.length, `${role} sees a sidebar`).toBeGreaterThan(0);
  100 | 
  101 |     for (const path of paths) {
  102 |       current = path;
  103 |       const before = problems.length;
  104 |       await page.goto(path);
  105 |       await checkScreen(page, problems, path);
  106 |       const tabs = page.locator("main").getByRole("tab");
  107 |       const count = await tabs.count();
  108 |       for (let i = 0; i < count; i += 1) {
  109 |         const tab = tabs.nth(i);
  110 |         if (!(await tab.isVisible()) || (await tab.isDisabled())) continue;
  111 |         const name = ((await tab.innerText()) || `tab ${i + 1}`).trim().slice(0, 40);
  112 |         current = `${path} › ${name}`;
  113 |         await tab.click();
  114 |         await checkScreen(page, problems, current);
  115 |       }
  116 |       // One line per page as it goes, so a hang later loses nothing.
  117 |       // biome-ignore lint/suspicious/noConsole: report output
  118 |       console.log(`CRAWLED ${role} ${path} ${JSON.stringify(problems.slice(before))}`);
  119 |     }
  120 | 
  121 |     // biome-ignore lint/suspicious/noConsole: report output
  122 |     console.log(`ROBUSTNESS ${role} ${JSON.stringify({ pages: paths.length, problems })}`);
> 123 |     expect(problems, `${role}: problems a user would meet`).toEqual([]);
      |                                                             ^ Error: super_admin: problems a user would meet
  124 |   });
  125 | }
  126 | 
```
# CSRF Browser Transport Bypasses

Use for JSON APIs, cookie auth, Origin middleware, SameSite analysis, and state changing endpoints that claim CSRF safety because they require JSON or custom headers.

## Transports to map
Form text plain with JSON shaped body, fetch no cors Blob without content type, navigator sendBeacon, anchor ping POST with fixed body, Reporting API application reports json, redirect 307 preserving method and body, same site subdomain attacker, service worker or extension only if in scope. Check which content types trigger Origin or token middleware and which slip past.
Body control may be partial. A fixed or semi controlled body still matters for logout, delete, approve, toggle, unsubscribe, webhook trigger, and endpoints ignoring body. Check SameSite None, Lax top level exceptions, cookie scope, Origin null, missing Sec Fetch headers, CORS preflight absence, and token binding to session and action.
Prove state change in own account, with victim browser context simulated locally or test account. No third party victim. Kill if endpoint requires unguessable token, custom header enforced server side, or cookie not sent in tested transport.

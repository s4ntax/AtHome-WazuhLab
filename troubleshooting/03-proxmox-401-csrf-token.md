# 03. `Connection error 401: Permission denied - invalid csrf token`

## Symptom
Trying to download a container template from the web UI failed with a 401 error mentioning an invalid CSRF token. The page itself still looked normal.

## Diagnosis
1. The error is about the session, not the storage or the download.
2. Earlier I had logged in as a second user (the new admin account) in another tab to test it, while a `root` tab stayed open.
3. Tabs in one browser profile share cookies, so the later login replaced the cookie the older tab's token depended on.

## Root cause
Stale or mismatched session. The page held a CSRF token that no longer matched the login cookie. Session timeouts and clock problems can cause the same error.

## Fix
1. Closed the dialog, logged out, closed other Proxmox tabs.
2. Logged back in as one user and retried the download.
3. For two simultaneous sessions, use a private window for the second.

## Verification
The template downloaded successfully on retry.

## Lessons
- Read the error's layer: a 401 on an action that previously worked points at authentication state, not the feature.
- Session cookies are per browser profile, not per tab.

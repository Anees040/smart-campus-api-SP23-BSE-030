# Fixes

## Bug 1: App crashes on startup

- File: src/models/ServiceRequest.js
- Why it happened: A comma was missing after the `priority` field, which is a syntax error.
- Fix: Added the comma.

## Bug 2: Students could use administrator routes

- File: src/middleware/auth.js
- Why it happened: `requireAdmin` used `=` (assignment) instead of `===`, so the check always passed.
- Fix: Changed it to `===`.

## Bug 3: Request status could skip steps

- File: src/utils/workflow.js
- Why it happened: `canTransition` accepted any later status (`next > current`).
- Fix: It now accepts only the next status (`next === current + 1`).

## Bug 4: Statistics counted finished requests

- File: src/routes/requests.js
- Why it happened: The query excluded only `Resolved`, so `Closed` requests were counted as unresolved.
- Fix: It now matches only `Submitted`, `Assigned` and `In Progress`.

## Bug 5: Students could view other students' requests

- File: src/routes/requests.js
- Why it happened: `GET /:id` had no ownership check.
- Fix: Added `isOwnerOrAdmin`, returning 403 for other students.

## Bug 6: Password hash returned in responses

- File: src/models/User.js
- Why it happened: The whole user document, including `password`, was converted to JSON.
- Fix: Added a `toJSON` transform that removes `password`.

## Bug 7: Error handler exposed internals and used wrong status codes

- File: src/middleware/errorHandler.js
- Why it happened: It sent the stack trace to clients and returned 500 for invalid ids, invalid data and duplicate emails.
- Fix: Removed the stack, hid 500 messages, and return 400 or 409 for these cases.

## Warning: Duplicate schema index on email

- File: src/models/User.js
- Why it happened: The index was declared twice, by `unique: true` and by `userSchema.index()`.
- Fix: Removed the `userSchema.index()` call.

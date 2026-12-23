# Fixes

## Bug 1: Syntax error in ServiceRequest model

- File: src/models/ServiceRequest.js
- Why it happened: A comma was missing after the `priority` field, so the app could not start.
- Fix: I added the comma.

## Bug 2: Students could access admin routes

- File: src/middleware/auth.js
- Why it happened: `requireAdmin` used `=`, which assigns a value instead of comparing it.
- Fix: I replaced it with `===`.

## Bug 3: Requests could skip statuses

- File: src/utils/workflow.js
- Why it happened: The check allowed any higher status, such as `Submitted` directly to `Resolved`.
- Fix: The next status must now be exactly one step after the current one.

## Bug 4: Wrong unresolved statistics

- File: src/routes/requests.js
- Why it happened: The query excluded only `Resolved`, so `Closed` requests were counted.
- Fix: It now counts only `Submitted`, `Assigned` and `In Progress`.

## Bug 5: Students could open other students' requests

- File: src/routes/requests.js
- Why it happened: `GET /:id` did not check who owned the request.
- Fix: I added the `isOwnerOrAdmin` check, which returns `403` for other students.

## Bug 6: Password hash in API responses

- File: src/models/User.js
- Why it happened: The `password` field was included when a user was converted to JSON.
- Fix: I added a `toJSON` transform that removes it.

## Bug 7: Error responses showed internal details

- File: src/middleware/errorHandler.js
- Why it happened: The handler returned stack traces and used `500` for client mistakes.
- Fix: I removed the stack trace and return `400` for invalid input and `409` for duplicate emails.

## Warning: Duplicate email index

- File: src/models/User.js
- Why it happened: The index was declared by both `unique: true` and `userSchema.index()`.
- Fix: I removed `userSchema.index()`.
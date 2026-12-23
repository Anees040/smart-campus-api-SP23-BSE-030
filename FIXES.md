# Fixes I Made

## 1. ServiceRequest model had a syntax error

I checked `src/models/ServiceRequest.js` and found that the `priority` field was missing a comma after it. Because of this, the app could not start properly. I added the comma and then the model loaded correctly.

## 2. Student users could access admin routes

The check in `src/middleware/auth.js` was using `=` in `requireAdmin`. I found out that `=` assigns a value, while `===` is used to compare values. So it was not checking the role properly. I replaced `=` with `===` so only admin users can pass this check.

## 3. Requests could move through the status process incorrectly

In `src/utils/workflow.js`, the old check allowed a request to move to any status with a higher number. For example, it could go from `Submitted` directly to `Resolved`. This is not allowed in the project.

I changed the condition so that the next status must be exactly one step after the current status. A request can now only follow this order:

Submitted -> Assigned -> In Progress -> Resolved -> Closed

## 4. Unresolved request statistics were wrong

The query in `src/routes/requests.js` was only excluding `Resolved` requests. Because of that, requests with the `Closed` status were also included in the unresolved count.

I updated the query to count only these three open statuses: `Submitted`, `Assigned`, and `In Progress`.

## 5. Students could open other students' requests

The `GET /:id` route did not check whether the request belonged to the logged-in student. This meant a student could try to view another student's request.

I added the `isOwnerOrAdmin` check in `src/routes/requests.js`. Now, students can only open their own requests, but admins can open any request. If a student tries to open someone else's request, the server sends `403`.

## 6. Password information was visible in API responses

In `src/models/User.js`, the user password field was being included when a user document was converted to JSON. This could send the password hash back in a response.

I added a `toJSON` transform to the user schema. It removes `password` before the user data is sent to the client.

## 7. Error responses showed internal details

The error handler in `src/middleware/errorHandler.js` was returning stack traces and also used `500` for some errors that should not be server errors.

I removed the stack trace from the response and updated the status codes. Invalid IDs and invalid request data now return `400`, duplicate email errors return `409`, and normal unexpected errors still return `500`.

## Extra warning: duplicate email index

I noticed that the email field in `src/models/User.js` already had `unique: true`, but the same field was also added again with `userSchema.index()`. This creates the same index twice.

I removed `userSchema.index()` so the email index is only created once.

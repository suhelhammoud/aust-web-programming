---
title: Internet Applications
sub_title: Middleware Essentials
author: Suhel Hammoud

theme:
  override:
    code:
      alignment: left
      margin:
        percent: 3
---

# What Will We Learn?

<!-- incremental_lists: true -->

- Explain the job of `req`, `res`, and `next`.
- Add a request logger to our assignment API.
- Compare application middleware with router middleware.
- Understand how `express.json()` prepares a request body.
- Diagnose middleware order and requests that keep waiting.

<!-- end_slide -->

# One Request Can Pass Through Several Functions

```text
POST /assignments
        |
        v
Logger prints the method and URL
        |
        v
JSON parser prepares req.body
        |
        v
Route creates an assignment and sends JSON
```

Each function runs when Express reaches its matching registration.

<!-- end_slide -->

# The Middleware Function

```typescript
app.use((req, res, next) => {
  console.log(req.method, req.originalUrl);
  next();
});
```

<!-- pause -->

- `req` contains information about the incoming request.
- `res` provides methods for sending a response.
- `next` is a function Express gives this middleware.
- `next()` passes control to the next matching handler.

Express's types infer these parameters when we write the function inline.

<!-- end_slide -->

# Middleware Can Continue or Respond

| What the function does | What happens |
| :-- | :-- |
| Calls `next()` | Express continues through matching handlers |
| Calls `res.send()` or `res.json()` | The response ends |
| Does neither | The request keeps waiting |

<!-- pause -->

- A route handler is also part of this middleware chain.
- A handler can also pass an error with `next(err)`.
- We will study error handling in a later lesson.

<!-- end_slide -->

# Start from the Assignment API

Use the Express 5 project from the routing lesson.

Its current structure should be:

```text
Import Express and create app
Register express.json()
Define the assignment data
Register the assignment routes
Start listening on port 3000
```

- Keep the working routes and their input checks.
- We will add a logger before the JSON parser.
- No additional packages are needed for this lesson.

<!-- end_slide -->

# Add Logging Before the Routes

Immediately after `const app = express();`, add:

```typescript
app.use((req, res, next) => {
  console.log(req.method, req.originalUrl);
  next();
});
```

- `app.use()` registers middleware on the application.
- Without a path argument, it can run for every request.
- `req.originalUrl` includes the original path and query string.
- Registering it first lets it log requests before later handlers run.

<!-- end_slide -->

# Check the Logger

In terminal 1, check and restart the assignment API:

```bash
npx tsc --noEmit
npx tsx src/index.ts
```

In terminal 2:

```bash
curl -i 'http://localhost:3000/assignments?completed=true'
```

Expected log in terminal 1:

```text
GET /assignments?completed=true
```

The client still receives the filtered assignment list.

<!-- end_slide -->

# A Log Line Does Not Send a Response

Follow that request:

1. The logger prints the method and URL in the server terminal.
2. The logger calls `next()`.
3. The JSON parser passes this bodyless GET request onward.
4. The list route reads the query and sends JSON.
5. curl displays the response in the client terminal.

<!-- pause -->

`console.log()` writes to the server terminal. `res.json()` replies to the client.

<!-- end_slide -->

# A Named Middleware Function

We can give the logger a name and a TypeScript type.

Add the type import alongside the existing Express import:

```typescript
import type { RequestHandler } from "express";

const logRequest: RequestHandler = (req, res, next) => {
  console.log(req.method, req.originalUrl);
  next();
};

app.use(logRequest);
```

- `RequestHandler` supplies the types of the function's parameters.
- Pass the function to `app.use` so Express can call it per request.
- Replace the inline logger with this version to avoid duplicate logs.

<!-- end_slide -->

# Registration Order Controls Execution

Consider this separate example:

```typescript
app.use((req, res, next) => {
  console.log("A");
  next();
});
app.use((req, res, next) => {
  console.log("B");
  next();
});
app.get("/health", (req, res) => {
  console.log("C");
  res.json({ status: "ok" });
});
```

Predict the log for `GET /health` before continuing.

<!-- end_slide -->

# The Log Follows the Registration Order

```text
A
B
C
```

<!-- pause -->

- The first middleware calls `next()`, so the second runs.
- The second calls `next()`, so the route runs.
- The route sends the response and does not call `next()`.
- A logger registered below this route would not see this request.

Express follows the registered chain. It does not group parsers before routes.

<!-- end_slide -->

# Application Middleware Can Have a Path

This example limits a logger to the assignment path:

```typescript
app.use("/assignments", (req, res, next) => {
  console.log("Assignment request:", req.originalUrl);
  next();
});
```

<!-- pause -->

- It can run for `/assignments` and `/assignments/1`.
- It can run for any HTTP method under that path.
- It does not run for `/health`.
- It must appear before the assignment handlers to log their requests.

The path on `app.use()` selects a path prefix at a segment boundary.

<!-- end_slide -->

# Router Middleware Belongs to a Router

A router holds its own middleware and routes.

This separate example shows how we mount one:

```typescript
const assignmentsRouter = express.Router();

assignmentsRouter.use((req, res, next) => {
  console.log("Inside assignments router");
  next();
});

assignmentsRouter.get("/", (req, res) => {
  res.json([]);
});

app.use("/assignments", assignmentsRouter);
```

The empty array is a placeholder for the assignment list.

<!-- end_slide -->

# Application and Router Middleware

| Registration | Scope |
| :-- | :-- |
| `app.use(logRequest)` | Requests reaching this point in the app |
| `app.use("/assignments", logRequest)` | Matching requests under this app path |
| `assignmentsRouter.use(logRequest)` | Requests reaching this point in that router |

<!-- pause -->

- Both use the same `(req, res, next)` function shape.
- A router needs a mount such as `app.use("/assignments", assignmentsRouter)`.
- Both the app's order and the router's internal order matter.
- We will move feature routes into separate files in a later lesson.

<!-- end_slide -->

# The Mount Path and the Router Path

For `GET /assignments?completed=true`, inside the mounted router:

```text
req.originalUrl   /assignments?completed=true
req.baseUrl       /assignments
req.path          /
```

<!-- pause -->

- The router's `get("/")` handles the mount's root path.
- Its `get("/:id")` would handle `/assignments/1`.
- `req.originalUrl` preserves the incoming URL for logging.
- Keep the mount prefix out of the router's own route paths.

<!-- end_slide -->

# Why We Register express.json()

The client sends JSON text in an HTTP request body:

```json
{"title":"Practice middleware"}
```

We register the built-in parser before routes that need this data:

```typescript
app.use(express.json());
```

<!-- pause -->

- `express.json()` creates a middleware function.
- The middleware parses matching JSON request bodies.
- Later handlers read the parsed value through `req.body`.

<!-- end_slide -->

# The Content-Type Header Matters

```bash
curl -i -X POST http://localhost:3000/assignments \
  -H 'Content-Type: application/json' \
  -d '{"title":"Practice middleware"}'
```

- `-d` sends the request body.
- The header tells the server which format that body uses.
- By default, `express.json()` parses `application/json` bodies.
- In Express 5, `req.body` starts as `undefined` until a parser populates it.

<!-- pause -->

Without the header, curl's `-d` uses a form content type and this parser skips it.

<!-- end_slide -->

# Parsing and Validation Have Different Jobs

Both of these bodies contain valid JSON:

```json
{"title":"Practice middleware"}
```

```json
{"title":42}
```

<!-- pause -->

- The parser can read both objects.
- Our assignment route still needs to check that `title` is a nonempty string.
- A TypeScript annotation does not check incoming data at runtime.
- We will study validation in the next lesson.

<!-- end_slide -->

# A Separate Demo for the Parser Bug

Create `src/middleware-demo.ts` with this starting point:

```typescript
import express from "express";

const app = express();

app.use((req, res, next) => {
  console.log(req.method, req.originalUrl);
  next();
});

// Add the diagnostic route and parser here.

app.listen(3000, () => {
  console.log("Demo: http://localhost:3000");
});
```

This demo will report the received body without changing assignment data.

<!-- end_slide -->

# A Route Before Its Parser

Replace the demo's placeholder comment with this deliberate mistake:

```typescript
app.post("/assignments", (req, res) => {
  console.log("Body in route:", req.body);
  res.json({ body: req.body ?? null });
});

app.use(express.json());
```

- The route responds with the body it can see.
- `?? null` uses `null` when the value is `undefined` or `null`.
- The parser appears later in the file.

<!-- pause -->

Predict the response when the client sends valid JSON.

<!-- end_slide -->

# Reproduce the Parser Bug

Stop the assignment API with `Ctrl+C` before running the demo on port `3000`.

In terminal 1:

```bash
npx tsc --noEmit
npx tsx src/middleware-demo.ts
```

In terminal 2:

```bash
curl -i -X POST http://localhost:3000/assignments \
  -H 'Content-Type: application/json' \
  -d '{"title":"Practice middleware"}'
```

Compare the server log with the response body.

<!-- end_slide -->

# Why the Route Cannot See the JSON

The server prints:

```text
POST /assignments
Body in route: undefined
```

The client receives status `200` with:

```json
{"body":null}
```

<!-- pause -->

- The route runs before any body parser has populated `req.body`.
- It sends a response without calling `next()`, so the later parser never runs.
- Express does not go backward to run the route again after parsing.

<!-- end_slide -->

# The Parser Must Come First

Move the parser registration above the diagnostic route:

```typescript
app.use(express.json());

app.post("/assignments", (req, res) => {
  console.log("Body in route:", req.body);
  res.json({ body: req.body ?? null });
});
```

<!-- pause -->

- Keep the logger above the parser.
- Keep only one `app.use(express.json())` in this demo.
- Stop, check, and restart the demo, then repeat the same curl request.

<!-- end_slide -->

# The Same Request Now Has a Parsed Body

Expected server log:

```text
POST /assignments
Body in route: { title: 'Practice middleware' }
```

Expected response body:

```json
{"body":{"title":"Practice middleware"}}
```

<!-- pause -->

We changed the registration order. The client sent the same request.

For a mounted router, register the app's parser before mounting that router.

<!-- end_slide -->

# What Causes a Request to Hang?

In the demo, temporarily remove `next()` from the logger:

```typescript
app.use((req, res, next) => {
  console.log(req.method, req.originalUrl);
  // Missing next(), and no response is sent.
});
```

<!-- pause -->

- Express enters this middleware and prints the log.
- The function finishes, but Express does not advance automatically.
- The parser and route never run.
- The client waits because nothing ends the response.

<!-- end_slide -->

# Observe a Hang Without Waiting Forever

Restart the broken demo, then call it with a client timeout:

```bash
curl -i --max-time 3 -X POST http://localhost:3000/assignments \
  -H 'Content-Type: application/json' \
  -d '{"title":"Practice middleware"}'
```

<!-- pause -->

- The server logs `POST /assignments`.
- curl stops after about three seconds with a timeout error.
- `--max-time` limits the client's wait. It does not fix the middleware.
- Restore `next()`, restart, and repeat the request to get the JSON response.

<!-- end_slide -->

# return Does Not Continue the Request

This middleware still leaves the request waiting:

```typescript
app.use((req, res, next) => {
  console.log("Request arrived");
  return;
});
```

<!-- pause -->

- `return` exits the current JavaScript function.
- `next()` tells Express to continue processing the request.
- `res.json()` sends a response to the client.
- Returning an object from a handler does not send it as JSON.

<!-- end_slide -->

# A Response Can End the Chain Early

This separate example blocks writes during maintenance:

```typescript
app.use("/assignments", (req, res, next) => {
  const maintenance = true;
  if (maintenance && req.method !== "GET") {
    res.status(503).json({ error: "Try again later" });
    return;
  }
  next();
});
```

- Register it before the assignment routes to try it.
- A POST receives `503 Service Unavailable` and stops here.
- A GET calls `next()` and can reach its route.
- `return` prevents the response branch from also calling `next()`.

<!-- end_slide -->

# A Hang and a 404 Are Different

| Situation | Result |
| :-- | :-- |
| Middleware neither responds nor calls `next()` | The request waits |
| Every matching handler calls `next()`, and none responds | Express eventually sends its default 404 |
| A handler sends a response and stops forwarding | The client receives that response |

<!-- pause -->

The location where processing stops helps explain what the client sees.

<!-- end_slide -->

# A Useful Order for Our API

```text
1. Import Express and create app.
2. Register the request logger.
3. Register express.json().
4. Define the assignment data.
5. Register assignment routes, or mount their router.
6. Start listening.
```

- Middleware that prepares data must run before handlers that use it.
- Inside a router, put its shared middleware before its routes.
- Keep the named `/summary` route before `/:id`, as in the routing lesson.

<!-- end_slide -->

# Practice: Add Logging to the Assignment API

Stop the demo and return to `src/index.ts` from the routing lesson.

1. Register one logger before the parser and routes.
2. Check the types and start the assignment API.
3. GET `/assignments` and check the server log.
4. POST a valid assignment and check the response and log.
5. Request `/missing` and check whether the logger still runs.

<!-- pause -->

Expect `200`, `201`, and `404` for those requests, with one log line for each.

<!-- end_slide -->

# Practice: Diagnose the Broken Chain

Use the separate demo for each experiment. Fix it before trying the next one.

| Change | What should you investigate? |
| :-- | :-- |
| Move the parser below the POST route | What is `req.body` inside the route? |
| Omit the JSON content-type header | Does the parser accept this request's format? |
| Remove the logger's `next()` | Which handler runs last before the timeout? |
| Put the logger below the responding route | Why does the response arrive without a log? |

<!-- pause -->

Use the registration order, server terminal, and curl output to explain each result.

<!-- end_slide -->

# References

[Using middleware](https://expressjs.com/en/guide/using-middleware/)

[Writing middleware](https://expressjs.com/en/guide/writing-middleware/)

[express.json()](https://expressjs.com/en/5x/api/express/#express.json)

[Router API](https://expressjs.com/en/5x/api/router/)

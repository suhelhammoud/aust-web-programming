---
title: Internet Applications
sub_title: Router and Modular Structure
author: Suhel Hammoud

options:
  incremental_lists: true

theme:
  override:
    code:
      alignment: left
      margin:
        percent: 3
---

# What Will We Learn?

- Mount a feature router with `express.Router()` and `app.use()`.
- Separate application setup from starting the HTTP server.
- Group routes, controllers, and services by feature.
- Move assignment logic out of the request handlers.
- Add a user module and verify both features.

<!-- end_slide -->

# Refactor the Assignment App

Start with the Express 5 TypeScript project from the EJS lesson. Keep the existing `views/` folder.

Run these requests against the original app.

```bash
curl -i 'http://localhost:3000/assignments?completed=true'
curl -i http://localhost:3000/assignments/summary
curl -i http://localhost:3000/assignments/page
```

Save the responses so you can compare them after the move. Stop the old server before starting `src/server.ts`.

<!-- end_slide -->

# Follow One Request Through the Files

```text
GET /assignments/1
        |
app.ts mounts the router at /assignments
        |
assignments/router.ts matches GET /:id
        |
assignments/controller.ts calls the service with the ID
        |
assignments/service.ts finds an assignment
        |
The controller sends JSON with status 200 or 404
```

<!-- end_slide -->

# Group Files by Feature

```text
src/
  app.ts
  server.ts
  features/
    assignments/
      router.ts
      controller.ts
      service.ts
    users/
      router.ts
      controller.ts
      service.ts
views/
  assignments.ejs
  partials/
    row.ejs
```

Each feature keeps its router, controller, and service together.

<!-- end_slide -->

# The Mount Path and the Route Path

```typescript
const router = express.Router();
router.get("/", list);
router.get("/page", page);
router.get("/:id", detail);
app.use("/assignments", router);
```

<!-- pause -->

| Router path | Public URL |
| :-- | :-- |
| `/` | `/assignments` |
| `/page` | `/assignments/page` |
| `/:id` | `/assignments/1` for ID 1 |

Use the prefix once in `app.use()`. Register named paths such as `/page` and `/summary` before `/:id`.

<!-- end_slide -->

# Start the Assignment Service

Move your type, seed items, and counter into `src/features/assignments/service.ts`.

```typescript
interface Assignment {
  id: number;
  title: string;
  completed: boolean;
}

const assignments: Assignment[] = [
  { id: 1, title: "Practice types", completed: false },
  { id: 2, title: "Build /health", completed: true },
];
let nextId = 3;
```

Keep `nextId` above the largest seed ID.

<!-- end_slide -->

# Read Assignments in the Service

Add the read operations to `assignments/service.ts`.

```typescript
export function listAssignments(completed?: boolean) {
  if (completed === undefined) {
    return assignments;
  }
  return assignments.filter((item) => {
    return item.completed === completed;
  });
}

export function findAssignment(id: number) {
  return assignments.find((item) => item.id === id);
}
```

The service takes JavaScript values. A missing ID yields `undefined`, which the controller can turn into a `404`.

<!-- end_slide -->

# Create an Assignment in the Service

Add the create operation to `assignments/service.ts`.

```typescript
export function createAssignment(title: string) {
  const item: Assignment = {
    id: nextId++,
    title,
    completed: false,
  };
  assignments.push(item);
  return item;
}
```

The service chooses the ID and the initial completion status. It returns the new record to its caller.

<!-- end_slide -->

# Update and Delete in the Service

Add the remaining write operations to `assignments/service.ts`.

```typescript
export function updateAssignment(
  item: Assignment,
  changes: { title?: string; completed?: boolean },
) {
  return Object.assign(item, changes);
}

export function deleteAssignment(id: number) {
  const index = assignments.findIndex((item) => {
    return item.id === id;
  });
  if (index === -1) {
    return false;
  }
  assignments.splice(index, 1);
  return true;
}
```

<!-- end_slide -->

# Start the Assignment Controller

Start `src/features/assignments/controller.ts` with these imports and the shared error body.

```typescript
import type { Request, Response } from "express";
import {
  createAssignment,
  deleteAssignment,
  findAssignment,
  listAssignments,
  updateAssignment,
} from "./service.js";

const notFound = { error: "Assignment not found" };
```

- Controllers read HTTP inputs, call the service, and choose a response.
- Use `.js` in relative imports for this project's NodeNext ES module setup, including imports from TypeScript source.

<!-- end_slide -->

# Translate the Query String

Add the handler below to `assignments/controller.ts`.

```typescript
export function list(req: Request, res: Response) {
  const filter = req.query.completed;
  if (filter === undefined) {
    res.json(listAssignments());
    return;
  }
  if (filter !== "true" && filter !== "false") {
    res.status(400).json({ error: "Use true or false" });
    return;
  }
  res.json(listAssignments(filter === "true"));
}
```

The controller translates the query string into a Boolean for the service.

<!-- end_slide -->

# Return a Summary and an HTML Page

Add both handlers to `assignments/controller.ts`.

```typescript
export function summary(req: Request, res: Response) {
  res.json({ count: listAssignments().length });
}

export function page(req: Request, res: Response) {
  res.render("assignments", {
    pageTitle: "Assignments",
    assignments: listAssignments(),
  });
}
```

The page uses the same EJS template and reads the same records as the API.

<!-- end_slide -->

# Read One Assignment

Add the handler below to `assignments/controller.ts`.

```typescript
export function detail(req: Request, res: Response) {
  const item = findAssignment(Number(req.params.id));
  if (item === undefined) {
    res.status(404).json(notFound);
    return;
  }
  res.json(item);
}
```

The controller converts the URL segment to a number. The service does the lookup.

<!-- end_slide -->

# Validate a Create Request

Add the handler below to `assignments/controller.ts`.

```typescript
export function create(req: Request, res: Response) {
  const title: unknown = req.body?.title;
  if (typeof title !== "string" || title.trim() === "") {
    res.status(400).json({ error: "A title is required" });
    return;
  }
  res.status(201).json(createAssignment(title.trim()));
}
```

The HTTP input is narrowed to a string before it reaches the service. If your project already uses a validator, move that validation with the controller.

<!-- end_slide -->

# Replace the Editable Fields

Add the handler below to `assignments/controller.ts`.

```typescript
export function replace(req: Request, res: Response) {
  const item = findAssignment(Number(req.params.id));
  if (item === undefined) {
    res.status(404).json(notFound);
    return;
  }
  const { title, completed } = req.body ?? {};
  if (typeof title !== "string" || title.trim() === "" ||
      typeof completed !== "boolean") {
    const error = "Send title and completed";
    res.status(400).json({ error });
    return;
  }
  const changes = { title: title.trim(), completed };
  res.json(updateAssignment(item, changes));
}
```

<!-- end_slide -->

# Change Only the Completion Status

Add the handler below to `assignments/controller.ts`.

```typescript
export function patch(req: Request, res: Response) {
  const item = findAssignment(Number(req.params.id));
  if (item === undefined) {
    res.status(404).json(notFound);
    return;
  }
  const completed: unknown = req.body?.completed;
  if (typeof completed !== "boolean") {
    const error = "Send a completed boolean";
    res.status(400).json({ error });
    return;
  }
  res.json(updateAssignment(item, { completed }));
}
```

<!-- end_slide -->

# Delete an Assignment

Add the handler below to `assignments/controller.ts`.

```typescript
export function remove(req: Request, res: Response) {
  if (!deleteAssignment(Number(req.params.id))) {
    res.status(404).json(notFound);
    return;
  }
  res.status(204).end();
}
```

The service reports success or failure. The controller maps that result to `204` or `404`.

<!-- end_slide -->

# Register the Assignment Routes

Put these registrations in `src/features/assignments/router.ts`.

```typescript
import express from "express";
import * as controller from "./controller.js";

const router = express.Router();

router.get("/", controller.list);
router.get("/summary", controller.summary);
router.get("/page", controller.page);
router.get("/:id", controller.detail);
router.post("/", controller.create);
router.put("/:id", controller.replace);
router.patch("/:id", controller.patch);
router.delete("/:id", controller.remove);

export default router;
```

Each registration pairs an HTTP method and router path with a controller function.

<!-- end_slide -->

# Create the User Service and Controller

Start with a seed user in `src/features/users/service.ts`.

```typescript
const users = [{ id: 1, name: "Maya" }];

export function listUsers() {
  return users;
}
```

Send the list from `src/features/users/controller.ts`.

```typescript
import type { Request, Response } from "express";
import { listUsers } from "./service.js";

export function list(req: Request, res: Response) {
  res.json(listUsers());
}
```

<!-- end_slide -->

# Register the User Route

Register the list handler in `src/features/users/router.ts`.

```typescript
import express from "express";
import { list } from "./controller.js";

const router = express.Router();
router.get("/", list);

export default router;
```

After mounting this router at `/users`, its `GET /` handler responds to `GET /users`.

<!-- end_slide -->

# Assemble the App in app.ts

Put the shared setup and router mounts in `src/app.ts`.

```typescript
import express from "express";
import { resolve } from "node:path";
import assignments from "./features/assignments/router.js";
import users from "./features/users/router.js";

export const app = express();
app.set("views", resolve("views"));
app.set("view engine", "ejs");
app.use(express.json());

app.get("/health", (_, res) => res.json({ status: "ok" }));
app.use("/assignments", assignments);
app.use("/users", users);
```

The JSON parser runs before the feature routers.

<!-- end_slide -->

# Keep Shared Middleware in Order

Use this order in `app.ts` when moving existing middleware.

```text
View settings
Request logger
JSON parser
Health route and feature routers
Existing 404 handler, if present
Existing error handler, if present
```

- The logger runs before any route can respond.
- A fallback 404 handler runs after every mounted router.
- The error handler goes last so it can receive errors from earlier steps.

<!-- end_slide -->

# Start Listening in server.ts

Move the call to `listen()` into `src/server.ts`.

```typescript
import { app } from "./app.js";

app.listen(3000, () => {
  console.log("Server: http://localhost:3000");
});
```

- Run this file to start listening for HTTP requests.
- Tests can import `app` and choose how to run it.
- Use `server.ts` as the entry point in place of the old `index.ts`.

<!-- end_slide -->

# Check the Read Routes

Check the types and start the refactored app from the project root.

```bash
npx tsc --noEmit
npx tsx src/server.ts
```

Run these requests in a second terminal.

```bash
curl -i http://localhost:3000/health
curl -i http://localhost:3000/assignments/1
curl -i http://localhost:3000/assignments/page
curl -i http://localhost:3000/users
```

The page should return HTML. The health, detail, and users routes should return JSON.

<!-- end_slide -->

# Check That a Write Reaches Both Responses

```bash
curl -i http://localhost:3000/assignments \
  -H 'Content-Type: application/json' \
  -d '{"title":"Refactor the assignment app"}'

curl -i http://localhost:3000/assignments/page
curl -i http://localhost:3000/assignments/summary
```

<!-- pause -->

- The create request should return `201` and a new assignment.
- The page should include its title.
- The summary count should increase by one.

<!-- end_slide -->

# Practice the Full Refactor

1. Compare the filtered list, summary, and page with your baseline.
2. Try `PUT` and `PATCH` using the requests from the routing lesson. Verify that `PATCH` preserves the title.
3. Delete the new item. Verify `204`, then `404` on a detail request.
4. Try an invalid create body and check for `400`.
5. Confirm that `GET /users` still returns its seed user.

<!-- end_slide -->

# Diagnose a Route That Returns 404

`GET /assignments/page` returns the JSON error “Assignment not found.” Which function handled it?

<!-- pause -->

- The detail controller likely received `page` as its ID.
- Check that `/page` and `/summary` are above `/:id`.
- If the route never reaches the router, check the mount path and the router's relative path.

<!-- end_slide -->

# References

[Express routing guide](https://expressjs.com/en/guide/routing/)

[Express 5 Router API](https://expressjs.com/en/5x/api/router/)

[Using Express middleware](https://expressjs.com/en/guide/using-middleware/)

---
title: Internet Applications
sub_title: SQLite with Drizzle ORM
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

- Store assignments and submissions in a local SQLite file.
- Explain what an ORM does and when it helps.
- Bind values to a prepared SQL statement.
- Define ORM models and infer TypeScript types from them.
- Query related rows and group writes in a transaction.
- Generate, inspect, and apply a migration.

<!-- end_slide -->

# Where the Assignment Data Lives

Start with the Express 5 TypeScript app from the router lesson.

| Storage | After restarting the server |
| :-- | :-- |
| Assignment array | The app recreates the seed rows. |
| SQLite file | The app can read the rows from its last run. |

SQLite stores the app's tables in `assignments.db`.

<!-- end_slide -->

# What Is an ORM?

ORM stands for **object-relational mapping**. It connects tables and rows in a relational database to objects in application code.

```text
Express service
      |
ORM builds a query from the table definition
      |
Database driver sends SQL to SQLite
```

When SQLite returns rows, the ORM maps their values into objects the service can use.

<!-- end_slide -->

# The Assignment Model

An **ORM model** is a definition in code that describes how an entity maps to a table. The assignment model describes the `assignments` table.

| Field | Rule |
| :-- | :-- |
| `id` | Primary key that identifies each assignment |
| `title` | Required text |
| `completed` | Boolean in the app, stored as `0` or `1` |

The model describes every assignment row. A query uses that model to return individual assignment objects.

<!-- end_slide -->

# Mapping a Row to an Object

Suppose SQLite returns this row from `assignments`.

| `id` | `title` | `completed` |
| :-- | :-- | :-- |
| `7` | `Practice SQL` | `0` |

If the schema maps `completed` to a boolean, the ORM can return this JavaScript object.

```typescript
const assignment = {
  id: 7, title: "Practice SQL", completed: false,
};
```

<!-- end_slide -->

# Benefits of an ORM

- **Less repetitive code.** Reuse table definitions for reads and writes and let the ORM map returned rows.
- **Earlier feedback.** A typed ORM can catch a numeric `title` during a TypeScript check.
- **Reviewable schema changes.** Migration tools can turn a changed table definition into SQL you can inspect before applying it.

SQLite still enforces constraints such as foreign keys. The controller still validates incoming HTTP data.

<!-- end_slide -->

# SQLite and Drizzle Packages

We’ll use `better-sqlite3` to open the database file, Drizzle ORM to build typed queries, and Drizzle Kit to manage migrations.

Run these commands in the assignment app's project folder.

```bash
npm install drizzle-orm better-sqlite3
npm install -D drizzle-kit @types/better-sqlite3
```

Keep the NodeNext configuration from the earlier lessons. Add `"skipLibCheck": true` under `compilerOptions` so TypeScript checks your source while skipping dependency declaration files.

<!-- end_slide -->

# The Assignment Table

Define the assignment model with `sqliteTable` in `src/db/schema.ts`.

```typescript
import {
  integer, sqliteTable, text,
} from "drizzle-orm/sqlite-core";

export const assignments = sqliteTable("assignments", {
  id: integer("id").primaryKey(),
  title: text("title").notNull(),
  completed: integer("completed", { mode: "boolean" })
    .notNull()
    .default(false),
});
```

SQLite assigns an ID when the insert omits it. Drizzle reads the stored `0` or `1` as a TypeScript boolean.

<!-- end_slide -->

# The Submission Table

Add this table to `src/db/schema.ts`.

```typescript
export const submissions = sqliteTable("submissions", {
  id: integer("id").primaryKey(),
  assignmentId: integer("assignment_id")
    .notNull()
    .references(() => assignments.id, {
      onDelete: "cascade",
    }),
  body: text("body").notNull(),
});
```

An assignment can have many submissions. Each submission needs one existing assignment. Deleting the assignment also deletes its submissions.

<!-- end_slide -->

# Select and Insert Types

Add these aliases below the tables in `src/db/schema.ts`.

```typescript
export type Assignment = typeof assignments.$inferSelect;
export type NewAssignment = typeof assignments.$inferInsert;
export type Submission = typeof submissions.$inferSelect;
export type NewSubmission = typeof submissions.$inferInsert;
```

- `Assignment` includes `id`, `title`, and `completed`.
- `{ title: "Practice SQL" }` is a valid `NewAssignment`. SQLite supplies the ID and default completion status.
- `NewSubmission` requires `assignmentId` and `body`. The controller still validates incoming request data.

<!-- end_slide -->

# Database Migrations

A **migration** is a saved change to the database schema. The first migration can create tables. A later one can add a column to a table that already contains rows.

- The schema in code describes the database structure the app expects.
- Migration files record the steps that bring a database to that structure.
- Each database tracks the migrations it has applied. The migration tool uses that history to apply pending changes in order.

<!-- end_slide -->

# A Migration on an Existing Table

Suppose the app later needs a `points` column on `assignments`. After adding the field to the model, a migration could run this SQL.

```sql
ALTER TABLE assignments
ADD COLUMN points INTEGER NOT NULL DEFAULT 0;
```

Existing rows keep their IDs and titles and read back with `points = 0`. New inserts that omit `points` also use `0`.

<!-- end_slide -->

# The Drizzle Kit Configuration

Create `drizzle.config.ts` in the assignment app's project root.

```typescript
import { defineConfig } from "drizzle-kit";

export default defineConfig({
  dialect: "sqlite",
  schema: "./src/db/schema.ts",
  out: "./drizzle",
  dbCredentials: { url: "./assignments.db" },
});
```

Run the migration commands and start the app from this folder so both open the same database file.

<!-- end_slide -->

# The Generated Migration

```bash
npx drizzle-kit generate
```

Open the generated SQL under `drizzle/` before applying it. Find both `CREATE TABLE` statements and identify the foreign key on `submissions.assignment_id`. Look for `ON DELETE CASCADE` and the default for `completed`.

<!-- pause -->

```bash
npx drizzle-kit migrate
```

`generate` writes SQL files from schema changes. `migrate` runs pending SQL files and records which ones it applied.

<!-- end_slide -->

# The SQLite Connection

Create `src/db/client.ts`.

```typescript
import Database from "better-sqlite3";
import { drizzle } from "drizzle-orm/better-sqlite3";

export const sqlite = new Database("./assignments.db");
sqlite.pragma("foreign_keys = ON");
if (sqlite.pragma("foreign_keys", { simple: true }) !== 1) {
  throw new Error("SQLite foreign key enforcement is off");
}
export const db = drizzle({ client: sqlite });
```

Check each connection before starting a transaction. Drizzle uses the same connection.

<!-- end_slide -->

# Prepared Statements

After migrating, try this in a temporary script at `src/prepared-demo.ts`.

```typescript
import { sqlite } from "./db/client.js";

const byId = sqlite.prepare(
  "SELECT id, title FROM assignments WHERE id = ?",
);
console.log(byId.get(1));
```

Run `npx tsx src/prepared-demo.ts`. The driver binds `1` as a value for `?`. Use the same statement with another ID to run the same query. An empty table returns `undefined`.

<!-- end_slide -->

# The Assignment Service Imports

Replace the in-memory service in `src/features/assignments/service.ts`. Start with these imports, then add the functions on the next slides.

```typescript
import { eq } from "drizzle-orm";
import { db } from "../../db/client.js";
import {
  assignments, type Assignment,
} from "../../db/schema.js";
```

The controller still handles HTTP input and responses. The service reads and writes through Drizzle.

<!-- end_slide -->

# Reading Assignments

```typescript
export function listAssignments(completed?: boolean) {
  const query = db.select().from(assignments);
  if (completed === undefined) {
    return query.orderBy(assignments.id).all();
  }
  return query.where(eq(assignments.completed, completed))
    .orderBy(assignments.id).all();
}

export function findAssignment(id: number) {
  return db.select().from(assignments)
    .where(eq(assignments.id, id)).get();
}
```

`.all()` returns an array. `.get()` returns one row or `undefined`. Drizzle binds the value supplied to `eq()`.

<!-- end_slide -->

# Creating an Assignment

```typescript
export function createAssignment(title: string) {
  return db.insert(assignments)
    .values({ title }).returning().get();
}
```

`.returning()` asks SQLite for the inserted row. The controller sends that row with status `201`, including the ID and the default `completed` value.

<!-- end_slide -->

# Updating an Assignment

```typescript
export function updateAssignment(
  item: Assignment,
  changes: { title?: string; completed?: boolean },
) {
  return db.update(assignments).set(changes)
    .where(eq(assignments.id, item.id)).returning().get();
}
```

Only the fields in `changes` are set. In `replace` and `patch`, check the returned row before calling `res.json()`. Send `404` with `notFound` if the row disappeared after the lookup.

<!-- end_slide -->

# Deleting an Assignment

```typescript
export function deleteAssignment(id: number) {
  const result = db.delete(assignments)
    .where(eq(assignments.id, id)).run();
  return result.changes > 0;
}
```

The controller still returns `204` after a successful delete or `404` for a missing ID. The `where` clause limits the delete to one assignment.

<!-- end_slide -->

# Creating a Submission

Create `src/features/assignments/submissions.ts`.

```typescript
import { eq } from "drizzle-orm";
import { db } from "../../db/client.js";
import {
  assignments, submissions, type NewSubmission,
} from "../../db/schema.js";

export function createSubmission(input: NewSubmission) {
  return db.insert(submissions)
    .values(input).returning().get();
}
```

`createSubmission({ assignmentId: 1, body: "My answer" })` succeeds when assignment `1` exists. With foreign keys enabled, SQLite rejects an unknown assignment ID.

<!-- end_slide -->

# The Assignment and Its Submissions

Add this function to `submissions.ts`.

```typescript
export function listAssignmentSubmissions(id: number) {
  const on = eq(assignments.id, submissions.assignmentId);
  return db.select().from(assignments)
    .leftJoin(submissions, on)
    .where(eq(assignments.id, id))
    .orderBy(submissions.id).all();
}
```

The left join returns one row per submission. An assignment with no submissions still appears once with `submissions: null`. A missing assignment yields an empty array.

<!-- end_slide -->

# An Assignment and Its First Submission

Add this function to `submissions.ts`.

```typescript
export function createAssignmentWithSubmission(
  title: string, body: string,
) {
  return db.transaction((tx) => {
    const assignment = tx.insert(assignments)
      .values({ title }).returning().get();
    const submission = tx.insert(submissions)
      .values({ assignmentId: assignment.id, body })
      .returning().get();
    return { assignment, submission };
  });
}
```

Both writes use `tx`. The transaction commits when the callback returns. If the second insert throws, SQLite rolls back the first. Keep this callback synchronous with `better-sqlite3`.

<!-- end_slide -->

# A Script for the Practice Exercise

Create `src/submissions-demo.ts` to add or list a submission from the terminal.

```typescript
import {
  createSubmission, listAssignmentSubmissions,
} from "./features/assignments/submissions.js";

const id = Number(process.argv[2]);
if (!Number.isSafeInteger(id)) {
  throw new Error("Pass an integer assignment ID");
}
const body = process.argv[3];
if (body !== undefined) {
  createSubmission({ assignmentId: id, body });
}
console.log(listAssignmentSubmissions(id));
```

Pass an ID and a body to insert, or pass only an ID to read.

<!-- end_slide -->

# Practice the Persistence Check

Run `npx tsc --noEmit`, then start the app with `npx tsx src/server.ts`.

```bash
curl -i http://localhost:3000/assignments \
  -H 'Content-Type: application/json' \
  -d '{"title":"Practice SQLite"}'
```

Set `id` to the number from the `201` response and run these commands.

```bash
id=1 # Replace 1 with the ID from the response.
npx tsx src/submissions-demo.ts "$id" "My first answer"
```

Restart the app. Run `curl -i "http://localhost:3000/assignments/$id"` and `npx tsx src/submissions-demo.ts "$id"` again. Both records should still be there.

<!-- end_slide -->

# Practice the Foreign Key Check

Try a submission for `-1`, an ID the app's inserts never allocate.

```bash
npx tsx src/submissions-demo.ts -1 "Orphan submission"
```

Expect a foreign key error. Then delete the assignment you created and check both tables through the lesson's entry points.

```bash
curl -i -X DELETE "http://localhost:3000/assignments/$id"
curl -i "http://localhost:3000/assignments/$id"
npx tsx src/submissions-demo.ts "$id"
```

Expect `204`, then `404`, then `[]`. To verify the cascade directly, query `submissions` with `eq(submissions.assignmentId, id)` and check that `.all()` returns `[]`.

<!-- end_slide -->

# Practice the Rollback Check

Temporarily add `tx.rollback()` just before the return in `createAssignmentWithSubmission`. Run it from a scratch script in `src/`.

```typescript
import {
  createAssignmentWithSubmission,
} from "./features/assignments/submissions.js";

createAssignmentWithSubmission("Rollback demo", "Answer");
```

The call throws. Check that the assignment list has no `Rollback demo` row. Remove `tx.rollback()` and run the script again. Use the ID from the assignment list to verify its first submission.

<!-- end_slide -->

# References

[Drizzle with SQLite](https://orm.drizzle.team/docs/get-started-sqlite)

[Drizzle joins](https://orm.drizzle.team/docs/joins)

[Drizzle transactions](https://orm.drizzle.team/docs/transactions)

[Drizzle Kit generate](https://orm.drizzle.team/docs/drizzle-kit-generate)

[Drizzle Kit migrate](https://orm.drizzle.team/docs/drizzle-kit-migrate)

[SQLite foreign key support](https://sqlite.org/foreignkeys.html)

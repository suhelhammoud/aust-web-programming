---
title: Internet Applications
sub_title: "Template Engines: EJS"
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

- Configure Express to find and render EJS views.
- Pass assignment data to a view with `res.render()`.
- Print escaped text and use JavaScript to control the markup.
- Extract a reusable assignment row into a partial.
- Open the assignment list as an HTML page.

<!-- end_slide -->

# One Assignment List, Two Responses

| Request | Response | Express method |
| :-- | :-- | :-- |
| `GET /assignments` | JSON array | `res.json()` |
| `GET /assignments/page` | HTML page | `res.render()` |

<!-- pause -->

Both routes read the same in-memory array. The browser can display the HTML response as a page.

<!-- end_slide -->

# How Express Renders a View

```text
GET /assignments/page
        |
        v
The route calls res.render() with a view name and data
        |
        v
EJS fills in the template and produces HTML
        |
        v
Express sends the HTML to the browser
```

EJS runs on the server in this example. The browser receives the generated HTML.

<!-- end_slide -->

# Install EJS

In the Express 5 TypeScript project from the routing lesson, run:

```bash
npm install ejs
```

Create a `views/` folder alongside `src/`.

```text
assignment-app/
  src/
    index.ts
  views/
    assignments.ejs
```

<!-- end_slide -->

# Configure the Views Directory and Engine

Add the import at the top of `src/index.ts`:

```typescript
import { resolve } from "node:path";
```

Add these settings after `const app = express()`:

```typescript
app.set("views", resolve("views"));
app.set("view engine", "ejs");
```

- `views` tells Express where to find templates.
- Start from the project root so `resolve("views")` finds it.
- `view engine` lets you omit `.ejs` from view names.

<!-- end_slide -->

# Pass Data to the View

Add the page route after the assignment array and before `GET /assignments/:id`:

```typescript
app.get("/assignments/page", (req, res) => {
  res.render("assignments", {
    pageTitle: "Assignments",
    assignments,
  });
});
```

<!-- pause -->

- Express looks up `views/assignments.ejs`.
- `pageTitle` and `assignments` are local variables in the template.
- Register the page route first so `/:id` does not capture `page`.

<!-- end_slide -->

# Create the Assignment View

Save this as `views/assignments.ejs`:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <title><%= pageTitle %></title>
  </head>
  <body>
    <h1><%= pageTitle %></h1>
    <!-- Assignment list goes here. -->
  </body>
</html>
```

EJS evaluates `<%= pageTitle %>` in both places, using `"Assignments"` from the route.

<!-- end_slide -->

# Escape Text with <%= %>

Suppose an assignment title is `Review <em>EJS</em> & HTML`.

```html
<li><%= assignment.title %></li>
```

<!-- pause -->

EJS writes the angle brackets and ampersand as HTML entities.

- `lt` and `gt` are the entity names for `<` and `>`.
- `amp` is the entity name for `&`.

The browser displays the original title as text, including the `<em>` tags.

<!-- end_slide -->

# Repeat Markup with a Loop

Replace the assignment list comment inside `<body>` with:

```html
<ul>
  <% for (const assignment of assignments) { %>
    <li><%= assignment.title %></li>
  <% } %>
</ul>
```

<!-- pause -->

- `<% %>` runs JavaScript without inserting a value into the HTML.
- The loop emits one `<li>` for each assignment.
- `<%= %>` inserts the escaped title inside that list item.

<!-- end_slide -->

# Show an Empty State with if and else

Wrap the `<ul>` and its loop in an `if` and `else` block:

```html
<% if (assignments.length === 0) { %>
  <p>No assignments yet.</p>
<% } else { %>
  <ul>
    <% for (const assignment of assignments) { %>
      <li><%= assignment.title %></li>
    <% } %>
  </ul>
<% } %>
```

EJS uses the array length to decide which markup to send.

<!-- end_slide -->

# Put the Assignment Row in a Partial

A **partial** is a template fragment that other templates can include.

Create `views/partials/row.ejs`:

```html
<li>
  <%= assignment.title %>
  (<%= assignment.completed ? "Complete" : "Open" %>)
</li>
```

- The row displays the title and a label based on `completed`.
- The parent view supplies the `assignment` variable.

<!-- end_slide -->

# Include the Partial Inside the Loop

In `views/assignments.ejs`, replace the `<li>` inside the loop:

```html
<% for (const assignment of assignments) { %>
  <%- include("partials/row", { assignment }) %>
<% } %>
```

<!-- pause -->

- The include path is relative to `assignments.ejs`.
- `{ assignment }` gives the partial the item for this iteration.
- `<%- %>` inserts the partial's generated HTML as markup.
- The title inside the partial still uses `<%= %>` for escaped text.

<!-- end_slide -->

# Predict the Output

Suppose the array contains one assignment:

```typescript
{ id: 1, title: "Review <em>EJS</em>", completed: false }
```

What does the browser show in the list? What changes if `completed` is `true`?

<!-- pause -->

- The row shows `Review <em>EJS</em> (Open)` with the angle brackets visible.
- Changing `completed` to `true` changes the label to `Complete`.

<!-- end_slide -->

# Run the App and Open the Page

From the assignment project root:

```bash
npx tsc --noEmit
npx tsx src/index.ts
```

Open `http://localhost:3000/assignments/page` in a browser.

```bash
curl -i http://localhost:3000/assignments/page
curl -i http://localhost:3000/assignments
```

<!-- pause -->

- The page request should return `200 OK` and `Content-Type: text/html` with a charset.
- The API request should return the assignment array as `application/json` with a charset.

<!-- end_slide -->

# Practice: Verify the Assignment List

1. Confirm that every assignment has a row and a status label.
2. Add a title containing `&` and `<em>` to the seed data. Restart and check that the page displays both literally.
3. View the page source and look for the `lt`, `gt`, and `amp` entities in the title.
4. Temporarily start with an empty array. Restart and verify that the page shows `No assignments yet.`
5. Restore the seed data, restart the app, and check the JSON route again.

<!-- end_slide -->

# Troubleshoot the Page

| Symptom | What to check |
| :-- | :-- |
| `Failed to lookup view` | Check `views` and the filename |
| `pageTitle is not defined` | Check the keys in `res.render()` |
| Include file missing | Check the path to `partials/row` |
| `<li>` appears as text | Use `<%- %>` around `include()` |
| The ID handler returns `404` | Register the page route first |

<!-- end_slide -->

# References

[Using template engines with Express](https://expressjs.com/en/guide/using-template-engines/)

[Express 5 `res.render()`](https://expressjs.com/en/5x/api/response/#res.render)

[EJS tags and includes](https://ejs.co/docs/)

# OQY Book Reviews

A personal reading log — *"What I'm reading, and what I honestly think."*

It's a **static site**: plain `index.html` + a `books.json` data file + cover
images. No build step, no framework, no backend. Open `index.html` and it runs.

**Live:** deployed on [Vercel](https://vercel.com). Every push to `main`
triggers an automatic redeploy, so changes go live about a minute after they
land on `main`.

## How it's organized

| Path | What it is |
| --- | --- |
| `index.html` | The whole site — markup, styles, and render logic. Fetches `books.json` on load. |
| `books.json` | The data. **This is the only file you edit to add or change books.** |
| `covers/` | Cover images, one JPG per book (~500px tall), named after the book slug (e.g. `covers/the-lean-startup.jpg`). |
| `admin.html` | A private editor for `books.json` (see below). |

## Managing books — `books.json`

`books.json` is a JSON **array** of book objects. Add, edit, or remove books by
editing this array (by hand, or via `admin.html`). Each object has these fields:

| Field | Type | Notes |
| --- | --- | --- |
| `title` | string | Book title. |
| `author` | string | Author name. |
| `cover` | string | Path to the cover image, e.g. `"covers/the-lean-startup.jpg"`. Leave `""` to auto-generate a text fallback cover. |
| `rating` | number | `0`–`5`, in steps of `0.5`. See the note below. |
| `status` | string | One of `"reading"`, `"unread"`, or `"finished"`. Drives which section the book appears in. |
| `dateRead` | string | Free text, e.g. `"March 2026"`. Shown on finished books; leave `""` to hide. |
| `review` | string | Your write-up. Separate paragraphs with a **blank line** (`\n\n` in JSON) — each becomes its own paragraph. Leave `""` for no review. |

### Sections

`status` decides where a book shows up, and the sections always render in this
order:

1. **Currently reading** — `status: "reading"`
2. **The Shelf** — `status: "finished"`
3. **The Stack** — `status: "unread"`

### Ratings

- `rating` runs from `0` to `5` in `0.5` steps and is shown only on
  **finished** books.
- **`rating: 0` on a finished book displays as "Not rated"** — use it for books
  you've finished but don't want to score.

### Covers

Cover images live in `covers/`. To add one for a new book:

1. Drop a JPG (~500–600px tall works well) into `covers/`, named after the
   book's slug, e.g. `covers/atomic-habits.jpg`.
2. Set that book's `cover` field to the path, e.g. `"covers/atomic-habits.jpg"`.

If `cover` is left empty (`""`), the site auto-generates a clean text-only
fallback cover from the title and author — so a missing image never breaks the
layout.

Cover images here were sourced from the [Open Library Covers API](https://openlibrary.org/dev/docs/api/covers).

## Editing from your phone — `admin.html`

`admin.html` is a self-contained editor for `books.json` that commits straight
to this repo via the GitHub API. It's intentionally **not linked from the site
nav** — bookmark the URL. See [`admin.html`](admin.html) and, once set up, the
setup section below for how to create the access token it needs.

## Deploying

Push to `main` → Vercel redeploys automatically. There's nothing to build; it
serves the files as-is. Changes are live roughly a minute after they hit `main`.

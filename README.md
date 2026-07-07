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

[`admin.html`](admin.html) is a self-contained editor for `books.json`. It lists
every book with editable fields (status, rating, date read, cover path, review)
plus an "add a book" form, and a **Save changes** button that commits the
updated `books.json` straight to this repo through the GitHub API. Once the
commit lands on `main`, Vercel redeploys and the change is live in about a
minute.

It's intentionally **not linked from the site's nav** — just bookmark the URL
(e.g. `https://<your-vercel-domain>/admin.html`).

### Why it's safe to be public

`admin.html` is only an editor *shell*. It can't change anything on its own —
**every save requires your GitHub token**, and that token is:

- stored **only in your browser's `localStorage`** (via the token panel on the
  page), and
- **never committed to the repo** — it's not in `admin.html` or any file here.

So a random visitor who opens `admin.html` sees the form but has no token, and
any save attempt just fails with a friendly "add your token" message. Nothing in
this repo grants write access; only *your* token, in *your* browser, does. Keep
the token itself private (don't paste it into shared machines) and you're good.

### Set up the access token (one-time)

`admin.html` needs a **fine-grained personal access token** limited to this repo
with permission to read and write files. Create one:

1. Go to **GitHub → Settings → Developer settings → Fine-grained tokens**, or
   directly: <https://github.com/settings/tokens?type=beta> → **Generate new
   token**.
2. **Token name:** anything, e.g. `oqy-book-reviews admin`.
3. **Expiration:** pick a limited window (e.g. 90 days) and regenerate when it
   lapses.
4. **Resource owner:** your own account (`yahya-lgtm`).
5. **Repository access:** choose **Only select repositories** → select
   **`oqy-book-reviews`** (this repo *only* — don't grant all repos).
6. **Permissions:** expand **Repository permissions** → set **Contents** to
   **Read and write**. (Leave everything else as "No access" — that's all it
   needs. "Metadata: Read-only" is added automatically.)
7. **Generate token** and copy the `github_pat_…` value.
8. Open `admin.html`, paste it into the **GitHub access** panel, and hit **Save
   token**. It's saved to that browser only — repeat on each device/browser you
   want to edit from.

If a save ever fails with an auth error, the token has likely expired or lacks
**Contents: Read and write** — regenerate it and save the new one.

## Deploying

Push to `main` → Vercel redeploys automatically. There's nothing to build; it
serves the files as-is. Changes are live roughly a minute after they hit `main`.

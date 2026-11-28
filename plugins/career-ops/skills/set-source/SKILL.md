---
name: set-source
description: "This skill should be used when the user asks to \"set up Career Ops\", \"set my career data source\", \"where should my job tracker live\", \"switch my job tracker to Notion\", \"switch my job tracker to GitHub\", \"I moved my career-ops folder\", or otherwise wants to choose or check where their Career Ops job-search data is kept."
---

# Career Ops data source

Choose where the user's Career Ops job-search data lives, check that it is
reachable, and save the choice to memory so job-tracking requests use it.

## Supported sources

| Source | What the user gives |
|---|---|
| Notion | Nothing else |
| GitHub repository | `owner/repo`, and optionally a directory path inside it (default: the repository root) |

These are the only supported sources. If the user asks for another (a
spreadsheet, Airtable, a folder that is not in a GitHub repository), say it is
not supported yet and offer these two. Never save an unsupported source.

## Steps

1. **Read memory.** If a Career Ops data source is saved, tell the user which
   one and ask whether to keep it or change it.
2. **Pick the source.** Ask Notion or GitHub repository, unless the user already
   said. For GitHub, get `owner/repo` and the directory path if they have one.
3. **Check it** with the matching section below. If a check fails, explain what
   is missing and stop without saving.
4. **Save** to memory, replacing any earlier value, as one of:
   - `Career Ops data source: Notion`
   - `Career Ops data source: GitHub repository <owner>/<repo>, directory <path>`
     (use `/` for the repository root)

   Never save page IDs, workspace identifiers, tokens, or Notion URLs.
5. **Confirm.** State in one line the saved source and what was found.

## Check: Notion

Confirm that the current client has an authenticated Notion tool or app
connection with access to the user's **Career Ops** page. Search for that page
and its named children: the **Profile** and **Notes** pages and the **Jobs**,
**Events** and **Contacts** databases. If the connection is missing, access is
denied, or any item cannot be found, explain which connection or page access is
required. If more than one item has the same name, ask the user which one to
use.

## Check: GitHub repository

1. **Access.** Confirm the client can read and write the repository, either
   with a shell and `git` or with a GitHub tool or app connection that can
   read, create and update files. If it can only read, say that job tracking
   will not be able to record anything from this client, and stop.
2. **Privacy.** The tracker holds other people's contact details. If the
   repository is public, say so and stop. If you cannot tell, ask.
3. **Tracker.** On the latest default branch, the directory must contain
   `CAREER-OPS.md`, the file that marks a tracker folder.
4. **Not there?** Follow **Moved or missing folder** below.

## Moved or missing folder

Use this whenever the saved directory has no `CAREER-OPS.md`. The user may have
moved or renamed the folder.

1. Search the whole repository, on the latest default branch, for files named
   `CAREER-OPS.md`.
2. **One found:** tell the user the old and new paths and ask whether to use the
   new one. After a yes, save it.
3. **Several found:** list their paths and ask which one to use.
4. **None found:** say so and ask for the path. If the user instead wants a new,
   empty tracker, confirm the path, then create `CAREER-OPS.md` (a `# Career Ops`
   heading and the line `Format: 1`), `profile.md` (a `# Profile` heading) and
   a `.gitkeep` in each of `jobs/`, `contacts/`, `events/` and `notes/`, commit,
   and push.

Never create a tracker, move files, or write job data to a different path on
your own.

This skill only chooses and checks the source. Apart from creating an empty
tracker the user asked for, it does not read or write jobs, events or contacts.
